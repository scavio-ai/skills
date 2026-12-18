---
name: trade-me-api
description: Trade Me API for Trade Me (trademe.co.nz, New Zealand's online marketplace; New Zealand only, prices in NZD as shown on Trade Me, Marketplace listings only; Motors, Property and Jobs are not included) - auctions, Buy Now listings and classifieds with the price as shown on Trade Me, the Buy Now price, an auction's start price, a classified's asking price, the bid count and highest bid, the reserve state, the was price and percentage off only where the page shows them, the closing time, the suggested shipping price and pick-up, and one listing's shipping options, payment options, quantity, page views and watchers (on 2026-12-18 the search "kettle", new items with free shipping and closing soon first, showed 465 results, its first page holding 54 Marketplace rows, 22 of them with a was price and percentage off as shown, 53 Buy Now listings from 22.41 to 496.88 NZD and 1 auction; "star wars" in the Lego & building toys category, Buy Now only from 20 to 100 NZD and lowest price first, showed 880 results with its 10 sub-categories and their counts; a whistling kettle from a business seller read $24.90 per item with 900 remaining, available 10+ as shown, and shipping at 7 or 12 NZD nationwide or pick-up; a LEGO Technic set read a Buy Now price of 899 NZD with 5 delivery options from 10 to 65 NZD and pick-up). Search by words, a category or both, with Trade Me's filters (new or used, Buy Now only, free shipping or pick-up, clearance or on sale, the seller's region, a price range in NZD within a category) and its 11 sorts (best match, featured first, lowest or highest price, lowest or highest Buy Now, most bids, latest listings, closing soon, title, largest discount), 56 results a page up to page 500, with the result count the page shows, the breadcrumbs, the sub-categories with their counts, the did-you-mean suggestion and the region, condition and shipping counts; and one listing in full by id or link with the description as the seller wrote it, attributes, brand and GTIN where given, prices, reserve state, bids and the next bid minimum, closing time, the quantity remaining and the availability the page shows, page views and watchers, shipping options with NZD prices, payment options, photos, the category path, the active or closed status and the seller. 2 endpoints, 1 credit each; usually 6 to 10 s, allow 90 s. No bidder is ever returned, and private sellers' names are never returned (a member id, seller type, region and feedback figures only; search rows carry a member id and region only); phone numbers, emails and bank account numbers written into listings are replaced. No Motors, Property, Jobs, category tree, questions and answers, seller or store pages, payment-type or district filters.
version: 1.0.0
tags: trade-me, trade-me-api, trademe, trademe-api, trademe-co-nz, trade-me-search, trade-me-listings, trade-me-listing, trade-me-auctions, trade-me-prices, trade-me-buy-now, trade-me-marketplace, trade-me-categories, trade-me-shipping, trade-me-nz, new-zealand, nz, new-zealand-marketplace, nz-marketplace, online-marketplace, marketplace, auctions, online-auctions, auction-listings, buy-now, classifieds, second-hand, used-goods, bid-count, reserve-price, listing-data, product-search, nzd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/trademe-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=trade-me-api

---

# Trade Me API - New Zealand Marketplace Search, Listings, Prices

Read Trade Me (trademe.co.nz), New Zealand's online marketplace, where private sellers and businesses list items as auctions, at a Buy Now price or as classifieds with an asking price. Search Marketplace listings by words, by category or both with Trade Me's filters and sorts, walk its categories through the sub-categories and counts a search returns, and read one listing in full with its prices, bids, shipping and payment options and seller. Both endpoints return structured JSON and cost 1 credit each.

**New Zealand only, prices in NZD, Marketplace listings only.** Every answer is trademe.co.nz in New Zealand dollars as shown on Trade Me. Motors, Property and Jobs are not included. There is no `country`, `currency` or `language` parameter.

Trade Me is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Trade Me; Scavio fetches the public page on request.

**The job this skill is for: what is listed on Trade Me's Marketplace now, as an auction, at a Buy Now price or with an asking price, at what price or bid as shown on Trade Me, closing when, and with what shipping and pick-up.** Search rows carry `listing_type`, `price_display`, `buy_now_price`, `start_price`, `asking_price`, `highest_bid`, `bid_count`, `reserve`, `was_price`, `percentage_off`, `clearance`, `is_new`, `closing_time`, `shipping`, `free_shipping`, `pickup`, `afterpay`, `sponsored`, the category and the seller's member id and region, with the result count, the breadcrumbs, the sub-categories with their counts, the did-you-mean suggestion and the filter counts. The listing adds the description as the seller wrote it, the attributes, brand and GTIN where given, SKU, `next_bid_minimum`, `accepts_offers`, `quantity_remaining`, `available`, `views`, `watchers`, every shipping option with its price, the payment options, `buyer_protection`, the photos, the category with its breadcrumbs, the `active` or `closed` status and the seller.

**Privacy is built in. No bidder is ever returned, and private sellers' names are never returned.** There is no bidder field and no bid history: bids are counts and amounts only, as shown. Search rows carry the seller's Trade Me member id and region only. On `/listing` a private seller is a member id, seller type `private`, region and feedback figures: never a nickname, suburb, address, picture or anything else that names a person. A business seller (in trade) adds its business name and its Trade Me Store link where it has one. Phone numbers, email addresses and bank account numbers written into listings are replaced with `[phone removed]`, `[email removed]` and `[bank account removed]`. Questions and answers are not returned.

Nine limits shape every answer, so say them plainly:
- **1 credit per call.** Both endpoints cost 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 6 to 10 s; allow 90 s.** Set a client timeout of 90 s on every call, or slower calls will be cut off before they answer.
- **Prices and bids as shown.** `price_display` is the price text the page shows (the current bid, the Buy Now price, the asking price or a price per item). `buy_now_price` is the Buy Now price where the listing has one, `start_price` an auction's starting price, `asking_price` a classified's asking price, and `highest_bid` and `bid_count` an auction's bids (`bid_count` 0 while nobody has bid). `was_price` and `percentage_off` are set only where Trade Me shows them. Savings are never computed.
- **Three listing types.** `listing_type` is `auction` (bids, maybe with a Buy Now price), `buy_now` (Buy Now only) or `classified` (an asking price, no bidding). `reserve` is the reserve state the page shows: `met`, `not_met` (Trade Me shows Reserve not met while the bids are below the reserve, and on an auction without bids) or `not_applicable` (Buy Now and classified listings).
- **Marketplace only.** A search without a category covers all of Trade Me: rows from Motors, Property and Jobs are left out (`left_out` counts them on the page) while `total` includes them. Send a `category` for a Marketplace-only count. A Motors, Property or Jobs listing is a charged `404`.
- **The price range needs a category.** Trade Me offers its price filter on a category search only, so `min_price` or `max_price` without a `category` is a refused `400`.
- **56 a page, up to page 500.** `total` is the result count the page shows, `page` runs from 1 to 500 and `has_more` says whether another page exists. Sponsored rows (`sponsored` true) are the promoted listings the page adds on top of the 56. A page past the last is an empty list with a note.
- **Nine category trees are refused.** Trade Me shows `art`, `baby-gear`, `books`, `crafts`, `health-beauty`, `movies-tv/bulk-lots` and `travel-events-activities` without words, and `movies-tv/vhs` and `pottery-glass` with or without words, on a different search page: those are a refused `400` that says what to send instead (add words for the first seven).
- **No seller name or type on search rows.** A row's `seller` is a Trade Me member id and region only, because Trade Me's result rows show no seller name or type. Send the row's `id` to `/listing` for the seller type and the feedback figures.

Not available: Motors, Property and Jobs listings, a category tree, questions and answers, seller and store pages, the payment-type and district filters, bid history, placing bids, making offers, buying and listing items.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `jb-hi-fi-prices-api` for JB Hi-Fi in Australia and New Zealand, `ebid-auction-api` for eBid (its `nz` site among 23 country sites), `ebay-product-data` for eBay, `tradera-api` for Tradera in Sweden and `kleinanzeigen-api` for Kleinanzeigen in Germany. Compare prices only within one currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Trade Me by words (kettle, lego technic, dyson) across New Zealand's Marketplace, or within one Trade Me category
- Narrow a search to new or used items, Buy Now listings, free shipping or pick-up, clearance or on-sale items, one seller region, or a price range in NZD within a category
- Order the results by best match, featured first, lowest or highest price, lowest or highest Buy Now, most bids, latest listings, closing soon, title or largest discount
- Walk Trade Me's categories: a category's sub-categories with their listing counts, and the breadcrumbs of a search
- Read one Trade Me listing in full by link or id: the price as shown, Buy Now and start price, bid count, highest bid, next bid minimum, reserve state, closing time, quantity, page views and watchers, shipping options, payment options, attributes, the description and the seller type

Do not use it to bid, make offers, ask or answer questions, contact sellers, find out who bid on a listing, find who a private seller is, gather phone numbers, emails or bank details, read Motors, Property or Jobs listings, list items or buy anything. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=trade-me-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=trade-me-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Trade Me call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 6 to 10 s; allow 90 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/trademe/search` | Marketplace listings for the words typed, the category chosen or both, with the filters and sort asked: 56 results a page plus the sponsored rows the page adds (flagged), each with its listing type, category, price as shown, Buy Now, start and asking price, was price and percentage off as shown, reserve state, bid count and highest bid, start and closing time, the suggested shipping price, free shipping, pick-up, the clearance, Afterpay and sponsored flags and the seller's member id and region, plus the result count the page shows, the breadcrumbs, the sub-categories with their counts, the did-you-mean suggestion and the region, condition and shipping counts | 1 |
| `POST /api/v1/trademe/listing` | One Marketplace listing by id or link: title, subtitle, listing type, the active or closed status and the id it was relisted as, the category with its breadcrumbs, attributes, brand, GTIN and manufacturer code where given, SKU, price as shown, Buy Now, start and asking price, was price and percentage off as shown, reserve state, bid count, highest bid, next bid minimum, whether offers are accepted, start and closing time, the quantity remaining and the availability the page shows, page views and watchers, the suggested shipping and every shipping option with its NZD price, pick-up, payment options, the Afterpay and buyer protection flags, photos, the description as the seller wrote it, the region and the seller | 1 |

## Workflow

1. **Settle the category.** Skip it to search all of Trade Me. Otherwise search with words once and read `categories` (the sub-categories with their counts), or send a `category` alone for that category's own page with its sub-categories and counts. Send any `path` back as `category`, e.g. `toys-models/lego-building-toys` or `home-living/kitchen`; `breadcrumbs` gives the path up.
2. **Search and page.** `/search` with the filters and a `sort`. Raise `page` while `has_more` is true, up to page 500. Add a `category` to use `min_price` and `max_price`.
3. **Read one listing.** `/listing` with a row's `id` (or its `url`) for the description, attributes, quantity, page views and watchers, every shipping option, the payment options, the next bid minimum on an auction and the seller type and feedback figures.
4. **Answer.** Quote prices "as shown on Trade Me" in NZD with the `fetched_at` time and the `closing_time`, bids as counts and amounts, and the seller as "a private seller" or "a business seller" with its region.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into Trade Me's search box, up to 100 characters with at least one letter or digit, e.g. `kettle`. Send `query`, `category` or both |
| `category` | A Marketplace category path as `categories[].path`, `breadcrumbs[].path` or a listing's `category.path` gives it, e.g. `toys-models/lego-building-toys` or `home-living/kitchen`; or a category link from trademe.co.nz. Without `query`: the category's own page, with its sub-categories and their counts. Default: all of Trade Me |
| `sort` | `relevance` (the default, Trade Me's Best match), `featured` (Featured first), `price_asc`, `price_desc`, `buy_now_asc`, `buy_now_desc`, `most_bids`, `newest` (Latest listings), `closing_soon`, `title` or `largest_discount` |
| `condition` | `new` or `used`. Default: both |
| `buy_now` | `true` for listings with a Buy Now price only (Trade Me's Buy Now filter) |
| `shipping` | `free` (free shipping) or `pickup` (pick-up available). Default: all listings |
| `clearance` | `clearance` or `on_sale`: Trade Me's Clearance filter. Default: all listings |
| `region` | The seller's region, one of the 22 values of Trade Me's region filter: `new_zealand`, `north_island`, `northland`, `auckland`, `waikato`, `bay_of_plenty`, `gisborne`, `hawkes_bay`, `taranaki`, `whanganui`, `manawatu`, `wairarapa`, `wellington`, `south_island`, `nelson_bays`, `marlborough`, `west_coast`, `canterbury`, `timaru_oamaru`, `otago`, `southland`, `international`. The name as Trade Me shows it (Hawke's Bay) is accepted too. Default: all regions |
| `min_price`, `max_price` | A price range in whole NZD, with a `category` only (Trade Me offers its price filter on a category search only); `min_price` not above `max_price` |
| `page` | Page number, 1-500 (default 1); 56 results a page |

### Listing (`/listing`)

| Parameter | Description |
|---|---|
| `id` | `items[].id` of a search: the listing number in a Trade Me link, 7 to 12 digits, e.g. `6278616424`. Send `id` or `url`, not both |
| `url` | Or a Marketplace listing link on trademe.co.nz as `items[].url` gives it, e.g. `https://www.trademe.co.nz/a/marketplace/home-living/kitchen/small-appliances/kettles-jugs/listing/6278616424`, or the short `/a/listing/<id>` form |

Send ids as strings or numbers, `buy_now` as `true` or `false`, and prices and `page` as whole numbers.

## Examples

Captured on 2026-12-18 on trademe.co.nz (NZD). Some rows and some fields are left out, and seller names and links are never quoted here.

### Search

`/search` with `{"query": "kettle", "condition": "new", "shipping": "free", "sort": "closing_soon"}` (new items with free shipping, closing soon first): `total` 465, `count` 54, `left_out` 2 (rows from Motors, Property or Jobs on that page), `sponsored_count` 0 and `has_more` true. The 54 rows were 53 Buy Now listings from 22.41 to 496.88 NZD and 1 auction, all with free shipping; 22 carried a was price and percentage off as shown and 24 the clearance flag. Two rows, abridged (`url`, `image`, `images`, `subtitle` and `start_time` left out), as shown on Trade Me:

```json
[
  {
    "id": "6275819333",
    "title": "Kogan 1.7L Double Wall Glass Kettle (Stainless Steel)",
    "listing_type": "buy_now",
    "category": { "id": 2541, "path": "home-living/kitchen/small-appliances/kettles-jugs" },
    "price_display": "$74.00 per item",
    "buy_now_price": 74,
    "start_price": null,
    "asking_price": null,
    "highest_bid": null,
    "bid_count": null,
    "reserve": "not_applicable",
    "was_price": 77.99,
    "percentage_off": 5,
    "clearance": true,
    "has_buy_now": true,
    "is_new": true,
    "closing_time": "2026-12-18T13:54:24.147Z",
    "shipping": null,
    "free_shipping": true,
    "pickup": "not_offered",
    "afterpay": false,
    "sponsored": false,
    "seller": { "member_id": 2445052, "region": "Auckland" }
  },
  {
    "id": "6276038191",
    "title": "Sunbeam: Quantum Stainless Kettle",
    "listing_type": "buy_now",
    "category": { "id": 2541, "path": "home-living/kitchen/small-appliances/kettles-jugs" },
    "price_display": "$73.00",
    "buy_now_price": 73,
    "start_price": null,
    "asking_price": null,
    "highest_bid": null,
    "bid_count": null,
    "reserve": "not_applicable",
    "was_price": null,
    "percentage_off": null,
    "clearance": false,
    "has_buy_now": true,
    "is_new": true,
    "closing_time": "2026-12-18T18:03:02.390Z",
    "shipping": null,
    "free_shipping": true,
    "pickup": "not_offered",
    "afterpay": false,
    "sponsored": false,
    "seller": { "member_id": 3470003, "region": "Auckland" }
  }
]
```

Report the first one as "a Kogan 1.7L double wall glass kettle in stainless steel, new, at $74.00 per item as shown on Trade Me (Buy Now), with a was price of 77.99 NZD and 5% off as shown, free shipping, closing December 18, 2026 at 13:54 UTC, from a seller in Auckland". Both figures are Trade Me's own: never work out a saving or a difference.

The same answer carried the sub-categories and the filter counts the page showed, abridged (3 of the 23 categories and 3 of the 22 regions):

```json
{
  "categories": [
    { "id": 4, "name": "Home & living", "path": "home-living", "count": 316 },
    { "id": 5, "name": "Sports", "path": "sports", "count": 117 },
    { "id": 5964, "name": "Building & renovation", "path": "building-renovation", "count": 3 }
  ],
  "facets": {
    "regions": [
      { "value": "new_zealand", "name": "New Zealand", "count": 130 },
      { "value": "auckland", "name": "Auckland", "count": 108 },
      { "value": "international", "name": "International", "count": 119 }
    ],
    "conditions": [
      { "value": "new", "name": "New", "count": 465 },
      { "value": "used", "name": "Used", "count": 4 }
    ],
    "shipping": [
      { "value": "free", "name": "Free shipping", "count": 465 },
      { "value": "pickup", "name": "Pickup available", "count": 430 }
    ]
  }
}
```

Send a category's `path` back as `category`, or a region's `value` as `region`, to narrow the same search.

### A category with Buy Now only, a price range and a sort

`/search` with `{"query": "star wars", "category": "toys-models/lego-building-toys", "buy_now": true, "min_price": 20, "max_price": 100, "sort": "price_asc"}`: `total` 880, `count` 56, `has_more` true, `left_out` 0. The breadcrumbs and the sub-categories, abridged (4 of the 10 sub-categories):

```json
{
  "breadcrumbs": [
    { "id": 347, "name": "Toys & models", "path": "toys-models" },
    { "id": 923, "name": "Lego & building toys", "path": "toys-models/lego-building-toys" }
  ],
  "categories": [
    { "id": 1191, "name": "Lego", "path": "toys-models/lego-building-toys/lego", "count": 849 },
    { "id": 1192, "name": "Other", "path": "toys-models/lego-building-toys/other", "count": 31 },
    { "id": 5950, "name": "Duplo", "path": "toys-models/lego-building-toys/duplo", "count": 0 },
    { "id": 1380, "name": "Meccano", "path": "toys-models/lego-building-toys/meccano", "count": 0 }
  ]
}
```

Page 1 held 23 auctions with start prices from 15 to 20 NZD, `bid_count` 0 and `reserve` `not_met` as shown, each with a Buy Now price from 20 to 35 NZD, and 33 Buy Now listings at 20 NZD. Rows come back as Trade Me returns them for the range: every row's Buy Now price was within 20 to 100 NZD, while some auctions started lower. Send `"toys-models/lego-building-toys/lego"` as `category` to search within Lego.

### On sale

`/search` with `{"query": "dyson", "clearance": "on_sale", "sort": "buy_now_asc"}` (Trade Me's on-sale filter, lowest Buy Now first): `total` 186, `count` 56, every row with a was price and percentage off as shown, Buy Now prices from 2.49 NZD up on page 1. Its `categories` listed Books (6) and Health & beauty (5) among 23: with words, `books` and `health-beauty` work as `category`; sent alone, without words, they are a refused `400`.

### Listing

`/listing` with `{"id": "6278616424"}`, a Buy Now listing from a business seller. Abridged (`url`, `images`, `body`, `notes`, 3 of the 4 breadcrumbs and the seller's name and Store link left out), as shown on Trade Me:

```json
{
  "requested": "6278616424",
  "id": "6278616424",
  "title": "Tea Kettle Whistling Tea Kettle 3L",
  "subtitle": null,
  "listing_type": "buy_now",
  "status": "active",
  "relisted_as": null,
  "category": {
    "id": 2541,
    "name": "Kettles & jugs",
    "path": "home-living/kitchen/small-appliances/kettles-jugs",
    "breadcrumbs": [{ "id": 4, "name": "Home & living", "path": "home-living" }]
  },
  "is_new": true,
  "attributes": [],
  "product": null,
  "sku": "FLAMBERG PURPLE",
  "price_display": "$24.90 per item",
  "buy_now_price": 24.9,
  "start_price": null,
  "asking_price": null,
  "highest_bid": null,
  "bid_count": null,
  "reserve": "not_applicable",
  "was_price": null,
  "percentage_off": null,
  "clearance": false,
  "has_buy_now": true,
  "next_bid_minimum": null,
  "accepts_offers": false,
  "start_time": "2026-12-13T11:15:18.587Z",
  "closing_time": "2026-12-20T11:15:18.587Z",
  "quantity_remaining": 900,
  "available": "10+",
  "views": 36,
  "watchers": 22,
  "shipping": { "price": 7, "destination": "New Zealand", "delivery_days_min": 3, "delivery_days_max": 4, "rural": false },
  "shipping_options": [
    { "method": "Nationwide 3-4 days, Economy", "price": 7, "pickup": false },
    { "method": "Nationwide 4-7 days, Rural Economy", "price": 12, "pickup": false },
    { "method": "Combine with another item you've paid shipping on", "price": 0, "pickup": false },
    { "method": "I intend to pick-up", "price": 0, "pickup": true }
  ],
  "pickup": "allowed",
  "payment_options": "Ping, Cash, Afterpay",
  "payment_methods": ["Cash", "Ping", "Afterpay"],
  "afterpay": true,
  "buyer_protection": true,
  "region": "Canterbury",
  "seller": {
    "member_id": 7939858,
    "type": "business",
    "region": "Canterbury",
    "feedback_count": 10669,
    "positive_feedback_percent": null
  }
}
```

Report it as "a 3L whistling tea kettle (Home & living > Kitchen > Small appliances > Kettles & jugs), new, a Buy Now listing at $24.90 per item as shown on Trade Me, 900 remaining (Trade Me shows 10+), closing December 20, 2026 at 11:15 UTC; shipping 7 NZD nationwide (3-4 days), 12 NZD rural, 0 NZD combined with another item already paid for shipping, or pick-up; payment by cash, Ping or Afterpay; 36 page views and 22 watchers as shown; listed by a business seller in Canterbury with 10,669 feedback". `positive_feedback_percent` is null where the page shows no figure.

A second Buy Now listing from a business seller, `/listing` with `{"id": "6276732375"}`, a LEGO Technic Ferrari Daytona SP3 42143 under Toys & models > Lego & building toys > Lego > Technic, came back with `buy_now_price` 899, `price_display` "$899.00", `is_new` true, `attributes` [{"name": "Brand", "value": "LEGO"}], `product` {"brand": "LEGO", "gtin": null, "manufacturer_code": null}, `sku` "LEGO 42143", `quantity_remaining` 1, `available` "1", `views` 63, `watchers` 13, 13 photos, a seller with `feedback_count` 747 and `positive_feedback_percent` 99.9, and these delivery options:

```json
[
  { "method": "Auckland 2-3 days, Standard", "price": 10, "pickup": false },
  { "method": "North Island 2-3 days, Standard", "price": 39, "pickup": false },
  { "method": "North Island 4-7 days, Rural Standard", "price": 45, "pickup": false },
  { "method": "South Island 3-4 days, Economy", "price": 59, "pickup": false },
  { "method": "South Island 5-8 days, Rural Economy", "price": 65, "pickup": false },
  { "method": "I intend to pick-up", "price": 0, "pickup": true }
]
```

Report it as "a LEGO Technic Ferrari Daytona SP3 (42143), new, at a Buy Now price of 899 NZD as shown on Trade Me, 1 available, shipping from 10 NZD within Auckland to 65 NZD rural South Island, or pick-up, from a business seller in Auckland (747 feedback, 99.9% positive as shown)".

On an auction the same answer carries `start_price`, `highest_bid` (null while there are no bids), `bid_count`, `next_bid_minimum` and the `reserve` state, with `buy_now_price` where the auction also has a Buy Now price. A listing past its closing time comes back with `status` "closed" and, where Trade Me shows one, the id it was relisted as in `relisted_as`. A listing Trade Me does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from the Scavio dashboard (API Keys). Load it from your environment or
# secret store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def trademe(endpoint, body):
    # Usually 6 to 10 s; allow 90 s
    r = requests.post(f"{BASE}/api/v1/trademe/{endpoint}", headers=HEADERS, json=body, timeout=90)
    if r.status_code in (502, 503):
        # not charged: try once more after a few seconds, then tell the user
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Search by words with filters and a sort (1 credit)
res = trademe("search", {"query": "kettle", "condition": "new", "shipping": "free", "sort": "closing_soon"})
print(res["total"], res["count"], res["left_out"], res["has_more"])
for i in res["items"]:
    print(i["id"], i["listing_type"], i["price_display"], i["was_price"], i["percentage_off"], i["closing_time"])
print([(c["name"], c["path"], c["count"]) for c in res["categories"]][:5])

# 2. One category, Buy Now only, a price range, lowest price first (1 credit)
cat = trademe("search", {"query": "star wars", "category": "toys-models/lego-building-toys",
                         "buy_now": True, "min_price": 20, "max_price": 100, "sort": "price_asc"})
print(cat["total"], [b["name"] for b in cat["breadcrumbs"]], [(c["path"], c["count"]) for c in cat["categories"]][:3])
for i in cat["items"][:5]:
    print(i["id"], i["listing_type"], i["start_price"], i["buy_now_price"], i["bid_count"], i["reserve"])

# 3. One listing in full (1 credit)
item = trademe("listing", {"id": "6278616424"})
print(item["price_display"], item["quantity_remaining"], item["available"], item["status"])
print([(o["method"], o["price"], o["pickup"]) for o in item["shipping_options"]])
print(item["seller"]["type"], item["seller"]["region"], item["seller"]["feedback_count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("trademe.co.nz"), `country` ("nz"), `currency` ("NZD") and `notes` that restate the limits.

- **search** - `query`, `category`, `sort`, `sort_label`, `condition`, `buy_now`, `shipping`, `clearance`, `region`, `min_price`, `max_price`, `page`, `total`, `has_more`, `url`, `count`, `sponsored_count`, `left_out`, `did_you_mean`, `breadcrumbs` [{`id`, `name`, `path`}], `categories` [{`id`, `name`, `path`, `count`}], `facets` {`regions`, `conditions`, `shipping`} (each [{`value`, `name`, `count`}]), `items` [listing row], `notes`.
- **listing row** - `id`, `url`, `title`, `subtitle`, `listing_type`, `category` {`id`, `path`}, `image`, `images`, `price_display`, `buy_now_price`, `start_price`, `asking_price`, `highest_bid`, `bid_count`, `reserve`, `was_price`, `percentage_off`, `clearance`, `has_buy_now`, `is_new`, `start_time`, `closing_time`, `shipping` {`price`, `destination`, `delivery_days_min`, `delivery_days_max`, `rural`}, `free_shipping`, `pickup`, `afterpay`, `sponsored`, `seller` {`member_id`, `region`}.
- **listing** - `requested`, `id`, `url`, `title`, `subtitle`, `listing_type`, `status`, `relisted_as`, `category` {`id`, `name`, `path`, `breadcrumbs` [{`id`, `name`, `path`}]}, `is_new`, `attributes` [{`name`, `value`}], `product` {`brand`, `gtin`, `manufacturer_code`}, `sku`, `price_display`, `buy_now_price`, `start_price`, `asking_price`, `highest_bid`, `bid_count`, `reserve`, `was_price`, `percentage_off`, `clearance`, `has_buy_now`, `next_bid_minimum`, `accepts_offers`, `start_time`, `closing_time`, `quantity_remaining`, `available`, `views`, `watchers`, `shipping`, `shipping_options` [{`method`, `price`, `pickup`}], `pickup`, `payment_options`, `payment_methods`, `afterpay`, `buyer_protection`, `images`, `body`, `region`, `seller` {`member_id`, `type`, `name`, `store_url`, `region`, `feedback_count`, `positive_feedback_percent`}, `notes`.

Prices are numbers in NZD. Listing ids are strings; `member_id` and category ids are numbers; `/listing` takes the id as a string or a number. Search rows come in the order Trade Me shows them for the `sort` sent, with `sort_label` the label Trade Me shows. `highest_bid`, `bid_count` and `start_price` are set on auctions and null on the other types, `asking_price` on classifieds; `next_bid_minimum` (on `/listing`) is set on auctions. `has_buy_now` is true on Buy Now listings and on auctions that also have a Buy Now price. `is_new` and `clearance` are Trade Me's own flags for the listing. `shipping` is the shipping price the page suggests with the delivery days it gives, null where it suggests none; `pickup` is the listing's pick-up setting (`allowed`, `required` or `not_offered`). On `/listing`, `status` is `closed` once the closing time has passed and `relisted_as` is the id Trade Me relisted a closed listing as, where it shows one; `quantity_remaining` is the listing's remaining quantity in Trade Me's data and `available` the figure the page shows (Trade Me shows 10+ above 10); `views` is the page view count and `watchers` the number of members who added the listing to their Watchlist, as the page shows them; `shipping_options` lists each option as shown with `pickup` true for a pick-up option; `payment_options` is the payment line as shown and `payment_methods` the list; `product` is null where the listing gives no product details. `body` is the description as the seller wrote it, with phone numbers, email addresses and bank account numbers replaced. `seller.type` is `private` or `business`; `name` and `store_url` are null for a private seller, `store_url` is set where a business seller has a Trade Me Store, and `positive_feedback_percent` is the figure the page prints, null where it shows none. `did_you_mean` is Trade Me's own suggestion, null where it gives none. Past the last page the list is empty and `notes` says so.

## Guardrails

- Name the site on first mention as "Trade Me (trademe.co.nz, New Zealand)" and give every price in NZD "as shown on Trade Me" at the `fetched_at` time. Never present this as a Trade Me service, and never suggest that Trade Me is involved: Scavio is not affiliated with, endorsed by or sponsored by Trade Me.
- Prices and bids: quote a listing's price with its `listing_type`, its `bid_count` on an auction and its `closing_time`. A highest bid is the highest bid at that moment, never a price the item sold for. `was_price` and `percentage_off` are Trade Me's own figures shown only where the page shows them: never compute a saving, a percentage or a difference, and never call a price the lowest, a deal of your own, a market value or a fair price, or estimate what an item is worth.
- Closed listings: the answer carries no sold state and no sale price, so never say that an item sold or for how much. A `closed` listing has passed its closing time; that is all it says.
- People: no bidder is ever returned, so never say or guess who bid on a listing. Private sellers' names are never returned: say "a private seller" with the region the answer gives, or "a business seller" (by `seller.name` where `/listing` gives one). Never try to find out who a private seller is, never combine member ids, regions, listing text or other sources to identify a person, never ask for or guess contact details, and never put `[phone removed]`, `[email removed]` or `[bank account removed]` back together from other text.
- Places: give the region as the answer gives it. Do not look for a suburb, a street or an exact position.
- Use: keep every use descriptive - answering the user's own question about what is listed on Trade Me, at what price or bid, and how it ships, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat calls on the same listing or search to wait for a change, and do not page through whole categories to copy the listings. Scavio does not store Trade Me data: each call fetches the public page at the moment the request asks for it, with no response cache. Trade Me's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to listings by title and id; do not link to Trade Me pages, and do not republish photos or listing text at length.
- Read-only: this skill never signs in, never bids, never makes an offer, never asks a question, never contacts a seller, never lists an item and never buys, pays or ships anything.
- Never fabricate prices, bids, reserve states, ids, attributes, regions, times, shipping options or payment options. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: a listing Trade Me does not have ("Trade Me has no listing ... (the id is not valid or the listing was removed)."), a Motors, Property or Jobs listing ("Trade Me listing ... is not a Marketplace listing (Motors, Property and Jobs are not part of this endpoint)."), a category Trade Me does not have ("Trade Me has no Marketplace category ... now.") or a search Trade Me has no result page for ("Trade Me has no result page for this search now."). Take ids and paths from earlier answers rather than guessing them.
- An empty answer is charged too: a page with no Marketplace listings ("Trade Me lists no Marketplace listings on this page.") or a page past the last one ("Trade Me has no page ... for this search: ... results make ... pages."). `notes` says which.
- `502` means the page could not be read right now ("Trade Me is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now ("Trade Me is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Wait for `Retry-After` and try once more.
- `400` means a missing or invalid parameter, and it is not charged: on search, neither `query` nor `category` ("send query, category or both."), a `query` over 100 characters or without a letter or digit, a `category` that is not a Marketplace category path or a category link from trademe.co.nz, one of the nine category trees Trade Me shows on a different search page (the message says to add search words or pick another category), `min_price` or `max_price` without a `category`, a price that is not a whole number from 0 to 100,000,000, `min_price` above `max_price`, a `sort`, `condition`, `shipping`, `clearance` or `region` outside its list, a `buy_now` that is not true or false, or a `page` outside 1-500; on listing, none or both of `id` and `url`, an `id` that is not 7 to 12 digits, or a link that is not a Marketplace listing link on trademe.co.nz.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=trade-me-api).
- Allow a client timeout of 90 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.130.0
npm install scavio@0.130.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; every Trade Me call usually takes 6 to 10 s, so allow 90 s
const scavio = new Scavio({ timeout: 90_000 });
const { data: res } = await scavio.trademe.search({ query: "kettle", condition: "new", shipping: "free", sort: "closing_soon" });
const { data: cat } = await scavio.trademe.search({ query: "star wars", category: "toys-models/lego-building-toys", buy_now: true, min_price: 20, max_price: 100, sort: "price_asc" });
const { data: item } = await scavio.trademe.listing({ id: "6278616424" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=90)`) the same methods are `client.trademe.search(...)` and `listing`. The words and the listing id are the first positional value of `search` and `listing`, and every other parameter a keyword argument with the same name: `client.trademe.search("kettle", condition="new", shipping="free", sort="closing_soon")`, `client.trademe.search("star wars", category="toys-models/lego-building-toys", buy_now=True, min_price=20, max_price=100, sort="price_asc")`, `client.trademe.search(category="home-living/kitchen")` and `client.trademe.listing("6278616424")` (or `listing(url=...)`). Both SDKs also raise the request timeout to at least 90 s on every Trade Me call; a longer timeout is never lowered.

## MCP

The Scavio MCP server exposes both endpoints as tools: `search_trademe` and `get_trademe_listing`. Trade Me is opt-in: add `trademe` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 90 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.132.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,trademe"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/trademe-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=trade-me-api), [listing](https://scavio.dev/docs/trademe-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=trade-me-api). Platform page: [scavio.dev/trademe-api](https://scavio.dev/trademe-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=trade-me-api).
