# AI Licensing Registry (AILR)

> [!WARNING]
> **Experimental, unaudited software — do not deploy with real money, real artists'
> rights or production traffic yet.** The contracts have five internal audit reports
> (initial audit + follow-ups 1–4) but **no independent external audit**.
> Read [Security](Security), [Known Concerns](Known-Concerns) and the
> [Audit Trail](Audit-Trail) before deploying.

**AI Licensing Registry (AILR)** is an open-source, self-deployable registry for
licensing creative works and voices to AI models. It provides an on-chain evidence
and settlement layer — claims, verifier attestations, standing offers, license
tokens (soulbound or transferable, with exclusive non-transferable variants and
ERC-4907 rentals), model manifests, coverage attestations and metered royalties —
without a company, token, protocol fee or upgrade keys.

**Stack:** Solidity 0.8.26 + OpenZeppelin 5 · Foundry · Rust workspace for
off-chain hashing, read-only `registry-cli` inspection, guided deployment and
the read-only `registry-tui`. No JavaScript required.

## Start here

| If you want to… | Read |
|---|---|
| Understand the project, quickstart and deployment | [Project Overview](Project-Overview) |
| Browse every repository document | [Documentation Hub](Documentation-Hub) |
| See the codebase map and reading paths | [Codebase Overview](Codebase-Overview) |
| Understand the protocol, state machines and trust model | [Architecture](Architecture) |
| Look up every contract function, event and error | [Smart Contracts](Smart-Contracts) |
| Use `registry-cli`, `setup`, `registry-tui` or the encoding crate | [Off-Chain Tools](Off-Chain-Tools) |
| Build, test, deploy, verify or operate a deployment | [Operations & Setup](Operations-and-Setup) |
| Run tests and understand coverage | [Testing](Testing) |
| Read the stakeholder summary and P0–P3 roadmap | [Features & Roadmap](Features-and-Roadmap) |
| Understand the security model and audit status | [Security](Security) · [Audit Trail](Audit-Trail) · [Known Concerns](Known-Concerns) |
| See the original design memo | [Design Rationale](Design-Rationale) |
| Watch narrated overview and live demo videos | [Media & Videos](Media-and-Videos) |
| Contribute or prepare a deployment | [Contributing](Contributing) |
| Look up any technical term | [Glossary](Glossary) |

## At a glance

- **Four contracts** — `WorkRegistry` (claims, attestations, disputes, soulbound
  work NFTs), `LicenseRegistry` (offers, ERC-721 grants, rentals, revocation,
  superseding, Merkle-root grants), `ModelRegistry` (manifests, declared licenses,
  coverage attestations), `RoyaltyVault` (metered usage payments, 100% to the
  grant beneficiary, pull withdrawals).
- **Historical guarantees** — append-only events and grant intervals; exclusive
  grants are non-transferable and non-rentable; `validFrom` inclusive and
  `validTo` exclusive; revoked/voided gaps remain visible in history.
- **Read-only tooling** — Rust `registry-cli`, `registry-tui` and the `ailr_cli` /
  `ailr-encoding` libraries inspect live deployments and compute deterministic
  commitments (`ailr:v1:...` prefixes, canonical JSON, Merkle work sets).
- **Verified baseline** — 131 Foundry tests and 55 Rust tests; five internal audit
  reports; external audit pending.

## Repository

- Source, issues and releases: <https://github.com/RohanTorul/AI-Licensing-Registry>
- Interactive infographic: [docs/infographic.html](https://github.com/RohanTorul/AI-Licensing-Registry/blob/main/docs/infographic.html)
- License: [MIT](https://github.com/RohanTorul/AI-Licensing-Registry/blob/main/LICENSE)
- Change log: [CHANGELOG.md](https://github.com/RohanTorul/AI-Licensing-Registry/blob/main/CHANGELOG.md)
