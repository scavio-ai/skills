---
name: hallmark-ornaments-api
description: Hallmark API for Hallmark (hallmark.com, the US store; USD) - what a Keepsake Ornament, card or gift costs on Hallmark, how many units the site says are available online, and what the Hallmark stores near a place show for it, as shown by Hallmark - the price, a struck price and the site's own discount percent when one is shown, the stock words (In Stock, Pre-Order, Only 2 left), the exact units available online as the site's own figure, the site's labels (Continuing Series, SALE, Keepsake), the delivery estimate, pickup options, final sale and pre-order flags, specs, package size, the average rating and review count (on 2026-12-06 the Sweet Decade 2026 Ornament, item 5QXR8102, showed USD 19.99 "In Stock" with 19,800 units available online as the site's own figure and "Arrives 12/14-12/16"; near Kansas City ZIP 64108 one store showed "Ships to store 12/14-12/16", two "Call for availability" and five "In stock") with keyword search and category, collection, theme, sale and pre-order listings, up to 99 a page, in the site's eight sorts with the site's own filters and their counts (occasion, recipient, character, collection, theme, feature, Keepsake year, ornament series and more) and price bands; Hallmark stores (most are independently owned Gold Crown stores) near a US ZIP or a point, 8 a page, with address, business phone, hours and pickup flags; each store's status for one item as the store picker shows it; product reviews 4 a page in four sorts; search box suggestions; the site menu. 8 endpoints, 1 credit each. US store only, no per-store unit counts, no member pricing, no reviewer names.
version: 1.0.0
tags: hallmark, hallmark-com, hallmark-api, hallmark-ornaments, hallmark-ornaments-api, keepsake-ornaments, hallmark-keepsake-ornaments, keepsake-ornament-api, hallmark-keepsake, hallmark-prices, hallmark-sale, hallmark-search, hallmark-stock, hallmark-online-stock, hallmark-store-availability, hallmark-store-locator, hallmark-gold-crown-stores, hallmark-store-hours, hallmark-reviews, hallmark-cards, christmas-ornaments, ornament-series, greeting-cards, gifts, pre-order, store-availability, store-locator, in-store-pickup, product-search, product-data, product-reviews, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/hallmark-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api
---

# Hallmark Ornaments API - Keepsake Ornament Prices, Online Stock, Store Availability

Read Hallmark (hallmark.com), the US online store of the greeting card and Keepsake Ornament maker: keyword search, category, collection, theme, sale and pre-order listings, one product (an ornament, a card, a gift), the Hallmark stores near a place, what those stores show for one item, the item's reviews, the search box's suggestions and the site menu. All 8 endpoints return structured JSON and cost 1 credit each.

This skill covers the US Hallmark store only, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Hallmark; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs on Hallmark, how many units the site says it can sell online, and what the Hallmark stores near a place show for it, as shown by Hallmark.** Grid rows carry `pid` (the Hallmark item number), `name`, `url`, `price`, `was_price`, `availability`, `units_available_online`, `rating`, `review_count`, `badges`, `highlight` and `product_line`. `/product` adds the site's discount percent, low-stock text, delivery estimate, pickup options, pre-order and final sale flags, order limits, specs and package size. `/store-availability` lists the stores near a US ZIP or a point with the item's status at each, as the store picker shows it.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by Hallmark.** `price` is the price the site shows and `was_price` a struck price shown next to it (null when none is shown). `discount_percent` on `/product` is the site's own figure, given only next to a struck price. `badges` (e.g. SALE), `highlight` (e.g. Continuing Series), `product_line` (e.g. Keepsake) and `promo_message` are the site's own labels. Scavio computes no discount or saving. Member (Hallmark+ / Keepsake Ornament Club) prices are not offered. Report figures "as shown by Hallmark", with the `fetched_at` time.
- **Online units are the site's own figure.** `units_available_online` is the exact number of units the site's own data says it can sell online, and `low_stock_message` its own words (e.g. "Only 19,800 left"), both as given by Hallmark: Scavio never derives or totals them. A grid row and `/product` read at different moments can show different figures.
- **Store availability is the store picker's status, not a count.** `/store-availability` gives each store's status as shown: In stock, Out of stock, Ships to store with its dates, Call for availability, or the site's own low-stock words. The site shows no unit counts per store.
- **Stores are the store picker's own list.** Stores come nearest first, 8 a page (up to 10 pages), inside the radius the site reports (`radius_miles`, 120 on the sample); there is no radius parameter. Most are independently owned Hallmark Gold Crown stores: `name` and `phone` are each store's published business details.
- **Some keywords land elsewhere.** The site sends some keywords (e.g. "keepsake ornament") to a listing page: the answer names it in `redirected_to` and its items are that page's, with your sort, filters and page re-applied. An item number typed as a keyword goes straight to its product: the answer then carries it in `product` ({`pid`, `url`}) and no items.

Not available: per-store unit counts, member pricing, UPC (the item number is Hallmark's own code), reviewer names, hallmark.ca and other countries, price history, e-cards and personalization, orders, carts and checkout.

Why not the official API: Hallmark offers no public developer API for product or store data. This skill reads the public pages of hallmark.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Hallmark by keyword with prices, struck prices, stock words, units available online, ratings and the site's labels
- Browse a Hallmark category, collection, theme, sale or pre-order page (e.g. Keepsake Ornaments), sorted by featured, best sellers, newest, top rated, price, our picks or trending, narrowed by the site's own filters (occasion, recipient, character, collection, theme, feature, Keepsake year, ornament series) or a price band
- Read one Hallmark item by item number: price, discount percent as shown, stock words, units available online, delivery estimate, pickup options, pre-order and final sale flags, order limits, specs and package size
- Find Hallmark stores (Gold Crown stores) near a US ZIP or a point, with address, phone, hours and pickup flags
- Check what the Hallmark stores near a place show for one item (in stock, ships to store, call for availability)
- Read the reviews of a Hallmark item, newest first or by rating or helpfulness
- List the Hallmark menu, or the search box's suggestions for what the user has typed

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Hallmark call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/hallmark/search` | Keyword search: sorted, filtered and paged (up to 99 a page), with total, the site's filters with counts and price bands | 1 |
| `POST /api/v1/hallmark/listing` | The items of one listing page (a category, collection, theme, sale or pre-order page) by path or link, with the same controls | 1 |
| `POST /api/v1/hallmark/product` | One item by item number or link: price, discount percent as shown, stock words, units available online, delivery estimate, pickup options, flags, specs | 1 |
| `POST /api/v1/hallmark/stores` | Hallmark stores near a US ZIP or a point, 8 a page: address, phone, hours, pickup flags | 1 |
| `POST /api/v1/hallmark/store-availability` | One item's status at the stores near a US ZIP or a point, 8 a page, as the store picker shows it | 1 |
| `POST /api/v1/hallmark/reviews` | One item's reviews, 4 a page, in four sorts (no reviewer names) | 1 |
| `POST /api/v1/hallmark/suggestions` | The search box's suggestions: phrases, products, categories, popular searches | 1 |
| `POST /api/v1/hallmark/categories` | The site menu: 8 sections, their groups and links, each with the path to send to listing | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, or `/listing` with a `path` from `/categories` (e.g. `/ornaments/keepsake-ornaments/`, `/sale/`, `/christmas/`), or the `url` of a menu link (its own filters are kept).
2. **Narrow.** Send a facet's `attribute` and one or more of its `options[].value` (the plain text the facet shows) back in `filters`; add a price band's `min_price` / `max_price`, `sort`, `page` and `page_size`.
3. **Read one item.** `/product` with a row's `pid` (the item number, e.g. `5QXR8102`) or `url`.
4. **What nearby stores show.** `/store-availability` with the same `pid` and a US `zip` (or `latitude` and `longitude`); `page` for the next 8 stores.
5. **Reviews and stores.** `/reviews` with the `pid`; `/stores` with a `zip` or a point for addresses, phones and hours.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), suggestions (required) | Keywords or an item number, 1-100 characters, e.g. `keepsake ornament`. On suggestions, what has been typed so far, e.g. `snoopy` |
| `path` | listing (send `path` or `url`) | A listing path as `/categories` gives it, lowercase words and dashes, e.g. `/sale/`, `/christmas/`, `/ornaments/keepsake-ornaments/` (the trailing slash is added when missing) |
| `url` | listing | Or a hallmark.com listing link, e.g. `https://www.hallmark.com/ornaments/keepsake-ornaments/`. Its own filters, price band and sort are kept unless you send your own |
| `sort` | search, listing | `featured`, `best_sellers`, `newest`, `top_rated`, `price_asc`, `price_desc`, `our_picks` or `trending` (the site's eight sorts). Omitted: the site's own default order |
| `page` | search, listing | Page 1-100 |
| `page_size` | search, listing | Items per page, 1-99 (default 99, the site's own page). A page of 99 can take 10 s or more |
| `filters` | search, listing | An object of a facet's `attribute` to one value or an array of values, e.g. `{"keepsakeYear": "2026"}`, `{"recipient": ["For Her", "For Him"]}`. Attributes come from an answer's `facets` and keep the site's spelling, spaces and capitals included (e.g. `occasion`, `recipient`, `characters`, `collections`, `theme`, `feature`, `keepsakeYear`, `seriesCategory`, `Customer Rating`). Send each value as the plain text `options[].value` gives it (e.g. `For Her`); a value with a comma is one value (e.g. `4,5`), never split it. Several values of one attribute match any of them. Up to 8 attributes, up to 10 values each |
| `min_price`, `max_price` | search, listing | A price band in USD, e.g. a `price_bands` entry's `min_price` 10 and `max_price` 20 |
| `pid` | product, store-availability, reviews (send `pid` or `url`) | A Hallmark item number as a string, letters and digits: `items[].pid`, or the code ending a product link, e.g. `"5QXR8102"` |
| `url` | product, store-availability, reviews | Or a hallmark.com product link, e.g. `https://www.hallmark.com/ornaments/keepsake-ornaments/sweet-decade-2026-ornament-5QXR8102.html` |
| `zip` | stores, store-availability (send `zip` or `latitude` and `longitude`) | A 5-digit US ZIP code as a string, e.g. `"64108"`; it is placed at its center point |
| `latitude`, `longitude` | stores, store-availability | Or a point, e.g. `39.085` and `-94.586` |
| `page` | stores, store-availability | Page of 8 stores, 1-10 |
| `sort` | reviews | `newest` (default), `rating_desc`, `rating_asc` or `most_helpful` |
| `page` | reviews | Page of 4 reviews, 1-250 |
| `country` | every endpoint | Optional, `us` only (the default) |

Price bands have their own `min_price` / `max_price` fields: do not send a price inside `filters`. Leave `filters` out rather than sending an empty object.

## Examples

### Search

`/search` with `{"query": "keepsake ornament", "sort": "best_sellers", "page_size": 24}`: `redirected_to` "/ornaments/keepsake-ornaments/", `site_sort` "best_sellers", `total` 585, `count` 24, `has_more` true, 11 facets. The first row, abridged, as shown by Hallmark:

```json
{
  "pid": "5QXR8102",
  "name": "Sweet Decade 2026 Ornament",
  "url": "https://www.hallmark.com/ornaments/keepsake-ornaments/sweet-decade-2026-ornament-5QXR8102.html",
  "price": 19.99,
  "was_price": null,
  "availability": "In Stock",
  "units_available_online": 19999,
  "rating": 5,
  "review_count": 36,
  "badges": [],
  "highlight": "Continuing Series",
  "product_line": "Keepsake",
  "personalization": null,
  "category": "Ornaments",
  "subcategory": "Keepsake Ornaments",
  "promo_message": null
}
```

One facet, with the site's own counts:

```json
{
  "attribute": "keepsakeYear",
  "label": "Shop by Year",
  "options": [
    { "value": "2026", "label": "2026", "count": 407, "selected": false },
    { "value": "2025", "label": "2025", "count": 48, "selected": false },
    { "value": "2024", "label": "2024", "count": 39, "selected": false }
  ]
}
```

Other facets on that answer included `characters`, `collections`, `feature`, `theme`, `seriesCategory` (Continuing Series, First in Series, Last in Series), `availabilityStatement` (e.g. Avail Now, Avail Oct 10) and `buyableChannel` (ship to me, mail to them, store pickup). A search with no matches answers 200 with `total` 0 and no items.

### Listing

`/listing` with `{"path": "/sale/", "page_size": 24}`: `canonical_url` "https://www.hallmark.com/sale/", `site_sort` "featured", `total` 118, `count` 24, 10 facets and 5 price bands. One row, abridged, as shown by Hallmark:

```json
{
  "pid": "5QXI8655",
  "name": "Star Wars: Revenge of the Sith™ Execute Order 66 Ornament With Light and Sound",
  "url": "https://www.hallmark.com/ornaments/keepsake-ornaments/star-wars-revenge-of-the-sith-execute-order-66-ornament-with-light-and-sound-5QXI8655.html",
  "price": 22.49,
  "was_price": 44.99,
  "availability": "In Stock",
  "units_available_online": 408,
  "rating": 4.5,
  "review_count": 11,
  "badges": ["SALE"],
  "highlight": null,
  "product_line": "Keepsake",
  "category": "Ornaments",
  "subcategory": "Keepsake Ornaments"
}
```

The `recipient` facet on that page offered `For Baby`, `For Couple`, `For Her` (66), `For Him` (31) and `For Kids`; one price band, as shown:

```json
{ "label": "$10 - $19.99", "min_price": 10, "max_price": 20, "count": 60, "selected": false }
```

So `/listing` with `{"path": "/sale/", "filters": {"recipient": "For Her"}, "min_price": 10, "max_price": 20}` narrows the same page. A path that is not a listing is a charged `404`.

### Product

`/product` with `{"pid": "5QXR8102"}`. Abridged, as shown by Hallmark:

```json
{
  "requested_pid": "5QXR8102",
  "pid": "5QXR8102",
  "name": "Sweet Decade 2026 Ornament",
  "brand": "Hallmark",
  "category": "Ornaments",
  "subcategory": "Keepsake Ornaments",
  "price": 19.99,
  "was_price": null,
  "discount_percent": null,
  "availability_messages": ["In Stock"],
  "low_stock_message": "Only 19,800 left",
  "availability_statement": "Available Now",
  "units_available_online": 19800,
  "max_qty_allowed": 750,
  "availability_levels": { "in_stock": 750, "pre_order": 0, "back_order": 0, "not_available": 0 },
  "available": true,
  "pre_order": false,
  "final_sale": false,
  "keepsake": true,
  "club_members_only": false,
  "min_order_quantity": 1,
  "max_order_quantity": 100,
  "delivery_options": [
    { "id": "shipToMe", "name": "Shipping", "arrives": "Arrives 12/14–12/16", "disabled": null },
    { "id": "storePickUp", "name": "Store Pickup", "arrives": "Find a store", "disabled": false }
  ],
  "store_pickup_offered": true,
  "highlight": "Continuing Series",
  "product_line": "Keepsake",
  "rating": 5,
  "review_count": 36,
  "specs": [
    { "name": "Dimensions", "value": "3.5 x 2 x 1.5" },
    { "name": "Ornament series", "value": "7th in the Sweet Decade Keepsake Ornament series." },
    { "name": "Item number", "value": "5QXR8102" }
  ],
  "package": { "weight": "0.14", "width": "2.99", "height": "4.02", "depth": "1.73", "unit": "IN" },
  "related_pids": ["5QXR8435"]
}
```

The answer also carries `url`, `currency`, `in_stock_date`, `ready_to_order`, `online`, `coming_soon`, `out_of_stock`, `in_store_only`, `hallmark_plus_exclusive`, `badges`, `personalization` and `images`. `availability_levels` is the site's own split of `max_qty_allowed` units, as given. A dead item number is a charged `404`.

### Stores

`/stores` with `{"zip": "64108"}`: `latitude` 39.085, `longitude` -94.586, `radius_miles` 120, `page_size` 8, `has_more` true, `count` 8. The first store, abridged:

```json
{
  "store_id": "052054",
  "name": "Trudy's Hallmark Shop",
  "address": "2450 Grand Blvd Ste 208",
  "address2": "Crown Center Shopping Center",
  "city": "Kansas City",
  "state": "MO",
  "postal_code": "64108-2516",
  "country": "US",
  "latitude": 39.083107,
  "longitude": -94.582824,
  "distance": "0.2 mi",
  "phone": "(816) 283-0459",
  "hours": [
    { "day": "Mon.", "hours": "09:00am-07:00pm" },
    { "day": "Sun.", "hours": "10:00am-06:00pm" }
  ],
  "store_pickup": true,
  "ship_to_store": true
}
```

(Abridged: `hours` lists seven days.) `name` and `phone` are the store's published business details; several independently owned stores can share one business name. Send `page` 2 for the next 8. A place with no store in range answers 200 with `count` 0.

### Store availability

`/store-availability` with `{"pid": "5QXR8102", "zip": "64108"}`: `count` 8, `has_more` true. Each store row (the fields above) adds `product`, the item's status there as the store picker shows it:

```json
[
  { "name": "Trudy's Hallmark Shop", "distance": "0.2 mi", "product": { "status": "availableSTS", "label": "Ships to store 12/14–12/16", "in_stock": false } },
  { "name": "University Of Kansas Hospital", "distance": "2.0 mi", "product": { "status": "call", "label": "Call for availability", "in_stock": false } },
  { "name": "Trudy's Hallmark Shop", "distance": "7.5 mi", "product": { "status": "instock", "label": "In stock", "in_stock": true } }
]
```

(Abridged rows.) `status` is the site's own code (`instock`, `outofstock`, `availableSTS` = ships to the store, `call` = call the store, or a low-stock code) and `label` its own words. Never a per-store unit count. An item number the store picker does not know gets no answer from it: an uncharged `502`; check the number with `/product`.

### Reviews

`/reviews` with `{"pid": "5QXR8102"}`: `sort` "newest", `page_size` 4, `has_more` true, `count` 4. One review:

```json
{
  "review_id": "1169378",
  "rating": 5,
  "title": "about ornament",
  "text": "I love this ornament I get one every year and I have been collecting them for over 30 years.",
  "date": "12/01/2026",
  "bought_for": "Myself",
  "helpful_votes": 0,
  "unhelpful_votes": 0,
  "photo_count": 0,
  "sweepstakes_entry": false
}
```

`bought_for` is who the reviewer said the item was for, and `sweepstakes_entry` the site's flag for a review written as a sweepstakes entry. Reviewer names are never returned. The average rating and the review count are on `/product`.

### Suggestions

`/suggestions` with `{"query": "snoopy"}`: `count` 3, `phrases` ["snoopy"], `products` [{`pid`, `name`, `url`, `image`, `price`, `was_price`}] (e.g. "Peanuts® Spotlight on Snoopy The Perfect Gift Ornament", `pid` "5QXR8366", USD 20.99 as shown), `categories` [{`name` "Snoopy", `path` "/shop-snoopy/", `url`}], `brands` and the box's own `popular_searches`.

### Categories

`/categories` with `{}`: `section_count` 8 (Holiday Shop, Ornaments, Birthday, Cards, Home & Gifts, Wrap & Bags, Personalize, Brands), `category_count` 272. The Ornaments section, abridged:

```json
{
  "name": "Ornaments",
  "path": "/ornaments/",
  "url": "https://www.hallmark.com/ornaments/",
  "groups": [
    {
      "name": "Collection",
      "links": [
        { "name": "Keepsake Ornaments", "path": "/ornaments/keepsake-ornaments/", "url": "https://www.hallmark.com/ornaments/keepsake-ornaments/", "filters": null },
        { "name": "Keepsake Archives", "path": "/ornaments/keepsake-ornaments/", "url": "https://www.hallmark.com/ornaments/keepsake-ornaments/?prefn1=collections&prefv1=Keepsake+Archives", "filters": { "collections": ["Keepsake Archives"] } }
      ]
    }
  ]
}
```

A link with `filters` is a listing narrowed by the site's own refinement: send its `url` to `/listing` (the filters are kept), or its `path` with its `filters`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def hallmark(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/hallmark/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, best sellers, one Keepsake year (1 credit, allow 180 s)
res = hallmark("search", {"query": "keepsake ornament", "sort": "best_sellers", "page_size": 24, "filters": {"keepsakeYear": "2026"}})["data"]
print(res["total"], res["redirected_to"], [(i["pid"], i["name"], i["price"], i["availability"], i["units_available_online"]) for i in res["items"][:5]])

# 2. The sale page (1 credit; a page of 99 can take 10 s or more)
sale = hallmark("listing", {"path": "/sale/", "sort": "price_asc"})["data"]
print(sale["total"], [(i["name"], i["price"], i["was_price"], i["badges"]) for i in sale["items"][:5]])

# 3. One item (1 credit)
item = hallmark("product", {"pid": "5QXR8102"})["data"]
print(item["name"], item["price"], item["availability_messages"], item["units_available_online"], [d["arrives"] for d in item["delivery_options"]])

# 4. What the stores near a ZIP show for it (1 credit per page of 8)
av = hallmark("store-availability", {"pid": "5QXR8102", "zip": "64108"})["data"]
print([(s["name"], s["city"], s["distance"], s["product"]["label"]) for s in av["stores"]])

# 5. Newest reviews (1 credit per page of 4)
rv = hallmark("reviews", {"pid": "5QXR8102", "sort": "newest"})["data"]
print([(r["rating"], r["title"]) for r in rv["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Hallmark"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `redirected_to`, `product` ({`pid`, `url`} when the keyword goes straight to one product, else null), `filters`, `min_price`, `max_price`, `sort`, `site_sort`, `page`, `page_size`, `total`, `has_more`, `count`, `items` [{`pid`, `name`, `url`, `image`, `price`, `was_price`, `availability`, `units_available_online`, `rating`, `review_count`, `badges`, `highlight`, `product_line`, `personalization`, `category`, `subcategory`, `promo_message`}], `facets` [{`attribute`, `label`, `options` [{`value`, `label`, `count`, `selected`}]}], `price_bands` [{`label`, `min_price`, `max_price`, `count`, `selected`}].
- **listing** - `path`, `redirected_to`, `canonical_url`, and the same grid fields as search.
- **product** - `requested_pid`, `pid`, `name`, `url`, `brand`, `category`, `subcategory`, `price`, `was_price`, `discount_percent`, `availability_messages`, `low_stock_message`, `availability_statement`, `in_stock_date`, `units_available_online`, `max_qty_allowed`, `availability_levels` {`in_stock`, `pre_order`, `back_order`, `not_available`}, `available`, `ready_to_order`, `online`, `pre_order`, `coming_soon`, `out_of_stock`, `in_store_only`, `final_sale`, `keepsake`, `club_members_only`, `hallmark_plus_exclusive`, `min_order_quantity`, `max_order_quantity`, `delivery_options` [{`id`, `name`, `arrives`, `disabled`}], `store_pickup_offered`, `badges`, `highlight`, `product_line`, `personalization`, `rating`, `review_count`, `specs` [{`name`, `value`}], `package` {`weight`, `width`, `height`, `depth`, `unit`}, `related_pids`, `images`.
- **stores** - `zip`, `latitude`, `longitude`, `page`, `radius_miles`, `page_size`, `has_more`, `count`, `stores` [{`store_id`, `name`, `address`, `address2`, `city`, `state`, `postal_code`, `country`, `latitude`, `longitude`, `distance`, `phone`, `hours` [{`day`, `hours`}], `store_pickup`, `ship_to_store`}].
- **store-availability** - `pid`, `zip`, `latitude`, `longitude`, `page`, `radius_miles`, `page_size`, `has_more`, `count`, `stores` [the store rows above, each with `product` {`status`, `label`, `in_stock`}].
- **reviews** - `pid`, `sort`, `page`, `page_size`, `has_more`, `count`, `reviews` [{`review_id`, `rating`, `title`, `text`, `date`, `bought_for`, `helpful_votes`, `unhelpful_votes`, `photo_count`, `sweepstakes_entry`}].
- **suggestions** - `query`, `count`, `phrases`, `products` [{`pid`, `name`, `url`, `image`, `price`, `was_price`}], `categories` [{`name`, `path`, `url`}], `brands`, `popular_searches`.
- **categories** - `section_count`, `category_count`, `categories` [{`name`, `path`, `url`, `groups` [{`name`, `links` [{`name`, `path`, `url`, `filters`}]}]}].

Prices are decimals in USD. `availability` on a grid row is the site's own stock words (e.g. In Stock, Pre-Order, Only 2 left).

## Guardrails

- Name the store "Hallmark (hallmark.com)" on first mention and give every price in USD. This skill covers the US Hallmark store only; do not offer it for hallmark.ca, other countries or other retailers. Never call it an official or Hallmark API, and never suggest that Hallmark is involved: Scavio is not affiliated with or endorsed by Hallmark.
- Prices: every price, struck price, discount percent, badge and label is "as shown by Hallmark" at the `fetched_at` time. Report `price`, `was_price` and `discount_percent` side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain or a saving in your own words. Member prices are not offered.
- Online units: quote `units_available_online` and `low_stock_message` as the site's own figures, one item at a time; never add them up across items or pages, and never present them as a guarantee.
- Store availability: quote each store's `label` exactly as shown. It is a status, never a unit count or a guarantee that a store still has the item; suggest calling the store when it says so.
- Hours: say "as Hallmark lists them".
- Reviews: never name a reviewer (names are not returned); quote review text briefly and attribute it to "a reviewer on hallmark.com".
- Use: keep every use descriptive - answering the user's own question about an item, a listing or a store at the moment they ask. Scavio does not store Hallmark data: each call fetches the public page at the moment the request asks for it, with no response cache. Hallmark's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and item number; do not republish product images, descriptions or reviews at length.
- Never fabricate prices, item numbers, stock words, unit figures, stores or hours. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search and suggestions, a missing `query` or one over 100 characters; on search and listing, a `sort` not in the list, a `page` outside 1-100, a `page_size` outside 1-99, `filters` that are not an object, an attribute that is not a refinement id (a price goes in `min_price` / `max_price`), an attribute given twice, more than 8 attributes or more than 10 values for one, a value containing `|`, a price outside 0-10000, or `min_price` above `max_price`; on listing, neither or both of `path` and `url`, a path that is not a listing path, or a link that is not a hallmark.com listing link; on product, store-availability and reviews, neither `pid` nor `url`, a `pid` that is not an item number, a link that is not a hallmark.com product link, or a `pid` and `url` that name different products; on stores and store-availability, neither or both of `zip` and a point, a `zip` that is not a 5-digit US ZIP string or is not a known ZIP, only one of `latitude` and `longitude`, or a `page` outside 1-10; on reviews, a `sort` not in the list or a `page` outside 1-250; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a dead item number on product or reviews, or a listing path that is not a listing. A search with no matches and a place with no store in range are not errors: they answer 200 with nothing listed.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api).
- `502` and `503` mean the site could not be read right now (including an item number the store picker does not know). They are not charged; a `503` carries `Retry-After`.
- Most calls answer in about 2-9 s; a page of 99 can take 10 s or more. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.hallmark.search({ query: "keepsake ornament", sort: "best_sellers", filters: { keepsakeYear: "2026" } });
const { data: sale } = await scavio.hallmark.listing({ path: "/sale/", page_size: 48 });
const { data: item } = await scavio.hallmark.product({ pid: "5QXR8102" });
const { data: near } = await scavio.hallmark.stores({ zip: "64108" });
const { data: av } = await scavio.hallmark.storeAvailability({ pid: "5QXR8102", zip: "64108" });
const { data: rv } = await scavio.hallmark.reviews({ pid: "5QXR8102", sort: "most_helpful" });
const { data: sug } = await scavio.hallmark.suggestions({ query: "snoopy" });
const { data: menu } = await scavio.hallmark.categories();
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.hallmark.search(...)`, `listing`, `product`, `stores`, `store_availability`, `reviews`, `suggestions` and `categories`, with the same parameter names as keyword arguments: `client.hallmark.search(query="keepsake ornament")`, `client.hallmark.store_availability(pid="5QXR8102", zip="64108")`, `client.hallmark.reviews(pid="5QXR8102", page=2)`.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_hallmark`, `get_hallmark_listing`, `get_hallmark_product`, `get_hallmark_stores`, `get_hallmark_store_availability`, `get_hallmark_reviews`, `get_hallmark_suggestions` and `get_hallmark_categories`. Hallmark is opt-in: add `hallmark` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,hallmark"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/hallmark-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api), [listing](https://scavio.dev/docs/hallmark-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api), [product](https://scavio.dev/docs/hallmark-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api), [stores](https://scavio.dev/docs/hallmark-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api), [store availability](https://scavio.dev/docs/hallmark-store-availability?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api), [reviews](https://scavio.dev/docs/hallmark-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api), [suggestions](https://scavio.dev/docs/hallmark-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api), [categories](https://scavio.dev/docs/hallmark-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api). Platform page: [scavio.dev/hallmark-api](https://scavio.dev/hallmark-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hallmark-ornaments-api).
