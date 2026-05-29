# Flights API

Search flights, lock fares, and create bookings.

## Standards & References used on this page

Every field in this page traces back to one of the URLs below.

| Standard                                    | Canonical doc URL                                                                                                  |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| IATA — NDC programme                        | [iata.org — Distribution with Offers & Orders (NDC)](https://www.iata.org/en/programs/airline-distribution/retailing/ndc/) |
| IATA NDC — message reference 21.3           | [docs.ndc.one — NDC Messages](https://docs.ndc.one/docs/21_3/ndc-messages.html)                                    |
| IATA NDC — `AirShoppingRQ`                  | [ATPCO — AirShoppingRQ 2017.2](https://devportal.atpco.net/docs/ndc-solutions/airshoppingrq/) · [Virgin Atlantic NDC 21.3 — AirShopping](https://ndc.virginatlantic.com/docs/airshopping) |
| IATA NDC — `OfferPriceRQ`                   | [ATPCO — OfferPriceRQ 2017.2 (short sell)](https://devportal.atpco.net/docs/ndc-solutions/offerpricerq_short_sell/) · [ATPCO — OfferPrice functional capabilities](https://devportal.atpco.net/ndc-solutions/default/offerprice-functional-capabilities) |
| IATA NDC — `OrderRetrieveRQ`                | [NDC Clearance 25.3 — OrderRetrieveRQ](https://ndc-clearance.netlify.app/25.3/orderretrieverq/)                    |
| IATA NDC — XSD viewer / downloads           | [retailing.iata.org — XSD viewer](https://retailing.iata.org/tools/xsd_viewer/) · [LEVEL NDC schemas](https://www.flylevel.com/en/ndc/resources-appendix/resources-ndc-schemas) |
| Datalex NDC implementation                  | [developers.datalex.com — AirShopping 20.2](https://developers.datalex.com/ndc/8.0.6.0/html/20.2/webservices/air_shopping.html) |
| Amadeus — Flight Offers Search              | [developers.amadeus.com — Flight Offers Search](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-search) · [API reference](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-search/api-reference) |
| Amadeus — Flight Offers Price               | [developers.amadeus.com — Flight Offers Price](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-price) |
| Amadeus — Flight Create Orders              | [developers.amadeus.com — Flight Create Orders](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-create-orders) |
| Sabre — REST APIs                           | [developer.sabre.com — REST documentation](https://developer.sabre.com/docs/rest_apis)                             |
| Travelport — JSON v11                       | [support.travelport.com — JSON APIs](https://support.travelport.com/webhelp/JSONAPIs/)                             |
| IATA airport / city codes                   | [iata.org — Code Search](https://www.iata.org/en/publications/directories/code-search/)                            |
| ITU-T E.164 (phone)                         | [itu.int — E.164](https://www.itu.int/rec/T-REC-E.164/)                                                            |
| IETF — Idempotency-Key                      | [datatracker.ietf.org — Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) |
| IETF — RFC 9457 (errors)                    | [rfc-editor.org — RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)                                                |
| IETF — RFC 9110 (ETag / If-Match)           | [rfc-editor.org — RFC 9110 §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3)                           |
| W3C Trace Context                           | [w3.org — Trace Context](https://www.w3.org/TR/trace-context/)                                                     |
| ISO 4217 (currency)                         | [iso.org — ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)                                             |
| ISO 3166-1 alpha-2 (country)                | [iso.org — ISO 3166](https://www.iso.org/iso-3166-country-codes.html)                                              |


---

## Endpoints

| Method | Path                          | Standard message                                                                                              |
|--------|-------------------------------|---------------------------------------------------------------------------------------------------------------|
| `POST` | `/flights/availability`       | IATA NDC [`AirShoppingRQ`](https://devportal.atpco.net/docs/ndc-solutions/airshoppingrq/)                     |
| `GET`  | `/flights/{sessionId}`        | IATA NDC [`OrderRetrieveRQ`](https://ndc-clearance.netlify.app/25.3/orderretrieverq/) (cached session)        |
| `POST` | `/flights/confirm-price`      | IATA NDC [`OfferPriceRQ`](https://devportal.atpco.net/docs/ndc-solutions/offerpricerq_short_sell/)            |
| `POST` | `/flights/book`               | IATA NDC [`OrderCreateRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html) (Order in `Pending` state)       |
| `POST` | `/flights/confirm`            | IATA NDC [`OrderChangeRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html) + [`ServiceListRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html) (ticketing) |
| `POST` | `/flights/cancel`             | IATA NDC [`OrderCancelRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html)                                  |

All endpoints require `Authorization: Bearer {jwt}`.

---

## POST /flights/availability

Search flights for an Origin & Destination on a specific date.

> **Standard:** [IATA NDC `AirShoppingRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html) ·
> **REST exemplar:** [Amadeus Flight Offers Search v2](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-search).

!!! warning "Roadmap — fields planned for v2.1 (not emitted today)"
    Schema below is the **full contract**. Today's implementation returns a
    subset; planned fields will be added in v2.1 and may be `null` / absent
    until then. No backwards-incompatible change is required.

    **Response — planned:**
    `segments[].segmentKey` ·
    `segments[].marketingCarrier` vs `operatingCarrier` (split) ·
    `segments[].origin.{cityCode, cityName, countryCode}` (and `destination.*`) ·
    `segments[].bookingClass` · `segments[].rbd` ·
    `segments[].aircraft.{code, name, configurationCode}` (currently exposed as `aircraftType` only) ·
    `segments[].mealService` ·
    `segments[].groundDurationMinutes` ·
    `fareDetails.fareFamily.code/name` (currently exposed as flat string) ·
    `fareDetails.rbds`

### Request body

```json
{
  "tripType": "ROUND_TRIP",
  "segments": [
    {
      "origin": "SGN",
      "destination": "DAD",
      "departureDate": "2026-07-01",
      "cabinClass": "ECONOMY"
    },
    {
      "origin": "DAD",
      "destination": "SGN",
      "departureDate": "2026-07-05",
      "cabinClass": "ECONOMY"
    }
  ],
  "passengers": [
    { "type": "ADT", "count": 2 },
    { "type": "CHD", "count": 1, "ages": [7] },
    { "type": "INF", "count": 0 }
  ],
  "filters": {
    "airlines": ["VN", "VJ", "QH"],
    "maxStops": 0,
    "departureTimeRange": { "from": "06:00", "to": "22:00" }
  },
  "currency": "VND",
  "locale": "vi-VN",
  "sortBy": "price",
  "sortOrder": "asc",
  "page": 1,
  "pageSize": 20
}
```

| Field                                        | Type   | Required | Standard origin                                              |
|----------------------------------------------|--------|----------|--------------------------------------------------------------|
| `tripType`                                   | enum   | ✅       | IATA NDC `OriginDestination` count: `ONE_WAY` \| `ROUND_TRIP` \| `MULTI_CITY` |
| `segments[]`                                 | array  | ✅       | IATA NDC `OriginDestination` (1 entry one-way, 2 round-trip, ≥3 multi-city) |
| `segments[].origin`                          | string | ✅       | IATA NDC `Departure/AirportCode` ([IATA airport code](https://www.iata.org/en/publications/directories/code-search/)) |
| `segments[].destination`                     | string | ✅       | IATA NDC `Arrival/AirportCode`                               |
| `segments[].departureDate`                   | date   | ✅       | IATA NDC `Departure/Date`                                    |
| `segments[].cabinClass`                      | enum   | optional | IATA NDC `CabinType/Code` ∈ `{ECONOMY, PREMIUM_ECONOMY, BUSINESS, FIRST}` |
| `passengers[]`                               | array  | ✅       | IATA NDC `PaxList/Pax`                                       |
| `passengers[].type`                          | enum   | ✅       | IATA NDC `PTC` (Pax Type Code) ∈ `{ADT, CHD, INF}` (RBD-aligned) |
| `passengers[].count`                         | int    | ✅       | Number of passengers of this type                            |
| `passengers[].ages`                          | int[]  | ✅ if `CHD` | IATA NDC `Individual/Age` per child                       |
| `filters.airlines`                           | string[]| optional | IATA NDC `PreferredAirline` (IATA 2-letter codes)           |
| `filters.maxStops`                           | int    | optional | IATA NDC `Stopovers/@MaximumQuantity`. `0` = non-stop only   |
| `filters.departureTimeRange.{from,to}`       | time   | optional | Local airport time `HH:MM`                                   |
| `currency`                                   | string | optional | ISO 4217                                                     |
| `locale`                                     | string | optional | BCP 47                                                       |
| `sortBy`                                     | enum   | optional | `price` \| `duration` \| `departure`. Default `price`        |
| `sortOrder` / `page` / `pageSize`            | -      | optional | Standard pagination                                          |

### Response — `200 OK`

```json
{
  "data": {
    "flightData": {
      "sessionId": "FLT-SESS-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
      "itineraries": [
        {
          "itineraryId": "ITIN-001",
          "tripType": "ROUND_TRIP",
          "totalDurationMinutes": 195,
          "segments": [
            {
              "segmentIndex": 0,
              "segmentKey": "SEG-1",
              "leg": "OUTBOUND",
              "marketingCarrier": {
                "code": "VN",
                "name": "Vietnam Airlines",
                "flightNumber": "VN215",
                "logoUrl": "https://media.sunplatform.example/airlines/VN.png"
              },
              "operatingCarrier": {
                "code": "VN",
                "name": "Vietnam Airlines",
                "flightNumber": "VN215"
              },
              "origin": {
                "airportCode": "SGN",
                "airportName": "Tan Son Nhat International Airport",
                "cityCode":    "SGN",
                "cityName":    "Ho Chi Minh City",
                "countryCode": "VN",
                "terminal":    "T1",
                "scheduledAt": "2026-07-01T07:00:00+07:00"
              },
              "destination": {
                "airportCode": "DAD",
                "airportName": "Da Nang International Airport",
                "cityCode":    "DAD",
                "cityName":    "Da Nang",
                "countryCode": "VN",
                "terminal":    "T2",
                "scheduledAt": "2026-07-01T08:20:00+07:00"
              },
              "departureAt": "2026-07-01T07:00:00+07:00",
              "arrivalAt":   "2026-07-01T08:20:00+07:00",
              "durationMinutes": 80,
              "stops": 0,
              "cabinClass":   "ECONOMY",
              "bookingClass": "Y",
              "rbd":          "Y",
              "aircraft": {
                "code": "321",
                "name": "Airbus A321",
                "configurationCode": "A321-200"
              },
              "mealService":   ["MEAL"],
              "groundDurationMinutes": 0
            },
            {
              "segmentIndex": 1,
              "segmentKey": "SEG-2",
              "leg": "INBOUND",
              "marketingCarrier": { "code": "VN", "name": "Vietnam Airlines", "flightNumber": "VN216", "logoUrl": "https://media.sunplatform.example/airlines/VN.png" },
              "operatingCarrier": { "code": "VN", "name": "Vietnam Airlines", "flightNumber": "VN216" },
              "origin":      { "airportCode": "DAD", "airportName": "Da Nang International Airport",   "cityCode": "DAD", "cityName": "Da Nang",          "countryCode": "VN", "terminal": "T2", "scheduledAt": "2026-07-05T18:00:00+07:00" },
              "destination": { "airportCode": "SGN", "airportName": "Tan Son Nhat International Airport","cityCode": "SGN", "cityName": "Ho Chi Minh City", "countryCode": "VN", "terminal": "T1", "scheduledAt": "2026-07-05T19:35:00+07:00" },
              "departureAt": "2026-07-05T18:00:00+07:00",
              "arrivalAt":   "2026-07-05T19:35:00+07:00",
              "durationMinutes": 95,
              "stops": 0,
              "cabinClass":   "ECONOMY",
              "bookingClass": "Y",
              "rbd":          "Y",
              "aircraft":     { "code": "321", "name": "Airbus A321", "configurationCode": "A321-200" },
              "mealService":  ["SNACK"],
              "groundDurationMinutes": 0
            }
          ],
          "fareDetails": {
            "fareBasis": "YOWVN",
            "fareFamily": { "code": "Y", "name": "Economy Smart" },
            "cabinClass": "ECONOMY",
            "baggage": { "checkedBagKg": 23, "handCarryKg": 7 },
            "refundable": true,
            "changeable": true,
            "rbds": ["Y", "B"]
          },
          "pricing": {
            "basePrice":         { "amount": 2100000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.100.000 ₫" },
            "taxesAndFees":      { "amount":  300000, "currency": "VND", "minorUnits": 0, "displayAmount": "300.000 ₫",
              "breakdown": [
                { "type": "AIRPORT_TAX", "amount": 120000 },
                { "type": "FUEL_SURCHARGE", "amount": 180000 }
              ]
            },
            "totalPrice":        { "amount": 2400000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.400.000 ₫" },
            "pricePerPassenger": { "amount":  800000, "currency": "VND", "minorUnits": 0, "displayAmount": "800.000 ₫" }
          },
          "availability": {
            "status": "AVAILABLE",
            "seatsRemaining": 9,
            "isLastSeats": false
          },
          "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJpdGluZXJhcnlJZCI6IklUSU4tMDAxIn0.sig",
          "offerExpiresAt": "2026-05-29T08:34:33.793Z"
        }
      ],
      "totalCount": 45
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "afa85f64-5717-4562-b3fc-2c963f66afc1",
    "traceId":   "bcf92f3577b34da6a3ce929d0e0e7777",
    "timestamp": "2026-05-29T08:04:33.793Z",
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 45,
      "totalPages": 3,
      "hasNext": true,
      "hasPrevious": false,
      "nextCursor": "eyJwYWdlIjoyfQ==",
      "prevCursor": null
    },
    "sort": { "sortBy": "price", "sortOrder": "asc" },
    "searchSession": {
      "sessionId": "FLT-SESS-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
      "expiresAt": "2026-05-29T08:34:33.793Z",
      "ttlSeconds": 1800
    }
  },
  "links": {
    "self":     "/api/v2/flights/availability?page=1&pageSize=20",
    "first":    "/api/v2/flights/availability?page=1&pageSize=20",
    "previous": null,
    "next":     "/api/v2/flights/availability?page=2&pageSize=20",
    "last":     "/api/v2/flights/availability?page=3&pageSize=20"
  }
}
```

#### Response fields — `data.flightData.itineraries[]`

| Field                                                | Source standard                                                                                            |
|------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| `sessionId`                                          | IATA NDC [`ShoppingResponseID`](https://docs.ndc.one/docs/21_3/ndc-messages.html)                          |
| `itineraryId`                                        | IATA NDC [`OfferID`](https://devportal.atpco.net/docs/ndc-solutions/airshoppingrq/) + `OfferItemID`        |
| `totalDurationMinutes`                               | Sum of segment durations + layovers                                                                        |
| `segments[].segmentIndex` / `segmentKey`             | IATA NDC [`SegmentReferences/@SegmentRefID`](https://docs.ndc.one/docs/21_3/ndc-messages.html)             |
| `segments[].leg`                                     | Sun convention: `OUTBOUND` / `INBOUND` (matches `tripType`)                                                |
| `segments[].marketingCarrier.code`                   | IATA NDC [`MarketingCarrierInfo/CarrierDesigCode`](https://developers.datalex.com/ndc/8.0.6.0/html/20.2/webservices/air_shopping.html) — IATA 2-letter |
| `segments[].marketingCarrier.flightNumber`           | IATA NDC `MarketingCarrierInfo/MarketingCarrierFlightNumberText`                                           |
| `segments[].operatingCarrier.code` / `flightNumber`  | IATA NDC `OperatingCarrierInfo/CarrierDesigCode` — distinct from marketing (code-share flights)            |
| `segments[].origin.{airportCode, cityCode, countryCode, terminal, scheduledAt}` | IATA NDC `Departure/AirportCode` + `Terminal/Name` + scheduled `Date` + `Time` |
| `segments[].destination.{...}`                       | IATA NDC `Arrival/AirportCode` + parallels                                                                  |
| `segments[].departureAt` / `arrivalAt`               | ISO 8601 with timezone (local airport time)                                                                |
| `segments[].durationMinutes`                         | IATA NDC `Duration` (ISO 8601 duration → minutes)                                                          |
| `segments[].stops`                                   | IATA NDC `Stops/Quantity`                                                                                  |
| `segments[].cabinClass`                              | IATA NDC `CabinType/Code` ∈ `{ECONOMY, PREMIUM_ECONOMY, BUSINESS, FIRST}`                                  |
| `segments[].bookingClass`                            | IATA NDC `ClassOfService/Code` (single letter `Y/B/J/F`)                                                   |
| `segments[].rbd`                                     | IATA Reservation Booking Designator — single-letter code per fare bucket                                   |
| `segments[].aircraft.code` / `name` / `configurationCode` | IATA NDC `Equipment/AircraftCode` + IATA aircraft-code registry                                       |
| `segments[].mealService[]`                           | IATA NDC `MealService/MealCode` ∈ `{MEAL, SNACK, BREAKFAST, DINNER, KOSHER, VEGETARIAN, NONE}`             |
| `segments[].groundDurationMinutes`                   | IATA NDC `Connection/Duration` — layover between this segment and the next                                 |
| `fareDetails.fareBasis`                              | IATA NDC `FareBasisCode`                                                                                   |
| `fareDetails.fareFamily.code` / `name`               | IATA NDC `FareFamilyCode` (e.g. `Y`, `J`, `F`)                                                             |
| `fareDetails.baggage.{checkedBagKg, handCarryKg}`    | IATA NDC `Baggage/AllowanceDescription` + `WeightAllowance`                                                |
| `fareDetails.refundable` / `changeable`              | IATA NDC `Penalty/@Type` ∈ `{Refund, Change, NoShow}`                                                      |
| `fareDetails.rbds`                                   | IATA Reservation Booking Designator codes                                                                  |
| `pricing.basePrice`                                  | IATA NDC `BaseAmount`                                                                                      |
| `pricing.taxesAndFees`                               | IATA NDC `Taxes/Total` + `Fees/Total` with `breakdown[]`                                                   |
| `pricing.totalPrice`                                 | IATA NDC `TotalAmount`                                                                                     |
| `pricing.pricePerPassenger`                          | IATA NDC `PriceClassRef/PriceDetail/Amount/PerPax`                                                         |
| `availability.status`                                | IATA NDC `Availability/@Status` ∈ `{AVAILABLE, LIMITED, SOLD_OUT}`                                         |
| `availability.seatsRemaining`                        | IATA NDC `Availability/@SeatsLeft` (airlines cap at `9`)                                                   |
| `availability.isLastSeats`                           | **Sun extension** (urgency UI flag)                                                                        |
| `offerToken` / `offerExpiresAt`                      | IATA NDC `OfferID` + TTL                                                                                   |

### Errors

| HTTP | `code`                          | Trigger                                              |
|------|---------------------------------|------------------------------------------------------|
| 400  | `INVALID_IATA_CODE`             | Origin or destination IATA code unknown              |
| 400  | `INVALID_DATE`                  | `departureDate` in the past                          |
| 400  | `MISSING_CHILD_AGES`            | `type: CHD` without `ages[]`                         |
| 400  | `ROUND_TRIP_MISSING_RETURN`     | `tripType: ROUND_TRIP` with fewer than 2 segments    |
| 409  | `FLIGHT_UNAVAILABLE`            | No flights for route on the requested date           |
| 422  | `NO_FLIGHTS_FOUND`              | Search criteria returned no results                  |

---

## POST /flights/confirm-price

Lock in the fare. Returns `quoteId` (TTL ~15 min).

> **Standard:** [IATA NDC `OfferPriceRQ`](https://devportal.atpco.net/docs/ndc-solutions/offerpricerq_short_sell/) ·
> **REST exemplar:** [Amadeus Flight Offers Price](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-price).
> **Note:** IATA NDC mandates `OfferPriceRQ` before `OrderCreateRQ`.

### Request body

```json
{
  "sessionId": "FLT-SESS-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
  "itineraryId": "ITIN-001",
  "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJpdGluZXJhcnlJZCI6IklUSU4tMDAxIn0.sig",
  "currency": "VND"
}
```

| Field         | Type   | Required | Standard origin                                  |
|---------------|--------|----------|--------------------------------------------------|
| `sessionId`   | string | ✅       | IATA NDC `ShoppingResponseID`                    |
| `itineraryId` | string | ✅       | IATA NDC `OfferID`                               |
| `offerToken`  | JWT    | ✅       | From `availability` response                     |
| `currency`    | string | optional | ISO 4217                                         |

### Response — `200 OK`

```json
{
  "data": {
    "quoteId": "QUOTE-FLT-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
    "itineraryId": "ITIN-001",
    "passengerCount": 3,
    "pricing": {
      "basePrice":    { "amount": 2100000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.100.000 ₫" },
      "taxesAndFees": { "amount":  300000, "currency": "VND", "minorUnits": 0, "displayAmount": "300.000 ₫" },
      "totalPrice":   { "amount": 2400000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.400.000 ₫" }
    },
    "priceChanged": false,
    "previousTotalPrice": null,
    "expiresAt": "2026-05-29T08:19:33.793Z",
    "ttlSeconds": 900
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "bfa85f64-5717-4562-b3fc-2c963f66afc2",
    "traceId":   "cdf92f3577b34da6a3ce929d0e0e8888",
    "timestamp": "2026-05-29T08:04:33.793Z"
  }
}
```

| Field                | Standard origin                                            |
|----------------------|------------------------------------------------------------|
| `quoteId`            | IATA NDC `OfferItemID` (re-priced)                         |
| `passengerCount`     | Sum of `passengers[].count`                                |
| `priceChanged`       | Sun extension                                              |
| `previousTotalPrice` | Money / null. Populated when price moved                   |

### Errors

| HTTP | `code`                  | Trigger                                          |
|------|-------------------------|--------------------------------------------------|
| 409  | `PRICE_CHANGED`         | Fare moved since search                          |
| 409  | `FLIGHT_UNAVAILABLE`    | Itinerary sold out                               |
| 410  | `QUOTE_EXPIRED`         | TTL elapsed                                      |
| 410  | `SESSION_EXPIRED`       | `sessionId` TTL elapsed                          |

---

## POST /flights/book

Create booking (PNR pending). **Requires `Idempotency-Key`.**

> **Standard:** [IATA NDC `OrderCreateRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html) ·
> **REST exemplar:** [Amadeus Flight Create Orders](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-create-orders).

!!! warning "Roadmap — fields planned for v2.1"
    **Request — planned:** `passengers[].document.{issuingCountry, expiryDate}` · `passengers[].frequentFlyer` · `ancillaries[]` (BAGGAGE / SEAT / MEAL)
    **Response — planned:** `passengers[].ticketStatus` · `pricing.ancillariesTotal`

### Request body

```json
{
  "quoteId": "QUOTE-FLT-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
  "passengers": [
    {
      "type": "ADT",
      "title": "Mr",
      "firstName": "Minh",
      "lastName": "Nguyen",
      "dateOfBirth": "1990-05-10",
      "gender": "M",
      "nationality": "VN",
      "document": {
        "type": "PASSPORT",
        "number": "B1234567",
        "issuingCountry": "VN",
        "expiryDate": "2030-05-09"
      },
      "frequentFlyer": { "carrierCode": "VN", "number": "VN12345678" }
    },
    {
      "type": "ADT",
      "title": "Ms",
      "firstName": "Anna",
      "lastName": "Nguyen",
      "dateOfBirth": "1992-03-15",
      "gender": "F",
      "nationality": "VN",
      "document": {
        "type": "PASSPORT",
        "number": "B7654321",
        "issuingCountry": "VN",
        "expiryDate": "2029-03-14"
      }
    },
    {
      "type": "CHD",
      "title": "Mstr",
      "firstName": "Khoi",
      "lastName": "Nguyen",
      "dateOfBirth": "2019-08-20",
      "gender": "M",
      "nationality": "VN",
      "document": {
        "type": "PASSPORT",
        "number": "B9999999",
        "issuingCountry": "VN",
        "expiryDate": "2028-08-19"
      }
    }
  ],
  "contact": {
    "firstName": "Anna",
    "lastName": "Nguyen",
    "email": "anna.nguyen@example.com",
    "phone": "+84901234567",
    "country": "VN"
  },
  "ancillaries": [
    { "type": "BAGGAGE", "code": "BAG23", "passengerIndex": 0, "segmentIndex": 0, "price": { "amount": 200000, "currency": "VND", "minorUnits": 0 } },
    { "type": "SEAT",    "code": "12A",   "passengerIndex": 0, "segmentIndex": 0, "price": { "amount":  50000, "currency": "VND", "minorUnits": 0 } }
  ],
  "partnerOrderRef": "ABC-2026-001",
  "saleContext": { "agentRefId": "AGT-VN-0042", "channel": "WEB", "saler": "anna.staff" }
}
```

| Field                                      | Standard origin                                          |
|--------------------------------------------|----------------------------------------------------------|
| `passengers[].type`                        | IATA NDC `PTC` ∈ `{ADT, CHD, INF}`                        |
| `passengers[].title`                       | IATA NDC `NameTitle` ∈ `{Mr, Mrs, Ms, Mstr, Miss, Dr}`    |
| `passengers[].firstName` / `lastName`      | IATA NDC `Individual/GivenName` / `Surname`               |
| `passengers[].dateOfBirth`                 | IATA NDC `Individual/Birthdate`                           |
| `passengers[].gender`                      | IATA NDC `Individual/Gender` ∈ `{M, F, U}`                |
| `passengers[].nationality`                 | IATA NDC `CitizenshipCountryCode` (ISO 3166-1 alpha-2)    |
| `passengers[].document.type`               | IATA NDC `IdentityDocument/IdentityDocumentTypeCode` ∈ `{PASSPORT, NATIONAL_ID, DRIVERS_LICENSE}` |
| `passengers[].document.number`             | IATA NDC `IdentityDocumentID`                             |
| `passengers[].document.issuingCountry`     | IATA NDC `IssuingCountryCode`                             |
| `passengers[].document.expiryDate`         | IATA NDC `ExpiryDate`                                     |
| `passengers[].frequentFlyer`               | IATA NDC `LoyaltyProgramAccount`                          |
| `contact.email`                            | IATA NDC `EmailAddress`                                   |
| `contact.phone`                            | IATA NDC `PhoneNumber` (ITU-T E.164)                      |
| `ancillaries[]`                            | IATA NDC `ServiceList/Service` (baggage / seat / meal)    |
| `partnerOrderRef`                          | IATA NDC `BookingRef[@Type=RESELLER]`                     |
| `saleContext`                              | Sun `PartnerSaleContextRequest`                           |

### Response — `201 Created`

```json
{
  "data": {
    "id": "fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-FLT-2607-001",
    "partnerOrderRef": "ABC-2026-001",
    "status": "ON_HOLD",
    "productType": "FLIGHT",
    "pnr": null,
    "ticketNumbers": [],
    "itinerary": {
      "itineraryId": "ITIN-001",
      "tripType": "ROUND_TRIP",
      "segments": [
        {
          "segmentIndex": 0,
          "leg": "OUTBOUND",
          "flightNumber": "VN215",
          "origin": "SGN",
          "destination": "DAD",
          "departureAt": "2026-07-01T07:00:00+07:00",
          "arrivalAt":   "2026-07-01T08:20:00+07:00",
          "cabinClass": "ECONOMY",
          "bookingClass": "Y"
        },
        {
          "segmentIndex": 1,
          "leg": "INBOUND",
          "flightNumber": "VN216",
          "origin": "DAD",
          "destination": "SGN",
          "departureAt": "2026-07-05T18:00:00+07:00",
          "arrivalAt":   "2026-07-05T19:35:00+07:00",
          "cabinClass": "ECONOMY",
          "bookingClass": "Y"
        }
      ]
    },
    "passengers": [
      {
        "passengerIndex": 0,
        "type": "ADT",
        "fullName": "Minh Nguyen",
        "ticketStatus": "PENDING"
      },
      {
        "passengerIndex": 1,
        "type": "ADT",
        "fullName": "Anna Nguyen",
        "ticketStatus": "PENDING"
      },
      {
        "passengerIndex": 2,
        "type": "CHD",
        "fullName": "Khoi Nguyen",
        "ticketStatus": "PENDING"
      }
    ],
    "contact": {
      "firstName": "Anna",
      "lastName": "Nguyen",
      "email": "anna.nguyen@example.com",
      "phone": "+84901234567",
      "country": "VN"
    },
    "pricing": {
      "basePrice":    { "amount": 2100000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.100.000 ₫" },
      "taxesAndFees": { "amount":  300000, "currency": "VND", "minorUnits": 0, "displayAmount": "300.000 ₫" },
      "ancillariesTotal": { "amount": 250000, "currency": "VND", "minorUnits": 0, "displayAmount": "250.000 ₫" },
      "totalPayment": { "amount": 2650000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.650.000 ₫" }
    },
    "expireAt": "2026-05-29T08:34:33.793Z",
    "ttlSeconds": 1800,
    "saleContext": { "agentRefId": "AGT-VN-0042", "channel": "WEB", "saler": "anna.staff" },
    "audit": {
      "createdAt": "2026-05-29T08:04:33.793Z",
      "createdBy": "ota-partner-abc",
      "updatedAt": "2026-05-29T08:04:33.793Z",
      "updatedBy": "ota-partner-abc",
      "version": 1
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "cfa85f64-5717-4562-b3fc-2c963f66afc3",
    "traceId":   "def92f3577b34da6a3ce929d0e0e9999",
    "timestamp": "2026-05-29T08:04:33.793Z"
  },
  "links": {
    "self":    "/api/v2/bookings/fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55",
    "confirm": "/api/v2/flights/confirm",
    "cancel":  "/api/v2/flights/cancel"
  }
}
```

| Field                          | Standard origin                                         |
|--------------------------------|---------------------------------------------------------|
| `id`                           | IATA NDC `OrderID`                                      |
| `bookingCode`                  | IATA NDC `BookingRef[@Type=PRIME]`                      |
| `pnr`                          | IATA NDC `BookingRef[@Type=PNR]`. Populated on `confirm`|
| `ticketNumbers[]`              | IATA NDC `TicketDocID` (IATA 13-digit). Empty until ticketed |
| `passengers[].ticketStatus`    | IATA NDC `TicketDocInfo/@Status` ∈ `{PENDING, ISSUED, REFUNDED, VOIDED}` |
| `pricing.ancillariesTotal`     | Sum of ancillary prices                                 |

### Errors

| HTTP | `code`                          | Trigger                                                |
|------|---------------------------------|--------------------------------------------------------|
| 409  | `IDEMPOTENCY_KEY_CONFLICT`      | Same key, different body                               |
| 409  | `PRICE_CHANGED`                 | Re-confirm price                                       |
| 409  | `FLIGHT_UNAVAILABLE`            | Sold out                                               |
| 409  | `DOCUMENT_INVALID`              | Passport expiry inside trip window                     |

---

## POST /flights/confirm

Issue ticket. `ON_HOLD` → `CONFIRMED`. **Requires `Idempotency-Key`.**

> **Standard:** [IATA NDC `OrderChangeRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html) + [`ServiceListRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html) — ticketing flow.

### Request body

```json
{
  "bookingId": "fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55"
}
```

### Response — `200 OK`

```json
{
  "data": {
    "id": "fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-FLT-2607-001",
    "status": "CONFIRMED",
    "paymentStatus": "PAID",
    "pnr": "ABC123",
    "ticketNumbers": ["7382101234567", "7382101234568", "7382101234569"],
    "passengers": [
      { "passengerIndex": 0, "fullName": "Minh Nguyen", "ticketStatus": "ISSUED", "ticketNumber": "7382101234567" },
      { "passengerIndex": 1, "fullName": "Anna Nguyen", "ticketStatus": "ISSUED", "ticketNumber": "7382101234568" },
      { "passengerIndex": 2, "fullName": "Khoi Nguyen", "ticketStatus": "ISSUED", "ticketNumber": "7382101234569" }
    ],
    "confirmedAt": "2026-05-29T08:05:30.000Z",
    "audit": {
      "createdAt": "2026-05-29T08:04:33.793Z",
      "createdBy": "ota-partner-abc",
      "updatedAt": "2026-05-29T08:05:30.000Z",
      "updatedBy": "ota-partner-abc",
      "version": 2
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "dfa85f64-5717-4562-b3fc-2c963f66afc4",
    "traceId":   "eff92f3577b34da6a3ce929d0e0e0000",
    "timestamp": "2026-05-29T08:05:30.000Z"
  },
  "links": {
    "self":     "/api/v2/bookings/fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55",
    "vouchers": "/api/v2/bookings/fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55/vouchers"
  }
}
```

### Errors

| HTTP | `code`                          |
|------|---------------------------------|
| 409  | `BOOKING_STATE_CONFLICT`        |
| 410  | `BOOKING_EXPIRED`               |
| 502  | `UPSTREAM_ERROR` (airline GDS)  |

---

## POST /flights/cancel

Cancel a booking.

> **Standard:** [IATA NDC `OrderCancelRQ`](https://docs.ndc.one/docs/21_3/ndc-messages.html).

### Request body

```json
{
  "bookingIds": ["fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55"],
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
        "id": "fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55",
        "bookingCode": "SGR-FLT-2607-001",
        "status": "CANCELLED",
        "pnr": "ABC123",
        "ticketStatuses": [
          { "ticketNumber": "7382101234567", "status": "REFUNDED" },
          { "ticketNumber": "7382101234568", "status": "REFUNDED" },
          { "ticketNumber": "7382101234569", "status": "REFUNDED" }
        ],
        "cancelFee":    { "amount":  300000, "currency": "VND", "minorUnits": 0, "displayAmount": "300.000 ₫" },
        "refundAmount": { "amount": 2350000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.350.000 ₫" },
        "refundExpectedAt": "2026-06-12T00:00:00Z",
        "cancelledAt": "2026-05-29T08:06:00.000Z",
        "reasonCode": "CUST_CHANGE_PLAN",
        "reason": "Customer changed travel plan",
        "audit": { "version": 3 }
      }
    ],
    "summary": { "totalRequested": 1, "totalCancelled": 1, "totalFailed": 0 }
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

### Errors

| HTTP | `code`                          | Trigger                                              |
|------|---------------------------------|------------------------------------------------------|
| 409  | `CANCEL_NOT_ALLOWED`            | After departure or already cancelled                 |

---

## GET /flights/{sessionId}

Re-fetch a previous search session result (TTL ~15 min).

> **Standard:** [IATA NDC `OrderRetrieveRQ`](https://ndc-clearance.netlify.app/25.3/orderretrieverq/) — equivalent for retrieving cached shopping responses by `ShoppingResponseID`.

### Response — `200 OK`

Identical shape to `POST /flights/availability` response.

### Errors

| HTTP | `code`              |
|------|---------------------|
| 404  | `SESSION_NOT_FOUND` |
| 410  | `SESSION_EXPIRED`   |
