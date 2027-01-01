# BPv7 Architectural Archetypes and Trade-Offs

This reference summarizes the six architectural archetypes observed across production BPv7 implementations and when to choose each.

## 1. Shared-Memory Multi-Process / Flight Software (`ION-DTN` style)

- **Structure**: Independent OS processes (or RTOS tasks) attaching a shared transactional heap (`SDR`) and volatile shared-memory index (`PSM`), passing zero-copy payload descriptors (`ZCO`) via shared-memory lists and semaphores.
- **Strengths**: Deterministic bounded memory pools; strict inbound vs outbound accounting prevents congestion starvation; true zero-copy across deep protocol stacks; crash-recoverable undo logs.
- **Weaknesses**: Single coarse transaction lock creates multi-core contention; zero memory isolation between applications and BPA; process explosion; rigid compiled-in routing cascades.
- **Use when**: Building flight software or hard real-time RTOS nodes requiring deterministic static pools and crash-safe undo transactions.

## 2. Single-Actor Message-Passing Microkernel (`uD3TN` style)

- **Structure**: One single-threaded Bundle Processor owns the FIB, agent registry, and in-flight state, communicating with CLA RX/TX tasks and external control/storage agents over bounded queues and a uniform binary/Protobuf IPC (`AAP 2.0`).
- **Strengths**: Lock-free core BPA; clean Data Plane (`FIB`) vs Control Plane (`BDM`) split allowing routing and even SQLite storage (`Storage-as-a-CLA`) in external processes/languages; streaming low-RAM codec.
- **Weaknesses**: Single BP thread can bottleneck on synchronous agent callbacks or queue timeouts; single external BDM creates head-of-line blocking; manual memory/refcount discipline in C.
- **Use when**: Building an embedded C gateway or minimal node where externalizing routing experimentation in Python/Rust is a priority.

## 3. Spool-Centric Typestate Pull Pipeline (`picoD3TN` style)

- **Structure**: A passive `Spool` sits at the center; independent async tasks (`dispatcher`, `router`, `forwarder`, CLAs, `AAPv2`) pull work from it. Each pull returns a linear consumable handle (`DispatchBundle`, `RouteBundle`, `ForwardBundle`, `TransmitBundle`, `LocalBundle`).
- **Strengths**: Compile-time state-machine safety via linear types; RAII `Drop` re-queues bundles automatically if a task cancels or panics; virtual copies (`Arc` + refcount) avoid payload duplication; no CLA vtable/registry boilerplate; runs on both `no_std` Embassy MCUs and Tokio.
- **Weaknesses**: Naive single-mutex spool with global `notify_waiters()` causes thundering-herd wakeups under high concurrency; requires careful design to add persistent flash/disk spooling and lazy payload loading.
- **Use when**: Building a modern `no_std` Rust engine for microcontrollers, space edge nodes, or lightweight async daemons.

## 4. Library-First Trait-Decoupled Async Engine (`Hardy` style)

- **Structure**: An embeddable BPA library composed via a builder from orthogonal traits (`MetadataStorage`, `BundleStorage`, `Rib`, `Cla`, `Service`/`Application`, `RoutingAgent`, `KeyProvider`, `FilterPack`), with unified local/gRPC proxy registration.
- **Strengths**: Zero global singletons (trivial multi-node in-process testing); offset-indexed wire codec preserving unknown blocks bit-exact; atomic CAS `BundleStatus` + `OfferOutcome` + `RibSnapshot` eliminating concurrency races; `ArcSwap` lock-free RIB reads; hybrid memory/disk spill channels.
- **Weaknesses**: Heap/trait-object (`Arc`, `Box<dyn Trait>`) overhead is too heavy for tiny MCUs (`< 256 KB RAM`); requires disciplined wiring to avoid builder reference cycles.
- **Use when**: Building a general-purpose, high-throughput, extensible BPv7 engine for servers, desktops, gateways, or radio stations.

## 5. Pragmatic Strategy-Actor Daemon (`dtn7-rs` style)

- **Structure**: Monolithic async daemon using global singletons (`CONFIG`, `STORE`, `PEERS`, `CLAS`), an RFC 9171 retention-constraint projection (`BundlePack`), and actor channels for routing strategies and external WebSocket/JSON bridges.
- **Strengths**: Very fast to prototype new opportunistic routing algorithms (`Epidemic`, `SprayAndWait`, `Flooding`) and WebSocket integrations; clean retention-constraint semantics.
- **Weaknesses**: Global singletons break multi-node in-process testing and invite lock-order deadlocks; synchronous storage locks block async worker threads; frequent full-bundle cloning/re-encoding.
- **Use when**: Prototyping research routing algorithms quickly—**avoid** the global singleton and sync-lock patterns in any new production engine.

## 6. Mobile Database-as-State-Machine (`dtn-android-messenger` style)

- **Structure**: OS foreground service orchestrating reactive transport CLAs (`TCPCLv4`, `Bluetooth RFCOMM/CSCL-02`, `File-CLA`), persisting bundle state in SQLite/Room and payloads on disk, with pure-language routing/codec/BPSec cores.
- **Strengths**: Strong mobile radio resilience (per-peer exponential backoff, OS connection grace periods, proactive link fragmentation); strict transactional CLA ACK after BPSec + disk commit; clean unit-testable protocol core.
- **Weaknesses**: Coupling the BPA directly to UI screens and hardcoded app endpoints prevents hosting third-party DTN services; loading full payloads as byte arrays into managed heap limits max bundle size; missing disk quotas.
- **Use when**: Building mobile DTN apps—**keep** the radio resilience and transactional ACK boundary, **replace** the UI coupling with a generic Application Agent boundary.
