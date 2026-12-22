---
name: dtnpm-testing-and-fuzzing
description: >-
  Guides execution and authoring of unit tests, integration tests (`TestServerBuilder`, `iam_integration_test`, `bpsec_chat_files_test`), offline feature matrix checks, Playwright E2E UI tests, radio and ESP-NOW over-the-air KISS E2E simulation scripts (`dtnpm/examples/`), and `cargo-fuzz` targets. Use when validating changes, debugging CI, or running fuzzing campaigns.
---

# Testing, E2E Simulations, Playwright, and Fuzzing (`dtnpm`)

This skill brings together verified procedures for testing, coverage, E2E radio simulation, and fuzzing across the `dtn-postmaster` ecosystem.

## 0. Mandatory Test Authoring Policy (Non-Regression Gate)

No feature, UI change, or bugfix is complete without automated regression tests written and executed in the same task:
1. **Rust Features & Codecs**: Add unit tests for every new struct, parser, store, and exclusion rule, plus an end-to-end integration test covering every exposed HTTP route (`GET`/`POST`/`PUT`/`DELETE`) and DTN service endpoint (explicitly testing `dtn://`-only stations as well as `ipn:` where applicable).
2. **WebUI Changes**: Whenever a UI view, sub-tab, popover, or interactive control is added or modified, add or extend a Playwright E2E spec in `dtnpm-web-core/ui/tests/` asserting every rendered section and user flow, then run `pnpm build` and `pnpm test:e2e` (or `npx playwright test ...`).
3. **Bugfixes**: Always add a regression test that fails without the fix and passes with it.
4. **ADR Invariants**: Whenever an ADR supersedes an older behavior (e.g., ADR 16 replacing the background expiration reaper with synchronous LRU quota eviction), add both a runtime regression test and a deterministic static check in `scripts/check-adr-invariants.py`.
5. **CLA Lifecycle & Config Persistence (`dtnpm/adr/0026-cla-lifecycle-invariants-and-lossless-config-persistence.md`)**: Any change to CLA lifecycle, `ContactCoordinator`, or config persistence must include regression tests covering `toml_edit` comment/formatting preservation, persist-first rollback on I/O failure, runtime structure reuse across disable/enable & pause/resume (no reinstantiation), immediate TX abort & inbound rejection, CLA-to-peer cascading, exponential backoff with jitter + reset on connect/pause/disable, and dormant schedule/one-shot startup with mid-window catch-up.

## 1. Offline Rust Test Suite and Feature Matrix

All unit and integration tests must pass in offline mode (`--offline`).

### Standard Validation of a Rust Repository

```bash
cargo fmt --all -- --check
cargo clippy --offline --workspace --lib --bins -- -D warnings -D clippy::unwrap_used -D clippy::panic
cargo clippy --offline --workspace --tests -- -W clippy::all
cargo test --offline --all-targets
```

### Cargo Profile Matrix (in `dtnpm/`)

Validate that the following feature combinations compile without regression:
```bash
cargo check --offline --no-default-features --features "amsat"
cargo check --offline --no-default-features --features "node-headless"
cargo check --offline --no-default-features --features "webui-remote"
```

### Critical Integration Tests (in `dtnpm/` and `dtnpm-web-core/`)

- `dtnpm/tests/iam_integration_test.rs`: PBAC, users, sessions, gRPC/UDS.
- `dtnpm/tests/bpsec_chat_files_test.rs`: BPSec signing and verification on chat and files.
- `dtnpm/tests/ham_server_test.rs`: TOML/YAML parity and CLA initialization.
- `dtnpm/tests/aprs_kiss_cla_test.rs`: APRS KISS CLA Phase 1 `/chat`, Phase 2 SenML ingress, `explicit-destinations`, upstream Rego filters, and ADR 0026 lifecycle invariants.
- `dtnpm/tests/bundle_inspector_test.rs`: in-memory and SQLite inspection.
- `dtnpm-web-core/tests/iam_pbac_test.rs`: WebUI HTTP PBAC with `TestServerBuilder`.

### Documentation Link, ADR Invariant & Parity Verification

All Markdown links must remain valid once published on GitHub (no `file://` URIs, no OS-absolute paths, no `../` escaping the repository root, no links to untracked/gitignored files, and valid `#heading` anchors). Enforced in `pre-commit` via `./scripts/check-security.sh` (or `./scripts/validate-skills.sh` in skills repos), alongside `./scripts/check-adr-invariants.py` (ADR 16 invariants, no `#[allow(deprecated)]` in production `src/`, ADR index completeness, `ui/dist` integrity) and `./scripts/check-parity.py` (cross-repo UI & script anti-duplication):
```bash
python3 ./scripts/check-doc-links.py .                 # Check all .md files in repo
python3 ./scripts/check-doc-links.py --staged-only .   # Check staged .md files only
python3 ./scripts/check-doc-links.py --check-external . # Also verify HTTP(S) URLs
python3 ./scripts/check-adr-invariants.py .            # Check ADR & ui/dist invariants
python3 ./scripts/check-parity.py                      # Check cross-repo UI/script parity
make check-all                                         # Workspace-wide check from root
make install-hooks                                     # Install pre-commit hooks across repos
```

## 2. Code Coverage (`cargo-llvm-cov`)

In any repository equipped with `scripts/check-coverage.sh`:
```bash
./scripts/check-coverage.sh --summary-only   # Console summary
./scripts/check-coverage.sh --html           # HTML report under target/llvm-cov/html/index.html
./scripts/check-coverage.sh --lcov           # CI export (do not commit lcov.info)
```

## 3. WebUI E2E Tests with Playwright (`dtnpm-web-core/ui/`)

Playwright specs cover `atlas.spec.ts`, `bundles.spec.ts`, `chat.spec.ts`, `cla-cockpit.spec.ts`, `files.spec.ts`, `logs.spec.ts`, `markdown.spec.ts`, `pwa.spec.ts`, `security.spec.ts`, `send-bundle.spec.ts`, `station-overview.spec.ts` on `http://127.0.0.1:8899`.

`dtnpm-web-core/ui` resolves module views (`ChatView`, `FilesView`, `SenmlView`, `RegoRoutingView`) directly from sibling `dtnpm-mod-*/ui/src/` via `@dtnpm/mod-*-ui` Vite aliases (no npm publishing required); always run `pnpm build` after UI edits so `ui/dist/` stays fresh.

```bash
cd dtnpm-web-core/ui
pnpm install
pnpm build

# Standard mode (playwright.config.ts)
pnpm test:e2e

# Standalone / desktop mode (playwright.standalone.config.ts)
npx playwright test -c playwright.standalone.config.ts
```

Note: the standalone/desktop server must listen on `http://127.0.0.1:8899` (or `playwright.standalone.config.ts` must be used depending on the defined startup configuration).

## 4. Multi-Node & Amateur Radio E2E Simulations (`dtnpm/examples/`)

Demonstration and end-to-end validation scripts are located in `dtnpm/examples/`:
- **Hardy Duo**: `dtnpm/examples/run_e2e_hardy_duo.sh` / `dtnpm/examples/test_e2e_hardy_duo.py`
- **Direwolf Software Modem (HQFBP / KISS)**: `dtnpm/examples/launch_dual_direwolf.sh`, `dtnpm/examples/test_direwolf_hqfbp.sh`, `dtnpm/examples/test_bidirectional_direwolf.sh`
- **Mercury Modem (ARQ / LTP)**: `dtnpm/examples/launch_dual_mercury.sh`, `dtnpm/examples/test_simplex_mercury_ltp.sh`
- **ESP-NOW Over-the-Air KISS (`esp-pdu-tnc`)**: `dtnpm/examples/stata-esp-ltp.yaml`, `dtnpm/examples/statb-esp-ltp.yaml`, `dtnpm/examples/stata-esp-hqfbp.yaml`, `dtnpm/examples/statb-esp-hqfbp.yaml` targeting TCP KISS ports `18001` / `18011` (no CAT server required; 250-byte ESP-NOW MTU).
- **Application Services**: `dtnpm/examples/test_basket.py`, `dtnpm/examples/test_bib.py`, `dtnpm/examples/test_forward.py`

Notes for running dual-station (`STATA`/`STATB`) KISS tests:
- The BPA binary is `dtnpm/target/debug/dtnpm` (`dtnpm -c <CONFIG>`, replacing legacy `dtn-hdy-ham` references in older scripts).
- Check for port conflicts with any already-running `dtnpm` instance (`3050`/`3051` gRPC, `8081`/`8082` Web) before launching.
- For full over-the-air (`esp-pdu-tnc`, Direwolf, Mercury) channel tuning, sequential startup, and multi-segment verification procedures, see the `dtnpm-ota-kiss-testing` skill.

Run from `dtnpm/` after building the binaries (`cargo build --workspace`).

## 5. Fuzzing Campaigns (`cargo-fuzz`)

The verified fuzz targets in the ecosystem target critical binary decoders and state engines:

- **`dtnpm-cla-aprs-kiss`**:
  - `fuzz_aprs_decoders` (`fuzz/fuzz_targets/fuzz_aprs_decoders.rs`): KISS stream deframing, AX.25 UI decoding, APRS message/weather/telemetry/metadata parsing, SenML JSON encoding, and ASCII transliteration sanitization.
- **`dtnpm-cla-hqfbp-kiss`**:
  - `cla_stream` (`fuzz/fuzz_targets/cla_stream.rs`)
- **`dtnpm-cla-ltp-kiss`**:
  - `cla_packet` (`fuzz/fuzz_targets/cla_packet.rs`)
- **`dtnpm-cla-ltp-kiss/ltp`**:
  - `engine_ops` (`ltp/fuzz/fuzz_targets/engine_ops.rs`)
  - `sdnv_kiss` (`ltp/fuzz/fuzz_targets/sdnv_kiss.rs`)
  - `segment_decode` (`ltp/fuzz/fuzz_targets/segment_decode.rs`)

Run a time-bounded campaign (e.g., 10 minutes = `600` seconds per target) with the nightly toolchain:

```bash
# Example in dtnpm-cla-hqfbp-kiss
cargo +nightly fuzz run cla_stream -- -max_total_time=600

# Example in dtnpm-cla-ltp-kiss
cargo +nightly fuzz run cla_packet -- -max_total_time=600

# Example in dtnpm-cla-ltp-kiss/ltp
cd dtnpm-cla-ltp-kiss/ltp
for target in engine_ops sdnv_kiss segment_decode; do
  cargo +nightly fuzz run "$target" -- -max_total_time=600
done
```

Do not leave unwanted `fuzz/corpus/` or `fuzz/artifacts/` directories in the Git tree if `.gitignore` does not exclude them; if a crash is found, extract a minimal regression unit test in `tests/`.
