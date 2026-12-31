# Changelog

Contract changes, newest first. A change here requires a version bump and a note to the other teams
(see README.md).

## 1.1.0 - 2026-12-31

A payment can no longer succeed for an order that is cancelled or expired.

- order-service: `InternalOrder` of `GET /internal/v1/orders/{orderId}` has a new required field
  `expiresAt` (`api/order-service.yaml`).
- payment-service: `POST /api/v1/payments` rejects an order that has passed its `expiresAt` with 409
  `ORDER_NOT_PAYABLE` and clamps the `expiresAt` of a new payment to the `expiresAt` of the order
  (`api/payment-service.yaml`, `domain.md`).
- payment-service: `POST /api/v1/payments/{paymentId}/simulate` with `SUCCESS` verifies the order
  again; when the order is no longer `AWAITING_PAYMENT` or has passed its `expiresAt`, the attempt
  ends as `FAILED` (`payment.failed` with reason `ORDER_NOT_PAYABLE`) and the call answers 409
  `ORDER_NOT_PAYABLE`.
- order-service: a `payment.succeeded` for a `CANCELLED` order moves it to `REFUNDING` and emits
  `order.refund-requested` with reason `PAYMENT_AFTER_CANCEL`, so that the money is refunded
  (`domain.md`, `events.md`).

## 1.0.0 - 2026-12-30

The contract set as it was when this file was created; earlier changes were not recorded.
