# DTN Postmaster — Developer Skills (`skills-dev`)

Catalog of skills (`SKILL.md`) intended for developers and AI agents working on Delay/Disruption Tolerant Network (DTN),
especially BPv7 and the **DTN Postmaster (`dtn-postmaster`)** ecosystem:
creating extensions (`dtnpm-app-*`, `dtnpm-mod-*`, `dtnpm-cla-*`), security hardening (CRA / OWASP / BPSec / IAM), E2E testing, and fuzzing.

> For operations, radio configuration, and day-to-day CLI utility usage by operators, see the companion repository **`skills`**.

## Included Skills

| Skill | Directory | Role |
| --- | --- | --- |
| `create-dtnpm-app` | `skills/create-dtnpm-app/SKILL.md` | Instantiating a DTN application (`hardy_bpa::services::Service`) from `template-dtnpm-app` and integrating it into `dtnpm` |
| `create-dtnpm-mod` | `skills/create-dtnpm-mod/SKILL.md` | Instantiating a Web UI module (`dtnpm_web_core::WebModule`, Axum API + React/TypeScript + `SecurityBadge`) from `template-dtnpm-mod` |
| `create-dtnpm-cla` | `skills/create-dtnpm-cla/SKILL.md` | Instantiating a Convergence Layer Adapter (`hardy_bpa::cla::Cla`) and bounded async driver from `template-dtnpm-cla` |
| `dtnpm-security-cra-audit` | `skills/dtnpm-security-cra-audit/SKILL.md` | Security audit and compliance with EU Cyber Resilience Act (CRA), OWASP ASVS/Top 10, BPSec (`VerifyPolicy`), IAM (`DTN-HDY-HAM-IAM`), and zero-unwrap Rust |
| `dtnpm-testing-and-fuzzing` | `skills/dtnpm-testing-and-fuzzing/SKILL.md` | Unit/integration tests (`TestServerBuilder`), E2E radio simulations (`dtnpm/examples/`), Playwright, and `cargo-fuzz` campaigns |
| `dtnpm-ota-kiss-testing` | `skills/dtnpm-ota-kiss-testing/SKILL.md` | Dual-station (`STATA`/`STATB`) over-the-air KISS TCP testing for LTP and HQFBP over `esp-pdu-tnc` (ESP-NOW 250-byte MTU), Direwolf, and Mercury |
| `design-bpv7-engine` | `skills/design-bpv7-engine/SKILL.md` | Language- and target-agnostic architectural blueprint for designing a new RFC 9171 DTN BPv7 engine (server, desktop, gateway, mobile, edge, or MCU/RTOS) |
| `review-bpv7-architecture` | `skills/review-bpv7-architecture/SKILL.md` | 8-axis architectural audit of BPv7 designs and codebases to detect anti-patterns, concurrency races, memory amplification, and boundary flaws |
| `design-bpv7-cla` | `skills/design-bpv7-cla/SKILL.md` | Language- and target-agnostic architectural blueprint for designing or refactoring a BPv7 Convergence Layer Adapter (link physics, session pooling, ACK/stewardship, backpressure) |
| `implement-tcpclv4-cla` | `skills/implement-tcpclv4-cla/SKILL.md` | Implementation and audit guide for RFC 9174 TCPCLv4 CLAs (TLS/mTLS, `SESS_INIT`, segmentation, `NodeId` pooling, keepalive/pull pitfalls) |
| `implement-dtn-cla-protocols` | `skills/implement-dtn-cla-protocols/SKILL.md` | Implementation guide for MTCP/STCP, UDPCL draft-04/raw UDP, BIBE tunneling, and File-CLA spooling with wire-interop safeguards |

## Installation & Discovery

### In an Antigravity Workspace (`.agents/skills.json` or `skills.json`)

This repository provides `skills.json` and `.agents/skills.json` pointing to `skills/`.

1. Clone as a local catalog or reference the path in your project's `skills.json`:
   ```json
   {
     "entries": [
       { "path": "../skills-dev/skills" }
     ]
   }
   ```
2. Or copy / symlink a given skill into `~/.gemini/antigravity/skills/` or `.agents/skills/` in your target repository.

## Local Validation & CI

Install the Git `pre-commit` hook then run the validator:

```bash
./scripts/install-hooks.sh
./scripts/validate-skills.sh
```

GitHub CI (`.github/workflows/ci.yml`) exclusively uses actions pinned by full SHA-1 and `step-security/harden-runner` with `permissions: contents: read`.

## License

See [LICENSE.md](LICENSE.md).
