# BIBE and File-CLA Implementation Guide

This reference covers **Bundle-in-Bundle Encapsulation (BIBE)** and **File-CLA (Filesystem Spooling)**, including wire-interoperability hazards, recursion guards, atomic file I/O, and error isolation.

---

## 1. BIBE (Bundle-in-Bundle Encapsulation)

BIBE treats the BPA itself as a Convergence Layer by encapsulating an inner BPv7 bundle inside an outer BPv7 Administrative Record bundle.

### 1.1 Wire Interoperability Alert Matrix

Production BPv7 implementations **do not agree** on a single BIBE wire format. Before writing a codec, verify which peer dialect(s) you must interoperate with:

| Implementation | Admin Record Type Code | CBOR Payload Structure | Custody Transfer (CT) |
| :--- | :--- | :--- | :--- |
| **`ION-DTN`** (`bibe`) | **`7`** (`BP_BIBE_PDU`) and **`8`** (`BP_BIBE_SIGNAL`) | ION-specific BIBE PDU and Custody Signal range aggregation | **Yes** (`bibeclo` tracks `xmitId`, retransmits every 1s, aggregates `BP_BIBE_SIGNAL`) |
| **`uD3TN`** (`bibe`) & **`dtn-android-messenger`** (`BibeCodec`) | **`64443`** (`draft-ietf-dtn-bibect-05`) | **3-element CBOR array**: `[transmission_id, retransmission_time, bstr(inner_bundle)]` | No (`tx_id = 0`, `retx_time = 0`) |
| **`Hardy`** (`hardy-bibe`) | **`64443`** (`draft-ietf-dtn-bibect-05`) | **4-element CBOR array**: `[0, 0, 0, bstr(inner_bundle)]` | No (fields zeroed) |

**Interoperability safeguards**:
- **Strict vs tolerant RX**: When targeting `draft-ietf-dtn-bibect-05` peers, encode the standard 3-element array `[tx_id, retx_time, bstr]` by default, and consider supporting 4-element arrays behind an explicit compatibility flag if interoperating with `Hardy`.
- **Separate `ION-DTN` dialect**: Do not assume admin record `64443` will interoperate with `ION-DTN` (`7`/`8`); implement `ION-DTN` BIBE only if Custody Transfer or ION-specific tunneling is explicitly required.
- **Keep `tx_id = 0` when CT is unimplemented**: If your engine does not maintain Custody Transfer retransmission state, always set `transmission_id = 0` and `retransmission_time = 0` so peers do not expect `BP_BIBE_SIGNAL` or custody ACKs.

### 1.2 Architectural Integration Patterns

Choose the integration pattern that matches your BPA architecture:

1. **In-process `Cla + Service` bridge (recommended for modular BPAs)**:
   - Register a `BibeCla` (private/virtual peer address, e.g., `bibe:<gateway_eid>`) for outbound encapsulation and a `DecapService` (local admin/service endpoint) for inbound decapsulation.
   - Outbound: `BibeCla::forward()` wraps the inner bundle in an outer administrative record addressed to `<gateway_eid>` and dispatches it back into the BPA.
   - Inbound: `DecapService::on_deliver()` unwraps the inner bundle bytes and injects them into the BPA's ingress path.
2. **Two-BPA IPC split (recommended for strict privilege/layer separation)**:
   - Run an upper BPA and a lower BPA connected via an external application/CLA protocol (e.g., `uD3TN` `cla_bibe` over `AAP 2.0`).
3. **Inline pipeline (mobile/embedded)**:
   - Handle `bibe:<gw>` directly in the outbound dispatcher and unwrap inline in the engine's receive pipeline (`onBundleReceived`).

### 1.3 Recursion Guard and Transactional ACK Coupling

- **Bounded nesting (`MAX_BIBE_DEPTH`)**: A malicious or misconfigured peer can send deeply nested BIBE-in-BIBE bundles, causing stack overflow or CPU amplification. Pass a `depth` counter through the decapsulation path and reject any bundle exceeding `MAX_BIBE_DEPTH` (e.g., `3`).
- **Transactional outer ACK coupling**:
  - **Valid inner bundle, transient BPA failure** (e.g., storage full or queue busy): Return a **transient error** from the decapsulation handler so the BPA/CLA retries delivery later rather than dropping the outer bundle.
  - **Malformed outer BIBE record or rejected inner bundle** (permanent failure): Consume/ACK the outer bundle and log a warning so the peer does not enter an infinite retransmission loop.
  - Only signal final delivery/ACK of the outer bundle *after* the inner bundle has been durably accepted by the BPA (unless intentionally dropping a permanently malformed inner bundle).

---

## 2. File-CLA (Filesystem Spooling)

File-CLA exchanges bundles via shared directories (sneakernet, external radio scripts, air-gapped transfers, or Android Storage Access Framework).

### 2.1 RX Detection: `watch-before-sweep` vs Reactive Polling

| Target Platform | Recommended RX Strategy | Why |
| :--- | :--- | :--- |
| **Desktop / Server / Edge (POSIX)** | **Watch-before-sweep**: Start a debounced filesystem watcher (e.g., 1s debounce) *first*, then run an initial directory scan (`read_dir`) | Starting the watcher before the initial sweep closes the race window where a file arrives during startup and is missed |
| **Mobile (Android SAF / battery-constrained)** | **Reactive polling** (`DocumentsContract` cursor query on wake/timer) | OS-managed SAF URIs do not support POSIX `inotify`; polling on engine wakeups avoids draining battery |

### 2.2 Atomic TX Writes and Bounded RX Reads

- **Atomic TX writes**: Never write directly to the final filename in the peer's inbox—a concurrent reader will observe a partial file.
  1. Write the bundle to a hidden or temporary file in the same filesystem/directory (e.g., `.bundle_<id>.tmp`).
  2. Flush and `fsync` the file descriptor.
  3. Atomically `rename` to the final `.bundle` filename.
  4. **SAF fallback**: If a virtual filesystem (such as Android SAF) rejects cross-name `renameTo()`, write to a temporary document and copy/rename via provider APIs, or use an explicit `.part` suffix ignored by the RX filter until renamed.
- **Canonical-path guard**: Always canonicalize configured spool paths and verify that resolved filenames stay inside the configured `inbox`/`outbox` root to prevent path traversal.
- **Bounded chunked RX reads**: Check file metadata size against `max_bundle_size` before reading, and stream or read in bounded chunks rather than slurping arbitrary-sized files into memory.

### 2.3 Error Isolation and Optional Framing

- **Prevent infinite re-parse loops on corrupt files**:
  - **Quarantine directory (server/edge)**: Move permanently malformed or policy-rejected files to `outbox/refused/` (or `failed/`). Leave transient-error files in place for retry.
  - **Failure signature cache (read-only or restricted FS)**: If moving files is not permitted, cache `(mtime, len)` (or content hash) in a bounded `failedFileSignatures` set so unchanged corrupt files are skipped until modified.
  - **Delete only on success**: Delete an ingested RX file **only** after the BPA confirms durable acceptance (`onBundleReceived == true`).
- **Optional Framing (`len + dual CRC32`)**:
  - Raw bundle files (`.bundle` containing pure BPv7 CBOR) are simplest for external tools and scripts.
  - When operating over unreliable media or shared providers without atomic `rename` (like `ION-DTN` `bpv7/file/`), wrap each file in a 12-byte overhead frame:
    ```text
    [ length: 4B BE ] [ CRC32(length): 4B ] [ bundle_bytes: length B ] [ CRC32(bundle_bytes): 4B ]
    ```
    Verify both CRCs before passing `bundle_bytes` to the BPA codec.
