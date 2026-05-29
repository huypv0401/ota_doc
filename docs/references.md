# References & Standards

This page documents the **public standards** every design decision in the
Sun OTA Partner API traces to. Use it when a partner challenges a design
choice — every row cites a source the partner can verify independently.

---

## Sun OTA Standard — built on public, vendor-neutral standards

Sun OTA does **not** clone a single competitor's API. It is built on
**domain-appropriate public standards**, organized as follows:

| Layer                | Standard                                                    | Why                                              |
|---------------------|-------------------------------------------------------------|--------------------------------------------------|
| Spec format         | [OpenAPI 3.0.3](https://spec.openapis.org/oas/v3.0.3/)      | Industry default for REST API specs              |
| Vocabulary (multi-product) | [OpenTravel Alliance 2.0](https://opentravel.org/)   | Open, vendor-neutral, covers hotels + flights + activities |
| Hotels              | [HTNG](https://htng.org/) + [Booking.com Connectivity](https://developers.booking.com/connectivity/docs) | Industry standard for hotel APIs |
| Flights             | [IATA NDC](https://www.iata.org/en/programs/airline-distribution/ndc/) | Industry standard for flight distribution |
| Tickets / Vouchers  | [Stripe Products & Prices](https://docs.stripe.com/api/products) pattern | Modern variant-based e-commerce REST |
| Auth                | [OAuth 2.0 (RFC 6749)](https://www.rfc-editor.org/rfc/rfc6749) + [JWT (RFC 7519)](https://www.rfc-editor.org/rfc/rfc7519) | Web standard for API auth |
| Errors              | [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457) | IETF standard for HTTP error format |
| Concurrency         | [RFC 9110 ETag / If-Match](https://www.rfc-editor.org/rfc/rfc9110) | HTTP standard for optimistic concurrency |
| Idempotency         | [IETF Idempotency-Key (draft)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) | IETF draft, used by Stripe, PayPal |
| Tracing             | [W3C Trace Context](https://www.w3.org/TR/trace-context/)   | W3C standard for distributed tracing |
| Webhooks            | [RFC 2104 HMAC](https://www.rfc-editor.org/rfc/rfc2104) + [Stripe Webhooks](https://docs.stripe.com/webhooks) pattern | Industry standard for signed callbacks |
| Currency            | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) | International currency code standard |
| Language            | [BCP 47 (RFC 5646)](https://www.rfc-editor.org/rfc/rfc5646) | International language tag standard |
| Country             | [ISO 3166-1 alpha-2](https://www.iso.org/iso-3166-country-codes.html) | International country code standard |
| Date / time         | [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) | International date/time format |
| Airport / city      | [IATA codes](https://www.iata.org/en/publications/directories/code-search/) | Industry standard for travel locations |

!!! info "Why this approach"
    Multi-product OTAs (hotels + flights + tickets) cannot follow a single
    vendor's spec — no single vendor covers all product types. Sun OTA picks
    the **most authoritative public standard per concern**, then unifies them
    behind a single consistent envelope and lifecycle.

---

## Per-Endpoint Standard Mapping

Each API page already cites the relevant standard. Quick index below:

| API page                              | Primary standard reference                                                  |
|---------------------------------------|-----------------------------------------------------------------------------|
| [Authentication](api/auth.md)         | OAuth 2.0 (RFC 6749) + JWT (RFC 7519)                                       |
| [Master Data](api/master-data.md)     | ISO 4217 (currency), IATA codes, BCP 47, HTNG amenities                     |
| [Hotels](api/hotels.md)               | HTNG + Booking.com Connectivity + OpenTravel 2.0                            |
| [Flights](api/flights.md)             | IATA NDC + Amadeus Flight Offers                                            |
| [Tickets](api/tickets.md)             | OpenTravel 2.0 (attractions) + Stripe variant pattern                       |
| [Combos](api/combos.md)               | OpenTravel 2.0 (package)                                                    |
| [Product Posts](api/product-posts.md) | Stripe Products & Prices + Shopify Storefront                               |
| [Bookings](api/bookings.md)           | REST resource patterns (RFC 9110) + Stripe Charges                          |
| [Vouchers](api/vouchers.md)           | OpenTravel 2.0 voucher                                                      |
| [Webhooks](api/webhooks.md)           | Stripe Webhooks + PayPal Webhooks + HMAC (RFC 2104)                         |

---

## Cross-OTA Comparison

When a partner asks "how does Sun compare to X?", here is the side-by-side.

### Booking lifecycle

| Sun OTA   | Agoda (Demand)          | Booking.com (OTA)       | Industry term     |
|-----------|-------------------------|-------------------------|-------------------|
| `ON_HOLD` | (atomic — no explicit hold) | `Reserved`          | Held inventory    |
| `CONFIRMED` | `BookingConfirmed`    | `Confirmed`             | Ticketed / Issued |
| `CANCELLED` | `BookingCancelled`    | `Cancelled`             | Cancelled         |

### Endpoint vocabulary

| Sun OTA               | Agoda                      | Booking.com (OTA)             | Standard term      |
|-----------------------|----------------------------|-------------------------------|--------------------|
| `POST /{type}/availability` | `POST /json/search` | `searchAndPrice`              | Availability search |
| `POST /{type}/confirm-price` | `POST /json/precheck`| (implicit in book)            | Price verification  |
| `POST /{type}/book`         | `POST /json/book`    | `OTA_HotelResNotifRQ`         | Booking creation    |
| `POST /{type}/confirm`      | (atomic in book)     | (atomic)                      | Booking confirmation|
| `POST /{type}/cancel`       | `cancel` + `confirmcancel` | `OTA_CancelRQ`         | Booking cancellation|
| `GET /bookings`             | `bookinglist`         | `OTA_HotelResRetrieveRQ`     | Booking query       |
| `GET /bookings/{id}`        | `bookingdetail`       | `OTA_HotelResRetrieveRQ`     | Booking detail      |

!!! info "Different vocabulary, same semantics"
    Sun OTA uses the most common REST conventions
    (`/availability`, `/book`, `/confirm`, `/cancel`). Each row links to the
    Agoda or Booking.com endpoint that solves the same problem.

### Authentication

| Aspect              | Sun OTA                  | Agoda                | Booking.com           |
|---------------------|--------------------------|----------------------|-----------------------|
| Mechanism           | OAuth 2.0 + JWT          | API Key              | Machine account       |
| Standard            | RFC 6749 + RFC 7519      | (proprietary)        | (proprietary)         |
| Token TTL           | ~3600s                   | static               | static                |

### Error format

| Aspect      | Sun OTA                       | Agoda                                      | Booking.com         |
|-------------|-------------------------------|--------------------------------------------|---------------------|
| Format      | RFC 9457 Problem Details      | `{status, errorMessage: {id, subId, msg}}` | XML/JSON proprietary|
| Status      | Standard HTTP codes           | Mixed (custom 501, 502, 503, 506, 909, 911)| Standard HTTP       |
| Machine ID  | `code` (SCREAMING_SNAKE_CASE) | `id` + `subId`                              | Element name        |

---

## Web standards Sun OTA strictly conforms to

These are **mandatory** — partners can independently verify each one.

- **OpenAPI 3.0.3** spec validates cleanly (`redocly lint` 0 errors)
- **OAuth 2.0** token endpoint per RFC 6749 §4.4 (Client Credentials)
- **JWT** access tokens signed with RS256 per RFC 7519
- **Problem Details** error format per RFC 9457
- **ETag / If-Match** optimistic concurrency per RFC 9110
- **W3C Trace Context** `traceparent` / `X-Trace-Id` header
- **ISO 4217** currency codes with integer minor units (no floating-point)
- **ISO 8601** dates and date-times
- **BCP 47** language tags
- **HMAC-SHA256** webhook signatures per RFC 2104

---

## When OCTO / Klook is mentioned

OCTO is one of several attractions-OTA standards. Sun OTA does **not** target
OCTO as its primary spec, because:

1. OCTO covers **attractions only** — not hotels, flights, or combos
2. Sun's product mix is multi-product (5 types) — needs a multi-product standard
3. OpenTravel 2.0 covers the same attractions semantics as OCTO **and** hotels
   and flights

If a Klook-style partner asks for compatibility, the closest mapping is:

| Klook / OCTO concept     | Sun OTA equivalent                            |
|--------------------------|-----------------------------------------------|
| `POST /availability/check` | `POST /tickets/availability`                |
| `POST /bookings`         | `POST /tickets/book` (returns `ON_HOLD`)      |
| `POST /bookings/{id}/confirm` | `POST /tickets/confirm`                  |
| `POST /bookings/{id}/cancel`  | `POST /tickets/cancel`                   |
| `availabilityId`         | `quoteId` (from `confirm-price`)              |
| `ON_HOLD / CONFIRMED`    | Same names                                    |

But the equivalence is informational only — Sun OTA does not commit to OCTO
schema-level compliance.
