# Canton Payment Streams

> **Source layout:** CantonPayments DAML is maintained in **`fairmint/daml`** (see [#216](https://github.com/Fairmint/open-captable-protocol-daml/pull/216)). File paths below describe the **module layout** of that package, not folders under `open-captable-protocol-daml`.

A general-purpose DAML package for recurring payment streams using Splice Amulet.

## Related Pages

- [[CantonPayments-Splice-Lineage-and-DAR-Upload]] - Splice-amulet pins, mainnet upload (`--no-vet`), vetting, JS codegen
- [[CantonPayments-Airdrop-Design]] - Airdrop contract design
- [[CantonPayments-Personal-Airdrop-Design]] - PersonalAirdrop factory pattern design
- [[CantonPayments-Personal-Airdrop-Scripts]] - Scripts for managing PersonalAirdrops
- [[ADR-005-Canton-Payments]] - Architecture decisions

## Overview

Three-party payment stream system with flexible payment processing:

- **Payer**: Pays for the payment stream (funds are automatically withdrawn each period)
- **Recipient**: Receives payment stream payments
- **Processor**: Executes transfers each period, optionally for a fee

**Key Features:**

- Daily billing rates in Amulet or USD
- Free trials that convert to paid payment streams
- Pay-as-you-go (no lockup)
- Prepay buffer prevents service interruption (refundable)

## Payment Stream Terms

When a payer and recipient agree to a payment stream, they commit to a set of terms defined in the `PaymentStream` data type:

**Payment Terms:**

- **`recipientPaymentPerDay`**: The daily rate the payer pays to the recipient (in Amulet or USD)
  - Can be increased by the payer and decreased by the recipient
- **`processorPaymentPerDay`**: The daily rate the payer pays to the processor for handling payments
  - Can be increased by the payer and decreased by the processor

Pro-rated billing ensures payers only pay for the exact time period used.

**Service Continuity:**

- **`prepayWindow`**: How far ahead payments can advance beyond the current time (e.g., 7 days)
  - Provides a buffer period for payers to top up their balance before service interruption
  - Larger windows provide more service stability; smaller windows reduce capital requirements
  - Zero prepay window means payments only advance up to recent history

**Duration:**

- **`paymentsEndAt`**: When payments end (can be far in the future for ongoing payment streams)
  - Can only be changed by the payer (to any time)
- **Free trial**: Optional trial period where no payment is required
  - Specified using `PaymentStreamExpiration` which can be either:
    - **`AbsoluteExpiration Time`**: Expires at a specific timestamp
    - **`RelativeExpiration RelTime`**: Expires at a duration from payment stream creation time

**Other:**

- **`description`**: Optional human-readable description (e.g., "Premium membership")
  - Changes require both payer and recipient approval
- **`metadata`**: Structured key-value pairs for additional payment stream information
  - Stored as `TextMap Text` for type-safe, queryable metadata
  - Changes require processor approval first, then acceptance by the other party

## Architecture

**Three-Party Flow:** Can be initiated by payer, recipient, or processor:

- **Payer-initiated:** Payer proposes terms → Processor approves → Recipient accepts
- **Recipient-initiated:** Recipient proposes terms → Processor approves → Payer accepts
- **Processor-initiated:** Processor proposes terms → Either party accepts first → Other party accepts

**Billing Model:** Configured as a rate per day but charged pro-rated for any processing period used:

```
amountForPeriod = (amountPerDay × periodDuration) / 1 day
```

## Contract Templates

The payment stream system uses separate templates for each lifecycle state:

**Proposal Flow:**

- `PaymentStreamFactory` - Creates proposals with processor/DSO context
- `PayerPaymentStreamProposal` - Payer initiates, awaits processor approval
- `RecipientPaymentStreamProposal` - Recipient initiates, awaits processor approval
- `ProcessorPaymentStreamProposal` - Processor initiates, awaits acceptance from both parties
- `ProcessorApprovedPaymentStreamProposal` - Awaits recipient acceptance
- `ProcessorApprovedRecipientInitiatedPaymentStreamProposal` - Awaits payer acceptance
- `OnePartyApprovedProcessorPaymentStreamProposal` - Awaits second party acceptance

**Active Payment Streams:**

- `ActivePaymentStream` - Unified payment stream template with implicit state based on timestamps:
  - FreeTrial: `trialEndsAt` is Some and >= now (no payments, creates activity markers)
  - PrepaidCanceled: `paymentsEndAt` <= now and `processedUntil` >= now (can be restarted)
  - Paid: All other cases (active paid payment stream)

**Configuration Updates:**

- `ActivePaymentStream_ProposeChanges` - Unified change system
- `PaymentStreamChangeProposal` - Multi-party approval contract for changes

## Contract Lifecycle Diagrams

### Payer-Initiated Flow

```mermaid
flowchart LR
    Start(( )) --> |"propose (payer)"|SP["Proposal<br>(via factory)"]
    SP -->|"approve (processor)"| PA[Processor Approved]
    SP -->|"reject (any)"| End(( ))
    PA -->|"accept (recipient)"| AS["ActivePaymentStream<br>(FreeTrial or Paid state)"]
    PA -->|"reject (any)"| End

    classDef proposal fill:#fff9e6,stroke:#666
    classDef active fill:#e6f3ff,stroke:#666
    class SP,PA proposal
    class AS active
```

### Paid PaymentStream Lifecycle

```mermaid
flowchart LR
    PS["ActivePaymentStream<br>(Paid state)"]
    PS -->|"process (processor)"| Marker[Transfer & AppRewardCoupon<br/>created]
    Marker --> Choice1{payment stream<br/>expired?}
    Choice1 -.->|no| PS
    Choice1 -->|yes| End1(( ))
    PS -->|"cancel (any party)"| Choice2{processedUntil<br/>> now?}
    Choice2 -->|yes| PC["ActivePaymentStream<br>(PrepaidCanceled: paymentsEndAt=now)"]
    Choice2 -->|no| End2(( ))

    classDef active fill:#e6f3ff,stroke:#666
    classDef canceled fill:#fff3e0,stroke:#666
    class PS active
    class PC canceled
```

## Escrow Mechanism (LockedAmulet)

Payment Streams use a **LockedAmulet** for payment escrow:

- When the final approval creates an `ActivePaymentStream`, the payer provides amulet inputs
- These are combined into a single `LockedAmulet` with:
  - **Lock holders:** recipient and processor
  - **Lock expiry:** 365 days
  - **Fee model:** `receiverFeeRatio = 1.0` - payer pays fees from inputs (predictable costs)

**Fund Management:**

- **Add funds:** `ActivePaymentStream_AddFunds` - Anyone can add amulets to top-up a payment stream
- **Withdraw funds:** `ActivePaymentStream_WithdrawFunds` - Payer can withdraw excess funds
- **Replace lock:** `ActivePaymentStream_ReplaceLockedAmulet` - Recovery mechanism if lock expires

## Usage Example

```haskell
-- 1. Create proposal (payer initiates)
proposalCid <- submit payer do
  exerciseCmd factoryCid PaymentStreamFactory_CreatePayerProposal with
    config = PaymentStream with
      payer, recipient
      recipientPaymentPerDay = AmuletAmount 10.0
      processorPaymentPerDay = AmuletAmount 1.0
      prepayWindow = days 7
      paymentsEndAt = farFutureTime
      description = Some "Premium membership"
      metadata = TM.empty
    freeTrialExpiration = Some (RelativeExpiration (days 30))

-- 2. Processor approves
approvedCid <- submit processor do
  exerciseCmd proposalCid PayerPaymentStreamProposal_ProcessorApprove

-- 3. Recipient accepts
activePaymentStreamCid <- submit recipient do
  exerciseCmd approvedCid ProcessorApprovedPaymentStreamProposal_RecipientAccept with
    recipientProvider = recipient

-- 4. Process payments periodically
paymentResult <- submit processor do
  exerciseCmd activePaymentStreamCid ActivePaymentStream_ProcessPayment with
    processingPeriod = days 1
    paymentCtx = PaymentContext with
      amuletRulesCid, openMiningRoundCid
    processorProvider = processor
    recipientFeaturedAppRight = Some recipientFARCid
    processorFeaturedAppRight = Some processorFARCid
    processorActivityMarkerFAR = None
```
