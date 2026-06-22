# Releases

Release notes for **Open Cap Table** DAML in this repository. Releases that only affected packages now in [`fairmint/daml`](https://github.com/fairmint/daml) are not duplicated here; see that repo’s documentation.

Operational release steps live in [[Package-Tag-Release-Process]].

## Release file naming

```
YYYY-MM-DD-title.md
```

## Current package

**Source:** **OpenCapTable-v35** (`0.0.2`, SDK 3.5.1) — see [[Release-2026-06-22-ocp-v35-conversion-mechanism-validation]] ([#233](https://github.com/Fairmint/open-captable-protocol-daml/pull/233)).

**On-chain:** **OpenCapTable-v34** (`0.0.1`) remains deployed to devnet and mainnet per `dars/dars.lock` until v35 upload. See [[Release-2026-05-04-ocp-v34-major-upgrade]].

Production releases use package-scoped tags and automated `release.yml` ([ENG-467](https://github.com/fairmint/open-captable-protocol-daml/pull/223) / [[Package-Tag-Release-Process]]).

The npm package **`@fairmint/open-captable-protocol-daml-js`** is versioned separately (currently **0.3.5** on npm); that number comes from root `package.json`, not `daml.yaml`.

## All releases (this wiki)

| Date | Title | Networks |
|------|-------|----------|
| 2026-06-22 | [[Release-2026-06-22-ocp-v35-conversion-mechanism-validation]] | none (local backup) |
| 2026-06-22 | [[Release-2026-06-22-ocp-v35-sdk-scaffold]] | none (local backup) |
| 2026-05-04 | [[Release-2026-05-04-ocp-v34-major-upgrade]] | devnet, mainnet |
| 2026-05-04 | [[Release-2026-05-04-daml-extraction-fairmint-daml]] | n/a (repo split #216; OCP-only `dars/` / lockfile #217; `@fairmint/daml-js` for non-OCP JS) |
| 2026-03-05 | [[Release-2026-03-05-ocp-v32-pps-based-conversion-rename]] | devnet, mainnet |
| 2026-02-17 | [[Release-2026-02-17-ocp-v31-archive-captable]] | devnet |
| 2026-02-12 | [[Release-2026-02-12-ocp-v31-vesting-zero-portion]] | devnet, mainnet |
| 2026-02-03 | [[Release-2026-02-03-ocp-v31-major-upgrade]] | devnet, mainnet |
| 2026-01-15 | [[Release-2026-01-15-ocp-v29-major-upgrade]] | devnet, mainnet |
| 2026-01-13 | [[Release-2026-01-13-ocp-v28-major-upgrade]] | devnet, mainnet |
| 2026-01-13 | [[Release-2026-01-13-ocp-v27-major-upgrade]] | devnet, mainnet |
