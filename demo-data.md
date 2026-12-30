# Demo data

Functional verification needs a small catalogue that every service can seed independently. The
identifiers below are fixed so that product, pricing and inventory rows line up without any
cross-service call.

Rules:

- Seeding happens in a Flyway migration of the owning service and is idempotent
  (`insert ... on conflict do nothing`).
- Seeded rows do NOT publish events. Consumers therefore never see them.
- product-service reindexes the Elasticsearch index from the database at startup when the index is
  empty, so seeded products become searchable.
- Display names are part of the seed and may be localized; the identifiers are the contract.

## Catalogue (product-service)

| Kind | id | Fields |
| --- | --- | --- |
| category | `11111111-1111-4111-8111-111111111101` | name 数码, slug `digital`, parent null, sortOrder 10, ACTIVE |
| category | `11111111-1111-4111-8111-111111111102` | name 服饰, slug `apparel`, parent null, sortOrder 20, ACTIVE |
| product | `22222222-2222-4222-8222-222222222201` | title 智能手机 X1, category `...1101`, status ACTIVE |
| product | `22222222-2222-4222-8222-222222222202` | title 无线耳机 A2, category `...1101`, status ACTIVE |
| product | `22222222-2222-4222-8222-222222222203` | title 纯棉 T 恤, category `...1102`, status ACTIVE |
| sku | `33333333-3333-4333-8333-333333333301` | product `...2201`, skuCode `X1-BLK-256`, specs {"颜色":"黑色","容量":"256G"}, ACTIVE |
| sku | `33333333-3333-4333-8333-333333333302` | product `...2201`, skuCode `X1-WHT-512`, specs {"颜色":"白色","容量":"512G"}, ACTIVE |
| sku | `33333333-3333-4333-8333-333333333303` | product `...2202`, skuCode `A2-STD`, specs {"版本":"标准版"}, ACTIVE |
| sku | `33333333-3333-4333-8333-333333333304` | product `...2203`, skuCode `TEE-M-WHT`, specs {"尺码":"M","颜色":"白色"}, ACTIVE |
| sku | `33333333-3333-4333-8333-333333333305` | product `...2203`, skuCode `TEE-L-WHT`, specs {"尺码":"L","颜色":"白色"}, ACTIVE |

Products carry a short Chinese description and no images; the storefront shows a placeholder when
`mainImageUrl` is absent (a property whose value is null is omitted from a response).

## Prices (pricing-service)

| skuId | priceCents | currency |
| --- | --- | --- |
| `33333333-3333-4333-8333-333333333301` | 499900 | CNY |
| `33333333-3333-4333-8333-333333333302` | 599900 | CNY |
| `33333333-3333-4333-8333-333333333303` | 79900 | CNY |
| `33333333-3333-4333-8333-333333333304` | 9900 | CNY |
| `33333333-3333-4333-8333-333333333305` | 9900 | CNY |

## Stock (inventory-service)

| skuId | availableQty |
| --- | --- | --- |
| `33333333-3333-4333-8333-333333333301` | 50 |
| `33333333-3333-4333-8333-333333333302` | 30 |
| `33333333-3333-4333-8333-333333333303` | 100 |
| `33333333-3333-4333-8333-333333333304` | 200 |
| `33333333-3333-4333-8333-333333333305` | 150 |

## Promotions (promotion-service)

| Kind | Fields |
| --- | --- |
| promotion | name 满 500 减 50, type FULL_REDUCTION, thresholdCents 50000, discountCents 5000, scopeType ALL, priority 10, status ACTIVE, startAt 2026-01-01T00:00:00Z, endAt 2030-01-01T00:00:00Z |
| coupon template | code `WELCOME50`, name 新人券, type FIXED_OFF, thresholdCents 20000, discountCents 5000, totalQuantity 1000, perUserLimit 1, status ACTIVE, startAt 2026-01-01T00:00:00Z, endAt 2030-01-01T00:00:00Z |

The promotion and coupon template identifiers are not fixed by this document; each service picks
stable ones and records them in its repository README.
