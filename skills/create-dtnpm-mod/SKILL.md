---
name: create-dtnpm-mod
description: >-
  Guides creation of a fullstack WebUI module (`dtnpm-mod-*`) from `template-dtnpm-mod`, implementing `dtnpm_web_core::WebModule`, Axum API routes under `/api/<id>/v1`, SQLite migrations, strict BPSec service handling, and Preact UI with anti-XSS Markdown and `SecurityBadge`. Use when adding a new web module or dashboard feature to DTN Postmaster.
---

# Creating a DTN WebUI Module (`dtnpm-mod-*`)

This skill guides creating a fullstack module (Rust/Axum backend + BPv7 service + SQLite storage + Preact/TypeScript frontend) designed to integrate into `dtnpm-web-core` and `dtnpm`.

## Target Architecture (`WebModule`)

A `dtnpm-mod-*` module implements the `dtnpm_web_core::WebModule` trait:
- Registering one or more DTN endpoints with the BPA via `ModuleContext`.
- Shared SQLite storage via `ctx.internal_storage.connection().lock()`.
- Exposing Axum REST routes automatically mounted under `/api/<id>/v1/...`.
- Preact/Tailwind frontend UI displaying BPSec authenticity status (`SecurityBadge`) and rendering text in an XSS-immune manner.

## Instantiation Steps

### 1. Duplicate `template-dtnpm-mod`

```bash
cp -r ../template-dtnpm-mod dtnpm-mod-<name>
cd dtnpm-mod-<name>
rm -rf .git target
git init -b main
```

### 2. Update Package Identifiers

- **`Cargo.toml`**: `name = "dtnpm-mod-<name>"`, dependency on `dtnpm-web-core`.
- **`ui/package.json`**: update the `"name"` field.
- **`src/lib.rs`**:
  - Rename `TemplateModule` to `<Name>Module`.
  - Define `fn id(&self) -> &'static str` (short `snake_case` identifier, used in `/api/<id>/v1`).
  - Define `fn name(&self) -> &'static str` and `fn services(&self) -> Vec<String>`.

### 3. Design SQLite Migrations (`migrations/`)

- Add `migrations/0001_initial_schema.sql` with tables prefixed by the module identifier (e.g., `<id>_items`) to avoid any collision in `dtnpm-web-core`'s shared database.
- Embed via `include_str!("../migrations/0001_initial_schema.sql")` in `migrate(&self, conn: &Connection)`.
- Always use parameterized prepared queries (`params![...]`) in `src/routes.rs` and `src/service.rs`.

### 4. Implement Axum Routes (`src/routes.rs`)

- Declare routes in `fn api_routes(&self, ctx: &ModuleContext) -> Router<()>`.
- Enforce PBAC permissions / authentication according to `dtnpm-web-core` conventions: session and authorization checks rely on the `dtnpm-web-core` gateway.
- Validate and bound all JSON inputs / query params (maximum size, allowed characters, bounded `limit` pagination).
- Handle the SQLite `Mutex` without `.unwrap()`: convert lock or SQL errors into `axum::http::StatusCode::INTERNAL_SERVER_ERROR` or a typed business error.

### 5. Implement the DTN Service (`src/service.rs`)

- Register the service in `register_bpa(&self, ctx: &ModuleContext)` via `ctx.service_tracker.register_service_with_type(Service::Dtn("<service>".into()), ..., "<Description>")`.
- Systematically verify the BPSec signature of incoming bundles with `ctx.keystore` and store the trust status (`bpsec_verified`, verified sender) in the database for UI display.
- Enforce size limits (`max_payload_size`) before memory allocation.

### 6. Develop the Secure Preact Frontend (`ui/`)

- Keep the Vite + Preact + Tailwind architecture of `ui/`.
- **100% English UI & Playwright Specs**: All visible text (tab labels, headings, placeholders, buttons, `SecurityBadge` labels/tooltips, `aria-label`s, dialogs, and error banners) and Playwright E2E assertions must be in English.
- **Single-Source-of-Truth `@dtnpm/*` Vite Aliases (No Code Duplication)**:
  - Module views (`<Name>View.tsx`) live canonically in `dtnpm-mod-<name>/ui/src/` (exported via `ui/src/index.tsx`) and are imported by `dtnpm-web-core/ui` via `@dtnpm/mod-<name>-ui` in `dtnpm-web-core/ui/vite.config.ts` (add the module's `ui/src/**/*.{js,ts,jsx,tsx}` glob to `dtnpm-web-core/ui/tailwind.config.js` `content` and check out the sibling repo in `dtnpm-web-core/.github/workflows/ci.yml`).
  - Shared UI primitives (`SecurityBadge.tsx`, `Icon.tsx`, `utils/markdown.ts`) live canonically in `dtnpm-web-core/ui/src/` and are imported by modules via `@dtnpm/web-core-ui/components/SecurityBadge`, `@dtnpm/web-core-ui/components/Icon`, and `@dtnpm/web-core-ui/utils/markdown` — never copy-paste them into `dtnpm-mod-*/ui/src/`.
  - **UI Iconography (No Emojis)**: Do not use Unicode emojis in buttons, tabs, badges, headings, or empty states. Use `<Icon name="..." />` (zero-dependency Lucide SVG registry, `strokeWidth={2}`, pure Preact JSX without `dangerouslySetInnerHTML`) for reliable offline and EmComm field legibility.
  - Enforced deterministically via `./scripts/check-parity.py` (and `make check-parity` at workspace root).
- **Navigation Placement in `dtnpm-web-core`**: Administrative, routing, filtering, security, storage, or diagnostic modules must be wired as sub-tabs under **Station** (`StationSubTab` in `dtnpm-web-core/ui/src/components/ConfigView.tsx`, e.g., `Rego Routing` between `Routing (RIB)` and `BPSec Security`), capability-gated via `enabledModules` (`/api/capabilities`). Do not promote station admin panels to top-level `Navbar.tsx` tabs (reserved for primary operational views such as `Station`, `Chat`, `Files`, `SenML`, `Send Bundle`).
- **Mandatory Anti-XSS**: reuse the hardened utility `@dtnpm/web-core-ui/utils/markdown` (stripping null bytes `\x00`, random nonce generation via `crypto.getRandomValues`, linear regexes against ReDoS, HTML escaping before injection, and strict blocking of `javascript:` / `data:` schemes).
- **Trust indicator**: display `SecurityBadge` to reflect the BPSec signature status of each received message/object.

### 7. Test via `TestServerBuilder` (`tests/`)

Write offline integration tests relying on `dtnpm_web_core::TestServerBuilder`:
- `build()` to start an isolated in-memory or temporary instance.
- `get()`, `post_json()`, `oneshot()` to validate HTTP status codes, PBAC isolation, payload limits, and SQLite storage.

### 8. Wire into `dtnpm` (Cargo Feature)

In `dtnpm/Cargo.toml`:
- Add a feature `mod-<name> = ["web-core", "dep:dtnpm-mod-<name>"]`.
- Register the `<Name>Module::new()` instance in `dtnpm`'s `WebModule` registry when `#[cfg(feature = "mod-<name>")]` is active.

### 9. Ecosystem & Release Checklist

Whenever a new WebUI module repository is created or integrated:
- Add the new repository to the GitHub organization profile `.github/profile/README.md` (`DTN-Postmaster/.github`) under **Ecosystem Repositories** (and update **Deployment Profiles** if included in `desktop` or other profiles).
- Register the repository in `dtnpm/scripts/release.sh` if it participates in coordinated releases.
- Update `dtnpm/README.md`, `dtnpm/AGENTS.md`, and operator/developer skills (`dtnpm-skills`, `dtnpm-skills-dev`).

## Mandatory Verification

```bash
./scripts/install-hooks.sh
cargo fmt --all -- --check
cargo clippy --workspace --lib --bins -- -D warnings -D clippy::unwrap_used -D clippy::panic
cargo test --all-targets
cd ui && pnpm test:e2e
python3 ./scripts/check-adr-invariants.py .
python3 ./scripts/check-parity.py
./scripts/check-security.sh --strict
```

When integrating UI changes into `dtnpm-web-core`, also run `cd ../dtnpm-web-core/ui && pnpm build && pnpm test:e2e` (and `make check-all` at workspace root).
