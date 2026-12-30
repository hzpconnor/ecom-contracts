# Global conventions

Applies to every backend service, both BFFs, the gateway and both frontends.

## 1. Identity and authorization

- Keycloak realm `ecom`; issuer `https://auth.xinxi.space/realms/ecom`.
- `userId` is the JWT `sub` claim (UUID). Realm roles `customer` and `admin` are read from
  `realm_access.roles` and mapped to `ROLE_customer` / `ROLE_admin`.
- Service endpoints:
  - `/api/v1/**` requires a valid Bearer access token.
  - `/api/v1/admin/**` additionally requires `ROLE_admin`.
  - `/internal/v1/**` is unauthenticated, cluster-internal only and is never routed by the gateway.
- Anonymous read-only endpoints (no token) are allowed for catalogue browsing because the storefront
  is public: `GET /api/v1/categories`, `GET /api/v1/products`, `GET /api/v1/products/{productId}`,
  `POST /api/v1/products/summaries`, `GET /api/v1/prices/skus/{skuId}`,
  `POST /api/v1/prices/skus:batch`, `GET /api/v1/inventory/skus/{skuId}`,
  `POST /api/v1/inventory/skus:batch` and `POST /api/v1/users` (registration).
  Everything else under `/api/v1` requires a token.
- BFFs own the user session (HttpOnly cookie, server side in Redis) and forward the user access
  token to services. Frontends never see a token.
- Keycloak requires `firstName` and `lastName` in the user profile: user-service sets both from the
  display name when it creates a user, and the realm `ecom` has the `VERIFY_PROFILE` required action
  disabled, so a freshly registered user can log in without a profile completion screen.
- Services validate tokens as OAuth2 resource servers: issuer from `KEYCLOAK_ISSUER_URI`,
  JWKS from the in-cluster `KEYCLOAK_JWKS_URI` (avoids a round trip through the public tunnel).

## 2. HTTP

- JSON, UTF-8, `camelCase` field names.
- Base paths: `/api/v1` (public API of a service), `/internal/v1` (service to service).
- Money: integer minor units in fields suffixed `Cents` (for example `unitPriceCents`),
  plus `currency` (ISO 4217, `CNY`). Never floating point.
- Identifiers: UUID strings. Timestamps: ISO 8601 UTC, for example `2026-12-29T12:00:00Z`.
- Pagination: query `page` (0-based), `size` (default 20, max 100), `sort` (`field,asc` or `field,desc`).
  Response body: `{"items": [], "page": 0, "size": 20, "totalElements": 0, "totalPages": 0}`.
  `page < 0`, `size < 1` and `size > 100` are rejected with 400 `VALIDATION_ERROR`, never clamped.
  `sort` is accepted only where the OpenAPI document of the endpoint declares it; the sortable fields
  are listed there and an unknown field answers 400 `VALIDATION_ERROR`. An endpoint that does not
  declare `sort` ignores the parameter.
- Errors: RFC 9457 `application/problem+json`:

  ```json
  {
    "type": "https://ecom.xinxi.space/problems/ORDER_NOT_FOUND",
    "title": "Order not found",
    "status": 404,
    "detail": "Order 6f1c... does not exist",
    "instance": "/api/v1/orders/6f1c...",
    "code": "ORDER_NOT_FOUND",
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
  }
  ```

  Validation failures add `"errors": [{"field": "quantity", "message": "must be at least 1"}]`.
  `code` is stable, SCREAMING_SNAKE_CASE and listed per service in `api/*.yaml`. The shared handler
  adds 400 `MALFORMED_REQUEST` for a body it cannot read, 404 `NOT_FOUND` for an unmapped path and
  500 `INTERNAL_ERROR` for an unexpected failure. A wrong HTTP method on a mapped path and an
  unsupported request content type answer 405 `METHOD_NOT_ALLOWED` and 415 `UNSUPPORTED_MEDIA_TYPE` in
  the catalog services and in admin-bff; the other services answer 500 `INTERNAL_ERROR` for both.
- Idempotency: `Idempotency-Key` header (UUID) on `POST /api/v1/orders`. Other creates are
  idempotent by business key as specified in the OpenAPI documents.
- Correlation: accept `X-Request-Id`, echo it in the response, log it, and propagate it to
  downstream calls. A Kafka record carries the `traceId` of the envelope and a `traceparent` header
  when a trace is active (see `events.md`); `X-Request-Id` is not a Kafka header.
- No cookies and no server side session in services; only the BFFs use them.

## 3. Service to service calls

- OpenFeign with base URL `http://<service>.ecom-app.svc.cluster.local:8080`, bound from
  `ecom.clients.<name>.url`. No service registry and no client side load balancing: the URL is a
  Kubernetes DNS name that the JVM resolves.
- Propagate the caller `Authorization` header.
- Every Feign call is wrapped in a Resilience4j circuit breaker: through `CircuitBreakerFactory`
  (shop-bff, notification-service), through the Resilience4j `@CircuitBreaker` annotation with a
  fallback (order-service, payment-service) or through a `CircuitBreakerRegistry` of its own
  (admin-bff). A transport failure, a downstream 5xx or an open circuit surfaces as `503` with code
  `DOWNSTREAM_UNAVAILABLE`; a 4xx problem answer of the downstream service keeps its own status and
  code, and the BFFs do not count it as a breaker failure.
- A service never reads or writes another service database.

## 4. Events

See `events.md`. Producers use a transactional outbox; consumers are idempotent through a
`processed_events` table, or through Redis keys for a service without a database (cart-service).
JSON payloads, no schema registry. `ecom-commons.yaml` wraps the platform
`EventEnvelopeDeserializer` in Spring Kafka's `ErrorHandlingDeserializer`, so a record that is not a
valid envelope is logged and skipped instead of blocking the partition.

## 5. Data

- Database per service: one logical database and one dedicated role per service. Flyway owns the
  schema (`src/main/resources/db/migration/V*__*.sql`).
- No cross-service foreign keys. Cross-service references are plain UUID columns.
- Optimistic locking (`version`) on rows that can be updated concurrently: stock, coupons, orders.
- Timestamps are stored as `timestamptz`. Connection pool maximum size is 5 per service
  (PostgreSQL B hosts six services and `max_connections=50`).

## 6. Configuration

All configuration comes from environment variables so that manifests stay identical across services.

| Variable | Used by | Example |
| --- | --- | --- |
| `SPRING_APPLICATION_NAME` | all | `product-service` |
| `DB_URL` | services with PostgreSQL | `jdbc:postgresql://postgres-b.ecom-db.svc.cluster.local:5432/product` |
| `DB_USERNAME`, `DB_PASSWORD` | services with PostgreSQL | from secret `<service>-db-secret` |
| `KAFKA_BOOTSTRAP_SERVERS` | services with Kafka | `kafka.ecom-platform.svc.cluster.local:9092` |
| `REDIS_HOST`, `REDIS_PORT` | cart-service, BFFs | `redis.ecom-platform.svc.cluster.local`, `6379` |
| `REDIS_DATABASE` | cart-service `0`, BFFs `1` | `0` |
| `ES_URL`, `ES_INDEX` | product-service | `http://elasticsearch.ecom-platform.svc.cluster.local:9200`, `ecom-products` |
| `S3_ENDPOINT`, `S3_REGION` | product-service | `http://seaweedfs.ecom-platform.svc.cluster.local:8333`, `us-east-1` |
| `S3_ACCESS_KEY`, `S3_SECRET_KEY` | product-service | from secret `ecom-s3-secret` |
| `S3_IMAGES_BUCKET` | product-service | `images` |
| `KEYCLOAK_ISSUER_URI` | all | `https://auth.xinxi.space/realms/ecom` |
| `KEYCLOAK_JWKS_URI` | all | `http://keycloak.ecom-platform.svc.cluster.local:8080/realms/ecom/protocol/openid-connect/certs` |
| `KEYCLOAK_BASE_URL`, `KEYCLOAK_REALM` | user-service, BFFs | `http://keycloak.ecom-platform.svc.cluster.local:8080`, `ecom` |
| `KEYCLOAK_ADMIN_CLIENT_ID`, `KEYCLOAK_ADMIN_CLIENT_SECRET` | user-service | `ecom-backend`, from secret `user-service-keycloak-secret` |
| `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | BFFs | `ecom-shop-bff` / `ecom-admin-bff`, from secret `<bff>-oauth-secret` |
| `OTEL_COLLECTOR_ENDPOINT` | all | `http://otel-collector.ecom-platform.svc.cluster.local:4318` |
| `JAVA_TOOL_OPTIONS` | all | `-Xms256m -Xmx768m` (gateway `-Xmx384m`) |
| `TZ` | all | `UTC` |
| `<SERVICE>_URL` | every service and BFF that calls another service | optional override of `ecom.clients.<name>.url`, for example `http://product-service.ecom-app.svc.cluster.local:8080` |
| `SHOP_PUBLIC_BASE_URL` | shop-bff | `https://shop.xinxi.space` |
| `OAUTH_REDIRECT_URI` | admin-bff | `https://admin.xinxi.space/api/admin/login/oauth2/code/keycloak` |

## 7. Observability

- Actuator exposes `health` and `info` only. Probes: `/actuator/health/liveness` and
  `/actuator/health/readiness`. Both BFFs run under a context path, so their probes are
  `/api/shop/actuator/health/...` and `/api/admin/actuator/health/...`.
- Telemetry is pushed with OTLP over HTTP to `OTEL_COLLECTOR_ENDPOINT`:
  - metrics `management.otlp.metrics.export.url=<endpoint>/v1/metrics`
  - traces `management.opentelemetry.tracing.export.otlp.endpoint=<endpoint>/v1/traces`
  - logs `management.opentelemetry.logging.export.otlp.endpoint=<endpoint>/v1/logs`
- Resource attributes: `service.name` (Spring application name), `service.namespace=ecom`,
  `deployment.environment=functional-verification`.
- The collector already exports metrics to Prometheus (`:8889`), traces to Tempo and logs to Loki;
  services do not expose a Prometheus endpoint.
- Verified in the cluster: metrics and traces reach the collector. Application logs are NOT shipped to
  Loki yet: `ecom-commons` installs the OpenTelemetry logback appender, but the Spring Boot 4.2 OTLP
  log exporter does not activate, so the collector receives no log records. Until this is fixed, read
  application logs with `kubectl logs`; do not assume they are queryable in Loki.

## 8. Build and delivery

- Java 25, Spring Boot 4.2.1, Spring Cloud 2026.0.1, Maven. Parent POM `com.xinxi.ecom:ecom-parent`.
- No Lombok, no MapStruct: records for DTOs and events, plain classes for JPA entities.
- Image: `docker.io/ecom/<service-name>:<version>`, built with the Jib Maven plugin from base image
  `docker.m.daocloud.io/library/eclipse-temurin:25-jre-noble` (`jib:buildTar`), then imported into
  containerd (`sudo ctr -n k8s.io images import target/jib-image.tar`). The tar carries the pinned
  tag and `latest`, so remove the `latest` tag from containerd after the import. Manifests use
  `imagePullPolicy: Never` and pin the exact tag; `latest` is never used.
- The build host has no Docker daemon, so nothing may depend on Docker or Testcontainers.

## 9. Testing

- Unit tests: JUnit 5, AssertJ, Mockito, named `*Test`.
- Integration tests: named `*IT`, run by failsafe during `mvn verify`, using embedded PostgreSQL
  (`io.zonky.test:embedded-postgres`), embedded Kafka (`spring-kafka-test`) and embedded Redis
  (`com.github.codemonstur:embedded-redis`). Spring context tests use `@SpringBootTest` with
  test property overrides for the infrastructure endpoints.
- Every endpoint has at least one test for the happy path and one for the main error path.
- Integration tests extend `com.xinxi.ecom.commons.test.AbstractInfraIT`. It starts the infrastructure
  once per JVM and shares it, so tests must not assume an empty database. Prefer one
  `@SpringBootTest` class per module and group cases with `@Nested`; two classes with different
  context configuration create two contexts whose Kafka listeners of the same group would compete.
- Post-deployment smoke tests live in the `scripts/` directory of the owning team repository
  (`ecom-catalog/scripts/smoke-catalog.sh`, `ecom-fulfillment/scripts/smoke.sh`) and run on the ECS
  control plane host against in-cluster ClusterIP addresses.

## 10. Code style

- 4 spaces, no tabs, ASCII only source files, English comments, no wildcard imports.
- Base package `com.xinxi.ecom.<service>` (for example `com.xinxi.ecom.product`).
- Controllers are thin: validate, delegate to a service class, return DTOs. No entities in responses.

## 11. Platform building blocks

`com.xinxi.ecom:ecom-commons` provides the shared code. A service declares the infrastructure starters
it uses; the rest comes through auto configuration. `ecom-platform/ecom-service-template` is a
working reference: copy it.

| Need | Use |
| --- | --- |
| publish an event | `OutboxService.enqueue(topic, eventType, aggregateId, payload)` inside the business transaction, plus `OutboxSchema.DDL` in the service migration |
| consume events | `@KafkaListener` method taking `EventEnvelope<JsonNode>`; call `processedEventStore.tryMarkProcessed(group, event.eventId())` first inside `@Transactional`, then `event.payloadAs(Events.OrderCreated.class)` |
| event names, topics, payloads | `EventTypes`, `Topics`, `Events` |
| errors | throw `ApiException.notFound / badRequest / conflict / forbidden / unauthorized / serviceUnavailable`; the handler renders RFC 9457 |
| pagination | `PageResponse.of(items, page, size, totalElements)` |
| current user | `CurrentUser.requiredUserId()`, `CurrentUser.hasRole("admin")` |
| anonymous endpoints | `ecom.security.anonymous-paths` in `application.yaml`, entries like `GET /api/v1/products` |
| downstream calls | `@FeignClient(url = "${ecom.clients.<name>.url}")`; token propagation, problem+json error decoding and timeouts come from commons; wrap every call in a Resilience4j circuit breaker, through `CircuitBreakerFactory`, through the Resilience4j `@CircuitBreaker` annotation with a fallback or through a `CircuitBreakerRegistry` of its own (the Spring Cloud `@CircuitBreaker` annotation no longer exists in Spring Cloud 2026) |
| tests | `AbstractInfraIT`, `JwtTestSupport.customer(userId)` and `JwtTestSupport.admin(userId)` |

### Spring Boot 4 specifics

- Integrations are separate modules. A service that uses Flyway adds `spring-boot-starter-flyway`, one
  that uses Kafka adds `spring-boot-starter-kafka`, and a servlet service adds
  `spring-boot-starter-webmvc-test` (test scope) for `@WebMvcTest` and `@AutoConfigureMockMvc`.
- Jackson 3 (`tools.jackson.*`) is the default. Use `tools.jackson.databind.ObjectMapper`; do not use
  `com.fasterxml.jackson.databind` types in service code.
- `spring.jackson.serialization.write-dates-as-timestamps` no longer exists; dates are ISO 8601.
- `management.opentelemetry.resource-attributes` is a map, not a comma separated string.
- `application.yaml` starts with the shared defaults and puts service settings into a second document:

  ```yaml
  spring:
    config:
      import: classpath:ecom-commons.yaml
  ---
  spring:
    datasource:
      url: ${DB_URL}
      username: ${DB_USERNAME}
      password: ${DB_PASSWORD}
  ```

  `ecom-commons.yaml` already sets Jackson, JPA, Kafka, virtual threads, actuator, OTLP and
  `ecom.security`; a service only adds its datasource, Flyway, anonymous paths and client URLs.
