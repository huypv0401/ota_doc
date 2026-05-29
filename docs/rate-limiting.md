# Rate Limiting

API requests are rate-limited per partner to protect service stability.
When the limit is exceeded, the API returns `429 Too Many Requests`.

---

## Rate Limit Headers

Every response includes rate limit information:

| Header                   | Description                                 |
|-------------------------|---------------------------------------------|
| `X-RateLimit-Limit`     | Maximum requests allowed in current window  |
| `X-RateLimit-Remaining` | Requests remaining in current window        |
| `X-RateLimit-Reset`     | Window reset time (Unix epoch seconds)      |
| `Retry-After`           | Seconds to wait before retrying (429 only)  |

### Example Response Headers

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1748160060
```

---

## When Rate Limited

```json
{
  "type": "https://api.sunplatform.example/problems/rate-limited",
  "title": "Rate limit exceeded",
  "status": 429,
  "code": "RATE_LIMITED",
  "detail": "Too many requests. Retry after 30 seconds.",
  "retryAfter": 30
}
```

**Response headers:**
```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1748160060
```

---

## Handling Rate Limits

### 1. Respect `Retry-After`

When you receive a `429`, wait for the number of seconds specified in the
`Retry-After` header before sending the next request.

### 2. Monitor `X-RateLimit-Remaining`

Proactively throttle your requests when `X-RateLimit-Remaining` approaches zero.

### 3. Implement Client-Side Rate Limiting

Use a token bucket or sliding window on your side to stay within limits:

=== "Python"

    ```python
    import time
    import threading

    class RateLimiter:
        def __init__(self, max_requests: int, window_seconds: int):
            self.max_requests = max_requests
            self.window = window_seconds
            self.tokens = max_requests
            self.lock = threading.Lock()
            self.last_refill = time.monotonic()

        def acquire(self) -> float:
            with self.lock:
                now = time.monotonic()
                elapsed = now - self.last_refill
                self.tokens = min(self.max_requests, self.tokens + elapsed * (self.max_requests / self.window))
                self.last_refill = now

                if self.tokens >= 1:
                    self.tokens -= 1
                    return 0.0
                wait = (1 - self.tokens) / (self.max_requests / self.window)
                return wait
    ```

=== "JavaScript"

    ```javascript
    class RateLimiter {
      constructor(maxRequests, windowMs) {
        this.maxRequests = maxRequests;
        this.windowMs = windowMs;
        this.tokens = maxRequests;
        this.lastRefill = Date.now();
      }

      async acquire() {
        const now = Date.now();
        const elapsed = now - this.lastRefill;
        this.tokens = Math.min(
          this.maxRequests,
          this.tokens + elapsed * (this.maxRequests / this.windowMs)
        );
        this.lastRefill = now;

        if (this.tokens >= 1) {
          this.tokens -= 1;
          return;
        }
        const waitMs = ((1 - this.tokens) / (this.maxRequests / this.windowMs));
        await new Promise((r) => setTimeout(r, waitMs));
        this.tokens = 0;
      }
    }
    ```

---

## Best Practices

1. **Cache aggressively.** Master data and product details include
   `Cache-Control` headers — respect them to reduce unnecessary requests.

2. **Parallelise instead of polling.** To create N bookings, fire N concurrent `POST` requests, each with its own `Idempotency-Key`. Sun OTA does not expose a batch booking endpoint — no major OTA standard does.

3. **Use webhooks for status updates** instead of polling `GET /bookings`.

4. **Spread requests evenly.** Avoid burst patterns (e.g., cron jobs that
   fire all requests at the top of the minute).

5. **Contact the integration team** if you anticipate traffic spikes
   (e.g., flash sales) — temporary limit increases may be available.
