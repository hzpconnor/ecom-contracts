# Domain model, state machines and flows

Services own their schema; the fields below are the contract. `id` is a UUID unless stated otherwise.

## 1. Entities

### user-service (database `user`)

- `users`: id (= Keycloak `sub`), email, displayName, phone, status (ACTIVE, DISABLED), createdAt, updatedAt
- `addresses`: id, userId, recipientName, phone, province, city, district, detail, postalCode, isDefault, createdAt, updatedAt

### product-service (database `product`)

- `categories`: id, parentId (nullable), name, slug, sortOrder, status (ACTIVE, HIDDEN), createdAt, updatedAt
- `products`: id, title, subtitle, description, categoryId, status (DRAFT, ACTIVE, OFFLINE), mainImageBaseKey (nullable, `p/{sha256}`), createdAt, updatedAt
- `skus`: id, productId, skuCode (unique), specs (JSON object, for example `{"color":"black","storage":"256G"}`), status (ACTIVE, DISABLED), createdAt, updatedAt
- `product_images`: id, productId, skuId (nullable), role (MAIN, GALLERY), baseKey (`p/{sha256}`), originalExt (jpg, png or webp), contentType, width, height, sizeBytes, sortOrder, createdAt
  - object keys are `p/{sha256}/orig.{originalExt}`, `p/{sha256}/list.jpg` (max 800 px) and `p/{sha256}/thumb.jpg` (max 200 px); public URLs are `/media/{key}`

### pricing-service (database `pricing`)

- `sku_prices`: skuId (primary key), priceCents, currency, updatedAt
- `price_history`: id, skuId, priceCents, currency, changedBy, effectiveAt

### promotion-service (database `promotion`)

- `promotions`: id, name, type (FULL_REDUCTION, PERCENT_OFF), thresholdCents, discountCents, discountPercent, scopeType (ALL, CATEGORY), scopeCategoryId, priority, status (ACTIVE, INACTIVE), startAt, endAt, createdAt, updatedAt
- `coupon_templates`: id, code (unique), name, type (FIXED_OFF, PERCENT_OFF, FULL_REDUCTION), thresholdCents, discountCents, discountPercent, totalQuantity, claimedCount, perUserLimit, status (ACTIVE, INACTIVE), startAt, endAt, createdAt, updatedAt
- `user_coupons`: id, templateId, code, userId, status (AVAILABLE, RESERVED, REDEEMED, RELEASED, EXPIRED), orderId (nullable), claimedAt, reservedAt, usedAt, version

### cart-service (Redis database 0)

- `ecom:cart:{userId}`: hash, field `skuId`, value `{"quantity":2,"addedAt":"2026-12-29T12:00:00Z"}`

### order-service (database `order`)

- `orders`: id, orderNo (unique, `ORD` + yyyyMMdd + 6 characters), userId, status, itemsTotalCents, promotionDiscountCents, couponDiscountCents, discountTotalCents, payableCents, currency, couponCode (nullable), paymentId (nullable), shippingAddress (JSON snapshot), remark, cancelReason, expiresAt, paidAt, shippedAt, completedAt, cancelledAt, refundedAt, createdAt, updatedAt, version
- `order_items`: id, orderId, skuId, productId, productTitle, skuCode, specs (JSON), imageUrl, unitPriceCents, quantity, lineDiscountCents, linePayableCents
- `order_status_history`: id, orderId, fromStatus, toStatus, reason, createdAt
- `idempotency_keys`: userId, key, orderId, createdAt (unique on userId + key)

### inventory-service (database `inventory`)

- `stock`: skuId (primary key), availableQty, reservedQty, updatedAt, version
- `reservations`: id, orderId, skuId, quantity, status (RESERVED, COMMITTED, RELEASED), createdAt, updatedAt (unique on orderId + skuId)

### payment-service (database `payment`)

- `payments`: id, orderId, userId, amountCents, currency, method (SIMULATED), status (PENDING, SUCCEEDED, FAILED, EXPIRED), attemptNo, expiresAt, completedAt, createdAt, updatedAt
- `refunds`: id, paymentId, orderId, userId, amountCents, reason, status (PENDING, SUCCEEDED, FAILED), createdAt, completedAt

### shipping-service (database `shipping`)

- `shipments`: id, orderId (unique), userId, status (PREPARING, DISPATCHED, DELIVERED, CANCELLED), carrier, trackingNo, address (JSON snapshot), items (JSON snapshot), dispatchedAt, deliveredAt, createdAt, updatedAt

### notification-service (database `notification`)

- `notifications`: id, userId, type, title, body, payload (JSON), readAt, createdAt
- `delivery_logs`: id, notificationId, channel (IN_APP, EMAIL, SMS), target, status (SENT, FAILED), detail, createdAt

## 2. State machines

### Order

```
PENDING --inventory.reserved--> AWAITING_PAYMENT --payment.succeeded--> PAID
PAID --shipment.dispatched--> SHIPPED --shipment.delivered--> COMPLETED
PENDING --inventory.reservation-failed--> CANCELLED
PENDING | AWAITING_PAYMENT --customer cancel or expiry--> CANCELLED
PAID | SHIPPED | COMPLETED --admin refund--> REFUNDING --payment.refunded--> REFUNDED
```

No other transition is allowed. An event that does not match the current status is ignored and logged.

### Payment

`PENDING -> SUCCEEDED | FAILED | EXPIRED`. A refund is a separate `refunds` row that ends as `SUCCEEDED`.

### Shipment

`PREPARING -> DISPATCHED -> DELIVERED`; `PREPARING | DISPATCHED -> CANCELLED` on refund.

### Inventory reservation

`RESERVED -> COMMITTED` (order paid) or `RESERVED -> RELEASED` (order cancelled).

### User coupon

`AVAILABLE -> RESERVED -> REDEEMED`; `RESERVED -> RELEASED -> AVAILABLE`; `AVAILABLE -> EXPIRED`.

## 3. Flows

### Create order (synchronous part, order-service)

1. Read `userId` from the JWT.
2. `product-service POST /api/v1/products/summaries`: validate that product and SKU are ACTIVE; snapshot title, skuCode, specs, image.
3. `pricing-service POST /api/v1/prices/skus:batch`: unit prices; a missing price fails with 409 `PRICE_UNAVAILABLE`.
4. `inventory-service POST /api/v1/inventory/skus:batch`: pre-check; a shortage fails with 409 `OUT_OF_STOCK`.
5. `user-service GET /internal/v1/users/{userId}/addresses/{addressId}`: address snapshot; missing fails with 404 `ADDRESS_NOT_FOUND`.
6. `promotion-service POST /api/v1/promotions/calculate`: authoritative totals. With a `couponCode`, then `POST /api/v1/promotions/coupons/reserve`.
7. Persist order (PENDING), items, status history and the outbox row for `order.created` in one transaction; store the idempotency key.
8. If anything fails after step 6, release the coupon reservation with `POST /api/v1/promotions/coupons/release`.

### Asynchronous chain

- inventory-service consumes `order.created`: reserve all lines or nothing; emit `inventory.reserved` or `inventory.reservation-failed`.
- order-service consumes `inventory.reserved`: PENDING -> AWAITING_PAYMENT, emit `order.awaiting-payment`.
- order-service consumes `inventory.reservation-failed`: -> CANCELLED, emit `order.cancelled`.
- cart-service consumes `order.created`: remove the ordered SKUs from the cart.
- shop-bff `POST /api/shop/orders/{orderId}/pay` calls `payment-service POST /api/v1/payments`, which verifies the order through `GET /internal/v1/orders/{orderId}`.
- payment-service `POST /api/v1/payments/{paymentId}/simulate` with `SUCCESS` emits `payment.succeeded`.
- order-service consumes `payment.succeeded`: AWAITING_PAYMENT -> PAID, emit `order.paid`.
- inventory-service consumes `order.paid`: reservations RESERVED -> COMMITTED.
- promotion-service consumes `order.paid`: reserved coupons -> REDEEMED.
- shipping-service consumes `order.paid`: create a PREPARING shipment, emit `shipment.created`.
- Admin dispatch (`POST /api/v1/admin/shipments/{id}/dispatch`) emits `shipment.dispatched`; order-service moves to SHIPPED. Admin delivery emits `shipment.delivered`; order-service moves to COMPLETED.
- notification-service consumes order, payment, shipment and user events and writes in-app notifications plus simulated email and SMS delivery logs.
- Timers: order-service cancels unpaid orders after `expiresAt` (30 minutes after creation) and emits `order.cancelled`; payment-service expires pending payments after their `expiresAt`; promotion-service releases coupon reservations older than 30 minutes.

### Refund

1. Admin calls `POST /api/v1/admin/orders/{orderId}/refund`.
2. order-service moves the order to REFUNDING and emits `order.refund-requested`.
3. payment-service consumes it, creates a refund and emits `payment.refunded`.
4. order-service consumes `payment.refunded`: REFUNDING -> REFUNDED, emit `order.refunded`.
5. inventory-service restocks the committed lines, shipping-service cancels an undelivered shipment, notification-service informs the customer.

## 4. Business rules

- Prices are snapshotted on the order; later price changes never affect an existing order.
- At most one promotion applies (the one with the largest discount). A coupon stacks on top of it.
  The total discount never exceeds the subtotal. Line discounts are distributed proportionally and the
  last line absorbs the rounding remainder.
- Inventory is reserved for the whole order or not at all.
- One pending payment per order at a time. A failed or expired attempt does not change the order
  status; the customer may retry until the order `expiresAt`.
- Cancellation is only possible before payment. After payment only a full refund is possible.
- The cart holds at most 50 distinct SKUs and 99 units per SKU.
- Registration creates the Keycloak user with role `customer` and the local profile row; if the local
  row cannot be created, the Keycloak user is deleted again.
- A product can only be deleted while it is DRAFT. ACTIVE products are taken OFFLINE instead.

## 5. Synchronous dependency matrix

| Caller | Callee | Endpoint | Purpose |
| --- | --- | --- | --- |
| order-service | product-service | `POST /api/v1/products/summaries` | SKU snapshot and status |
| order-service | pricing-service | `POST /api/v1/prices/skus:batch` | unit prices |
| order-service | inventory-service | `POST /api/v1/inventory/skus:batch` | stock pre-check |
| order-service | user-service | `GET /internal/v1/users/{userId}/addresses/{addressId}` | address snapshot |
| order-service | promotion-service | `POST /api/v1/promotions/calculate`, `/coupons/reserve`, `/coupons/release` | totals and coupon |
| payment-service | order-service | `GET /internal/v1/orders/{orderId}` | verify status, amount and owner |
| notification-service | user-service | `GET /internal/v1/users/{userId}` | contact details |
| user-service | Keycloak | admin REST API | create user, assign role |
| shop-bff | all services | `/api/v1/**` | aggregation for the storefront |
| admin-bff | all services | `/api/v1/admin/**` | administration |
