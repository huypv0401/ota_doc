# Error Handling

All error responses use `application/problem+json` per
[RFC 9457](https://www.rfc-editor.org/rfc/rfc9457), with additional fields
for machine-readable error codes and request tracing.

---

## Error Response Format

```json
{
  "type": "https://api.sunplatform.example/problems/hotel-not-found",
  "title": "Hotel not found",
  "status": 404,
  "code": "HOTEL_NOT_FOUND",
  "detail": "No hotel found with the given ID.",
  "instance": "/api/v2/hotels/abc-123",
  "requestId": "a1b2c3d4-...",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "timestamp": "2026-05-25T08:00:00Z"
}
```

| Field       | Type   | Description                                            |
|-------------|--------|--------------------------------------------------------|
| `type`      | URI    | Stable URI identifying the error type                  |
| `title`     | string | Short, human-readable summary (stable across requests) |
| `status`    | int    | HTTP status code                                       |
| `code`      | string | Machine-readable error code (`SCREAMING_SNAKE_CASE`)   |
| `detail`    | string | Detailed message, may include actual values            |
| `instance`  | string | Request path that caused the error                     |
| `requestId` | UUID   | Unique request identifier for support tickets          |
| `traceId`   | string | OpenTelemetry trace ID (32 hex chars)                  |
| `timestamp` | string | ISO 8601 timestamp                                     |
| `errors`    | array  | Field-level errors (validation failures only)          |

---

## Validation Errors (400 / 422)

Validation errors include an `errors` array with per-field details:

```json
{
  "type": "https://api.sunplatform.example/problems/validation",
  "title": "Validation failed",
  "status": 422,
  "code": "VALIDATION_ERROR",
  "detail": "One or more fields are invalid.",
  "errors": [
    {
      "code": "FIELD_REQUIRED",
      "field": "checkin",
      "message": "checkin is required",
      "location": "body"
    },
    {
      "code": "CROSS_FIELD_VALIDATION",
      "field": "checkout",
      "message": "checkout must be after checkin",
      "location": "body",
      "rejectedValue": "2026-06-25"
    }
  ]
}
```

| Field           | Description                                    |
|-----------------|------------------------------------------------|
| `code`          | Field-level error code                         |
| `field`         | JSON path to the invalid field                 |
| `message`       | Human-readable description                     |
| `location`      | Where the field was found: `body`, `query`, `path`, `header` |
| `rejectedValue` | The value that was rejected (if applicable)    |

---

## Error Code Catalogue

### Client Errors (4xx)

| Code                        | HTTP | Description                                        | Action                          |
|-----------------------------|------|----------------------------------------------------|---------------------------------|
| `VALIDATION_ERROR`          | 400  | Request body validation failed                     | Fix request and retry           |
| `INVALID_DATE_RANGE`        | 400  | Date range is invalid (e.g., checkout before checkin) | Fix dates                    |
| `FIELD_REQUIRED`            | 400  | A required field is missing                        | Add the field                   |
| `FIELD_INVALID_FORMAT`      | 400  | Field format is invalid                            | Fix format                      |
| `FIELD_OUT_OF_RANGE`        | 400  | Value outside allowed range                        | Adjust value                    |
| `TOKEN_INVALID`             | 401  | Token is malformed or unrecognized                 | Re-authenticate                 |
| `TOKEN_EXPIRED`             | 401  | Access token has expired                           | Refresh token and retry         |
| `UNAUTHENTICATED`           | 401  | No token provided                                  | Include `Authorization` header  |
| `PERMISSION_DENIED`         | 403  | Insufficient scope or permissions                  | Contact integration team        |
| `NOT_FOUND`                 | 404  | Resource not found                                 | Verify resource ID              |
| `HOTEL_NOT_FOUND`           | 404  | Hotel does not exist                               | Verify hotel ID                 |
| `FLIGHT_NOT_FOUND`          | 404  | Flight does not exist                              | Verify flight ID                |
| `TICKET_NOT_FOUND`          | 404  | Ticket does not exist                              | Verify ticket ID                |
| `BOOKING_NOT_FOUND`         | 404  | Booking does not exist                             | Verify booking ID               |
| `SESSION_NOT_FOUND`         | 404  | Search session not found                           | Re-run search                   |
| `IDEMPOTENCY_KEY_CONFLICT`  | 409  | Key already used with a different request body     | Use a new UUID                  |
| `BOOKING_STATE_CONFLICT`    | 409  | Booking state does not permit this operation       | Check booking status first      |
| `PRICE_CHANGED`             | 409  | Price changed since confirmation                   | Re-confirm price                |
| `SOLD_OUT`                  | 409  | Inventory exhausted (generic)                      | Search for alternatives         |
| `HOTEL_UNAVAILABLE`         | 409  | Hotel has no available inventory for these dates   | Try different dates or hotel    |
| `ROOM_UNAVAILABLE`          | 409  | Specific room type unavailable                     | Choose a different room type    |
| `FLIGHT_UNAVAILABLE`        | 409  | Flight is no longer available                      | Search for alternative flights  |
| `TICKET_UNAVAILABLE`        | 409  | Ticket is no longer available                      | Search for alternative tickets  |
| `INVENTORY_EXHAUSTED`       | 409  | All inventory for this product is sold out         | Search for alternatives         |
| `QUOTE_EXPIRED`             | 410  | Quote (quoteId) has expired                        | Re-confirm price                |
| `STALE_BOOKING_VERSION`     | 409  | ETag mismatch, resource was modified               | Re-fetch and retry with new ETag|
| `BOOKING_EXPIRED`           | 410  | Held booking has expired                           | Create a new booking            |
| `SESSION_EXPIRED`           | 410  | Search session expired                             | Re-run search                   |
| `RATE_LIMITED`              | 429  | Rate limit exceeded                                | Wait per `Retry-After` header   |

!!! info "Availability error codes — Agoda equivalence"
    These granular codes map to
    [Agoda Precheck](https://developer.agoda.com/demand/docs/json-book-api)
    status codes: 501 (price change), 502 (hotel unavailable),
    503 (room unavailable). Same semantics, expressed via standard HTTP
    `409 Conflict` + machine-readable `code` field per
    [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457).

    `PRICE_CHANGED` → Agoda 501.
    `HOTEL_UNAVAILABLE` → Agoda 502.
    `ROOM_UNAVAILABLE` → Agoda 503.

    See [References & Standards](references.md) for the full mapping table.

### Server Errors (5xx)

| Code                  | HTTP | Description                         | Action                                   |
|-----------------------|------|-------------------------------------|------------------------------------------|
| `INTERNAL_ERROR`      | 500  | Unexpected server error             | Report to integration team with traceId  |
| `UPSTREAM_ERROR`      | 502  | Upstream supplier error             | Retry with exponential backoff           |
| `SERVICE_UNAVAILABLE` | 503  | Temporary maintenance or degradation| Wait per `Retry-After` header            |
| `UPSTREAM_TIMEOUT`    | 504  | Upstream supplier timeout           | Retry with exponential backoff           |

---

## Retry Strategy

### Retryable vs Non-Retryable Errors

| HTTP Status | Retryable | Strategy                                       |
|-------------|-----------|------------------------------------------------|
| 400         | No        | Fix the request                                |
| 401         | Yes       | Refresh token, then retry once                 |
| 403         | No        | Contact integration team                       |
| 404         | No        | Verify resource ID                             |
| 409         | Varies    | See specific code (some require re-fetch)      |
| 410         | No        | Resource expired, start fresh                  |
| 429         | Yes       | Wait per `Retry-After` header                  |
| 500         | Yes       | Exponential backoff                            |
| 502         | Yes       | Exponential backoff                            |
| 503         | Yes       | Wait per `Retry-After` header, then retry      |
| 504         | Yes       | Exponential backoff                            |

### Exponential Backoff with Jitter

For retryable errors, use exponential backoff with jitter:

```
delay = min(base * 2^attempt + random(0, jitter), maxDelay)
```

Recommended defaults:

| Parameter    | Value  |
|-------------|--------|
| `base`      | 1s     |
| `jitter`    | 0–1s   |
| `maxDelay`  | 30s    |
| `maxRetries`| 3      |

=== "Python"

    ```python
    import time
    import random

    def retry_with_backoff(fn, max_retries=3, base=1.0, max_delay=30.0):
        for attempt in range(max_retries + 1):
            try:
                return fn()
            except RetryableError:
                if attempt == max_retries:
                    raise
                delay = min(base * (2 ** attempt) + random.random(), max_delay)
                time.sleep(delay)
    ```

=== "JavaScript"

    ```javascript
    async function retryWithBackoff(fn, { maxRetries = 3, base = 1000, maxDelay = 30000 } = {}) {
      for (let attempt = 0; attempt <= maxRetries; attempt++) {
        try {
          return await fn();
        } catch (err) {
          if (!isRetryable(err) || attempt === maxRetries) throw err;
          const delay = Math.min(base * 2 ** attempt + Math.random() * 1000, maxDelay);
          await new Promise((r) => setTimeout(r, delay));
        }
      }
    }
    ```

---

## Booking Timeout Recovery

This is the **most critical** error-handling pattern. When a booking write
operation (`book`, `hold`, `confirm`) times out or returns a 5xx error, you
**must not blindly retry** — this risks creating duplicate bookings.

### Recovery Flow

```mermaid
flowchart TD
    A[POST /hotels/book] -->|Timeout or 5xx| B{Check booking status}
    B -->|GET /bookings?partnerOrderRef=REF| C{Booking exists?}
    C -->|Yes, correct state| D[Done — do not retry]
    C -->|Not found| E[Retry with SAME Idempotency-Key]
    E -->|Success| D
    E -->|Timeout again| F{Retry count < 3?}
    F -->|Yes| B
    F -->|No| G[Contact integration team with traceId]
```

### Step-by-Step

1. **Wait** the full timeout period (do not abort early)
2. **Check booking status**: `GET /bookings?partnerOrderRef={your-ref}` or
   `GET /bookings/{bookingId}` if you received an ID before the timeout
3. **If booking exists**: The operation succeeded — do not retry
4. **If booking not found**: Retry with the **same `Idempotency-Key`** — this
   guarantees at-most-once semantics even if the server processed the original
5. **After 3 retries with no response**: Escalate to the integration team

!!! danger "Never generate a new Idempotency-Key on timeout retry"
    Using a new key would create a **second** booking if the first one actually
    succeeded. Always reuse the same key — the server returns the cached
    response if the original was processed.

!!! info "Industry reference"
    Sun OTA's `Idempotency-Key` header follows the
    [IETF Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/).
    Equivalent patterns are used by [Stripe](https://docs.stripe.com/api/idempotent_requests)
    (same `Idempotency-Key` header), [PayPal](https://developer.paypal.com/api/rest/reference/idempotency/)
    (`PayPal-Request-Id`), [Agoda](https://developer.agoda.com/demand/docs/best-practices-certification-process)
    (poll with `tag` field after 10 min), and [Expedia](https://developers.expediagroup.com/rapid/resources/error-responses-lodging)
    (retry with `affiliate_reference_id` for 30 min).

---

## Best Practices

1. **Always check the `code` field** — not the `status` or `title` — for
   programmatic error handling. The `code` is stable; `detail` may change.

2. **Log `requestId` and `traceId`** for every error response. Include these
   when opening support tickets.

3. **Handle `409 PRICE_CHANGED` gracefully** — re-confirm the price and
   show the updated amount to your user before proceeding.

4. **Implement circuit breakers** for `5xx` errors. If the API returns
   repeated server errors, back off to avoid amplifying the problem.

5. **Never retry non-idempotent operations** without an `Idempotency-Key`.
   See [Idempotency](idempotency.md).
