# Topology

## Namespaces

| Namespace | Contents |
| --- | --- |
| `ecom-platform` | gateway, nginx, keycloak, kafka, redis, elasticsearch, seaweedfs, cloudflared, observability (existing) |
| `ecom-db` | postgres-a, postgres-b, postgres-c, postgres-d (existing) |
| `ecom-app` | the 10 business services plus shop-bff and admin-bff (new) |

## Services

All in `ecom-app`, all listening on port 8080, in-cluster DNS `http://<name>.ecom-app.svc.cluster.local:8080`.

| Service | Repo | Database | Notes |
| --- | --- | --- | --- |
| user-service | ecom-catalog | postgres-b / `user` | creates Keycloak users through the admin API |
| product-service | ecom-catalog | postgres-b / `product` | SeaweedFS `images` bucket, Elasticsearch index |
| pricing-service | ecom-catalog | postgres-b / `pricing` | |
| promotion-service | ecom-catalog | postgres-b / `promotion` | |
| cart-service | ecom-trade | Redis db 0 | no PostgreSQL |
| order-service | ecom-trade | postgres-a / `order` | |
| inventory-service | ecom-trade | postgres-a / `inventory` | |
| payment-service | ecom-trade | postgres-c / `payment` | simulated cashier |
| shipping-service | ecom-fulfillment | postgres-b / `shipping` | |
| notification-service | ecom-fulfillment | postgres-b / `notification` | |
| shop-bff | ecom-storefront | Redis db 1 (sessions) | context path `/api/shop` |
| admin-bff | ecom-admin | Redis db 1 (sessions) | context path `/api/admin` |

The gateway `spring-cloud-gateway` stays in `ecom-platform` and replaces the nginx placeholder Pod.

## Platform endpoints

| Component | DNS | Port |
| --- | --- | --- |
| PostgreSQL A | `postgres-a.ecom-db.svc.cluster.local` | 5432 |
| PostgreSQL B | `postgres-b.ecom-db.svc.cluster.local` | 5432 |
| PostgreSQL C | `postgres-c.ecom-db.svc.cluster.local` | 5432 |
| Kafka | `kafka.ecom-platform.svc.cluster.local` | 9092 |
| Redis | `redis.ecom-platform.svc.cluster.local` | 6379 |
| Elasticsearch | `elasticsearch.ecom-platform.svc.cluster.local` | 9200 |
| SeaweedFS S3 | `seaweedfs.ecom-platform.svc.cluster.local` | 8333 |
| Keycloak | `keycloak.ecom-platform.svc.cluster.local` | 8080 (answers with or without `Host: auth.xinxi.space`; the issuer is always the public URL) |
| OTel Collector | `otel-collector.ecom-platform.svc.cluster.local` | 4317 gRPC, 4318 HTTP |

## Ingress

Public request path: Cloudflare edge (TLS) -> Tunnel -> cloudflared Pod -> nginx Service ->
Kubernetes Service.

| Hostname | nginx behaviour |
| --- | --- |
| `shop.xinxi.space` | `/api/*` -> gateway; `/media/*` -> SeaweedFS `images` bucket (404 when missing, immutable cache); everything else -> `frontend/shop/` with SPA fallback to `frontend/shop/index.html` |
| `admin.xinxi.space` | same, but static files from `frontend/admin/` |
| `api.xinxi.space` | not served by nginx; the Tunnel points straight at the gateway Service |

Gateway routes (Spring Cloud Gateway, no prefix stripping):

| Path | Target |
| --- | --- |
| `/api/shop/**` | `http://shop-bff.ecom-app.svc.cluster.local:8080` |
| `/api/admin/**` | `http://admin-bff.ecom-app.svc.cluster.local:8080` |

Services themselves are not reachable through the gateway. `admin.xinxi.space` must additionally be
protected by a Cloudflare Access policy (configured in the Cloudflare dashboard).

## Kafka topics

One topic per producing domain, 1 partition, replication factor 1, message key = `aggregateId`.

| Topic | Producer | Consumer groups |
| --- | --- | --- |
| `ecom.order.events` | order-service | `inventory-service.order`, `cart-service.order`, `promotion-service.order`, `shipping-service.order`, `notification-service.order`, `payment-service.order`; order-service does not consume its own topic |
| `ecom.inventory.events` | inventory-service | `order-service.inventory`, `notification-service.inventory` |
| `ecom.payment.events` | payment-service | `order-service.payment`, `notification-service.payment` |
| `ecom.shipment.events` | shipping-service | `order-service.shipment`, `notification-service.shipment` |
| `ecom.catalog.events` | product-service | `product-service.catalog` (search index), `inventory-service.catalog` |
| `ecom.pricing.events` | pricing-service | none |
| `ecom.promotion.events` | promotion-service | `notification-service.promotion` |
| `ecom.user.events` | user-service | `notification-service.user` |

Consumer group naming: `<consumer-service>.<producer-domain>`.

## Redis keys

| Key | Owner | Type |
| --- | --- | --- |
| `ecom:cart:{userId}` | cart-service | hash, field `skuId`, value JSON `{"quantity":2,"addedAt":"..."}`, no TTL |
| `ecom:processed:{consumerGroup}:{eventId}` | cart-service | string, consumer idempotency marker, 7 day TTL |
| `ecom:session:*` | shop-bff, admin-bff | Spring Session, namespace `ecom:session`, database 1 |

Redis runs with `maxmemory 128Mi` and `noeviction`; cart and session data must stay small. A cart key
is removed only by `DELETE /api/v1/cart` or by an `order.created` event.

## Elasticsearch

Index `ecom-products`, owned by product-service, refreshed from `ecom.catalog.events`. It holds
searchable text and filter fields only, never prices; the BFF enriches results with pricing-service.
Accessed over plain HTTP (`RestClient`), no Spring Data Elasticsearch.

## SeaweedFS buckets

| Bucket | Contents | Access |
| --- | --- | --- |
| `frontend` | `shop/` and `admin/` static bundles (existing mock page stays at the bucket root) | anonymous `s3:GetObject` for nginx |
| `images` | product images, keys `p/{sha256}/orig.{ext}`, `p/{sha256}/list.jpg`, `p/{sha256}/thumb.jpg` | anonymous `s3:GetObject` for nginx, writes with `ecom-backend` credentials |

Public image URL: `https://shop.xinxi.space/media/p/{sha256}/list.jpg`.

## Secrets in `ecom-app`

| Secret | Keys | Used by |
| --- | --- | --- |
| `<service>-db-secret` | `username`, `password` | every service with PostgreSQL |
| `ecom-s3-secret` | `access-key`, `secret-key` | product-service |
| `user-service-keycloak-secret` | `client-id`, `client-secret` | user-service (client `ecom-backend`) |
| `shop-bff-oauth-secret` | `client-id`, `client-secret` | shop-bff (client `ecom-shop-bff`) |
| `admin-bff-oauth-secret` | `client-id`, `client-secret` | admin-bff (client `ecom-admin-bff`) |

Secrets are created by `ecom-platform/scripts/bootstrap-app-secrets.sh` and never committed.

## Images

`docker.io/ecom/<service-name>:<version>` for the 12 services and BFFs plus
`docker.io/ecom/gateway:<version>`; imported into containerd on acrosswall, `imagePullPolicy: Never`.

## Resource specs

Per Pod, from the platform planning documents:

| Workload | CPU request / limit | Memory request / limit | JVM heap |
| --- | --- | --- | --- |
| each of the 10 services | 250m / none | 1Gi / 1.5Gi | 768m |
| shop-bff, admin-bff | 250m / none | 1Gi / 1.5Gi | 768m |
| gateway | 500m / none | 512Mi / 768Mi | 384m |
