# Idempotency

State-changing write operations require an `Idempotency-Key` header to prevent
duplicate processing caused by network retries, timeouts, or client errors.

---

## How It Works

1. Generate a UUID v4 and send it as the `Idempotency-Key` header
2. The server caches the response for **48 hours**
3. Replaying the same key returns the **original response** (no side effects)
4. Sending the same key with a **different body** returns `409 IDEMPOTENCY_KEY_CONFLICT`

```bash
curl -X POST https://api-sit.sunplatform.example/api/v2/hotels/book \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000" \
  -d '{ "quoteId": "QUOTE-HTL-7f3a91", "contact": { ... } }'
```

---

## Requirements by Endpoint

| Endpoint Pattern           | Idempotency-Key |
|---------------------------|-----------------|
| `POST .../book`           | **Required**    |
| `POST .../confirm`        | **Required**    |
| `POST .../cancel`         | Recommended     |
| `POST .../confirm-price`  | Not required    |
| `GET` (any)               | Not required    |

!!! warning "Required means required"
    Requests to `/book` and `/confirm` endpoints without an `Idempotency-Key`
    header will be rejected with `400 VALIDATION_ERROR`.

---

## Key Generation

Use UUID v4 for maximum uniqueness:

=== "Python"

    ```python
    import uuid
    idempotency_key = str(uuid.uuid4())
    ```

=== "JavaScript"

    ```javascript
    const idempotencyKey = crypto.randomUUID();
    ```

=== "Java"

    ```java
    String idempotencyKey = UUID.randomUUID().toString();
    ```

---

## Conflict Handling

If you accidentally reuse a key with a different request body:

```json
{
  "type": "https://api.sunplatform.example/problems/idempotency-conflict",
  "title": "Idempotency key conflict",
  "status": 409,
  "code": "IDEMPOTENCY_KEY_CONFLICT",
  "detail": "This Idempotency-Key was already used with a different request body."
}
```

**Resolution:** Generate a new UUID and retry.

---

## Best Practices

1. **Generate a new key for each unique operation.** Do not reuse keys across
   different bookings.

2. **Store the key alongside your internal booking reference.** This allows you
   to safely retry if you don't receive a response (e.g., network timeout).

3. **Do not rotate keys on retry.** The whole point is that retrying with the
   same key returns the cached response. Rotating the key creates a duplicate.

4. **Use the key for reconciliation.** If you're unsure whether a booking was
   created, replay the same key — if it was created, you'll get the original
   response back.
