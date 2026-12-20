# Audit Trail

All audit reports are kept in the repository and mirrored in this wiki. The
project has been **internally reviewed only**; an independent external audit has
**not** been performed. Residual risks are tracked in [Known Concerns](Known-Concerns).

| # | Report | Scope | Status |
|---|---|---|---|
| 01 | [Initial critical audit](Audit-Initial) (`AUDIT.md`) | Critical C1–C6, High H1–H7, Medium M1–M13, Low L1–L13 | Fixed in follow-ups |
| 02 | [Fix review](Audit-Followup-1) (`AUDIT-FOLLOWUP.md`) | R1–R17 review of C/H/M/L fixes | Fixed |
| 03 | [Merge review](Audit-Followup-2) (`AUDIT-FOLLOWUP-2.md`) | S1–S10 review of R fixes | Fixed |
| 04 | [Final merge review](Audit-Followup-3) (`AUDIT-FOLLOWUP-3.md`) | G1 grant intervals + documentation nits | Fixed |
| 05 | [Full codebase audit](Audit-Followup-4) (`AUDIT-FOLLOWUP-4.md`) | F-01..F-10 + revalidated concerns | Actionable fixes landed; residual risks documented |

## Summary of fixes

Recent follow-up 4 fixes include:

- Zero address is never an authorized user (`isAuthorizedUser`).
- `validTo` is exclusive everywhere; vault payments require `periodEnd <= validTo`.
- ERC-721 self-transfer is a no-op that preserves rental/history.
- Offer expiry is exclusive and symmetric at creation.
- TUI worker survives config/descriptor/RPC errors and retries.
- Interval history lookups use binary search (`O(log n)`), with storage growth
  documented as a residual.
- `grantOf` rejects zero/unknown ids consistently; discovery tools check `exists()`.
- Manifest deactivate clears coverage and declared licenses; empty declarations
  are no-ops.
- Historical helpers enforce status/window/source; `verify_sources.py` keeps API
  keys out of argv/output; `post_deploy` fails on `hasRole` RPC errors.

## Residual and accepted items

Metered payments are declared rather than verified, the royalty vault uses pull
withdrawals, offers depend on ERC-20 token behavior, and a number of design limits
remain documented rather than hidden. See [Known Concerns](Known-Concerns) and
[Security](Security) for the current list, including:

- C-01/C-02 — metered payments are declared, not verified.
- F-07/C-16 — offer token trust and token mismatch assumptions.
- Storage growth from append-only history (F-06).
- No on-chain royalty splits, resale royalties, refunds, fiat rails, duplicate-content
  detection, scope-term enforcement or trusted oracle verification.
- Trusted role keys and verifier/auditor attestations.
- External audit pending; do not treat as production-ready.

## Reporting

See [Security](Security) for vulnerability reporting and deployment checklist.
