# BPv7 State Machine and Module Boundary Contracts

## 1. Race-Free Bundle Lifecycle State Machine

A concurrent BPv7 engine must arbitrate races between async CLA/Service callbacks, RIB updates, storage spill channels, and the TTL expiry reaper. Use atomic compare-and-swap (`swap_status` / `tombstone_if`) transitions—or linear consumable handles with RAII rollback on constrained targets.

```mermaid
stateDiagram-v2
    [*] --> Dispatching: "Ingress validated (atomic dedup)"
    Dispatching --> ForwardPending: "Route Via or Forward (CAS)"
    Dispatching --> DeliverPending: "Local endpoint (CAS)"
    Dispatching --> AduFragment: "Inbound fragment (CAS)"
    Dispatching --> Waiting: "No route -> capture RibSnapshot"
    Dispatching --> WaitingForService: "Service offline (CAS)"

    Waiting --> Dispatching: "RibSnapshot changed or peer up"
    WaitingForService --> Dispatching: "Service registered"
    AduFragment --> Dispatching: "Reassembly complete"

    ForwardPending --> ForwardAckPending: "Claimed by CLA (OfferOutcome)"
    ForwardAckPending --> [*]: "Transport ACK -> tombstone_if"
    ForwardAckPending --> Dispatching: "NACK or peer lost -> redispatch"

    DeliverPending --> DeliveryAckPending: "Claimed by AA (OfferOutcome)"
    DeliveryAckPending --> [*]: "Delivered -> tombstone_if"
    DeliveryAckPending --> Dispatching: "Service error -> redispatch"

    ForwardPending --> [*]: "TTL expired -> tombstone_if"
    Waiting --> [*]: "TTL expired -> tombstone_if"
```

### Critical Race-Prevention Invariants

1. **`*AckPending` Defers Expiry**: The TTL reaper must skip bundles in `ForwardAckPending` and `DeliveryAckPending` (`defers_expiry() == true`) so an in-flight wire transfer or service delivery is never deleted out from under a CLA/AA. Re-check expiry at dispatch and post-failure checkpoints.
2. **Close Park-vs-Poll with `RibSnapshot`**: Capture a monotonic RIB version (`RibSnapshot`) at the start of dispatch. Immediately after CAS-parking a bundle into `Waiting`, check `rib.version() != snapshot`. If the table changed concurrently, immediately claim back `Dispatching` instead of sleeping until the next event.
3. **Must-Use Handoff Outcome**: Every `Forward` or `Deliver` offer must return an explicit outcome (`Completed`, `Dropped`, `Parked`, `Retained`, `Detached`, `Redispatch`) so no claimed bundle can silently vanish.

## 2. Module Boundary Checklists

### Wire Codec & BPSec
- [ ] Index blocks by `(block_number -> byte_range)` over a reference-counted immutable buffer (`Bytes`).
- [ ] Preserve unknown block types, flags, and security contexts verbatim without re-encoding.
- [ ] Enforce definite-length block payloads (RFC 9171 §4.3.2) and hard size caps *before* buffering the payload.
- [ ] Share a lazy, memoized `DecryptingReader` across filter chains and delivery; zeroize key material on drop.
- [ ] Support configurable BPSec policies (`strict`, `warn`, `none`, and BIB-only cleartext mode for amateur radio).

### Split Storage & Spill Channels
- [ ] Separate `MetadataStorage` (indexed queries, CAS `swap_status`, `tombstone_if`, `poll_expiry`, `poll_waiting`, 3-phase crash recovery) from immutable `BundleStorage` (content/key-addressed blob store + optional pop-on-hit LRU cache).
- [ ] Use hybrid channels (`Memory -> Disk Spill -> Poller`) for dispatch, per-peer egress, and per-service delivery so RAM stays bounded under link outage.
- [ ] Enforce storage quotas / LRU eviction and periodic tombstone GC (keep tombstones only until `creation_time + lifetime`, not forever).

### CLA Responsibility Transfer
- [ ] Inbound `dispatch(peer, stream) -> Acceptance`: return `Accepted` after durable commit (including invalid-but-complete bundles that the BPA disposes internally to avoid peer retransmit storms), and `Refused` only on truncation, size-cap violation, or strict-policy BPSec failure.
- [ ] Outbound `forward(lane, addr, id, stream) -> ForwardBundleResult`: detach in `ForwardAckPending` on `Accepted` until `Sink::transfer_outcome(id, outcome)` resolves it.
- [ ] Keep peer retry backoff (exponential with jitter) and link framing bounds inside the CLA driver.

### Application Agent (AA)
- [ ] Provide `Application` (payload-only, BPA builds/parses bundles) and `Service` (raw bundle stream, BPA validates as a security boundary).
- [ ] Support static and dynamic EID assignment; serialize delivery per service; park in `WaitingForService` when disconnected.
- [ ] Mirror the exact same registration trait for in-process callers and IPC/RPC clients (UDS, gRPC, or AAPv2).
