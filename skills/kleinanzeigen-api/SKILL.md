---
name: kleinanzeigen-api
description: Kleinanzeigen API for Kleinanzeigen (kleinanzeigen.de, Germany's classifieds marketplace, formerly eBay Kleinanzeigen; Germany only, EUR, values in German as Kleinanzeigen gives them) - ads for goods, cars, homes and jobs with the price as shown on Kleinanzeigen and its price type (VB negotiable, fixed, Zu verschenken given away), the seller's own earlier price as shown, postcode and town, the distance from the chosen place, the date shown, the top-ad, shipping-possible and Direkt kaufen flags, attributes, photos and the seller type (on 2026-12-17 the search "fahrrad" within 10 km of Berlin, newest first, stated 21,106 results, its first page holding 27 ads with 2 top ads, the newest a bicycle helmet at 20 EUR in Wedding, 4 km away, from a private seller; a new Winora Sinus R5 e-bike read 3,199 EUR fixed from a business in Schleswig-Holstein, shipping possible). Search by words, a category or both, around a place with a radius of 5 to 200 km, with offered or wanted ads (Gesuche), private or commercial sellers, shipping or pickup, Direkt kaufen and a price band, in Kleinanzeigen's sorts (relevance, newest, price low or high), about 25 ads a page up to page 50; one ad in full by id or link with condition, every attribute of its detail list, the ticked features, the category path, the place down to the state, the description and the shipping line as shown; Kleinanzeigen's category list with ids and ad counts; and the place ids Kleinanzeigen suggests for a town, district or postcode. 4 endpoints, 1 credit each; usually 15 to 25 s, allow 90 s. Private sellers' names are never returned (a user id and seller type only), and phone numbers, emails and IBANs written into ads are replaced. No seller inventory lists, shop pages, saved searches, messages, view counts, a sold or reserved state, facet counts, distance sort or other countries.
version: 1.0.0
tags: kleinanzeigen, kleinanzeigen-api, kleinanzeigen-de, kleinanzeigen-search, kleinanzeigen-ads, kleinanzeigen-anzeigen, kleinanzeigen-listings, kleinanzeigen-prices, kleinanzeigen-categories, kleinanzeigen-locations, kleinanzeigen-gesuche, kleinanzeigen-direkt-kaufen, anzeigen, gesuche, gebraucht, gebrauchtwaren, zu-verschenken, verhandlungsbasis, germany, deutschland, german-classifieds, classifieds, classifieds-api, classified-ads, second-hand, used-goods, used-cars, gebrauchtwagen, real-estate, immobilien, jobs, marketplace, asking-price, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/kleinanzeigen-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api

---

# Kleinanzeigen API - Germany Classifieds Search, Ads, Prices, Categories, Places

Read Kleinanzeigen (kleinanzeigen.de), Germany's classifieds marketplace, formerly eBay Kleinanzeigen: goods, cars, homes and jobs. Search ads by words, category and place, read one ad in full, list Kleinanzeigen's categories with their ids, and look up the place id for a town, district or postcode. All 4 endpoints return structured JSON and cost 1 credit each.

**Germany only.** Prices are in EUR. Titles, descriptions, categories, attributes and places come in German exactly as Kleinanzeigen writes them ("Fahrräder & Zubehör", "Zustand", "Neu", "Versand möglich", "Heute, 21:22"). Quote those values as returned; translate them for the user only in your own words around the data, never inside it. There is no `country` or `language` parameter, and no other country is offered.

Kleinanzeigen is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Kleinanzeigen or eBay; Scavio fetches the public page on request.

**The job this skill is for: what is listed on Kleinanzeigen now, where, and at what price.** Search rows carry `price` with `price_type` and `price_text` (as shown on Kleinanzeigen), `earlier_price`, `wanted`, `postcode`, `town`, `distance_km`, `date`, `top_ad`, `shipping_possible`, `buy_now`, `attributes`, `images` and `seller`. The ad adds offered or wanted, the condition, every attribute of the ad's detail list (cars, homes and jobs included), the ticked features, the category path with ids, the district and state, the full description, the photos and the shipping line as shown.

**Privacy is built in. Private sellers' names are never returned.** A private seller comes back as a Kleinanzeigen user id and seller type only: never a name, picture, member-since date, badge, phone number, email, street address or map point. A commercial seller adds the name and link of its Kleinanzeigen shop only where the page shows a shop (null otherwise). Phone numbers, email addresses and IBANs written into titles and descriptions are replaced with `[phone removed]`, `[email removed]` and `[iban removed]`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 15 to 25 s; allow 90 s.** Set a client timeout of 90 s on every call, or slower calls will be cut off before they answer.
- **Prices as shown.** `price` is the amount the ad shows, in EUR. `price_type` is `negotiable` (VB, Verhandlungsbasis), `fixed` or `give_away` (Zu verschenken), and `price_text` is the page's own wording. A `price_text` of VB alone means the seller names no amount, and `price` is null. `earlier_price` is the seller's own earlier price the page shows next to the price, never a discount claim. Savings are never computed.
- **About 25 ads a page, at most 50 pages.** Kleinanzeigen shows at most 50 pages per search, so `page` runs from 1 to 50 and a higher page is a refused `400`. Top ads (`top_ad` true) come in where the page places them, so a page can hold a few more than 25 (27 in the capture below). `total` is the result count the page states. To reach more ads, narrow the search by category, place or price.
- **Words, a category or both.** Search needs `query`, `category_id` or both. Category ids come from `/categories` and place ids from `/locations`. `radius_km` needs `location_id`, and `distance_km` is given only for a search with both.
- **Removed ads.** An ad that was removed or expired is a charged `404`, the same as an id Kleinanzeigen never had.

Not available: a seller's other ads, Kleinanzeigen shop pages, saved searches, contacting sellers or messages, view counts, a sold or reserved state, facet counts on search, a distance sort, carrier and per-category attribute filters (read those values from `attributes` instead) and other countries.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `subito-it-api` for Subito in Italy, `wallapop-api` for Wallapop in Spain, Italy and Portugal, `marktplaats-api` for Marktplaats in the Netherlands and 2dehands / 2ememain in Belgium, `olx-api` for the OLX Europe classifieds sites, and `vinted-api` for second-hand fashion. Compare prices only within one currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Kleinanzeigen by words (fahrrad, iphone 13, sofa) across Germany or around a town, district or postcode within a radius
- List a Kleinanzeigen category (Autos, Fahrräder & Zubehör, Smartphones, Mietwohnungen, Jobs) in a place, newest first or by price
- Find wanted ads (Gesuche), ads from private or commercial sellers, ads that can be shipped or are pickup only, Direkt kaufen ads, or ads in a price band
- Read one Kleinanzeigen ad in full by link or id: price and price type, condition, every attribute of its detail list, the ticked features, the category path, the place, the date, the description, the photos and the shipping line
- Look up Kleinanzeigen's category ids and ad counts, or the place id for a town, district or postcode

Do not use it to contact sellers, find who a private seller is, gather phone numbers, emails or bank details, post or answer ads, or buy anything. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Kleinanzeigen call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 15 to 25 s; allow 90 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/kleinanzeigen/search` | Ads for the words, category, place and radius asked, with the filters and sort chosen: about 25 a page (top ads included where the page places them), each with price, price type and price text, the earlier price as shown, postcode, town, distance, date, the top-ad, shipping and Direkt kaufen flags, attributes, photos and the seller, plus the result count the page states | 1 |
| `POST /api/v1/kleinanzeigen/ad` | One ad by id or link: title, price, price type and earlier price as shown, offered or wanted, condition, every attribute of its detail list (cars, homes and jobs included), the ticked features, the category path with ids, postcode, town, district and state, the date shown, the description, the photos, the shipping line with the cost it names, Direkt kaufen and the seller | 1 |
| `POST /api/v1/kleinanzeigen/categories` | Kleinanzeigen's own category list: every top category with its sub-categories (15 and 149 on 2026-12-17), each with the id to send to search and the ad count the page shows | 1 |
| `POST /api/v1/kleinanzeigen/locations` | The places Kleinanzeigen suggests for a town, district or postcode, as the site names them, each with the id to send to search as `location_id` | 1 |

## Workflow

1. **Settle the place.** Skip it to search all of Germany. Otherwise call `/locations` with a town, district or postcode and send a place's `id` as `location_id`, with `radius_km` (5, 10, 20, 30, 50, 100, 150 or 200) for the area around it. Without `radius_km` the place itself is searched.
2. **Settle the category.** Skip it to search all categories. Otherwise call `/categories` once and send a category's or sub-category's `id` as `category_id`, e.g. `216` (Autos), `217` (Fahrräder & Zubehör) or `173` (Smartphones). Send `query`, `category_id` or both.
3. **Search and page.** `/search` with the choices above, the filters and a `sort`. Raise `page` while `has_more` is true, up to page 50.
4. **Read one ad.** `/ad` with a row's `id` (or its `url`) for the full description, every attribute, the features, the category path, the district and state, and the shipping line.
5. **Answer.** Quote `price`, `price_type` and `price_text` "as shown on Kleinanzeigen" in EUR with the `fetched_at` time, the place at the level given, the `date` and the seller as "a private seller" or by its shop name.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into Kleinanzeigen's search box, up to 100 characters with at least one letter or digit, e.g. `fahrrad`. Send `query`, `category_id` or both |
| `category_id` | A category id as `/categories` lists it (`categories[].id` or `children[].id`), e.g. `216` (Autos), `217` (Fahrräder & Zubehör), `173` (Smartphones). Default: all categories |
| `location_id` | A place id as `/locations` gives it, e.g. `3331` (Berlin) or `6411` (München). Default: all of Germany |
| `radius_km` | Radius around `location_id` in km: `5`, `10`, `20`, `30`, `50`, `100`, `150` or `200`. Needs `location_id`; without it the place itself is searched |
| `ad_type` | `offered` or `wanted` (Gesuche). Default: both |
| `seller_type` | `private` or `commercial`. Default: both |
| `shipping` | `yes` (shipping possible) or `no` (pickup). Default: both |
| `buy_now_only` | `true`: only ads with Kleinanzeigen's Direkt kaufen (buy now) option |
| `min_price`, `max_price` | A price band in whole euros |
| `sort` | `relevance` (the default, Kleinanzeigen's own order), `newest`, `price_asc` or `price_desc` |
| `page` | Page number, 1-50 (default 1); about 25 ads a page |

### Ad (`/ad`)

| Parameter | Description |
|---|---|
| `id` | `items[].id` of a search: the number in an ad link, e.g. `3226354265` (6 to 12 digits). Send `id` or `url`, not both |
| `url` | Or an ad link on kleinanzeigen.de as `items[].url` gives it, e.g. `https://www.kleinanzeigen.de/s-anzeige/woom-4-explorer-20-zoll-kinderfahrrad-magnetic-blue/3591749951-217-1146` |

### Categories (`/categories`)

No parameters: send `{}`.

### Locations (`/locations`)

| Parameter | Description |
|---|---|
| `query` | Required. A town, district or postcode as typed into Kleinanzeigen's place box, 2 to 60 characters, e.g. `München` or `80331` |

Send ids as strings or numbers, prices and `page` as whole numbers, flags as `true` or `false`.

## Examples

Captured on 2026-12-17 on kleinanzeigen.de (EUR). Some rows and some fields are left out.

### Search

`/search` with `{"query": "fahrrad", "location_id": 3331, "radius_km": 10, "sort": "newest"}` (within 10 km of Berlin, newest first): `total` 21106, `has_more` true, `count` 27, the 2 top ads first, then the newest ads. Three rows, abridged (`url`, `images` and some text left out), as shown on Kleinanzeigen:

```json
[
  {
    "id": "3491219595",
    "title": "Kinderfahrrad 12”, 16”, 18”, 20”, 24”, Cube, Bulls, Naloo, Puky",
    "price": null,
    "price_type": "negotiable",
    "price_text": "VB",
    "earlier_price": null,
    "earlier_price_text": null,
    "currency": "EUR",
    "wanted": false,
    "postcode": "10405",
    "town": "Prenzlauer Berg",
    "distance_km": 4,
    "date": "28.08.2026",
    "top_ad": true,
    "shipping_possible": false,
    "buy_now": false,
    "attributes": [],
    "seller": { "type": "commercial", "user_id": "133759627", "shop_name": null, "shop_url": null }
  },
  {
    "id": "3601950691",
    "title": "Fahrradhelm, wie neu",
    "description": "Nur zweimal getragen\nM/L 56-60cm",
    "price": 20,
    "price_type": "fixed",
    "price_text": "20 €",
    "earlier_price": null,
    "currency": "EUR",
    "wanted": false,
    "postcode": "13347",
    "town": "Wedding",
    "distance_km": 4,
    "date": "Heute, 21:22",
    "top_ad": false,
    "shipping_possible": true,
    "buy_now": false,
    "attributes": [],
    "seller": { "type": "private", "user_id": "46577954", "shop_name": null, "shop_url": null }
  },
  {
    "id": "3601937732",
    "title": "KUbikes 20 Zoll, 8 Gang, Kinderfahrrad in Grün",
    "price": 250,
    "price_type": "negotiable",
    "price_text": "250 € VB",
    "postcode": "13086",
    "town": "Weissensee",
    "distance_km": 6,
    "date": "Heute, 21:03",
    "top_ad": false,
    "shipping_possible": false,
    "buy_now": false,
    "seller": { "type": "private", "user_id": "4217569", "shop_name": null, "shop_url": null }
  }
]
```

Report the second one as "Fahrradhelm, wie neu (a bicycle helmet, like new), 20 EUR fixed as shown on Kleinanzeigen, from a private seller in Wedding (13347), 4 km away, dated Heute, 21:22 on the page (December 17, 2026), shipping possible". The first is a top ad from a commercial seller with no Kleinanzeigen shop: its price is VB alone, so say "price VB (negotiable), no amount named". The third asks 250 EUR VB (negotiable) and is pickup only.

On the same page the first top ad came from a business with a Kleinanzeigen shop (`shop_name` "auftragsrad GmbH"), an e-cargo bike at 4,999 EUR fixed in Weissensee, 8 km away; the Ben Tucker trekking bike `3601926695` at 50 EUR in Wedding, 3 km away, carried `buy_now` true (Direkt kaufen). `date` is Heute (today) or Gestern (yesterday) with a time for recent ads, else a date.

### Ad

`/ad` with `{"id": "3226354265"}`, an e-bike from a business seller. Abridged (`url`, `description`, `images`, `notes` and the links left out), as shown on Kleinanzeigen:

```json
{
  "requested": "3226354265",
  "id": "3226354265",
  "title": "Riemen | Winora Sinus R5 | Bosch | Rücktrittbremse/Freialuf | City | E-Bike | Waverahmen | Tiefeinstieg | Angebot",
  "price": 3199,
  "price_type": "fixed",
  "price_text": "3.199 €",
  "earlier_price": null,
  "earlier_price_text": null,
  "ad_type": "offered",
  "condition": "Neu",
  "attributes": [
    { "name": "Art", "value": "Damen" },
    { "name": "Typ", "value": "Elektrofahrräder" },
    { "name": "Zustand", "value": "Neu" }
  ],
  "features": [],
  "category": {
    "id": "217",
    "name": "Fahrräder & Zubehör",
    "parent_id": "210",
    "path": [
      { "id": "210", "name": "Auto, Rad & Boot" },
      { "id": "217", "name": "Fahrräder & Zubehör" }
    ]
  },
  "location": { "postcode": "23795", "town": "Klein Gladebrügge", "district": null, "state": "Schleswig-Holstein", "location_id": "26129" },
  "date": "19.11.2026",
  "shipping": { "possible": true, "text": "Versand möglich", "cost_from": null },
  "buy_now": null,
  "seller": { "type": "commercial", "user_id": "43429038", "business_name": "E-Bike Outlet Bad Segeberg" }
}
```

Report it as "Winora Sinus R5 e-bike (Elektrofahrräder, Damen), condition Neu (new), 3,199 EUR fixed as shown on Kleinanzeigen, listed by the business E-Bike Outlet Bad Segeberg in Klein Gladebrügge (23795, Schleswig-Holstein), dated 19.11.2026; shipping possible". A phone number the business wrote into the description came back as `[phone removed]`.

An ad that was removed or expired is a charged `404`.

### Categories

`/categories` with `{}`: `count` 15 top categories, 149 sub-categories under them. The start of the first, abridged (`url` left out), with the ad counts the page showed:

```json
{
  "id": 210,
  "name": "Auto, Rad & Boot",
  "count": 6828174,
  "children": [
    { "id": 216, "name": "Autos", "count": 743199 },
    { "id": 223, "name": "Autoteile & Reifen", "count": 3559027 },
    { "id": 211, "name": "Boote & Bootszubehör", "count": 64863 },
    { "id": 217, "name": "Fahrräder & Zubehör", "count": 797335 }
  ]
}
```

The other top categories include 161 Elektronik (with 173 Smartphones), 80 Haus & Garten, 102 Jobs, 17 Familie, Kind & Baby, 153 Mode & Beauty, 195 Immobilien (with 203 Mietwohnungen and 208 Häuser zum Kauf) and 272 Verschenken & Tauschen (with 192 Verschenken).

### Locations

`/locations` with `{"query": "München"}`: `count` 15. The first three:

```json
[
  { "id": 6411, "name": "München - Bayern" },
  { "id": 6483, "name": "Bogenhausen - München" },
  { "id": 26413, "name": "Neuhausen-Nymphenburg - München" }
]
```

Send `6411` as `location_id` for München, or a district id for one district. A text Kleinanzeigen suggests no place for answers `count` 0.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from the Scavio dashboard (API Keys). Load it from your environment or
# secret store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def kleinanzeigen(endpoint, body):
    # Usually 15 to 25 s; allow 90 s
    r = requests.post(f"{BASE}/api/v1/kleinanzeigen/{endpoint}", headers=HEADERS, json=body, timeout=90)
    if r.status_code in (502, 503):
        # not charged: try once more after a few seconds, then tell the user
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. A place id for a town (1 credit)
places = kleinanzeigen("locations", {"query": "München"})
print([(p["id"], p["name"]) for p in places["locations"][:3]])

# 2. The category ids (1 credit)
menu = kleinanzeigen("categories", {})
print([(c["id"], c["name"], c["count"]) for c in menu["categories"]])

# 3. Ads within 10 km of Berlin (3331), newest first (1 credit)
res = kleinanzeigen("search", {"query": "fahrrad", "location_id": 3331, "radius_km": 10, "sort": "newest"})
print(res["total"], res["count"], res["has_more"])
for i in res["items"]:
    print(i["id"], i["title"], i["price"], i["price_type"], i["price_text"], i["postcode"], i["town"], i["distance_km"], i["date"], i["seller"]["type"])

# 4. One ad in full (1 credit)
ad = kleinanzeigen("ad", {"id": "3226354265"})
print(ad["title"], ad["price_text"], ad["condition"], ad["category"]["name"], ad["location"]["town"], ad["shipping"]["text"])
print([(a["name"], a["value"]) for a in ad["attributes"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("kleinanzeigen.de"), `country` ("de"), `language` ("de"), `currency` ("EUR") and `notes` that restate the limits.

- **search** - `query`, `category_id`, `location_id`, `radius_km`, `ad_type`, `seller_type`, `shipping`, `buy_now_only`, `min_price`, `max_price`, `sort`, `page`, `total`, `has_more`, `url`, `count`, `items` [ad row], `notes`.
- **ad row** - `id`, `url`, `title`, `description`, `price`, `price_type`, `price_text`, `earlier_price`, `earlier_price_text`, `currency`, `wanted`, `postcode`, `town`, `distance_km`, `date`, `top_ad`, `shipping_possible`, `buy_now`, `attributes`, `images`, `seller` {`type`, `user_id`, `shop_name`, `shop_url`}.
- **ad** - `requested`, `id`, `url`, `title`, `price`, `price_type`, `price_text`, `earlier_price`, `earlier_price_text`, `ad_type`, `condition`, `attributes` [{`name`, `value`}], `features`, `category` {`id`, `name`, `parent_id`, `path` [{`id`, `name`, `url`}]}, `location` {`postcode`, `town`, `district`, `state`, `location_id`}, `date`, `description`, `images`, `shipping` {`possible`, `text`, `cost_from`}, `buy_now`, `seller` {`type`, `user_id`, `business_name`, `shop_url`}, `notes`.
- **categories** - `count`, `categories` [{`id`, `name`, `url`, `count`, `children` [{`id`, `name`, `url`, `count`}]}], `notes`.
- **locations** - `query`, `count`, `locations` [{`id`, `name`}], `notes`.

Prices are numbers in EUR; `price_type` is `negotiable`, `fixed`, `give_away` or null where the page shows no price. `earlier_price` and `earlier_price_text` are the seller's own earlier price as the page shows it, null where it shows none. `wanted` is true on a wanted ad (Gesuch); on `/ad`, `ad_type` is `offered` or `wanted`. On a search row, `description` is the short text the result list shows and `attributes` the short attributes it shows (on cars, homes and jobs); `/ad` has the full description, the detail list as name and value pairs (the condition, `Zustand`, included) and `features`, the ticked extras the page lists (cars, homes). `distance_km` is the site's distance from the chosen place, null without `location_id` and `radius_km`. `date` is as the page shows it. The seller key differs by endpoint: a commercial seller's shop name is `shop_name` on a search row and `business_name` on `/ad`; both are null for a private seller and for a business without a Kleinanzeigen shop. `seller.type` is `private`, `commercial` or null. `shipping.text` is the line the page shows (Versand möglich, Nur Abholung, + Versand ab ... €) and `cost_from` the amount that line names. `buy_now` on `/ad` is the ad's Direkt kaufen option, null where the page shows no purchase option. On `/ad`, `category.id`, `parent_id` and `location.location_id` are strings; `/categories` and `/locations` give numbers; search takes either. In `/categories`, the top-level `count` is the number of top categories and each category's `count` its ad count as shown. Past the last page the list is empty and `notes` says so.

## Guardrails

- Name the site on first mention as "Kleinanzeigen (kleinanzeigen.de, Germany)" and give every price in EUR "as shown on Kleinanzeigen" at the `fetched_at` time. Never call this an official Kleinanzeigen API, and never suggest that Kleinanzeigen or eBay is involved: Scavio is not affiliated with, endorsed by or sponsored by Kleinanzeigen or eBay.
- Prices: `price` is the amount the ad asks. Quote it with its `price_type` and `price_text` (VB means negotiable, VB alone means no amount named, Zu verschenken means given away). `earlier_price` is the seller's own earlier price as shown, never a discount claim: never compute a saving, a percentage or a difference, and never call a price a market value or a fair price. Never say that an item sold, or for how much.
- Sellers: say "a private seller" or name the business by its shop name (`shop_name` on search, `business_name` on `/ad`). Private sellers' names are never returned. Never try to find out who a private seller is, never ask for or guess contact details, and never put `[phone removed]`, `[email removed]` or `[iban removed]` back together from other text.
- Places: give the place at the level the answer gives it (postcode, town, district, state). Do not look for a street or an exact position.
- Use: keep every use descriptive - answering the user's own question about what is listed, where and at what price, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to wait for new ads or a price change, and do not page through whole categories to copy the listings. Scavio does not store Kleinanzeigen data: each call fetches the public page at the moment the request asks for it, with no response cache. Kleinanzeigen's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to ads by title and id; do not link to Kleinanzeigen pages, and do not republish photos or ad text at length.
- Read-only: this skill never signs in, never contacts a seller, never posts or answers an ad and never buys, pays or ships anything.
- Never fabricate prices, ids, attributes, places, dates or shipping lines. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: an ad that was removed or expired, or an id Kleinanzeigen never had ("Kleinanzeigen has no ad ... now (it may have been removed or expired)."), or a search Kleinanzeigen has no result page for ("Kleinanzeigen has no result page for this search now."). Take ids from `/categories`, `/locations` and earlier answers rather than guessing them.
- An empty answer is charged too: a search with no ads ("Kleinanzeigen lists no ads for this search."), a page past the last one ("Kleinanzeigen has no page ... for this search"), or a place text Kleinanzeigen suggests nothing for (`count` 0). `notes` says which.
- `502` means the page could not be read right now ("Kleinanzeigen is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now ("Kleinanzeigen is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Wait for `Retry-After` and try once more.
- `400` means a missing or invalid parameter, and it is not charged: on search, neither `query` nor `category_id`, a `query` over 100 characters or without a letter or digit, a `category_id` that `/categories` does not list, a `radius_km` outside the eight values or without `location_id`, an `ad_type`, `seller_type`, `shipping` or `sort` outside its list, a price that is not a whole number, `min_price` above `max_price`, a flag that is not `true` or `false`, or a `page` outside 1-50 (above 50 the message names the cap and says to narrow the search by category, place or price); on ad, none or both of `id` and `url`, an `id` that is not 6 to 12 digits, or a link that is not a Kleinanzeigen ad link; on locations, a `query` under 2 or over 60 characters.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api).
- Allow a client timeout of 90 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.129.0
npm install scavio@0.129.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; every Kleinanzeigen call usually takes 15 to 25 s, so allow 90 s
const scavio = new Scavio({ timeout: 90_000 });
const { data: places } = await scavio.kleinanzeigen.locations({ query: "München" });
const { data: menu } = await scavio.kleinanzeigen.categories();
const { data: res } = await scavio.kleinanzeigen.search({ query: "fahrrad", location_id: 3331, radius_km: 10, sort: "newest" });
const { data: ad } = await scavio.kleinanzeigen.ad({ id: "3226354265" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=90)`) the same methods are `client.kleinanzeigen.search(...)`, `ad`, `categories` and `locations`. The words are the first positional value of `search` and every other parameter a keyword argument with the same name: `client.kleinanzeigen.search("fahrrad", location_id=3331, radius_km=10, sort="newest")`, `client.kleinanzeigen.ad("3226354265")` (or `ad(url=...)`), `client.kleinanzeigen.categories()` and `client.kleinanzeigen.locations("München")`. Both SDKs also raise the request timeout to at least 90 s on every Kleinanzeigen call; a longer timeout is never lowered.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `search_kleinanzeigen`, `get_kleinanzeigen_ad`, `get_kleinanzeigen_categories` and `get_kleinanzeigen_locations`. Kleinanzeigen is opt-in: add `kleinanzeigen` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 90 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.131.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,kleinanzeigen"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/kleinanzeigen-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api), [ad](https://scavio.dev/docs/kleinanzeigen-ad?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api), [categories](https://scavio.dev/docs/kleinanzeigen-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api), [locations](https://scavio.dev/docs/kleinanzeigen-locations?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api). Platform page: [scavio.dev/kleinanzeigen-api](https://scavio.dev/kleinanzeigen-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=kleinanzeigen-api).
