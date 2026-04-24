# CantonPayments, splice-amulet lineage, and mainnet DAR upload

Playbook and learnings from shipping **CantonPayments** when the participant already vets an older build that **embedded a different splice-amulet DAR** (different LF package id / API surface).

## What broke first (before `NOT_VALID_UPGRADE_PACKAGE`)

The first surfaced problem was **not** upload vetting. It was **mainnet Personal Airdrop payouts** failing in batches (`payAllPersonalAirdrops` / rewards job), with Canton returning:

**`INTERPRETATION_UPGRADE_ERROR_TRANSLATION_FAILED`** (HTTP 400) on command submit.

**Meaning:** On-ledger **`PersonalAirdrop`** (and similar) contracts still lived on **older `CantonPayments` package ids**, while the participant/runtime was resolving **preferred** templates against a **newer vetted** `CantonPayments` package. Canton tried to **translate** those old contracts through an **upgrade** path; translation failed, so **every batch** in the round failed. That is distinct from “bad `LockedAmulet` choice args” or generic network errors—it is **stale ACS + package preference / upgrade graph**.

**Implication:** Fixing payout health often requires a **coherent package story**: either migrate contracts through a **real** supported upgrade, or operate explicitly across two vetted incompatible lineages (operational cost). Building a **new** DAR (e.g. re-pinning splice-amulet) is a separate step from fixing translation for **existing** contract ids.

---

## Later: `NOT_VALID_UPGRADE_PACKAGE` on DAR upload (different layer)

1. **`NOT_VALID_UPGRADE_PACKAGE` on upload**  
   Default `POST /v2/packages` **uploads the DAR and vets packages in one step** (`vetAllPackages` defaults to true in the JSON API). Canton runs **strict upgrade validation** across the **same DAML package name** lineage (e.g. `CantonPayments` v0.0.40 → v0.0.42).  
   If the new DAR was compiled against **splice-amulet 0.1.16** and the old vetted build used **0.1.17**, LF-level types that **embed** Splice types (e.g. `LockFundsInput` holding `ContractId Amulet`) **do not validate as upgrades**. Removing `upgrades:` from `daml.yaml` does **not** remove that check—it runs when **vetting** after upload.

2. **`Cannot find module 'daml.js/splice-amulet-0.1.17'` (Node)**  
   A separate issue: **`lib/` is gitignored** and produced by `npm run codegen`. If `CantonPayments/daml.yaml` `data-dependencies` were moved to **0.1.16** but codegen was not re-run and bundled, committed consumers still `require('daml.js/splice-amulet-0.1.17')` with **wrong package-id prefixes** in decoders. Always **regenerate JS** after changing splice DARs.

3. **`vetAllPackages` not reaching the server (older SDK)**  
   `@fairmint/canton-node-sdk` versions that **omit** `vetAllPackages` on the Zod schema **strip** unknown keys—so `uploadDarFile({ vetAllPackages: false })` never appended the query param. Either upgrade the SDK ([canton-node-sdk PR for query params](https://github.com/Fairmint/canton-node-sdk/pull/329)) or POST the octet-stream body yourself to `.../v2/packages?vetAllPackages=false` (as `scripts/upload-dar.ts` does with `--no-vet`).

---

## Best practices

### Pin one splice-amulet line per CantonPayments generation

- **`CantonPayments/daml.yaml` `data-dependencies`** must point at the **exact** `splice-amulet-x.y.z.dar` you intend to support on mainnet CC for that release.
- After any change to that DAR: **`npm run codegen`** (or at minimum `cd CantonPayments && dpm codegen-js` plus `bundle-dependencies` / `create-root-index` / `fix-splice-refs` / `npm run build:ts` per `package.json` `codegen` script) so **`lib/`** matches LF.
- Run **`npm run verify:canton-payments-splice-amulet`** before merge/publish. It checks the **embedded** splice-amulet package id in the built DAR and fails if **`lib/CantonPayments`** still references **`splice-amulet-0.1.17`** (stale bindings).

### Treat “upload” and “vet” as two levers when upgrade checks block you

Operational sequence that worked when strict upgrade vetting failed at upload:

1. **Upload without vetting** (store bytes only; no upgrade check at upload):
   ```bash
   npm run upload-dar -- --package paymentStreams --network mainnet --no-vet
   ```
   `--no-vet` uses `POST .../v2/packages?vetAllPackages=false` with the DAR body (see `scripts/upload-dar.ts`).

2. **Vet the new main package id** in a **second** call, with Canton’s **force** flag only if you accept the topology risk:
   ```bash
   npm run vet-package-allow-incompatible-upgrade -- --network mainnet --provider intellect --package-id <64-hex-main-package-id> --dry-run
   ```
   Repeat per participant (`intellect`, `5n`). Drop `--dry-run` when satisfied. Script: `scripts/vet-package-allow-incompatible-upgrade.ts` (OpenAPI shape: `changes[].operation.Vet.value.packages`, `updateVettedPackagesForceFlags` includes `UPDATE_VETTED_PACKAGES_FORCE_FLAG_ALLOW_VET_INCOMPATIBLE_UPGRADES`).

**Reality check:** Force-vetting does **not** migrate existing contract instances to the new package id. It only changes **which package ids the participant will accept** for new submissions. Existing contracts stay on their original package ids until a **real** compatible upgrade path exists.

### Do not try to “type-trick” the upgrade checker

Inlining types or swapping imports to satisfy the checker **without** matching the actual on-chain LF dependency graph does not produce a valid upgrade of live data. If the blocker is **embedded splice LF**, fix the **dependency / version / operational vetting** story—not the symptom in isolation.

### Shared vs CantonPayments splice pins

`Shared` and `CantonPayments` can legitimately depend on **different** splice-amulet builds during migrations. Keep **`Shared/daml.yaml`** and **`CantonPayments/daml.yaml`** explicit; do not assume one bump updates the other. JS merge in this repo bundles **one** splice-amulet tree for the combined `lib/` layout—follow `scripts/bundle-dependencies.ts` constants (`SPLICE_AMULET_DIR`, import rewrite rules) when changing versions.

### DAR backup and lockfile

After a **successful** upload on **all** providers, `upload-dar` records the network in **`dars.lock`**. Back up the exact bytes under `dars/<Package>/<version>/`. See [[DAR-Backup]].

### Related code / PRs

- `scripts/upload-dar.ts` — `--no-vet`, tip when `NOT_VALID_UPGRADE_PACKAGE` appears without the flag.
- `scripts/vet-package-allow-incompatible-upgrade.ts` — package-vetting with `ALLOW_VET_INCOMPATIBLE_UPGRADES`.
- `scripts/verify-canton-payments-splice-amulet.ts` — DAR inspect + stale `lib/` guard.
- Canton JSON API: `POST /v2/packages` query `vetAllPackages`, `synchronizerId`; `POST /v2/package-vetting` for vetting updates (see OpenAPI in canton / canton-node-sdk vendor docs).

---

## Related wiki pages

- [[CantonPayments]] — product overview  
- [[DAR-Backup]] — backed-up DARs and `dars.lock`  
- [[ADR-005-Canton-Payments]] — architecture decisions  
