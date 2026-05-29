# Tickets API

Sun World attraction & theme park tickets.

## Standards & References used on this page

| Standard                                  | Canonical doc URL                                                                                                  |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| OpenTravel — `OTA_TourActivityResRQ`      | [opentravel.org](https://opentravel.org/) · [Active work list](https://www.opentraveldevelopersnetwork.com/all-active-work-public) |
| OpenTravel — age-qualifying codes         | [opentravel.org](https://opentravel.org/) (`ADT`, `CHD`, `INF`, `SRC`)                                             |
| Amadeus — Tours and Activities (Search)   | [developers.amadeus.com — Tours and Activities](https://developers.amadeus.com/self-service/category/destination-experiences/api-doc/tours-and-activities) |
| Amadeus — Activities (Detail)             | [developers.amadeus.com — Activity by id](https://developers.amadeus.com/self-service/category/destination-experiences) |
| Viator — Affiliate API                    | [docs.viator.com — Partner API](https://docs.viator.com/partner-api/technical/)                                    |
| GetYourGuide — Partner API                | [partner.getyourguide.com — Supplier API](https://partner.getyourguide.com/)                                       |
| Klook — Partner OpenAPI                   | [klook.gitbook.io — OpenAPI](https://klook.gitbook.io/openapi)                                                      |
| Stripe — Products & Prices                | [docs.stripe.com — Products](https://docs.stripe.com/api/products) · [Prices](https://docs.stripe.com/api/prices)  |
| Shopify — Product Variants                | [shopify.dev — ProductVariant](https://shopify.dev/docs/api/storefront/latest/objects/ProductVariant)              |
| IETF — Idempotency-Key                    | [datatracker.ietf.org — Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) |
| ISO 4217 (currency)                       | [iso.org — ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)                                             |
| ISO 8601 (date/time)                      | [iso.org — ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)                                       |
| IANA Time Zone Database                   | [iana.org — Time Zones](https://www.iana.org/time-zones)                                                            |


| Method | Path                              | Standard reference                                |
|--------|-----------------------------------|---------------------------------------------------|
| `POST` | `/tickets/availability`           | Amadeus Activities — Availability                 |
| `GET`  | `/tickets/{id}/variants`          | Stripe `Prices` for a Product (variant pattern)   |
| `POST` | `/tickets/confirm-price`          | Amadeus Activities — Quote                        |
| `POST` | `/tickets/book`                   | Amadeus Activities — Booking (hold)               |
| `POST` | `/tickets/confirm`                | Amadeus Activities — Booking (confirm)            |
| `POST` | `/tickets/cancel`                 | OpenTravel `OTA_CancelRQ`                         |

All endpoints require `Authorization: Bearer {jwt}`.

---

## POST /tickets/availability

Search Sun World tickets for a destination and visit date.

> **Standard:** [Amadeus Tours and Activities — Search](https://developers.amadeus.com/self-service/category/destination-experiences) ·
> **Alternative:** [Viator `availability/schedules`](https://docs.viator.com/partner-api/technical/).

!!! warning "Roadmap — fields planned for v2.1"
    **Response — planned:**
    `items[].destination.code/name` (currently embedded in ticket name) ·
    `items[].openingHours.{open, close}` ·
    `items[].minQuantity` · `items[].maxQuantity` ·
    `items[].availability.{status, remainingCount, isLastTickets}` ·
    `items[].variants[].ageQualifyingCode` · `ageRange.{min, max}` ·
    `items[].variants[].redemptionMethod` · `deliveryFormat`

### Request body

```json
{
  "usageDate": "2026-07-01",
  "sunWorldTicketIds": ["11111111-1111-1111-1111-111111111111"],
  "destinationCodes": ["BANA"],
  "airportCode": "DAD",
  "guestCounts": [
    { "type": "ADT", "count": 2 },
    { "type": "CHD", "count": 1, "ages": [7] }
  ],
  "currency": "VND",
  "locale": "vi-VN",
  "page": 1,
  "pageSize": 20
}
```

| Field                | Type     | Required | Standard origin                                            |
|----------------------|----------|----------|------------------------------------------------------------|
| `usageDate`          | date     | ✅       | Amadeus `activityDate`                                     |
| `sunWorldTicketIds`  | uuid[]   | optional | Amadeus `activityIds` filter                               |
| `destinationCodes`   | string[] | optional | Sun World destination code (e.g. `BANA`, `FANS`, `HONS`)   |
| `airportCode`        | string   | optional | IATA — nearest-attraction filter                           |
| `guestCounts[]`      | array    | optional | OpenTravel `GuestCounts`. Used for variant matching        |
| `currency` / `locale`| string   | optional | ISO 4217 / BCP 47                                          |

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "11111111-1111-1111-1111-111111111111",
        "code": "BANA-FULL-DAY",
        "name": "Ba Na Hills Full Day Pass — Cable Car + Sun World",
        "shortDescription": "Round-trip cable car + all-area access",
        "destination": { "code": "BANA", "name": "Ba Na Hills Sun World" },
        "validOnDate": "2026-07-01",
        "openingHours": { "open": "07:30", "close": "22:00" },
        "minQuantity": 1,
        "maxQuantity": 20,
        "media": [
          { "url": "https://media.sunplatform.example/tickets/bana/cable-car.jpg", "type": "ATTRACTION", "caption": "Ba Na Hills cable car" },
          { "url": "https://media.sunplatform.example/tickets/bana/golden-bridge.jpg", "type": "ATTRACTION", "caption": "Golden Bridge" }
        ],
        "lowestPrice": { "amount": 650000, "currency": "VND", "minorUnits": 0, "displayAmount": "650.000 ₫" },
        "availability": {
          "status": "AVAILABLE",
          "remainingCount": 350,
          "isLastTickets": false
        },
        "variants": [
          {
            "variantId": "v-adt-001",
            "code": "ADT",
            "name": "Adult ticket (≥12 years)",
            "ageQualifyingCode": "ADT",
            "ageRange": { "min": 12, "max": 200 },
            "price": { "amount": 750000, "currency": "VND", "minorUnits": 0, "displayAmount": "750.000 ₫" },
            "redemptionMethod": "DIGITAL",
            "deliveryFormat": "QRCODE"
          },
          {
            "variantId": "v-chd-001",
            "code": "CHD",
            "name": "Child ticket (3–11 years)",
            "ageQualifyingCode": "CHD",
            "ageRange": { "min": 3, "max": 11 },
            "price": { "amount": 650000, "currency": "VND", "minorUnits": 0, "displayAmount": "650.000 ₫" },
            "redemptionMethod": "DIGITAL",
            "deliveryFormat": "QRCODE"
          }
        ],
        "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJ0aWNrZXRJZCI6IjExMTExIn0.sig",
        "offerExpiresAt": "2026-05-29T08:45:00.000Z"
      }
    ],
    "totalCount": 5
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "5ab85f64-5717-4562-b3fc-2c963f66afb1",
    "traceId":   "5b092f3577b34da6a3ce929d0e0e3333",
    "timestamp": "2026-05-29T08:07:00.000Z",
    "pagination": {
      "page": 1, "pageSize": 20, "totalItems": 5, "totalPages": 1,
      "hasNext": false, "hasPrevious": false, "nextCursor": null, "prevCursor": null
    }
  },
  "links": {
    "self":     "/api/v2/tickets/availability?page=1&pageSize=20",
    "first":    "/api/v2/tickets/availability?page=1&pageSize=20",
    "previous": null,
    "next":     null,
    "last":     "/api/v2/tickets/availability?page=1&pageSize=20"
  }
}
```

| Field                                       | Standard origin                                      |
|---------------------------------------------|------------------------------------------------------|
| `id` / `code` / `name`                      | Sun `SunWorldTicketDto`                              |
| `destination.code`                          | Sun World internal destination registry              |
| `openingHours`                              | OpenTravel `OperationSchedule/OperatingTimes`        |
| `minQuantity` / `maxQuantity`               | Amadeus `minTravelers` / `maxTravelers`              |
| `variants[].ageQualifyingCode`              | OpenTravel age-qualifying code ∈ `{ADT, CHD, INF, SRC}` |
| `variants[].ageRange.{min,max}`             | OpenTravel `AgeRange`                                |
| `variants[].redemptionMethod`               | OpenTravel `DeliveryMethods` ∈ `{DIGITAL, PRINT, MANIFEST}` |
| `variants[].deliveryFormat`                 | `QRCODE` \| `CODE128` \| `PDF_URL` (Sun convention)  |
| `availability.status`                       | OpenTravel `AvailabilityStatus`                      |

### Errors

| HTTP | `code`                              |
|------|-------------------------------------|
| 400  | `INVALID_DATE` (date in the past)   |
| 409  | `TICKET_UNAVAILABLE`                |

---

## GET /tickets/{id}/variants

List variants for a ticket.

> **Standard:** [Stripe `GET /v1/prices?product={id}`](https://docs.stripe.com/api/prices/list) — canonical variant pattern.

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "v-adt-001",
        "code": "ADT",
        "name": "Adult ticket (≥12 years)",
        "ageQualifyingCode": "ADT",
        "ageRange": { "min": 12, "max": 200 },
        "price": { "amount": 750000, "currency": "VND", "minorUnits": 0, "displayAmount": "750.000 ₫" },
        "attributes": [
          { "key": "includes_lunch",   "value": "false" },
          { "key": "includes_transfer","value": "false" }
        ],
        "redemptionMethod": "DIGITAL",
        "deliveryFormat": "QRCODE"
      }
    ]
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## POST /tickets/confirm-price

Lock in price. Returns `quoteId` (TTL ~15 min).

### Request body

```json
{
  "sessionId": "TKT-SESS-7f3a91",
  "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJ0aWNrZXRJZCI6IjExMTExIn0.sig",
  "items": [
    { "ticketId": "11111111-1111-1111-1111-111111111111", "variantId": "v-adt-001", "quantity": 2, "usageDate": "2026-07-01" },
    { "ticketId": "11111111-1111-1111-1111-111111111111", "variantId": "v-chd-001", "quantity": 1, "usageDate": "2026-07-01" }
  ],
  "currency": "VND",
  "locale": "vi-VN"
}
```

### Response — `200 OK`

```json
{
  "data": {
    "quoteId": "QUOTE-TKT-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
    "items": [
      { "ticketId": "11111111-1111-1111-1111-111111111111", "variantId": "v-adt-001", "quantity": 2, "unitPrice": { "amount": 750000, "currency": "VND", "minorUnits": 0 }, "lineTotal": { "amount": 1500000, "currency": "VND", "minorUnits": 0 } },
      { "ticketId": "11111111-1111-1111-1111-111111111111", "variantId": "v-chd-001", "quantity": 1, "unitPrice": { "amount": 650000, "currency": "VND", "minorUnits": 0 }, "lineTotal": { "amount":  650000, "currency": "VND", "minorUnits": 0 } }
    ],
    "pricing": {
      "subTotal":     { "amount": 2150000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.150.000 ₫" },
      "taxesAndFees": { "amount":       0, "currency": "VND", "minorUnits": 0, "displayAmount": "0 ₫" },
      "totalPrice":   { "amount": 2150000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.150.000 ₫" }
    },
    "priceChanged": false,
    "previousTotalPrice": null,
    "expiresAt": "2026-05-29T08:22:00.000Z",
    "ttlSeconds": 900
  },
  "meta": { "apiVersion": "2.0", "requestId": "6ab85f64-...", "traceId": "6b092f35...", "timestamp": "2026-05-29T08:07:00.000Z" }
}
```

### Errors

| HTTP | `code`                                  |
|------|-----------------------------------------|
| 409  | `PRICE_CHANGED`, `TICKET_UNAVAILABLE`   |
| 410  | `QUOTE_EXPIRED`                         |

---

## POST /tickets/book

Create booking. **Requires `Idempotency-Key`.**

### Request body

```json
{
  "quoteId": "QUOTE-TKT-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
  "contact": {
    "firstName": "Anna",
    "lastName": "Nguyen",
    "email": "anna.nguyen@example.com",
    "phone": "+84901234567",
    "country": "VN"
  },
  "partnerOrderRef": "ABC-2026-002",
  "saleContext": { "agentRefId": "AGT-VN-0042", "channel": "WEB" }
}
```

### Response — `201 Created`

```json
{
  "data": {
    "id": "tkt-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-TKT-2607-001",
    "partnerOrderRef": "ABC-2026-002",
    "status": "ON_HOLD",
    "productType": "TICKET",
    "items": [
      { "ticketId": "11111111-1111-1111-1111-111111111111", "ticketName": "Ba Na Hills Full Day Pass", "variantId": "v-adt-001", "variantName": "Adult", "quantity": 2, "usageDate": "2026-07-01" },
      { "ticketId": "11111111-1111-1111-1111-111111111111", "ticketName": "Ba Na Hills Full Day Pass", "variantId": "v-chd-001", "variantName": "Child", "quantity": 1, "usageDate": "2026-07-01" }
    ],
    "contact": { "firstName": "Anna", "lastName": "Nguyen", "email": "anna.nguyen@example.com", "phone": "+84901234567", "country": "VN" },
    "pricing": {
      "subTotal":     { "amount": 2150000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.150.000 ₫" },
      "taxesAndFees": { "amount":       0, "currency": "VND", "minorUnits": 0, "displayAmount": "0 ₫" },
      "totalPayment": { "amount": 2150000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.150.000 ₫" }
    },
    "expireAt": "2026-05-29T08:34:33.793Z",
    "ttlSeconds": 1800,
    "audit": { "createdAt": "2026-05-29T08:04:33.793Z", "updatedAt": "2026-05-29T08:04:33.793Z", "version": 1 }
  },
  "meta":  { "apiVersion": "2.0", "requestId": "7ab85f64-...", "traceId": "7b092f35...", "timestamp": "2026-05-29T08:04:33.793Z" },
  "links": { "self": "/api/v2/bookings/tkt-7d3a9c10-...", "confirm": "/api/v2/tickets/confirm", "cancel": "/api/v2/tickets/cancel" }
}
```

### Errors

| HTTP | `code`                                  |
|------|-----------------------------------------|
| 409  | `IDEMPOTENCY_KEY_CONFLICT`              |
| 410  | `QUOTE_EXPIRED`                         |

---

## POST /tickets/confirm

`ON_HOLD` → `CONFIRMED`. Vouchers become available via `GET /bookings/{id}/vouchers`. **Requires `Idempotency-Key`.**

### Request body

```json
{ "bookingId": "tkt-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55" }
```

### Response — `200 OK`

```json
{
  "data": {
    "id": "tkt-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-TKT-2607-001",
    "status": "CONFIRMED",
    "paymentStatus": "PAID",
    "vouchersAvailable": true,
    "confirmedAt": "2026-05-29T08:05:30.000Z",
    "audit": { "version": 2 }
  },
  "meta":  { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." },
  "links": { "self": "/api/v2/bookings/tkt-7d3a9c10-...", "vouchers": "/api/v2/bookings/tkt-7d3a9c10-.../vouchers" }
}
```

---

## POST /tickets/cancel

### Request body

```json
{ "bookingIds": ["tkt-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55"], "reasonCode": "CUST_CHANGE_PLAN" }
```

### Response — `200 OK`

```json
{
  "data": {
    "results": [
      {
        "id": "tkt-7d3a9c10-...",
        "bookingCode": "SGR-TKT-2607-001",
        "status": "CANCELLED",
        "cancelFee":    { "amount":       0, "currency": "VND", "minorUnits": 0, "displayAmount": "0 ₫" },
        "refundAmount": { "amount": 2150000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.150.000 ₫" },
        "refundExpectedAt": "2026-06-05T00:00:00Z",
        "cancelledAt": "2026-05-29T08:06:00.000Z",
        "audit": { "version": 3 }
      }
    ],
    "summary": { "totalRequested": 1, "totalCancelled": 1, "totalFailed": 0 }
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

### Errors

| HTTP | `code`                                              |
|------|-----------------------------------------------------|
| 409  | `CANCEL_NOT_ALLOWED` (after `usageDate`)            |
