---
name: veepee-api
description: Veepee API for the Veepee marketplace (veepee.fr's public marketplace catalogue - home, leisure and beauty products from partner sellers; France only, EUR) - what a marketplace item costs, the struck-through reference price as the page labels it (the seller's lowest price of the last 30 days or a comparison price) and the discount shown, each size or colour variant's price, the seller with its delivery and return terms, the delivery estimate and cost, as veepee.fr shows them to a visitor who is not signed in (on 2026-11-30 Dyson vacuums between 200 and 600 EUR returned 28 items; the V15 Detect Absolute read 469 EUR against a 30-day lowest price of 799, -41%; Cuisinox's Gourmet - Poêle pan started at 59.90 EUR for 24 cm, 69.90 for 28 cm and 79.90 for 32 cm against a comparison price of 85.60, delivery 4.50 EUR, free from 70 EUR; the Dyson brand page listed 120 items) with the category tree, a category's products (48 a page, 3 sorts, filters for brand, colour, gender, product type and price), one product in full and a brand's products (24 a page). 4 endpoints, 1 credit each. Flash sales and keyword search are members-only and not covered; no reviews.
version: 1.0.0
tags: veepee, veepee-api, veepee-fr, veepee-marketplace, vente-privee, veepee-prices, veepee-products, veepee-brands, veepee-categories, french-marketplace, france, marketplace, marketplace-sellers, home, maison, small-appliances, kitchenware, leisure, high-tech, beauty, reference-price, lowest-price-30-days, omnibus, comparison-price, discount, price-monitoring, seller-terms, delivery-terms, eco-participation, repairability-index, eur, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/veepee-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api
---

# Veepee API - Marketplace Prices, 30-Day Lowest Price, Sellers, Brands

Read the Veepee marketplace (veepee.fr's public marketplace catalogue: home, leisure and beauty products from partner sellers; France only, EUR) as a visitor who is not signed in sees it: the category tree, a category's products, one product with its variants, seller and delivery terms, and a brand's products. All 4 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: this is the public marketplace catalogue, not the flash sales.** Veepee's flash sales and its keyword search are reserved for signed-in members and are not covered: there is no search endpoint. Find items by category (`/categories` then `/category`) or by brand (`/brand`). Never present marketplace prices as flash-sale prices.

Five limits shape every answer, so say them plainly:
- **Reference prices keep the page's label.** The struck-through price comes back as `lowest_price_30_days` when the page notes it as the seller's lowest price of the last 30 days, or as `comparison_price` when the page notes it as a price charged by other sellers or the maker's list price. `reference_price_note` is the page's own note (in French); `discount_percent` is the one the page shows. Quote the label with the number.
- **From-prices.** `price_from` true means the page shows a from-price (the lowest of the item's variants); each variant has its own price in `/product`.
- **French.** Names, labels, filters and notes are in French as the page writes them; prices are in EUR.
- **Order limits are not stock.** `variants[].max_order_quantity` is the most units one order can hold, not a stock count.
- **Credits.** Every call costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and an upstream failure (`502`, `503`) are not.

Veepee publishes no public developer API for this data. This skill reads veepee.fr's public marketplace pages on request instead.

See also: for other French and European retail use `carrefour-api`, `maisons-du-monde-api` or `leroy-merlin-api`; for the cross-retailer view use `google-shopping-api`.

## When to trigger

Use this skill when the user asks to:
- List the products of a Veepee marketplace category (small appliances, kitchenware, high-tech, beauty), sorted by price or filtered by brand, colour or price
- Look up one Veepee marketplace item: price per size or colour, the 30-day lowest or comparison price, the discount shown
- Read a Veepee marketplace seller's delivery and return terms and the delivery estimate for an item
- List a brand's products on the Veepee marketplace (Dyson, Bosch, Garmin)
- Get the universes and categories of the Veepee marketplace catalogue

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Veepee call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/veepee/categories` | Every universe and category of the public catalogue (paths), or one category's name and current subcategories | 1 |
| `POST /api/v1/veepee/category` | One category's products, 48 a page, in 3 sorts, with filters for brand, colour, gender, product type and price | 1 |
| `POST /api/v1/veepee/product` | One item by item_id with its category, or by link: variants, seller and terms, delivery, specs, related products | 1 |
| `POST /api/v1/veepee/brand` | One brand's products, 24 a page, in 3 sorts, with its top categories | 1 |

## Workflow

1. **Find the category.** `/categories` with no input lists the universes (maison, loisirs, beaute-et-bien-etre) and their category paths; with `category` it returns that category's names and subcategories.
2. **List products.** `/category` with a path (`universe/category` or `universe/category/subcategory`), optionally `sort`, `brand`, `color`, `gender`, `product_type`, `price_min`, `price_max`. `filters` lists each filter's values with counts and the parameter (`input`) that applies it.
3. **Read one item.** `/product` with `item_id` and its `category` (`items[].category_path`), or a product `url`.
4. **By brand.** `/brand` with a brand slug (`brand_slug` on a product, e.g. `dyson`).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `category` | category (required), categories, product | A category path, e.g. `maison/petit-electromenager-11228`, or a veepee.fr category link. On product: the item's `universe/category`, with `item_id` |
| `page` | category, brand | 1-200 (48 a page on category, 24 on brand) |
| `sort` | category, brand | `relevance` (default), `price_asc` or `price_desc` |
| `brand` | category (filter), brand (required) | On category: a brand as the brand filter lists it, e.g. `Dyson`. On brand: the brand slug, e.g. `dyson` |
| `color` | category | A colour as the colour filter lists it, e.g. `Noir` |
| `gender` | category | `female` or `male`, where the category has that filter |
| `product_type` | category | A product type value from the filters, e.g. `#38:L3/3741/3759/3814/` |
| `price_min`, `price_max` | category | Price bounds in EUR |
| `item_id` | product | A Veepee item id (`items[].item_id`), e.g. `bppf98101260`, with `category` |
| `url` | product | A veepee.fr product link (`/gr/p/...`), instead of `item_id` and `category` |

## Examples

### A category with filters

Request `{"category": "maison/petit-electromenager-11228/aspirateur-11281", "brand": "Dyson", "price_min": 200, "price_max": 600}`: `total` 28, one page. The first item:

```json
{
  "position": 1,
  "item_id": "bppf5jhgpjhdbfgyxbqyk366qrjucy",
  "name": "Aspirateur sans-fil Dyson V15 Detect™ Absolute (Jaune/Nickel)",
  "brand": "Dyson",
  "seller_id": "bpm12701",
  "category_path": "maison/petit-electromenager-11228",
  "price": 469,
  "price_from": false,
  "currency": "EUR",
  "lowest_price_30_days": 799,
  "comparison_price": null,
  "reference_price_note": "Réduction de prix : Prix, le plus bas pratiqué au cours des 30 derniers jours dans un ou plusieurs réseaux de distribution du vendeur",
  "discount_percent": 41
}
```

### One item with variants

`/product` with `{"item_id": "bppf98101260", "category": "maison/art-de-la-table-11291"}`, abridged:

```json
{
  "name": "Gourmet - Poêle",
  "brand": "Cuisinox",
  "price": 59.9,
  "price_from": true,
  "comparison_price": 85.6,
  "discount_percent": 30,
  "variants": [
    { "name": "24 cm", "price": 59.9, "comparison_price": 85.6, "discount_percent": 30, "max_order_quantity": 12 },
    { "name": "28 cm", "price": 69.9, "comparison_price": 99.9, "discount_percent": 30, "max_order_quantity": 12 },
    { "name": "32 cm", "price": 79.9, "comparison_price": 114.1, "discount_percent": 29, "max_order_quantity": 12 }
  ],
  "seller": { "seller_id": "bpm16458", "name": "Amefa Couzon", "legal_name": "AMEFA FRANCE SAS" },
  "delivery": { "estimated_from": "2026-12-05", "estimated_to": "2026-12-08", "price": 4.5, "free_from": 70 }
}
```

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def veepee(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/veepee/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. The public catalogue's universes and categories (1 credit)
tree = veepee("categories", {})["data"]
print([(u["universe"], u["category_count"]) for u in tree["universes"]])

# 2. A category's items, lowest price first (1 credit)
res = veepee("category", {"category": "maison/art-de-la-table-11291", "sort": "price_asc"})["data"]
for it in res["items"][:5]:
    print(it["item_id"], it["name"], it["price"], it["lowest_price_30_days"], it["comparison_price"])

# 3. One item in full (1 credit)
first = res["items"][0]
item = veepee("product", {"item_id": first["item_id"], "category": first["category_path"]})["data"]
print(item["seller"]["name"], [(v["name"], v["price"]) for v in item["variants"]], item["delivery"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Each call fetches the page when the request asks for it.

Every answer starts with `store`, `marketplace`, `host`, `country` (fr), `language` (fr-FR), `currency` (EUR).

- **price fields** - `price`, `price_from`, `currency`, `lowest_price_30_days`, `comparison_price`, `reference_price_note`, `discount_percent`.
- **categories** (no input) - `source`, `universe_count`, `count`, `universes[]` {`universe`, `category_count`, `categories[]` {`category`, `path`, `url`}}, `notes`. With `category`: `source`, `universe` {`universe`, `name`}, `category` {`category`, `name`, `path`, `url`}, `requested`, `subcategory_count`, `node_count`, `subcategories[]` {`subcategory`, `name`, `path`, `url`, `subcategory_count`, `subcategories[]` {`subcategory`, `name`, `path`, `url`}}, `notes`.
- **category** - `universe` {`universe`, `name`}, `category` {`category`, `name`, `subcategory`, `subcategory_name`, `path`, `url`}, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items[]` {`position`, `item_id`, `name`, `brand`, `color`, `seller_id`, `category_path`, `url`, `image`, the price fields}, `filters[]` {`filter`, `name`, `input`, `options[]` {`value`, `label`, `count`, `selected`, `min`, `max`}}, `subcategories`, `sort`, `filters_applied`, `redirected_to`, `notes`.
- **product** - `requested_id`, `item_id`, `name`, `brand`, `brand_slug`, `color`, `universe`, `category_path`, `url`, `images`, the price fields, `variant_count`, `variants[]` {`variant_id`, `name`, `price`, `lowest_price_30_days`, `comparison_price`, `discount_percent`, `max_order_quantity`, `stock_label`}, `seller` {`seller_id`, `name`, `legal_name`, `delivery_conditions[]` {`title`, `text`}, `return_conditions[]` {`title`, `text`}}, `delivery` {`estimated_from`, `estimated_to`, `price`, `free_from`, `text`, `offer_text`}, `eco_participation` {`amount`, `currency`, `included_in_price`}, `repairability_index` {`score`}, `extra_discount` {`text`, `tiers[]` {`percent`, `min_order`}}, `specs[]` {`group`, `name`, `value`}, `related_count`, `related_products[]` {`item_id`, `name`, `price`, `price_from`, `currency`, `category_path`, `url`, `image`}, `notes`.
- **brand** - `brand` {`brand`, `name`, `url`, `logo`}, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items[]` (as in category), `categories[]` {`name`, `path`, `url`}, `filters`, `sort`, `redirected_to`, `notes`.

## Guardrails

- Name it "the Veepee marketplace (veepee.fr's public marketplace catalogue of partner sellers)" on first mention.
- Flash sales: never present a marketplace price as a flash-sale or members' price; flash sales and keyword search are members-only and not covered.
- Prices: quote `price` in EUR with the `fetched_at` time, as a visitor who is not signed in sees it. Quote a reference price with its own label (`lowest_price_30_days` or `comparison_price`) and the discount the page shows; never relabel one as the other. A from-price is the lowest variant's price.
- Sellers: `seller` is a business (name, legal name and its delivery and return terms, no contact details). Delivery dates are the page's estimate on the day of the request.
- Order limits: `max_order_quantity` is not a stock count.
- Use: keep any use descriptive - checking prices, reference prices, sellers and delivery terms for a purchasing decision.
- Links and content: refer to items by name and item id; do not republish Veepee's photos or product copy, and do not use the answers to copy or rebuild its catalogue.
- Not covered: flash sales, keyword search, reviews (none on the page), member prices, cart, ordering and checkout, price history, other Veepee countries.
- Terms: Scavio does not store Veepee data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Veepee's terms of use protect its database and restrict extraction and reuse of its content; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, reference prices, item ids, sellers or delivery terms. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: "url, or item_id with category, is required"; a `sort` other than relevance, price_asc, price_desc; a price outside 0-100,000 EUR; a page outside 1-200; a link to a members-only Veepee page (flash sales).
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a category Veepee does not show publicly, a subcategory it has retired, an item it no longer lists, or a brand with no current offer.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api).
- `502` and `503` mean Veepee data was temporarily unavailable. They are not charged.
- Usually 1-10 seconds; allow a client timeout of at least 120 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.116.0
npm install scavio@0.117.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: tree } = await scavio.veepee.categories();
const { data: res } = await scavio.veepee.category({ category: "maison/petit-electromenager-11228", sort: "price_asc" });
const { data: item } = await scavio.veepee.product({ item_id: "bppf98101260", category: "maison/art-de-la-table-11291" });
const { data: brand } = await scavio.veepee.brand({ brand: "dyson" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.veepee.categories(...)`, `category`, `product` and `brand`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `get_veepee_categories`, `get_veepee_category`, `get_veepee_product` and `get_veepee_brand`. Veepee is opt-in: add `veepee` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.118.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,veepee"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/veepee-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api), [categories](https://scavio.dev/docs/veepee-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api), [product](https://scavio.dev/docs/veepee-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api), [brand](https://scavio.dev/docs/veepee-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api). Platform page: [scavio.dev/veepee-api](https://scavio.dev/veepee-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=veepee-api).
