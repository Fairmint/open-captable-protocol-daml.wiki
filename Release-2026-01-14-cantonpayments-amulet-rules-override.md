# Release: CantonPayments v0.0.31 - AmuletRules Override

**Date**: 2026-01-14
**Author**: NC
**Networks**: devnet, mainnet
**Type**: Minor version upgrade (backwards compatible)

## Summary

Adds an optional `amuletRulesCidOverride` parameter to `PersonalAirdrop_ExecuteTransfer` choice. When `Some`, uses the provided AmuletRules contract ID instead of the stored `amuletRulesCid`. This enables updating the AmuletRules reference without recreating PersonalAirdrop contracts.

## What's Changed

| Package | Old Version | New Version | Change Type |
|---------|-------------|-------------|-------------|
| **CantonPayments** | 0.0.30 | 0.0.31 | Minor (backwards compatible) |

### PersonalAirdrop_ExecuteTransfer Choice

New optional parameter added at the end:

```daml
amuletRulesCidOverride : Optional (ContractId AmuletRules)
```

- When `None`: Uses stored `amuletRulesCid` (existing behavior)
- When `Some`: Uses the provided AmuletRules contract ID (new behavior)

## Backwards Compatibility

This change is backwards compatible because:

1. The new parameter is `Optional` - existing callers passing `None`/`null` get current behavior
2. No changes to template fields or signatories
3. No changes to return types
4. Parameter is added at the end of the choice

## Pre-Deployment Checklist

- [x] `npm run build` - All DAML packages built successfully
- [x] `npm run test` - All tests passing including new PersonalAirdrop tests
- [x] Upload CantonPayments DAR to devnet
- [x] Upload CantonPayments DAR to mainnet
- [x] Verify DAR backups

---

## Deployment Commands

```bash
npm run build
npm run test
npm run upload-dar -- --package cantonpayments --network devnet
npm run upload-dar -- --package cantonpayments --network mainnet
npm run verify-dars
```

---

## Downstream Updates Required

### ocp-canton-sdk

- Update any SDK functions that exercise `PersonalAirdrop_ExecuteTransfer` to pass `null` for `amuletRulesCidOverride`
- Future: Add optional parameter to SDK function signatures

### canton scripts

- Update `payAllPersonalAirdrops.ts` to include `amuletRulesCidOverride: null` in exercise command

---

## Notes

- The `fromOptional` function from `DA.Optional` is used to provide fallback behavior when `amuletRulesCidOverride` is `None`.
- Both the main transfer and merge transfer in `PersonalAirdrop_ExecuteTransfer` use the effective AmuletRules CID.
- `AirdropFactory.Factory_ExecuteBatchTransfers` passes `None` for the new parameter to maintain existing behavior.

---

*Generated: 2026-01-14*
