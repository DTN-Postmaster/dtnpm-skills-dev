---
name: implement-tcpclv4-cla
description: >-
  Guides implementation and auditing of an RFC 9174 TCPCLv4 Convergence Layer Adapter (CLA) in any programming language across server, gateway, and mobile platforms. Covers contact header negotiation, TLS/mTLS upgrades, SESS_INIT MRU/keepalive clamping, pre-buffer framing validation, segmentation, XFER_ACK/XFER_REFUSE stewardship, bidirectional session pooling, and real-world concurrency pitfalls. Use when building, refactoring, or reviewing a TCPCLv4 CLA.
---

# Implementing a TCPCLv4 CLA (RFC 9174)

Use this skill to design, implement, or audit an RFC 9174 TCP Convergence Layer Protocol Version 4 (TCPCLv4) adapter in any language (Rust, C, Kotlin, Go, Python, etc.) for server, gateway, or mobile BPv7 engines.

## Step 1 — Contact Header & TLS/mTLS Upgrade

Perform the unencrypted contact header exchange first, then upgrade immediately before any session-layer message:

1. **Exchange the 6-byte Contact Header**:
   - Send and validate the magic prefix `dtn!\x04<flags>` (`0x64 0x74 0x6e 0x21 0x04 <flags>`).
   - Set `TCP_NODELAY` on the TCP socket to avoid Nagle/delayed-ACK stalls on small control frames (`XFER_ACK`, `KEEPALIVE`).
   - Enforce a bounded contact-header read/write timeout (e.g., 10–30 s) so slow or non-TCPCL peers cannot tie up acceptors.
2. **Reject TCPCLv3 peers cleanly**:
   - If the peer sends `dtn!\x03` (RFC 7242 TCPCLv3), respond with a TCPCLv3 `SHUTDOWN` message `[0x45, 0x01]` (Version Mismatch) and close the socket cleanly rather than dropping the connection silently.
3. **Advertise a role-honest `CAN_TLS` bit (`0x01`)**:
   - Only set `CAN_TLS` if the local node actually has TLS credentials/configuration ready for its role (server certificate + key when accepting, or TLS client config when dialing). Never hardcode `CAN_TLS = 1` without a working TLS stack, and never silently ignore `CAN_TLS` when security policy requires TLS.
4. **Upgrade immediately post-header**:
   - If both sides set `CAN_TLS`, upgrade the raw TCP stream to TLS *before* sending `SESS_INIT`.
   - Support standard PKI and DTN identity options: custom CA directory/bundle, local certificate/identity, optional or required mutual TLS (`mTLS` / client certificate verification), and Server Name Indication (SNI) override when dialing by IP or overlay address.
   - If TLS is required by local policy and the peer omits `CAN_TLS`, terminate immediately before `SESS_INIT`.

## Step 2 — `SESS_INIT` & MRU/Keepalive Negotiation

After optional TLS upgrade, exchange `SESS_INIT` (`0x07`) and negotiate session parameters:

1. **Negotiate `keepalive_interval`**:
   - Compute `effective_keepalive = min(local_keepalive, peer_keepalive)`.
   - **Explicit `0 = disabled` guard**: In RFC 9174, `0` disables keepalives. Never pass `0` into a periodic timer or sleep loop without guarding `effective_keepalive > 0` (an unguarded `0` spins a 0-second timer loop and pegs CPU or closes the session immediately).
   - Set the read inactivity timeout to `2 * effective_keepalive` when `effective_keepalive > 0`.
2. **Clamp MRUs to local policy**:
   - Advertise `segment_mru` and `transfer_mru` bounded by your engine's `max_bundle_size` (and available memory/disk quota).
   - Clamp outbound segmentation to `min(peer_segment_mru, local_segment_mtu)` and reject outbound transfers exceeding `peer_transfer_mru` *before* transmitting segments.
3. **Validate Session Extensions**:
   - Parse every session extension item's length and `CRITICAL` flag (`0x01`).
   - Reject any unknown extension marked `CRITICAL` by sending `SESS_TERM` (`0x05`) with reason `ContactFailure` (`0x03`) and closing the session. Ignore unknown non-critical extensions safely.

## Step 3 — Framing, Segmentation & `XFER_ACK` / `XFER_REFUSE`

Enforce strict bounds before allocating memory and tie acknowledgments to durable BPA stewardship:

1. **Validate frame headers *before* buffering**:
   - For `XFER_SEGMENT` (`0x01`), validate `data_length <= local_segment_mru` and enforce strict bounds on extension item counts and extension lengths *before* allocating or copying payload bytes. Terminate the session with `MSG_REJECT` / `SESS_TERM` on overflow.
2. **Handle `START` (`0x02`) and `END` (`0x01`) flags**:
   - Enforce transfer state transitions: the first segment of a `transfer_id` must carry `START`, intermediate segments must carry neither, and the final segment must carry `END` (single-segment transfers carry `START | END = 0x03`).
   - Reject out-of-order flags (e.g., `START` on an already-open `transfer_id`, or data without `START` for an unknown `transfer_id`).
3. **Monotonic `transfer_id` without unsafe rollover**:
   - Increment outbound `transfer_id` monotonically per session (`0, 1, 2, ...`).
   - Guard against 64-bit overflow or wraparound collisions with in-flight IDs (terminate and reopen the session cleanly rather than wrapping to an active `transfer_id`).
4. **Cumulative `XFER_ACK` FIFO tracking**:
   - Maintain a FIFO queue of in-flight outbound segments/transfers keyed by `transfer_id` and expected acknowledged byte offset.
   - Match incoming `XFER_ACK` (`0x02`) against the FIFO head, verify `acknowledged_length` advances monotonically up to `total_length`, and only notify the BPA of `TransferOutcome::Success` once the final `END` segment is acknowledged.
5. **Transitional RX stewardship (`XFER_ACK` vs `XFER_REFUSE`)**:
   - Never emit `XFER_ACK` when bytes merely arrive off the socket. Emit `XFER_ACK` **only after** the complete bundle is reassembled, decoded/validated (including BPSec verification if configured), and durably committed by the BPA (`Acceptance::Accepted`).
   - On rejection, send `XFER_REFUSE` (`0x03`) with the RFC 9174 reason code matching the failure:
     - `Completed` (`0x01`): duplicate or already-delivered bundle (e.g., via `BundleID` extension or store deduplication).
     - `NoResources` (`0x02`): transient storage/queue pressure (peer may retry later).
     - `Retransmit` (`0x03`): transient transfer error requesting retransmission.
     - `NotAcceptable` (`0x04`): permanent policy, malformed bundle, or BPSec verification failure.
6. **Enter a `refusing` state to drain remaining segments**:
   - When rejecting an active multi-segment transfer before `END` arrives, send `XFER_REFUSE(transfer_id, reason)` and mark `transfer_id` in a `refusing` state.
   - Continue reading and discarding subsequent segments for that `transfer_id` until its `END` flag arrives (still enforcing `data_length <= segment_mru`), rather than closing the whole TCP session or misinterpreting trailing segments as framing errors.

## Step 4 — Session Concurrency, Bidirectional Pooling & Keepalive Pitfalls

Design the session runtime to prevent deadlocks, routing black holes, and resource exhaustion:

```mermaid
flowchart LR
    Pool["ConnectionPool (SocketAddr -> Session)"] <-->|"reconcile by NodeId (Dialled > Accepted)"| Reg["PeerRegistry (NodeId -> Peer)"]
    SESS["Session Event Loop (biased select!)"] -->|"bounded permits (e.g. 2)"| ING["run_ingest -> BPA dispatch()"]
    BPA["BPA Outbound Queue"] -->|"bounded mpsc + tx permits"| WR["SessionWriter -> Socket"]
    SESS -->|"XFER_ACK / KEEPALIVE"| WR
```

1. **Pool by `SocketAddr` and reconcile by `NodeId`**:
   - Key active TCP connections by `SocketAddr` for transport management, but reconcile logical peers by `NodeId` (`ipn:...` / `dtn:...`) after `SESS_INIT`.
   - Enforce a deterministic tie-breaker when both sides dial simultaneously (`Dialled > Accepted`, or canonical `NodeId` ordering).
   - **Install before remove**: When replacing a stale session for a `NodeId`, register the new peer route/handle *before* removing the old one so concurrent outbound bundles never hit a transient "no route" gap.
2. **Isolate `SessionWriter`, `run_ingest`, and use `biased select!`**:
   - Dedicate a `SessionWriter` (fed by a bounded outbound channel) to serialize all socket writes (`XFER_SEGMENT`, `XFER_ACK`, `XFER_REFUSE`, `KEEPALIVE`, `SESS_TERM`).
   - Offload bundle ingestion (`run_ingest` -> BPA storage + BPSec) to a separate task gated by bounded `dispatch_permits` (e.g., 2–4 concurrent ingests) and bounded `transfer_permits` on TX.
   - Use a **biased** multiplexer (`biased select!`) prioritizing control/ACK writes and socket reads over new outbound segment writes. Otherwise, a peer saturating your read buffer can stall your outgoing `XFER_ACK`s, causing a bidirectional deadlock.
3. **Support Mobile Pull Mode (`PERIODIC_INTERNET`)**:
   - On intermittently connected mobile nodes, keep outbound sessions full-duplex (`ActiveTcpclSession`). An empty outbound sync (`PERIODIC_INTERNET` with 0 queued bundles) can hold the authenticated session open until an idle timeout (e.g., 30 s) triggers `SESS_TERM`, allowing the server to push waiting bundles back over the NAT-traversed socket.
4. **Avoid Real-World Corpus Pitfalls**:
   - **Ephemeral-port `SocketAddr` mismatch**: Indexing connections solely by `SocketAddr` makes inbound connections from ephemeral client ports un-reusable for outbound traffic to `:4556`. Always reconcile by `NodeId`.
   - **Cascading `if` keepalive bug**: Using sequential `if` statements instead of `if / else if` (or `match`) on elapsed idle time can evaluate both "send keepalive" and "timeout exceeded" in the same tick, closing healthy sessions immediately.
   - **Unbounded inbound/outbound channels**: Using `Channel.UNLIMITED` or unbounded queues lets a fast peer or slow disk OOM the process. Bound every channel and apply TCP backpressure when permits are exhausted.
   - **Unguarded `keepalive == 0` timer spin**: Scheduling a 0-second interval when negotiated keepalive is `0` causes tight CPU loops or instant idle disconnects.

## Step 5 — Interoperability & Verification Checklist

Before shipping or merging a TCPCLv4 CLA, verify behavior against at least two independent implementations (`Hardy`, `ION-DTN tcp4`, `dtn7-rs`, `dtn-android-messenger`):

- [ ] **Header & Version Downgrade**: Dialing and accepting `dtn!\x04`; cleanly returning `[0x45, 0x01]` to `dtn!\x03` peers.
- [ ] **TLS / mTLS Matrix**: Plaintext (`CAN_TLS = 0`), opportunistic TLS, strict TLS with custom CA + SNI, and mTLS client certificate enforcement.
- [ ] **Keepalive Edge Cases**: Negotiated `keepalive = 0` (no timer spin, no spurious disconnect), asymmetric keepalives (`min(local, peer)`), and `2 * keepalive` dead-peer detection.
- [ ] **MRU & Segmentation**: Multi-segment transfer (`payload > segment_mru`), `data_length > segment_mru` rejection before buffering, and `transfer_mru` enforcement on TX.
- [ ] **Refusal & Draining**: `XFER_REFUSE` mid-transfer followed by draining remaining segments in `refusing` state without tearing down the session.
- [ ] **Bidirectional Saturation**: Simultaneous bidirectional multi-megabyte transfers over a constrained link without `XFER_ACK` deadlock.
- [ ] **Concurrent Dial & NAT Pull**: Simultaneous dial collision (`Dialled > Accepted` reconciliation without routing drop) and mobile empty-batch pull over an outbound socket.
