---
name: mercato-grocery-api
description: Mercato API for Mercato (mercato.com, the US online marketplace for independent grocers, butchers, bakeries and specialty food shops; US only, USD) - what a product costs at each independent store that lists it, per item or per pound, sale prices with the offer, limit and end time, stock, and each store's order minimum, delivery fee to a ZIP, delivery and pickup windows, rating and reviews, as mercato.com shows them to a visitor who is not signed in (on 2026-12-02 the search "olive oil" in ZIP 11201 (Brooklyn) matched 166 stores; Filippo Berio Extra Virgin Olive Oil 50.7 fl oz read $15.99 at Dumbo Market, $32.47 at Foodtown of Brooklyn Heights and $36.99 at a CTown; Sahadi's, 1.0 mi away, listed 53 matching products with a $25 order minimum and delivery from $13.59; Dumbo Market had 78 discounted items, yellow bananas $0.49 a pound instead of $0.99; Captain Marden's Seafoods offered 1,375 delivery slots over the next 30 days) with search across the stores near a ZIP, the stores serving a ZIP, one store's page, a store's products by keyword, category and sort, a store's deals, one store's listing of a product, one product across stores, a store's category tree, store reviews, store business details and delivery and pickup windows. 11 endpoints, 1 credit each. Prices are set per store; Mercato shows no UPC or SKU.
version: 1.0.0
tags: mercato, mercato-com, mercato-api, mercato-grocery, mercato-prices, mercato-stores, mercato-deals, mercato-delivery, independent-grocers, independent-grocery, specialty-food, butcher, bakery, fishmonger, cheese-shop, gourmet-grocery, local-grocery, grocery, grocery-prices, grocery-api, grocery-delivery, store-prices, price-per-store, price-per-pound, price-comparison, sale-prices, deals, delivery-fees, delivery-slots, pickup, order-minimum, store-reviews, snap-eligible, organic, nutrition, zip-code, new-york, brooklyn, us-grocery, usd, product-data, price-monitoring, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/mercato-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api
---

# Mercato API - Independent Grocery Prices per Store, Deals, Delivery Slots

Read Mercato (mercato.com, the US online marketplace for independent grocers, butchers, bakeries and specialty food shops) store by store: search across the stores near a ZIP, the stores that serve a ZIP, one store's page, products and deals, one store's listing of a product, one product across stores, a store's categories, reviews and business details, and its delivery and pickup windows. All 11 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: every price belongs to one store.** Each store on Mercato sets its own prices, so the same product differs from store to store. Measured 2026-12-02 for ZIP 11201: Filippo Berio Extra Virgin Olive Oil 50.7 fl oz (`product_id` 55043) read $15.99 at Dumbo Market (66 Front St), $32.47 at Foodtown of Brooklyn Heights and $36.99 at CTown Supermarkets (2115 Pitkin Avenue). Always name the store next to a price, and never call one store's price "the Mercato price".

Five limits shape every answer, so say them plainly:
- **Some calls need a ZIP.** `/search`, `/stores`, `/product-global` and `/delivery-slots` take a 5-digit US `zip` and answer for the stores that deliver to it or offer pickup near it. Store-scoped calls (store, store-products, deals, product, categories, store-reviews, store-info) need no ZIP: the price is the store's own either way.
- **Per item or per pound.** `price` is per `price_unit` (each, or lb). `pricing_type` is unit, pound or unitPound (sold each at a price per pound: `price` is one item, `price_per_lb` the store's per-pound price). `estimated` true means a weighed item whose final price depends on its weight.
- **No UPC or SKU.** Mercato shows no barcode, SKU or part number. The ids are `store_product_id` (one store's listing, the input of `/product`) and `product_id` (the product across stores, the input of `/product-global`).
- **US only, USD.** Prices are US dollars as numbers (9 = $9.00).
- **Credits.** Every call costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Mercato publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `instacart-api` for the same product at Instacart stores near a ZIP, `whole-foods-grocery-data`, `kroger-grocery-data` and `aldi-grocery-data` for chain grocers.

## When to trigger

Use this skill when the user asks to:
- Find which independent grocers, butchers, bakeries or specialty shops near a US ZIP carry a product on Mercato, and at what price at each
- Compare one product's price across Mercato stores, or across Mercato and chain grocers
- List the Mercato stores serving a ZIP with distance, order minimum, delivery fee, next delivery and pickup, SNAP acceptance and rating
- Read one store's products by keyword or category, sorted by price, popularity or name
- List a store's discounted items with the original price, sale price, offer, limit and end time
- Read one listing's price, per-pound price, stock, weight, claims, ingredients and nutrition
- Check a store's delivery and pickup windows and fees for the next 30 days, its hours, rating and reviews

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Mercato call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/mercato/search` | The stores near a ZIP that list a product, nearest first, 9 stores a page, each with up to 15 matching products priced at that store | 1 |
| `POST /api/v1/mercato/stores` | The stores serving a ZIP, nearest first, 9 a page: distance, order minimum, delivery fee, next delivery and pickup, SNAP, rating, item count | 1 |
| `POST /api/v1/mercato/store` | One store's page by slug: hours, about, order minimum, rating, aisles, the first 20 products, groupings (Featured, Popular in My Area, New Items) and delivery ZIPs | 1 |
| `POST /api/v1/mercato/store-products` | One store's products by keyword and / or category, 20 a page, sorted by featured, popularity, price or name | 1 |
| `POST /api/v1/mercato/deals` | One store's discounted items, 20 a page, with original and sale price, the offer, its limit and end time | 1 |
| `POST /api/v1/mercato/product` | One store's listing of a product: price, per-pound price, stock, weight, claims, ingredients, nutrition, the store and its delivery options | 1 |
| `POST /api/v1/mercato/product-global` | One product as a visitor in a ZIP sees it: the price at the store shown first, and the other stores that list it (not priced here) | 1 |
| `POST /api/v1/mercato/categories` | One store's category tree in three levels with the store's item count in each, and its filters | 1 |
| `POST /api/v1/mercato/store-reviews` | One store's reviews, newest first, 20 a page: rating 1-5, comment, date, likes, replies | 1 |
| `POST /api/v1/mercato/store-info` | One store's published business details by slug or id: address, phone, rating, description, delivery ZIPs, featured products | 1 |
| `POST /api/v1/mercato/delivery-slots` | One store's delivery and pickup windows for the next 30 days for a ZIP, with the fee per window (nothing is booked) | 1 |

## Workflow

1. **Find the stores.** `/search` with `zip` and `query` for the stores that list a product (each with its matching products and prices), or `/stores` with `zip` for every store serving it. Each store carries `store_id` and `slug`.
2. **Go into one store.** `/store-products` with `store` (the slug) and `query`, `category_id` or `sort` for its full list; `/deals` for its discounted items; `/categories` with `store_id` for the category ids.
3. **Read one listing.** `/product` with a `store_product_id` for that store's price, stock and nutrition.
4. **Find a product at other stores.** `/product-global` with `product_id` and `zip` lists the other stores with their `store_product_id`; send each to `/product` for that store's price (one call each).
5. **Plan the order.** `/delivery-slots` with `store_id` and `zip` for the windows and fees; `/store-info` and `/store-reviews` for the store's details and reviews.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `zip` | search, stores, product-global, delivery-slots (required) | A 5-digit US ZIP code, e.g. `11201` |
| `query` | search (required), store-products | What to look for, 1-200 characters, e.g. `olive oil` |
| `store` | store, store-products, deals (required) | A store slug (`stores[].slug`, e.g. `sahadis`) or a mercato.com/shop/... store link |
| `store` | store-info (required) | A store slug, its store id (e.g. `59`) or a store link |
| `store_id` | categories, store-reviews, delivery-slots (required) | A store id (`stores[].store_id`, e.g. `59`) |
| `category_id` | search, store-products | A category id (`categories[].category_id`, e.g. `120` Pantry, `111` Meat); the ids are the same at every store |
| `sort` | store-products | `featured`, `popularity`, `price` or `name`. Without it: the site's own order (relevance for a query) |
| `order` | store-products | `asc` or `desc`, with `sort` only (default desc for featured and popularity, asc for price and name) |
| `page` | search, stores | 1-40, 9 stores a page |
| `page` | store-products, deals, store-reviews | 1-250, 20 a page |
| `store_product_id` | product (required) | One store's listing of a product (`products[].store_product_id`, e.g. `2898940`) |
| `product_id` | product-global | The product across stores (`products[].product_id`, e.g. `55043`). Send `product_id` or `url` |
| `url` | product-global | A mercato.com/item/<name>/<id> product link, instead of `product_id` |

## Examples

### One product at several stores

`/search` with `{"zip": "11201", "query": "olive oil"}`: `total_stores` 166, 9 a page, nearest first. One store, abridged to one product:

```json
{
  "position": 1,
  "store_id": 59,
  "slug": "sahadis",
  "name": "Sahadi's",
  "neighborhood": "Brooklyn Heights",
  "distance_text": "1.0 mi",
  "order_minimum": 25,
  "delivery_fee": 13.59,
  "delivery_fee_text": "From $13.59",
  "next_delivery": "today",
  "accepts_snap": false,
  "rating": 4.5,
  "review_count": 2797,
  "listings_count": 1107,
  "matching_products_total": 53,
  "products": [
    {
      "store_product_id": 11083063,
      "product_id": 1668563,
      "name": "Graza Sizzle Extra Virgin Olive Oil - 25.3 Fluid Ounces",
      "brand": "Graza",
      "price": 19.75,
      "price_text": "$19.75 each",
      "price_unit": "each",
      "pricing_type": "unit",
      "on_sale": false,
      "net_weight": "1.62 lb",
      "in_stock": true,
      "store_name": "Sahadi's"
    }
  ]
}
```

On the same page Graza Sizzle 25.3 fl oz read $17.99 at Fresh Start Marketplace, $18.99 at Dumbo Market (66 Front St) and $22.39 at Foodtown of Brooklyn Heights.

### A per-pound item and a deal

`/product` with `{"store_product_id": 2898940}`: Almonds - Roasted, Unsalted at Sahadi's, `price` 9, `price_text` "$9.00 each ($9.00/LB)", `pricing_type` unitPound, `price_per_lb` 9, `estimated` true, `net_weight` "1 lb", in stock. `/deals` with `{"store": "dumbo-market-66-front-st"}`: 78 discounted items; Yellow Bananas `original_price` 0.99, `sale_price` 0.49 per lb, `sale_offer` "$0.50 off", `sale_limit` "100 lb", `sale_ends_at` 2026-12-03T05:00:00Z.

### Delivery windows

`/delivery-slots` with `{"store_id": 782, "zip": "02481"}`: Captain Marden's Seafoods, Wellesley MA, America/New_York, 2026-12-02 to 2026-12-31, order minimum $10, 1,375 delivery slots and 1,583 pickup slots, delivery windows at $5.99.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def mercato(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/mercato/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. One product's price at each store near a ZIP (1 credit)
res = mercato("search", {"zip": "11201", "query": "olive oil"})["data"]
for s in res["stores"]:
    for p in s["products"]:
        if p["product_id"] == 55043:
            print(s["name"], s["distance_text"], p["price"], p["price_unit"])

# 2. Olive oils in one store, lowest price first (1 credit)
items = mercato("store-products", {"store": "sahadis", "query": "olive oil", "sort": "price", "order": "asc"})["data"]
print(items["total"], [(p["name"], p["price_text"]) for p in items["products"][:3]])

# 3. That store's discounted items (1 credit)
deals = mercato("deals", {"store": "sahadis"})["data"]
print(deals["total"], [(p["name"], p["original_price"], p["sale_price"]) for p in deals["products"][:3]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` (mercato), `country` (us), `currency` (USD) and `language` (en-US), plus `notes` that explain the fields.

- **product row** (search, store, store-products, deals, related products) - `position`, `store_product_id`, `product_id`, `name`, `brand`, `url`, `image`, `price`, `price_text`, `price_unit`, `pricing_type`, `price_per_lb`, `estimated`, `on_sale`, `original_price`, `sale_price`, `original_price_text`, `sale_price_text`, `sale_offer`, `sale_limit`, `sale_ends_at`, `net_weight`, `packaging_type`, `packaging_size`, `quantity_increment`, `minimum_quantity`, `quantity_unit`, `in_stock`, `not_available`, `organic`, `snap_eligible`, `national_shipping`, `claims`, `ingredients`, `store_id`, `store_slug`, `store_name`.
- **store row** (search, stores) - `position`, `store_id`, `slug`, `name`, `type`, `neighborhood`, `address`, `phone`, `description`, `distance_text`, `distance_miles`, `order_minimum`, `order_minimum_text`, `delivery_fee`, `delivery_fee_text`, `delivery_fee_with_mercato_green_text`, `shipping_fee_text`, `next_delivery`, `next_pickup`, `same_day_delivery`, `national_shipping`, `accepts_snap`, `rating`, `review_count`, `favorites`, `listings_count`, `url`; search adds `matching_products_total` and `products[]`.
- **search / stores** - `zip`, `query` and `category_id` (search), `page`, `total_stores`, `count`, `has_more`, `stores[]`, `aisles[]` {`category_id`, `name`} (search).
- **store** - `store_requested`, `store_matches`, `store_id`, `slug`, `name`, `type`, `neighborhood`, `address`, `phone`, `url`, `story_header`, `joined_mercato`, `hours`, `about[]` {`name`, `entries`}, `order_minimum`, `order_minimum_text`, `delivery_fee_text`, `offer_text`, `listings_count`, `rating`, `review_count`, `favorites`, `next_pickup`, `same_day_delivery`, `accepts_snap`, `contains_discounted_products`, `temporarily_unavailable`, `aisles[]` {`category_id`, `name`, `selected`}, `filters`, `products_total`, `products[]` (first 20), `groupings[]` {`grouping_type`, `name`, `total`, `products`}, `delivery_zips`.
- **store-products / deals** - `store_requested`, `store_used` {`store_id`, `slug`, `name`}, `store_matches`, `query`, `category_id`, `category`, `sort`, `order` (store-products), `grouping` (deals), `page`, `total`, `count`, `has_more`, `products[]`, `subcategories[]` {`category_id`, `name`} and `aisles` (store-products).
- **product** - `store_product_id_requested`, `store_product_id`, `product_id`, `name`, `brand`, `url`, `image`, `images`, the price fields of the product row, `net_weight`, `quantity_increment`, `minimum_quantity`, `quantity_unit`, `in_stock`, `not_available`, `not_available_in_area`, `organic`, `snap_eligible`, `national_shipping`, `claims`, `description` (at most 280 characters), `description_truncated`, `ingredients`, `nutrition` {`servings_per_container`, `serving_size`, `calories`, `nutrients[]` {`name`, `amount`, `daily_value`}} (null when the listing has none), `favorites`, `seller` {`store_id`, `slug`, `name`, `type`, `neighborhood`, `address`, `phone`, `rating`, `review_count`, `url`}, `same_day_delivery`, `next_day_delivery`, `pickup`.
- **product-global** - `zip`, `product_id_requested`, `product_id`, `name`, `brand`, `url`, `category`, `breadcrumbs[]` {`name`, `category_id`}, `store_used` (the store the site shows first for the ZIP), `offer` (that store's listing, as product returns it), `other_stores_count`, `other_stores[]` {`position`, `store_slug`, `store_name`, `store_product_id`, `rating`, `review_count`, `store_url`}, `related_products[]`.
- **categories** - `store_id`, `total_items`, `count`, `node_count`, `categories[]` {`category_id`, `name`, `count`, `subcategories[]`}, `filters[]` {`name`, `count`, `options[]` {`filter_id`, `name`, `description`, `count`}}, `snap_eligible`.
- **store-reviews** - `store_id`, `store_matches`, `total`, `page`, `count`, `has_more`, `reviews[]` {`position`, `review_id`, `rating`, `comment`, `posted_at`, `posted_ago`, `likes`, `reply_count`}.
- **store-info** - `store_requested`, `store_matches`, `store_id`, `slug`, `name`, `type`, `status`, `description`, `story_header`, `address` {`line1`, `city`, `state`, `zip`, `country`, `full`}, `phone`, `phone_international`, `rating`, `review_count`, `favorites`, `logo`, `url`, `delivery_zips`, `featured_products[]` {`name`, `product_id`, `url`}.
- **delivery-slots** - `zip`, `store_id`, `store_requested`, `store_matches`, `store_name`, `store_address`, `time_zone`, `start_date`, `end_date`, `max_days`, `order_minimum`, `delivery_in_range`, `pickup_in_range`, `shipping_in_range`, `delivery_available`, `pickup_available`, `shipping_available`, `curbside_pickup`, `delivery_slots_available`, `pickup_slots_available`, `delivery[]` {`date`, `windows[]` {`start_hour`, `slots`, `delivery_fee`, `delivery_fee_text`, `original_delivery_fee_text`, `fee_discounted`}}, `pickup[]` {`date`, `windows[]` {`start_hour`, `slots`}}.

## Guardrails

- Name it "Mercato (mercato.com, the US online marketplace for independent grocers, butchers, bakeries and specialty food shops)" on first mention.
- Store scope: every price, stock flag and deal is one store's. Always name the store (and the ZIP when one was sent) next to a price.
- Prices: say per item or per pound, and that a weighed item (`estimated` true) is an estimate; give the `fetched_at` time. A sale price comes with its offer, limit and `sale_ends_at`.
- Product-global: `other_stores` are listed without prices; price each with `/product` before comparing, and say how many stores you priced.
- Identifiers: there is no UPC or SKU. Match the same product across stores by `product_id`, never by a guessed barcode.
- Reviews: summarise; reviewer names are not returned, and comments are the reviewers' own words: do not repeat any personal name a comment mentions.
- Use: keep any use descriptive - comparing prices, deals, fees and delivery windows for a shopping or pricing decision.
- Links and content: refer to products by name and id and to stores by name; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Mercato's catalogue or store directory.
- Not covered: search suggestions, store circulars, cart, ordering and checkout, booking a delivery slot, prices outside the US, price history.
- Terms: Scavio does not store Mercato data: each call fetches the public page data at the moment the request asks for it and returns what it shows as JSON, with no response cache. Mercato's terms claim rights in its compilation of content; read the current terms and get your own advice. This is not legal advice.
- Never fabricate prices, store ids, product ids, fees or slots. Only return what the API returned, with the store (and ZIP) it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing or malformed `zip`; a `sort` or `order` not listed; `order` without `sort`; a `page` beyond its limit.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown store slug or id, a store product id or product id Mercato does not have, or a product no store near the ZIP lists.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api).
- `502` and `503` mean Mercato data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Allow a client timeout of at least 120 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.117.0
npm install scavio@0.118.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.mercato.search({ zip: "11201", query: "olive oil" });
const { data: items } = await scavio.mercato.storeProducts({ store: "sahadis", query: "olive oil", sort: "price", order: "asc" });
const { data: listing } = await scavio.mercato.product({ store_product_id: 2898940 });
const { data: slots } = await scavio.mercato.deliverySlots({ store_id: 782, zip: "02481" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.mercato.search(...)`, `stores`, `store`, `store_products`, `deals`, `product`, `product_global`, `categories`, `store_reviews`, `store_info` and `delivery_slots`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 11 endpoints as tools: `search_mercato`, `get_mercato_stores`, `get_mercato_store`, `get_mercato_store_products`, `get_mercato_deals`, `get_mercato_product`, `get_mercato_product_global`, `get_mercato_categories`, `get_mercato_store_reviews`, `get_mercato_store_info` and `get_mercato_delivery_slots`. Mercato is opt-in: add `mercato` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.119.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,mercato"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/mercato-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [stores](https://scavio.dev/docs/mercato-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [store](https://scavio.dev/docs/mercato-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [store-products](https://scavio.dev/docs/mercato-store-products?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [deals](https://scavio.dev/docs/mercato-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [product](https://scavio.dev/docs/mercato-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [product-global](https://scavio.dev/docs/mercato-product-global?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [categories](https://scavio.dev/docs/mercato-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [store-reviews](https://scavio.dev/docs/mercato-store-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [store-info](https://scavio.dev/docs/mercato-store-info?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api), [delivery-slots](https://scavio.dev/docs/mercato-delivery-slots?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api). Platform page: [scavio.dev/mercato-api](https://scavio.dev/mercato-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=mercato-grocery-api).
