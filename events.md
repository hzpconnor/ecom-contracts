# Event catalogue

## Envelope

Every Kafka message is a JSON object:

```json
{
  "eventId": "0f6c9c2e-1f1a-4a5f-9c1a-2f8b7d6e5a4b",
  "eventType": "order.created",
  "occurredAt": "2026-12-29T12:00:00Z",
  "aggregateId": "6f1c2b3a-4d5e-6f70-8192-a3b4c5d6e7f8",
  "version": 1,
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "payload": {}
}
```

- Kafka key is `aggregateId`. Header `traceparent` is set when a trace is active.
- `eventId` is unique per event. Consumers deduplicate on `eventId` with a `processed_events`
  table keyed by `(consumer_group, event_id)`; cart-service has no database and keeps the markers in
  Redis (`ecom:processed:{consumerGroup}:{eventId}`, 7 day TTL).
- `version` starts at 1 and is bumped when a payload changes. Consumers ignore unknown fields.
- Producers write the event to their outbox in the same transaction as the state change, then a
  relay publishes it. Publishing is at least once.

## Catalogue

| eventType | Topic | Producer | Consumers | Trigger |
| --- | --- | --- | --- | --- |
| order.created | ecom.order.events | order-service | inventory-service, cart-service | order persisted as PENDING |
| order.awaiting-payment | ecom.order.events | order-service | notification-service | inventory reserved |
| order.paid | ecom.order.events | order-service | inventory-service, promotion-service, shipping-service | payment succeeded |
| order.cancelled | ecom.order.events | order-service | inventory-service, promotion-service, notification-service | cancel, expiry or reservation failure |
| order.refund-requested | ecom.order.events | order-service | payment-service | admin refund, or a payment that succeeded after the order was cancelled |
| order.refunded | ecom.order.events | order-service | inventory-service, shipping-service, notification-service | payment refunded |
| order.completed | ecom.order.events | order-service | notification-service | shipment delivered |
| inventory.reserved | ecom.inventory.events | inventory-service | order-service | all lines reserved |
| inventory.reservation-failed | ecom.inventory.events | inventory-service | order-service | shortage |
| inventory.committed | ecom.inventory.events | inventory-service | none | reservations committed |
| inventory.released | ecom.inventory.events | inventory-service | none | reservations released |
| inventory.restocked | ecom.inventory.events | inventory-service | none | refund restock |
| payment.created | ecom.payment.events | payment-service | none | payment created |
| payment.succeeded | ecom.payment.events | payment-service | order-service, notification-service | simulated success |
| payment.failed | ecom.payment.events | payment-service | notification-service | simulated failure, or an order that is no longer payable |
| payment.expired | ecom.payment.events | payment-service | none | timeout |
| payment.refunded | ecom.payment.events | payment-service | order-service | refund completed |
| shipment.created | ecom.shipment.events | shipping-service | none (acknowledged by notification-service, see the note below) | shipment prepared |
| shipment.dispatched | ecom.shipment.events | shipping-service | order-service, notification-service | admin dispatch |
| shipment.delivered | ecom.shipment.events | shipping-service | order-service, notification-service | admin delivery |
| shipment.cancelled | ecom.shipment.events | shipping-service | none (acknowledged by notification-service, see the note below) | refund |
| product.created | ecom.catalog.events | product-service | product-service (search index) | admin create, followed by one `sku.created` per SKU of the new product |
| product.updated | ecom.catalog.events | product-service | product-service (search index) | admin update |
| product.status-changed | ecom.catalog.events | product-service | product-service (search index) | status change |
| product.deleted | ecom.catalog.events | product-service | product-service (search index) | admin delete |
| sku.created | ecom.catalog.events | product-service | inventory-service, product-service (search index) | SKU added, or created together with a new product |
| sku.updated | ecom.catalog.events | product-service | product-service (search index) | SKU changed |
| category.updated | ecom.catalog.events | product-service | product-service (search index) | category changed |
| price.changed | ecom.pricing.events | pricing-service | none | price set to a different amount or currency; an unchanged price is a no-op and publishes nothing |
| coupon.claimed | ecom.promotion.events | promotion-service | notification-service | coupon claimed |
| coupon.redeemed | ecom.promotion.events | promotion-service | none | order paid |
| coupon.released | ecom.promotion.events | promotion-service | none | order cancelled, explicit release or reservation timeout |
| user.registered | ecom.user.events | user-service | notification-service | registration |

Consumer group name: `<consumer-service>.<producer-domain>`, for example `inventory-service.order`.

notification-service subscribes to the order, inventory, payment, shipment, promotion and user topics
with one consumer group per topic. It creates a notification for `user.registered`,
`order.awaiting-payment`, `order.cancelled`, `order.refunded`, `order.completed`, `payment.succeeded`,
`payment.failed`, `shipment.dispatched`, `shipment.delivered` and `coupon.claimed`; every other event on
those topics is acknowledged without a notification, `order.created` included (`ORDER_CREATED` of
`api/notification-service.yaml#/components/schemas/NotificationType` is never produced).

## Payloads

Shared fragments:

```json
"orderItem": {
  "skuId": "uuid", "productId": "uuid", "productTitle": "string", "skuCode": "string",
  "specs": {"color": "black"}, "imageUrl": "/media/p/{sha256}/list.jpg",
  "unitPriceCents": 19900, "quantity": 2, "lineDiscountCents": 1000, "linePayableCents": 38800
}
"address": {
  "recipientName": "string", "phone": "string", "province": "string", "city": "string",
  "district": "string", "detail": "string", "postalCode": "string"
}
```

### Order events (topic `ecom.order.events`)

| eventType | payload |
| --- | --- |
| order.created | orderId, orderNo, userId, items [orderItem], itemsTotalCents, discountTotalCents, payableCents, currency, couponCode (nullable), shippingAddress (address), expiresAt |
| order.awaiting-payment | orderId, orderNo, userId, payableCents, currency, expiresAt |
| order.paid | orderId, orderNo, userId, paymentId, paidAmountCents, currency, couponCode (nullable), items [orderItem], shippingAddress (address), paidAt |
| order.cancelled | orderId, orderNo, userId, reason (USER_CANCELLED, EXPIRED, OUT_OF_STOCK), couponCode (nullable), items [orderItem], cancelledAt |
| order.refund-requested | orderId, orderNo, userId, paymentId, amountCents, currency, reason, requestedAt |
| order.refunded | orderId, orderNo, userId, refundId, paymentId, amountCents, currency, items [orderItem], refundedAt |
| order.completed | orderId, orderNo, userId, completedAt |

### Inventory events (topic `ecom.inventory.events`)

| eventType | payload |
| --- | --- |
| inventory.reserved | orderId, userId, reservations [{skuId, quantity}], reservedAt |
| inventory.reservation-failed | orderId, userId, shortages [{skuId, requested, available}], reason (INSUFFICIENT_STOCK) |
| inventory.committed | orderId, userId, items [{skuId, quantity}], committedAt |
| inventory.released | orderId, userId, items [{skuId, quantity}], releasedAt |
| inventory.restocked | orderId, userId, items [{skuId, quantity}], restockedAt |

### Payment events (topic `ecom.payment.events`)

| eventType | payload |
| --- | --- |
| payment.created | paymentId, orderId, userId, amountCents, currency, attemptNo, expiresAt |
| payment.succeeded | paymentId, orderId, userId, amountCents, currency, paidAt |
| payment.failed | paymentId, orderId, userId, reason |
| payment.expired | paymentId, orderId, userId, expiredAt |
| payment.refunded | refundId, paymentId, orderId, userId, amountCents, currency, reason, refundedAt |

### Shipment events (topic `ecom.shipment.events`)

| eventType | payload |
| --- | --- |
| shipment.created | shipmentId, orderId, userId, createdAt |
| shipment.dispatched | shipmentId, orderId, userId, carrier, trackingNo, dispatchedAt |
| shipment.delivered | shipmentId, orderId, userId, deliveredAt |
| shipment.cancelled | shipmentId, orderId, userId, reason (always `ORDER_REFUNDED`), cancelledAt |

### Catalogue events (topic `ecom.catalog.events`)

| eventType | payload |
| --- | --- |
| product.created, product.updated, product.status-changed | productId, title, subtitle, categoryId, categoryName, status, mainImageBaseKey, skus [{skuId, skuCode, specs, status}], updatedAt |
| product.deleted | productId, deletedAt |
| sku.created, sku.updated | skuId, productId, skuCode, specs, status, updatedAt |
| category.updated | categoryId, parentId, name, slug, status, sortOrder, updatedAt |

### Pricing events (topic `ecom.pricing.events`)

| eventType | payload |
| --- | --- |
| price.changed | skuId, priceCents, previousPriceCents (nullable), currency, effectiveAt |

### Promotion events (topic `ecom.promotion.events`)

| eventType | payload |
| --- | --- |
| coupon.claimed | userCouponId, templateId, code, userId, claimedAt |
| coupon.redeemed | userCouponId, code, userId, orderId, redeemedAt |
| coupon.released | userCouponId, code, userId, orderId, releasedAt |

### User events (topic `ecom.user.events`)

| eventType | payload |
| --- | --- |
| user.registered | userId, email, displayName, registeredAt |

## Consumer rules

1. Deduplicate on `eventId` inside the same transaction as the side effect. cart-service writes its
   Redis marker outside a transaction; its side effect, deleting hash fields, is idempotent.
2. Ignore an event whose outcome is already reflected in the current state.
3. Never fail on an unknown `eventType`: log at debug and acknowledge.
4. Retry transient failures with the Spring Kafka default error handling. After the retries are
   exhausted, log at error with `eventId` and `aggregateId`; this environment has no dead letter topic.
