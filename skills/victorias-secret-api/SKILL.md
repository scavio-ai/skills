---
name: victorias-secret-api
description: Victoria's Secret API for Victoria's Secret and PINK (victoriassecret.com; the US store in USD, Canada in CAD, Germany in EUR), picked with brand - what a Victoria's Secret or PINK bra, pajama set, hoodie, body mist or fragrance costs today as shown by Victoria's Secret, in every style, color and size - the price asked now and the original price shown beside a sale price, the site's status and availability per size, each size's online stock figure as the site's data carries it, the site's own badges and callouts, band and cup sizes, description, fabric and images, plus rating and review count on search and listing rows (on 2026-12-12 the PINK search "hoodie" counted 168 items in the US and 442 in Canada, and a Campus Fleece Shrunken Full-Zip Hoodie read 29.99 USD beside 59.95 with a 4.89 rating from 127 reviews; the High-Shine Lightly Lined Full-Coverage Bra, id 5000000002, ran 24.99 to 43.99 USD over 9 styles, one size showing 114 units online). Keyword search, 100 items a page with the site's total, its filters with counts and five sorts; one product by id or link; a listing such as push-up bras, new arrivals or sale, by id or link, in sections with totals and up to 100 items each, the site's filters and seven sorts; the brand's main menu on the US store with the listing ids; the 15 nearest Victoria's Secret and PINK stores to a US ZIP code, city or point with address, published phone, hours and services. 5 endpoints, 1 credit each; usually 2 to 10 s, allow 60 s. Models' names and measurements are never returned. No review text, UK store, store stock, delivery dates or menus for Canada and Germany.
version: 1.0.0
tags: victorias-secret, victorias-secret-api, victoriassecret, victoriassecret-com, victoria-secret, victorias-secret-pink, pink, pink-api, pink-victorias-secret, victorias-secret-prices, victorias-secret-sale, victorias-secret-product-data, victorias-secret-search, victorias-secret-sizes, victorias-secret-bras, victorias-secret-pajamas, victorias-secret-beauty, victorias-secret-fragrance, victorias-secret-body-mist, victorias-secret-stores, victorias-secret-store-locator, victorias-secret-canada, victorias-secret-germany, pink-hoodie, pink-sweatpants, body-by-victoria, bombshell, bra-sizes, band-and-cup-sizes, intimates, sleepwear, loungewear, activewear, beauty, fragrance, fashion, size-availability, online-stock, store-locator, product-search, product-data, ecommerce, usd, cad, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/victoriassecret-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api

---

# Victoria's Secret API - Victoria's Secret and PINK Prices, Sizes, Online Stock, Stores

Read Victoria's Secret's own online store (victoriassecret.com) for both of its brands, Victoria's Secret and PINK: keyword search, one product with every style, color and size, a listing such as push-up bras, new arrivals or sale, the brand's main menu, and the stores near a US place. All 5 endpoints return structured JSON and cost 1 credit each.

**One store, two brands.** PINK is part of the same store, not a separate site. `brand` is `vs` (Victoria's Secret, the default) or `pink` (PINK) on search, category and categories. Product ids are shared, so `/product` needs no `brand`.

**Three markets.** `country` picks the store's market and its currency:

| `country` | Market | Currency |
|---|---|---|
| `us` (default) | United States | USD |
| `ca` | Canada | CAD |
| `de` | Germany | EUR |

No other market is offered. Victoria's Secret UK is a separately run store and is not offered.

**The job this skill is for: what a Victoria's Secret or PINK item costs today, in which sizes and colors, and what the site shows about each size.** Search and listing rows carry `id`, `name`, `collection`, `price`, `original_price`, `clearance`, `rating`, `review_count`, `colors` and the site's `badges`. `/product` adds every style, color and size with its own price, the site's `status` and `available` per size, `online_units` (the size's stock figure as the site's product data carries it), the site's callouts, band and cup sizes, description, fabric and images.

**Privacy is built in.** The product pages name the models who wear each style, with their measurements. Those are never read and never returned. Store phones are the stores' published business phones.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 2 to 10 s. Allow a client timeout of 60 s on every call.
- **Prices as shown.** `price` is what Victoria's Secret asks now and `original_price` the price it shows next to it during a sale (`null` when it shows only one), in the market's currency; `price_text` and `original_price_text` are the site's own text. Savings are never computed.
- **Badges and callouts are the site's own words.** `badges` ("Limited Time Offer", "Trending", "Low Stock") and `callouts` ("4k+ bought in the last day", "Only 1 left!") are quoted as the site shows them. Scavio does not restate or check them.
- **Online stock is the site's own figure.** `online_units` on a size is the stock figure in the site's product data for online orders. It says nothing about stores, and the store list carries no stock.
- **Rating lives on the rows.** `rating` and `review_count` come with search and category rows; the product answer has no rating, and no review text is offered.
- **Germany sorts by US prices.** In `ca` and `de` a price sort follows the site's US prices, so local prices can be a little out of order. `notes` says so.

Not available: review text, the UK store, stock in stores, delivery-date and same-day delivery checks, menus for Canada and Germany (the US menu's ids work there), price history and orders.

Why not the official API: Victoria's Secret offers no public product API. This skill reads the public pages of the store on request instead, with no account.

See also: `bath-and-body-works-api` for Bath & Body Works, `abercrombie-hollister-api` for Abercrombie and Hollister, `gap-old-navy-api` for Gap and Old Navy, `hm-api` for H&M, `macys-product-data` and `nordstrom-product-data` for department stores. Compare prices only within one market and currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Victoria's Secret or PINK by keyword (hoodie, pajamas, body mist, sports bra) with prices, sale prices, ratings and the site's filters
- Read one Victoria's Secret or PINK product by link or id: every style, color and size with its price, the site's status per size and its online stock figure
- Check which band and cup sizes or which sizes of an item the site shows as available online right now
- Read a Victoria's Secret or PINK listing (new arrivals, sale, bras, sleepwear, beauty) by newest, best sellers, top rated or price, narrowed by size, color, style or sub-brand
- Compare what an item costs on the US, Canadian and German stores, each in its own currency
- List the Victoria's Secret and PINK menu with the listing ids, or find the stores near a US ZIP code or city with hours and services

Do not use it to place orders, reserve items, sign in, or read review text. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Victoria's Secret call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 60 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/victoriassecret/search` | Items for the words typed: up to 100 a page with the site's total, price and original price, rating and review count, badges, the site's filters with counts and its five sorts, plus `next_page_token` for the next page | 1 |
| `POST /api/v1/victoriassecret/product` | One product by id or link: every style, color and size with the price asked now, the original price during a sale, the site's status and availability, the size's online stock figure and callouts, band and cup sizes, description, fabric and images | 1 |
| `POST /api/v1/victoriassecret/category` | One listing by id or link (push-up bras, new arrivals, sale): its sections with their totals and up to 100 items each, the site's filters and seven sorts; more of one section with `section_id` and `offset` | 1 |
| `POST /api/v1/victoriassecret/categories` | The brand's main menu on the US store: its sections and every listing link with the `id` to send to category | 1 |
| `POST /api/v1/victoriassecret/stores` | Up to 15 Victoria's Secret and PINK stores nearest a US ZIP code, a place or a point: name, banner, address, published phone, distance in miles, weekly hours, what the store carries and its services | 1 |

## Workflow

1. **Pick the brand and the market.** `brand` `vs` or `pink`; `country` `us`, `ca` or `de`. Keep the same `country` for every call that follows from one answer.
2. **Find items.** `/search` with `query`, or `/categories` then `/category` with a node's `id` (nodes with `listing` true). Send a sort and, from an answer's `facets`, the filters to narrow it.
3. **Page.** On search, while `has_more` is true, send `next_page_token` back as `page_token` with the same `query`, `brand`, `country`, `sort` and `filters`. On category, send a section's `id` as `section_id` with its `next_offset` as `offset`.
4. **Read one product.** `/product` with a row's `id` and the same `country`, or its `url`. Quote `price` and `original_price`, and per size `status`, `available` and `online_units` as the site carries them.
5. **Stores.** `/stores` with a US ZIP code or "City, ST", or `latitude` and `longitude`.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into the site's search box, up to 100 characters, e.g. `hoodie` (required) |
| `brand` | `vs` (default) or `pink` |
| `country` | `us` (default), `ca` or `de` |
| `sort` | `relevance` (the site's own order when no sort is sent), `price_desc`, `price_asc`, `rating` or `newest` |
| `filters` | The site's own filters as `{facet id: value or [values]}`, from `facets[].id` and `facets[].options[].value` of an answer, e.g. `{"sizes": "M"}`. Several values of one facet match any of them. Up to 10 facets, 20 values each |
| `page_token` | `next_page_token` of the previous answer, unchanged, sent with the same `query`, `brand`, `country`, `sort` and `filters` |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | `items[].id` of search or category, the number in a product link, e.g. `5000000002`. Send `id` or `url` |
| `url` | Or a product link, e.g. `https://www.victoriassecret.com/us/vs/bras-catalog/5000000002`; the link's market is used |
| `country` | `us` (default), `ca` or `de`. Must match the link's market when both are sent |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `id` | A listing id as categories gives it (`categories[].id` or `children[].id` with `listing` true), e.g. `c7a41272-69c9-4233-88f1-b76770be9149` (push-up bras). Send `id` or `url` |
| `url` | Or a listing link, e.g. `https://www.victoriassecret.com/us/vs/bras/push-up`; its market and brand are read from it |
| `brand` | `vs` (default) or `pink`. Must match the link's brand when both are sent |
| `country` | `us` (default), `ca` or `de`. The US menu's ids work in `ca` and `de` where the site carries that listing |
| `sort` | `recommended` (default), `top_rated`, `best_sellers`, `price_desc`, `price_asc`, `newest` or `sale` |
| `filters` | As on search, from this listing's `facets`, e.g. `{"subbrand": "Body by Victoria"}` |
| `section_id` | `sections[].id` of an earlier answer: more items of that section |
| `offset` | With `section_id`: where to start, 0-5000 (`next_offset` of that section) |

### Categories (`/categories`)

| Parameter | Description |
|---|---|
| `brand` | `vs` (default) or `pink` |

### Stores (`/stores`)

| Parameter | Description |
|---|---|
| `query` | A US ZIP code or a place such as `Chicago, IL`. Send `query` or `latitude` and `longitude` |
| `latitude`, `longitude` | A point, sent together |

Send ids and the query as strings, `offset`, `latitude` and `longitude` as numbers.

## Examples

All captured on 2026-12-12 on the US store unless noted.

### Search

`/search` with `{"query": "hoodie", "brand": "pink", "sort": "price_asc"}`: `total` 168, `count` 100, `has_more` true, with a `next_page_token`; eight facets (`categories`, `sizes`, `attributes.style`, `price`, `brand`, `attributes.collection`, `attributes.cmsColorFamilySwatchCombined`, `rating_ranges`) with the site's counts. A row further down, as shown by Victoria's Secret:

```json
{
  "id": "1128587100",
  "generic_id": "11285871",
  "choice": "7NIO",
  "name": "Campus Fleece™ Shrunken Full-Zip Hoodie",
  "collection": "PINK",
  "label": "PINK LOUNGE",
  "url": "https://www.victoriassecret.com/us/pink/apparel-catalog/1128587100?genericId=11285871&choice=7NIO",
  "price": 29.99,
  "original_price": 59.95,
  "price_text": "$29.99",
  "original_price_text": "$59.95",
  "multi_buy": [],
  "clearance": true,
  "rating": 4.89,
  "review_count": 127,
  "colors": 4,
  "image": "https://www.victoriassecret.com/p/380x507/png/zz/26/03/05/02/112858717NIO_OM_F.jpg",
  "badges": ["Top Rated"]
}
```

Report it as "PINK Campus Fleece Shrunken Full-Zip Hoodie, 29.99 USD as shown by Victoria's Secret, beside 59.95 USD, marked clearance; rated 4.89 from 127 reviews on the site; 4 colors". The facet `brand` is the site's own sub-brand list (Adore Me, Angel Essentials and so on), not the `vs` / `pink` brand. The same search in Canada, `{"query": "hoodie", "brand": "pink", "country": "ca"}`, counted 442 items in CAD.

### Product

`/product` with `{"id": "5000000002"}`: `name` "High-Shine Lightly Lined Full-Coverage Bra", `collection` "Body by Victoria", 9 styles, `price_range` {`min` 24.99, `max` 43.99}, `size_labels` {`size1` "Band", `size2` "Cup"}, `callouts` ["4k+ bought in the last day"]. The first style's first color, abridged, as shown by Victoria's Secret:

```json
{
  "generic_id": "11237443",
  "name": "Lightly Lined Full-Coverage Bra",
  "label": "Smooth",
  "fabric": ["Body/Wing: 67% Recycled Polyamide, 33% Elastane", "Cup Lining: 100% Recycled Polyester"],
  "colors": [
    {
      "choice": "2HLD",
      "name": "Delfin Grey",
      "color": "Beige",
      "badges": ["Limited Time Offer"],
      "sizes": [
        { "size": "32B", "size1": "32", "size2": "B", "variant_id": "27414385", "price": 32.97, "original_price": 54.95, "price_type": "sale", "clearance": false, "status": "available", "available": true, "online_units": 114, "callouts": [] },
        { "size": "34G", "size1": "34", "size2": "G", "variant_id": "27413702", "price": 32.97, "original_price": 54.95, "price_type": "sale", "clearance": false, "status": "limitedQuantity", "available": true, "online_units": 28, "callouts": ["Likely to sell out in 24 hours"] },
        { "size": "36G", "size1": "36", "size2": "G", "variant_id": "27414392", "price": null, "original_price": null, "price_type": null, "clearance": false, "status": null, "available": false, "online_units": null, "callouts": [] }
      ]
    }
  ]
}
```

Report it as "Lightly Lined Full-Coverage Bra in Delfin Grey, 32.97 USD as shown by Victoria's Secret, beside 54.95 USD; size 32B available with 114 units online as the site's data carries it; 34G shown as limited quantity (28 online), with the site's own note 'Likely to sell out in 24 hours'; 36G not available online". A size the site lists as unavailable has no price.

On the German store the same day, `{"id": "5000010167", "country": "de"}` read Bombshell Passion Eau de Parfum 1.7 oz at 22.99 to 90.99 EUR, against 11.97 to 47.97 USD on the US store.

### Category

`/category` with `{"id": "c7a41272-69c9-4233-88f1-b76770be9149", "filters": {"subbrand": "Body by Victoria"}}` (push-up bras): `total` 34 in three sections, "Our Top Push-Up Picks" (1) and two unnamed sections (16 and 17), with eight facets (`size`, `subclass`, `pricerange`, `sale`, `color`, `subbrand`, `lininglevel`, `rating_ranges`; `available` false where the site greys an option out). Without the filter the listing held 227 items. A row, as shown by Victoria's Secret:

```json
{
  "id": "5000000009",
  "generic_id": "11295550",
  "choice": "96B7",
  "name": "High-Shine Push-Up Bra",
  "collection": "Body by Victoria",
  "label": "Shine",
  "color": "Grey",
  "price": 32.97,
  "original_price": 54.95,
  "clearance": false,
  "new": false,
  "rating": 4.68,
  "review_count": 852,
  "colors": 19,
  "badges": ["Limited Time Offer", "New Color"],
  "callouts": []
}
```

A section with `next_offset` set has more: send `{"id": "...", "section_id": "<sections[].id>", "offset": <next_offset>}`.

### Categories

`/categories` with `{"brand": "pink"}`: `count` 203 listing links under 11 sections (NEW!, CLOTHING, BRAS, PANTIES, SLEEP, BEAUTY, ACTIVEWEAR, ACCESSORIES, SALE and others). With `{}` (Victoria's Secret) `count` was 256. A node, abridged:

```json
{
  "name": "SLEEP",
  "url": "https://www.victoriassecret.com/us/pink/sleepwear",
  "id": "3477a12c-3f5a-440e-a46e-63ca0851d21d",
  "listing": true,
  "children": [
    { "name": "Pajama Sets", "url": "https://www.victoriassecret.com/us/pink/sleepwear/sets", "id": "48a2a76f-18dd-4434-9294-68cd899feab8", "listing": true, "group": "STYLES" }
  ]
}
```

A node with `listing` false (a gift guide page, for example) has no product grid and comes with its `url` only.

### Stores

`/stores` with `{"query": "10001"}`: `count` 15, nearest first. The first, abridged:

```json
{
  "id": "1973",
  "name": "34th St & 7th Ave",
  "banner": "Victoria's Secret & PINK",
  "address": { "line1": "435 Seventh Avenue", "city": "New York", "state": "NY", "postal_code": "10120", "country": "US" },
  "phone": "(212) 763-5284",
  "distance_miles": 0.5,
  "hours": [{ "day": "Monday", "open": "10:00", "close": "21:00" }],
  "includes": ["Lingerie", "Beauty", "PINK"],
  "services": ["Beauty", "Gifts", "Bra Fitting"],
  "available": ["FREE In-Store Pickup"]
}
```

`banner` is the store's name on the locator (Victoria's Secret, PINK, Victoria's Secret & PINK, or an outlet). Hours are the regular weekly hours in local time; holiday hours are not included.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def vs(endpoint, body):
    # Usually 2 to 10 s
    url = f"{BASE}/api/v1/victoriassecret/{endpoint}"
    r = requests.post(url, headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. PINK hoodies, lowest price first, and the next page (1 credit each)
q = {"query": "hoodie", "brand": "pink", "sort": "price_asc"}
res = vs("search", q)["data"]
for i in res["items"][:5]:
    print(i["id"], i["name"], i["price"], i["original_price"], i["rating"], i["review_count"])
if res["has_more"]:
    more = vs("search", {**q, "page_token": res["next_page_token"]})["data"]
    print(more["count"])

# 2. One product: every size of every color (1 credit)
p = vs("product", {"id": "5000000002"})["data"]
for style in p["styles"]:
    for color in style["colors"]:
        for s in color["sizes"]:
            if s["available"]:
                print(style["name"], color["name"], s["size"], s["price"], s["status"], s["online_units"])

# 3. Stores near a ZIP code (1 credit)
stores = vs("stores", {"query": "10001"})["data"]["stores"]
print([(s["name"], s["distance_miles"]) for s in stores])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Victoria's Secret") and `notes` that restate the limits; search, product and category carry `country` and `currency`.

- **search** - `store`, `brand`, `country`, `currency`, `query`, `sort`, `filters`, `unmatched_filters`, `total`, `count`, `next_page_token`, `has_more`, `items` [row], `facets` [{`id`, `name`, `options` [{`value`, `name`, `count`, `selected`}]}], `sorts`, `notes`.
- **row** - `id`, `generic_id`, `choice`, `name`, `collection`, `label`, `url`, `price`, `original_price`, `price_text`, `original_price_text`, `multi_buy`, `clearance`, `rating`, `review_count`, `colors`, `image`, `badges`; on category rows also `color`, `new` and `callouts`.
- **product** - `store`, `country`, `currency`, `requested`, `id`, `brand`, `collection`, `name`, `category`, `class`, `url`, `new`, `out_of_stock`, `gift_card`, `callouts`, `size_labels` {`size1`, `size2`}, `featured` {`generic_id`, `choice`}, `price_range` {`min`, `max`}, `styles` [{`generic_id`, `name`, `label`, `description`, `fabric`, `colors` [{`choice`, `name`, `color`, `title`, `images`, `badges`, `ingredients`, `sizes` [{`size`, `size1`, `size2`, `variant_id`, `price`, `original_price`, `price_text`, `original_price_text`, `price_type`, `clearance`, `status`, `available`, `online_units`, `callouts`}]}]}], `notes`.
- **category** - `store`, `brand`, `country`, `currency`, `id`, `sort`, `filters`, `unmatched_filters`, `total`, `sections` [{`id`, `name`, `total`, `offset`, `count`, `next_offset`, `items` [row]}], `facets` [{`id`, `name`, `options` [{`value`, `name`, `available`, `selected`}]}], `sorts`, `notes`.
- **categories** - `store`, `brand`, `country`, `count`, `categories` [{`name`, `url`, `id`, `listing`, `children` [{`name`, `url`, `id`, `listing`, `group`}]}], `notes`.
- **stores** - `store`, `country`, `query`, `latitude`, `longitude`, `origin` {`latitude`, `longitude`}, `count`, `stores` [{`id`, `name`, `banner`, `address` {`line1`, `line2`, `city`, `state`, `postal_code`, `country`}, `phone`, `distance_miles`, `latitude`, `longitude`, `hours` [{`day`, `open`, `close`}], `includes`, `services`, `available`, `url`}], `notes`.

Prices are numbers in the market's currency; `price_text` keeps the site's own format (`$32.97`, `CA$ 79.95`, `90,99 €`). `status` is the site's own word (`available`, `limitedQuantity`, `backordered`) or `null` on a size it does not offer now. `unmatched_filters` lists filter values the site did not mark as applied; `notes` names them. `description` and `fabric` are the site's own text blocks; `ingredients` is the site's own ingredient text on a color where it gives one, `null` otherwise.

## Guardrails

- Name the store with its market on first mention, e.g. "Victoria's Secret (victoriassecret.com, US)" or "PINK on victoriassecret.com (Canada)", and give every price in the answer's `currency`. Never call this an official Victoria's Secret API: Scavio is not affiliated with or endorsed by Victoria's Secret & Co.
- Prices: every price is "as shown by Victoria's Secret" at the `fetched_at` time. State a reduction only when `original_price` is there, and quote both figures. Never convert between currencies.
- Stock: quote `status`, `available` and `online_units` as the site's own online figures at that moment. Never present them as store stock, never predict when a size will be back, and never restate a callout as Scavio's own claim.
- People: never describe or guess at the models shown in product images; their names and measurements are not part of any answer.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its sizes or a nearby store at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a size or a price. Scavio does not store Victoria's Secret data: each call fetches the public page at the moment the request asks for it, with no response cache. Victoria's Secret's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not link to Victoria's Secret pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never adds to a bag, never reserves and never orders anything.
- Never fabricate prices, ids, sizes, stock figures, ratings, store hours or phone numbers. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: a product id the store does not have (`Victoria's Secret has no product ...`), a listing id it does not have, a link that is not a product listing (a content page, for example), or a place the store locator does not know. Take ids from a previous answer rather than guessing them.
- An empty answer is charged too: no results for a search, no items in a listing, no more items in a section, no store near a place. `notes` says so.
- `502` means the data could not be read right now. It is not charged. Try once more after a few seconds, then tell the user.
- `503` means the store is busy right now. It is not charged. Wait for `Retry-After` (5 seconds) and try once more.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query` or one over 100 characters; a `brand` other than `vs` or `pink`; a `country` other than `us`, `ca` or `de`; a `sort` outside the endpoint's list; `filters` that are not an object of facet ids, more than 10 facets or 20 values of one, or a value with `|` or `,`; a `page_token` that is not `next_page_token` of an earlier answer or that the site does not accept. On product, no `id` or `url`, an id that is not 6 to 12 digits, a link that is not a product link, a link on a market not offered (such as the UK) or on another market than `country`, or `id` and `url` naming different products. On category, none or both of `id` and `url`, an id that is not a listing id, a product link sent as `url`, a `brand` other than the link's, a malformed `section_id`, or `offset` without `section_id`. On stores, neither or both of `query` and a point, only one of `latitude` and `longitude`, or a `query` that is not a place.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.victoriassecret.search({ query: "hoodie", brand: "pink", sort: "price_asc" });
const { data: product } = await scavio.victoriassecret.product({ id: "5000000002" });
const { data: listing } = await scavio.victoriassecret.category({ id: "c7a41272-69c9-4233-88f1-b76770be9149", sort: "best_sellers" });
const { data: menu } = await scavio.victoriassecret.categories({ brand: "pink" });
const { data: stores } = await scavio.victoriassecret.stores({ query: "10001" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.victoriassecret.search(...)`, `product`, `category`, `categories` and `stores`, with the same parameter names as keyword arguments: `client.victoriassecret.search(query="hoodie", brand="pink")`, `client.victoriassecret.product(id="5000000002", country="ca")`. Allow 60 s on every call.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_victoriassecret`, `get_victoriassecret_product`, `get_victoriassecret_category`, `get_victoriassecret_categories` and `get_victoriassecret_stores`. Victoria's Secret is opt-in: add `victoriassecret` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,victoriassecret"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/victoriassecret-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api), [product](https://scavio.dev/docs/victoriassecret-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api), [category](https://scavio.dev/docs/victoriassecret-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api), [categories](https://scavio.dev/docs/victoriassecret-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api), [stores](https://scavio.dev/docs/victoriassecret-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api). Platform page: [scavio.dev/victoriassecret-api](https://scavio.dev/victoriassecret-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=victorias-secret-api).
