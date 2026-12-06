---
name: build-a-bear-api
description: Build-A-Bear API for Build-A-Bear Workshop (buildabear.com, the US store; USD) - what a stuffed animal, outfit or gift set costs on Build-A-Bear and which workshops near a place have it, as shown by Build-A-Bear - the price, a struck list price when one is shown, the site's own badges (Online Exclusive, Sold Out) and promotion text (Build-Your-Gift for $30!), the online stock words and flags, whether it can be picked up in a workshop, the order limits, UPC, color, friend height, the parts and prices of a gift set, the average rating, breadcrumbs, the page's FAQs and images (on 2026-12-06 the Disney Stitch Plush, pid 028682, showed USD 42 "In Stock" with in-store pickup, and 13 of the 15 workshops within 30 miles of New York ZIP 10001 listed it as in stock; the Moodicorn Unicorn Plush Gift Set, pid 35078_35060, showed USD 49.50 "Sold Out" with its two parts at USD 36 and USD 13.50) with keyword search and category, character, collection, new-arrival and sale listings, up to 48 a page, in the site's six sorts with the site's own filters (stuffed animal type, character, collection, size, color, occasion, interest and more) and price bands; workshops near a US ZIP or a point within 15, 30 or 50 miles with address, phone, hours as the site lists them and the build party flag; search box suggestions; the site menu. 7 endpoints, 1 credit each. US store only, workshop availability is yes or no (no unit counts), reviews are not available.
version: 1.0.0
tags: build-a-bear, buildabear, buildabear-com, build-a-bear-workshop, build-a-bear-api, buildabear-api, build-a-bear-prices, build-a-bear-sale, build-a-bear-search, build-a-bear-stock, build-a-bear-store-availability, build-a-bear-store-locator, build-a-bear-workshop-hours, build-a-bear-gift-sets, stuffed-animals, plush, teddy-bears, plush-clothing, plush-accessories, gift-sets, store-availability, store-locator, in-store-pickup, toy-prices, toys, gifts, product-search, product-data, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/buildabear-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api
---

# Build-A-Bear API - buildabear.com Prices, Workshop Availability, Stores

Read Build-A-Bear Workshop (buildabear.com), the US online store of the make-your-own stuffed animal chain: keyword search, category, character, collection, new-arrival and sale listings, one product (a stuffed animal, an outfit, an accessory or a gift set), the workshops near a place, which of those workshops have one product, the search box's suggestions and the site menu. All 7 endpoints return structured JSON and cost 1 credit each.

This skill covers the US Build-A-Bear store only, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Build-A-Bear Workshop; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs on Build-A-Bear, whether it can be ordered online, and which workshops near a place have it, as shown by Build-A-Bear.** Grid rows carry `pid`, `name`, `url`, `price`, `was_price`, `in_stock`, `badges` and `promo_message`. `/product` adds the stock words and flags, in-store pickup flags, order limits, UPC, color, friend height, a gift set's parts with their own prices, the promotions that apply, the average rating, breadcrumbs, the page's FAQs and images. `/store-availability` lists the workshops near a US ZIP or a point that have the item, and the ones that do not.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by Build-A-Bear.** `price` is the price the site shows (null where it shows none, e.g. a gift card) and `was_price` a struck list price shown next to it (null when none is shown; sale items often show a promotion text instead). `badges`, `badge`, `promo_message` and `promotions` are the site's own labels and offers: Scavio never applies one to a price and computes no discount or saving. Report figures "as shown by Build-A-Bear", with the `fetched_at` time.
- **Workshop availability is yes or no only.** `/store-availability` says which workshops near the point have the item (checked for a quantity of 1), as the site's store picker shows it. The site shows no unit counts, online or in a workshop. A workshop listed as having it may still sell out.
- **Workshop hours are the dated list the site shows.** `hours` is a list of days with dates as given (e.g. "Sun, Nov 29th: 10:00AM-6:00PM"); the site's list can lag and show the past week's dates, so read it as the workshop's usual hours by weekday.
- **Some keywords land on a listing.** The site sends some keywords (a character or collection) to its listing page. The answer then names it in `redirected_to` and its items are that page's, with your sort, filters and page re-applied. A keyword that goes straight to one product returns it in `product`.
- **The US store's workshop finder also lists Canadian workshops.** They are returned as listed, each with its own `country`. Prices are always the US online store's, in USD.

Not available: reviews (reviews are not available; `rating` on `/product` is the average only), unit counts, other countries' Build-A-Bear stores, price history, parties and bookings, orders, carts and checkout.

Why not the official API: Build-A-Bear offers no public developer API for product or store data. This skill reads the public pages of buildabear.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Build-A-Bear by keyword with prices, struck list prices, badges, promotion text and stock flags
- Browse a Build-A-Bear category, character, collection, new-arrival or sale page, sorted by best match, best sellers, newest, name or price, narrowed by the site's own filters (stuffed animal type, character, collection, size, color, occasion, interest, gift sets) or a price band
- Read one Build-A-Bear product or gift set: price, stock words, in-store pickup flags, order limits, UPC, color, friend height, a gift set's parts, promotions, average rating and FAQs
- Find Build-A-Bear Workshop locations near a US ZIP or a point, with address, phone, hours and the build party flag
- Check which Build-A-Bear workshops near a place have a product in stock (yes or no)
- List the Build-A-Bear menu, or the search box's suggestions for what the user has typed

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Build-A-Bear call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/buildabear/search` | Keyword search: sorted, filtered and paged (up to 48 a page), with total, the site's filters and price bands | 1 |
| `POST /api/v1/buildabear/listing` | The items of one listing page (a category, character or collection page, new arrivals or sale) by path or link, with the same controls | 1 |
| `POST /api/v1/buildabear/product` | One product or gift set by id or link: price, stock words and flags, pickup flags, order limits, UPC, gift set parts, promotions, average rating, FAQs, images | 1 |
| `POST /api/v1/buildabear/stores` | Workshops near a US ZIP or a point: address, phone, hours as listed, build party flag | 1 |
| `POST /api/v1/buildabear/store-availability` | Which workshops near a US ZIP or a point have one product: yes or no per workshop | 1 |
| `POST /api/v1/buildabear/suggestions` | The search box's suggestions: a did-you-mean spelling and top products | 1 |
| `POST /api/v1/buildabear/categories` | The site menu: 8 sections and their categories, each with the path to send to listing | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, or `/listing` with a `path` from `/categories` (e.g. `/stuffed-animals`, `/sale`, `/new-arrivals`, `/stuffed-animals/shop-by-character/stitch`).
2. **Narrow.** Send a facet's `attribute` and one or more of its `options[].value` back in `filters`; add a price band's `min_price` / `max_price`, `sort`, `page` and `page_size`.
3. **Read one product.** `/product` with a row's `pid` (keep the leading zeros) or `url`. A gift set id joins its parts' ids with underscores.
4. **Find a workshop that has it.** `/store-availability` with the same `pid` and a US `zip` (or `latitude` and `longitude`), optionally a `radius`.
5. **Workshop details.** `/stores` with a `zip` or a point for addresses, phones and hours.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), suggestions (required) | Keywords, 1-100 characters, e.g. `unicorn`. On suggestions, what has been typed so far, e.g. `poke` |
| `path` | listing (send `path` or `url`) | A listing path as `/categories` gives it, e.g. `/stuffed-animals`, `/sale`, `/new-arrivals`, `/stuffed-animals/shop-by-character/stitch` |
| `url` | listing | Or a buildabear.com listing link, e.g. `https://www.buildabear.com/sale`. Its own filters, price band and sort are kept unless you send your own |
| `sort` | search, listing | `best_match`, `best_sellers`, `newest`, `alphabetical`, `price_desc` or `price_asc` (the site's six sorts). Omitted: the site's own default order |
| `page` | search, listing | Page 1-100 |
| `page_size` | search, listing | Items per page, 1-48 (default 12, the site's own page). A page of 48 can take 20 s or more |
| `filters` | search, listing | An object of a facet's `attribute` to one value or an array of values, e.g. `{"filtersCharacters": "Stitch"}`, `{"color": ["Pink", "Blue"]}`. Attributes and values come from an answer's `facets` (e.g. `filtersAnimal`, `filtersCharacters`, `filtersCollections`, `filtersPlushSize`, `color`, `filtersOccasion`, `filtersInterest`, `groupingType`). Several values of one attribute match any of them; a value with a comma is one value, never split it. Up to 8 attributes, up to 10 values each |
| `min_price`, `max_price` | search, listing | A price band in USD, e.g. a `price_bands` entry's `min_price` 10 and `max_price` 15 |
| `pid` | product, store-availability (send `pid` or `url`) | A Build-A-Bear product id as a string, keeping the leading zeros: `items[].pid`, or the id ending a product link, e.g. `"028682"`. A gift set id joins several ids with underscores, e.g. `"35078_35060"` |
| `url` | product, store-availability | Or a buildabear.com product link, e.g. `https://www.buildabear.com/disney-stitch-plush/028682.html` |
| `zip` | stores, store-availability (send `zip` or `latitude` and `longitude`) | A 5-digit US ZIP code as a string, e.g. `"63103"`; it is placed at its center point |
| `latitude`, `longitude` | stores, store-availability | Or a point, e.g. `43.6532` and `-79.3832` for Toronto (for a place outside the US) |
| `radius` | stores, store-availability | Miles: `15`, `30` (default) or `50`, the store picker's own options |
| `country` | every endpoint | Optional, `us` only (the default) |

Price bands have their own `min_price` / `max_price` fields: do not send a price inside `filters`. Leave `filters` out rather than sending an empty object.

## Examples

### Search

`/search` with `{"query": "stitch", "sort": "price_asc"}`: `redirected_to` "/stuffed-animals/shop-by-character/stitch", `site_sort` "price_asc", `total` 27, `page_size` 12, `count` 12, `has_more` true, 13 facets and 3 price bands. The first row, abridged, as shown by Build-A-Bear:

```json
{
  "pid": "035663",
  "name": "Disney's Stitch 6-in-1 Sound",
  "url": "https://www.buildabear.com/disneys-stitch-6-in-1-sound/035663.html",
  "price": 7.5,
  "was_price": null,
  "in_stock": true,
  "product_line": "DISNEY",
  "variant": "Stuffers",
  "category": "Animation & Gaming",
  "badges": [],
  "promo_message": null
}
```

One facet and one price band, as the site's filter panel showed them:

```json
{
  "attribute": "filtersAnimal",
  "label": "Stuffed Animal Type",
  "options": [
    { "value": "Aliens", "selected": false },
    { "value": "Characters", "selected": false },
    { "value": "Teddy Bears", "selected": false }
  ]
}
```

```json
{ "label": "$10.00 - $14.99", "min_price": 10, "max_price": 15, "selected": false }
```

The site shows no counts on its filters. A search with no matches answers 200 with `total` 0 and no items.

### Listing

`/listing` with `{"path": "/stuffed-animals", "sort": "best_sellers", "page_size": 24}`: `canonical_url` "https://www.buildabear.com/stuffed-animals", `site_sort` "best_sellers", `total` 553, `count` 24, 10 facets and 6 price bands. One row, abridged, as shown by Build-A-Bear:

```json
{
  "pid": "030946",
  "name": "Sweet Dreams Teddy Bear",
  "url": "https://www.buildabear.com/sweet-dreams-teddy-bear/030946.html",
  "price": 28,
  "was_price": null,
  "in_stock": true,
  "product_line": "WEBONLY",
  "variant": "Unstuffed",
  "category": "Shop by Category",
  "badges": ["Online Exclusive"],
  "promo_message": "Build-Your-Gift for $30!"
}
```

`promo_message` is the site's own offer text, never applied to `price`. `product_line` is the collection the site files the item under and `variant` how the site lists it (e.g. Unstuffed, Stuffed). Gift sets show in grids with their joined id, e.g. `35434_35498` (Emooo Longhorn Stuffed Animal Gift Set, USD 49.50). A path that is not a listing is a charged `404`.

### Product

`/product` with `{"pid": "028682"}`. Abridged, as shown by Build-A-Bear:

```json
{
  "requested_pid": "028682",
  "pid": "028682",
  "name": "Disney Stitch Plush",
  "url": "https://www.buildabear.com/disney-stitch-plush/028682.html",
  "product_type": "standard",
  "upc": "889794060274",
  "product_brand": "Build-A-Bear",
  "price": 42,
  "was_price": null,
  "availability": "in_stock",
  "availability_messages": ["In Stock"],
  "available": true,
  "ready_to_order": true,
  "online_only": false,
  "available_for_in_store_pickup": true,
  "sellable_in_store": true,
  "min_quantity": 1,
  "max_quantity": 20,
  "badge": null,
  "rating": 5,
  "color": "Royal Blue",
  "eye_color": "BLACK",
  "friend_height": "12",
  "bundle_items": [],
  "promotions": [
    { "name": "Limited Time Offer", "details": null, "scope": "product" },
    { "name": "The Offers You Love!", "details": "Get a $10 e-gift card for only $5 when you spend $25 or more!", "scope": "order" }
  ],
  "shipping_rate": 0
}
```

The answer also carries `mpn`, `sku`, `in_stock_date`, `online`, `specs` and `filter_attributes` (the site's own attribute lists, as [{`label`, `values`}]), `options`, `features` (the site's own flags such as `dressable`, `stuffing_options`, `birth_certificate`), `breadcrumbs`, `faqs` [{`question`, `answer`}] (the page's own FAQ text) and `images`. `rating` is the site's average rating only. A dead id is a charged `404`.

A gift set: `/product` with `{"pid": "35078_35060"}` answered `product_type` "bundle", `price` 49.5, `availability` "out_of_stock", `badge` "Sold Out", `upc` null, and its parts, as shown:

```json
[
  { "pid": "035078", "name": "Moodicorn Unicorn Plush", "url": "https://www.buildabear.com/moodicorn-unicorn-plush/035078.html", "price": 36, "was_price": null, "available": false, "availability_messages": ["This item is currently not available"] },
  { "pid": "035060", "name": "Black and Pink Skull Dress", "url": "https://www.buildabear.com/black-and-pink-skull-dress/035060.html", "price": 13.5, "was_price": null, "available": true, "availability_messages": ["In Stock"] }
]
```

Report the set's price and each part's price as shown; do not add them up or compare them.

### Stores

`/stores` with `{"zip": "63103", "radius": 50}`: `latitude` 38.63, `longitude` -90.217, `radius_miles` 50, `count` 6. The first workshop, abridged:

```json
{
  "store_id": "521",
  "name": "Build-A-Bear Workshop at Union Station",
  "address": "415 S 18th St",
  "address2": "Suite 102",
  "city": "Saint Louis",
  "state": "MO",
  "postal_code": "63103",
  "country": "US",
  "latitude": 38.62587,
  "longitude": -90.20741,
  "phone": "314-266-1794",
  "hours": [
    { "day": "Sun, Nov 29th", "hours": "10:00AM-6:00PM" },
    { "day": "Fri, Dec 4th", "hours": "10:00AM-9:00PM" }
  ],
  "build_party": true
}
```

(Abridged: `hours` lists seven days.) Workshops come nearest first. `phone` is the workshop's published business number. `name` and `hours` are as the site lists them: a listing whose name starts with "CLOSED" came back with an empty `hours` list. A place with no workshop in range answers 200 with `count` 0.

### Store availability

`/store-availability` with `{"pid": "028682", "zip": "10001"}` (the Disney Stitch Plush near New York, default radius 30): `nearby_store_count` 15, `in_stock_count` 13, `count` 13. `in_stock_at` holds full workshop rows (the fields above) with `in_stock` true; `not_in_stock_at` names the others:

```json
[
  { "store_id": "417", "name": "FAO Schwarz", "in_stock": false },
  { "store_id": "584", "name": "American Dream Hello Kitty & Friends Workshop", "in_stock": false }
]
```

This is yes or no per workshop, for a quantity of 1: never a unit count. Send a gift set's own id for the set, or a part's id for one piece.

### Suggestions

`/suggestions` with `{"query": "poke"}`: `count` 5, `did_you_mean` [{`text` "pokemon", `url` "https://www.buildabear.com/search?q=pokemon"}], and `products` [{`pid`, `name`, `url`, `image`, `price`}], e.g. "Pokémon Giant-Sized Gengar Plush Bundle" (`pid` "034195") at USD 149 as shown.

### Categories

`/categories` with `{}`: `section_count` 8 (Holiday, Giftshop, Stuffed Animals, Clothing & Accessories, Characters & Collections, New Arrivals, Notify Me, Sale), `category_count` 185. The Stuffed Animals section, abridged:

```json
{
  "name": "Stuffed Animals",
  "category_id": "w-stuffed-animals",
  "path": "/stuffed-animals",
  "url": "https://www.buildabear.com/stuffed-animals",
  "children": [
    {
      "name": "Shop by Type",
      "category_id": "w-stuffed-animals-shop-by-category",
      "path": "/stuffed-animals/shop-by-category",
      "url": "https://www.buildabear.com/stuffed-animals/shop-by-category",
      "children": [
        { "name": "Teddy Bears", "category_id": "w-stuffed-animals-shop-by-category-teddy-bears", "path": "/stuffed-animals/shop-by-category/teddy-bears", "url": "https://www.buildabear.com/stuffed-animals/shop-by-category/teddy-bears" }
      ]
    }
  ]
}
```

Send any `path` to `/listing`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def bab(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/buildabear/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, price low to high, one character (1 credit, allow 180 s)
res = bab("search", {"query": "plush", "sort": "price_asc", "filters": {"filtersCharacters": "Stitch"}})["data"]
print(res["total"], res["redirected_to"], [(i["pid"], i["name"], i["price"], i["in_stock"]) for i in res["items"][:5]])

# 2. The sale page, 48 a page (1 credit; a page of 48 can take 20 s or more)
sale = bab("listing", {"path": "/sale", "page_size": 48})["data"]
print(sale["total"], [(i["name"], i["price"], i["was_price"], i["promo_message"]) for i in sale["items"][:5]])

# 3. One product (1 credit)
item = bab("product", {"pid": "028682"})["data"]
print(item["name"], item["price"], item["availability_messages"], item["available_for_in_store_pickup"])

# 4. Which workshops near a ZIP have it: yes or no (1 credit)
av = bab("store-availability", {"pid": "028682", "zip": "10001", "radius": 15})["data"]
print(av["in_stock_count"], "of", av["nearby_store_count"], [(s["name"], s["city"], s["phone"]) for s in av["in_stock_at"]])

# 5. Workshops near a point outside the US (1 credit)
stores = bab("stores", {"latitude": 43.6532, "longitude": -79.3832})["data"]
print([(s["name"], s["city"], s["country"]) for s in stores["stores"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Build-A-Bear Workshop"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `redirected_to`, `product` ({`pid`, `url`} when the keyword goes straight to one product, else null), `filters`, `min_price`, `max_price`, `sort`, `site_sort`, `page`, `page_size`, `total`, `has_more`, `count`, `items` [{`pid`, `name`, `url`, `image`, `price`, `was_price`, `in_stock`, `product_line`, `variant`, `category`, `badges`, `promo_message`}], `facets` [{`attribute`, `label`, `options` [{`value`, `selected`}]}], `price_bands` [{`label`, `min_price`, `max_price`, `selected`}].
- **listing** - `path`, `redirected_to`, `canonical_url`, and the same grid fields as search.
- **product** - `requested_pid`, `pid`, `name`, `url`, `product_type`, `upc`, `mpn`, `sku`, `product_brand`, `price`, `was_price`, `availability`, `availability_messages`, `in_stock_date`, `available`, `ready_to_order`, `online`, `online_only`, `available_for_in_store_pickup`, `sellable_in_store`, `min_quantity`, `max_quantity`, `badge`, `rating`, `color`, `eye_color`, `friend_height`, `specs`, `filter_attributes`, `bundle_items` [{`pid`, `name`, `url`, `price`, `was_price`, `available`, `availability_messages`}], `promotions` [{`name`, `details`, `scope`}], `options` [{`attribute`, `label`, `values` [{`value`, `label`, `selected`, `selectable`}]}], `features`, `shipping_rate`, `breadcrumbs` [{`name`, `url`}], `faqs` [{`question`, `answer`}], `images`.
- **stores** - `zip`, `latitude`, `longitude`, `radius_miles`, `count`, `stores` [{`store_id`, `name`, `address`, `address2`, `city`, `state`, `postal_code`, `country`, `latitude`, `longitude`, `phone`, `hours` [{`day`, `hours`}], `build_party`}].
- **store-availability** - `pid`, `zip`, `latitude`, `longitude`, `radius_miles`, `nearby_store_count`, `in_stock_count`, `count`, `in_stock_at` [workshop rows with `in_stock` true], `not_in_stock_at` [{`store_id`, `name`, `in_stock`}].
- **suggestions** - `query`, `count`, `did_you_mean` [{`text`, `url`}], `products` [{`pid`, `name`, `url`, `image`, `price`}].
- **categories** - `section_count`, `category_count`, `categories` [{`name`, `category_id`, `path`, `url`, `children` [the same shape]}].

Prices are decimals in USD. `availability` on `/product` is the page's own stock word (e.g. `in_stock`, `out_of_stock`).

## Guardrails

- Name the store "Build-A-Bear (buildabear.com)" on first mention and give every price in USD. This skill covers the US Build-A-Bear store only; do not offer it for other countries' Build-A-Bear stores or other retailers. Never call it an official or Build-A-Bear API, and never suggest that Build-A-Bear is involved: Scavio is not affiliated with or endorsed by Build-A-Bear Workshop.
- Prices: every price, struck list price, badge, promotion and offer text is "as shown by Build-A-Bear" at the `fetched_at` time. Report `price` and `was_price` side by side when asked; do not compute a difference, a percentage or a set's total, and do not describe an item as a bargain or a saving in your own words.
- Stock: quote `in_stock`, `availability`, `availability_messages` and the pickup flags exactly as shown, as the store's own flags. Workshop availability is yes or no only: never present it as a unit count or a guarantee that a workshop still has the item.
- Hours: say "as Build-A-Bear lists them" and note that the list is dated and can lag.
- Reviews: reviews are not available. Do not offer review text; `rating` is the average only.
- Use: keep every use descriptive - answering the user's own question about an item, a listing or a workshop at the moment they ask. Scavio does not store Build-A-Bear data: each call fetches the public page at the moment the request asks for it, with no response cache. Build-A-Bear's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and pid; do not republish product images, FAQs or product details at length.
- Never fabricate prices, ids, stock flags, workshops or hours. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search and suggestions, a missing `query` or one over 100 characters; on search and listing, a `sort` not in the list, a `page` outside 1-100, a `page_size` outside 1-48, `filters` that are not an object, an attribute that is not a facet id (a price goes in `min_price` / `max_price`), more than 8 attributes or more than 10 values for one, a value containing `|`, a negative or too large price, or `min_price` above `max_price`; on listing, neither or both of `path` and `url`, a path that is not a listing path, or a link that is not a buildabear.com listing link; on product and store-availability, neither `pid` nor `url`, a `pid` that is not a string of 5-8 digits (or such ids joined by underscores), a link that is not a buildabear.com product link, or a `pid` and `url` that name different products; on stores and store-availability, neither or both of `zip` and a point, a `zip` that is not a 5-digit US ZIP string or is not a known ZIP, only one of `latitude` and `longitude`, or a `radius` other than 15, 30 or 50; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a dead product id on product, or a listing path that is not a listing. A search with no matches and a place with no workshop in range are not errors: they answer 200 with nothing listed.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Most calls answer in about 1-8 s; a page of 48 can take 20 s or more. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.buildabear.search({ query: "unicorn", sort: "price_asc" });
const { data: sale } = await scavio.buildabear.listing({ path: "/sale", page_size: 48 });
const { data: item } = await scavio.buildabear.product({ pid: "028682" });
const { data: near } = await scavio.buildabear.stores({ zip: "63103", radius: 50 });
const { data: av } = await scavio.buildabear.storeAvailability({ pid: "028682", zip: "10001" });
const { data: sug } = await scavio.buildabear.suggestions({ query: "poke" });
const { data: menu } = await scavio.buildabear.categories();
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.buildabear.search(...)`, `listing`, `product`, `stores`, `store_availability`, `suggestions` and `categories`, with the same parameter names as keyword arguments: `client.buildabear.search(query="unicorn")`, `client.buildabear.store_availability(pid="028682", zip="10001")`, `client.buildabear.stores(latitude=43.6532, longitude=-79.3832)`.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_buildabear`, `get_buildabear_listing`, `get_buildabear_product`, `get_buildabear_stores`, `get_buildabear_store_availability`, `get_buildabear_suggestions` and `get_buildabear_categories`. Build-A-Bear is opt-in: add `buildabear` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,buildabear"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/buildabear-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api), [listing](https://scavio.dev/docs/buildabear-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api), [product](https://scavio.dev/docs/buildabear-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api), [stores](https://scavio.dev/docs/buildabear-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api), [store availability](https://scavio.dev/docs/buildabear-store-availability?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api), [suggestions](https://scavio.dev/docs/buildabear-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api), [categories](https://scavio.dev/docs/buildabear-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api). Platform page: [scavio.dev/buildabear-api](https://scavio.dev/buildabear-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=build-a-bear-api).
