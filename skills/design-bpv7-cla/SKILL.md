---
name: design-bpv7-cla
description: >-
  Guides architecture design and refactoring of RFC 9171 DTN BPv7 Convergence Layer Adapters (CLAs) in any programming language and for any target platform (server, desktop, gateway, mobile, edge, or MCU/RTOS) across TCP, UDP, radio, serial, Bluetooth, or file links. Use when designing, scaffolding, reviewing, or refactoring a BPv7 CLA, session pool, framing stack, or external CLA bridge.
---

# Designing a BPv7 Convergence Layer Adapter (CLA)

Use this skill to design, scaffold, or refactor a resilient, interoperable RFC 9171 Bundle Protocol Version 7 (BPv7) Convergence Layer Adapter (CLA) in any programming language and for any target platform (server, desktop, gateway, mobile, edge, or MCU/RTOS).

## Step 1 — Classify Link Physics & Select CLA Pattern

Match the transport link's physical and protocol characteristics to one of the four proven CLA architectural patterns before writing transport or framing code. See [cla-patterns-and-pitfalls.md](./references/cla-patterns-and-pitfalls.md) for the full pattern breakdown and comparative matrix across `ION-DTN`, `uD3TN`, `picoD3TN`, `Hardy`, `dtn7-rs`, and `dtn-android-messenger`.

| Link Physics & Target Profile | Selected CLA Pattern | Core Mechanism |
| :--- | :--- | :--- |
| **Connected / Stream Links on Server, Gateway, or Mobile** (TCPCLv4, TCPCLv3, MTCP/STCP, Bluetooth RFCOMM/CSCL) | **1. Persistent Bidirectional Pool** | Long-lived session pool reconciled by `NodeId` (not just remote address), separate reader/writer/ingest tasks, rate-limited listener, and asymmetric mobile pull support where needed. |
| **Constrained Edge, MCU/RTOS, Radio, Serial, or Datagram Links** (LTP, KISS/AX.25, UDPCL, CCSDS SPP/EPP/BTP-U, `no_std`) | **2. Pull-Task + Composable Framing (`Frame`)** | Pull-based outbound task fetching from a bounded BPA spool only when the link is ready, paired with a pure-codec composable framing stack (segmentation, COBS/KISS, FEC/CRC, rate pacing). |
| **Filesystem, Sneakernet, SAF, or External Tool Spools** (File-CLA, optical/removable media, air-gapped handoff) | **3. Event-Driven / Polling Spool Watcher** | Watch-before-sweep startup (or reactive OS polling), atomic `.tmp` + rename writes, size-capped reads, and quarantine or signature tracking for malformed files. |
| **Tunneling, Custody Overlays, or Out-of-Process Extensions** (BIBE, gRPC/UDS external CLA, WebSocket ECLA) | **4. Layered Encapsulation Bridge** | Dual-role `Cla` + `Service` bridge (for BIBE) or multiplexed bidirectional RPC/stream contract preserving `Acceptance` and `TransferOutcome` parity with in-process CLAs. |

## Step 2 — Enforce the 8 Language-Agnostic CLA Design Invariants

Every CLA—regardless of language, runtime, or link medium—must satisfy these eight invariants:

1. **Reconcile sessions by `NodeId` (not solely `SocketAddr` / ephemeral port)**:
   - Inbound connections arrive from ephemeral ports that never match the peer's configured dial port. Index active sessions by authenticated peer `NodeId` alongside any address-level connection map.
   - When both dialled and accepted sessions exist for the same `NodeId`, apply a deterministic tie-breaker (such as `Dialled > Accepted`) and install the new peer route (`add_peer`) *before* removing the old one (`remove_peer`) to prevent transient routing blackholes.
2. **Decouple socket/link I/O from BPA ingestion + `biased select!` anti-deadlock**:
   - Never run slow BPA operations (disk persistence, BPSec verification, or routing) inline on the link-reader loop. Hand decoded bundles off to a dedicated ingestion worker via a bounded channel or concurrency permit pool.
   - On bidirectional links, prioritize outbound control/ACK frames (`XFER_ACK`, `KEEPALIVE`, `BACKPRESSURE`) over reading new inbound data (e.g., via a biased `select!` or dedicated writer loop) so a saturated peer cannot deadlock ACK delivery.
3. **Place the transactional inbound ACK boundary strictly after wire decode, BPSec policy check, and durable commit**:
   - Never acknowledge a bundle (`XFER_ACK`, CSCL `ACK`, or file deletion) upon socket read alone. Emit the link-layer ACK only *after* wire decoding succeeds, BPSec integrity/policy checks pass, and the BPA durably commits (or permanently rejects/quarantines) the bundle.
   - For BIBE encapsulation, condition the outer bundle's ACK on the inner bundle's acceptance so failures propagate across the tunnel boundary.
4. **Track explicit outbound `TransferOutcome` / stewardship before releasing bundle retention**:
   - Return a clear per-bundle outcome (`Success`, `TransientFailure`, `PermanentFailure` / `Refused`) to the BPA only after link-layer confirmation (e.g., `XFER_ACK` for TCPCLv4, `ACK` for CSCL, atomic rename for File-CLA, or socket write completion for best-effort datagrams).
   - Never block the BPA's dispatcher indefinitely waiting on a single slow peer; track in-flight transfers with bounded permits and timeouts.
5. **Enforce bounded queues/buffers and pre-allocation length validation (`segment_mru`, `max_bundle_size`)**:
   - Never use unbounded channels or allocate memory directly from untrusted wire length prefixes.
   - Validate incoming segment and bundle lengths against `segment_mru` and `max_bundle_size` *before* allocating buffers. Cap in-flight segments, concurrent connections, and per-second accept rates.
   - On memory-constrained or streaming targets (C/RTOS/embedded), prefer streaming serialization/deserialization over materializing full bundle buffers in RAM.
6. **Implement exponential backoff with jitter + keepalive/idle lifecycle management**:
   - Reconnect failed outbound links using exponential backoff with jitter capped at a sane maximum (e.g., `1s` to `30s`–`3600s` depending on link class), rather than tight retry loops or one-shot teardown on transient errors.
   - Enforce negotiated keepalive intervals (e.g., closing if silent for `2 * keepalive`), and support clean idle session termination (`SESS_TERM`) for battery-powered or metered links.
7. **Separate the pure codec from transport I/O + use a composable framing stack**:
   - Keep protocol state machines, header/CBOR parsers, segmenters, and reassemblers free of OS sockets, async runtimes, or filesystem calls so they can be unit-tested, fuzzed, and reused across platforms (including `no_std`/RTOS).
   - Layer link adaptations (segmentation, COBS/KISS escaping, CRC/FEC, half-duplex pacing) as composable `Frame` stages rather than monolithic transport loops.
8. **Maintain a secure-by-default posture with explicit opt-ins**:
   - Require authentication and encryption by default where supported: TLS/mTLS (with strict CA/hostname/NodeId verification) for TCPCLv4, Bluetooth pairing + callsign/EID checks for RFCOMM/CSCL, and explicit callsign/source validation on RF/UDP links.
   - Never silently downgrade security (e.g., ignoring a peer's `CAN_TLS` flag or bypassing BPSec). Any unauthenticated or cleartext mode must require an explicit operator opt-in and emit a startup warning.
   - For File-CLAs and external bridges, canonicalize paths to prevent directory traversal and authenticate IPC transports (e.g., Unix Domain Sockets with token/peer credentials).

## Step 3 — Audit Against Real-World CLA Anti-Patterns

Before finalizing your design or implementation, check every item in the pitfall matrix in [cla-patterns-and-pitfalls.md](./references/cla-patterns-and-pitfalls.md). Specifically verify that your design avoids:
- **Ephemeral-port pooling bugs** (indexing only by `SocketAddr` and failing to reuse inbound connections for outbound/Pull traffic).
- **Connection-per-bundle churn or blocking I/O on async worker threads** (spawning a new TCP connection per bundle or calling blocking socket APIs inside an async executor).
- **Unbounded reassembly / `Vec::reserve` DoS** (allocating from wire CBOR/header lengths without `segment_mru` / `max_bundle_size` caps, or leaking reassembly state maps).
- **Keepalive cascade bugs & premature ACKs** (mismatched keepalive timers closing healthy links, or ACKing bundles before durable storage + BPSec verification).
- **Draft / wire-format drift** (assuming BIBE admin record codes or TCPCL/UDPCL draft extensions match across implementations without explicit negotiation and interop tests).

## Step 4 — Verification & Interop Test Plan

Validate the CLA design with four mandatory test categories before shipping:

1. **Bidirectional Saturation & Anti-Deadlock Test**:
   - Saturate both directions simultaneously with large multi-segment bundles and small control/ACK frames while artificially throttling BPA disk ingestion; verify no read/write deadlock occurs and `XFER_ACK` / `KEEPALIVE` frames continue flowing.
2. **Fault Injection & Lifecycle Recovery Test**:
   - Inject mid-transfer TCP resets, half-open silent drops, truncated frames, oversized `segment_mru` headers, and corrupt File-CLA entries; verify bounded memory, backoff with jitter, quarantine/refusal without infinite loops, and zero leaked in-flight bundle state.
3. **Framing & Codec Fuzzing**:
   - Run fuzz targets directly against the pure wire codec, segment reassembler (out-of-order, overlapping, and missing-interval timeouts), and framing layers (`COBS`, `KISS`, `CBOR`, `UDPCL` extensions) with zero panics or OOMs.
4. **Cross-Implementation Interop Matrix**:
   - Test wire compatibility against reference peers for the exact RFC/draft version targeted (e.g., TCPCLv4 RFC 9174 with TLS/mTLS, BIBE admin record code `7` vs `64443` vs 4-element array, or UDPCL `draft-ietf-dtn-udpcl-04`).
