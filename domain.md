# Domain model, state machines and flows

Services own their schema; the fields below are the contract. `id` is a UUID unless stated otherwise.

## 1. Entities

### user-service (database `user`)

- `users`: id (= Keycloak `sub`), email, displayName, phone, status (ACTIVE, DISABLED), createdAt, updatedAt
- `addresses`: id, userId, recipientName, phone, province, city, district, detail, postalCode, isDefault, createdAt, updatedAt

### product-service (database `product`)

- `categories`: id, parentId (nullable), name, slug, sortOrder, status (ACTIVE, HIDDEN), createdAt, updatedAt
- `products`: id, title, subtitle, description, categoryId, status (DRAFT, ACTIVE, OFFLINE), mainImageBaseKey (nullable, `p/{sha256}`), createdAt, updatedAt
- `skus`: id, productId, skuCode (unique), specs (JSON object stored as text, at most 4000 characters, for example `{"color":"black","storage":"256G"}`), status (ACTIVE, DISABLED), createdAt, updatedAt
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
- `restock_log`: orderId (primary key), restockedAt - one row per restocked order, so that a repeated `order.refunded` does not restock twice

### payment-service (database `payment`)

- `payments`: id, orderId, userId, amountCents, currency, method (SIMULATED), status (PENDING, SUCCEEDED, FAILED, EXPIRED), attemptNo, expiresAt, completedAt, createdAt, updatedAt
- `refunds`: id, paymentId, orderId, userId, amountCents, reason, status (PENDING, SUCCEEDED, FAILED), createdAt, completedAt

### shipping-service (database `shipping`)

- `shipments`: id, orderId (unique), userId, status (PREPARING, DISPATCHED, DELIVERED, CANCELLED), carrier, trackingNo, address (JSON snapshot), items (JSON snapshot), dispatchedAt, deliveredAt, createdAt, updatedAt

### notification-service (database `notification`)

- `notifications`: id, userId, type, title, body, payload (JSON), readAt, createdAt
- `delivery_logs`: id, notificationId, channel (IN_APP, EMAIL, SMS), target (nullable), status (SENT, FAILED), detail (nullable), createdAt

## 2. State machines

### Order

```
PENDING --inventory.reserved--> AWAITING_PAYMENT --payment.succeeded--> PAID
PAID --shipment.dispatched--> SHIPPED --shipment.delivered--> COMPLETED
PENDING --inventory.reservation-failed--> CANCELLED
PENDING | AWAITING_PAYMENT --customer cancel or expiry--> CANCELLED
PAID | SHIPPED | COMPLETED --admin refund--> REFUNDING --payment.refunded--> REFUNDED
CANCELLED --payment.succeeded (late payment)--> REFUNDING --payment.refunded--> REFUNDED
```

No other transition is allowed. An event that does not match the current status is ignored and logged,
and so is a `payment.succeeded` whose `amountCents` differs from `payableCents`. The one exception is a
`payment.succeeded` for a `CANCELLED` order: the money was taken, so the order moves to `REFUNDING` and
requests the refund of that payment.

### Payment

`PENDING -> SUCCEEDED | FAILED | EXPIRED`. A refund is a separate `refunds` row that ends as `SUCCEEDED`.

### Shipment

`PREPARING -> DISPATCHED -> DELIVERED`; `PREPARING | DISPATCHED -> CANCELLED` on refund.

### Inventory reservation

`RESERVED -> COMMITTED` (order paid) or `RESERVED -> RELEASED` (order cancelled). A refund adds the
committed quantity back to the available stock and leaves the reservation `COMMITTED`.

### User coupon

`AVAILABLE -> RESERVED -> REDEEMED`; `RESERVED -> AVAILABLE` on release or on the reservation timeout
(`RESERVED -> RELEASED -> AVAILABLE` runs in one transaction, so `RELEASED` is never observable).
`EXPIRED` is never written: a coupon whose template window has ended stays `AVAILABLE` and is rejected
with 409 `COUPON_EXPIRED` by the calculation and by reserve.

## 3. Flows

### Create order (synchronous part, order-service)

1. Read `userId` from the JWT.
2. `product-service POST /api/v1/products/summaries`: snapshot title, skuCode, specs, image and the product and SKU status; the caller rejects a SKU that is not ACTIVE.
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
- shop-bff `POST /api/shop/orders/{orderId}/pay` calls `payment-service POST /api/v1/payments`, which verifies the order through `GET /internal/v1/orders/{orderId}` and never lets the payment outlive the `expiresAt` of the order.
- payment-service `POST /api/v1/payments/{paymentId}/simulate` with `SUCCESS` verifies the order again and only then emits `payment.succeeded`; when the order is no longer `AWAITING_PAYMENT` or has passed its `expiresAt`, the attempt ends as `FAILED` with 409 `ORDER_NOT_PAYABLE` and no `payment.succeeded` is emitted.
- order-service consumes `payment.succeeded`: AWAITING_PAYMENT -> PAID, emit `order.paid`. A `payment.succeeded` for a `CANCELLED` order (the cancel and the success crossed) moves it to `REFUNDING` and emits `order.refund-requested`.
- inventory-service consumes `order.paid`: reservations RESERVED -> COMMITTED.
- promotion-service consumes `order.paid`: reserved coupons -> REDEEMED.
- shipping-service consumes `order.paid`: create a PREPARING shipment, emit `shipment.created`.
- Admin dispatch (`POST /api/v1/admin/shipments/{id}/dispatch`) emits `shipment.dispatched`; order-service moves to SHIPPED. Admin delivery emits `shipment.delivered`; order-service moves to COMPLETED.
- notification-service consumes order, inventory, payment, shipment, promotion and user events and writes in-app notifications plus simulated email and SMS delivery logs; only the event types listed in `events.md` produce a notification.
- Timers: order-service cancels unpaid orders after `expiresAt` (30 minutes after creation) and emits `order.cancelled`; payment-service expires a pending payment at `min(createdAt + ecom.payment.ttl, expiresAt of the order)` and emits `payment.expired`; promotion-service releases coupon reservations older than 30 minutes.

### Refund

1. Admin calls `POST /api/v1/admin/orders/{orderId}/refund`.
2. order-service moves the order to REFUNDING and emits `order.refund-requested`. The same step runs when a `payment.succeeded` reaches order-service for a `CANCELLED` order (reason `PAYMENT_AFTER_CANCEL`).
3. payment-service consumes it, creates a refund for the amount of the payment (always `SUCCEEDED`; it logs a warning when the amount of the event differs) and emits `payment.refunded`.
4. order-service consumes `payment.refunded`: REFUNDING -> REFUNDED, emit `order.refunded`.
5. inventory-service adds the committed quantities back to the available stock (the reservations stay COMMITTED) and emits `inventory.restocked`, shipping-service cancels an undelivered shipment, notification-service informs the customer.

## 4. Business rules

- Prices are snapshotted on the order; later price changes never affect an existing order.
- At most one promotion applies (the one with the largest discount; ties go to the higher `priority`,
  then to the lower id, and a promotion that yields no discount is not applied). A coupon stacks on top
  of it. The total discount never exceeds the subtotal. Line discounts are distributed proportionally
  over every line and the last line absorbs the rounding remainder; a `CATEGORY` promotion counts only
  its own lines for its threshold and its discount amount.
- Inventory is reserved for the whole order or not at all.
- One pending payment per order at a time. A failed or expired attempt does not change the order
  status; the customer may retry until the order `expiresAt`. A payment can only succeed while the
  order is `AWAITING_PAYMENT` and before its `expiresAt`: `simulate` verifies both before it emits
  `payment.succeeded`.
- Cancellation is only possible before payment. After payment only a full refund is possible.
- A customer only sees own orders: an order of another user is reported as 404 `ORDER_NOT_FOUND`, for
  reading as well as for cancelling.
- The cart holds at most 50 distinct SKUs and 99 units per SKU.
- Registration creates the Keycloak user with role `customer` and the local profile row; if the local
  row cannot be created, the Keycloak user is deleted again. A Keycloak user that has no local row gets
  its profile on the first `GET` or `PUT /api/v1/users/me`, built from the token claims; that repair
  publishes no `user.registered` and the internal endpoints keep answering 404.
- A product can only be deleted while it is DRAFT. ACTIVE products are taken OFFLINE instead.

## 5. Synchronous dependency matrix

| Caller | Callee | Endpoint | Purpose |
| --- | --- | --- | --- |
| order-service | product-service | `POST /api/v1/products/summaries` | SKU snapshot and status |
| order-service | pricing-service | `POST /api/v1/prices/skus:batch` | unit prices |
| order-service | inventory-service | `POST /api/v1/inventory/skus:batch` | stock pre-check |
| order-service | user-service | `GET /internal/v1/users/{userId}/addresses/{addressId}` | address snapshot |
| order-service | promotion-service | `POST /api/v1/promotions/calculate`, `/coupons/reserve`, `/coupons/release` | totals and coupon |
| payment-service | order-service | `GET /internal/v1/orders/{orderId}` | verify status, amount, owner and expiresAt, before a payment is created and before it succeeds |
| notification-service | user-service | `GET /internal/v1/users/{userId}` | contact details |
| user-service | Keycloak | admin REST API | create user, assign role |
| shop-bff | all services | `/api/v1/**` | aggregation for the storefront |
| admin-bff | all services | `/api/v1/admin/**` | administration |
