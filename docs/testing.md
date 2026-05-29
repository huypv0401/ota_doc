# Testing Guide

This guide covers how to use the SIT (System Integration Testing) environment
to validate your integration before going live.

---

## SIT Environment

| Property        | Value                                                  |
|----------------|--------------------------------------------------------|
| Base URL       | `https://api-sit.sunplatform.example/api/v2`           |
| Purpose        | Integration testing and certification                  |
| Data           | Synthetic test data (not real inventory)               |
| Rate limits    | Same as production                                     |
| Availability   | 24/7 (maintenance windows communicated in advance)     |

!!! info "SIT vs Production"
    SIT uses synthetic data and test supplier connections. No real bookings
    are created. Production credentials are issued only after SIT certification.

---

## Test Credentials

Contact the integration team to receive:

- `clientId` and `clientSecret` for SIT
- Test hotel IDs, flight routes, and ticket IDs
- Sample Postman collection with pre-configured SIT environment

---

## Test Scenarios

### Authentication

| # | Scenario                                | Expected Result                |
|---|----------------------------------------|--------------------------------|
| 1 | Valid credentials                      | `200` with access token        |
| 2 | Invalid `clientSecret`                 | `401 TOKEN_INVALID`            |
| 3 | Expired token used in API call         | `401 TOKEN_EXPIRED`            |
| 4 | Missing `Authorization` header         | `401 UNAUTHENTICATED`          |

### Hotel Booking (Happy Path)

| # | Step                                    | Expected Result                |
|---|----------------------------------------|--------------------------------|
| 1 | `POST /hotels/availability`            | Hotel list with pricing        |
| 2 | `POST /hotels/confirm-price`           | `quoteId` with TTL             |
| 3 | `POST /hotels/book` + Idempotency-Key | Booking with status `ON_HOLD`  |
| 4 | `POST /hotels/confirm` + Idempotency-Key | Status → `CONFIRMED`       |
| 5 | `GET /bookings/{id}/vouchers`        | Voucher list                   |

### Hotel Booking (Cancellation)

| # | Step                                    | Expected Result                |
|---|----------------------------------------|--------------------------------|
| 1 | Complete steps 1–3 above (up to ON_HOLD)  | Status = `ON_HOLD`          |
| 2 | `POST /hotels/cancel`                  | Status → `RELEASED` (no fee)  |
| 3 | Complete steps 1–4 above (up to CONFIRMED)| Status = `CONFIRMED`        |
| 4 | `GET /bookings/{id}/cancel-preview`    | Fee estimate                   |

### Error Handling

| # | Scenario                                | Expected Result                |
|---|----------------------------------------|--------------------------------|
| 1 | Invalid date range (checkout < checkin)| `400 INVALID_DATE_RANGE`       |
| 2 | Expired `quoteId`                      | `410 QUOTE_EXPIRED`            |
| 3 | Duplicate `Idempotency-Key` same body  | Original response (cached)     |
| 4 | Duplicate `Idempotency-Key` diff body  | `409 IDEMPOTENCY_KEY_CONFLICT` |
| 5 | Missing required field                 | `422 VALIDATION_ERROR`         |
| 6 | Room sold out between price and book   | `409 ROOM_UNAVAILABLE`         |
| 7 | Price changed between search and confirm | `409 PRICE_CHANGED`          |
| 8 | Currency mismatch across flow steps    | `400 CROSS_FIELD_VALIDATION`   |

### Timeout Recovery

| # | Scenario                                | Expected Result                |
|---|----------------------------------------|--------------------------------|
| 1 | Book times out                         | Check `GET /bookings?partnerOrderRef=` |
| 2 | Booking found after timeout          | Do NOT retry                   |
| 3 | Booking not found, retry same idempotency key | Original or new response  |

### Webhooks

| # | Scenario                                | Expected Result                |
|---|----------------------------------------|--------------------------------|
| 1 | Create subscription                    | `201` with subscription ID     |
| 2 | Complete a booking (confirm)           | Receive `booking.confirmed` event |
| 3 | Verify `X-Signature` matches           | Signature valid                |
| 4 | Replay with stale `X-Timestamp`        | Reject (drift > 5 min)        |

---

## SIT Certification Checklist

Before requesting Production credentials, verify all items below.
This checklist is built on neutral public standards
(OpenAPI 3.0.3, OpenTravel 2.0, IATA NDC, IETF / W3C RFCs) and corroborated
by certification requirements from Agoda, Booking.com, and Expedia partner
programs.

### Transport & Security

- [ ] All API calls use **HTTPS with TLS 1.2+** (no HTTP, no TLS 1.0/1.1)
- [ ] `Accept-Encoding: gzip` is sent on all requests
- [ ] Server IP ranges submitted to integration team for whitelisting
- [ ] DNS TTL set to 5 minutes or less

### Authentication

- [ ] Token refresh logic works automatically (no manual intervention)
- [ ] Token is cached and refreshed at ~80% of TTL (not per-request)
- [ ] `401 TOKEN_EXPIRED` triggers automatic re-authentication + retry

### Booking Flow

- [ ] All test scenarios above pass (happy path + cancellation)
- [ ] Data consistency maintained across flow (currency, dates, occupancy, language)
- [ ] `quoteId` TTL respected (re-confirm price if expired)
- [ ] Prices calculated from integer `amount` field (not `displayAmount`)
- [ ] Cancellation policies displayed to end-user before booking

### Error Handling & Resilience

- [ ] All error codes handled gracefully (no crashes or unhandled exceptions)
- [ ] `409 PRICE_CHANGED` triggers re-confirm-price and user notification
- [ ] `409 ROOM_UNAVAILABLE` / `HOTEL_UNAVAILABLE` shows specific user message
- [ ] Booking timeout recovery implemented (check booking → retry with same key)
- [ ] Rate limit handling (`429`) respects `Retry-After` header
- [ ] `503 SERVICE_UNAVAILABLE` handled with `Retry-After` backoff
- [ ] Circuit breaker implemented for repeated `5xx` errors

### Idempotency

- [ ] `Idempotency-Key` sent on all `/book` and `/confirm` endpoints
- [ ] Same key reused on timeout retries (never a new key)
- [ ] `Idempotency-Key` recommended on `/cancel` endpoints

### Webhooks

- [ ] Webhook signature verification (`X-Signature`) implemented
- [ ] Webhook replay protection (`X-Timestamp` drift check) implemented
- [ ] Webhook deduplication (`X-Event-Id`) implemented
- [ ] Webhook endpoint returns `200 OK` within 5 seconds

### Observability

- [ ] `requestId` and `traceId` logged for every API call and error
- [ ] `X-Request-Id` sent as client-generated UUID on every request
- [ ] `partnerOrderRef` sent on every booking for reconciliation

---

## Debugging Tips

### Use `X-Request-Id` for Tracing

Send a client-generated `X-Request-Id` on every request. This appears in
server logs and makes it easy to correlate requests when debugging with
the integration team.

```bash
curl -H "X-Request-Id: $(uuidgen)" ...
```

### Check the Health Endpoint

```bash
curl https://api-sit.sunplatform.example/api/v2/health
```

If this returns a non-200 response, the SIT environment may be under maintenance.

### Use the Interactive API Reference

The [Swagger UI](/api-reference) lets you test endpoints directly in the browser
with real SIT credentials. Use it to quickly verify request/response shapes.
