# Getting Started

This guide walks you through onboarding as a Sun OTA partner, from credential
provisioning to your first successful booking.

---

## Prerequisites

| Requirement         | Details                                                    |
|--------------------|------------------------------------------------------------|
| Partner agreement  | Signed partnership agreement with Sun Group                |
| Credentials        | `clientId` and `clientSecret` issued by the integration team |
| TLS 1.2+           | All API calls must use HTTPS with TLS 1.2 or higher       |
| HTTPS endpoint     | Required for webhook callbacks (TLS 1.2+)                  |
| IP whitelist       | Provide your server IP ranges to the integration team      |
| Technical contact  | Designated engineer for integration support                |

!!! danger "Transport security"
    All API traffic **must** use HTTPS with **TLS 1.2** or higher. Plain HTTP
    requests are rejected. This matches industry standards followed by
    Agoda, Booking.com, Expedia, and Stripe. See [References & Standards](references.md)
    for the full standards index.

---

## Onboarding Checklist

- [ ] Receive `clientId` / `clientSecret` for the **SIT** environment
- [ ] Successfully call `POST /auth/token` and obtain an access token
- [ ] Complete a hotel search → confirm price → book flow
- [ ] Implement [webhook signature verification](webhooks.md#signature-verification)
- [ ] Implement [idempotency keys](idempotency.md) on all write operations
- [ ] Handle all [error codes](error-handling.md) and implement retry logic
- [ ] Pass SIT certification test suite (provided by integration team)
- [ ] Receive **Production** credentials
- [ ] Go live

---

## Step-by-Step Integration

### Step 1 — Authenticate

Call `POST /auth/token` with your credentials. The response contains a JWT
access token valid for approximately 1 hour.

```bash
curl -X POST https://api-sit.sunplatform.example/api/v2/auth/token \
  -H "Content-Type: application/json" \
  -d '{
    "clientId": "your-client-id",
    "clientSecret": "your-client-secret",
    "grantType": "client_credentials"
  }'
```

!!! tip "Token management"
    Cache the token and refresh it **before** expiry. Do not request a new token
    on every API call — this wastes resources and may trigger rate limits.

### Step 2 — Explore the Catalogue

Use the **Master Data** endpoints to fetch reference data (destinations, airports,
currencies, amenities). Cache these locally — they change infrequently and responses
include `Cache-Control` headers.

| Endpoint                                    | Purpose                          |
|---------------------------------------------|----------------------------------|
| `GET /master-data/locations`                | Cities, airports, landmarks      |
| `GET /master-data/airports`                 | IATA airport codes               |
| `GET /master-data/currencies`               | Supported currencies             |
| `GET /master-data/hotels/amenities`         | Hotel amenity codes              |
| `GET /master-data/flights/fare-families`    | Fare family definitions          |

### Step 3 — Search and Book

Follow the standard [Integration Flow](integration-flow.md):

1. **Search** — Find available products
2. **Confirm Price** — Lock in a price and receive a `quoteId`
3. **Book** — Submit the booking with the `quoteId`
4. **Hold** — Reserve inventory
5. **Confirm** — Confirm and ticket the booking

### Step 4 — Set Up Webhooks

Register a callback URL to receive real-time booking status updates.
See [Webhooks](webhooks.md) for setup instructions and payload examples.

### Step 5 — Certify and Go Live

Once your integration passes the SIT certification checklist, contact the
integration team to receive Production credentials.

---

## Postman Collection

A ready-to-use Postman collection is available from the integration team.
Import it into Postman to explore all endpoints with pre-configured
authentication and example requests.

!!! info "Request the collection"
    Contact [ota-integration@sunplatform.example](mailto:ota-integration@sunplatform.example)
    to receive the latest Postman collection and environment files.

---

## Common Headers

All requests should include these headers:

| Header              | Required | Description                                              |
|---------------------|----------|----------------------------------------------------------|
| `Authorization`     | Yes      | `Bearer {accessToken}` from `POST /auth/token`          |
| `Content-Type`      | Yes      | `application/json` for request bodies                    |
| `Accept`            | Yes      | `application/json`                                       |
| `Accept-Encoding`   | Recommended | `gzip` — reduces bandwidth significantly              |
| `Accept-Language`   | No       | BCP-47 language tag (e.g., `en-US`, `vi-VN`)            |
| `X-Request-Id`      | No       | Client-generated UUID for request tracking               |
| `Idempotency-Key`   | Varies   | Required for book/confirm, recommended for cancel      |
| `traceparent`       | No       | W3C Trace Context for distributed tracing                |

!!! tip "Compression"
    Always send `Accept-Encoding: gzip`. Search responses and master data
    payloads can be large — gzip typically reduces transfer size by 60–80%.

---

## IP Whitelisting

Booking and post-booking API endpoints require IP whitelisting for Production
access. Provide your server IP ranges to the integration team **at least 1 week
before** your planned go-live date.

!!! info "SIT environment"
    IP whitelisting is not enforced in the SIT environment, allowing
    easier development and testing.

---

## DNS Configuration

Set your DNS TTL to **5 minutes or less** for the API hostname. This allows
rapid failover if the API endpoint IP changes during maintenance or
incident recovery.
