# Hotels API

Search hotels, lock prices, and create bookings.

## Standards & References used on this page

Every field in this page traces back to one of the URLs below.

| Standard                      | Canonical doc URL                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------------|
| OpenTravel — `HotelReferenceGroup` | [schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) |
| OpenTravel — `HotelRef`       | [schemas.liquid-technologies.com/OpenTravel/2008B/hotelref.html](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelref.html) |
| OpenTravel — `OTA_HotelDescriptiveInfoRS` | [opentravelcommunityforum.com — `OTA_HotelDescriptiveInfoRS`](http://www.opentravelcommunityforum.com/OpenTravelMUG/OTA_HotelDescriptiveInfoRS.html) |
| OpenTravel — `HotelCityCode` (IATA) | [documentation.jet-messaging.com — `HotelCityCode`](http://documentation.jet-messaging.com/OpenTravel/OTA/V2014A/Hotel/1_5/html/5c654767-bd12-39d3-fd66-94f3c665799f.htm) |
| OpenTravel — Hotel 2.0 working group | [opentraveldevelopersnetwork.com — Hotel 2.0](https://www.opentraveldevelopersnetwork.com/hotel-20-availability-and-reservation) |
| HTNG                         | [htng.org](https://htng.org/)                                                                            |
| Amadeus — Hotel Search v3    | [developers.amadeus.com — Hotel Search v3](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-search) · [API reference](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-search/api-reference) |
| Amadeus — Hotel Booking v2   | [developers.amadeus.com — Hotel Booking v2](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-booking) |
| Amadeus — Hotel APIs tutorial| [developers.amadeus.com — Hotel APIs](https://developers.amadeus.com/self-service/apis-docs/guides/developer-guides/resources/hotels/) |
| Agoda Demand — Search API    | [developer.agoda.com — JSON Search API](https://developer.agoda.com/demand/docs/json-search-api)         |
| Agoda Demand — Precheck + Book | [developer.agoda.com — JSON Book API](https://developer.agoda.com/demand/docs/json-book-api)          |
| Agoda Demand — Cancel API    | [developer.agoda.com — Cancel Bookings](https://developer.agoda.com/demand/docs/cancel-bookings)         |
| Agoda Demand — Best Practices| [developer.agoda.com — Certification](https://developer.agoda.com/demand/docs/best-practices-certification-process) |
| Agoda Demand — Appendix (codes) | [developer.agoda.com — Appendix](https://developer.agoda.com/demand/docs/appendix)                    |
| Booking.com Connectivity     | [developers.booking.com — Connectivity](https://developers.booking.com/connectivity/docs)                |
| Expedia Rapid — Lodging      | [developers.expediagroup.com — Rapid Lodging](https://developers.expediagroup.com/rapid/lodging)         |
| Expedia Rapid — Error responses | [developers.expediagroup.com — Rapid errors](https://developers.expediagroup.com/rapid/resources/error-responses-lodging) |
| IETF — Idempotency-Key       | [datatracker.ietf.org — Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) |
| IETF — RFC 9110 (ETag/If-Match) | [rfc-editor.org — RFC 9110 §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3)              |
| IETF — RFC 9457 (Problem Details) | [rfc-editor.org — RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)                                 |
| IETF — RFC 9111 (Caching)    | [rfc-editor.org — RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)                                      |
| ISO 4217 (currency)          | [iso.org — ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)                                   |
| IATA City / Airport codes    | [iata.org — Code Search](https://www.iata.org/en/publications/directories/code-search/)                  |
| ITU-T E.164 (phone)          | [itu.int — E.164](https://www.itu.int/rec/T-REC-E.164/)                                                  |
| BCP 47 (language)            | [rfc-editor.org — RFC 5646](https://www.rfc-editor.org/rfc/rfc5646)                                      |
| W3C Trace Context            | [w3.org — Trace Context](https://www.w3.org/TR/trace-context/)                                           |

---

## Endpoints

| Method | Path                                       | Standard message                                                                                                  |
|--------|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `POST` | `/hotels/availability`                     | OpenTravel [`OTA_HotelAvailRQ`](https://www.opentraveldevelopersnetwork.com/hotel-20-availability-and-reservation) |
| `GET`  | `/hotels/{id}`                             | OpenTravel [`OTA_HotelDescriptiveInfoRS`](http://www.opentravelcommunityforum.com/OpenTravelMUG/OTA_HotelDescriptiveInfoRS.html) |
| `GET`  | `/hotels/{id}/rooms`                       | Derived from `HotelDescriptiveContent.GuestRoom`                                                                  |
| `GET`  | `/hotels/{id}/rate-plans`                  | Derived from `HotelRatePlan`                                                                                      |
| `GET`  | `/hotels/{id}/cancellation-policies`       | Derived from `CancelPenalty`                                                                                      |
| `POST` | `/hotels/confirm-price`                    | OpenTravel `OTA_HotelResRQ` with `ResStatus="Quote"` · [Agoda Precheck](https://developer.agoda.com/demand/docs/json-book-api) |
| `POST` | `/hotels/book`                             | OpenTravel `OTA_HotelResRQ` with `ResStatus="Reserved"` · [Amadeus Hotel Booking v2](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-booking) |
| `POST` | `/hotels/confirm`                          | OpenTravel `OTA_HotelResRQ` with `ResStatus="Commit"`                                                             |
| `POST` | `/hotels/cancel`                           | OpenTravel `OTA_CancelRQ` · [Agoda Cancel](https://developer.agoda.com/demand/docs/cancel-bookings)              |

All endpoints require `Authorization: Bearer {jwt}`.

---

## POST /hotels/availability

Search hotels with real-time pricing for a stay period and occupancy.

> **Canonical message:** OpenTravel [`OTA_HotelAvailRQ`](https://www.opentraveldevelopersnetwork.com/hotel-20-availability-and-reservation)
> **REST exemplar:** Amadeus [`GET /v3/shopping/hotel-offers` — API reference](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-search/api-reference)
> **Vendor parallel:** Agoda [JSON Search API — `POST /json/search`](https://developer.agoda.com/demand/docs/json-search-api)

!!! warning "Roadmap — fields planned for v2.1 (not emitted today)"
    The schema below is the **full contract**. The following request and
    response fields are part of the standard contract but **not yet emitted**
    by the current implementation. They will be added in v2.1
    and partners can integrate against the schema today — fields will simply be
    `null` / absent until then. No backwards-incompatible change is required.

    **Request — planned:**
    `destination.geoCode.radiusKm` ·
    `filters.chainCodes` · `filters.brandCodes` · `filters.priceRange` ·
    `filters.mealPlans` · `filters.freeCancellationOnly` · `filters.payAtPropertyOnly`

    **Response — planned:**
    `hotel.hotelReference.{chainCode, chainName, brandCode, brandName, hotelCode, hotelCityCode, hotelCodeContext, ttiCode}` ·
    `hotel.guestRating.{score, scale, reviewCount, source}` ·
    `hotel.geoCode.distanceFromCenterKm` · `hotel.timezone` ·
    `roomType.viewType` · `roomType.smokingPolicy` ·
    `ratePlan.ratePlanType` · `ratePlan.paymentMode` · `ratePlan.guaranteeType` ·
    `boardBasis` ·
    `pricing.taxesAndFees.breakdown[].includedInRate` ·
    `pricing.commissionPercent` · `pricing.currencyExchange` ·
    `availability.minStayNights` · `availability.maxStayNights` · `availability.isLastRoom` ·
    `mealPlan.mealsIncluded` · `promotions[]` ·
    `guaranteeRequirement.creditCardAcceptedTypes` ·
    `data.facets`

### Request body

```json
{
  "stayDates": {
    "checkin": "2026-07-01",
    "checkout": "2026-07-03"
  },
  "occupancy": {
    "adults": 2,
    "children": 1,
    "childAges": [7],
    "infants": 0,
    "rooms": 1
  },
  "destination": {
    "cityCode": "DAD",
    "countryCode": "VN",
    "geoCode": { "latitude": 16.0678, "longitude": 108.2208, "radiusKm": 5 },
    "airportCode": "DAD"
  },
  "filters": {
    "hotelIds": ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    "chainCodes": ["AC", "HL"],
    "brandCodes": ["NV", "HP"],
    "starRatings": [4, 5],
    "amenities": ["POOL", "WIFI", "BREAKFAST"],
    "priceRange": {
      "min": { "amount":  500000, "currency": "VND", "minorUnits": 0 },
      "max": { "amount": 5000000, "currency": "VND", "minorUnits": 0 }
    },
    "mealPlans": ["BB", "HB"],
    "freeCancellationOnly": true,
    "payAtPropertyOnly": false
  },
  "ratePlanCodes": ["BAR", "CORP"],
  "ratePlanIds": ["a1b2c3d4-0000-4562-b3fc-2c963f66afa6"],
  "currency": "VND",
  "locale": "vi-VN",
  "sortBy": "price",
  "sortOrder": "asc",
  "page": 1,
  "pageSize": 20
}
```

| Field                          | Type           | Required             | Source standard                                                                 |
|--------------------------------|----------------|----------------------|---------------------------------------------------------------------------------|
| `stayDates.checkin`            | date (ISO 8601)| ✅                   | OpenTravel `TimeSpan/@Start`                                                    |
| `stayDates.checkout`           | date (ISO 8601)| ✅                   | OpenTravel `TimeSpan/@End`                                                      |
| `occupancy.adults`             | int (1–9)      | ✅                   | OpenTravel `GuestCounts/GuestCount[@AgeQualifyingCode=10]`                      |
| `occupancy.children`           | int (0–9)      | optional             | OpenTravel `GuestCounts/GuestCount[@AgeQualifyingCode=8]`                       |
| `occupancy.childAges`          | int[] (0–17)   | ✅ if children > 0   | OpenTravel `GuestCount/@Age` per child                                          |
| `occupancy.infants`            | int (0–9)      | optional             | OpenTravel `GuestCount[@AgeQualifyingCode=7]`                                   |
| `occupancy.rooms`              | int (1–9)      | optional             | OpenTravel `RoomStay/@NumberOfUnits`                                            |
| `destination.cityCode`         | string         | optional             | OpenTravel [`HotelCityCode`](http://documentation.jet-messaging.com/OpenTravel/OTA/V2014A/Hotel/1_5/html/5c654767-bd12-39d3-fd66-94f3c665799f.htm) — IATA city code |
| `destination.countryCode`      | string         | optional             | ISO 3166-1 alpha-2                                                              |
| `destination.geoCode`          | object         | optional             | OpenTravel `Position` + `radiusKm` extension                                    |
| `destination.airportCode`      | string         | optional             | [IATA airport code](https://www.iata.org/en/publications/directories/code-search/) |
| `filters.hotelIds`             | uuid[]         | optional             | Sun `HotelDto.Id`                                                               |
| `filters.chainCodes`           | string[] (1–8) | optional             | OpenTravel [`ChainCode`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) (`AC`, `HL`, `MR`…)  |
| `filters.brandCodes`           | string[] (1–8) | optional             | OpenTravel [`BrandCode`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) (`NV`, `HP`…) |
| `filters.starRatings`          | int[] (1–5)    | optional             | OpenTravel `Award/@Rating`                                                      |
| `filters.amenities`            | string[]       | optional             | [HTNG Amenity Code List](https://htng.org/)                                     |
| `filters.priceRange.{min,max}` | Money          | optional             | Amadeus `priceRange` + Sun envelope                                             |
| `filters.mealPlans`            | enum[]         | optional             | OpenTravel `MealPlan` ∈ `{RO, BB, HB, FB, AI}`                                  |
| `filters.freeCancellationOnly` | bool           | optional             | OpenTravel `CancelPenalty[@NonRefundable=false]` filter                         |
| `filters.payAtPropertyOnly`    | bool           | optional             | OpenTravel `PaymentMode="PayAtHotel"` filter                                    |
| `ratePlanCodes`                | string[]       | optional             | OpenTravel `RatePlan/@RatePlanCode`                                             |
| `ratePlanIds`                  | uuid[]         | optional             | **Sun extension** — `RatePlan.Id`                                               |
| `currency`                     | string         | optional             | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) — defaults to partner config |
| `locale`                       | string         | optional             | [BCP 47](https://www.rfc-editor.org/rfc/rfc5646) — default `vi-VN`              |
| `sortBy`                       | enum           | optional             | `price` \| `name` \| `starRating` \| `distance`                                 |
| `sortOrder`                    | enum           | optional             | `asc` \| `desc`. Default `asc`                                                  |
| `page` / `pageSize`            | int            | optional             | Standard offset pagination ([JSON:API §8](https://jsonapi.org/format/#fetching-pagination)) |

### Response — `200 OK`

```json
{
  "data": {
    "hotels": [
      {
        "hotel": {
          "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
          "code": "NVT-DAD-001",
          "name": "Novotel Da Nang Premier Han River",
          "shortDescription": "5-star hotel on the Han River",
          "hotelReference": {
            "chainCode": "AC",
            "chainName": "Accor",
            "brandCode": "NV",
            "brandName": "Novotel",
            "hotelCode": "NVT-DAD-001",
            "hotelCityCode": "DAD",
            "hotelCodeContext": "SUN",
            "ttiCode": null
          },
          "starRating": 5,
          "guestRating": { "score": 8.7, "scale": 10, "reviewCount": 1248, "source": "TripAdvisor" },
          "address": {
            "line1": "36 Bach Dang Street",
            "line2": null,
            "countryCode": "VN",
            "countryName": "Vietnam",
            "provinceCode": "DAD",
            "provinceName": "Da Nang",
            "cityCode": "DAD",
            "cityName": "Da Nang",
            "postalCode": "550000"
          },
          "geoCode": { "latitude": 16.0678, "longitude": 108.2208, "distanceFromCenterKm": 0.4 },
          "logoUrl": "https://media.sunplatform.example/hotels/nvt-dad-001/logo.png",
          "checkInTime": "14:00:00",
          "checkOutTime": "12:00:00",
          "phone": "+84 236 3929 999",
          "currency": "VND",
          "timezone": "Asia/Ho_Chi_Minh"
        },
        "roomTypes": [
          {
            "roomType": {
              "id": "rt-0001",
              "code": "SCV",
              "name": "Superior City View",
              "description": "32 sqm · King bed · city view · non-smoking",
              "maxOccupancy": { "adults": 2, "children": 1, "total": 3 },
              "bedConfiguration": [
                { "type": "KING", "quantity": 1 }
              ],
              "sizeSqm": 32,
              "viewType": "CITY",
              "smokingPolicy": "NON_SMOKING",
              "amenities": ["AC", "WIFI", "MINIBAR", "SAFE"]
            },
            "ratePlan": {
              "id": "rp-0001",
              "code": "BAR",
              "name": "Best Available Rate",
              "description": "Flexible rate, free cancellation up to 24h before check-in",
              "ratePlanType": "STANDARD",
              "isRefundable": true,
              "paymentMode": "PREPAID",
              "guaranteeType": "CREDIT_CARD"
            },
            "boardBasis": { "code": "BB", "name": "Bed & Breakfast" },
            "pricing": {
              "basePrice":     { "amount": 1350000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.350.000 ₫" },
              "taxesAndFees":  { "amount":  150000, "currency": "VND", "minorUnits": 0, "displayAmount": "150.000 ₫",
                "breakdown": [
                  { "code": "VAT",            "name": "Value Added Tax",         "amount": { "amount":  82500, "currency": "VND", "minorUnits": 0 }, "percent": 10, "includedInRate": true },
                  { "code": "SERVICE_CHARGE", "name": "Service Charge",          "amount": { "amount":  67500, "currency": "VND", "minorUnits": 0 }, "percent":  5, "includedInRate": true }
                ]
              },
              "totalPrice":    { "amount": 1500000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.500.000 ₫" },
              "pricePerNight": { "amount":  750000, "currency": "VND", "minorUnits": 0, "displayAmount": "750.000 ₫" },
              "commissionPercent": 12.5,
              "currencyExchange": { "fromCurrency": "USD", "toCurrency": "VND", "rate": 24700, "lockedAt": "2026-05-29T08:00:00Z" }
            },
            "availability": {
              "status": "AVAILABLE",
              "remainingCount": 3,
              "isLastRoom": false,
              "minStayNights": 1,
              "maxStayNights": 30
            },
            "cancellationPolicy": {
              "type": "FREE_CANCELLATION",
              "freeCancellationDeadline": "2026-06-30T23:59:59+07:00",
              "penalties": []
            },
            "mealPlan": { "code": "BB", "description": "Bed & Breakfast", "mealsIncluded": ["BREAKFAST"] },
            "promotions": [
              { "code": "EARLYBIRD", "name": "Early Bird 30%", "discountPercent": 30, "applied": false }
            ],
            "guaranteeRequirement": {
              "type": "CREDIT_CARD",
              "creditCardAcceptedTypes": ["VISA", "MASTER", "AMEX", "JCB"]
            },
            "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJvZmZlcklkIjoiYTFiMmMzZDQifQ.sig",
            "offerExpiresAt": "2026-05-29T09:30:00Z"
          }
        ],
        "media": [
          { "url": "https://media.sunplatform.example/hotels/nvt-dad-001/exterior-01.jpg", "type": "EXTERIOR", "caption": "Hotel exterior", "width": 1920, "height": 1080 },
          { "url": "https://media.sunplatform.example/hotels/nvt-dad-001/lobby-01.jpg",    "type": "LOBBY",    "caption": "Main lobby",     "width": 1920, "height": 1080 }
        ],
        "lowestPrice":   { "amount": 1500000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.500.000 ₫" },
        "savingPercent": 15,
        "rbds":          ["BAR", "CORP"]
      }
    ],
    "totalCount": 123,
    "facets": {
      "starRatings": [{ "value": 3, "count": 25 }, { "value": 4, "count": 60 }, { "value": 5, "count": 38 }],
      "amenities":   [{ "code": "POOL", "count": 80 }, { "code": "WIFI", "count": 123 }],
      "chainCodes":  [{ "code": "AC", "name": "Accor", "count": 12 }, { "code": "HL", "name": "Hilton", "count": 6 }],
      "priceRanges": [
        { "min": 0,        "max":  500000, "count": 18 },
        { "min": 500000,   "max": 1500000, "count": 64 },
        { "min": 1500000,  "max": 5000000, "count": 41 }
      ]
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
    "timestamp": "2026-05-29T08:04:33.793Z",
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 123,
      "totalPages": 7,
      "hasNext": true,
      "hasPrevious": false,
      "nextCursor": "eyJwYWdlIjoyfQ==",
      "prevCursor": null
    },
    "sort":   { "sortBy": "price", "sortOrder": "asc" },
    "filter": { "appliedFilters": { "destination.airportCode": "DAD", "filters.starRatings": [4, 5] } },
    "searchSession": {
      "sessionId": "sess_4bf92f3577b3",
      "expiresAt": "2026-05-29T08:34:33.793Z",
      "ttlSeconds": 1800
    }
  },
  "links": {
    "self":     "/api/v2/hotels/availability?page=1&pageSize=20",
    "first":    "/api/v2/hotels/availability?page=1&pageSize=20",
    "previous": null,
    "next":     "/api/v2/hotels/availability?page=2&pageSize=20",
    "last":     "/api/v2/hotels/availability?page=7&pageSize=20"
  }
}
```

#### Response fields — `data.hotels[].hotel.hotelReference`

This block is a direct mapping of OpenTravel's [`HotelReferenceGroup`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) attribute group. Partners already integrated with Amadeus, Sabre, or Travelport will recognize the same names.

| Field             | Type           | Source standard                                                                                                                |
|-------------------|----------------|--------------------------------------------------------------------------------------------------------------------------------|
| `chainCode`       | string (1–8)   | OpenTravel [`ChainCode`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) — e.g. `AC` (Accor), `HL` (Hilton), `MR` (Marriott). Amadeus also returns this in `hotel.chainCode`. |
| `chainName`       | string (1–64)  | OpenTravel [`ChainName`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) — e.g. `Accor`, `Hilton`     |
| `brandCode`       | string (1–8)   | OpenTravel [`BrandCode`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) — e.g. `NV` (Novotel), `HP` (Hampton Inn) |
| `brandName`       | string (1–64)  | OpenTravel [`BrandName`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) — e.g. `Novotel`, `Courtyard`|
| `hotelCode`       | string (1–16)  | OpenTravel [`HotelCode`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) — code uniquely identifying the property |
| `hotelCityCode`   | string (1–8)   | OpenTravel [`HotelCityCode`](http://documentation.jet-messaging.com/OpenTravel/OTA/V2014A/Hotel/1_5/html/5c654767-bd12-39d3-fd66-94f3c665799f.htm) — IATA city code (e.g. `DAD`) |
| `hotelCodeContext`| string (1–32)  | OpenTravel `HotelCodeContext` — source of the codes (`SUN`, `SABRE`, `AMADEUS`, `WORLDSPAN`)                                  |
| `ttiCode`         | string         | OpenTravel `TTIcode` — Travel Technology Initiative unique property identifier (nullable)                                     |

#### Response fields — `data.hotels[].hotel`

| Field                    | Type           | Source standard                                                                |
|--------------------------|----------------|--------------------------------------------------------------------------------|
| `id`                     | uuid           | Sun `HotelDto.Id`                                                              |
| `code`                   | string         | Sun `HotelDto.Code`                                                            |
| `name`                   | string         | OpenTravel `HotelName`                                                         |
| `guestRating.{score,scale,reviewCount,source}` | object | Sun extension. `source` ∈ `{TripAdvisor, Google, Internal}`             |
| `address`                | object         | OpenTravel `Address` + ISO 3166-1 country, IATA city                           |
| `geoCode.latitude/longitude` | number    | OpenTravel `Position/@Latitude` `@Longitude` (WGS-84)                          |
| `geoCode.distanceFromCenterKm` | number  | Sun extension                                                                  |
| `checkInTime` / `checkOutTime` | time (HH:MM:SS) | OpenTravel `CheckInTime` / `CheckOutTime`                                |
| `currency`               | string         | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) (hotel base currency) |
| `timezone`               | string         | IANA Time Zone Database (e.g. `Asia/Ho_Chi_Minh`)                              |

#### Response fields — `data.hotels[].roomTypes[]`

| Field                                  | Source standard                                                              |
|----------------------------------------|------------------------------------------------------------------------------|
| `roomType.id`                          | Sun `RoomTypeDto.Id`                                                         |
| `roomType.code`                        | OpenTravel `RoomTypeCode`                                                    |
| `roomType.maxOccupancy.{adults,children,total}` | OpenTravel `Occupancy/@MaxOccupancy`                                |
| `roomType.bedConfiguration[].type`     | OpenTravel `BedTypeCode` ∈ `{KING, QUEEN, TWIN, DOUBLE, SOFA, BUNK}` (HTNG aligned) |
| `roomType.viewType`                    | OpenTravel `RoomViewType` ∈ `{CITY, OCEAN, GARDEN, MOUNTAIN, POOL, COURTYARD}` |
| `roomType.smokingPolicy`               | OpenTravel `SmokingIndicator` ∈ `{SMOKING, NON_SMOKING, NO_PREFERENCE}`      |
| `ratePlan.id` / `code`                 | OpenTravel `RatePlan/@RatePlanCode`                                          |
| `ratePlan.ratePlanType`                | OpenTravel `RatePlanType` — `STANDARD` \| `PROMOTIONAL` \| `CORPORATE` \| `PACKAGE` \| `LOYALTY` |
| `ratePlan.paymentMode`                 | OpenTravel `PaymentMode` — `PREPAID` \| `PAY_AT_HOTEL`                       |
| `ratePlan.guaranteeType`               | OpenTravel `GuaranteeType` — `CREDIT_CARD` \| `DEPOSIT` \| `NO_GUARANTEE`    |
| `boardBasis.code`                      | OpenTravel `MealPlanCodes` ∈ `{RO, BB, HB, FB, AI}` ([Agoda board codes](https://developer.agoda.com/demand/docs/json-search-api)) |
| `pricing.basePrice`                    | OpenTravel `Base/@AmountBeforeTax`                                           |
| `pricing.taxesAndFees`                 | OpenTravel `TaxBreakdown` + `FeeBreakdown` with itemized `breakdown[]`        |
| `pricing.taxesAndFees.breakdown[].includedInRate` | OpenTravel `Tax/@TaxableFlag`                                     |
| `pricing.totalPrice`                   | OpenTravel `Total/@AmountAfterTax`                                           |
| `pricing.commissionPercent`            | OpenTravel `Commission/@Percent`                                             |
| `pricing.currencyExchange`             | OpenTravel `CurrencyExchange` (when rate is converted at quote time)         |
| `availability.status`                  | OpenTravel `AvailabilityStatus` ∈ `{AVAILABLE, LIMITED, ON_REQUEST, SOLD_OUT}` |
| `availability.remainingCount`          | OpenTravel `NumberOfUnits`                                                   |
| `availability.minStayNights` / `maxStayNights` | OpenTravel `LengthOfStayRestriction`                                 |
| `cancellationPolicy.type`              | OpenTravel `CancelPenalty` → `{FREE_CANCELLATION, NON_REFUNDABLE, PARTIAL_REFUND}` |
| `mealPlan.code`                        | OpenTravel `MealPlan` ∈ `{RO, BB, HB, FB, AI}`                               |
| `mealPlan.mealsIncluded`               | Sun convenience — `["BREAKFAST", "LUNCH", "DINNER"]`                         |
| `promotions[]`                         | OpenTravel `Promotion` (with `applied: bool` Sun flag)                       |
| `guaranteeRequirement.creditCardAcceptedTypes` | OpenTravel `AcceptedPayments/AcceptedPayment/CreditCard/CardCode` ∈ `{VISA, MASTER, AMEX, JCB, DISCOVER, DINERS}` |
| `offerToken` / `offerExpiresAt`        | **Sun extension** — opaque token (JWT) consumed by `confirm-price` and `book` |

#### Response fields — `data.facets`

Standards-compliant faceted-search result (Amadeus and Expedia Rapid expose similar facets):

| Field            | Source standard                                                                   |
|------------------|-----------------------------------------------------------------------------------|
| `starRatings[]`  | Per-star-rating count                                                             |
| `amenities[]`    | Per-amenity count (codes from [HTNG Amenity Code List](https://htng.org/))        |
| `chainCodes[]`   | Per-chain count (OpenTravel [`ChainCode`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html)) |
| `priceRanges[]`  | Histogram buckets — useful for price-filter sliders                               |

#### Response fields — `meta` and `links`

| Field                          | Source standard                                                                    |
|--------------------------------|------------------------------------------------------------------------------------|
| `meta.requestId`               | [RFC 4122 UUID](https://www.rfc-editor.org/rfc/rfc4122)                            |
| `meta.traceId`                 | [W3C Trace Context — trace-id (32 hex)](https://www.w3.org/TR/trace-context/)      |
| `meta.timestamp`               | [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)                 |
| `meta.pagination.*`            | [JSON:API §8 Pagination](https://jsonapi.org/format/#fetching-pagination)          |
| `meta.searchSession.sessionId` | **Required** for `confirm-price` and `book` — Agoda parallel: `searchId`           |
| `links.{self,first,previous,next,last}` | [JSON:API §7.1 Links](https://jsonapi.org/format/#document-top-level)     |

#### Money object (used everywhere)

| Field           | Source standard                                                                |
|-----------------|--------------------------------------------------------------------------------|
| `amount`        | Integer in minor units per [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html). VND = `1500000` for 1,500,000 ₫ |
| `currency`      | ISO 4217 3-letter code                                                         |
| `minorUnits`    | Decimal places per ISO 4217 (VND/KRW = 0, USD/EUR = 2, KWD = 3)                |
| `displayAmount` | Pre-formatted display string. **Do not parse**                                 |

### Errors

Errors follow [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457).

| HTTP | `code`                  | Trigger                                              | Agoda equivalent ([appendix](https://developer.agoda.com/demand/docs/appendix)) |
|------|-------------------------|------------------------------------------------------|------------------|
| 400  | `INVALID_DATE_RANGE`    | `checkout` ≤ `checkin`                               | 909-405          |
| 400  | `MISSING_CHILD_AGES`    | `children > 0` without `childAges`                   | 909-301          |
| 400  | `INVALID_AIRPORT_CODE`  | IATA code not recognised                             | 909-323          |
| 401  | `UNAUTHENTICATED`       | Missing or expired JWT                               | 909-102 / 909-108|
| 409  | `HOTEL_UNAVAILABLE`     | No properties match                                  | 502              |
| 429  | `RATE_LIMITED`          | Quota exceeded. Honour `Retry-After`                 | 429 (Agoda RTL)  |

---

## POST /hotels/confirm-price

Lock in a price quote. Returns a `quoteId` (TTL ~15 min) required by `book`.

> **Canonical message:** OpenTravel `OTA_HotelResRQ` with `ResStatus="Quote"`
> **REST exemplar:** [Amadeus Hotel Search v3 — Offer Pricing endpoint](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-search/api-reference)
> **Vendor parallel:** Agoda [Precheck API — `POST /json/precheck`](https://developer.agoda.com/demand/docs/json-book-api#precheck-api)

!!! warning "Roadmap — fields planned for v2.1"
    **Request — planned:** `promotionCode` · `loyaltyAccount`
    **Response — planned:** `pricing.appliedPromotion` · `pricing.loyaltyAccrual` · `paymentInstructions` · `previousTotalPrice` (when `priceChanged: true`)

### Request body

```json
{
  "sessionId": "sess_4bf92f3577b3",
  "offerToken": "eyJhbGciOiJSUzI1NiJ9.eyJvZmZlcklkIjoiYTFiMmMzZDQifQ.sig",
  "hotelId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "ratePlanId": "rp-0001",
  "roomTypeId": "rt-0001",
  "checkin": "2026-07-01",
  "checkout": "2026-07-03",
  "occupancy": {
    "adults": 2,
    "children": 1,
    "childAges": [7],
    "infants": 0,
    "rooms": 1
  },
  "promotionCode": "EARLYBIRD",
  "loyaltyAccount": {
    "programCode": "ALL",
    "membershipNumber": "AC1234567890"
  },
  "currency": "VND",
  "locale": "vi-VN"
}
```

| Field                            | Required | Source standard                                                              |
|----------------------------------|----------|------------------------------------------------------------------------------|
| `sessionId` / `offerToken`       | ✅       | From `meta.searchSession.sessionId` and `roomTypes[].offerToken`             |
| `hotelId` / `ratePlanId` / `roomTypeId` | ✅ | Echo from `availability` response                                           |
| `checkin` / `checkout` / `occupancy.*` | ✅ | Must match `availability` request                                            |
| `promotionCode`                  | optional | OpenTravel `Promotion/@PromotionCode`                                        |
| `loyaltyAccount.programCode`     | optional | OpenTravel `CustLoyalty/@ProgramID` — e.g. `ALL` (Accor Live Limitless), `HH` (Hilton Honors), `MR` (Marriott Bonvoy) |
| `loyaltyAccount.membershipNumber`| optional | OpenTravel `CustLoyalty/@MembershipID`                                       |

### Response — `200 OK`

```json
{
  "data": {
    "quoteId": "QUOTE-HTL-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
    "hotelId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "ratePlanId": "rp-0001",
    "roomTypeId": "rt-0001",
    "checkin": "2026-07-01",
    "checkout": "2026-07-03",
    "nights": 2,
    "pricing": {
      "basePrice":    { "amount": 1350000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.350.000 ₫" },
      "taxesAndFees": { "amount":  150000, "currency": "VND", "minorUnits": 0, "displayAmount": "150.000 ₫",
        "breakdown": [
          { "code": "VAT",            "name": "Value Added Tax", "amount": { "amount": 82500, "currency": "VND", "minorUnits": 0 }, "percent": 10, "includedInRate": true },
          { "code": "SERVICE_CHARGE", "name": "Service Charge",  "amount": { "amount": 67500, "currency": "VND", "minorUnits": 0 }, "percent":  5, "includedInRate": true }
        ]
      },
      "totalPrice":   { "amount": 1500000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.500.000 ₫" },
      "appliedPromotion": { "code": "EARLYBIRD", "name": "Early Bird 30%", "discountAmount": { "amount": 450000, "currency": "VND", "minorUnits": 0 } },
      "loyaltyAccrual": { "programCode": "ALL", "estimatedPoints": 1500 }
    },
    "cancellationPolicy": {
      "type": "FREE_CANCELLATION",
      "freeCancellationDeadline": "2026-06-30T23:59:59+07:00",
      "penalties": []
    },
    "paymentInstructions": {
      "mode": "PREPAID",
      "dueAt": "BOOK_TIME",
      "acceptedMethods": ["CARD", "BANK_TRANSFER"],
      "acceptedCardTypes": ["VISA", "MASTER", "AMEX", "JCB"],
      "depositAmount": null,
      "fullAmountAt": "ISSUE_TIME"
    },
    "priceChanged": false,
    "previousTotalPrice": null,
    "expiresAt": "2026-05-29T08:19:33.793Z",
    "ttlSeconds": 900
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "4fa85f64-5717-4562-b3fc-2c963f66afb1",
    "traceId":   "5cf92f3577b34da6a3ce929d0e0e1234",
    "timestamp": "2026-05-29T08:04:33.793Z"
  }
}
```

| Field                            | Source standard                                                                  |
|----------------------------------|----------------------------------------------------------------------------------|
| `quoteId`                        | OpenTravel `UniqueID[@Type=14]` — quote reference                                |
| `pricing.appliedPromotion`       | OpenTravel `Promotion` (subset)                                                  |
| `pricing.loyaltyAccrual.estimatedPoints` | OpenTravel `EarnedPoints/@Quantity` (estimated)                          |
| `paymentInstructions.mode`       | OpenTravel `PaymentMode` ∈ `{PREPAID, PAY_AT_HOTEL, DEPOSIT_PARTIAL}`            |
| `paymentInstructions.dueAt`      | Sun convention — `BOOK_TIME` \| `ISSUE_TIME` \| `CHECK_IN`                       |
| `paymentInstructions.acceptedMethods` | OpenTravel `AcceptedPayments/AcceptedPayment/@PaymentTransferTypeCode`      |
| `paymentInstructions.acceptedCardTypes` | OpenTravel `CardCode` (industry-standard 2-letter card brand codes)         |
| `priceChanged`                   | **Sun extension** — boolean shortcut for Agoda code 501 ([Agoda Precheck](https://developer.agoda.com/demand/docs/json-book-api#precheck-api)) |
| `previousTotalPrice`             | Money / null. Populated when `priceChanged = true`                               |
| `expiresAt` / `ttlSeconds`       | OpenTravel `QuoteID/@DateTime`                                                   |

### Errors

| HTTP | `code`                  | Agoda equivalent ([appendix](https://developer.agoda.com/demand/docs/appendix)) |
|------|-------------------------|------------------|
| 409  | `PRICE_CHANGED`         | 501              |
| 409  | `ROOM_UNAVAILABLE`      | 503              |
| 409  | `HOTEL_UNAVAILABLE`     | 502              |
| 410  | `QUOTE_EXPIRED`         | 504 / 912        |
| 410  | `SESSION_EXPIRED`       | 912              |

---

## POST /hotels/book

Create a booking in `ON_HOLD` status. **Requires `Idempotency-Key` header (UUID v4).**

> **Canonical message:** OpenTravel `OTA_HotelResRQ` with `ResStatus="Reserved"`
> **REST exemplar:** [Amadeus Hotel Booking v2 — `POST /v2/booking/hotel-orders`](https://developers.amadeus.com/self-service/category/hotels/api-doc/hotel-booking)
> **Vendor parallel:** Agoda [Book API — `POST /json/book`](https://developer.agoda.com/demand/docs/json-book-api)
> **Idempotency standard:** [IETF Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) — same as [Stripe Idempotent Requests](https://docs.stripe.com/api/idempotent_requests), [PayPal `PayPal-Request-Id`](https://developer.paypal.com/api/rest/reference/idempotency/)

!!! warning "Roadmap — fields planned for v2.1"
    **Request — planned:** `guests[].nationality` · `guests[].loyaltyAccount` · `contact.address` · `specialRequests[]` · `arrivalInfo` · `paymentSelection`
    **Response — planned:** `supplierConfirmationCode` · `hotel.chainCode` / `brandCode` / `hotelCode` · `stay.boardBasis` · `specialRequests[].status` · `pricing.commissionPercent` · `pricing.loyaltyAccrual`

### Headers

| Header              | Required | Notes                                                            |
|---------------------|----------|------------------------------------------------------------------|
| `Authorization`     | ✅       | `Bearer {jwt}`                                                   |
| `Content-Type`      | ✅       | `application/json`                                               |
| `Idempotency-Key`   | ✅       | UUID v4 ([RFC 4122](https://www.rfc-editor.org/rfc/rfc4122)). 48h replay window |
| `traceparent`       | optional | [W3C Trace Context](https://www.w3.org/TR/trace-context/)        |

### Request body

```json
{
  "quoteId": "QUOTE-HTL-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
  "guests": [
    {
      "firstName": "Anna",
      "lastName": "Nguyen",
      "title": "Ms",
      "nationality": "VN",
      "isPrimary": true,
      "loyaltyAccount": { "programCode": "ALL", "membershipNumber": "AC1234567890" }
    },
    {
      "firstName": "Minh",
      "lastName": "Nguyen",
      "title": "Mr",
      "nationality": "VN",
      "isPrimary": false
    }
  ],
  "contact": {
    "firstName": "Anna",
    "lastName": "Nguyen",
    "email": "anna.nguyen@example.com",
    "phone": "+84901234567",
    "country": "VN",
    "address": {
      "line1": "123 Le Loi Street",
      "city": "Ho Chi Minh City",
      "countryCode": "VN",
      "postalCode": "700000"
    }
  },
  "partnerOrderRef": "ABC-2026-001",
  "note": "Late check-in around 23:00",
  "specialRequests": [
    { "code": "NONSMOKING", "description": "Non-smoking room" },
    { "code": "HIGHFLOOR",  "description": "High floor preferred" },
    { "code": "EXTRABED",   "description": "Extra bed for child" }
  ],
  "arrivalInfo": {
    "estimatedArrivalTime": "23:00",
    "transportType": "FLIGHT",
    "transportNumber": "VN215"
  },
  "saleContext": {
    "agentRefId": "AGT-VN-0042",
    "agentName": "VN Travel Agency",
    "channel": "WEB",
    "saler": "anna.staff"
  },
  "paymentSelection": {
    "method": "CARD",
    "cardToken": "tok_xxxxxxxxxxxx"
  }
}
```

| Field                                | Required | Source standard                                                              |
|--------------------------------------|----------|------------------------------------------------------------------------------|
| `quoteId`                            | ✅       | From `confirm-price` response                                                |
| `guests[]`                           | ✅       | OpenTravel `ResGuest/Profile/Customer/PersonName` (one per room minimum)     |
| `guests[].title`                     | optional | OpenTravel `PersonName/NamePrefix` ∈ `{Mr, Mrs, Ms, Miss, Dr}`               |
| `guests[].nationality`               | optional | [ISO 3166-1 alpha-2](https://www.iso.org/iso-3166-country-codes.html)        |
| `guests[].isPrimary`                 | optional | OpenTravel `ResGuest/@PrimaryIndicator`                                      |
| `guests[].loyaltyAccount`            | optional | OpenTravel `CustLoyalty`                                                     |
| `contact.email`                      | ✅       | OpenTravel `Contact/Email`                                                   |
| `contact.phone`                      | ✅       | OpenTravel `Contact/Telephone` ([ITU-T E.164](https://www.itu.int/rec/T-REC-E.164/) format `+CCNNNNNNNN`) |
| `contact.country`                    | optional | [ISO 3166-1 alpha-2](https://www.iso.org/iso-3166-country-codes.html)        |
| `contact.address`                    | optional | OpenTravel `Address`                                                         |
| `partnerOrderRef`                    | optional | OpenTravel `BookingReferenceID[@Type=4]` — equivalent to [Agoda `tag` field](https://developer.agoda.com/demand/docs/json-book-api) |
| `specialRequests[]`                  | optional | OpenTravel `SpecialRequests/SpecialRequest/@CodeContext` — common codes: `NONSMOKING`, `HIGHFLOOR`, `EXTRABED`, `ROLLAWAY`, `CRIB`, `LATEARRIVAL` |
| `arrivalInfo.estimatedArrivalTime`   | optional | OpenTravel `Reservation/ResGlobalInfo/TimeSpan/@StartArrivalTime` (HH:MM)    |
| `arrivalInfo.transportType`          | optional | OpenTravel `TransportInfo/@Type` ∈ `{FLIGHT, TRAIN, BUS, CAR}`               |
| `arrivalInfo.transportNumber`        | optional | OpenTravel `TransportInfo/@TransportNumber`                                  |
| `saleContext`                        | optional | Sun `PartnerSaleContextRequest`                                              |
| `paymentSelection.method`            | optional | `CARD` \| `BANK_TRANSFER` \| `WALLET` \| `INVOICE` (per partner config)      |
| `paymentSelection.cardToken`         | optional | Tokenized card reference (PCI-scope reduction)                               |

### Response — `201 Created`

```json
{
  "data": {
    "id": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-2607-000123",
    "supplierConfirmationCode": "NVT-RES-987654",
    "partnerOrderRef": "ABC-2026-001",
    "status": "ON_HOLD",
    "productType": "HOTEL",
    "hotel": {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "Novotel Da Nang Premier Han River",
      "chainCode": "AC",
      "brandCode": "NV",
      "hotelCode": "NVT-DAD-001",
      "starRating": 5
    },
    "stay": {
      "checkin":     "2026-07-01",
      "checkout":    "2026-07-03",
      "nights":      2,
      "rooms":       1,
      "roomTypeName":"Superior City View",
      "ratePlanName":"Best Available Rate",
      "boardBasis":  { "code": "BB", "name": "Bed & Breakfast" }
    },
    "guests": [
      { "firstName": "Anna", "lastName": "Nguyen", "title": "Ms", "nationality": "VN", "isPrimary": true },
      { "firstName": "Minh", "lastName": "Nguyen", "title": "Mr", "nationality": "VN", "isPrimary": false }
    ],
    "contact": {
      "firstName": "Anna",
      "lastName": "Nguyen",
      "email": "anna.nguyen@example.com",
      "phone": "+84901234567",
      "country": "VN"
    },
    "specialRequests": [
      { "code": "NONSMOKING", "description": "Non-smoking room", "status": "REQUESTED" },
      { "code": "HIGHFLOOR",  "description": "High floor preferred", "status": "REQUESTED" }
    ],
    "pricing": {
      "subTotal":     { "amount": 1350000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.350.000 ₫" },
      "taxesAndFees": { "amount":  150000, "currency": "VND", "minorUnits": 0, "displayAmount": "150.000 ₫" },
      "totalPayment": { "amount": 1500000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.500.000 ₫" },
      "commissionPercent": 12.5,
      "loyaltyAccrual": { "programCode": "ALL", "estimatedPoints": 1500 }
    },
    "cancellationPolicy": {
      "type": "FREE_CANCELLATION",
      "freeCancellationDeadline": "2026-06-30T23:59:59+07:00",
      "penalties": []
    },
    "expireAt":   "2026-05-29T08:34:33.793Z",
    "ttlSeconds": 1800,
    "note": "Late check-in around 23:00",
    "saleContext": {
      "agentRefId": "AGT-VN-0042",
      "agentName": "VN Travel Agency",
      "channel": "WEB",
      "saler": "anna.staff"
    },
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
    "requestId": "5fa85f64-5717-4562-b3fc-2c963f66afb2",
    "traceId":   "6df92f3577b34da6a3ce929d0e0e5678",
    "timestamp": "2026-05-29T08:04:33.793Z"
  },
  "links": {
    "self":          "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "cancelPreview": "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55/cancel-preview",
    "cancel":        "/api/v2/hotels/cancel",
    "confirm":       "/api/v2/hotels/confirm"
  }
}
```

| Field                              | Source standard                                                            |
|------------------------------------|----------------------------------------------------------------------------|
| `id`                               | OpenTravel `UniqueID[@Type=14]/@ID`                                        |
| `bookingCode`                      | OpenTravel `HotelReservationID[@HotelReservationIDType=14]` — partner-facing |
| `supplierConfirmationCode`         | OpenTravel `HotelReservationID[@HotelReservationIDType=15]` — supplier-facing PMS code |
| `partnerOrderRef`                  | OpenTravel `BookingReferenceID[@Type=4]`                                   |
| `status`                           | OpenTravel `ResStatus` → Sun: `ON_HOLD` \| `CONFIRMED` \| `CANCELLED`      |
| `hotel.chainCode` / `brandCode` / `hotelCode` | OpenTravel [`HotelReferenceGroup`](https://schemas.liquid-technologies.com/OpenTravel/2008B/hotelreferencegroup.html) |
| `specialRequests[].status`         | OpenTravel `SpecialRequests/SpecialRequest/@RequestedAcknowledgement` ∈ `{REQUESTED, ACKNOWLEDGED, FULFILLED, DENIED}` |
| `pricing.commissionPercent`        | OpenTravel `Commission/@Percent`                                           |
| `pricing.loyaltyAccrual.estimatedPoints` | OpenTravel `EarnedPoints/@Quantity`                                  |
| `expireAt` / `ttlSeconds`          | OpenTravel `RoomStay/@ExpireDateTime` (typically 30 min for `ON_HOLD`)     |
| `audit.*`                          | Sun `AuditMeta` (createdAt, createdBy, updatedAt, updatedBy, version)      |

Response headers: `Location: /api/v2/bookings/{id}` ([RFC 9110 §10.2.2](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.2)), `ETag: "v1"` ([RFC 9110 §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3)).

### Errors

| HTTP | `code`                       | Agoda equivalent ([appendix](https://developer.agoda.com/demand/docs/appendix)) |
|------|------------------------------|------------------|
| 400  | `VALIDATION_ERROR`           | 909-301..436     |
| 409  | `IDEMPOTENCY_KEY_CONFLICT`   | (Stripe parallel: same `Idempotency-Key` semantics) |
| 409  | `PRICE_CHANGED`              | 501 / 940        |
| 409  | `ROOM_UNAVAILABLE`           | 503              |
| 410  | `QUOTE_EXPIRED`              | 912              |

---

## POST /hotels/confirm

Confirm an `ON_HOLD` booking (→ `CONFIRMED`). **Requires `Idempotency-Key`.**

> **Canonical message:** OpenTravel `OTA_HotelResRQ` with `ResStatus="Commit"`
> **Vendor parallel:** Agoda book → BookingDetail polling pattern ([best practices](https://developer.agoda.com/demand/docs/best-practices-certification-process))

!!! warning "Roadmap — fields planned for v2.1"
    **Request — planned:** `paymentConfirmation` block
    **Response — planned:** `supplierConfirmationCode` · `voucherDistribution`

### Request body

```json
{
  "bookingId": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
  "paymentConfirmation": {
    "method": "CARD",
    "cardToken": "tok_xxxxxxxxxxxx",
    "transactionId": "txn_8a7b6c5d4e3f"
  }
}
```

### Response — `200 OK`

```json
{
  "data": {
    "id": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-2607-000123",
    "supplierConfirmationCode": "NVT-RES-987654",
    "partnerOrderRef": "ABC-2026-001",
    "status": "CONFIRMED",
    "paymentStatus": "PAID",
    "confirmedAt": "2026-05-29T08:05:00.000Z",
    "voucherDistribution": {
      "vouchersAvailable": true,
      "deliveryChannels": ["EMAIL", "API"],
      "emailDispatchedTo": "anna.nguyen@example.com",
      "emailDispatchedAt": "2026-05-29T08:05:02.000Z"
    },
    "audit": {
      "createdAt": "2026-05-29T08:04:33.793Z",
      "createdBy": "ota-partner-abc",
      "updatedAt": "2026-05-29T08:05:00.000Z",
      "updatedBy": "ota-partner-abc",
      "version": 2
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "6fa85f64-5717-4562-b3fc-2c963f66afb3",
    "traceId":   "7ef92f3577b34da6a3ce929d0e0e9012",
    "timestamp": "2026-05-29T08:05:00.000Z"
  },
  "links": {
    "self":     "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "vouchers": "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55/vouchers"
  }
}
```

| Field                            | Source standard                                                              |
|----------------------------------|------------------------------------------------------------------------------|
| `status`                         | OpenTravel `ResStatus="Confirmed"`                                           |
| `paymentStatus`                  | OpenTravel `PaymentDetail/@Status` ∈ `{PENDING, PAID, PARTIALLY_PAID, REFUNDED, PARTIALLY_REFUNDED, FAILED}` |
| `voucherDistribution.deliveryChannels` | OpenTravel `DocDistribution/@DistributionType` ∈ `{EMAIL, FAX, API, PRINT}` |

### Errors

| HTTP | `code`                       |
|------|------------------------------|
| 409  | `BOOKING_STATE_CONFLICT`     |
| 410  | `BOOKING_EXPIRED`            |

---

## POST /hotels/cancel

Cancel a booking. Always call `GET /bookings/{id}/cancel-preview` first to display fees to the end-user.

> **Canonical message:** OpenTravel `OTA_CancelRQ`
> **Vendor parallel:** Agoda [two-step cancellation — `cancel` (preview) → `confirmcancel`](https://developer.agoda.com/demand/docs/cancel-bookings)
> **Cancellation reason codes:** Agoda [reason 1–7 list](https://developer.agoda.com/demand/docs/cancel-bookings) · Sun [`/master-data/bookings/cancellation-reasons`](master-data.md#get-master-databookingscancellation-reasons)

!!! warning "Roadmap — fields planned for v2.1"
    **Request — planned:** `refundDestination`
    **Response — planned:** `supplierConfirmationCode` · `supplierCancellationCode` · `refundDestination` · `refundExpectedAt`

### Request body

```json
{
  "bookingIds": ["7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55"],
  "reasonCode": "CUST_CHANGE_PLAN",
  "reason": "Guest changed travel plan",
  "refundDestination": {
    "method": "ORIGINAL_PAYMENT_METHOD"
  }
}
```

| Field                              | Required | Source standard                                                          |
|------------------------------------|----------|--------------------------------------------------------------------------|
| `bookingIds`                       | ✅       | OpenTravel `UniqueID[@Type=14]` collection                               |
| `reasonCode`                       | optional | OpenTravel `Reason/@Code` — from [`/master-data/bookings/cancellation-reasons`](master-data.md#get-master-databookingscancellation-reasons) (mirrors Agoda's reason enum) |
| `reason`                           | optional | OpenTravel `Reason` text                                                 |
| `refundDestination.method`         | optional | `ORIGINAL_PAYMENT_METHOD` (default) \| `STORE_CREDIT` \| `BANK_TRANSFER` |

### Response — `200 OK`

```json
{
  "data": {
    "results": [
      {
        "id": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
        "bookingCode": "SGR-2607-000123",
        "supplierConfirmationCode": "NVT-RES-987654",
        "status": "CANCELLED",
        "cancelFee":         { "amount":       0, "currency": "VND", "minorUnits": 0, "displayAmount": "0 ₫" },
        "refundAmount":      { "amount": 1500000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.500.000 ₫" },
        "refundDestination": { "method": "ORIGINAL_PAYMENT_METHOD", "details": "Visa **** 1234" },
        "refundExpectedAt":  "2026-06-05T00:00:00Z",
        "cancelledAt":       "2026-05-29T08:06:00.000Z",
        "reasonCode":        "CUST_CHANGE_PLAN",
        "reason":            "Guest changed travel plan",
        "supplierCancellationCode": "NVT-CXL-456789",
        "audit": {
          "createdAt": "2026-05-29T08:04:33.793Z",
          "updatedAt": "2026-05-29T08:06:00.000Z",
          "updatedBy": "ota-partner-abc",
          "version":   3
        }
      }
    ],
    "summary": {
      "totalRequested": 1,
      "totalCancelled": 1,
      "totalFailed":    0
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "7fa85f64-5717-4562-b3fc-2c963f66afb4",
    "traceId":   "8ff92f3577b34da6a3ce929d0e0e3456",
    "timestamp": "2026-05-29T08:06:00.000Z"
  }
}
```

| Field                              | Source standard                                                                  |
|------------------------------------|----------------------------------------------------------------------------------|
| `results[].cancelFee`              | OpenTravel `CancelPenalty/Amount`                                                |
| `results[].refundAmount`           | OpenTravel `CancelInfoRS/RefundAmount`                                           |
| `results[].refundDestination`      | OpenTravel `PaymentDetail/PaymentCard` masked                                    |
| `results[].refundExpectedAt`       | Sun estimate (based on payment-method settlement window)                         |
| `results[].supplierCancellationCode`| OpenTravel `CancelInfoRS/UniqueID[@Type=15]` (supplier-side reference)          |

### Errors

| HTTP | `code`                       | Agoda equivalent  |
|------|------------------------------|-------------------|
| 409  | `CANCEL_NOT_ALLOWED`         | 914               |
| 409  | `BOOKING_STATE_CONFLICT`     | 909-704           |

---

## GET endpoints (catalogue)

All cached with `Cache-Control: private, max-age=60` per [RFC 9111 §5.2.2.10](https://www.rfc-editor.org/rfc/rfc9111#section-5.2.2.10).

### GET /hotels/{id}

> **Canonical message:** OpenTravel [`OTA_HotelDescriptiveInfoRS`](http://www.opentravelcommunityforum.com/OpenTravelMUG/OTA_HotelDescriptiveInfoRS.html)

#### Response — `200 OK`

```json
{
  "data": {
    "info": {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "code": "NVT-DAD-001",
      "name": "Novotel Da Nang Premier Han River",
      "hotelReference": {
        "chainCode": "AC", "chainName": "Accor",
        "brandCode": "NV", "brandName": "Novotel",
        "hotelCode": "NVT-DAD-001", "hotelCityCode": "DAD",
        "hotelCodeContext": "SUN", "ttiCode": null
      },
      "description": "Full marketing description ...",
      "shortDescription": "5-star hotel on the Han River",
      "address": "36 Bach Dang Street, Da Nang, Vietnam",
      "starRating": 5,
      "guestRating": { "score": 8.7, "scale": 10, "reviewCount": 1248, "source": "TripAdvisor" },
      "status": 1,
      "statusName": "ACTIVE",
      "region": "Central Vietnam",
      "phone": "+84 236 3929 999",
      "hotline": "+84 1900 1234",
      "logoUrl": "https://media.sunplatform.example/hotels/nvt-dad-001/logo.png",
      "tripAdvisorUrl": "https://www.tripadvisor.com/Hotel_Review-...",
      "checkInDescription": "From 14:00",
      "checkOutDescription": "By 12:00",
      "termsAndConditions": "Standard terms...",
      "bookingEmail": "reservations@novotel-danang.example",
      "directionNote": "10 minutes from airport",
      "currency": "VND",
      "timezone": "Asia/Ho_Chi_Minh",
      "checkInTime": "14:00:00",
      "checkOutTime": "12:00:00",
      "childPolicy": "Children under 12 stay free",
      "extraBedPolicy": "Extra bed available for VND 500.000/night",
      "breakfastPolicy": "Breakfast included for adults",
      "petPolicy": "Pets not allowed",
      "bankInfo": {
        "beneficiary": "Novotel Da Nang JSC",
        "accountNumber": "0123456789",
        "bankName": "Vietcombank",
        "bankAddress": "Da Nang",
        "swiftCode": "BFTVVNVX",
        "taxNumber": "0400123456"
      },
      "contact": {
        "generalDirectorName":  "Mr Nguyen Van A",
        "generalDirectorEmail": "gm@novotel-danang.example",
        "generalDirectorPhone": "+84 236 3929 990"
      },
      "amenities": [
        { "id": "am-001", "code": "POOL", "name": "Swimming Pool", "category": "RECREATION", "displayOrder": 1 },
        { "id": "am-002", "code": "WIFI", "name": "Free WiFi",     "category": "INTERNET",   "displayOrder": 2 }
      ],
      "mediaFiles": [
        {
          "id": "med-001",
          "mediaType": "IMAGE",
          "fileName": "exterior-01.jpg",
          "fileUrl": "https://media.sunplatform.example/hotels/nvt-dad-001/exterior-01.jpg",
          "title": "Hotel exterior",
          "description": "View from Han River",
          "fileSize": 248320,
          "mimeType": "image/jpeg",
          "displayOrder": 1,
          "isMain": true,
          "width": 1920,
          "height": 1080
        }
      ],
      "paymentMethods": [
        { "id": "pm-001", "paymentType": "CARD", "name": "Credit/Debit Card", "description": "Visa, MasterCard, JCB", "isActive": true, "processorName": "Stripe", "displayOrder": 1 }
      ],
      "tags": ["luxury", "river-view", "business"],
      "locations": [
        { "id": "hl-001", "hotelId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "locationId": "loc-dad", "locationName": "Da Nang City Center" }
      ],
      "locationCount": 1,
      "createdAt": "2024-01-15T08:00:00Z",
      "createdBy": "admin",
      "updatedAt": "2026-05-01T08:00:00Z",
      "updatedBy": "admin"
    },
    "roomTypes":     [ /* RoomTypeDto[] — full schema as in GET /hotels/{id}/rooms */ ],
    "ratePlans":     [ /* RatePlanDto[] — full schema as in GET /hotels/{id}/rate-plans */ ],
    "cancelPolicies":[ /* CancellationPolicyDto[] — full schema as in GET /hotels/{id}/cancellation-policies */ ]
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "8fa85f64-5717-4562-b3fc-2c963f66afb5",
    "traceId":   "9gf92f3577b34da6a3ce929d0e0e7890",
    "timestamp": "2026-05-29T08:07:00.000Z"
  }
}
```

Every field in `data.info` traces to OpenTravel [`HotelDescriptiveContent`](http://www.opentravelcommunityforum.com/OpenTravelMUG/OTA_HotelDescriptiveInfoRS.html).

### GET /hotels/{id}/rooms

> **Standard:** OpenTravel `HotelDescriptiveContent/GuestRoom`.

#### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "rt-0001",
        "code": "SCV",
        "name": "Superior City View",
        "description": "32 sqm · King bed · city view · non-smoking",
        "maxOccupancy": { "adults": 2, "children": 1, "total": 3 },
        "bedConfiguration": [{ "type": "KING", "quantity": 1 }],
        "sizeSqm": 32,
        "viewType": "CITY",
        "smokingPolicy": "NON_SMOKING",
        "media": ["https://media.sunplatform.example/hotels/nvt-dad-001/room-scv-01.jpg"],
        "amenities": ["AC", "WIFI", "MINIBAR", "SAFE"],
        "status": "ACTIVE"
      }
    ]
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

### GET /hotels/{id}/rate-plans

> **Standard:** OpenTravel `HotelRatePlan`.

```json
{
  "data": {
    "items": [
      {
        "id": "rp-0001",
        "code": "BAR",
        "name": "Best Available Rate",
        "description": "Flexible rate, free cancellation up to 24h before check-in",
        "ratePlanType": "STANDARD",
        "paymentMode": "PREPAID",
        "guaranteeType": "CREDIT_CARD",
        "kind": "STANDARD",
        "status": "ACTIVE",
        "isRefundable": true,
        "validFrom": "2026-01-01",
        "validTo":   "2026-12-31"
      }
    ]
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

### GET /hotels/{id}/cancellation-policies

> **Standard:** OpenTravel `CancelPenalty` collection.

```json
{
  "data": {
    "items": [
      {
        "id": "cp-001",
        "name": "Standard Flex Policy",
        "type": "FREE_CANCELLATION",
        "freeCancellationDeadlineHours": 24,
        "penalties": [
          {
            "fromHoursBefore": 24,
            "toHoursBefore":    0,
            "feePercent":     100,
            "feeAmount":      null,
            "description": "100% fee within 24h of check-in"
          }
        ]
      }
    ]
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```
