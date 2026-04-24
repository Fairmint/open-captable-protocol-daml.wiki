# Release: Splice 0.5.18, splice-amulet 0.1.16, Shared 0.0.10, CantonPayments 0.0.42

**Date**: 2026-04-24  
**PR / commit**: [#214](https://github.com/Fairmint/open-captable-protocol-daml/pull/214) (`91423f4` on `main`)  
**Networks**: DAR bytes backed up in-repo; `CantonPayments/0.0.42` recorded for **mainnet** in `dars.lock` (see that file for full network lists per artifact)

## Summary

- **Splice** [`libs/splice`](https://github.com/hyperledger-labs/splice) submodule → **0.5.18**; **`splice-amulet` DAR 0.1.16** as `data-dependencies` in `Shared`, `CantonPayments`, and other packages that depend on Splice.
- **`Shared` 0.0.10** — minor upgrade from 0.0.9; additional Splice helpers (`SpliceAmuletHelpers`, `SpliceFeaturedHelpers`, `TypeHelpers`).
- **`CantonPayments` 0.0.42** — `upgrades:` removed from `CantonPayments/daml.yaml` when splice lineages are incompatible with strict upgrade checks (see [[CantonPayments-Splice-Lineage-and-DAR-Upload]] and inline comment in that file).
- **CI / tooling** — e.g. `check-upgrade-compatibility` pipeline, `verify:canton-payments-splice-amulet`, DAR remove/vet helper scripts, `bundle-dependencies` / npm publish path; committed **`dars/`** backups and **`dars.lock`** updated for new builds.

## Packages touched (high level)

| Package | Version | Notes |
|--------|---------|--------|
| Splice (submodule) | 0.5.18 | DARs under `libs/splice/daml/dars/` |
| splice-amulet (DAR) | 0.1.16 | Pinned in DAML `data-dependencies` |
| Shared | 0.0.10 | Upgrades from 0.0.9 per `daml.yaml` |
| CantonPayments | 0.0.42 | New generation on 0.1.16 amulet DAR |
| OpenCapTable-v34, proof-of-ownership, Test | — | Rebuild / dependency alignment with Shared + splice |

## Operational notes

- After any `splice-amulet` DAR change: **`npm run codegen`**, then **`npm run verify:canton-payments-splice-amulet`** before publish (see [[CantonPayments-Splice-Lineage-and-DAR-Upload]] and [[Home]]).
- If mainnet upload reports **`NOT_VALID_UPGRADE_PACKAGE`**, use the upload/vetting playbook on [[CantonPayments-Splice-Lineage-and-DAR-Upload]] (e.g. `--no-vet` on upload, `vet-package-allow-incompatible-upgrade` when appropriate).

## Pre-merge checklist (repo)

- [x] Build, tests, and `verify-package` green on `main` for this change set
