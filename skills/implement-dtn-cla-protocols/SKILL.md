---
name: implement-dtn-cla-protocols
description: >-
  Guides language- and platform-agnostic implementation of DTN BPv7 Convergence Layer Adapters (MTCP/STCP, UDPCL draft-04 and raw UDP, Bundle-in-Bundle Encapsulation/BIBE, and File-CLA filesystem spooling) with wire-interoperability safeguards, bounded memory, and transactional ACK boundaries. Use when implementing, porting, or auditing any of these CLA transports across server, edge, mobile, or MCU/RTOS targets.
---

# Implementing DTN CLA Protocols

Use this skill to implement, port, or audit non-TCPCL Convergence Layer Adapters (CLAs) in any RFC 9171 BPv7 engine, regardless of programming language or target platform (server, edge, mobile, or MCU/RTOS).

## Step 1 — Select the CLA Protocol and Reference Guide

Match your link characteristics and peer ecosystem against the protocol matrix before writing codec or transport code:

| Protocol / Variant | Framing & Transport | Reliability & Segmentation | Target Use Cases | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **MTCP** (`draft-ietf-dtn-mtcpcl-01`) | CBOR definite byte-string (`major type 2`) over TCP | Stream-reliable via TCP; no CLA ACK or segmentation | Minimalist TCP links, `uD3TN`, `picoD3TN`, `dtn7-rs`, `Hardy` interop | [mtcp-and-udpcl.md](./references/mtcp-and-udpcl.md) |
| **STCP** (Simple TCP) | 4-byte big-endian length (`0x00000000` keepalive) over TCP | Stream-reliable via TCP; keepalive-aware | `ION-DTN` (`stcpcli`/`stcpclo`) and `uD3TN` (`CLA_MTCP_ION_STCP_COMPATIBILITY`) | [mtcp-and-udpcl.md](./references/mtcp-and-udpcl.md) |
| **Raw UDP** | Unframed BPv7 CBOR directly in UDP datagram (`<= 65,535 B`) | Best-effort unicast; no segmentation | Low-overhead LAN/tunnel hops (`ION-DTN udp`, `dtn7-rs udp`) | [mtcp-and-udpcl.md](./references/mtcp-and-udpcl.md) |
| **UDPCL** (`draft-ietf-dtn-udpcl-04`) | 1st-octet CBOR dispatch (`0x80..=0x9f` raw vs `0xa0..=0xbf` `ExtensionMap`) | Best-effort unicast or IPv4/IPv6 multicast + CLA segmentation | Segmented datagrams, multicast fan-out (`picoD3TN udpcl`) | [mtcp-and-udpcl.md](./references/mtcp-and-udpcl.md) |
| **BIBE** (Bundle-in-Bundle) | Outer BPv7 Administrative Record (`7`/`8` or `64443`) | Optional Custody Transfer (`ION-DTN`); outer-bundle encapsulation | Tunneling, DTN-over-DTN routing, custody domains | [bibe-and-file-cla.md](./references/bibe-and-file-cla.md) |
| **File-CLA** (Filesystem Spool) | Raw bundle files or `len + dual CRC32` framing in spool directories | Atomic `.tmp` -> `rename` durability; quarantine/cache on error | Sneakernet, external-tool bridges, Android SAF, air-gapped drops | [bibe-and-file-cla.md](./references/bibe-and-file-cla.md) |

## Step 2 — Enforce Cross-Cutting Implementation Rules

Every CLA implementation must satisfy these five invariants regardless of protocol:

1. **Cap untrusted wire lengths before allocating**: Never allocate a receive buffer directly from a peer-supplied CBOR bstr length, 4-byte STCP header, or file size. Enforce an explicit configurable `max_bundle_size` (and `max_segment_size` for UDPCL) before reserving memory, and close or quarantine peers that exceed it.
2. **Stream or chunk large payloads without full-bundle buffering**: Prefer incremental framing and chunked I/O (or zero-copy scatter/gather) so multi-megabyte bundles do not spike heap usage or trigger OOM on constrained edge/MCU nodes.
3. **Never run blocking I/O on async executor worker threads**: If using an async runtime, use async sockets/files or offload blocking operations (such as synchronous filesystem `fsync`/SAF or legacy socket calls) to a dedicated blocking pool.
4. **Couple link-layer acceptance to durable BPA handoff**: Do not delete a spooled file, acknowledge a custody signal, or report `TransferOutcome::Success` until the bundle has been decoded, policy-checked, and durably accepted by the BPA (or written atomically to the outbound medium).
5. **Verify wire-format compatibility explicitly**: BIBE admin record codes/arities and MTCP vs STCP framing differ across production engines (`ION-DTN`, `uD3TN`, `picoD3TN`, `Hardy`, `dtn7-rs`, `dtn-android-messenger`). Declare and test the exact wire dialect supported by your CLA.

## Step 3 — Implement Protocol Specifics

- For **MTCP**, **STCP**, **Raw UDP**, and **UDPCL (`draft-ietf-dtn-udpcl-04`)**, follow [mtcp-and-udpcl.md](./references/mtcp-and-udpcl.md).
- For **BIBE** and **File-CLA**, follow [bibe-and-file-cla.md](./references/bibe-and-file-cla.md).
