---
name: hot-topic-api
description: Hot Topic API for Hot Topic and BoxLunch (hottopic.com and boxlunch.com, the US pop culture, band merch and fandom retailers of one company; brand hottopic or boxlunch, US store, USD) - what an item costs and where it can be picked up, as shown by Hot Topic or BoxLunch - each item's price, the struck list price shown next to it, a "From" flag, the site's own promotion text and rating, every size and color variant with its list price and availability word, a pre-order's ships-by window, and per store near a US ZIP whether it can be picked up today (In Stock or Low Stock, with the ready time), shipped to that store or is unavailable (on 2026-12-06 a Hot Topic search for funko listed 1,410 results; the Dungeons & Dragons Hell Creature Hoodie showed USD 23.60 with a struck USD 58.99 and the promotion text "60% Off"; one item was available for pickup today at 16 of the 19 Hot Topic stores within 50 miles of ZIP 11234) with keyword search and category pages, up to 120 a page, in the site's six sorts with license, band, size, gender, product type, color, rating, brand or silhouette, clearance and price filters and pickup at one store; the site menu; search suggestions; stores near a ZIP or a point with hours and business phone (Hot Topic US and Canada, BoxLunch US); the newest reviews with the rating breakdown. 8 endpoints, 1 credit each. No unit counts, no loyalty prices, no reviewer names.
version: 1.0.0
tags: hot-topic, hottopic, hot-topic-api, hot-topic-store, hot-topic-prices, hot-topic-products, hot-topic-store-stock, hot-topic-stores, hot-topic-reviews, boxlunch, boxlunch-api, boxlunch-prices, boxlunch-store-stock, pop-culture-merch, band-merch, band-tees, fandom-merch, licensed-merch, funko, funko-pop, anime-merch, clearance, store-pickup, store-stock, store-locator, product-data, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/hottopic-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api
---

# Hot Topic API - Product Search, Prices, Store Stock, BoxLunch

Read Hot Topic (hottopic.com) and BoxLunch (boxlunch.com), the two US pop culture and fandom stores of one company: keyword search, category pages, the site menu, one product with every variant, search suggestions, stores near a ZIP, which nearby stores have an item for pickup, and the newest reviews. All 8 endpoints return structured JSON and cost 1 credit each. Every endpoint takes `brand`: `hottopic` (the default) or `boxlunch`. Product, category and store ids belong to one brand.

**The job this skill is for: what an item costs on Hot Topic or BoxLunch, and which store near the user has it, as shown by the site.** Grid rows carry `pid`, `name`, `url`, `price`, `was_price`, `price_is_from`, `rating` and `promotions`. `/product` adds the availability word, the shipping line, a pre-order's `ships_by` window, the site's promotions, the order limit, details, restrictions (such as "Final Sale, No Returns") and every variant with `sku`, `color`, `size`, `list_price` and `availability`. `/store-stock` tells, per store, whether the item can be picked up today, shipped to that store for pickup, or is unavailable.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Hot Topic or BoxLunch.** `price` is the price the site shows, `was_price` the struck list price it shows next to it, and `price_is_from` true means a "From" price (the lowest of the sizes or styles). `promotions` are the site's own promotion text (for example "BOGO 70% Off"): Scavio never applies one to a price and computes no discount or saving. Report them as "as shown by Hot Topic" (or BoxLunch), with the `fetched_at` time.
- **US store, USD.** Both sites sell to the US in USD. Hot Topic's store finder also lists its Canadian stores; there is no Canadian price.
- **A price sort is the site's own.** `price_asc` and `price_desc` follow the site's sort, which may not follow the promotional price shown on each item.
- **Variants carry list prices.** On a product with sizes, `variants[].list_price` is each size's price before promotions. For one size's promotional price, send that variant's `sku` as `pid` to `/product`.
- **Store stock has no unit counts.** `/store-stock` gives `pickup_today` (with `stock_level` In Stock or Low Stock and the ready time), `ship_to_store` or `unavailable` per store, as the product page's store panel shows it. For apparel, send the variant `sku` of one size.
- **Reviews are the newest 8 at most**, with the product's review statistics, and are slow: 30 seconds or more per call (one call took about 80 seconds). Reviewer names, nicknames and locations are never returned.

Not available: unit counts, loyalty or member prices (not shown to visitors), question and answer text, the weekly ad, price history, orders, carts and checkout.

Why not the official API: Hot Topic publishes no public API. This skill reads the public pages of hottopic.com and boxlunch.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Hot Topic or BoxLunch by keyword with prices, struck list prices, promotion text and ratings
- Browse a Hot Topic or BoxLunch category, sale or clearance page, license page or band page, sorted by best sellers, new arrivals, price or rating, filtered by license, band, size, gender, product type, color, rating or a price range
- Read one Hot Topic or BoxLunch product: price, struck list price, promotions, sizes and colors with their availability, a pre-order's ships-by window, details and restrictions
- Check which Hot Topic or BoxLunch stores near a ZIP code can have an item ready for pickup today, or only by ship to store
- Find Hot Topic or BoxLunch stores near a ZIP or a point with address, hours and phone
- Read the newest reviews of a Hot Topic or BoxLunch product with its rating breakdown and fit and quality ratings
- List the site menu of either store, or the search box's suggestions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Hot Topic or BoxLunch call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/hottopic/search` | Keyword search, up to 120 a page, with total, facets and price steps | 1 |
| `POST /api/v1/hottopic/category` | One category page (department, sale, clearance, license or band page) with the same filters and sorts | 1 |
| `POST /api/v1/hottopic/categories` | The site menu: top sections and their category links | 1 |
| `POST /api/v1/hottopic/product` | One product or one variant: price, struck list price, promotions, availability, pre-order window, details, restrictions, variants | 1 |
| `POST /api/v1/hottopic/suggestions` | The search box's suggestions: a term and the category it sits in | 1 |
| `POST /api/v1/hottopic/stores` | Stores near a US ZIP or a point, nearest first, with address, hours and business phone | 1 |
| `POST /api/v1/hottopic/store-stock` | Per store near a ZIP or a point: pickup today (In Stock or Low Stock), ship to store or unavailable, with the ready time | 1 |
| `POST /api/v1/hottopic/reviews` | The newest reviews (up to 8) with the rating distribution, recommend counts and sub-ratings | 1 |

## Workflow

1. **Pick the store.** Send `brand` `hottopic` (default) or `boxlunch`. Ids from one brand do not work on the other.
2. **Find items.** `/search` with `query`, or `/categories` then `/category` with a `path`. Read `facets` for the filter names and values this grid offers, and `price_ranges` for its price steps.
3. **Narrow.** Add `filters` (name to value, from `facets[].options[].value`), `clearance`, `min_price` / `max_price`, `sort`, or `store_id` (items available for pickup at that store). Page with `page` and `page_size` while `has_more` is true.
4. **Read one product.** `/product` with `pid` (a row's `pid`) or a product `url`. For one size's promotional price, send that variant's `sku` as `pid`.
5. **Check stores.** `/store-stock` with the `pid` (a variant `sku` for one size of apparel) and a `zip`; or `/stores` for the stores alone. Their `store_id` feeds `store_id` on search and category.
6. **Reviews.** `/reviews` with the `pid` (allow a long client timeout).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `brand` | every endpoint | `hottopic` (default; hottopic.com) or `boxlunch` (boxlunch.com). A `url` sets it; a `brand` that contradicts a `url` is refused |
| `query` | search (required) | Keywords, 1-100 characters, e.g. `funko` |
| `path` | category (send one of `path`, `url`, `category_id`) | A category path from `/categories`, e.g. `/toys-collectibles/funko/pop-vinyl/` |
| `url` | category | A hottopic.com or boxlunch.com category link, instead of `path` |
| `category_id` | category | A category id, e.g. `funko-pop` |
| `sort` | search, category | `featured`, `best_sellers`, `new_arrivals`, `price_asc`, `price_desc`, `top_rated` (the site's six sorts). Without it: the site's default order |
| `page`, `page_size` | search, category | `page` 1-500; `page_size` 1-120 (default 20) |
| `filters` | search, category | An object of filter name to a value or up to 5 values, at most 6 filters: `license`, `band`, `size`, `gender`, `product_type`, `color`, `rating`, plus `brand` (Hot Topic) or `silhouette` (BoxLunch). Values come from `facets[].options[].value`, e.g. `{"license": "Pokemon"}` |
| `clearance` | search, category | `true`: clearance items only |
| `min_price`, `max_price` | search, category | A price range in USD, 0-10,000 |
| `store_id` | search, category | A 4-digit store id (`stores[].store_id`, same brand): only items available for pickup at that store |
| `pid` | product, store-stock, reviews (send `pid` or `url`) | An 8-digit product id: a row's `pid`, a `variants[].sku`, or the number before `.html` in a product link, e.g. `35215555` |
| `url` | product, store-stock, reviews | A product link on hottopic.com or boxlunch.com (`https://www.hottopic.com/product/<name>/<pid>.html`), instead of `pid` |
| `zip` | stores, store-stock (send `zip` or `latitude` + `longitude`) | A 5-digit US ZIP code, e.g. `60601` |
| `latitude`, `longitude` | stores, store-stock | A point, instead of `zip` (use it for a Canadian Hot Topic store) |
| `radius` | stores, store-stock | Miles: `25`, `50` or `100`, the store finder's own choices. Default 25 on stores, 50 on store-stock |
| `query` | suggestions (required) | What has been typed so far, 1-100 characters, e.g. `funk` |

## Examples

### Search

`/search` with `{"query": "funko"}` on Hot Topic: `total` 1,410, 20 rows on page 1, `has_more` true. One row, as shown by Hot Topic:

```json
{
  "pid": "36821215",
  "name": "Funko Star Wars Pop! Han Solo Vinyl Bobblehead",
  "price": 15.9,
  "was_price": null,
  "price_is_from": false,
  "rating": null,
  "promotions": ["BOGO 70% Off", "Two Day Deal"]
}
```

The same answer carried 8 facets (gender, license, band, color, size, rating, brand, product type; 348 license values) and 8 price steps from "$5 And Under" to "Over $60". The promotion text is the site's own; the USD 15.90 price does not include it.

### Category

`/category` with `{"path": "/toys-collectibles/funko/pop-vinyl/", "sort": "new_arrivals"}`: `total` 1,270, breadcrumbs Toys & Collectibles > Funko > POP! Vinyl, rows in the site's new-arrivals order.

`/categories` with `{"brand": "boxlunch"}`: the BoxLunch site menu, 12 sections and 619 category links (the first section, Holiday, links pages such as `/holiday/gifts-under-15/`).

### Product

`/product` with `{"pid": "35215555"}`. Abridged, as shown by Hot Topic:

```json
{
  "brand": "hottopic",
  "currency": "USD",
  "pid": "35215555",
  "product_type": "master",
  "name": "Dungeons & Dragons Hell Creature Hoodie",
  "price": 23.6,
  "was_price": 58.99,
  "price_is_from": false,
  "available": true,
  "ship_to_me": "Select Styles for Availability",
  "pre_order": false,
  "ships_by": null,
  "promotions": [{ "text": "60% Off", "detail": null }],
  "rating": 4.6,
  "max_order_quantity": 5,
  "restrictions": ["Final Sale, No Returns"],
  "variant_count": 7,
  "variants": [
    { "sku": "35215566", "color": "BLACK", "size": "XS", "list_price": 58.99, "availability": "out_of_stock" },
    { "sku": "35215567", "color": "BLACK", "size": "SM", "list_price": 58.99, "availability": "online_only" }
  ]
}
```

USD 23.60 and the struck USD 58.99 are the prices as shown by Hot Topic; "60% Off" is the site's promotion text. The variants show list prices: send `"pid": "35215567"` for the promotional price of size SM.

### Stores and store stock

`/stores` with `{"zip": "60601"}`: 8 Hot Topic stores within 25 miles, nearest first; the first is Lincolnwood Town Center (`store_id` `0585`, Lincolnwood, IL, 9.89 miles).

`/store-stock` with `{"pid": "36606204", "zip": "11234"}`: 19 Hot Topic stores within 50 miles, `counts` {`pickup_today` 16, `ship_to_store` 0, `unavailable` 3}. The nearest, abridged:

```json
{
  "store_id": "0809",
  "name": "Kings Plaza",
  "distance_mi": 0.55,
  "availability": "pickup_today",
  "available": true,
  "stock_level": "Low Stock",
  "label": "Free Pickup In-Store Today",
  "ready_time": "Ready for Pickup in 3 - 4 hours",
  "presale": false,
  "backorder": false
}
```

"Low Stock" is the site's own level; no unit count is shown.

### Suggestions and reviews

`/suggestions` with `{"query": "funk"}`: 3 suggestions (Funkoween in Funko; Funko in Toys & Collectibles; Funko in Toys And Collectibles), `found` 11.

`/reviews` with `{"pid": "35215555"}`: `total_reviews` 6, `text_reviews` 5, `average_rating` 5, all 6 ratings 5 stars, `recommended_count` 4, sub-rating averages fit 3 of 5 and quality 5 of 5, and the 5 written reviews, newest first (rating, title, text, date, recommended, helpful votes, verified purchaser), with no reviewer names.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def hottopic(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/hottopic/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Hot Topic (1 credit)
grid = hottopic("search", {"query": "funko", "sort": "best_sellers", "page_size": 40})["data"]
print(grid["total"], [(i["pid"], i["name"], i["price"], i["promotions"]) for i in grid["items"][:5]])

# 2. One product with its variants (1 credit)
p = hottopic("product", {"pid": grid["items"][0]["pid"]})["data"]
print(p["name"], p["price"], p["was_price"], [(v["size"], v["availability"]) for v in p["variants"]])

# 3. Which stores near a ZIP can have it ready for pickup (1 credit)
s = hottopic("store-stock", {"pid": p["pid"], "zip": "11234"})["data"]
print(s["counts"], [(x["name"], x["availability"], x["stock_level"]) for x in s["stores"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `brand`, `brand_name`, `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search / category** - `query` (search) or `path`, `category_id`, `breadcrumbs` [{`name`, `url`}] (category), `filters`, `clearance`, `min_price`, `max_price`, `store_id`, `sort` (`default` when none), `page`, `page_size`, `total`, `has_more`, `count`, `items` [{`pid`, `name`, `url`, `image`, `price`, `was_price`, `price_is_from`, `rating`, `promotions`}], `facets` [{`name`, `label`, `options` [{`value`, `label`}]}], `price_ranges` [{`min`, `max`, `label`}].
- **categories** - `section_count`, `category_count`, `categories` [{`name`, `path`, `url`, `links` [{`name`, `path`, `url`, `heading`}]}].
- **product** - `pid`, `master_id`, `product_type` (the site's own type, e.g. `master` or `variant`), `name`, `url`, `product_brand`, `price`, `was_price`, `price_is_from`, `stock_status`, `available`, `availability`, `ship_to_me`, `ship_to_me_status`, `pre_order`, `ships_by`, `promotions` [{`text`, `detail`}], `rating`, `max_order_quantity`, `breadcrumbs`, `licenses` [{`name`, `url`}], `details`, `restrictions`, `options` [{`name`, `selected`, `values` [{`value`, `label`, `selectable`, `selected`}]}], `variant_count`, `variants` [{`sku`, `color`, `size`, `list_price`, `availability`}], `images`.
- **suggestions** - `query`, `count`, `found`, `suggestions` [{`text`, `in`, `search_query`}].
- **stores** - `zip`, `latitude`, `longitude`, `radius_mi`, `count`, `stores` [{`store_id`, `name`, `address` {`line1`, `line2`, `city`, `state`, `postal_code`, `country`}, `phone`, `latitude`, `longitude`, `distance_mi`, `hours` [{`days`, `hours`}], `url`}].
- **store-stock** - `pid`, `zip`, `latitude`, `longitude`, `radius_mi`, `count`, `counts` {`pickup_today`, `ship_to_store`, `unavailable`}, `stores` [the store fields plus `availability`, `available`, `stock_level`, `fulfillment`, `label`, `ready_time`, `presale`, `presale_ship_to_store`, `backorder`, `presale_text`, `curbside_text`].
- **reviews** - `pid`, `review_product_id`, `total_reviews`, `text_reviews`, `average_rating`, `rating_distribution`, `recommended_count`, `not_recommended_count`, `secondary_ratings_averages`, `question_count`, `answer_count`, `style_numbers`, `count`, `reviews` [{`id`, `rating`, `rating_max`, `title`, `text`, `submitted_at`, `recommended`, `helpful_votes`, `unhelpful_votes`, `verified_purchaser`, `incentivized`, `syndicated`, `secondary_ratings`, `photos`, `brand_response`}].

Prices are decimals in USD. `availability` on a product or variant is the site's own word (`online_only`, `in_store_only`, `pre_order`, `out_of_stock` and others).

## Guardrails

- Name the store "Hot Topic (hottopic.com)" or "BoxLunch (boxlunch.com)" on first mention, by the `brand` the answer carries, and give every price in USD.
- Prices: `price`, `was_price`, promotion text, ratings and counts are "as shown by Hot Topic" (or BoxLunch) at the `fetched_at` time. Never compute a discount, saving or "real" price from `was_price` or a promotion, never apply a promotion to a price yourself, and never call an item the cheapest, a bargain or a deal beyond the site's own words. Say that a price sort is the site's own order.
- Store stock: say "available for pickup today", "ships to the store" or "unavailable", with the site's own In Stock or Low Stock level. Never give or estimate a unit count.
- Reviews: never try to identify a reviewer. Quote a review's rating and title; summarize text rather than republishing it.
- Use: keep every use descriptive - answering the user's own question about an item, a category or a store at the moment they ask. Hot Topic's terms of use (which also cover BoxLunch) prohibit using any robot, spider, scraper or other data mining technology to monitor, extract data from, copy or distribute the site's materials. Do not store the answers, build a collection of products, prices or reviews from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Hot Topic or BoxLunch data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to products by name and `pid`; do not republish photos, product descriptions or review text.
- Never fabricate prices, ids, availability, store details, ratings or counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `pid` that is not 8 digits; a `url` that is not a Hot Topic or BoxLunch product or category link; a `brand` that contradicts the `url`; both `pid` and `url` naming different products; not exactly one of `path`, `url`, `category_id`; a filter name the brand does not offer (the message lists the allowed names), more than 5 values or 6 filters; `min_price` above `max_price`; a `store_id` that is not 4 digits; a `zip` that is not a known US ZIP code; both `zip` and a point; a `radius` other than 25, 50 or 100; a `sort` not in the list.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product id the brand does not have, or a path that is not a category.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- A page past the last returns `count` 0, not an error.
- Most calls answer in 3-6 seconds; `/reviews` takes 30 seconds or more (one call took about 80 seconds). Allow a client timeout of at least 120 s, and 180 s to be safe.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: grid } = await scavio.hottopic.search({ query: "funko", sort: "best_sellers" });
const { data: item } = await scavio.hottopic.product({ pid: "35215555" });
const { data: stock } = await scavio.hottopic.storeStock({ pid: "36606204", zip: "11234" });
const { data: menu } = await scavio.hottopic.categories({ brand: "boxlunch" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.hottopic.search(...)`, `category`, `categories`, `product`, `suggestions`, `stores`, `store_stock` and `reviews`, with the same parameter names as keyword arguments (in JavaScript, `storeStock`).

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_hottopic`, `get_hottopic_category`, `get_hottopic_categories`, `get_hottopic_product`, `get_hottopic_suggestions`, `get_hottopic_stores`, `get_hottopic_store_stock` and `get_hottopic_reviews`. Hot Topic is opt-in: add `hottopic` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,hottopic"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/hottopic-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api), [category](https://scavio.dev/docs/hottopic-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api), [categories](https://scavio.dev/docs/hottopic-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api), [product](https://scavio.dev/docs/hottopic-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api), [suggestions](https://scavio.dev/docs/hottopic-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api), [stores](https://scavio.dev/docs/hottopic-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api), [store stock](https://scavio.dev/docs/hottopic-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api), [reviews](https://scavio.dev/docs/hottopic-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api). Platform page: [scavio.dev/hottopic-api](https://scavio.dev/hottopic-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hot-topic-api).
