---
name: party-city-api
description: Party City API for Party City (partycity.com, the US party supply store - today an online store, US only, USD, with pickup at franchise stores and Party City at Staples shop-in-shops) - what party supplies cost and where an item can be picked up, as shown by Party City - each product's price, the store's own struck-through compare-at price where one is shown, online availability, every variant with its SKU (Party City's item number), UPC where listed, price and availability, and for one variant the franchise stores Party City lists for pickup with the site's own availability text, address and business phone (on 2026-12-06 a search for birthday balloons in the Birthday Party occasion listed 695 results, Modern Birthday Latex Balloons, 15ct showed USD 6, and one variant of a 34in number balloon was listed for pickup at 5 franchise stores, 4 of them "Pickup available, usually ready within 2 hours") with keyword search, 24 a page, sorted by relevance or price with occasion, theme, character, color, material and in-stock filters and facet counts; search suggestions; the 208 published collections with product counts and one collection's products in its own order or one of 8 sorts; Party City at Staples and franchise locations near a ZIP, by state or by city with weekly hours, services and business phone; a product's rating summary and first 5 reviews; the site's current promotions with their own terms and dates. 9 endpoints, 1 credit each. No unit counts, no store prices, no reviewer names.
version: 1.0.0
tags: party-city, partycity, party-city-api, party-city-prices, party-city-products, party-city-store-pickup, party-city-stores, party-city-reviews, party-city-deals, party-city-at-staples, party-supplies, party-supplies-api, balloons, latex-balloons, foil-balloons, number-balloons, party-plates, party-decorations, birthday-party-supplies, costumes, halloween-costumes, store-pickup, store-locator, product-data, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/partycity-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api
---

# Party City API - Party Supplies, Balloons, Prices, Store Pickup, Reviews

Read Party City (partycity.com), the US party supply store: keyword search, search suggestions, one product with every variant, the published collections and one collection's products, which franchise stores list an item for pickup, store locations, a product's reviews and the current promotions. All 9 endpoints return structured JSON and cost 1 credit each.

Party City today is partycity.com: an online store (US only, prices in USD) with pickup at franchise stores and Party City at Staples shop-in-shops. Describe it exactly that way.

**The job this skill is for: what a party supply costs on Party City, and which store lists it for pickup, as shown by Party City.** Search rows carry `product_id`, `variant_id`, `handle`, `title`, `product_type`, `sku` and `price`. `/product` adds every variant with its `id`, `sku`, `barcode`, `price`, `compare_at_price` and `available`. `/pickup` takes one variant and lists the franchise stores Party City shows for its pickup, each with the site's own availability text.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Party City.** `price` is the price the site shows. `compare_at_price` is the store's own struck-through price where one is shown; it is not a discount Scavio computed. `available` is the online availability the site shows, true or false. Report them as "as shown by Party City", with the `fetched_at` time.
- **US only, USD.** partycity.com sells to the US in USD; there is no other market.
- **No unit counts and no store prices.** Neither search, product nor pickup returns how many units there are, and no franchise store has its own price here. `/pickup` gives the site's availability text per store ("Pickup available, usually ready within 2 hours"), not stock.
- **Pickup order carries no meaning.** The site orders the pickup list by the visitor's location, so `stores[].position` on `/pickup` is not a distance or a ranking. Use `/stores` with a ZIP for distances.
- **Stores by ZIP stay inside the ZIP's state.** `/stores` with a `zip` lists the locations of the 3 nearest locator cities in that state within `radius`; locations across a state line are not returned (send that `state`). `distance_mi` is a straight-line distance computed by Scavio.
- **Reviews are the first page only**: the rating summary and the 5 newest reviews, with `has_more` when there are more. They are slow (10 to 40 seconds). Reviewer names, locations and photos are never returned; `image_count` counts a review's photos.

The search reaches about the first 1,000 results of a query; `total` is the count the site states.

Not available: franchise store prices and per-store stock, delivery date estimates, questions and answers, price history, orders, carts and checkout.

Why not the official API: Party City offers no public developer API. This skill reads the public pages of partycity.com and its store locator on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Party City for balloons, plates, decorations, costumes or other party supplies by keyword, with prices and online availability
- Narrow a Party City search by occasion, theme, character, color, material or other facets, sort it by price, or keep only items in stock online
- Read one Party City product: price, struck-through compare-at price, every variant with its SKU, UPC, price and availability
- Check which Party City franchise stores list a product or one variant for pickup
- Find Party City at Staples and franchise locations near a ZIP, in a state or in one city, with address, weekly hours, services and phone
- List Party City's collections (categories, themes, occasions, characters) or the products in one collection, in its own order or sorted
- Read a Party City product's rating summary and newest reviews
- List the promotions Party City currently shows, with their terms and dates

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Party City call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/partycity/search` | Keyword search, 24 a page, with total, facets with counts, sorts and an in-stock filter | 1 |
| `POST /api/v1/partycity/suggestions` | The search box's suggestions: up to 10 products, collections and queries | 1 |
| `POST /api/v1/partycity/product` | One product: price range, compare-at price, availability, description, images, every variant with SKU, UPC, price and availability | 1 |
| `POST /api/v1/partycity/collections` | The published collections (categories, themes, occasions, characters) with product counts | 1 |
| `POST /api/v1/partycity/collection-products` | One collection's products, in its own order (up to 250 a page) or one of 8 sorts | 1 |
| `POST /api/v1/partycity/pickup` | The franchise stores Party City lists for pickup of one variant, with the site's availability text, address and phone | 1 |
| `POST /api/v1/partycity/stores` | Party City at Staples and franchise locations near a ZIP, a state's cities, or one city's locations, with hours, services and phone | 1 |
| `POST /api/v1/partycity/reviews` | A product's rating summary and its 5 newest reviews | 1 |
| `POST /api/v1/partycity/deals` | The promotions the site currently lists, with their terms and validity text | 1 |

## Workflow

1. **Find items.** `/search` with `query`, or `/collections` then `/collection-products` with a collection `handle`. `/suggestions` helps turn a partial word into a query or a collection.
2. **Narrow.** On `/search`, read `facets` for the filter keys and values this search offers and send `filters` (facet key to one value or up to 5 values), `in_stock`, `sort` and `page`. Page while `has_more` is true.
3. **Read one product.** `/product` with `handle` (a row's `handle`) or a product `url`. Its `variants[].id` feeds `/pickup`.
4. **Check pickup.** `/pickup` with a `variant_id`, or a `handle` or `url` with the variant's `sku` (without `sku`, the first variant).
5. **Find stores.** `/stores` with a `zip` (and `radius`), a `state` (its cities), a `state` and `city`, or a store locator `url`.
6. **Reviews and promotions.** `/reviews` with the product `handle` (allow a long client timeout); `/deals` with an empty body.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords as typed in the search box, 1-200 characters, e.g. `birthday balloons` |
| `page` | search | Page 1-42, 24 a page |
| `sort` | search | `relevance` (default), `price_asc` or `price_desc` |
| `in_stock` | search | `true`: only products the site shows as in stock online |
| `filters` | search | An object of facet key to one value or up to 5 values, up to 6 keys, both from an answer's `facets` (`facets[].key` and `facets[].options[].value`), e.g. `{"occasion": "Birthday Party"}`. Keys include `occasion`, `themes`, `characters`, `birthday_themes`, `milestone_birthday`, `holidays`, `guest_count`, `balloons_by_type`, `product_category`, `product_type`, `gender`, `sport`, `accessories`, `color`, `material`. Some values are numbers as strings (color `1` is Black) |
| `query` | suggestions (required) | What has been typed so far, 1-100 characters, e.g. `balloon` |
| `limit` | suggestions | Suggestions per type, 1-10 (default 10) |
| `handle` | product, reviews (send `handle` or `url`) | A product handle as in its link (`/products/<handle>`), e.g. `modern-birthday-latex-balloons-15ct` |
| `url` | product, reviews, pickup | A Party City product link, e.g. `https://www.partycity.com/products/modern-birthday-latex-balloons-15ct` |
| `page`, `limit` | collections | `page` 1-100; `limit` 1-250 collections a page (default 250: every collection in one answer) |
| `handle` | collection-products (required) | A collection handle (`collections[].handle`), e.g. `balloons` |
| `sort` | collection-products | `manual`, `best-selling`, `title-ascending`, `title-descending`, `price-ascending`, `price-descending`, `created-ascending`, `created-descending`. Without it: the collection's default order |
| `page`, `limit` | collection-products | `page` 1-100; `limit` 1-250 rows a page (default 50), without `sort` only. With `sort` the site's own page size applies (36 when measured) |
| `variant_id` | pickup (send `variant_id`, or `handle` / `url`) | A variant id: `variants[].id` of `/product`, or `variant_id` of a search row, e.g. `52439124738327` |
| `handle` | pickup | A product handle instead of `variant_id` |
| `sku` | pickup | With `handle` or `url`: the variant's `sku` (`variants[].sku`), e.g. `AM1100055-19-NS`. Default: the first variant |
| `zip` | stores (send one of `zip`, `state`, `url`) | A 5-digit US ZIP code, e.g. `75201` |
| `radius` | stores | With `zip`: miles, `10`, `25`, `50` (default) or `100` |
| `state` | stores | A 2-letter US state: its cities. With `city`: that city's locations |
| `city` | stores | With `state`: a city name as the store locator lists it, e.g. `Dallas` |
| `url` | stores | A store locator state, city or store page (a store page answers that one location), e.g. `https://stores.partycity.com/us/tx/dallas/` |
| (none) | deals | Send an empty body `{}` |

## Examples

### Search

`/search` with `{"query": "birthday balloons", "filters": {"occasion": "Birthday Party"}}`: `total` 695, 24 rows on page 1, `has_more` true, 16 facets (among them Product Category, Occasion, Themes, Characters, Color, Milestone Birthday, Guest Count, Balloons By Type, Material). One row, as shown by Party City:

```json
{
  "position": 1,
  "product_id": "10232965529879",
  "variant_id": "52438319005975",
  "handle": "black-gold-white-better-with-age-birthday-latex-balloons-12in-15ct",
  "title": "Black, Gold & White Better With Age Birthday Latex Balloons, 12in, 15ct",
  "variant_title": null,
  "vendor": "Party City",
  "product_type": "Balloons",
  "sku": "AM111256",
  "price": 6,
  "currency": "USD",
  "url": "https://www.partycity.com/products/black-gold-white-better-with-age-birthday-latex-balloons-12in-15ct"
}
```

Each facet option carries `value`, `label`, `count` and `selected`; the Occasion facet showed Birthday Party with 695 and selected true.

### Suggestions

`/suggestions` with `{"query": "plate"}`: 4 products (for example Plastic Dinner Plates, 10.25in, Assorted Colors, Multiple Counts, `price_min` 5.99 and `price_max` 16), 1 collection (Party Plates for Every Celebration) and 5 queries (plate plates, plate, plate 5 inch, plate 9in, plate black and gold). Suggestions match mostly on titles, so they are narrower than search.

### Product

`/product` with `{"handle": "modern-birthday-latex-balloons-15ct"}`. Abridged, as shown by Party City:

```json
{
  "requested_handle": "modern-birthday-latex-balloons-15ct",
  "product": {
    "id": "10232974868759",
    "handle": "modern-birthday-latex-balloons-15ct",
    "title": "Modern Birthday Latex Balloons, 15ct",
    "vendor": "Party City",
    "product_type": "Balloons",
    "available": true,
    "currency": "USD",
    "price_min": 6,
    "price_max": 6,
    "compare_at_price_min": null,
    "compare_at_price_max": null,
    "variant_count": 1,
    "variants": [
      { "id": "52438336995607", "title": "Default Title", "sku": "AM111402-PC", "barcode": "192937557624", "available": true, "price": 6, "compare_at_price": null, "currency": "USD", "requires_shipping": true, "taxable": true }
    ]
  }
}
```

`sku` is Party City's item number and `barcode` the UPC where the store lists one. `description` holds the product text as plain text.

### Collections

`/collections` with `{}`: 208 collections in one answer, `has_more` false, among them Balloons (`balloons`, `products_count` 917), Adult Costumes (`adult-halloween-costumes`, 1181) and Party Plates for Every Celebration (`party-plates-for-every-celebration`, 330). `products_count` is the store's own figure and can be higher than what the collection lists.

`/collection-products` with `{"handle": "balloons", "sort": "price-ascending"}`: 36 rows on page 1, `has_more` true, starting with Adhesive Balloons Tabs, 0.5in, 100pc at USD 1 and Flower Balloon Clip at USD 1. A sorted list is the site's own collection page; ask the next page until one comes back empty. Without `sort`, rows are the collection's default order with every variant.

### Pickup

`/pickup` with `{"handle": "34in-number-balloon"}` (the 34in Number (0-9) Balloon, Assorted Colors, 92 variants; without `sku` the first variant, Color: White Gold, Number: 0): `pickup_offered` true, `count` 5. Abridged:

```json
{
  "variant_id": "52439124738327",
  "sku": "AM1100055-19-NS",
  "variant_text": "Color: White Gold, Number: 0",
  "pickup_offered": true,
  "count": 5,
  "stores": [
    { "position": 1, "name": "Balcones Woods", "pickup_available": true, "availability_text": "Pickup available, usually ready within 2 hours", "address_lines": ["11150 Research Boulevard"], "city": "Austin", "state": "TX", "postal_code": "78759", "country": "US", "phone": "+15123438181" },
    { "position": 3, "name": "Deerbrook Marketplace", "pickup_available": null, "availability_text": null, "address_lines": ["20542 U.S. 59"], "city": "Humble", "state": "TX", "postal_code": "77338", "country": "US", "phone": "+12813187413" }
  ]
}
```

Four of the five stores showed "Pickup available, usually ready within 2 hours"; one showed no availability text, so `pickup_available` is null there. No unit counts and no store prices are shown.

### Stores

`/stores` with `{"zip": "75201", "radius": 25}`: 5 locations in Texas, nearest first, all Party City at Staples shop-in-shops. The first, abridged:

```json
{
  "store_id": "S1750",
  "name": "Party City at Staples Dallas",
  "listing_name": "Party City at Staples",
  "store_types": ["Party City", "Party City in Staples"],
  "address_lines": ["4351 Dallas Ft Worth Tpke"],
  "city": "Dallas",
  "state": "TX",
  "postal_code": "75211",
  "phone": "(214) 905-6135",
  "hours": [{ "day": "Monday", "open": "09:00", "close": "19:00" }, { "day": "Sunday", "open": "11:00", "close": "17:00" }],
  "hours_note": "Open during business hours. Please call the store for today’s hours.",
  "services": ["Halloween Costumes", "In-Store Shopping", "Print Services", "Helium"],
  "open_date": "2026-03-02",
  "distance_mi": 5.9
}
```

Hours are the weekly hours the locator publishes, 24-hour clock, local time.

### Reviews and deals

`/reviews` with `{"handle": "34in-number-balloon"}`: `review_count` 4, `average_rating` 3, `star_distribution` {"1": 1, "2": 0, "3": 2, "4": 0, "5": 1}, `has_more` false, and the 4 reviews (rating, title, text, date, verified-buyer and incentivized flags, votes, the variant reviewed, `image_count` and Party City's reply where there is one), with no reviewer names.

`/deals` with `{}`: 3 promotions, among them "25% Off Select Disney Descendants" with `valid_text` "Offer valid from November 9, 2026 through December 31, 2026, at 11:59 PM EST." and "Free Shipping on $50+" (`valid_text` null: the terms state no dates). Terms and dates are the site's own words.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def partycity(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/partycity/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Party City (1 credit)
res = partycity("search", {"query": "birthday balloons", "filters": {"occasion": "Birthday Party"}})["data"]
print(res["total"], [(p["handle"], p["title"], p["price"]) for p in res["products"][:5]])

# 2. One product with its variants (1 credit)
p = partycity("product", {"handle": res["products"][0]["handle"]})["data"]["product"]
print(p["title"], p["price_min"], [(v["id"], v["sku"], v["price"], v["available"]) for v in p["variants"]])

# 3. Which franchise stores list the first variant for pickup (1 credit)
pick = partycity("pickup", {"variant_id": p["variants"][0]["id"]})["data"]
print(pick["pickup_offered"], [(s["name"], s["city"], s["availability_text"]) for s in pick["stores"]])

# 4. Locations near a ZIP (1 credit)
st = partycity("stores", {"zip": "75201", "radius": 25})["data"]
print(st["count"], [(s["name"], s["city"], s["distance_mi"]) for s in st["stores"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `notes` that restate the limits.

- **search** - `query`, `page`, `page_size`, `sort`, `in_stock`, `filters` [{`key`, `value`}], `total`, `count`, `has_more`, `products` [{`position`, `product_id`, `variant_id`, `handle`, `title`, `variant_title`, `vendor`, `product_type`, `sku`, `price`, `currency`, `image`, `url`}], `facets` [{`key`, `label`, `options` [{`value`, `label`, `count`, `selected`}]}].
- **suggestions** - `query`, `limit`, `count`, `products` [{`position`, `id`, `handle`, `title`, `vendor`, `product_type`, `available`, `price`, `price_min`, `price_max`, `compare_at_price_min`, `compare_at_price_max`, `image`, `url`}], `collections` [{`position`, `id`, `handle`, `title`, `url`}], `queries` [{`position`, `text`}].
- **product** - `requested_handle`, `product` {`id`, `handle`, `title`, `url`, `vendor`, `product_type`, `tags`, `description`, `available`, `currency`, `price_min`, `price_max`, `compare_at_price_min`, `compare_at_price_max`, `created_at`, `published_at`, `updated_at`, `options`, `images` [{`src`, `width`, `height`, `alt`}], `variant_count`, `variants` [{`id`, `title`, `options`, `sku`, `barcode`, `available`, `price`, `compare_at_price`, `currency`, `weight`, `weight_unit`, `grams`, `requires_shipping`, `taxable`, `quantity_rule`, `image_id`}]}.
- **collections** - `page`, `limit`, `count`, `has_more`, `collections` [{`position`, `id`, `handle`, `title`, `url`, `description`, `products_count`, `published_at`, `updated_at`, `image`}].
- **collection-products** - `handle`, `collection` {`id`, `title`}, `order`, `page`, `page_size`, `count`, `has_more`, `products`. With `sort`: rows as in search. Without `sort`: full rows [{`position`, `id`, `handle`, `title`, `vendor`, `product_type`, `tags`, `url`, `available`, `currency`, `price_min`, `price_max`, `compare_at_price_min`, `compare_at_price_max`, `published_at`, `created_at`, `updated_at`, `image`, `image_count`, `options`, `variant_count`, `variants` [{`id`, `title`, `options`, `sku`, `available`, `price`, `compare_at_price`, `grams`, `requires_shipping`, `taxable`}]}].
- **pickup** - `variant_id`, `handle`, `sku`, `product_title`, `variant_text`, `pickup_offered`, `count`, `stores` [{`position`, `name`, `pickup_available`, `availability_text`, `address_lines`, `city`, `state`, `postal_code`, `country`, `phone`}].
- **stores** - by `zip`: `zip`, `state`, `radius_mi`, `count`, `stores` [{`store_id`, `name`, `listing_name`, `store_types`, `address_lines`, `city`, `state`, `postal_code`, `country`, `latitude`, `longitude`, `phone`, `hours` [{`day`, `open`, `close`}], `hours_note`, `services`, `open_date`, `url`, `distance_mi`}]; by `state`: `state`, `count`, `cities` [{`name`, `city`, `url`, `latitude`, `longitude`}]; by `state` and `city` or a locator city `url`: `state`, `city`, `count`, `stores` (without `distance_mi`); a store page `url` answers that one location in the same shape.
- **reviews** - `handle`, `product_id`, `review_count`, `average_rating`, `star_distribution`, `page`, `per_page`, `has_more`, `count`, `reviews` [{`position`, `review_id`, `rating`, `title`, `text`, `created_at`, `verified_buyer`, `incentivized`, `votes_up`, `votes_down`, `variant`, `image_count`, `language`, `store_reply` {`text`, `created_at`}}].
- **deals** - `count`, `deals` [{`position`, `title`, `terms`, `valid_text`, `links` [{`text`, `collection_handle`, `url`}]}].

Prices are decimals in USD. `availability_text`, `hours_note`, deal `terms` and `valid_text` are the site's own words.

## Guardrails

- Name the store "Party City (partycity.com)" on first mention and give every price in USD. Describe it as an online store with pickup at franchise stores and Party City at Staples shop-in-shops; never describe it as a chain of hundreds of its own stores, and never give a store count beyond what `/stores` or `/pickup` returned.
- Prices: `price`, `compare_at_price`, availability, ratings and counts are "as shown by Party City" at the `fetched_at` time. Never compute a discount, saving or "real" price from `compare_at_price` or a promotion, never apply a promotion to a price yourself, and never call an item the cheapest, a bargain or a deal beyond the site's own words.
- Pickup: report pickup only as `/pickup` shows it, store by store, with the site's `availability_text`. Never turn it into unit counts or stock levels, never quote a store price, and never treat the list order as nearest-first.
- Reviews: never try to identify a reviewer. Quote a review's rating and title; summarize text rather than republishing it.
- Use: keep every use descriptive - answering the user's own question about an item, a collection, a store or a promotion at the moment they ask. Party City's terms of use (section 6.4.8) prohibit using "any robot, spider, scraper or other automated means to access the Site for any purpose without our express written permission". Do not store the answers, build a collection of products, prices or reviews from them, republish or resell them, track prices or availability over time, or feed them into any model or dataset. Scavio does not store Party City data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to products by title and `handle`; do not republish photos, product descriptions or review text.
- Never fabricate prices, ids, SKUs, availability, store details, ratings or counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: neither or both of `handle` and `url`; a `url` that is not a Party City product link (or, on stores, not a store locator state, city or store page); a `filters` key that is not a facet key, more than 6 keys or more than 5 values for one key, or a color name where the facet gives a number; a `sort` not in the list; `limit` with `sort` on collection-products; a `page` out of range; on pickup, neither or more than one of `variant_id` and `handle` / `url`, `sku` without `handle` or `url`, a `variant_id` that is not digits; on stores, not exactly one of `zip`, `state`, `url`, `city` without `state`, `radius` without `zip`, a `radius` other than 10, 25, 50 or 100, a `state` that is not 2 letters, or a `zip` outside the states the store locator lists.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product handle, an unknown collection, a variant or `sku` the product does not have, or a state or city the store locator does not list.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- A variant no franchise store offers for pickup returns `pickup_offered` false and an empty `stores` list (charged, not an error). A ZIP with no location within `radius` in its state returns `count` 0.
- Search answers in 4-10 seconds, product, suggestions, pickup and deals in 1-6 seconds; `/collection-products` takes 2-15 seconds, `/stores` 3-15 seconds and `/reviews` 10-40 seconds. Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.partycity.search({ query: "birthday balloons", filters: { occasion: "Birthday Party" } });
const { data: item } = await scavio.partycity.product({ handle: "modern-birthday-latex-balloons-15ct" });
const { data: pick } = await scavio.partycity.pickup({ variant_id: "52439124738327" });
const { data: near } = await scavio.partycity.stores({ zip: "75201", radius: 25 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.partycity.search(...)`, `suggestions`, `product`, `collections`, `collection_products`, `pickup`, `stores`, `reviews` and `deals`, with the same parameter names as keyword arguments (in JavaScript, `collectionProducts`).

## MCP

The Scavio MCP server exposes all 9 endpoints as tools: `search_partycity`, `get_partycity_suggestions`, `get_partycity_product`, `get_partycity_collections`, `get_partycity_collection_products`, `get_partycity_pickup`, `get_partycity_stores`, `get_partycity_reviews` and `get_partycity_deals`. Party City is opt-in: add `partycity` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,partycity"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/partycity-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [suggestions](https://scavio.dev/docs/partycity-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [product](https://scavio.dev/docs/partycity-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [collections](https://scavio.dev/docs/partycity-collections?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [collection products](https://scavio.dev/docs/partycity-collection-products?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [pickup](https://scavio.dev/docs/partycity-pickup?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [stores](https://scavio.dev/docs/partycity-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [reviews](https://scavio.dev/docs/partycity-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api), [deals](https://scavio.dev/docs/partycity-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api). Platform page: [scavio.dev/partycity-api](https://scavio.dev/partycity-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=party-city-api).
