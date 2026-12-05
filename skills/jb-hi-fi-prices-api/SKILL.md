---
name: jb-hi-fi-prices-api
description: JB Hi-Fi API for JB Hi-Fi (jbhifi.com.au and jbhifi.co.nz, the Australian and New Zealand consumer electronics retailer; AUD or NZD) - prices with GST, the was price only when JB Hi-Fi shows one, promotion and cashback texts exactly as shown by JB Hi-Fi, in stock and on display flags per store (no unit counts), national delivery, click and collect and in-store status, ratings and reviews, as each site shows them to a visitor who is not signed in (on 2026-12-05 the search "airpods" on jbhifi.com.au matched 205 products; Apple AirPods 5 read A$219, in stock at 214 stores; Beats Studio Pro read A$264 with a was price of A$479 as shown by JB Hi-Fi, in stock at 210 stores and on display at 3, 4.45 stars from 134 ratings; 1,614 products were on sale; 218 locations were listed in Australia) with search with sorts and filters, one product in full, store stock by store id or postcode, the store finder, category, brand and deal listings, the site menu, the current catalogues, search box suggestions and reviews. 11 endpoints, 1 credit each; store-stock by postcode and reviews by SKU 2. No unit counts, no member prices.
version: 1.0.0
tags: jb-hi-fi, jbhifi, jbhifi-com-au, jbhifi-co-nz, jb-hi-fi-api, jb-hi-fi-prices, jb-hi-fi-stock, jb-hi-fi-store-stock, jb-hi-fi-deals, jb-hi-fi-stores, jb-hi-fi-catalogue, australia, new-zealand, australian-electronics, electronics, consumer-electronics, gaming, tvs, headphones, ecommerce, product-search, product-data, product-prices, was-price, cashback, store-stock, stock-checker, on-display, click-and-collect, store-locator, store-hours, reviews, ratings, search-suggestions, catalogues, aud, nzd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/jbhifi-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api
---

# JB Hi-Fi Prices API - Store Stock, Was Prices, Deals, Reviews

Read JB Hi-Fi (jbhifi.com.au and jbhifi.co.nz, the Australian and New Zealand consumer electronics retailer): search, one product in full, store stock, the store finder, category, brand and deal listings, the site menu, the current catalogues, search box suggestions and reviews. All 11 endpoints return structured JSON and cost 1 credit each; store-stock by postcode and reviews by SKU cost 2.

**The one fact to get right: store stock is two flags per store, not a count.** `/store-stock` gives, for each store asked (up to 20 store ids, or the stores nearest a postcode), `in_stock` (the store holds the product) and `on_display` (it has one on display), as JB Hi-Fi's product page shows them. JB Hi-Fi shows no unit counts. `/product` also carries the totals (`stores.in_stock_count`, `on_display_count`, counts by state and the store ids). Store ids and SKUs differ between `country` au (AUD, default) and nz (NZD).

Five limits shape every answer, so say them plainly:
- **Was prices are as shown by JB Hi-Fi.** `was_price` is the struck-through price, returned only when the page shows one (null otherwise); `labels`, promotion names and `price_after_cashback` are as shown. Scavio computes no saving. Report them as "as shown by JB Hi-Fi", never as a real saving.
- **Prices include GST.** `price_excluding_gst` is as the page states it.
- **Marketplace items have no store availability.** For a Marketplace item (`marketplace` true) the store flags are null.
- **Not available: unit counts per store, questions and answers, member (Perks) prices.**
- **Credits.** 1 credit a call; `/store-stock` with a `postcode` 2, `/reviews` by `sku` 2. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

JB Hi-Fi publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `big-w-stock-checker-api` for Big W, `bunnings-stock-checker-api` for Bunnings, `currys-prices-api` for Currys.

## When to trigger

Use this skill when the user asks to:
- Check which JB Hi-Fi stores near an Australian or New Zealand postcode have a product in stock or on display
- Search JB Hi-Fi and read prices, was prices as shown, promotion end dates, availability and ratings
- Read one JB Hi-Fi product's model number, EAN, specs, special and bonus offers, release date and per-state store counts
- Browse a JB Hi-Fi collection, a brand inside a collection, or the on-sale, hottest or clearance deals
- Find JB Hi-Fi stores near a postcode or in a state, with this week's hours and services
- Read JB Hi-Fi customer reviews, the current catalogues or the search box suggestions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A JB Hi-Fi call costs 1 credit (2 for store stock by postcode or reviews by SKU), so 50 credits cover 50 searches.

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
| `POST /api/v1/jbhifi/search` | Products for keywords, 36, 72 or 100 a page, with eight sorts and facet filters | 1 |
| `POST /api/v1/jbhifi/product` | One product in full: price, was price, offers, availability, store counts by state, specs, variants | 1 |
| `POST /api/v1/jbhifi/store-stock` | In stock and on display flags per store, by store ids or the stores nearest a postcode | 1 (postcode 2) |
| `POST /api/v1/jbhifi/stores` | Stores nearest a postcode or all, by state or type, with hours and services | 1 |
| `POST /api/v1/jbhifi/category` | One collection's products, with sorts and filters | 1 |
| `POST /api/v1/jbhifi/brand` | One brand's products, optionally inside a collection | 1 |
| `POST /api/v1/jbhifi/deals` | On-sale, hottest or clearance deals, or any deals collection | 1 |
| `POST /api/v1/jbhifi/categories` | The site menu with collection paths | 1 |
| `POST /api/v1/jbhifi/catalogues` | The current catalogues with their dates | 1 |
| `POST /api/v1/jbhifi/suggestions` | Search box suggestions: queries, products and collections | 1 |
| `POST /api/v1/jbhifi/reviews` | One product's customer reviews with the rating distribution | 1 (by SKU 2) |

## Workflow

1. **Pick the market.** `country` au (default) or nz on every call (or send a link).
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `collection` path, `/brand`, or `/deals`.
3. **Read one product.** `/product` with `handle` (`items[].handle`), `sku` or `url`.
4. **Check stores.** `/store-stock` with the product and a `postcode` (2 credits) or `store_id` from `/stores` (1 credit).
5. **Reviews.** `/reviews` with `handle` (1 credit) or `sku` (2).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | all | `au` (default, jbhifi.com.au, AUD) or `nz` (jbhifi.co.nz, NZD). A link sets it |
| `query` | search (required) | Keywords, 1-150 characters, e.g. `airpods` |
| `query` | suggestions (required) | The text typed so far, 2-60 characters, e.g. `ps5`; a SKU finds its product |
| `handle` | product, store-stock, reviews | A product handle (`items[].handle`, e.g. `apple-airpods-5`). Send `handle`, `sku` or `url` |
| `sku` | product, store-stock, reviews | A JB Hi-Fi SKU of the market (e.g. `640446`) |
| `url` | product, store-stock, reviews | A jbhifi.com.au or jbhifi.co.nz product link (sets `country`) |
| `store_id` | store-stock | 1-20 store ids of the market (`stores[].store_id`): a list, a number or comma-separated. Send `store_id` or `postcode` |
| `postcode` | store-stock, stores | A 4-digit postcode: the stores nearest it |
| `limit` | store-stock | With `postcode`: stores to return, 1-50 (default 10) |
| `state` | stores | Australia: ACT, NSW, NT, QLD, SA, TAS, VIC, WA. New Zealand: North Island or South Island |
| `type` | stores | `store`, `home` (JB Hi-Fi Home) or `warehouse` |
| `limit` | stores | Stores to return, 1-300 (default 20 near a postcode, else all) |
| `category` | category (required), brand | A collection path from `/categories` (`menus[].collection`, e.g. `/collections/tvs`) or a collection link |
| `brand` | brand (required), search, category, deals | A brand as the facets write it (`facets.Brand[].value`), e.g. `SONY`, `SAMSUNG` |
| `deal` | deals | `on_sale` (default), `hottest` or `clearance`. Send `deal` or `collection` |
| `collection` | deals | Any deals or clearance collection path from `/categories` |
| `filters` | search, category, brand, deals | Facet filters as the listing names them: `{name: value or [values]}`, e.g. `{"Category": "Gaming monitors"}` |
| `sort` | search, category, brand, deals | `relevance` (default), `price_asc`, `price_desc`, `newest`, `oldest`, `name_asc`, `name_desc`, `rating_desc` |
| `page` | search, category, brand, deals | 1-8 |
| `page_size` | search, category, brand, deals | 36 (default), 72 or 100 |
| `page` | reviews | 1-5: page 1 holds 8 reviews, each further page up to 30 |

## Examples

### Search

`/search` with `{"query": "airpods"}`: `total` 205, 36 a page. First row, abridged:

```json
{
  "position": 1,
  "sku": "911473",
  "handle": "apple-airpods-5",
  "title": "Apple AirPods 5",
  "brand": "APPLE",
  "model_number": "MKFW4X/A",
  "price": 219,
  "price_excluding_gst": 199.09,
  "was_price": null,
  "currency": "AUD",
  "labels": ["TRADE IN YOUR OLD AIRPODS"],
  "promotion_ends_at": "2026-12-24T12:59:00+00:00",
  "availability": { "overall_status": "InStock", "delivery_status": "InStock", "click_and_collect_status": "InStock", "in_store_status": "InStock" },
  "in_stock_store_count": 214,
  "seller": "JB Hi-Fi",
  "rating": 3.67,
  "review_count": 12
}
```

### One product and store stock

`/product` with `{"sku": "640446"}`: Beats Studio Pro ANC Over-Ear Wireless Headphones (Black), `ean` 194253715108, `price` 264, `was_price` 479 and label "On Sale" as shown by JB Hi-Fi, promotion running to 2027-01-06, `stores` {`in_stock_count` 210, `on_display_count` 3, by state NSW 59, VIC 58, QLD 42 ...}, `rating` 4.45. `/store-stock` with `{"handle": "apple-airpods-5", "store_id": [99, 2]}`: Claremont Quarter (WA) and Camberwell (VIC), both `in_stock` true, `on_display` false.

### Stores, deals and more

`/stores` with `{"postcode": "2000", "limit": 5}`: 218 locations in Australia; nearest City - Strand Arcade Pitt St Mall, 412-414 George Street, Sydney, 1.1 km, with this week's hours (late night to 21:00 on 2026-12-09) and click and collect. `/deals` (on_sale): 1,614 products; one row, as shown by JB Hi-Fi: a Kodak Charmera keychain camera at A$45 with a was price of A$64.95. `/catalogues`: Crackin Xmas Deals (December 3rd - December 24th) and Chrissy Gift Guide. `/reviews` with `{"sku": "640446"}`: 95 reviews with text, distribution 5 stars 98, 4 stars 21, 1 star 11, no reviewer names.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def jb(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/jbhifi/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. The 10 stores nearest Melbourne CBD that hold the product (2 credits)
stock = jb("store-stock", {"handle": "apple-airpods-5", "postcode": "3000"})["data"]
print([(s["name"], s["distance_km"], s["on_display"]) for s in stock["stores"] if s["in_stock"]])

# 2. Clearance products, sorted by price from low to high (1 credit)
deals = jb("deals", {"deal": "clearance", "sort": "price_asc"})["data"]
print(deals["total"], [(i["title"][:40], i["price"], i["was_price"]) for i in deals["items"][:3]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `market` {`store`, `country`, `site`, `currency`, `language`} and `notes`.

- **item** (search, category, brand, deals) - `position`, `sku`, `handle`, `url`, `title`, `brand`, `model_number`, `ean`, `price`, `price_excluding_gst`, `was_price`, `price_after_cashback`, `cashback_amount`, `currency`, `labels`, `promotion_ends_at`, `availability` {`overall_status`, `statement`, `delivery_status`, `click_and_collect_status`, `in_store_status`, `can_buy_online` ...}, `in_stock_store_count`, `marketplace`, `seller`, `rating`, `review_count`, `category`, `image`, `key_features`, `variants`.
- **lists** (search, category, brand, deals) - `page`, `page_size`, `sort`, `filters_applied`, `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets` {name: [{`value`, `count`}]}, `price_range`, `redirected_to`; search adds `query`, category adds `category` and `url`, brand adds `brand` and `category`, deals adds `deal`, `collection` and `url`.
- **product** - `sku`, `handle`, `url`, `name`, `brand`, `model_number`, `ean`, `condition`, `price`, `price_excluding_gst`, `was_price`, `price_after_cashback`, `cashback_amount`, `currency`, `on_promotion`, `labels`, `promotion` {`name`, `label`, `starts_at`, `ends_at`}, `offers[]` {`type`, `sub_type`, `label`, `heading`, `starts_at`, `ends_at`}, `bonus_skus`, `availability`, `limit_per_order`, `release_date`, `stores` {`in_stock_count`, `on_display_count`, `in_stock_by_state`, `in_stock_store_ids`, `on_display_store_ids`}, `rating`, `review_count`, `marketplace`, `seller`, `marketplace_seller`, `key_features`, `specs[]` {`name`, `value`}, `category`, `images`, `variants[]` {`sku`, `options`, `price`, `handle`, `url`}.
- **store-stock** - `sku`, `handle`, `name`, `url`, `price`, `was_price`, `currency`, `availability`, `marketplace`, `in_stock_count`, `on_display_count`, `postcode`, `center`, `count`, `in_stock_here`, `stores[]` {`store_id`, `name`, `type`, `suburb`, `state`, `postcode`, `distance_km`, `in_stock`, `on_display`}.
- **stores** - `postcode`, `center`, `filters_applied`, `total_stores`, `matched`, `count`, `stores[]` {`store_id`, `name`, `type` (Store, Home, Warehouse), `address`, `phone`, `latitude`, `longitude`, `distance_km`, `time_zone`, `hours`, `hours_this_week`, `hours_changes`, `click_and_collect`, `in_store_pickup`, `delivery`, `region_type`, `categories_ranged`}.
- **categories** - `count`, `total`, `collections`, `menus[]` {`name`, `url`, `collection`, `children`}.
- **catalogues** - `count`, `catalogues[]` {`title`, `dates`, `viewer_url`, `cover_image`}, `page_url`.
- **suggestions** - `query`, `count`, `queries[]` {`text`}, `products[]` {`title`, `handle`, `url`, `brand`, `type`, `price`, `currency`, `available`, `image`}, `collections[]` {`title`, `collection`, `url`}.
- **reviews** - `sku`, `handle`, `name`, `url`, `page`, `total`, `total_pages`, `has_more`, `count`, `reviews[]` {`id`, `rating`, `title`, `text`, `submitted_at`, `recommended`, `pros`, `cons`, `helpful_votes`, `unhelpful_votes`, `photo_count`, `video_count`, `secondary_ratings`, `badges`, `syndicated`, `product_sku`, `product_name`, `retailer_responses`}, `rating`, `rating_count`, `recommended_count`, `not_recommended_count`, `rating_distribution`.

## Guardrails

- Name it "JB Hi-Fi (the Australian and New Zealand consumer electronics retailer)" on first mention.
- Store scope: stock is a yes or no per store (plus on display). Name the store next to it, and never turn the flags or the store counts into unit counts.
- Prices: was prices, labels, promotions and cashback prices are "as shown by JB Hi-Fi". Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time and the currency (AUD or NZD).
- No personal names: reviewer names, ids and locations are never returned.
- Use: keep any use descriptive - looking up products, prices, store availability and reviews for a shopping decision.
- Links and content: refer to products by name and SKU; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild JB Hi-Fi's catalogue.
- Terms: Scavio does not store JB Hi-Fi data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. JB Hi-Fi's terms license its site for personal, non-commercial use; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, SKUs, store ids or stock flags. Only return what the API returned, with the market it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `category` or `brand`; none of `handle`, `sku` or `url`; neither `store_id` nor `postcode` on store-stock; more than 20 store ids; a `sort`, `deal` or `type` not listed; a `page` past 8.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, collection or postcode.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api).
- `502` and `503` mean JB Hi-Fi data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Listings, stores, catalogues and reviews are slow pages. Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.121.0
npm install scavio@0.122.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.jbhifi.search({ query: "airpods" });
const { data: product } = await scavio.jbhifi.product({ sku: "640446" });
const { data: stock } = await scavio.jbhifi.storeStock({ handle: "apple-airpods-5", postcode: "2000" });
const { data: deals } = await scavio.jbhifi.deals({ deal: "clearance" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.jbhifi.search(...)`, `product`, `store_stock`, `stores`, `category`, `brand`, `deals`, `categories`, `catalogues`, `suggestions` and `reviews`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 11 endpoints as tools: `search_jbhifi`, `get_jbhifi_product`, `get_jbhifi_store_stock`, `get_jbhifi_stores`, `get_jbhifi_category`, `get_jbhifi_brand`, `get_jbhifi_deals`, `get_jbhifi_categories`, `get_jbhifi_catalogues`, `get_jbhifi_suggestions` and `get_jbhifi_reviews`. JB Hi-Fi is opt-in: add `jbhifi` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,jbhifi"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/jbhifi-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [product](https://scavio.dev/docs/jbhifi-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [store-stock](https://scavio.dev/docs/jbhifi-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [stores](https://scavio.dev/docs/jbhifi-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [category](https://scavio.dev/docs/jbhifi-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [brand](https://scavio.dev/docs/jbhifi-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [deals](https://scavio.dev/docs/jbhifi-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [categories](https://scavio.dev/docs/jbhifi-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [catalogues](https://scavio.dev/docs/jbhifi-catalogues?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [suggestions](https://scavio.dev/docs/jbhifi-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api), [reviews](https://scavio.dev/docs/jbhifi-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api). Platform page: [scavio.dev/jbhifi-api](https://scavio.dev/jbhifi-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=jb-hi-fi-prices-api).
