# Release: OCP v35 SDK Scaffold

**Date**: 2026-06-22  
**PR**: [#230](https://github.com/Fairmint/open-captable-protocol-daml/pull/230)  
**Networks**: none (local backup only)

## Summary

**OpenCapTable-v35** (`0.0.1`, DAML SDK **3.5.1**) is the new source package. Contract logic is unchanged from v34; this is an SDK/tooling scaffold only.

| Layer | Status |
| ----- | ------ |
| **Source** | `OpenCapTable-v35` in repo |
| **On-chain** | Still **v34** on devnet + mainnet (`dars/dars.lock`) |
| **DAR backup** | `OpenCapTable-v35/0.0.1` in `dars/` with `networks: []` |
| **npm** | `@fairmint/open-captable-protocol-daml-js` **0.3.5** (JS from v35 source) |

## Follow-up

1. Push package-scoped release tag (e.g. `OpenCapTable-v35-v0.0.1`) per [[Package-Tag-Release-Process]]
2. Upload v35 DAR to devnet + mainnet
3. Redeploy `OcpFactory` for the new package id

## Related

- [[Release-2026-05-04-ocp-v34-major-upgrade]] — current on-chain package
- [[Releases]] — release index
