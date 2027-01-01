# MTCP, STCP, Raw UDP, and UDPCL Implementation Guide

This reference covers stream-oriented minimal TCP CLAs (**MTCP** and **STCP**) and datagram CLAs (**Raw UDP** and **UDPCL `draft-ietf-dtn-udpcl-04`**), distilled from `uD3TN`, `picoD3TN`, `dtn7-rs`, `ION-DTN`, and `Hardy`.

---

## 1. MTCP (`draft-ietf-dtn-mtcpcl-01`) and STCP

### 1.1 Wire Framing Comparison

| Feature | MTCP (`draft-ietf-dtn-mtcpcl-01`) | STCP (Simple TCP) |
| :--- | :--- | :--- |
| **Frame Header** | CBOR major type 2 (`0x40..=0x5b`) definite-length byte string (`bstr`) | 4-byte unsigned big-endian integer (`uint32_t`, `htonl(len)`) |
| **Keepalive** | None at CLA framing layer (TCP keepalive optional) | `0x00000000` (4 zero bytes); receiver discards and resets idle timer |
| **Indefinite CBOR** | Reject or avoid; definite-length `bstr` is required for pre-allocation bounds | Not applicable (fixed 4-byte length prefix) |
| **Optional Interop** | Some engines (`uD3TN`) support a compile/config switch (`CLA_MTCP_ION_STCP_COMPATIBILITY`) to speak STCP on the MTCP CLA | `ION-DTN` (`stcpcli`/`stcpclo`) speaks STCP only |

**Implementation safeguards**:
- **Pre-allocation length cap**: Parse only the CBOR `bstr` header (1–9 bytes) or the 4-byte STCP length first. Reject `len == 0` in MTCP (or treat `len == 0` as keepalive in STCP) and immediately drop/close the connection if `len > max_bundle_size`.
- **No BPv7 content assumptions in the framer**: Do not assert BPv7-specific trailer bytes (such as `0xff` break bytes) inside the CLA framer; keep the CLA transport-agnostic and let the BPA codec validate the BPv7 CBOR array.

### 1.2 Streaming TX/RX Without Full-Bundle Buffering

Avoid materializing an entire encoded bundle in a contiguous heap buffer before writing or after reading:
- **TX streaming**: Emit the CBOR `bstr` header (or 4-byte BE length) from the known serialized bundle length, then stream the bundle bytes in bounded chunks (e.g., 8–64 KiB, or zero-copy scatter/gather) directly to the TCP socket.
- **RX streaming**: Read the length prefix, then stream `len` bytes into a bounded chunked reader or disk-backed spill buffer if `len` exceeds an in-memory threshold, rather than calling `Vec::reserve(len)` unconditionally.

### 1.3 Persistent Connection Pooling and Async Discipline

Avoid two common anti-patterns observed in production engines:
- **Anti-pattern 1 — Per-bundle TCP connect**: Opening a new TCP connection for every outbound bundle adds 3-way handshake + slow-start latency per bundle and exhausts ephemeral ports under burst load.
- **Anti-pattern 2 — Blocking sync I/O on async workers**: Calling synchronous `TcpStream::write_all` inside an async task starves the executor's worker pool when a peer's TCP receive window stalls.

**Recommended connection model**:
- Maintain a **persistent connection pool** keyed by peer endpoint `(host, port)` with a bounded outbound queue (e.g., 64–256 entries) for natural backpressure.
- Use non-blocking/async I/O throughout, or isolate blocking sockets on dedicated OS threads.
- Reconnect with **exponential backoff and jitter** (e.g., `1s -> 30s`) on socket errors, and re-enqueue or fail the in-flight `TransferOutcome` cleanly rather than silently dropping the connection without retry.
- For **STCP**, run a periodic keepalive timer (e.g., every 15s of TX idle) that writes `0x00000000` so NATs and peer idle timers do not tear down quiet links.

---

## 2. UDPCL (`draft-ietf-dtn-udpcl-04`) vs Raw UDP

### 2.1 Mode Selection and First-Octet Dispatch

| Mode | Wire Format | Segmentation | Multicast |
| :--- | :--- | :--- | :--- |
| **Raw UDP** | Raw BPv7 CBOR bundle (`0x80..=0x9f` definite/indefinite array) directly in UDP payload | None (hard limit `<= 65,535` bytes, practically `<= path MTU` to avoid IP fragmentation) | Unicast only in standard implementations |
| **UDPCL (`draft-ietf-dtn-udpcl-04`)** | 1st-octet dispatch: `0x80..=0x9f` = unframed BPv7 (`TransferItem::Single`); `0xa0..=0xbf` = CBOR `ExtensionMap` + payload (`Single` or `Segmented`) | Supported via `TransferItem::Segmented` (`transfer_id`, `offset`, `total_length`, fragment) | Supported (IPv4 and IPv6 multicast group join) |

**First-octet dispatch rule**:
- Peek/inspect byte `0` of every incoming UDP datagram:
  - `0x80..=0x9f`: BPv7 array major type 4 — deliver directly as a complete unsegmented bundle.
  - `0xa0..=0xbf`: CBOR map major type 5 (`ExtensionMap`) — decode UDPCL extensions (`TransferItem::Single` or `TransferItem::Segmented`) before extracting or reassembling the bundle.
  - Any other major type: drop datagram and increment malformed-packet counter.

### 2.2 Segmentation, Reassembly, and `transfer_id` Hygiene

When implementing `UDPCL` segmentation (`TransferItem::Segmented`):

1. **Persistent `transfer_id` across bundles**: Never instantiate a fresh sender state (resetting `transfer_id = 0`) per bundle. Maintain a monotonically increasing `transfer_id` counter (per destination or per sender instance) across the lifetime of the CLA so concurrent or back-to-back segmented transfers never collide at the receiver.
2. **Missing-interval reassembly (`BTreeMap<u64, u64>`)**: Track missing byte ranges per `(peer, transfer_id)` in an ordered interval map (`start_offset -> end_offset`) rather than a per-byte bitmap or unbounded segment list. On each incoming segment `[offset, offset + len)`:
   - Validate `offset + len <= total_length` and `total_length <= max_bundle_size`.
   - Split or trim overlapping/adjacent intervals in the `BTreeMap`.
   - When the interval map becomes empty, emit the reassembled bundle and record the `transfer_id` in `concluded_transfers`.
3. **$O(\log n)$ timeout tracking**: Maintain a priority queue or ordered index `(expiry_timestamp, transfer_key)` alongside the reassembly table so expired incomplete transfers can be evicted in $O(\log n)$ time without scanning the entire reassembly map.
4. **Bounded pruning of `concluded_transfers`**: Never let `concluded_transfers` (used to ignore late duplicate segments of an already-completed transfer) grow without bound. Cap it with an LRU cache or time-based ring buffer (e.g., evict entries older than `2 * reassembly_timeout` or beyond `MAX_CONCLUDED_ENTRIES`).
5. **RX loop handling `Ok(None)` on intermediate segments**: A reassembler returns `Ok(None)` when a valid intermediate segment is stored and the bundle is not yet complete. The RX task **must continue looping** on `Ok(None)`—never treat `None` as EOF or exit the receive loop.

### 2.3 Multicast, Dual-Stack Sockets, and Software Rate Pacing

- **Persistent dual-stack sockets**: Avoid binding an ephemeral `0.0.0.0:0` socket per `send` call. Reuse persistent IPv4/IPv6 sockets (with DNS caching for hostnames) and configure multicast TTL, loop-back, and interface selection explicitly when joining IPv4/IPv6 multicast groups.
- **Software rate pacing**: Because UDP has no built-in congestion control, a fast sender can overflow local OS buffers or saturate slow RF/WAN links. Implement token-bucket or `balance_due` micro-sleep pacing based on a configured per-neighbor `xmit_rate` (bytes/sec):
  ```text
  tx_duration = payload_bytes / neighbor_xmit_rate
  balance_due = max(0, next_tx_time - now)
  if balance_due > 0: async_sleep(balance_due)
  next_tx_time = max(now, next_tx_time) + tx_duration
  ```
- **MTU awareness**: Default maximum UDPCL segment size to safe path MTU bounds (e.g., `<= 1200–1400` bytes for WAN/tunnel links) to prevent IP-layer fragmentation, where losing a single IP fragment drops the entire UDP datagram.
