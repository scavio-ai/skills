---
name: woot-deals-api
description: Woot API for Woot (www.woot.com, the Amazon-owned daily deals shop in the US; electronics, computers, home and kitchen, tools and garden, sports and outdoors, grocery and household, plus clearance; USD) - what a Woot deal costs today as shown by Woot, the price it asks now and the price Woot labels Reference Price beside it with the site's own discount text, and for one offer every item (color, size or model) with its ASIN, SKU, price, warranty and the Amazon rating summary Woot shows, the per-customer limit and the site's own quantity figures as shown (capped figures, not stock counts), condition, shipping with the estimated delivery, sold-out state, time left, features and specs (on 2026-12-12 an offer of 6 cans of Dove Men+Care Invisible Dry spray read 19.99 USD beside a Reference Price of 26.99 with the text 26% off, a limit of 1, condition New, 5 days left - OR - until sold out and Standard delivery Dec 29 - Dec 31; the Electronics headphones listing sorted by Discount % counted 95 offers, the first at 5.99 USD beside 37.99; Clearance counted 3,526 offers). One sale (event) with every offer in it; the first 24 Clearance offers with the site's total and the featured deal; one category or subcategory listing 12 a page in five sorts with the site's total; a category's sales running now with its featured deal and subcategories. 5 endpoints, 1 credit each; offer, event and clearance usually 2 to 18 s, allow 60 s; category and events usually 8 to 40 s, allow 150 s. No keyword search (Woot has none), clearance paging, the Shirt shop's listings, sales stats, forum or Q&A, or ordering.
version: 1.0.0
tags: woot, woot-api, woot-com, woot-deals, woot-deals-api, woot-daily-deal, woot-deal-of-the-day, woot-offers, woot-events, woot-clearance, woot-sellout, woot-electronics, woot-computers, woot-home, woot-tools, woot-sport, woot-grocery, woot-refurbished, shirt-woot, daily-deals, deal-of-the-day, clearance, refurbished, electronics, computers, home-and-kitchen, tools, sports-outdoors, grocery, asin, sku, category-listing, product-data, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 150
    throttle: 1
    homepage: https://scavio.dev/woot-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api

---

# Woot Deals API (woot.com) - Daily Deals, Offers, Sales Events, Clearance, Prices

Read Woot (www.woot.com), the daily deals shop in the US: one offer in full, one sale (event) with every offer in it, the Clearance page, one category or subcategory listing in the site's own sorts, and the sales running now in one category. All five endpoints return structured JSON and cost 1 credit each.

**One market: the US, in USD.** Woot sells in the US only, so there is no `country` parameter. Every answer carries `store` "Woot!", `country` "us" and `currency` "USD".

Woot and Woot! are trademarks of their owner. Scavio is not affiliated with or endorsed by Woot or Amazon; this skill reads public pages of the shop on request.

**The job this skill is for: what a Woot offer costs today, the Reference Price Woot shows beside it, and for one offer every item with its ASIN, SKU and price, the per-customer limit, condition, delivery estimate and time left.** Listing items carry `id`, `slug`, `title`, `price`, `price_max`, `reference_price`, `reference_price_max`, `conditions`, `variant_count`, `sold_out`, `ends_at` and `event`. `/offer` adds `items` with each item's `asin`, `sku`, `attributes`, `price`, `reference_price`, `discount`, `quantity`, `available`, `warranty` and `rating`, plus `purchase_limit`, `available_quantity`, `attributes`, `time_left`, `shipping`, `shipping_offers`, `fulfilled_by_amazon`, `features`, `specs` and `images`.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`), an empty event and an empty listing page are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Two speeds.** `/offer`, `/event` and `/clearance`: usually 2 to 18 s; allow 60 s. `/category` and `/events`: usually 8 to 40 s; allow 150 s. Set a client timeout of 150 s on category and events, or those calls will be cut off before they answer.
- **No keyword search.** Woot itself has no search, so none is offered. Find offers by browsing: `/events` for a category's sales, `/event` for every offer in one sale, `/category` for a category or subcategory listing, `/clearance` for Clearance.
- **Six categories.** `category` is one of `home` (Home & Kitchen), `electronics`, `computers`, `tools` (Tools & Garden), `sport` (Sports & Outdoors) or `grocery` (Grocery & Household). Clearance has its own endpoint. Subcategories come from `subcategories` of a category or events answer.
- **Prices as Woot shows them.** `price` is what Woot asks now. `reference_price` is the price Woot shows struck through and labels "Reference Price"; Woot says a reference price may not be the prevailing market price or regular retail price. `discount` is the site's own text (e.g. "26% off"). Savings are never computed.
- **Quantities are not stock.** `purchase_limit` is the per-customer limit Woot shows. `available_quantity` and `items[].quantity` are the site's own quantity figures as shown: they never went above the purchase limit in our checks, so they are capped figures, not stock counts. An item with `quantity` 0 is not available; `sold_out` is the offer's own Sold Out state.
- **Clearance: the first 24.** `/clearance` returns the first 24 Clearance offers in the site's order with the site's `total` for the whole page; there is no paging past them.

Not available: keyword search, clearance offers past the first 24, the Shirt shop's listings (an offer link from it still works on `/offer`), sales stats, forum and Q&A, price history and ordering.

Why this skill: no account or sign-in is needed. It reads the public pages of the shop on request and returns them as structured JSON.

See also: `amazon-product-data` for Amazon itself (send an offer's `asin` there), `b-stock-api` and `liquidation-com-api` for liquidation lots. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Read one Woot offer: the price it asks now and the Reference Price beside it, every item (color, size or model) with its ASIN, SKU and price, the per-customer limit, condition, warranty, shipping with the estimated delivery, sold-out state and time left
- Read one Woot sale (event), such as a brand sale or a holiday sale, with every offer in it and its end text
- Read the sales running now in one Woot category, with the category's featured deal and its subcategories
- List one Woot category or subcategory (e.g. Electronics headphones) 12 offers a page, sorted by Bestselling, Discount %, Newest First or price, with the site's total
- Read Woot Clearance: the first 24 offers with the site's total and the featured deal

Do not use it for keyword search, the Shirt shop's listings, sales stats, forum or Q&A, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Woot call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Offer, event and clearance: usually 2 to 18 s; allow 60 s. Category and events: usually 8 to 40 s; allow 150 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/woot/offer` | One offer by its slug or link: title, its sale, the price asked now and the Reference Price with the site's discount text, every item with its ASIN, SKU, price, quantity figure, warranty and rating summary, the per-customer limit, condition, sold-out state, time left, shipping with the estimated delivery, features, specs and images | 1 |
| `POST /api/v1/woot/event` | One sale (event) by its slug or link: title, teaser, end text and every offer in it in the site's order, sold-out ones included, with its price or price range, Reference Price, discount text and sold-out flag | 1 |
| `POST /api/v1/woot/clearance` | Woot Clearance: the first 24 offers in the site's order with the site's total, each with its price, rating summary, condition text and Fulfilled by Amazon label, plus the featured deal | 1 |
| `POST /api/v1/woot/category` | One page (12 offers) of a category or subcategory listing in one of five sorts with the site's total: each offer's price or price range, Reference Price, conditions, variant count, sold-out flag, end time and sale | 1 |
| `POST /api/v1/woot/events` | The sales (events) running now in one category with their end times, the category's featured deal, and its subcategories | 1 |

## Workflow

1. **Pick a category.** `home`, `electronics`, `computers`, `tools`, `sport` or `grocery` (Clearance has its own endpoint).
2. **See what is running.** `/events` with that `category`: the sales running now (`events[].slug`), the featured deal (`today`) and the `subcategories`. Allow 150 s.
3. **Open a sale.** `/event` with an `events[].slug`: every offer in it. A tile with `event_slug` instead of `slug` is a sale of its own: send it to `/event` again.
4. **Or list the category.** `/category` with `category`, optionally a `subcategory` slug from `subcategories`, a `sort` and a `page` (12 offers a page; `pages` says how many there are). Allow 150 s.
5. **Read an offer.** `/offer` with a `slug` from any answer (`items[].slug`, `offers[].slug`, `today.offers[].slug`), or with one offer link.
6. **Answer.** Quote prices as Woot shows them in USD, the Reference Price and discount as Woot's own wording, quantities as the site's figures (not stock), and the `fetched_at` time.

## Parameters

### Offer (`/offer`)

| Parameter | Description |
|---|---|
| `slug` | The last part of an offer link: `items[].slug` of category or clearance, `offers[].slug` of event, e.g. `6pk-dove-men-care-invisible-dry-spray-150ml-3`. Send `slug` or `url`, not both |
| `url` | Or one offer link of any Woot shop (`https://<shop>.woot.com/offers/<slug>`), Shirt.Woot included |

### Event (`/event`)

| Parameter | Description |
|---|---|
| `slug` | The last part of an event link: `events[].slug` of events, `event.slug` of offer or an `event_slug` of a tile, e.g. `best-of-woot-22`. Send `slug` or `url`, not both |
| `url` | Or one event link (`https://<shop>.woot.com/plus/<slug>`) |

### Clearance (`/clearance`)

No input: send an empty body `{}`.

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required: `home`, `electronics`, `computers`, `tools`, `sport` or `grocery` |
| `subcategory` | A subcategory slug as category or events lists it (`subcategories[].slug`), e.g. `headphones`; `all` (the default) is the whole category |
| `sort` | `bestselling` (default, the site's Bestselling), `discount` (Discount %), `newest` (Newest First), `price_asc` or `price_desc` |
| `page` | Page of 12 offers, 1 to 500 (default 1) |

### Events (`/events`)

| Parameter | Description |
|---|---|
| `category` | Required: `home`, `electronics`, `computers`, `tools`, `sport` or `grocery` |

## Examples

All captured on 2026-12-12 (www.woot.com, US, USD). Links and images are left out.

### Offer

`/offer` with `{"slug": "6pk-dove-men-care-invisible-dry-spray-150ml-3"}` (notes left out):

```json
{
  "store": "Woot!",
  "country": "us",
  "currency": "USD",
  "requested": "6pk-dove-men-care-invisible-dry-spray-150ml-3",
  "id": "3412ed6d-749b-42d4-af62-b6eb95261d3e",
  "slug": "6pk-dove-men-care-invisible-dry-spray-150ml-3",
  "site": "electronics.woot.com",
  "title": "6 Cans of Dove Men+Care Invisible Dry 150ml Anti-Perspirant Anti-Transpirant Spray",
  "category": { "name": "Electronics" },
  "event": { "name": "Best of Woot!", "slug": "best-of-woot-22", "teaser": "It was the best of Woot, it was the best of Woot..." },
  "sold_out": false,
  "price": 19.99,
  "price_max": null,
  "reference_price": 26.99,
  "discount": "26% off",
  "purchase_limit": 1,
  "available_quantity": 1,
  "attributes": { "Condition": "New" },
  "options": [],
  "time_left": "5 days left - OR - until sold out",
  "shipping": [{ "method": "Standard", "estimated_delivery": "Dec 29 - Dec 31" }],
  "shipping_offers": ["Free Standard shipping for Prime members"],
  "fulfilled_by_amazon": false,
  "item_count": 1,
  "items": [
    {
      "id": "ec67546a-3b99-4b3a-8064-f0cfd9fa43dd",
      "asin": "B013Z9SB5I",
      "sku": "WT712513A",
      "attributes": {},
      "price": 19.99,
      "reference_price": 26.99,
      "discount": "26% off",
      "quantity": 1,
      "available": true,
      "warranty": null,
      "rating": null
    }
  ],
  "features": ["6 Cans of Dove Men+Care Invisible Dry 150ml Anti-Perspirant Anti-Transpirant Spray", "The actual product may be different than product image"],
  "warranty": null,
  "shipping_note": null
}
```

Report it as "6 Cans of Dove Men+Care Invisible Dry 150ml spray on Woot (US): 19.99 USD as shown by Woot, beside a Reference Price of 26.99 with Woot's text 26% off (Woot says a reference price may not be the prevailing market price); condition New, limit 1 per customer, 5 days left - OR - until sold out, Standard delivery estimated Dec 29 - Dec 31; ASIN B013Z9SB5I; part of the sale Best of Woot!". Never present `available_quantity` 1 as one unit left: it is the site's capped figure.

### Event

`/event` with `{"slug": "best-of-woot-22"}`: `title` "Best of Woot!", `teaser` "It was the best of Woot, it was the best of Woot...", `ends` "Ends on December 18 at 12AM CT", `count` 34, `sold_out_count` 0. Two of the 34 offers:

```json
[
  { "slug": "6pk-dove-men-care-invisible-dry-spray-150ml-3", "event_slug": null, "title": "6pk Dove Men Care Invisible Dry Spray 150ml", "price": 19.99, "price_max": null, "reference_price": 26.99, "discount": "26% off", "sold_out": false },
  { "slug": "sonos-arc-gen-1-grade-a-refurbished-0", "event_slug": null, "title": "Sonos Arc Gen 1 (Grade A Refurbished)", "price": 449, "price_max": null, "reference_price": null, "discount": null, "sold_out": false }
]
```

Report it as "Best of Woot! on Woot (US), ends on December 18 at 12AM CT: 34 offers, none sold out; for example the Sonos Arc Gen 1 (Grade A Refurbished) at 449 USD as shown by Woot (no Reference Price shown)".

### Clearance

`/clearance` with `{}`: `total` 3526, `count` 24. Two items and the featured deal:

```json
{
  "items": [
    { "slug": "jinxuantang-xl-stainless-cat-litter-box", "title": "JINXUANTANG XL Stainless Cat Litter Box", "price": 28.99, "rating": { "average": 4.7, "count": 471 }, "fulfilled_by_amazon": true, "notes": null },
    { "slug": "apple-airtag-loop-2", "title": "Apple AirTag Loop", "price": 12.99, "rating": null, "fulfilled_by_amazon": true, "notes": null }
  ],
  "today": {
    "title": "SmartWool Socks & Apparel",
    "slug": null,
    "event_slug": "smartwool-socks-apparel",
    "price": 7.99,
    "price_max": 74.99,
    "time_left": "10 hours left to buy or until sold out",
    "teaser": "Now, you don't have to be the partner with cold feet."
  }
}
```

Report it as "Woot Clearance shows 3,526 offers; the first 24 in the site's order include the Apple AirTag Loop at 12.99 USD (Fulfilled by Amazon). The featured deal is SmartWool Socks & Apparel, 7.99 to 74.99 USD, 10 hours left to buy or until sold out". A tile's `notes` is its own condition text, e.g. "Grade A Refurbished; Open Box".

### Category

`/category` with `{"category": "electronics", "subcategory": "headphones", "sort": "discount"}`: `category_name` "Electronics", `subcategory_name` "Headphones", `total` 95, `page` 1, `pages` 8, `count` 12 and 14 `subcategories`. The first offer:

```json
{
  "id": "fb3c6578-60c8-4301-9476-d1588cbe7ab1",
  "slug": "new-terunsoul-bluetooth-wireless-headset-v5-3z-5",
  "site": "electronics.woot.com",
  "title": "(NEW) TERUNSOUl Bluetooth Wireless Headset V5.3",
  "price": 5.99,
  "price_max": null,
  "reference_price": 37.99,
  "reference_price_max": null,
  "conditions": ["New"],
  "variant_count": 1,
  "sold_out": false,
  "ends_at": "2026-12-26T05:59:00.000Z",
  "event": { "slug": "stay-connected-tech-deals", "type": "WootPlusEvent" }
}
```

Report it as "Woot Electronics, Headphones: 95 offers; sorted by Discount %, the first is the (NEW) TERUNSOUl Bluetooth Wireless Headset V5.3 at 5.99 USD as shown by Woot, beside a Reference Price of 37.99; it ends on 2026-12-26 (UTC)". Send `page` 2 to 8 for the rest.

### Events

`/events` with `{"category": "electronics"}`: `count` 25 sales, such as Best of Woot! (ends 2026-12-18), Super Awesome Holiday Gaming Sale (ends 2027-01-05) and Samsung TVs (Factory Reconditioned with Samsung Warranty), and 14 `subcategories` (Headphones, Video Games, Televisions & Projectors ...). The featured deal:

```json
{
  "ends_at": "2026-12-13T06:00:00.000Z",
  "sold_out": false,
  "offers": [
    {
      "slug": "rockstar-gta6-ps5-digital-code-grand-theft-auto-vi-pla",
      "event_slug": null,
      "title": "Grand Theft Auto VI - PlayStation 5 (Digital Code)",
      "price": 69.99,
      "price_max": null,
      "reference_price": 79.99,
      "conditions": ["New"],
      "rating": { "average": 3.9, "count": 1360 },
      "ends_at": "2026-12-13T06:00:00.000Z"
    }
  ]
}
```

Report it as "Woot Electronics: 25 sales running now; the featured deal is Grand Theft Auto VI - PlayStation 5 (Digital Code) at 69.99 USD as shown by Woot, beside a Reference Price of 79.99, rated 3.9 from 1,360 ratings in the summary Woot shows, until 2026-12-13 06:00 UTC".

A slug Woot does not have, or a subcategory the category does not list, is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def woot(endpoint, body, timeout):
    r = requests.post(f"{BASE}/api/v1/woot/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    if r.status_code in (502, 503):
        # not charged: the shop is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. The sales running now in Electronics (1 credit; usually 8 to 40 s, allow 150 s)
ev = woot("events", {"category": "electronics"}, 150)["data"]
for e in ev["events"]:
    print(e["slug"], e["title"], e["ends_at"])

# 2. Every offer of one sale (1 credit; usually 2 to 18 s, allow 60 s)
sale = woot("event", {"slug": ev["events"][0]["slug"]}, 60)["data"]
print(sale["title"], sale["ends"], sale["count"], sale["sold_out_count"])

# 3. One subcategory, Discount % sort, page 1 (1 credit; allow 150 s)
cat = woot("category", {"category": "electronics", "subcategory": "headphones", "sort": "discount"}, 150)["data"]
print(cat["subcategory_name"], cat["total"], cat["pages"])
for i in cat["items"]:
    print(i["slug"], i["title"], i["price"], i["reference_price"], i["sold_out"])

# 4. One offer with every item (1 credit; allow 60 s)
o = woot("offer", {"slug": cat["items"][0]["slug"]}, 60)["data"]
print(o["title"], o["price"], o["reference_price"], o["discount"], o["purchase_limit"], o["time_left"])
for it in o["items"]:
    print(it["asin"], it["sku"], it["attributes"], it["price"], it["available"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store`, `country`, `currency` and `notes` that restate the limits.

- **offer** - `store`, `country`, `currency`, `requested`, `id`, `slug`, `url`, `site`, `title`, `category` {`name`, `url`}, `event` {`name`, `slug`, `url`, `teaser`}, `sold_out`, `price`, `price_max`, `reference_price`, `discount`, `purchase_limit`, `available_quantity`, `attributes`, `options`, `time_left`, `shipping` [{`method`, `estimated_delivery`}], `shipping_offers`, `fulfilled_by_amazon`, `item_count`, `items` [{`id`, `asin`, `sku`, `attributes`, `price`, `reference_price`, `discount`, `quantity`, `available`, `warranty`, `rating`}], `features`, `warranty`, `shipping_note`, `specs`, `images`, `notes`.
- **event** - `store`, `country`, `currency`, `requested`, `slug`, `url`, `site`, `title`, `teaser`, `ends`, `count`, `sold_out_count`, `offers` [{`slug`, `event_slug`, `url`, `title`, `price`, `price_max`, `reference_price`, `discount`, `sold_out`, `image`}], `notes`.
- **clearance** - `store`, `country`, `currency`, `category`, `category_name`, `total`, `count`, `items` [{`id`, `slug`, `url`, `title`, `price`, `rating`, `fulfilled_by_amazon`, `notes`, `image`}], `today` {`title`, `url`, `slug`, `event_slug`, `price`, `price_max`, `time_left`, `teaser`}, `notes`.
- **category** - `store`, `country`, `currency`, `category`, `category_name`, `subcategory`, `subcategory_name`, `sort`, `sorts`, `page`, `page_size`, `pages`, `total`, `count`, `items` [{`id`, `slug`, `url`, `site`, `title`, `price`, `price_max`, `reference_price`, `reference_price_max`, `conditions`, `variant_count`, `sold_out`, `ends_at`, `event` {`slug`, `type`}, `image`}], `subcategories` [{`slug`, `name`}], `notes`.
- **events** - `store`, `country`, `currency`, `category`, `category_name`, `count`, `events` [{`slug`, `url`, `site`, `title`, `subtitle`, `type`, `ends_at`, `image`}], `today` {`ends_at`, `sold_out`, `offers` [{`slug`, `event_slug`, `url`, `title`, `price`, `price_max`, `reference_price`, `conditions`, `rating`, `ends_at`, `image`}]}, `subcategories` [{`slug`, `name`}], `notes`.

Prices are numbers in USD. `price` is the lowest price over an offer's items and `price_max` the highest when they differ; on an offer, `reference_price` and `discount` belong to the lowest-priced item. `attributes` holds an item's choice (color, size, model) and the offer's condition. `rating` is the Amazon rating summary Woot shows (`average`, `count`), per ASIN on an offer; it is null for a featured deal that is a group of offers. `time_left`, `shipping`, `shipping_offers`, `ends` and a clearance tile's `notes` are the site's own text; `ends_at` is a UTC time. `fulfilled_by_amazon` is the site's Fulfilled by Amazon label. `today` is null when the page shows no featured deal. On event and events, a tile or featured deal that is a sale of its own carries `event_slug` and no `slug`. An offer can be listed under more than one category.

## Guardrails

- Name the shop "Woot (woot.com, US)" on first mention and give every price in USD. Never call this an official Woot API, and never suggest that Woot or Amazon is involved: Scavio is not affiliated with or endorsed by Woot or Amazon.
- Prices: every price, Reference Price and discount text is "as shown by Woot" at the `fetched_at` time. Quote the Reference Price in Woot's own words and add that Woot says it may not be the prevailing market price; never compute a saving, never call a price the lowest or a bargain, and never present the Reference Price as a regular price.
- Quantities and time: quote `purchase_limit` as the per-customer limit and `available_quantity` / `items[].quantity` as the site's capped figures, never as units in stock or "only N left". Quote `time_left`, `ends` and the delivery estimate exactly as written, and never predict when an offer will sell out or return.
- Use: keep every use descriptive - answering the user's own question about an offer, a sale or a listing at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an offer, a price or a quantity. Scavio does not store Woot data: each call fetches the public page at the moment the request asks for it, with no response cache. Woot's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the slugs in an answer are there for the next call. Refer to offers by title and slug; do not link to Woot pages, and do not republish images, features or specs at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, slugs, ASINs, SKUs, quantities, delivery estimates or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Woot is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Woot is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an offer Woot does not have (`Woot has no offer ... (take slug from category, event or clearance).`), an event link sent to offer (`... is not an offer page on Woot (an event link goes to event).`), an event Woot does not have (`Woot has no event ... (take slug from events, or an offer's event).`) or an offer link sent to event, and a subcategory the category does not list (`Woot lists no subcategory ... under .... Subcategories here: ...`, which names the real ones). Take slugs from a previous answer rather than guessing them.
- An empty sale or listing page is charged too: `count` 0, and `notes` says so (e.g. "Woot shows no offers in this event now." or "Woot shows no offers on page ... of this listing").
- `400` means a missing or invalid parameter, and it is not charged: neither or both of `slug` and `url`; a `slug` that is not the last part of a Woot link; a `url` that is not a Woot offer link (offer) or event link (event); a `category` outside the six (Clearance has its own endpoint); a `sort` outside the five; a `page` outside 1 to 500; a `subcategory` that is not a slug.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api).
- Allow a client timeout of 150 s on category and events and 60 s on offer, event and clearance before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; allow 150 s for category and events
const { data: events } = await scavio.woot.events({ category: "electronics" });
const { data: sale } = await scavio.woot.event({ slug: "best-of-woot-22" });
const { data: list } = await scavio.woot.category({ category: "electronics", subcategory: "headphones", sort: "discount" });
const { data: offer } = await scavio.woot.offer({ slug: "6pk-dove-men-care-invisible-dry-spray-150ml-3" });
const { data: clearance } = await scavio.woot.clearance();
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.woot.offer(...)`, `client.woot.event(...)`, `client.woot.clearance()`, `client.woot.category(...)` and `client.woot.events(...)`, with the same parameter names as keyword arguments: `client.woot.offer(slug="6pk-dove-men-care-invisible-dry-spray-150ml-3")`, `client.woot.category(category="electronics", subcategory="headphones", sort="discount", page=2)`, `client.woot.events(category="electronics")`. Allow 150 s for category and events, 60 s for the others.

## MCP

The Scavio MCP server exposes the five endpoints as tools: `get_woot_offer`, `get_woot_event`, `get_woot_clearance`, `get_woot_category` and `get_woot_events`. Woot is opt-in: add `woot` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 150 s for `get_woot_category` and `get_woot_events`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,woot"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [offer](https://scavio.dev/docs/woot-offer?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api), [event](https://scavio.dev/docs/woot-event?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api), [clearance](https://scavio.dev/docs/woot-clearance?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api), [category](https://scavio.dev/docs/woot-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api), [events](https://scavio.dev/docs/woot-events?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api). Platform page: [scavio.dev/woot-api](https://scavio.dev/woot-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=woot-deals-api).
