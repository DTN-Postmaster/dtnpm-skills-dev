---
name: create-dtnpm-cla
description: >-
  Guides creation of a Convergence Layer Adapter (`dtnpm-cla-*`) from `template-dtnpm-cla`, implementing `hardy_bpa::cla::Cla`, bounded async `Driver` channels, peer resolution, gRPC/UDS BPA registration (`--token-file`), and opt-in unauthenticated safety switches. Use when creating or extending a transport CLA for radio, UDP, serial, or KISS links.
---

# Creating a Convergence Layer Adapter (`dtnpm-cla-*`)

This skill describes creating a BPv7 Convergence Layer Adapter (CLA) compatible with the Hardy BPA and `dtnpm`, starting from `template-dtnpm-cla`.

## Architecture of a `dtnpm-cla-*` CLA

A CLA lives in its own repository (`dtnpm-cla-<protocol>`) and follows either the `lib.rs` + `main.rs` hybrid pattern (standalone gRPC/UDS daemon + embedded library) or the library-only embedded pattern (e.g., `dtnpm-cla-cscl-bluetooth` embedded in `dtnpm` via `cla-bluetooth`, or `dtnpm-cla-aprs-kiss` embedded via `cla-aprs`, with no `[[bin]]` target):
- `src/cla.rs`: implementation of the `hardy_bpa::cla::Cla` trait (`on_register`, `on_unregister`, `forward`) plus control methods (`cla_init`, `register_peer`, `disconnect`, `close`, `peer_resolver`).
- `src/driver.rs`: asynchronous loop managing the physical/network link (UDP, TCP, KISS/TNC, serial, AX.25, ARQ, Bluetooth RFCOMM/SPP) via bounded `tokio::sync::mpsc` channels. Offload blocking dials to `TaskPool` so the driver event loop never stalls.
- `src/config.rs`: TOML/YAML configuration schema with strict parameter validation and explicit opt-ins.
- `src/error.rs`: typed error enum (`thiserror`) without panics.
- `src/main.rs`: standalone daemon connecting to the BPA via `GrpcBpaClient::with_auth` / `BpaClient::as_registration` (omit for library-only embedded CLAs).

For reliable bidirectional byte-stream transports (Mercury ARQ, Bluetooth RFCOMM/SPP, hardware-flow-controlled UART), reuse the shared `dtnpm-cscl` crate (`draft-f4jxq-dtn-cscl-02`: COBS framing, CRC-16/CCITT-FALSE, `CsclConfig`, and `CsclSession`).

## Instantiation Steps

### 1. Duplicate `template-dtnpm-cla`

```bash
cp -r ../template-dtnpm-cla dtnpm-cla-<protocol>
cd dtnpm-cla-<protocol>
rm -rf .git target
git init -b main
```

Update `Cargo.toml` (`package.name`, `[lib]`, `[[bin]]`) and `src/main.rs`.

### 2. Implement the `Cla` Trait (`src/cla.rs`)

- Keep the core fields: `config: ClaConfig` and `inner: Arc<RwLock<Option<ClaInner>>>` (storing `Arc<dyn Sink>`, `Arc<TaskPool>`, `mpsc::Sender<DriverCommand>`, and `JoinHandle<()>`).
- **`cla_init(&self) -> ClaInit`**: set `address_type`, `lane_count` (`NonZeroU32`), and `max_bundle_size` (`NonZeroU64`).
- **`on_register` / `on_unregister`**: cleanly start / stop the `Driver` task via a bounded command channel.
- **`forward`**:
  - Read the bundle stream in a bounded manner (`buffer_stream(stream, total_len)` with strict check <= `max_frame_size` / `max_bundle_size`).
  - Send to the driver with `tokio::time::timeout` to prevent indefinite blocking of the BPA, then return `ForwardBundleResult`.
- **Reception**: the driver delivers incoming bundles to the BPA via `sink.dispatch(node_id, Some(&cla_addr), &mut bundle_data).await`.

### 2b. CLA Lifecycle, Backoff & Config Invariants (`dtnpm/adr/0026-cla-lifecycle-invariants-and-lossless-config-persistence.md`)

Every CLA and its `dtnpm` integration must enforce these seven invariants:
1. **Exponential Backoff with Jitter**: Retry every failed transport/modem connection and every failed peer dial (continuous, scheduled windows, and manual `open-window`) using exponential backoff with jitter. Reset backoff on successful connection and on pause/disable; support optional `max_retries` where applicable, and stop retries unconditionally when a bounded scheduled window expires.
2. **Disable/Enable (Persist-First)**: Persist `enabled` changes atomically first (`.tmp` `0600` -> `fsync` -> `rename`) before mutating runtime state; abort without runtime changes if disk persistence fails. Disabling a CLA sets only `cla.enabled = false` and preserves individual `peer.enabled` flags.
3. **Pause/Resume (Runtime-Only)**: `PAUSED_BY_USER` is strictly runtime-only and must never modify the configuration file.
4. **Immediate Abort & Full Silence**: Both `DISABLED` and `PAUSED_BY_USER` must immediately abort active TX/sessions (protecting radio hardware), stop outbound dials/schedules, and reject inbound connections.
5. **Lossless Config Persistence (`toml_edit`)**: All runtime TOML config mutations must patch in-place with `toml_edit` (never `toml::Value` / `serde` re-serialization) to preserve user comments and formatting. `config.toml` is canonical; `.yaml` hot-writes are legacy best-effort and must emit a `warn!`.
6. **CLA-to-Peer Cascading & In-Place Structure Reuse**:
   - Aborting, pausing, or disabling a CLA cascades immediately to all its peers (abort sessions, reset backoff, stop coordinators, withdraw BPA peer routes). `Resume CLA` clears `PAUSED_BY_USER` on the CLA and all enabled peers (keeping `peer.enabled = false` peers disabled).
   - Never drop, unregister, or reinstantiate `Cla`, `Driver`, `ObservedCla`, BPA `Sink`, `ContactCoordinator`, or peer state slots on lifecycle toggles. Pre-instantiate `enabled = false` CLAs dormant in `DISABLED` at boot so the first Enable follows the exact same path. (Structural edits/deletions remain separate `409 SESSION_ACTIVE_LOCK`-guarded operations.)
7. **Schedule & One-Shot Startup (Mid-Window Catch-Up)**: At daemon startup, scheduled and one-shot CLAs register dormant structures and enter `IDLE_SCHEDULED` / `IDLE_MANUAL` (no dials, no modem subprocess) unless startup occurs strictly inside an active window (**mid-window catch-up** for the remaining duration). Only continuous/always-on CLAs start unconditionally at boot.

### 3. Network, RF, and Default Authentication Security

Every new CLA must adhere to the ecosystem's safeguards:
- **Bounded channels and buffers**: never use `mpsc::unbounded_channel()`, nor allocate based on a wire-read length without an explicit ceiling (`max_frame_size` / MTU / max segment size).
- **Anti-spoofing / address migration (IP/UDP links)**:
  - Disable dynamic learning or unauthenticated IP migration by default (`allow_ip_migration = false` by default per peer).
  - If an unauthenticated mode exists for development or already-encrypted links (WireGuard/VPN), require an explicit opt-in (e.g., `--allow-unauthenticated-udp` or `--allow-unauthenticated-bps-opt-in`) accompanied by a clearly visible `warn!` log.
- **Amateur radio identification (RF / KISS / AX.25 / ARQ links)**:
  - Require the local callsign (`callsign` / `--require-callsign`) by default; only allow unidentified RF traffic via an explicit opt-in (`--allow-unidentified-rf` pattern used in `dtnpm-cla-hqfbp-kiss` and `dtnpm-cla-mercury-arq`).
- **Bluetooth RFCOMM / SPP links (`dtnpm-cla-cscl-bluetooth`)**:
  - Require link-layer pairing/authentication (`require-authentication = true` by default).
  - Cap concurrent active sessions (`max-sessions`) and evict non-static peer state on disconnect.
  - Install `libdbus-1-dev` and `pkg-config` in Ubuntu CI workflows when depending on `bluer`.
- **APRS / AX.25 KISS gateways (`dtnpm-cla-aprs-kiss`)**:
  - Require local callsign identification, enforce anti-echo, `ack`/`rej` filtering, bounded deduplication, and shared RF leaky-bucket pacing before bundle admission.
  - Gate unauthenticated RF-to-BPv7 translation behind a dedicated fail-closed pre-bundle Rego policy (`package dtn.aprs.ingress` with `#[serde(deny_unknown_fields)]`), strictly separated from `dtn.routing`, with non-bypassable Rust anti-amplification ceilings (`max-spray-quota`, `max-lifetime-secs`, `max-hop-limit`).
  - Never sign unauthenticated inbound RF frames with the local station's outbound BPSec key (keep them `AuthStatus::Unsigned` for `VerifyPolicy::Warn` / `Strict` honesty).
- **Session & FSM (ARQ/LTP links)**:
  - Bound the maximum number of active sessions and the lifetime of an orphaned session to prevent memory exhaustion (DoS) attacks.

### 4. gRPC / UDS Authentication to the BPA (`src/main.rs`)

- Support `--socket` / `DTN_HDY_SOCKET` for Unix Domain Socket.
- Support `--token-file` / `DTN_HDY_TOKEN_FILE` with priority over `--token`.
- Document protocol decisions and security trade-offs in `adr/`.

### 5. Recommended Fuzzing

For any CLA parsing binary frames (SDNV, KISS, HDLC, protocol headers), create a `cargo-fuzz` target in `fuzz/fuzz_targets/` feeding arbitrary bytes (`&[u8]`) directly to the decoder to verify the absence of panics, arithmetic overflows, and infinite loops.

### 6. Integration into `dtnpm`

When the CLA is ready to be embedded in the unified binary:
- Add a feature `cla-<protocol> = ["node", "dep:dtnpm-cla-<protocol>"]` in `dtnpm/Cargo.toml`.
- Wire its configuration under `[[clas]]` in `dtnpm`.

### 7. Ecosystem & Release Checklist

Whenever a new CLA repository is created or integrated:
- Add the new repository to the GitHub organization profile `.github/profile/README.md` (`DTN-Postmaster/.github`) under **Ecosystem Repositories** (and update **Deployment Profiles** if included in `desktop` or other profiles).
- Register the repository in `dtnpm/scripts/release.sh` if it participates in coordinated releases.
- Update `dtnpm/README.md`, `dtnpm/AGENTS.md`, and operator/developer skills (`dtnpm-skills`, `dtnpm-skills-dev`).

## Mandatory Verification

```bash
./scripts/install-hooks.sh
cargo fmt --all -- --check
cargo clippy --workspace --lib --bins -- -D warnings -D clippy::unwrap_used -D clippy::panic
cargo test --all-targets
./scripts/check-security.sh --strict
```
