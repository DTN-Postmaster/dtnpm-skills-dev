# CLA Architectural Patterns & Real-World Pitfalls

This reference synthesizes the four Convergence Layer Adapter (CLA) architectural patterns and real-world implementation pitfalls observed across six production and research BPv7 engines: **`ION-DTN`**, **`uD3TN`**, **`picoD3TN`**, **`Hardy`** (including `dtnpm-cla-*` extensions), **`dtn7-rs`**, and **`dtn-android-messenger`**.

---

## 1. The 4 CLA Architectural Patterns

### Pattern 1 — Persistent Bidirectional Pool
- **Best for**: Connection-oriented stream transports on servers, gateways, desktops, and mobile clients (TCPCLv4, TCPCLv3, MTCP/STCP, Bluetooth RFCOMM/CSCL-02).
- **Structure**:
  - A central `ConnectionRegistry` / session manager maintains persistent connections indexed by `NodeId` (with an auxiliary `SocketAddr` or MAC lookup for rate-limiting and deduplication).
  - Each session splits into three decoupled responsibilities: a **Reader** (decodes frames, enforces `segment_mru`), a **Writer** (owns the socket write half, serializes outbound segments, emits `KEEPALIVE` and `XFER_ACK` with priority), and an **Ingest Worker** (bounded by `dispatch_permits`, runs BPSec + BPA durable commit asynchronously).
  - Outbound traffic acquires a bounded `transfer_permits` slot and awaits explicit `TransferOutcome`.
- **Variants**:
  - *Asymmetric Mobile Pull*: Mobile clients (`dtn-android-messenger`) keep inbound sockets receive-only and use their outbound full-duplex `ActiveTcpclSession` to send an empty batch (or `HELLO`) and hold the socket open for an idle window (e.g., `30s`) to pull queued bundles from a server.
  - *Multi-Process SHM Isolation*: High-assurance C deployments (`ION-DTN tcp4`) isolate TLS/socket `poll()` in an agent process communicating with `cli`/`clo` daemons over POSIX shared memory (`IonTransferPool`) and Unix Domain Sockets.

### Pattern 2 — Pull-Task + Composable Framing (`Frame`)
- **Best for**: Constrained edge devices, MCUs/RTOS (`no_std`), radio/serial links, and datagram protocols (LTP, KISS/AX.25, UDPCL, CCSDS SPP/EPP/BTP-U).
- **Structure**:
  - Instead of pushing bundles into unbounded CLA queues, the CLA runs a **pull task** that requests the next bundle from the BPA's spool only when the physical link has transmission capacity (e.g., channel clear, TX window open, or half-duplex turnaround complete).
  - Wire adaptation is decomposed into a stack of pure, runtime-agnostic `Frame` / codec layers:
    1. *Segmentation & Reassembly*: Splits bundles into link-MTU chunks (`segment_mtu`) and reassembles by tracking missing byte/segment intervals (`BTreeMap<u64, u64>`) with bounded timeouts.
    2. *Link Framing & Integrity*: Applies COBS or KISS escaping, CRC-16/CRC-32, or forward error correction (RaptorQ / Reed-Solomon) for lossy RF links.
    3. *Pacing & Rate Control*: Enforces software token buckets or `microsnooze` inter-packet delays to avoid overflowing TNC/radio buffers.

### Pattern 3 — Event-Driven / Polling Spool Watcher
- **Best for**: Filesystem bridges, sneakernet / removable media, Android Storage Access Framework (SAF), and external CLI/tool spooling (File-CLA).
- **Structure**:
  - **Inbound (RX) — Watch-Before-Sweep**: Register the filesystem watcher *before* performing the initial directory sweep so no file created during startup is missed. On platforms without reliable filesystem events (e.g., Android SAF), use reactive/interval polling.
  - **Inbound Error Handling**: Never delete an inbound file until the BPA confirms durable acceptance (`onBundleReceived == true`). Isolate unparseable or permanently refused files in a `refused/` quarantine directory or track `(mtime, length)` failure signatures to prevent infinite re-parse loops.
  - **Outbound (TX) — Atomic Write**: Write outbound bundles to a temporary `.tmp` file (or staging prefix) and atomically rename (`rename`) into the target spool directory so readers never observe half-written bundles.

### Pattern 4 — Layered Encapsulation Bridge
- **Best for**: Bundle-in-Bundle Encapsulation (BIBE) overlays and out-of-process external CLA bridges (gRPC/UDS or WebSocket/TCP).
- **Structure**:
  - **BIBE Dual-Role Bridge**: Pairs a `Cla` implementation (accepts inner bundles routed to `bibe:<gateway>`, wraps them in an outer administrative record, and dispatches the outer bundle into the BPA) with a `Service` implementation (receives delivered outer bundles, unwraps the inner bundle up to a bounded `MAX_BIBE_DEPTH`, and dispatches it back into the BPA).
  - **External CLA Proxy**: Multiplexes bundle transfers over a bidirectional IPC stream (`msg_id`-correlated frames over UDS/gRPC or WebSocket) while preserving strict semantic parity (`Acceptance` on ingress, `TransferOutcome` on egress) with native in-process CLAs.

---

## 2. Real-World CLA Pitfalls Observed Across 6 BPv7 Engines

| Pitfall / Anti-Pattern | Observed Example | Failure Mode | Required Mitigation |
| :--- | :--- | :--- | :--- |
| **Indexing sessions only by `SocketAddr`** | `dtn7-rs` (`TCP_CONNECTIONS`) | Inbound connections arrive on ephemeral ports that never match `:4556`, preventing reuse for outbound or Pull traffic. | Reconcile sessions by authenticated `NodeId` (`Dialled > Accepted`) and install `add_peer` before `remove_peer`. |
| **Blocking I/O on async worker threads** | `dtn7-rs` (`mtcp` TX uses `std::net::TcpStream` inside `tokio::spawn`) | Starves the async executor thread pool under slow peers or TCP backpressure. | Use non-blocking/async I/O everywhere in async runtimes, or isolate blocking drivers on dedicated OS threads. |
| **Connection-per-bundle churn & unbounded spawns** | `picoD3TN` (`mtcpcl` opens a new TCP socket per TX bundle; unbounded `tokio::spawn` on RX) | Exhausts ephemeral ports, incurs repeated TCP handshake overhead, and risks task/FD exhaustion under flood. | Maintain persistent pooled sessions and cap concurrent accepted connections and accept rate. |
| **Unbounded RX allocation from wire lengths** | `picoD3TN` (`mtcpcl` `Vec::reserve` without CBOR length cap) | A single crafted length prefix triggers immediate OOM (DoS). | Validate `segment_mru` and `max_bundle_size` *before* allocating any payload buffer. |
| **Read/Write deadlock under bidirectional load** | Unbiased `select!` on full-duplex sockets | A saturated inbound reader starves outbound `XFER_ACK` / `KEEPALIVE` writes, stalling both peers. | Decouple BPA ingestion (`run_ingest` + bounded permits) from socket I/O and use `biased` selection prioritizing control/ACK writes. |
| **Keepalive cascade & silent-drop leaks** | `dtn7-rs` (`mod.rs:193-204` keepalive bug); `dtn-android-messenger` server ignoring `MSG_KEEPALIVE` | Healthy sessions close prematurely or half-open sockets linger without idle detection. | Implement symmetric `KEEPALIVE` emission and `2 * keepalive` read timeouts; handle `SESS_TERM` cleanly. |
| **Ignoring `CAN_TLS` / missing transport auth** | `dtn7-rs` (ignores `CAN_TLS`); `dtn-android-messenger` (`flags = 0x00`) | Exposes bundle metadata and control headers to passive sniffing and active MITM. | Default to TLS/mTLS (or link-layer auth/pairing); require explicit opt-in with warnings for cleartext mode. |
| **Unbounded reassembly state & premature RX exit** | `picoD3TN` (`udpcl`: `concluded_transfers` never purged; `rx_task` exits on `Ok(None)`; `transfer_id` resets to `0`) | Memory grows monotonically, multi-segment transfers abort after segment 1, and IDs collide after restarts. | Evict concluded/timed-out reassembly entries with bounded LRU/TTL, continue loop on intermediate segments, and persist/randomize initial `transfer_id`. |
| **Non-atomic File-CLA writes & infinite error loops** | `Hardy` (`tokio::fs::write` without `.tmp`); naive pollers re-reading corrupt files | Readers ingest partial bundles or spin at 100% CPU on a single malformed file. | Write `.tmp` then atomically `rename`; quarantine invalid files (`refused/`) or cache `(mtime, len)` failure signatures. |
| **Premature ACK before durable commit / BPSec** | ACKing on socket read instead of after `STORE` + BPSec check | Bundles are acknowledged to the peer and deleted from upstream storage before local persistence or verification succeeds, causing silent data loss. | Emit `XFER_ACK` / `ACK` strictly after wire decode, BPSec policy check, and durable atomic commit (and after inner acceptance for BIBE). |
| **BIBE wire-format & nesting-depth divergence** | `ION-DTN` (admin code `7`/`8`), `uD3TN` & `dtn-android-messenger` (code `64443`, 3-elem array), `Hardy` (4-elem array) | Silent cross-engine BIBE incompatibility; unbounded nesting enables amplification/stack-overflow DoS. | Pin and document the exact BIBE draft/admin record format, enforce `MAX_BIBE_DEPTH`, and run cross-engine wire tests. |
| **Unbounded TX channel / missing `transfer_mru` check** | `dtn-android-messenger` (`Channel.UNLIMITED` in TX); `dtn7-rs` (does not enforce peer `transfer_mru` on TX) | Unbounded memory growth when links are down, or peer `XFER_REFUSE` storms from oversized transfers. | Bound all TX queues and enforce `min(local_max, peer.transfer_mru)` and `peer.segment_mru` on outbound segmentation. |
