# orders-checkout-api

> [!IMPORTANT]
> **The application was not built from the new specs.** `main` is the current spec, and `website-docs/2026-12` the original one.
>
> Which code corresponds to which tag of the specs is in the README of each service: [orders-checkout-service-java](https://github.com/arcadia-editions/orders-checkout-service-java).

AsyncAPI-first service repository for the Arcadia Editions checkout contracts.

## Contents

- [SUMMARY.md](./SUMMARY.md): bounded context description, scope, and main domain elements
- [CHANGELOG.md](./CHANGELOG.md): documentation change history for this repository
- [domain-model.zdl](./domain-model.zdl): source of truth for the order aggregate, lifecycle, and events
- [asyncapi.yml](./asyncapi.yml): AsyncAPI contract generated from the ZDL model
- [openapi.yml](./openapi.yml): HTTP API contract generated from the ZDL model
- [avro/](./avro/): Avro event schemas referenced by the AsyncAPI document
