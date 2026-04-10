# Release: NFT packages, OCP factory artifact, v0.2.145

**Date**: 2026-04-07  
**PR**: [#200](https://github.com/Fairmint/open-captable-protocol-daml/pull/200)  
**Follow-up**: [#203](https://github.com/Fairmint/open-captable-protocol-daml/pull/203) — NFT DAML consolidated into first-party packages (superseded `OpenCapTableNftIface-v01` / `OpenCapTableNft-v01` sources; old DARs may remain under `dars/` for verification). [#205](https://github.com/Fairmint/open-captable-protocol-daml/pull/205) — package/directory names `NftApi-v01` / `NftReference-v01` and DAML module roots `Nft.Api.V1` / `Nft.Reference.V1`. [#207](https://github.com/Fairmint/open-captable-protocol-daml/pull/207) — stable OpenCapTable DAR in the npm package (`opencaptable.dar` export; see [[Home]]). [#210](https://github.com/Fairmint/open-captable-protocol-daml/pull/210) — restore `OCP_TEMPLATES` on merged `lib/` root index (`create-root-index.ts`) and enforce in `test:imports` / `verify-merged-lib`. [#212](https://github.com/Fairmint/open-captable-protocol-daml/pull/212) — `create-ocp-factory.ts` uses Intellect only for `system_operator`; refreshed devnet `ocpFactoryContractId` in `generated/ocp-factory-contract-id.json`.  
**Networks**: devnet, mainnet (OCP factory contract IDs in `generated/ocp-factory-contract-id.json`)

## Summary

Adds first-party NFT API and reference packages (`NftApi-v01`, `NftReference-v01`), refreshes committed DAR backups and `dars.lock`, and updates deployment/tooling (including `create-ocp-factory.ts` and CI). Earlier experimental OCP-scoped NFT iface/impl packages were dropped in favor of this layout (see PRs #203, #205).

## Packages touched (high level)

| Area | Notes |
|------|--------|
| `NftApi-v01` | `Nft.Api.V1` — interface + types |
| `NftReference-v01` | `Nft.Reference.V1` — registry, asset, metadata, receive authorization |
| Core / deps | Patch bumps (e.g. `Shared`, `CantonPayments`, `OpenCapTable-v34`, proof-of-ownership) per `dars.lock` |

## Operational notes

- `npm run build` runs `check:nft-core-invariants` before codegen/build.
- `npm run codegen` runs JS codegen for `NftApi-v01` and `NftReference-v01`, then `merge-nft-iface-codegen.ts` (copies API bindings into reference output) before bundling.

## Pre-merge checklist (repo)

- [x] Build and tests green on `main`
- [x] DAR backups and `dars.lock` updated for published artifacts
