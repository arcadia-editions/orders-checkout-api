# orders-checkout-api

> [!IMPORTANT]
> **The application was not built from the new specs.** The original version of this repository is the tag `website-docs/2026-12`.
>
> `orders-checkout-service-java` was built from [`release/service-all/v0.2.0`](https://github.com/arcadia-editions/orders-checkout-api/tree/release/service-all/v0.2.0), not from what came later. The new use cases, event models and flow are in [orders-domain](https://github.com/arcadia-editions/orders-domain), [catalog-domain](https://github.com/arcadia-editions/catalog-domain) and [fulfillment-domain](https://github.com/arcadia-editions/fulfillment-domain), tag `spec/2026-12`. The specs keep evolving, and the code is not rebuilt from them.

AsyncAPI-first service repository for the Arcadia Editions checkout contracts.

## Contents

- [SUMMARY.md](./SUMMARY.md): bounded context description, scope, and main domain elements
- [CHANGELOG.md](./CHANGELOG.md): documentation change history for this repository
- [domain-model.zdl](./domain-model.zdl): source of truth for the order aggregate, lifecycle, and events
- [asyncapi.yml](./asyncapi.yml): AsyncAPI contract generated from the ZDL model
- [openapi.yml](./openapi.yml): HTTP API contract generated from the ZDL model
- [avro/](./avro/): Avro event schemas referenced by the AsyncAPI document
