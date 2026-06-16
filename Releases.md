# Releases

Release notes for **Open Cap Table** DAML in this repository. Releases that only affected packages now in [`fairmint/daml`](https://github.com/fairmint/daml) are not duplicated here; see that repo’s documentation.

Operational release steps live in [[Package-Tag-Release-Process]].

## Release file naming

```
YYYY-MM-DD-title.md
```

## Current package

**OpenCapTable-v34** (`0.0.1` in `daml.yaml`) is the active OCP package, deployed to devnet and mainnet per `dars/dars.lock`. Production releases use package-scoped tags and automated `release.yml` ([ENG-467](https://github.com/fairmint/open-captable-protocol-daml/pull/223) / [[Package-Tag-Release-Process]]). A full v34 release note page is **TBD**; v34 supersedes v32 on-chain (repo extraction #216 / `dars/` alignment #217).

The npm package **`@fairmint/open-captable-protocol-daml-js`** is versioned separately (currently **0.3.2** on npm); that number comes from root `package.json`, not `daml.yaml`.

## All releases (this wiki)

| Date | Title | Networks |
|------|-------|----------|
| 2026-05-04 | OpenCapTable-v34 `0.0.1` live (see `dars.lock`; full note TBD) | devnet, mainnet |
| 2026-05-04 | [[Release-2026-05-04-daml-extraction-fairmint-daml]] | n/a (repo split #216; OCP-only `dars/` / lockfile #217; `@fairmint/daml-js` for non-OCP JS) |
| 2026-03-05 | [[Release-2026-03-05-ocp-v32-pps-based-conversion-rename]] | devnet, mainnet |
| 2026-02-17 | [[Release-2026-02-17-ocp-v31-archive-captable]] | devnet |
| 2026-02-12 | [[Release-2026-02-12-ocp-v31-vesting-zero-portion]] | devnet, mainnet |
| 2026-02-03 | [[Release-2026-02-03-ocp-v31-major-upgrade]] | devnet, mainnet |
| 2026-01-15 | [[Release-2026-01-15-ocp-v29-major-upgrade]] | devnet, mainnet |
| 2026-01-13 | [[Release-2026-01-13-ocp-v28-major-upgrade]] | devnet, mainnet |
| 2026-01-13 | [[Release-2026-01-13-ocp-v27-major-upgrade]] | devnet, mainnet |
