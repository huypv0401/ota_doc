# Combos API

Bundle packages: Hotel + Flight + (optional) Ticket.

## Standards & References used on this page

| Standard                                  | Canonical doc URL                                                                                              |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| OpenTravel — `OTA_AirHotelInquiryRQ`      | [opentraveldevelopersnetwork.com — Hotel 2.0](https://www.opentraveldevelopersnetwork.com/hotel-20-availability-and-reservation) · [Active work list](https://www.opentraveldevelopersnetwork.com/all-active-work-public) |
| OpenTravel — `HotelReferenceGroup`        | [schemas.liquid-technologies.com — HotelReferenceGroup](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) |
| OpenTravel — `OTA_PkgBookRQ` / `OTA_PkgAvailRQ` | [opentravel.org](https://opentravel.org/) (vacation-package family)                                      |
| IATA NDC — message reference              | [docs.ndc.one — NDC Messages](https://docs.ndc.one/docs/21_3/ndc-messages.html)                                |
| IATA airport / city codes                 | [iata.org — Code Search](https://www.iata.org/en/publications/directories/code-search/)                        |
| Travelport — JSON v11                     | [support.travelport.com — JSON APIs](https://support.travelport.com/webhelp/JSONAPIs/)                         |
| Expedia Rapid — Lodging + Flight          | [developers.expediagroup.com — Rapid Lodging](https://developers.expediagroup.com/rapid/lodging)               |
| Amadeus — Hotel + Flight                  | [developers.amadeus.com — Hotel Search v3](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-search) · [Flight Offers Search](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-search) |
| IETF — Idempotency-Key                    | [datatracker.ietf.org — Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) |
| IETF — RFC 9457 (errors)                  | [rfc-editor.org — RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)                                            |
| ISO 4217 (currency)                       | [iso.org — ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)                                         |
| Saga distributed-transaction pattern      | [microservices.io — Saga pattern](https://microservices.io/patterns/data/saga.html)                            |


| Method | Path                          | Standard message                                  |
|--------|-------------------------------|---------------------------------------------------|
| `POST` | `/combos/availability`        | OpenTravel `OTA_AirHotelInquiryRQ`                |
| `GET`  | `/combos/{sessionId}`         | OpenTravel `OTA_ReadRQ` (cached package detail)   |
| `POST` | `/combos/confirm-price`       | OpenTravel `OTA_PkgAvailRQ`                       |
| `POST` | `/combos/book`                | OpenTravel `OTA_PkgBookRQ`                        |
| `POST` | `/combos/confirm`             | OpenTravel `OTA_PkgBookRQ` (Commit transition)    |
| `POST` | `/combos/cancel`              | OpenTravel `OTA_CancelRQ`                         |

All endpoints require `Authorization: Bearer {jwt}`.

---

## POST /combos/availability

Search bundled packages combining hotel + flight + optional ticket.

> **Standard:** [OpenTravel `OTA_AirHotelInquiryRQ`](https://opentravel.org/) ·
> **REST exemplar:** [Travelport Air + Hotel JSON](https://support.travelport.com/webhelp/JSONAPIs/)

!!! warning "Roadmap — fields planned for v2.1"
    **Response — planned:**
    `components.hotel.mealPlan` ·
    `components.flight.outbound/inbound.{airline.name, terminal, bookingClass, durationMinutes, stops}` ·
    `components.flight.fareDetails` ·
    `pricing.taxesAndFees` (combined) ·
    `availability.limitingFactor` · `availability.isLastUnits` ·
    `cancellationPolicy` (combo-level)

### Request body

```json
{
  "comboTypes": ["HOTEL_FLIGHT", "HOTEL_TICKET", "HOTEL_FLIGHT_TICKET"],
  "stayDates": {
    "checkin": "2026-07-01",
    "checkout": "2026-07-03"
  },
  "flight": {
    "origin": "HAN",
    "destination": "DAD",
    "departureDate": "2026-07-01",
    "arrivalDate": "2026-07-03",
    "cabinClass": "ECONOMY"
  },
  "destinationCode": "DAD",
  "occupancy": {
    "adults": 2,
    "children": 1,
    "childAges": [7],
    "infants": 0,
    "rooms": 1
  },
  "ratePlanCodes": ["BAR"],
  "ratePlanIds": [],
  "filters": {
    "hotelStarRatings": [4, 5],
    "airlines": ["VN", "VJ"],
    "maxStops": 0
  },
  "isIncludedHotel": true,
  "isIncludedTicket": true,
  "currency": "VND",
  "locale": "vi-VN",
  "sortBy": "saving",
  "sortOrder": "desc",
  "page": 1,
  "pageSize": 20
}
```

| Field                        | Type      | Required             | Standard origin                                              |
|------------------------------|-----------|----------------------|--------------------------------------------------------------|
| `comboTypes[]`               | enum[]    | ✅                   | Sun: `HOTEL_FLIGHT` \| `HOTEL_TICKET` \| `FLIGHT_TICKET` \| `HOTEL_FLIGHT_TICKET` |
| `stayDates.checkin` / `checkout` | date  | ✅                   | OpenTravel `TimeSpan/@Start` / `@End`                        |
| `flight.origin` / `destination` | string | ✅ if combo has flight | IATA NDC `OriginDestination/AirportCode`                  |
| `flight.departureDate`       | date      | ✅ if combo has flight | IATA NDC `Departure/Date`                                  |
| `flight.arrivalDate`         | date      | optional             | IATA NDC `OriginDestination[2]/Departure/Date` (round-trip)  |
| `flight.cabinClass`          | enum      | optional             | IATA NDC `CabinType/Code`                                    |
| `destinationCode`            | string    | ✅                   | IATA airport code or Sun World destination code              |
| `occupancy.adults` / `children` / `infants` / `rooms` | int | ✅ | OpenTravel `GuestCounts` + IATA NDC `Pax`           |
| `occupancy.childAges`        | int[]     | ✅ if `children > 0` | OpenTravel `GuestCount/@Age`                                 |
| `ratePlanCodes` / `ratePlanIds` | -      | optional             | OpenTravel `RatePlan/@RatePlanCode` / Sun `RatePlanDto.Id`   |
| `filters.hotelStarRatings`   | int[]     | optional             | OpenTravel `Award/@Rating`                                   |
| `filters.airlines`           | string[]  | optional             | IATA airline 2-letter codes                                  |
| `filters.maxStops`           | int       | optional             | IATA NDC `Stopovers/@MaximumQuantity`                        |
| `isIncludedHotel` / `isIncludedTicket` | bool | optional        | OpenTravel `Component/@Type` toggles                         |
| `currency` / `locale`        | string    | optional             | ISO 4217 / BCP 47                                            |
| `sortBy`                     | enum      | optional             | `price` \| `saving`. Default `saving`                        |
| `sortOrder` / `page` / `pageSize` | -    | optional             | Standard pagination                                          |

### Response — `200 OK`

```json
{
  "data": {
    "combos": [
      {
        "comboId": "d4e5f6a7-3333-4562-b3fc-2c963f66afa6",
        "comboType": "HOTEL_FLIGHT",
        "name": "Da Nang 2N3D — Novotel + Vietnam Airlines",
        "description": "Round-trip flight HAN-DAD + 2 nights Novotel Da Nang Premier",
        "components": {
          "hotel": {
            "hotelId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
            "name": "Novotel Da Nang Premier Han River",
            "starRating": 5,
            "roomTypeId": "rt-0001",
            "roomTypeName": "Superior City View",
            "ratePlanCode": "BAR",
            "checkin": "2026-07-01",
            "checkout": "2026-07-03",
            "nights": 2,
            "mealPlan": { "code": "BB", "description": "Bed & Breakfast" }
          },
          "flight": {
            "itineraryId": "ITIN-CMB-001",
            "outbound": {
              "flightNumber": "VN215",
              "airline":     { "code": "VN", "name": "Vietnam Airlines" },
              "origin":      { "code": "HAN", "name": "Noi Bai International Airport",   "terminal": "T1" },
              "destination": { "code": "DAD", "name": "Da Nang International Airport",   "terminal": "T2" },
              "departureAt": "2026-07-01T07:00:00+07:00",
              "arrivalAt":   "2026-07-01T08:20:00+07:00",
              "durationMinutes": 80,
              "stops": 0,
              "cabinClass": "ECONOMY",
              "bookingClass": "Y"
            },
            "inbound": {
              "flightNumber": "VN216",
              "airline":     { "code": "VN", "name": "Vietnam Airlines" },
              "origin":      { "code": "DAD", "name": "Da Nang International Airport",   "terminal": "T2" },
              "destination": { "code": "HAN", "name": "Noi Bai International Airport",   "terminal": "T1" },
              "departureAt": "2026-07-03T18:00:00+07:00",
              "arrivalAt":   "2026-07-03T19:20:00+07:00",
              "durationMinutes": 80,
              "stops": 0,
              "cabinClass": "ECONOMY",
              "bookingClass": "Y"
            },
            "fareDetails": {
              "fareFamily": { "code": "Y", "name": "Economy Smart" },
              "baggage": { "checkedBagKg": 23, "handCarryKg": 7 },
              "refundable": false,
              "changeable": true
            }
          },
          "ticket": null
        },
        "pricing": {
          "componentPrices": {
            "hotel":  { "amount": 3000000, "currency": "VND", "minorUnits": 0, "displayAmount": "3.000.000 ₫" },
            "flight": { "amount": 2400000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.400.000 ₫" },
            "ticket": null
          },
          "retailTotal":    { "amount": 5400000, "currency": "VND", "minorUnits": 0, "displayAmount": "5.400.000 ₫" },
          "comboTotal":     { "amount": 4500000, "currency": "VND", "minorUnits": 0, "displayAmount": "4.500.000 ₫" },
          "savingAmount":   { "amount":  900000, "currency": "VND", "minorUnits": 0, "displayAmount": "900.000 ₫" },
          "savingPercent": 17,
          "taxesAndFees":   { "amount":  500000, "currency": "VND", "minorUnits": 0, "displayAmount": "500.000 ₫",
            "breakdown": [
              { "type": "VAT",            "amount": 300000 },
              { "type": "AIRPORT_TAX",    "amount": 120000 },
              { "type": "FUEL_SURCHARGE", "amount":  80000 }
            ]
          }
        },
        "availability": {
          "status": "AVAILABLE",
          "limitingFactor": "FLIGHT_SEATS",
          "remainingCount": 6,
          "isLastUnits": false
        },
        "cancellationPolicy": {
          "type": "PARTIAL_REFUND",
          "freeCancellationDeadline": "2026-06-25T23:59:59+07:00",
          "penalties": [
            { "fromHoursBefore": 168, "toHoursBefore": 48, "feePercent": 20 },
            { "fromHoursBefore":  48, "toHoursBefore":  0, "feePercent": 100 }
          ]
        },
        "media": [
          { "url": "https://media.sunplatform.example/combos/dng-2n3d-01.jpg", "type": "COMBO", "caption": "Da Nang 2N3D package" },
          { "url": "https://media.sunplatform.example/combos/dng-2n3d-02.jpg", "type": "HOTEL", "caption": "Novotel Da Nang exterior" }
        ],
        "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJjb21ib0lkIjoiZDRlNWY2YTcifQ.sig",
        "offerExpiresAt": "2026-05-29T08:20:00.000Z"
      }
    ],
    "totalCount": 12
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "efa85f64-5717-4562-b3fc-2c963f66afb1",
    "traceId":   "fgf92f3577b34da6a3ce929d0e0e7890",
    "timestamp": "2026-05-29T08:08:00.000Z",
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 12,
      "totalPages": 1,
      "hasNext": false,
      "hasPrevious": false,
      "nextCursor": null,
      "prevCursor": null
    },
    "sort":   { "sortBy": "saving", "sortOrder": "desc" },
    "filter": { "appliedFilters": { "hotelStarRatings": [4, 5], "airlines": ["VN", "VJ"], "maxStops": 0 } },
    "searchSession": {
      "sessionId": "COMBO-SESS-9gf92f3577b3",
      "expiresAt": "2026-05-29T08:38:00.000Z",
      "ttlSeconds": 1800
    }
  },
  "links": {
    "self":     "/api/v2/combos/availability?page=1&pageSize=20",
    "first":    "/api/v2/combos/availability?page=1&pageSize=20",
    "previous": null,
    "next":     null,
    "last":     "/api/v2/combos/availability?page=1&pageSize=20"
  }
}
```

#### Response fields — `data.combos[]`

| Field                                | Standard origin                                                |
|--------------------------------------|----------------------------------------------------------------|
| `comboId`                            | Sun-generated unique id                                        |
| `comboType`                          | Sun: `HOTEL_FLIGHT` \| `HOTEL_TICKET` \| `FLIGHT_TICKET` \| `HOTEL_FLIGHT_TICKET` |
| `components.hotel.*`                 | Subset of OpenTravel `HotelDescriptiveContent`                 |
| `components.hotel.nights`            | Derived: `checkout - checkin`                                  |
| `components.hotel.mealPlan`          | OpenTravel `MealPlan` ∈ `{RO, BB, HB, FB, AI}`                 |
| `components.flight.outbound` / `inbound` | IATA NDC segment shape (see Flights API)                   |
| `components.flight.fareDetails`      | IATA NDC `PriceClass` + `Baggage`                              |
| `components.ticket`                  | Subset of Sun `SunWorldTicket` (null if not included)          |
| `pricing.componentPrices`            | Per-component retail price (object keyed by component)         |
| `pricing.retailTotal`                | Sum of `componentPrices` — what the customer would pay separately|
| `pricing.comboTotal`                 | Discounted combo price. **Use for checkout**                   |
| `pricing.savingAmount`               | `retailTotal - comboTotal`                                     |
| `pricing.savingPercent`              | `(savingAmount / retailTotal) × 100`, rounded                  |
| `pricing.taxesAndFees`               | Combined taxes/fees across components with `breakdown[]`       |
| `availability.status`                | OpenTravel `AvailabilityStatus` ∈ `{AVAILABLE, LIMITED, SOLD_OUT}` |
| `availability.limitingFactor`        | Sun: `HOTEL_ROOMS` \| `FLIGHT_SEATS` \| `TICKET_QUOTA`         |
| `availability.remainingCount`        | Units of the limiting component                                |
| `availability.isLastUnits`           | Sun urgency UI flag                                            |
| `cancellationPolicy`                 | OpenTravel `CancelPenalty` collection (combo-level)            |
| `offerToken` / `offerExpiresAt`      | Sun: opaque token for `confirm-price` and `book` (TTL ~30 min) |

### Errors

| HTTP | `code`                          | Trigger                                              |
|------|---------------------------------|------------------------------------------------------|
| 400  | `INVALID_COMBO_TYPE`            | Unrecognised value in `comboTypes[]`                 |
| 400  | `MISSING_FLIGHT_ORIGIN`         | `comboTypes` includes flight but `flight.origin` missing |
| 400  | `MISSING_CHILD_AGES`            | `children > 0` without `childAges`                   |
| 409  | `HOTEL_UNAVAILABLE`             | Hotel component has no availability                  |
| 409  | `FLIGHT_UNAVAILABLE`            | Flight component has no seats                        |
| 422  | `NO_COMBOS_FOUND`               | No packages match criteria                           |

---

## GET /combos/{sessionId}

Fetch full combo detail by `sessionId` (TTL ~15 min).

> **Standard:** [OpenTravel `OTA_ReadRQ`](https://opentravel.org/) — generic retrieve-by-id message.

### Response — `200 OK`

```json
{
  "data": {
    "sessionId": "COMBO-SESS-9gf92f3577b3",
    "expiresAt": "2026-05-29T08:38:00.000Z",
    "ttlSeconds": 1800,
    "flights": [ /* FlightItinerary[] — full schema as in /flights/availability */ ],
    "hotels":  [ /* HotelSummary[] — full schema as in /hotels/availability */ ],
    "tickets": [ /* SunWorldTicket[] — full schema as in /tickets/availability */ ]
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "ffa85f64-5717-4562-b3fc-2c963f66afb2",
    "traceId":   "0a092f3577b34da6a3ce929d0e0e1111",
    "timestamp": "2026-05-29T08:08:30.000Z"
  }
}
```

### Errors

| HTTP | `code`              |
|------|---------------------|
| 404  | `SESSION_NOT_FOUND` |
| 410  | `SESSION_EXPIRED`   |

---

## POST /combos/confirm-price

Lock in combo price for a specific component combination.

> **Standard:** [OpenTravel `OTA_PkgAvailRQ`](https://opentravel.org/) — package availability + price quote.

### Request body

```json
{
  "sessionId": "COMBO-SESS-9gf92f3577b3",
  "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJjb21ib0lkIjoiZDRlNWY2YTcifQ.sig",
  "hotelId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "ratePlanId": "rp-0001",
  "roomTypeId": "rt-0001",
  "flightItineraryId": "ITIN-CMB-001",
  "ticketSelections": [
    { "ticketId": "11111111-1111-1111-1111-111111111111", "variantId": "v-adt", "quantity": 2 },
    { "ticketId": "11111111-1111-1111-1111-111111111111", "variantId": "v-chd", "quantity": 1 }
  ],
  "currency": "VND",
  "locale": "vi-VN"
}
```

| Field                           | Required | Standard origin                                  |
|---------------------------------|----------|--------------------------------------------------|
| `sessionId`                     | ✅       | From `availability` response                     |
| `offerToken`                    | ✅       | From `combos[].offerToken`                       |
| `hotelId` / `ratePlanId` / `roomTypeId` | ✅ if combo has hotel | Sun DTOs                       |
| `flightItineraryId`             | ✅ if combo has flight | IATA NDC `OfferID`                  |
| `ticketSelections[]`            | ✅ if combo has tickets | Per-variant quantity              |

### Response — `200 OK`

```json
{
  "data": {
    "quoteId": "QUOTE-CMB-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
    "comboType": "HOTEL_FLIGHT",
    "pricing": {
      "componentPrices": {
        "hotel":  { "amount": 3000000, "currency": "VND", "minorUnits": 0, "displayAmount": "3.000.000 ₫" },
        "flight": { "amount": 2400000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.400.000 ₫" },
        "ticket": null
      },
      "retailTotal":  { "amount": 5400000, "currency": "VND", "minorUnits": 0, "displayAmount": "5.400.000 ₫" },
      "comboTotal":   { "amount": 4500000, "currency": "VND", "minorUnits": 0, "displayAmount": "4.500.000 ₫" },
      "savingAmount": { "amount":  900000, "currency": "VND", "minorUnits": 0, "displayAmount": "900.000 ₫" },
      "savingPercent": 17,
      "taxesAndFees": { "amount":  500000, "currency": "VND", "minorUnits": 0, "displayAmount": "500.000 ₫" },
      "totalPayment": { "amount": 5000000, "currency": "VND", "minorUnits": 0, "displayAmount": "5.000.000 ₫" }
    },
    "priceChanged": false,
    "previousTotalPrice": null,
    "expiresAt": "2026-05-29T08:23:00.000Z",
    "ttlSeconds": 900
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "1ab85f64-5717-4562-b3fc-2c963f66afc1",
    "traceId":   "1b092f3577b34da6a3ce929d0e0e2222",
    "timestamp": "2026-05-29T08:08:00.000Z"
  }
}
```

### Errors

| HTTP | `code`                          |
|------|---------------------------------|
| 409  | `PRICE_CHANGED`, `HOTEL_UNAVAILABLE`, `FLIGHT_UNAVAILABLE` |
| 410  | `QUOTE_EXPIRED`, `SESSION_EXPIRED` |

---

## POST /combos/book

Create combo booking. **Requires `Idempotency-Key`.**

> **Standard:** [OpenTravel `OTA_PkgBookRQ`](https://opentravel.org/) — vacation-package booking message.

### Request body

```json
{
  "quoteId": "QUOTE-CMB-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
  "guests": [
    { "firstName": "Anna", "lastName": "Nguyen", "title": "Ms", "isPrimary": true },
    { "firstName": "Minh", "lastName": "Nguyen", "title": "Mr", "isPrimary": false }
  ],
  "passengers": [
    {
      "type": "ADT", "title": "Mr",
      "firstName": "Minh", "lastName": "Nguyen",
      "dateOfBirth": "1990-05-10",
      "gender": "M",
      "nationality": "VN",
      "document": { "type": "PASSPORT", "number": "B1234567", "issuingCountry": "VN", "expiryDate": "2030-05-09" }
    },
    {
      "type": "ADT", "title": "Ms",
      "firstName": "Anna", "lastName": "Nguyen",
      "dateOfBirth": "1992-03-15",
      "gender": "F",
      "nationality": "VN",
      "document": { "type": "PASSPORT", "number": "B7654321", "issuingCountry": "VN", "expiryDate": "2029-03-14" }
    }
  ],
  "contact": {
    "firstName": "Anna",
    "lastName": "Nguyen",
    "email": "anna.nguyen@example.com",
    "phone": "+84901234567",
    "country": "VN"
  },
  "partnerOrderRef": "ABC-2026-001",
  "note": "Honeymoon trip — request room with bathtub",
  "saleContext": { "agentRefId": "AGT-VN-0042", "channel": "WEB", "saler": "anna.staff" }
}
```

`guests[]` for hotel component (OpenTravel `ResGuest`); `passengers[]` for flight component (IATA NDC `Pax`).

### Response — `201 Created`

```json
{
  "data": {
    "id": "cmb-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-CMB-2607-001",
    "partnerOrderRef": "ABC-2026-001",
    "status": "ON_HOLD",
    "productType": "COMBO",
    "comboType": "HOTEL_FLIGHT",
    "components": {
      "hotel":  { "bookingId": "h-7d3a9c10-...", "status": "ON_HOLD" },
      "flight": { "bookingId": "f-7d3a9c10-...", "status": "ON_HOLD", "pnr": null }
    },
    "pricing": {
      "componentPrices": {
        "hotel":  { "amount": 3000000, "currency": "VND", "minorUnits": 0, "displayAmount": "3.000.000 ₫" },
        "flight": { "amount": 2400000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.400.000 ₫" }
      },
      "retailTotal":  { "amount": 5400000, "currency": "VND", "minorUnits": 0, "displayAmount": "5.400.000 ₫" },
      "comboTotal":   { "amount": 4500000, "currency": "VND", "minorUnits": 0, "displayAmount": "4.500.000 ₫" },
      "savingAmount": { "amount":  900000, "currency": "VND", "minorUnits": 0, "displayAmount": "900.000 ₫" },
      "totalPayment": { "amount": 5000000, "currency": "VND", "minorUnits": 0, "displayAmount": "5.000.000 ₫" }
    },
    "expireAt": "2026-05-29T08:34:33.793Z",
    "ttlSeconds": 1800,
    "audit": { "createdAt": "2026-05-29T08:04:33.793Z", "updatedAt": "2026-05-29T08:04:33.793Z", "version": 1 }
  },
  "meta":  { "apiVersion": "2.0", "requestId": "2ab85f64-...", "traceId": "2b092f35...", "timestamp": "2026-05-29T08:04:33.793Z" },
  "links": { "self": "/api/v2/bookings/cmb-7d3a9c10-...", "confirm": "/api/v2/combos/confirm", "cancel": "/api/v2/combos/cancel" }
}
```

### Errors

| HTTP | `code`                                                            |
|------|-------------------------------------------------------------------|
| 409  | `IDEMPOTENCY_KEY_CONFLICT`, `PRICE_CHANGED`                       |
| 410  | `QUOTE_EXPIRED`                                                   |

---

## POST /combos/confirm

`ON_HOLD` → `CONFIRMED`. **Atomically** confirms all components. **Requires `Idempotency-Key`.**

> **Standard:** [OpenTravel `OTA_PkgBookRQ` with `ResStatus="Commit"`](https://opentravel.org/).
> **Saga pattern:** All-or-nothing — if any component fails, the entire combo is rolled back to `ON_HOLD`.

### Request body

```json
{ "bookingId": "cmb-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55" }
```

### Response — `200 OK`

```json
{
  "data": {
    "id": "cmb-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-CMB-2607-001",
    "status": "CONFIRMED",
    "paymentStatus": "PAID",
    "components": {
      "hotel":  { "bookingId": "h-7d3a9c10-...", "status": "CONFIRMED" },
      "flight": { "bookingId": "f-7d3a9c10-...", "status": "CONFIRMED", "pnr": "ABC123", "ticketNumbers": ["7382101234570", "7382101234571"] }
    },
    "confirmedAt": "2026-05-29T08:05:30.000Z",
    "audit": { "version": 2 }
  },
  "meta":  { "apiVersion": "2.0", "requestId": "3ab85f64-...", "traceId": "3b092f35...", "timestamp": "2026-05-29T08:05:30.000Z" },
  "links": { "self": "/api/v2/bookings/cmb-7d3a9c10-...", "vouchers": "/api/v2/bookings/cmb-7d3a9c10-.../vouchers" }
}
```

### Errors

| HTTP | `code`                          | Trigger                                              |
|------|---------------------------------|------------------------------------------------------|
| 409  | `BOOKING_STATE_CONFLICT`        | Not in `ON_HOLD`                                     |
| 409  | `COMPONENT_CONFIRM_FAILED`      | One component failed (combo rolled back)             |
| 410  | `BOOKING_EXPIRED`               | TTL elapsed before confirm                           |

---

## POST /combos/cancel

Cancel the combo (all components cancelled together).

> **Standard:** [OpenTravel `OTA_CancelRQ`](https://opentravel.org/) — applies to packages.

### Request body

```json
{
  "bookingIds": ["cmb-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55"],
  "reasonCode": "CUST_CHANGE_PLAN",
  "reason": "Customer changed travel plan"
}
```

### Response — `200 OK`

```json
{
  "data": {
    "results": [
      {
        "id": "cmb-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
        "bookingCode": "SGR-CMB-2607-001",
        "status": "CANCELLED",
        "components": {
          "hotel":  { "status": "CANCELLED", "cancelFee": { "amount": 200000, "currency": "VND", "minorUnits": 0 } },
          "flight": { "status": "CANCELLED", "cancelFee": { "amount": 300000, "currency": "VND", "minorUnits": 0 } }
        },
        "cancelFee":    { "amount":  500000, "currency": "VND", "minorUnits": 0, "displayAmount": "500.000 ₫" },
        "refundAmount": { "amount": 4500000, "currency": "VND", "minorUnits": 0, "displayAmount": "4.500.000 ₫" },
        "refundExpectedAt": "2026-06-12T00:00:00Z",
        "cancelledAt": "2026-05-29T08:06:00.000Z",
        "reasonCode": "CUST_CHANGE_PLAN",
        "audit": { "version": 3 }
      }
    ],
    "summary": { "totalRequested": 1, "totalCancelled": 1, "totalFailed": 0 }
  },
  "meta": { "apiVersion": "2.0", "requestId": "4ab85f64-...", "traceId": "4b092f35...", "timestamp": "2026-05-29T08:06:00.000Z" }
}
```

### Errors

| HTTP | `code`                          |
|------|---------------------------------|
| 409  | `CANCEL_NOT_ALLOWED`            |
