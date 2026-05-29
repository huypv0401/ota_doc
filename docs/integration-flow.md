# Integration Flow

The API follows a consistent booking lifecycle across all product types.
This page describes each stage and provides the endpoint reference for
every product.

---

## Booking Lifecycle

```mermaid
graph LR
    A[Products] --> B[Availability]
    B --> C[Pricing]
    C --> D[Bookings]
    D --> E[Vouchers]
```

1. **Products** — Browse the catalogue (details, room types, rate plans, variants)
2. **Availability** — Search for available products with pricing summaries
3. **Pricing** — Confirm and lock in a price, receive a `quoteId` (TTL ~15 min)
4. **Bookings** — Book using the `quoteId` (creates ON_HOLD), then Confirm
5. **Vouchers** — Download e-tickets and booking confirmations

---

## Booking State Machine

```mermaid
stateDiagram-v2
    [*] --> ON_HOLD: Book
    ON_HOLD --> CONFIRMED: Confirm
    ON_HOLD --> RELEASED: Cancel (no fee)
    CONFIRMED --> CANCELLED: Cancel (fee may apply)
    ON_HOLD --> expired: TTL expired
```

| State       | Description                                            | TTL         |
|-------------|--------------------------------------------------------|-------------|
| `ON_HOLD`   | Booking created, inventory reserved, awaiting confirm  | ~30 min     |
| `CONFIRMED` | Booking confirmed and ticketed                         | —           |
| `RELEASED`  | Cancelled while on hold (no cancellation fee)          | —           |
| `CANCELLED` | Cancelled after confirmed (cancellation fee may apply) | —           |

---

## Endpoint Reference by Product

### Hotels

| Stage         | Action                 | Method | Endpoint                              |
|---------------|------------------------|--------|---------------------------------------|
| Products      | Hotel detail           | `GET`  | `/hotels/{id}`                 |
| Products      | Room types             | `GET`  | `/hotels/{id}/rooms`                  |
| Products      | Rate plans             | `GET`  | `/hotels/{id}/rate-plans`             |
| Products      | Cancellation policies  | `GET`  | `/hotels/{id}/cancellation-policies`  |
| Availability  | Search hotels          | `POST` | `/hotels/availability`                |
| Pricing       | Confirm price          | `POST` | `/hotels/confirm-price`               |
| Bookings      | Book (→ ON_HOLD)       | `POST` | `/hotels/book`                        |
| Bookings      | Confirm (→ CONFIRMED)  | `POST` | `/hotels/confirm`                     |
| Bookings      | Cancel                 | `POST` | `/hotels/cancel`                      |

### Flights

| Stage         | Action                 | Method | Endpoint                              |
|---------------|------------------------|--------|---------------------------------------|
| Products      | Flight detail          | `GET`  | `/flights/{sessionId}`                     |
| Availability  | Search flights         | `POST` | `/flights/availability`               |
| Pricing       | Confirm price          | `POST` | `/flights/confirm-price`              |
| Bookings      | Book (→ ON_HOLD)       | `POST` | `/flights/book`                       |
| Bookings      | Confirm (→ CONFIRMED)  | `POST` | `/flights/confirm`                    |
| Bookings      | Cancel                 | `POST` | `/flights/cancel`                     |

### Tickets (Sun World)

| Stage         | Action                 | Method | Endpoint                              |
|---------------|------------------------|--------|---------------------------------------|
| Products      | Ticket variants        | `GET`  | `/tickets/{id}/variants`              |
| Availability  | Search tickets         | `POST` | `/tickets/availability`               |
| Pricing       | Confirm price          | `POST` | `/tickets/confirm-price`              |
| Bookings      | Book (→ ON_HOLD)       | `POST` | `/tickets/book`                       |
| Bookings      | Confirm (→ CONFIRMED)  | `POST` | `/tickets/confirm`                    |
| Bookings      | Cancel                 | `POST` | `/tickets/cancel`                     |

### Combos (Flight + Hotel + Ticket)

| Stage         | Action                 | Method | Endpoint                              |
|---------------|------------------------|--------|---------------------------------------|
| Availability  | Search combos          | `POST` | `/combos/availability`                |
| Availability  | Combo detail           | `GET`  | `/combos/{sessionId}`          |
| Pricing       | Confirm price          | `POST` | `/combos/confirm-price`               |
| Bookings      | Book (→ ON_HOLD)       | `POST` | `/combos/book`                        |
| Bookings      | Confirm (→ CONFIRMED)  | `POST` | `/combos/confirm`                     |
| Bookings      | Cancel                 | `POST` | `/combos/cancel`                      |

### Product Posts (Vouchers & Experiences)

| Stage         | Action                 | Method | Endpoint                              |
|---------------|------------------------|--------|---------------------------------------|
| Products      | List posts             | `GET`  | `/product-posts`                      |
| Products      | Post detail            | `GET`  | `/product-posts/{id}`                 |
| Products      | Post variants          | `GET`  | `/product-posts/{productId}/variants` |
| Pricing       | Confirm price          | `POST` | `/product-posts/confirm-price`        |
| Bookings      | Book (→ ON_HOLD)       | `POST` | `/product-posts/book`                 |
| Bookings      | Confirm (→ CONFIRMED)  | `POST` | `/product-posts/confirm`              |
| Bookings      | Cancel                 | `POST` | `/product-posts/cancel`               |

### Cross-Product & Bookings Query

| Stage         | Action                 | Method | Endpoint                              |
|---------------|------------------------|--------|---------------------------------------|
| Availability  | Cross-product search   | `POST` | `/search`                             |
| Availability  | Get session            | `GET`  | `/sessions/{sessionId}`               |
| Bookings      | List bookings          | `GET`  | `/bookings`                           |
| Bookings      | Booking detail         | `GET`  | `/bookings/{id}`                      |
| Bookings      | Cancel preview         | `GET`  | `/bookings/{id}/cancel-preview`       |
| Vouchers      | List vouchers          | `GET`  | `/bookings/{id}/vouchers`             |
| Vouchers      | Download voucher       | `POST` | `/bookings/{id}/vouchers/download`    |

---

## Timeout SLA per Endpoint

Partners MUST configure client-side connection timeouts per endpoint category.
These match the server-side processing budgets.

| Endpoint Category         | Recommended Timeout | Notes                                 |
|---------------------------|---------------------|---------------------------------------|
| Search (`POST .../search`)| 30 seconds          | May vary by inventory size            |
| Confirm price             | 30 seconds          | Lightweight price-lock operation      |
| Book                      | 60 seconds          | Creates ON_HOLD reservation           |
| Confirm                   | 120 seconds         | Involves payment + ticketing          |
| Cancel                    | 120 seconds         | May involve upstream supplier cancel  |
| Master data (`GET`)       | 15 seconds          | Cached, fast                          |
| Booking detail (`GET`)    | 15 seconds          | Direct database read                  |
| Voucher download          | 30 seconds          | May generate PDF on demand            |

!!! danger "Booking timeout recovery"
    If you do **not** receive a response within the timeout for a write operation
    (`book`, `confirm`), **do NOT immediately retry without checking
    booking status first**. Instead:

    1. Call `GET /bookings/{id}` (or `GET /bookings?partnerOrderRef={ref}`) to check
       whether the operation succeeded
    2. If the booking exists and is in the expected state, do not retry
    3. If the booking does not exist, retry with the **same `Idempotency-Key`**
    4. If still no response after 3 retries, contact the integration team with
       the `requestId` and `traceId`

    This pattern is critical to avoid duplicate bookings. It follows
    the [IETF Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/)
    and matches the same retry semantics used by Stripe, PayPal, Agoda
    (poll with `tag`) and Expedia (retry with `affiliate_reference_id`).

---

## Data Consistency Across Flow Steps

The following values **must remain consistent** across the entire booking flow
(Search → Confirm Price → Book → Confirm):

| Field                | Consistency Rule                                          |
|---------------------|-----------------------------------------------------------|
| `currency`          | Same currency code across all steps                       |
| `checkin` / `checkout` | Same dates across search, confirm-price, and book      |
| `adults`, `children`, `infants`, `rooms` | Same occupancy across all steps    |
| `Accept-Language`   | Same language preference across all steps                 |

!!! warning "Mismatch handling"
    If any of these values differ between steps, the API returns
    `400 VALIDATION_ERROR` with a `CROSS_FIELD_VALIDATION` error indicating
    which field is inconsistent. This is enforced server-side to prevent
    pricing discrepancies.

---

## Typical Hotel Booking Sequence

```mermaid
sequenceDiagram
    participant Partner
    participant SunAPI as Sun OTA API

    Partner->>SunAPI: POST /auth/token
    SunAPI-->>Partner: accessToken (TTL 1h)

    Partner->>SunAPI: POST /hotels/availability
    SunAPI-->>Partner: Hotel results with pricing

    Partner->>SunAPI: POST /hotels/confirm-price
    SunAPI-->>Partner: quoteId (TTL ~15 min)

    Partner->>SunAPI: POST /hotels/book (quoteId + Idempotency-Key)
    SunAPI-->>Partner: bookingId, status=ON_HOLD (TTL ~30 min)

    Partner->>SunAPI: POST /hotels/confirm (bookingId + Idempotency-Key)
    SunAPI-->>Partner: status=CONFIRMED

    Partner->>SunAPI: GET /bookings/{id}/vouchers
    SunAPI-->>Partner: Voucher list with download URLs
```

---

## Currencies

All monetary values use the `Money` object with integer `amount` in minor units
(ISO 4217). Floating-point is never used.

```json
{
  "amount": 1500000,
  "currency": "VND",
  "minorUnits": 0,
  "displayAmount": "1,500,000 VND"
}
```

| Currency | Minor Units | Example                    |
|----------|-------------|----------------------------|
| VND      | 0           | `1500000` = 1,500,000 VND  |
| KRW      | 0           | `50000` = 50,000 KRW       |
| USD      | 2           | `1999` = $19.99            |
| INR      | 2           | `1999` = ₹19.99            |
| TWD      | 2           | `1999` = NT$19.99          |

!!! warning "Never use floating-point for money"
    Always use the integer `amount` field for calculations. The `displayAmount`
    field is for UI rendering only and must not be parsed.

---

## Distributed Tracing

Partners may include a `traceparent` header
([W3C Trace Context](https://www.w3.org/TR/trace-context/)) to correlate
internal traces with Sun's backend:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The server always returns `X-Trace-Id` (32 hex chars) in every response.
**Include this value when reporting incidents to the integration team.**

---

## Cancellation Flow (Two-Step)

Cancellation follows a mandatory two-step process — preview first, then execute.

This matches the explicit two-step flow at
[Agoda](https://developer.agoda.com/demand/docs/cancel-bookings)
(Cancel Preview → Confirm Cancel) and the
[OpenTravel `OTA_HotelResModifyRQ`](https://opentravel.org/) cancellation pattern.

### From ON_HOLD State (Cancel — No Fee)

```mermaid
sequenceDiagram
    participant Partner
    participant SunAPI as Sun OTA API

    Partner->>SunAPI: GET /bookings/{id}/cancel-preview
    SunAPI-->>Partner: canCancel=true, cancelFee=0

    Partner->>SunAPI: POST /{type}/cancel (bookingId)
    SunAPI-->>Partner: status=RELEASED
```

### From CONFIRMED State (Cancel — Fee May Apply)

```mermaid
sequenceDiagram
    participant Partner
    participant SunAPI as Sun OTA API

    Partner->>SunAPI: GET /bookings/{id}/cancel-preview
    SunAPI-->>Partner: canCancel=true, cancelFee, refundAmount, policy

    Note over Partner: Display fee to end-user and get confirmation

    Partner->>SunAPI: POST /{type}/cancel (bookingId + reasonCode)
    SunAPI-->>Partner: status=CANCELLED
```

!!! warning "Always preview before cancel"
    **Never** call cancel without first calling cancel-preview.
    The preview response contains the fee estimate and refund amount that
    **must** be displayed to the end-user before proceeding. This is a
    certification requirement.

### Cancellation Reason Codes

Use `GET /master-data/bookings/cancellation-reasons` to fetch the list of
standardized reason codes. Include the `reasonCode` in the cancel request
body for proper tracking and reporting.
