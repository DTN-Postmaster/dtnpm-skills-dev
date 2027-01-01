---
name: review-bpv7-architecture
description: >-
  Audits existing or proposed DTN BPv7 Bundle Protocol Agent (BPA) architectures, design documents, ADRs, and codebases in any language to detect anti-patterns, concurrency races, memory amplification, coupling defects, and security or reliability boundary flaws. Use when reviewing a BPv7 engine design, PR, or codebase.
---

# Reviewing a BPv7 Engine Architecture

Use this skill to perform a systematic architectural audit of a BPv7 engine (design doc, ADR, or codebase) in any programming language and for any target platform.

## 8-Axis Architectural Audit Procedure

Inspect the target architecture against each axis below and record concrete findings.

### 1. Global State and Multi-Instance Testability
- Check for process-wide singletons (`static`/`lazy_static`/global maps) holding `Config`, `Store`, `Peers`, `Routing`, or `CLAs`.
- Verify whether two or more independent BPA nodes can be instantiated and tested inside a single process without shared mutable state.

### 2. Concurrency, Locking, and Runtime Hygiene
- Flag any single global transaction lock serializing unrelated bundles across cores.
- Flag synchronous blocking I/O (disk flushes, full-table DB scans, blocking TCP `connect`/`write`) executed inside async worker threads.
- Flag coarse `notify_waiters()` broadcasts on a shared queue mutex (thundering-herd wakeups).

### 3. Lifecycle State Machine and Race Conditions
- Check if TTL expiration can delete a bundle while a CLA or AA is actively transmitting/delivering it (missing `*AckPending` / `defers_expiry` guard).
- Check for park-vs-poll missed wakeups when a bundle is parked in `Waiting` concurrently with a routing table update (missing `RibSnapshot` check).
- Check whether task cancellation, timeout, or panic leaves a bundle stuck in an in-flight state (missing RAII rollback or `#[must_use]` outcome).

### 4. Memory, Cloning, and Storage Sustainability
- Flag full-bundle cloning or CBOR re-encoding just to compute size, inspect headers, or fan out to multiple peers.
- Flag unbounded in-memory channels, queues, or wire-read allocations without explicit `max_bundle_size` ceilings.
- Check for payload BLOBs stored inside the metadata database, missing disk quotas/LRU eviction, or tombstones/dedup histories that grow forever without TTL pruning.

### 5. Control Plane vs. Data Plane Coupling
- Flag hardcoded routing cascades inside the forwarder that cannot be replaced or extended without modifying core engine code.
- Flag single-threaded or synchronous external-router bottlenecks that block the entire forwarding pipeline per bundle.

### 6. CLA Responsibility-Transfer and Link Resilience
- Verify the inbound ACK boundary: link-layer ACK (`XFER_ACK`, `ACK`) must never be sent before wire validation, BPSec verification, and durable persistence.
- Verify the outbound outcome boundary: bundles must not be deleted on enqueue to a driver before transport confirmation.
- Check for missing per-peer exponential backoff with jitter or missing session/idle timeouts on radio/mobile links.

### 7. Wire Codec and Extension Block Fidelity
- Check whether unknown extension blocks are re-encoded or dropped instead of preserved bit-exact (which breaks end-to-end BPSec signatures).
- Check whether stream parsing enforces definite-length bounds and rejects oversized frames before allocating.

### 8. Application Agent Decoupling and BPSec Integration
- Flag UI screens, app-specific endpoints, or domain logic hardcoded inside the BPA core.
- Check whether BPSec (RFC 9172/9173) is integrated with a clear key-provider abstraction, zeroized secrets, and configurable enforcement policies (`strict`, `warn`, `none`, BIB-only for amateur radio).

## Anti-Pattern Quick-Reference Table

| Anti-Pattern | Symptom | Failure Mode | Remediation |
| :--- | :--- | :--- | :--- |
| **Global Singletons** | Module-level `STORE`/`PEERS`/`CONFIG` globals | No multi-node unit tests, hidden coupling, lock-order deadlocks | Dependency injection / `BpaBuilder` instance |
| **Global Transaction Lock** | One mutex/lock wrapping all store/routing ops | Multi-core contention, async worker starvation | Per-bundle atomic CAS + lock-free RIB (`ArcSwap`) |
| **Full-Bundle Cloning** | `bundle.clone()` / `to_cbor()` per hop or fan-out | 2-3x RAM spikes, GC/allocator pressure | Refcounted `Bytes` + `(block -> Range<u64>)` offset index |
| **Premature CLA ACK** | Link ACK sent before BPSec verify & durable write | Silent bundle loss on crash or policy rejection | ACK strictly after `Accepted` commit |
| **Reaper vs. In-Flight Race** | Background TTL timer deletes any expired row | Dangling pointers / crash / lost ACKs mid-transfer | `*AckPending` states defer expiry; re-check at checkpoints |
| **Park-vs-Poll Race** | `Waiting` state without RIB version check | Bundles sleep until next unrelated event after route arrives | Capture `RibSnapshot` before dispatch; re-check after park |
| **Thundering Herd Wakeup** | `notify_waiters()` on shared queue mutation | All CLA/worker tasks wake and contend on one lock | Targeted per-CLA/per-stage channels or notifiers |
| **Unbounded Tombstones** | `Deleted` metadata never purged | Unbounded DB/RAM growth over node lifetime | Prune tombstones once `creation_time + lifetime` elapses |
| **BPA-to-UI Coupling** | UI DAOs or app endpoints inside BPA service | Cannot host other DTN apps without editing core | Dual-tier `Application` / `Service` trait by EID |

## Audit Output Format

Report findings ordered by severity (`Critical`, `Major`, `Minor`):
1. **Severity & Axis**: e.g., `[Critical] Axis 6 — Premature CLA ACK`.
2. **Location**: exact file/module/component or design section.
3. **Failure Scenario**: concrete race, OOM, deadlock, or data-loss path.
4. **Recommended Fix**: minimal architectural change aligned with `design-bpv7-engine`.
