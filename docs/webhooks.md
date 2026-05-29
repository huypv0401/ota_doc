# Webhooks

Register a callback URL to receive real-time booking status notifications.
This eliminates the need to poll `GET /bookings` for status changes.

---

## Subscription Management

### Create Subscription

```
POST /webhooks/subscriptions
```

```json
{
  "callbackUrl": "https://your-server.example/webhooks/sun-ota",
  "events": [
    "booking.created",
    "booking.confirmed",
    "booking.released",
    "booking.cancelled",
    "booking.modified",
    "payment.paid",
    "payment.refunded"
  ],
  "secret": "your-shared-secret-min-32-chars"
}
```

### List Subscriptions

```
GET /webhooks/subscriptions
```

### Delete Subscription

```
DELETE /webhooks/subscriptions/{id}
```

---

## Event Types

| Event                  | Trigger                                        |
|------------------------|------------------------------------------------|
| `booking.created`      | Booking created with inventory reserved (status → `ON_HOLD`) |
| `booking.confirmed`    | Booking confirmed (status → `CONFIRMED`)       |
| `booking.released`     | Cancelled while on hold (status → `RELEASED`)  |
| `booking.cancelled`    | Cancelled after confirmed (status → `CANCELLED`)|
| `booking.modified`     | Booking details updated                        |
| `payment.paid`         | Payment completed                              |
| `payment.refunded`     | Refund processed                               |

---

## Delivery Format

Each webhook delivery is an HTTP `POST` to your callback URL with the following
headers and JSON body:

### Headers

| Header          | Description                                              |
|-----------------|----------------------------------------------------------|
| `Content-Type`  | `application/json`                                       |
| `X-Signature`   | HMAC-SHA256 signature of the request body                |
| `X-Timestamp`   | Unix epoch seconds when the event was sent               |
| `X-Event-Id`    | Unique event ID for deduplication                        |
| `traceparent`   | W3C Trace Context (optional)                             |

### Payload

```json
{
  "eventId": "evt-7f3a91c2-...",
  "eventType": "booking.confirmed",
  "occurredAt": "2026-05-25T08:15:00Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "data": {
    "bookingId": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "orderCode": "SGR-2607-000123",
    "status": "CONFIRMED",
    "previousStatus": "ON_HOLD",
    "changeType": "MODIFIED",
    "productType": "HOTEL"
  }
}
```

---

## Signature Verification

Every delivery includes an `X-Signature` header containing the HMAC-SHA256
signature of the raw request body, computed with the shared secret you
provided during subscription creation.

**Always verify the signature before processing any webhook event.**

=== "Python"

    ```python
    import hmac
    import hashlib
    import time

    def verify_webhook(body: bytes, signature: str, timestamp: str, secret: str) -> bool:
        # 1. Reject stale events (drift > 5 minutes)
        event_time = int(timestamp)
        if abs(time.time() - event_time) > 300:
            return False

        # 2. Compute expected signature
        expected = hmac.new(
            secret.encode("utf-8"),
            body,
            hashlib.sha256,
        ).hexdigest()

        # 3. Compare using constant-time comparison
        return hmac.compare_digest(expected, signature)
    ```

=== "JavaScript (Node.js)"

    ```javascript
    const crypto = require("crypto");

    function verifyWebhook(body, signature, timestamp, secret) {
      // 1. Reject stale events (drift > 5 minutes)
      const eventTime = parseInt(timestamp, 10);
      if (Math.abs(Date.now() / 1000 - eventTime) > 300) {
        return false;
      }

      // 2. Compute expected signature
      const expected = crypto
        .createHmac("sha256", secret)
        .update(body)
        .digest("hex");

      // 3. Compare using constant-time comparison
      return crypto.timingSafeEqual(
        Buffer.from(expected),
        Buffer.from(signature)
      );
    }
    ```

=== "Java"

    ```java
    import javax.crypto.Mac;
    import javax.crypto.spec.SecretKeySpec;
    import java.security.MessageDigest;

    public boolean verifyWebhook(byte[] body, String signature, String timestamp, String secret) {
        // 1. Reject stale events
        long eventTime = Long.parseLong(timestamp);
        if (Math.abs(System.currentTimeMillis() / 1000 - eventTime) > 300) {
            return false;
        }

        // 2. Compute expected signature
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes("UTF-8"), "HmacSHA256"));
        String expected = bytesToHex(mac.doFinal(body));

        // 3. Constant-time comparison
        return MessageDigest.isEqual(expected.getBytes(), signature.getBytes());
    }
    ```

---

## Replay Protection

Use the `X-Timestamp` header to reject events with excessive clock drift:

- Reject events where `|current_time - X-Timestamp| > 300 seconds` (5 minutes)
- This prevents replay attacks where an attacker re-sends a captured webhook

---

## Deduplication

Use the `X-Event-Id` header to deduplicate events:

1. Before processing, check if the `X-Event-Id` has been seen before
2. Store processed event IDs for at least 48 hours
3. If the ID already exists, return `200 OK` without reprocessing

---

## Retry Policy

If your endpoint returns a non-2xx response or times out (30 seconds), the
system retries with exponential backoff and jitter:

| Attempt | Approximate Delay |
|---------|-------------------|
| 1       | Immediate         |
| 2       | ~1 minute         |
| 3       | ~5 minutes        |
| 4       | ~30 minutes       |
| 5       | ~2 hours          |
| 6       | ~8 hours          |

After all retries are exhausted, the event is moved to a dead-letter queue.
Contact the integration team to replay failed events.

---

## Best Practices

1. **Return `200 OK` quickly** — process the event asynchronously. Long
   processing times may cause timeouts and unnecessary retries.

2. **Idempotent processing** — always deduplicate on `X-Event-Id`. Webhooks
   may be delivered more than once.

3. **Verify signatures** — never trust the payload without verifying `X-Signature`.

4. **Monitor your endpoint** — set up alerts for high error rates or latency
   spikes on your callback URL.

5. **Use HTTPS only** — callback URLs must use TLS 1.2 or higher.
