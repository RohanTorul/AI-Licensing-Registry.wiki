# AILR Documentation Hub

Start here for the AI Licensing Registry (AILR). This page collects every
document in the repository and explains how they fit together.

> [!WARNING]
> **Experimental, unaudited software — do not deploy with real money or real
> artists' rights.** The contracts have had internal audit reports only (initial
> audit + follow-ups 1–4); they have **not** been independently audited. See
> [`../SECURITY.md`](Security) and
> [`codebase/CONCERNS.md`](Known-Concerns).

## New reader path

1. [`../README.md`](Project-Overview) — project overview, flow diagram, quickstart,
   deployment guide and trust summary.
2. [`codebase/glossary.md`](Glossary) — explanation blocks for every
   technical term (EVM, ERC standards, hashing, roles, testing, Rust tooling,
   media pipeline, Git/publishing and legal/compliance terms).
3. [`codebase/architecture.md`](Architecture) — how the contracts,
   state machines, histories, commitments and payments fit together.
4. [`../contracts/README.md`](https://github.com/RohanTorul/AI-Licensing-Registry/blob/main/contracts/README.md) — contract rules and known
   limits at a glance.
5. [`codebase/contracts.md`](Smart-Contracts) — complete contract-by-contract
   API reference (storage, structs, events, errors, every function and edge case).

## Complete codebase documentation (`docs/codebase/`)

| Document | Description |
|---|---|
| [`codebase/README.md`](Codebase-Overview) | Codebase guide index, repository map, reading paths, verified baseline |
| [`codebase/architecture.md`](Architecture) | Architecture, actors/trust model, data model, state machines, end-to-end flows, historical interval model, hashing, payments, security model, limitations |
| [`codebase/contracts.md`](Smart-Contracts) | Every contract, struct/enum, error, event and external/public function with revert conditions and integration gotchas |
| [`codebase/offchain-rust.md`](Off-Chain-Tools) | `ailr-encoding`, shared `ailr-cli` library, `registry-cli`, guided setup wizard, `registry-tui` (worker/model/UI/keybindings), ABI-drift check |
| [`codebase/operations.md`](Operations-and-Setup) | Build/test commands, environment variables, deployment/guided setup, descriptor schema, source verification, CI, role handover, troubleshooting, monitoring |
| [`codebase/testing.md`](Testing) | All Foundry/Rust tests, fuzz/invariant explanation, test counts, coverage gaps |
| [`codebase/glossary.md`](Glossary) | Standalone explanation blocks for all technical terms used across the docs |
| [`codebase/CONCERNS.md`](Known-Concerns) | Current status of every review/audit finding: fixed, partial, residual, accepted; verification evidence |

## Stakeholder, visual and media docs

| Document | Description |
|---|---|
| [`FEATURES.md`](Features-and-Roadmap) | Stakeholder plain-English dictionary, feature summary by role, P0–P3 roadmap of needed features |
| [`infographic.html`](https://github.com/RohanTorul/AI-Licensing-Registry/blob/main/docs/infographic.html) | Self-contained interactive protocol infographic (open in a browser) |
| [`video/README.md`](Media-and-Videos) | Narrated videos: **v3 showcase** (`ailr-registry-showcase-1080p.mp4`, ~6:17, Qwen3-TTS 1.7B, detailed setup/use demo), still-kept v2 3:29 master + 19.4 MB compact, and original 2:19 cut; captions, storyboards, fonts and reproducible audio/video pipelines (Kokoro + Qwen3-TTS) |

## Security, audits and project governance

| Document | Description |
|---|---|
| [`../SECURITY.md`](Security) | Vulnerability reporting, audit status/trail, CI checks, deployment checklist |
| [`../AUDIT.md`](Audit-Initial) | Initial internal audit: C1–C6, H1–H7, M1–M13, L1–L13 |
| [`../AUDIT-FOLLOWUP.md`](Audit-Followup-1) | Follow-up of C/H/M/L fixes: R1–R17 |
| [`../AUDIT-FOLLOWUP-2.md`](Audit-Followup-2) | Merge review of R fixes: S1–S10 |
| [`../AUDIT-FOLLOWUP-3.md`](Audit-Followup-3) | Final merge review: G1 + doc nits |
| [`../AUDIT-FOLLOWUP-4.md`](Audit-Followup-4) | Full codebase audit snapshot: F-01..F-10 + revalidated C-items (see `codebase/CONCERNS.md` for post-fix status) |
| [`../CONTRIBUTING.md`](Contributing) | Development setup, required checks, style, testing, secrets, commits and media/LFS guidance |
| [`../CHANGELOG.md`](https://github.com/RohanTorul/AI-Licensing-Registry/blob/main/CHANGELOG.md) | Current snapshot changes, audit follow-up 4 fixes and residual risks |
| [`../DESIGN.md`](Design-Rationale) | Original design memo (historical context; repo note at top clarifies shipped scope) |
| [`../LICENSE`](https://github.com/RohanTorul/AI-Licensing-Registry/blob/main/LICENSE) | MIT license |

## Publishing / upload notes

- **No secrets in git:** `.env*` (except `.env.example`), private keys, local
  `deployments/`, build outputs (`out/`, `cache/`, `broadcast/`, `target/`),
  Python caches and `docs/video/.build/` are ignored by `.gitignore`. Never commit
  real keys or API keys; use `.env` locally.
- **Line endings / binary assets:** `.gitattributes` normalizes text to LF, marks
  MP4/images/fonts as binary, and marks docs/media for GitHub language stats.
- **Large media:** `docs/video/*.mp4` are intentionally tracked (original 40 MB,
  v2 master 56.4 MB, compact 19.4 MB, v3 showcase 92.6 MB; all under 100 MB per-file limits). If a
  host requires LFS or release assets, follow `CONTRIBUTING.md` (`git lfs
  migrate` or upload videos as release assets) — do not delete the originals.
- **Branch:** `main` is the release branch; `audit-fix-2026-12-16` is an older
  historical branch. Configure your remote and ensure CI runs on `main`.
- **Independent audit:** still pending. Do not present this repository as
  production-ready or independently audited.
