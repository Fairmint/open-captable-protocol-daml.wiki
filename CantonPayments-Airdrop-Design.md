# CantonPayments Airdrop Design

See [[CantonPayments]] for general CantonPayments documentation.

See [[CantonPayments-Personal-Airdrop-Design]] for the PersonalAirdrop factory pattern.

See [[ADR-005-Canton-Payments]] for the full architecture decision record covering all airdrop patterns.

## Airdrop Patterns Overview

Four airdrop patterns are available for different trust and signatory requirements:

| Pattern | Recipients as Signatories | Featured App Rewards | Use Case |
|---------|---------------------------|---------------------|----------|
| `Airdrop` | Yes (via join) | Yes | Recipients opt-in first |
| `AirdropFactory` | Yes (creates PersonalAirdrop) | Yes | Factory creates per-recipient contracts |
| `PersonalAirdrop` | Yes | Yes | Pre-established sender-recipient relationship |
| `SimpleAirdrop` | No | Via TransferPreapproval | Bulk distribution without recipient setup |

For the PersonalAirdrop factory pattern (recommended), see [[CantonPayments-Personal-Airdrop-Design]].
