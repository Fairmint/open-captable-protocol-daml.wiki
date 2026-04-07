# Release: NFT packages, OCP factory artifact, v0.2.145

**Date**: 2026-04-07  
**PR**: [#200](https://github.com/Fairmint/open-captable-protocol-daml/pull/200)  
**Networks**: devnet, mainnet (OCP factory contract IDs in `generated/ocp-factory-contract-id.json`)

## Summary

Adds first-party NFT API and reference packages, splits OCP NFT interface into `OpenCapTableNftIface-v01` (implementation remains `OpenCapTableNft-v01`), refreshes committed DAR backups and `dars.lock`, and updates deployment/tooling (including `create-ocp-factory.ts` and CI).

## Packages touched (high level)

| Area | Notes |
|------|--------|
| `NftApi-v01` | `Nft` interface + `Types` |
| `NftReference-v01` | Registry, asset, metadata, receive authorization |
| `OpenCapTableNftIface-v01` | Interface package for OCP NFT; codegen merged with core |
| `OpenCapTableNft-v01` | Implements iface; depends on iface DAR |
| Core / deps | Patch bumps (e.g. `Shared`, `CantonPayments`, `OpenCapTable-v34`, proof-of-ownership) per `dars.lock` |

## Operational notes

- `npm run build` runs `check:nft-core-invariants` before codegen/build.
- `npm run codegen` includes NFT packages and `merge-nft-iface-codegen.ts` before bundling.

## Pre-merge checklist (repo)

- [x] Build and tests green on `main`
- [x] DAR backups and `dars.lock` updated for published artifacts
