# Equity certificate (Canton)

Soulbound-style equity certificate DAML alongside OCP. **Not** part of the `OcpFactory` → `CapTable` chain; see [[Contract-Diagram]].

## Where the DAML lives

After [#216](https://github.com/Fairmint/open-captable-protocol-daml/pull/216), **`EquityCertificateShared`** and **`EquityCertificate`** sources are in **[`fairmint/daml`](https://github.com/fairmint/daml)** (not in `open-captable-protocol-daml`). Use **`@fairmint/daml-js`** for generated TypeScript.

This repo’s **`multi-package.yaml`** only lists OpenCapTable + Test.

## Tests

Any equity-certificate DAML Script tests that depend on those packages consume **built DARs** (from `fairmint/daml` or published artifacts), not in-repo folders here.

## Repo-wide notes

Shared DAML standards: [[Home]]. OCP factory chain: [[OpenCapTable-Module]], [[Contract-Diagram]].
