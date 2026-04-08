# Equity certificate (Canton)

Soulbound-style equity certificate DAML alongside OCP. **Not** part of the `OcpFactory` → `CapTable` chain; see [[Contract-Diagram]].

## Packages

| Folder | `daml.yaml` name | Role |
|--------|------------------|------|
| `EquityCertificateShared/` | `EquityCertificateShared` | Shared types and validation |
| `EquityCertificate-v01/` | `EquityCertificate` | Certificate templates + registry (depends on shared + NFT DARs) |

Build order and membership: root [`multi-package.yaml`](https://github.com/fairmint/open-captable-protocol-daml/blob/main/multi-package.yaml).

## Layout

```
EquityCertificateShared/daml/Fairmint/EquityCertificate/
├── Types.daml
└── Shared/Validation.daml

EquityCertificate-v01/daml/Fairmint/EquityCertificate/
├── Certificate.daml
└── CertificateRegistry.daml
```

## Tests

`Test/` data-dependencies include both equity DARs; scripts under `Test/daml/Fairmint/EquityCertificate/` (e.g. `TestCertificate.daml`, `TestHelpers.daml`).

## Repo-wide notes

Shared DAML standards: [[Home]]. OCP/NFT context: [[OpenCapTable-Module]], [[Contract-Diagram]].
