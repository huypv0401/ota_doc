# Webhooks API

Register callback URLs to receive real-time booking event notifications.

## Standards & References used on this page

| Standard                                  | Canonical doc URL                                                                                                  |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Stripe — Webhooks (guide)                 | [docs.stripe.com — Webhooks](https://docs.stripe.com/webhooks) · [Retries](https://docs.stripe.com/webhooks#retries) |
| Stripe — Webhook Endpoints (API)          | [docs.stripe.com — Webhook Endpoints API](https://docs.stripe.com/api/webhook_endpoints) · [Create](https://docs.stripe.com/api/webhook_endpoints/create) · [List](https://docs.stripe.com/api/webhook_endpoints/list) · [Delete](https://docs.stripe.com/api/webhook_endpoints/delete) · [Object reference](https://docs.stripe.com/api/webhook_endpoints/object) |
| Stripe — Event object                     | [docs.stripe.com — Event object](https://docs.stripe.com/api/events/object)                                        |
| Stripe — Idempotent requests              | [docs.stripe.com — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)                           |
| PayPal — Webhooks                         | [developer.paypal.com — Webhooks API](https://developer.paypal.com/api/rest/webhooks/)                             |
| Twilio — Webhooks                         | [twilio.com — Webhooks](https://www.twilio.com/docs/usage/webhooks)                                                |
| GitHub — Webhooks                         | [docs.github.com — Webhooks](https://docs.github.com/en/webhooks)                                                  |
| CNCF — CloudEvents 1.0                    | [github.com/cloudevents/spec — CloudEvents v1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md) |
| IETF — RFC 2104 (HMAC)                    | [rfc-editor.org — RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)                                                |
| IETF — RFC 4868 (HMAC-SHA-256)            | [rfc-editor.org — RFC 4868](https://www.rfc-editor.org/rfc/rfc4868)                                                |
| IETF — RFC 8446 (TLS 1.3)                 | [rfc-editor.org — RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)                                                |
| IETF — RFC 9110 §15.3.5 (204 No Content)  | [rfc-editor.org — RFC 9110 §15.3.5](https://www.rfc-editor.org/rfc/rfc9110#section-15.3.5)                         |
| W3C — Trace Context                       | [w3.org — Trace Context](https://www.w3.org/TR/trace-context/)                                                     |


| Method   | Path                                  | Standard reference                              |
|----------|---------------------------------------|-------------------------------------------------|
| `POST`   | `/webhooks/subscriptions`              | Stripe `POST /v1/webhook_endpoints`             |
| `GET`    | `/webhooks/subscriptions`              | Stripe `GET /v1/webhook_endpoints`              |
| `GET`    | `/webhooks/subscriptions/{id}`         | Stripe `GET /v1/webhook_endpoints/{id}`         |
| `PATCH`  | `/webhooks/subscriptions/{id}` 🚧 v2.1 | Stripe `POST /v1/webhook_endpoints/{id}` (update) |
| `DELETE` | `/webhooks/subscriptions/{id}`         | Stripe `DELETE /v1/webhook_endpoints/{id}`      |

All endpoints require `Authorization: Bearer {jwt}`.
See [Webhooks guide](../webhooks.md) for signature verification code samples.

---

## POST /webhooks/subscriptions

Register a callback URL for one or more event types.

> **Standard:** [Stripe `POST /v1/webhook_endpoints`](https://docs.stripe.com/api/webhook_endpoints/create).

!!! warning "Roadmap — fields planned for v2.1"
    **Request — planned:** `description` · `active` · `filters.{productTypes, minPaymentAmount}`
    **Response — planned:** `secretHint` · `lastDeliveryAt` · full `audit` block ·
    Event types `voucher.issued`, `voucher.used` ·
    `PATCH /webhooks/subscriptions/{id}` (update endpoint) ·
    `X-Sun-Delivery-Id` header on deliveries ·
    `subscription.{subscriptionId, deliveryAttempt}` in payload

### Request body

```json
{
  "callbackUrl": "https://your-server.example/webhooks/sun-ota",
  "events": [
    "booking.created", "booking.held", "booking.confirmed",
    "booking.cancelled", "booking.modified",
    "payment.paid", "payment.refunded"
  ],
  "secret": "whsec_a8b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7",
  "description": "Production webhook for booking events",
  "active": true,
  "filters": {
    "productTypes": ["HOTEL", "FLIGHT", "COMBO"],
    "minPaymentAmount": null
  }
}
```

| Field                  | Type     | Required | Standard origin                                  |
|------------------------|----------|----------|--------------------------------------------------|
| `callbackUrl`          | URI      | ✅       | Stripe `url` (HTTPS-only, TLS 1.2+)              |
| `events`               | enum[]   | ✅       | Stripe `enabled_events`                          |
| `secret`               | string   | ✅       | Stripe `secret`. HMAC-SHA256 key (≥32 chars)     |
| `description`          | string   | optional | Stripe `description`                             |
| `active`               | bool     | optional | Stripe `disabled` (inverted). Default `true`     |
| `filters.productTypes` | enum[]   | optional | Sun: filter events to specific product types     |
| `filters.minPaymentAmount` | int  | optional | Sun: only deliver events for bookings ≥ amount  |

### Response — `201 Created`

```json
{
  "data": {
    "subscriptionId": "wh-sub-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "callbackUrl": "https://your-server.example/webhooks/sun-ota",
    "events": [
      "booking.created", "booking.held", "booking.confirmed",
      "booking.cancelled", "booking.modified",
      "payment.paid", "payment.refunded"
    ],
    "description": "Production webhook for booking events",
    "status": "ACTIVE",
    "filters": {
      "productTypes": ["HOTEL", "FLIGHT", "COMBO"],
      "minPaymentAmount": null
    },
    "secretHint": "whsec_a8b3...c6d7",
    "lastDeliveryAt": null,
    "audit": {
      "createdAt": "2026-05-29T08:00:00.000Z",
      "createdBy": "ota-partner-abc",
      "updatedAt": "2026-05-29T08:00:00.000Z",
      "updatedBy": "ota-partner-abc",
      "version": 1
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "20b85f64-5717-4562-b3fc-2c963f66afc1",
    "traceId":   "2c092f3577b34da6a3ce929d0e0eaaaa",
    "timestamp": "2026-05-29T08:00:00.000Z"
  },
  "links": {
    "self":   "/api/v2/webhooks/subscriptions/wh-sub-7d3a9c10-...",
    "delete": "/api/v2/webhooks/subscriptions/wh-sub-7d3a9c10-..."
  }
}
```

| Field           | Standard origin                                  |
|-----------------|--------------------------------------------------|
| `subscriptionId`| Stripe `WebhookEndpoint.id`                      |
| `secretHint`    | First 8 + last 4 chars only — full secret never returned after create |
| `lastDeliveryAt`| Timestamp of most-recent delivery attempt        |

### Errors

| HTTP | `code`                              |
|------|-------------------------------------|
| 400  | `INVALID_CALLBACK_URL`, `INVALID_SECRET`, `INVALID_EVENT_TYPE` |
| 409  | `IDEMPOTENCY_KEY_CONFLICT`          |

---

## GET /webhooks/subscriptions

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "subscriptionId": "wh-sub-7d3a9c10-...",
        "callbackUrl": "https://your-server.example/webhooks/sun-ota",
        "events": ["booking.created", "booking.confirmed"],
        "status": "ACTIVE",
        "filters": { "productTypes": ["HOTEL", "FLIGHT"], "minPaymentAmount": null },
        "secretHint": "whsec_a8b3...c6d7",
        "lastDeliveryAt": "2026-05-29T07:55:12.000Z",
        "audit": { "createdAt": "2026-05-29T08:00:00.000Z", "updatedAt": "2026-05-29T07:55:12.000Z", "version": 1 }
      }
    ],
    "totalCount": 1
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## GET /webhooks/subscriptions/{id}

Identical shape to a single `items[]` entry above.

### Errors

| HTTP | `code`                  |
|------|-------------------------|
| 404  | `SUBSCRIPTION_NOT_FOUND`|

---

## PATCH /webhooks/subscriptions/{id}  🚧 planned v2.1

Update an existing subscription (events / callback / filters / active).
Not implemented in v2.1 — to update, delete the subscription and create a new one.

> **Standard:** [Stripe `POST /v1/webhook_endpoints/{id}` (update)](https://docs.stripe.com/api/webhook_endpoints) ·
> RFC 5789 ([PATCH method](https://www.rfc-editor.org/rfc/rfc5789))

### Request body (partial)

```json
{
  "events": ["booking.created", "booking.confirmed", "booking.cancelled"],
  "active": true,
  "filters": { "productTypes": ["HOTEL"] }
}
```

### Response — `200 OK`

Same shape as `POST` response with `audit.version` incremented.

---

## DELETE /webhooks/subscriptions/{id}

Permanently delete a subscription.

### Response — `204 No Content`

Per [RFC 9110 §15.3.5](https://www.rfc-editor.org/rfc/rfc9110#section-15.3.5).

---

## Supported event types

Naming follows `resource.action` (Stripe / GitHub / SendGrid convention).

| Event                  | Trigger                                                |
|------------------------|--------------------------------------------------------|
| `booking.created`      | New booking created (`ON_HOLD`)                        |
| `booking.held`         | Inventory reserved (status remains `ON_HOLD`)          |
| `booking.confirmed`    | Booking confirmed (`CONFIRMED`)                        |
| `booking.modified`     | Booking details updated                                |
| `booking.cancelled`    | Booking cancelled (`CANCELLED`)                        |
| `payment.paid`         | Payment completed                                      |
| `payment.refunded`     | Refund processed                                       |
| `voucher.issued`       | Voucher generated and available for download           |
| `voucher.used`         | Voucher redeemed at the supplier                       |

---

## Callback payload (delivered to your URL)

> **Standard:** [Stripe Event object](https://docs.stripe.com/api/events/object) shape. Compatible with [CloudEvents 1.0](https://github.com/cloudevents/spec) (field-name mapping in the table below).

### Example — `booking.confirmed`

```json
{
  "eventId": "evt-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
  "eventType": "booking.confirmed",
  "occurredAt": "2026-07-01T08:15:00.000Z",
  "apiVersion": "2.0",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "subscription": {
    "subscriptionId": "wh-sub-7d3a9c10-...",
    "deliveryAttempt": 1
  },
  "data": {
    "bookingId": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-2607-000123",
    "partnerOrderRef": "ABC-2026-001",
    "productType": "HOTEL",
    "status": "CONFIRMED",
    "previousStatus": "ON_HOLD",
    "changeType": "MODIFIED",
    "totalPayment": { "amount": 1500000, "currency": "VND", "minorUnits": 0 },
    "currency": "VND",
    "confirmedAt": "2026-07-01T08:15:00.000Z",
    "summary": "Novotel Da Nang · 2 nights · 2 adults + 1 child"
  }
}
```

### Required headers on every delivery

| Header              | Standard origin                                            |
|---------------------|------------------------------------------------------------|
| `Content-Type`      | `application/json`                                         |
| `X-Sun-Signature`   | Stripe `Stripe-Signature` pattern — HMAC-SHA256 hex digest of body using `secret` |
| `X-Sun-Timestamp`   | Unix epoch seconds. Reject if drift > 5 min                |
| `X-Sun-Event-Id`    | UUID — for deduplication                                   |
| `X-Sun-Delivery-Id` | UUID — unique per attempt (different on each retry)        |
| `User-Agent`        | `Sun-OTA-Webhook/2.1`                                      |
| `traceparent`       | [W3C Trace Context](https://www.w3.org/TR/trace-context/) — optional, for partner tracing correlation |

### Field mapping — Sun ↔ CloudEvents 1.0

| Sun field         | CloudEvents field                                          |
|-------------------|------------------------------------------------------------|
| `eventId`         | `id`                                                       |
| `eventType`       | `type` (with `com.sunplatform.ota.` prefix in CE export)   |
| `occurredAt`      | `time`                                                     |
| `apiVersion`      | `specversion`                                              |
| `data`            | `data`                                                     |

!!! danger "Always verify the signature"
    [RFC 2104 HMAC](https://www.rfc-editor.org/rfc/rfc2104) signature verification
    is mandatory. Reject events with invalid `X-Sun-Signature` or stale
    `X-Sun-Timestamp` (drift > 5 min). Deduplicate on `X-Sun-Event-Id`.
    See [Webhooks guide](../webhooks.md#signature-verification) for code samples.

---

## Retry policy

Matches [Stripe webhook retry schedule](https://docs.stripe.com/webhooks#retries).

| Attempt | Delay     |
|---------|-----------|
| 1       | Immediate |
| 2       | ~1 min    |
| 3       | ~5 min    |
| 4       | ~30 min   |
| 5       | ~2 h      |
| 6       | ~8 h      |

Your endpoint must return `2xx` within **5 seconds** to acknowledge. After
6 failed attempts the event moves to a dead-letter queue — contact integration
team to replay.
