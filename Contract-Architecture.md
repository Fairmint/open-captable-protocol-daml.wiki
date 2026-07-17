# Contract architecture

```text
OcpFactory --AuthorizeIssuer--> IssuerAuthorization
IssuerAuthorization --CreateCapTable--> Issuer + CapTable
CapTable --UpdateCapTable--> OCF objects and transactions
```

The system operator controls `AuthorizeIssuer`. The issuer observes and consumes that authorization.
The resulting Issuer contract is signed by both issuer and system operator, preserving explicit role
separation.

## CapTable aggregate

`CapTable` stores the current contract ID for each OCF object ID. Issuances also have security-ID
indexes so later transactions validate the correct security type. Issuer is special: there is one
issuer contract per table and it is edit-only through the aggregate.

`UpdateCapTable` processes deletes, then regular edits in caller order, then dependency-tiered
creates. Each edit archives and recreates its object atomically. Callers must use the returned new
CapTable contract ID.

The aggregate is generated. Change
[`captable-config.yaml`](https://github.com/Fairmint/open-captable-protocol-daml/blob/main/scripts/codegen/captable-config.yaml),
the [generator](https://github.com/Fairmint/open-captable-protocol-daml/blob/main/scripts/codegen/generate-captable.ts),
or its [templates](https://github.com/Fairmint/open-captable-protocol-daml/tree/main/scripts/codegen/templates),
then regenerate; do not hand-edit `CapTable.daml`.

## Drill down

- [`OcpFactory.daml`](https://github.com/Fairmint/open-captable-protocol-daml/blob/main/OpenCapTable-v34/daml/Fairmint/OpenCapTable/OcpFactory.daml)
- [`IssuerAuthorization.daml`](https://github.com/Fairmint/open-captable-protocol-daml/blob/main/OpenCapTable-v34/daml/Fairmint/OpenCapTable/IssuerAuthorization.daml)
- [OCF modules](https://github.com/Fairmint/open-captable-protocol-daml/tree/main/OpenCapTable-v34/daml/Fairmint/OpenCapTable/OCF)
