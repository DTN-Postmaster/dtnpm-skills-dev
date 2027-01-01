---
name: design-bpv7-engine
description: >-
  Guides software architecture design for a new RFC 9171 DTN BPv7 Bundle Protocol Agent (BPA) in any programming language and for any target platform (server, desktop, gateway, mobile, edge, or MCU/RTOS). Use when scaffolding, designing, or re-architecting a BPv7 engine, choosing concurrency, storage, routing, CLA, Application Agent, or BPSec boundaries.
---

# Designing a BPv7 Engine

Use this skill to architect a clean, resilient, and extensible RFC 9171 Bundle Protocol Version 7 (BPv7) Bundle Processing Agent (BPA) from scratch or during a major refactor, regardless of implementation language or hardware target.

## Step 1 — Define Target Profile and Select Architectural Archetype

Choose the primary archetype matching your resource and deployment constraints before writing interfaces. See [archetypes-and-tradeoffs.md](./references/archetypes-and-tradeoffs.md) for the full trade-off matrix derived from production BPv7 engines (`ION-DTN`, `uD3TN`, `picoD3TN`, `Hardy`, `dtn7-rs`, `dtn-android-messenger`).

| Target Profile | Recommended Archetype | Concurrency & Memory Model |
| :--- | :--- | :--- |
| **MCU / RTOS (`< 256 KB RAM`, no OS or RTOS)** | **Spool-Centric Pull Pipeline** (async `no_std`) or **Single-Actor Microkernel** (C) | Zero-lock single-owner event loop or `Spool` with linear handles + streaming/callback CBOR codec + fixed memory pools |
| **Edge / Space Node (constrained Linux or Cortex-M)** | **Spool-Centric Pull Pipeline** + externalized control plane | `Arc`/refcounted immutable bundles, lazy payload `load()`, `embedded-io`/async abstraction, external BDM or static FIB |
| **Server / Gateway / Desktop / Radio Station** | **Library-First Trait-Decoupled Async Engine** | Explicit `BpaBuilder` instance, lock-free RIB (`ArcSwap`/RCU), atomic CAS state machine, split metadata/blob storage, local/RPC extension parity |
| **Mobile (`Android` / `iOS`)** | **Library-First Core + OS-Reactive Service Shell** | Pure-language protocol/routing core decoupled from OS lifecycle; durable DB state machine + filesystem payloads; strict power/radio backoff |

## Step 2 — Apply the 10 Language-Agnostic Design Principles

1. **Design library-first with zero global singletons**: Encapsulate all node state (`Config`, `Store`, `Rib`, `ClaRegistry`, `ServiceRegistry`) in an explicit engine instance constructed via dependency injection / builder. This enables deterministic multi-node in-process integration tests.
2. **Isolate the CBOR/BPv7 wire codec and index blocks by byte offsets**: Keep the codec independent of OS/runtime (`no_std`-capable if targeting embedded). Retain the wire buffer as a reference-counted byte slice with a `(block_number -> byte_range)` index so unknown extension blocks and CRCs stay bit-exact without re-encoding.
3. **Split metadata storage from immutable payload storage**: Routing, scheduling, deduplication, and TTL expiration must query an indexed metadata store (SQLite, Postgres, or in-memory index) without loading multi-megabyte payloads. Load payloads lazily (`BundleRef::load()`).
4. **Model the bundle lifecycle as an atomic state machine with linear/RAII handles**: Replace ad-hoc boolean flags with explicit atomic compare-and-swap (CAS) status transitions. Protect in-flight bundles from the TTL reaper using `*AckPending` states (`defers_expiry`), and use consumable/RAII handles so cancelled or panicked tasks never leak bundle state.
5. **Separate a lock-free Data Plane from a pluggable Control Plane**: The forwarding path must read a snapshot-versioned `FIB`/`RIB` without locks or IPC hops. Feed it from interchangeable routing agents (static, CGR, Rego, mesh, or external RPC/BDM). Capture a `RibSnapshot` version before parking unroutable bundles to close park-vs-poll races.
6. **Bound all memory and queues with admission control and hybrid spill**: Never use unbounded channels or allocate from untrusted wire lengths. Separate inbound and outbound admission accounting so egress congestion cannot starve ingress, and spill congested queues from memory to disk automatically.
7. **Unify in-process and out-of-process extensions behind one contract**: Expose the same registration abstraction (`Sink` as a lifetime token—dropping it unregisters and cleans up) whether a CLA, Service, or Routing Agent runs in-process or over IPC (UDS/gRPC/Protobuf). For MCU/edge targets, prefer pull-based CLA tasks with composable framing layers.
8. **Enforce a transactional CLA responsibility-transfer boundary**: A receiving CLA must only emit link-layer ACK (`XFER_ACK`, CSCL `ACK`) *after* wire decoding, BPSec policy verification, and durable atomic commit. Distinguish permanent rejections (accept-and-drop internally to stop retransmit storms) from transient failures. Track outbound transport `TransferOutcome` before releasing retention.
9. **Provide a dual-tier Application Agent decoupled from UI/business logic**: Offer a high-level `Application` API (decrypted payload streams per EID) and a low-level `Service` API (raw BPv7 bundles for system services like BIBE or routing). Never hardcode UI screens or app-specific endpoints inside the BPA core.
10. **Make BPSec (RFC 9172/9173) and fragmentation first-class pipeline citizens**: Integrate a `KeyProvider` and lazy/memoized decrypting reader shared across filters and delivery, plus dedicated `AduFragment` reassembly states. Support configurable policies (`strict`, `warn`, `none`, and BIB-only cleartext mode for amateur radio compliance).

## Step 3 — Design the 7 Core Module Boundaries

Verify every boundary contract using [state-machine-and-boundaries.md](./references/state-machine-and-boundaries.md):

1. **Wire Codec & Extension Editor**: Streaming header validation, definite-length enforcement, offset indexing, bit-exact unknown-block preservation, per-hop block mutation (`PreviousNode`, `HopCount`, `BundleAge`).
2. **Security (BPSec)**: Pluggable key source by `(security_source_eid, operations)`, lazy block decryption with zeroization on drop, policy enforcement at ingress and before local delivery.
3. **Storage & Channels**: Split `MetadataStorage` (CAS `swap_status`, `tombstone_if`, crash recovery, expiry/waiting pollers) + immutable `BundleStorage` + hybrid memory/disk spill channels + bounded LRU/disk quotas.
4. **Dispatcher & State Machine**: Pre-drain header/RIB gate, claim-to-resolution handoff (`OfferOutcome`), TTL reaper respecting `*AckPending`, and `RibSnapshot` re-check on park.
5. **Control Plane (RIB / Routing / Filters)**: Lock-free read table, priority/specificity matching, cycle-checked `Via`/`ForwardReplicate` resolution, and ordered `Verifier` / `Classifier` / `Rewriter` filter hooks.
6. **CLA Subsystem**: Bounded stream/segment ingress, outbound lane/queue handoff, peer lifecycle (`add_peer`/`remove_peer`, exponential backoff with jitter), and composable link framing.
7. **Application Agent (AA)**: EID registration, serialized per-service delivery channel, parking in `WaitingForService` when offline, and transport-agnostic local/IPC binding.

## Step 4 — Produce the Architecture Blueprint & Verification Checklist

Before writing engine code, produce and verify:
- [ ] **Component & Data-Flow Diagram (Mermaid)** showing threads/tasks, queues, storage split, and control/data plane separation.
- [ ] **Bundle Lifecycle State Diagram (Mermaid `stateDiagram-v2`)** covering ingress, dispatch, `*AckPending`, parking + `RibSnapshot`, fragmentation, and tombstone/reaper paths.
- [ ] **Concurrency & Ownership Table** proving zero global singletons, zero blocking I/O on async worker threads, and bounded memory under 100% link saturation.
- [ ] **Verification Plan**: in-process multi-node simulation tests (2+ independent BPA instances in one test process), crash-recovery tests, and codec/framing fuzzing targets.
