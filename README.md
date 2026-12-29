# ecom-contracts

Single source of truth for the cross-team contracts of the e-commerce platform.
Every team implements against these documents. A change here requires a version bump
in `CHANGELOG.md` and a note to the other teams.

## Repositories (all on acrosswall, `~/repos`)

| Repo | Team | Contents |
| --- | --- | --- |
| ecom-contracts | architecture | this repo: conventions, topology, domain, events, OpenAPI specs |
| ecom-platform | platform | parent POM, ecom-commons, gateway, service template, cluster manifests, Keycloak / DB / Kafka bootstrap, smoke tests |
| ecom-catalog | catalog and user | user-service, product-service, pricing-service, promotion-service |
| ecom-trade | trade | cart-service, order-service, inventory-service, payment-service |
| ecom-fulfillment | fulfillment | shipping-service, notification-service |
| ecom-storefront | business | shop-bff, web-shop |
| ecom-admin | business | admin-bff, web-admin |

## Documents

| File | Purpose |
| --- | --- |
| conventions.md | global rules: auth, HTTP, errors, pagination, config, observability, build, test |
| topology.md | namespaces, DNS names, ports, databases, topics, keys, secrets, resources, ingress |
| domain.md | entities, state machines, flows, business rules |
| events.md | event envelope and the full event catalogue |
| demo-data.md | fixed identifiers of the seeded demo catalogue, prices, stock and promotions |
| api/*.yaml | OpenAPI 3.1 per service and per BFF |

## Environment

Functional verification only: single worker node (acrosswall), no HA, no backups, no RPS target.
Public hostnames: `shop.xinxi.space`, `admin.xinxi.space`, `api.xinxi.space`, `auth.xinxi.space`.
