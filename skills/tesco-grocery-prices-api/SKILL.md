---
name: tesco-grocery-prices-api
description: Tesco API for Tesco (the UK's largest supermarket; tesco.com in GBP and tesco.ie in EUR) - what a product costs in the online shop, its unit price, the Clubcard Price with its start and end dates and the offer text exactly as shown by Tesco, ingredients, allergens, nutrition and the 10 most recent reviews, as the shop shows them to a visitor who is not signed in (on 2026-12-05 the search "semi skimmed milk" on tesco.com matched 28 products, Tesco British Semi Skimmed Milk 2.272L, 4 Pints at GBP 1.75, 0.77 a litre, rated 4 from 718 reviews; Cadbury Dairy Milk Chocolate Fingers 114g read GBP 2.25 with a GBP 1.00 Clubcard Price valid 2026-12-02 to 2027-01-05 as shown by Tesco; on tesco.ie the promotion "Any 2 for EUR 4 Clubcard Price - Selected Tesco Fruits" listed 3 products) with search, one product in full, a category's products, the category tree one level at a time, the products on offer (Clubcard Prices only if asked), one promotion's products and the Tesco stores near a postcode, Eircode or town with hours and services. country gb (2 credits a call) or ie (1 credit). 7 endpoints. The online price is national per market, with no store prices, no search suggestions.
version: 1.0.0
tags: tesco, tesco-com, tesco-ie, tesco-api, tesco-uk, tesco-ireland, tesco-groceries, tesco-prices, tesco-clubcard, clubcard-prices, tesco-offers, tesco-promotions, tesco-stores, tesco-express, uk-supermarket, uk-grocery, ireland, supermarket, grocery, grocery-prices, grocery-api, unit-price, multibuy, offers, nutrition, ingredients, allergens, gtin, barcode, product-reviews, store-locator, store-hours, gbp, eur, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/tesco-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api
---

# Tesco Grocery Prices API - Clubcard Prices, Search, Nutrition, Stores

Read Tesco (the UK's largest supermarket; tesco.com and tesco.ie) online groceries: search, one product in full, a category's products, the category tree, the products on offer, one promotion's products and the stores near a postcode, Eircode or town. All 7 endpoints return structured JSON.

**The one fact to get right: pick the market, and the price is that market's national online price.** `country` gb (tesco.com, GBP, the default) or ie (tesco.ie, EUR). A tesco.ie link answers for ie. Tesco's online price is the same across a market, so there is no store or postcode price; the store locator answers where the stores are, not what they charge. A gb call costs 2 credits, an ie call 1.

Five limits shape every answer, so say them plainly:
- **Clubcard Prices are as shown by Tesco.** `clubcard_price` on product and `promotions[]` on every row carry the offer text, `start` and `end` exactly as Tesco shows them. They need a Clubcard or the Tesco app. Report them as "as shown by Tesco", never as a real or true saving or the lowest price.
- **Regular price.** `price` is the regular shelf price; an offer never overwrites it.
- **Reviews.** Product returns the 10 most recent reviews with the rating breakdown; there is no separate reviews endpoint and reviewer names are not returned.
- **Not available.** Store or postcode prices, search suggestions, reviews past the 10 most recent, delivery and collection slots, and the facet filters as inputs (`facets` is information only).
- **Credits.** 2 credits a call in gb, 1 in ie. `credits_used` in the response is the truth. A not-found (`404`) is charged at the market's cost; a refused input (`400`) and a failed call (`502`, `503`) are not.

Tesco publishes no public product API. Scavio fetches the public Tesco page on request and returns what the page shows, with no account.

See also: `sainsburys-grocery-prices-api` and `asda-grocery-prices-api` for the other UK supermarkets, `argos-stock-checker-api` and `boots-uk-api` for UK retail.

## When to trigger

Use this skill when the user asks to:
- Look up what a Tesco product costs online in the UK or Ireland, with its unit price
- Read a Tesco product's Clubcard Price with its dates, or the offer text on a product
- List the Tesco products on offer, or only those with a Clubcard Price, or the products in one promotion
- Read one Tesco product's ingredients, allergens, nutrition, storage, origin and recent reviews
- Browse a Tesco category or the category tree
- Find Tesco stores (Express, Superstore, Extra, Metro) near a UK postcode, an Irish Eircode or a town, with hours and services

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Tesco call costs 2 credits in gb and 1 in ie, so 50 credits cover 25 UK calls or 50 Irish ones.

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
| `POST /api/v1/tesco/search` | Products for a search, 24 or 48 a page, sorted by relevance or price, with the shop's facet counts | gb 2, ie 1 |
| `POST /api/v1/tesco/product` | One product in full: price, Clubcard Price with dates, offers, ingredients, allergens, nutrition, origin, the 10 most recent reviews | gb 2, ie 1 |
| `POST /api/v1/tesco/category` | One category's products by browse path, 24 a page, with subcategories | gb 2, ie 1 |
| `POST /api/v1/tesco/categories` | The category tree one level at a time, with product counts, and the top menu | gb 2, ie 1 |
| `POST /api/v1/tesco/offers` | Every product on offer, 24 a page, with each offer's text and dates (Clubcard Prices only if asked) | gb 2, ie 1 |
| `POST /api/v1/tesco/offer` | The products in one promotion by promotion id or link | gb 2, ie 1 |
| `POST /api/v1/tesco/stores` | Stores near a postcode, Eircode or town, 10 an answer, with hours and services | gb 2, ie 1 |

## Workflow

1. **Pick the market.** `country` gb or ie on every call.
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a path, or `/offers`. Each row carries `product_id` and its `promotions[]` with `promotion_id`.
3. **Read one product.** `/product` with `product_id` for the Clubcard Price and its dates, nutrition and recent reviews.
4. **Read one promotion.** `/offer` with a `promotion_id` for every product it covers.
5. **Find stores.** `/stores` with `query` (a postcode, Eircode or town), page with `offset`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | every endpoint | `gb` (default; tesco.com, GBP, 2 credits) or `ie` (tesco.ie, EUR, 1 credit) |
| `query` | search (required) | Search text, as typed in the shop's search box, e.g. `semi skimmed milk` |
| `query` | stores (required) | A postcode, Eircode or town, e.g. `M1 1AE`, `Leeds`; in ie `D02`, `Cork` |
| `product_id` | product | A Tesco product id (`items[].product_id`, e.g. `254656543`). Send `product_id` or `url` |
| `url` | product | A tesco.com/shop/en-GB/products/<id> or tesco.ie/shop/en-IE/products/<id> link |
| `category` | category (required), categories | A browse path (`subcategories[].path` or `top_categories[].path`, e.g. `groceries-and-essentials/fresh-food/milk-butter-and-eggs`; `fresh-food/fresh-fruit` in ie) or a browse link. Categories default: `groceries-and-essentials` in gb, `fresh-food` in ie |
| `promotion_id` | offer | A promotion id (`items[].promotions[].promotion_id`, e.g. `103531952`). Send `promotion_id` or `url` |
| `url` | offer | A tesco.com/shop/en-GB/promotions/<id> link |
| `clubcard_only` | offers | `true`: keep the rows of the page with a Clubcard Price offer |
| `sort` | search, category | `relevance` (default), `price_asc` or `price_desc` |
| `count` | search | 24 (default) or 48 products a page |
| `page` | search, category, offers, offer | Page (default 1, up to 400); `total_pages` says how deep the list goes |
| `radius` | stores | Miles, 1-50 (default 10) |
| `offset` | stores | Stores to skip, 10 an answer: 0, 10, 20 ... up to 490 |

## Examples

### Search

`/search` with `{"query": "semi skimmed milk"}` (gb, 2 credits): `total` 28, 24 a page. First item, abridged:

```json
{
  "position": 1,
  "product_id": "254656543",
  "tpnb": "54550994",
  "gtin": "05000436589457",
  "title": "Tesco British Semi Skimmed Milk 2.272L, 4 Pints",
  "brand": "TESCO",
  "price": 1.75,
  "currency": "GBP",
  "unit_price": 0.77,
  "unit_of_measure": "litre",
  "promotions": [],
  "available": true,
  "rating": 4,
  "review_count": 718,
  "source": "tesco",
  "category_path": { "super_department": "Groceries & Essentials", "department": "Fresh Food", "aisle": "Milk, Butter & Eggs", "shelf": "Milk" },
  "bulk_buy_limit": 16
}
```

### A Clubcard Price

`/product` with `{"product_id": "284384444"}`: Cadbury Dairy Milk Chocolate Fingers Biscuits 114g, `price` 2.25 (19.74 a kg), and as shown by Tesco `clubcard_price` {`price` 1, `valid_from` 2026-12-02, `valid_until` 2027-01-05, `promotion_id` 105542610, `description` "£1.00 Better than Half Price Clubcard Price", `unit_price_text` "£8.77/kg"}; `rating` {`average` 4.3, `count` 72}, the 10 most recent reviews.

### Offers and one promotion

`/offers` with `{"clubcard_only": true}`: the shop's count stops at 10,000 in gb, 24 a page. A row: Nescafe Gold Blend Instant Coffee Paper Refill Pouch 250g, `price` 7.9, promotion "£6.00 Clubcard Price", 2026-11-24 to 2026-12-29. `/offer` with `{"promotion_id": "103531952", "country": "ie"}` (1 credit): "Any 2 for €4 Clubcard Price - Selected Tesco Fruits", 2026-11-19 to 2027-05-09, 3 products.

### Stores

`/stores` with `{"query": "M1 1AE", "radius": 5}`: `total` 45, 10 an answer. Nearest: Tesco Express, MCR Oldham Rd Express (`store_number` 2155), 0.19 km, the store's business line and opening hours by day.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def tesco(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/tesco/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Search tesco.ie, lowest price first (1 credit)
res = tesco("search", {"query": "butter", "country": "ie", "sort": "price_asc"})["data"]
print(res["total"], [(i["title"], i["price"], i["currency"]) for i in res["items"][:3]])

# 2. One product with its Clubcard Price (2 credits in gb)
p = tesco("product", {"product_id": "284384444"})["data"]
print(p["title"], p["price"], p["clubcard_price"])

# 3. Stores near a postcode (2 credits in gb)
st = tesco("stores", {"query": "LS1 4AP", "radius": 3})["data"]
print([(s["branch_name"], s["format"], s["distance_km"]) for s in st["stores"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` (tesco), `country`, `currency` and `language`, plus `notes`.

- **item** (search, category, offers, offer) - `position`, `product_id`, `tpnb`, `gtin`, `title`, `brand`, `url`, `image`, `price`, `currency`, `unit_price`, `unit_of_measure`, `promotions[]` {`promotion_id`, `description`, `clubcard_price`, `start`, `end`, `unit_price_text`, `was_price` (on Marketplace sellers' offers only), `url`}, `status`, `for_sale`, `available`, `restrictions[]` {`type`, `message`, `applies`}, `rating`, `review_count`, `sponsored`, `is_new`, `source` (tesco or marketplace), `kind` (grocery, marketplace or clothing), `seller_name` (Marketplace sellers' business name), `category_path` {`super_department`, `department`, `aisle`, `shelf`}, `aldi_price_match`, `low_everyday_price`, `low_price_promise`, `bulk_buy_limit`.
- **lists** - `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets` {`groups[]` {`id`, `name`, `values_total`, `values[]`}, `offer_count`, `new_count`}; search adds `query`, `actual_query`, `match_type` (exact or fuzzy), `sort`; category adds `category`, `url`, `sort`, `subcategories[]` {`name`, `count`, `path`}; offers adds `clubcard_only`, `page_rows`; offer adds `promotion_id`, `promotion` {`promotion_id`, `description`, `clubcard_price`, `start`, `end`}, `url`.
- **product** - `product_id_requested`, `product_id`, `tpnb`, `base_product_id`, `gtin`, `title`, `brand`, `url`, `kind`, `source`, `seller_name`, `seller_badges`, `price`, `currency`, `unit_price`, `unit_of_measure`, `clubcard_price` {`price`, `valid_from`, `valid_until`, `promotion_id`, `description`, `unit_price_text`}, `promotions`, `status`, `for_sale`, `available`, `availability`, `restrictions`, `aldi_price_match`, `low_everyday_price`, `low_price_promise`, `is_new`, `bulk_buy_limit`, `deposit_amount`, `average_weight`, `category_path`, `breadcrumbs[]` {`name`, `path`, `url`}, `image`, `images`, `description`, `pack_size[]` {`value`, `units`}, `net_contents`, `drained_weight`, `number_of_uses`, `ingredients`, `ingredient_allergens`, `allergens[]` {`name`, `values`}, `nutrition` {`columns`, `rows[]` {`name`, `values`}}, `guideline_daily_amounts` {`per`, `items[]` {`name`, `value`, `percent_ri`}}, `storage`, `preparation_and_usage`, `origin[]` {`title`, `value`}, `features`, `warnings`, `safety_warning`, `lower_age_limit`, `manufacturer_address`, `rating` {`average`, `count`, `distribution`}, `reviews` {`total`, `count`, `items[]` {`review_id`, `rating`, `rating_range`, `title`, `text`, `submitted_at`, `verified_buyer`, `syndicated`, `syndication_source`, `promotional_review`, `sampled_review`}}.
- **categories** - `category`, `url`, `total_products`, `count`, `subcategories[]` {`name`, `count`, `path`}, `top_categories[]` {`id`, `name`, `path`, `children[]` {`id`, `name`, `path`}}.
- **stores** - `query`, `radius_miles`, `offset`, `total`, `count`, `has_more`, `search_location` {`city`, `region`, `postal_code`, `country_code`, `latitude`, `longitude`}, `stores[]` {`position`, `store_number`, `name`, `branch_name`, `format`, `trading_status`, `closed`, `address` {`line1`, `line2`, `line3`, `city`, `region`, `postal_code`, `country_code`}, `phone`, `phone_international`, `latitude`, `longitude`, `distance_km`, `distance_miles`, `timezone`, `open_date`, `hours[]` {`day`, `closed`, `intervals[]` {`open`, `close`}}, `holiday_hours[]`, `popular_services`, `services[]` {`group`, `services`}, `store_page`}.

## Guardrails

- Name it "Tesco (the UK's largest supermarket; tesco.com and tesco.ie)" on first mention, and say which market a price is from.
- Prices: `price` is the regular national online price for that market. Clubcard Prices and offers are "as shown by Tesco", with their dates and the note that they need a Clubcard or the Tesco app. Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Reviews: summarise; reviewer names are not returned. Say when a review is marked promotional, sampled or syndicated.
- Not covered: store or postcode prices, search suggestions, older reviews, delivery and collection slots, the basket and checkout.
- Use: keep any use descriptive - answering a shopper's question about a product, its price, its offer or a nearby store, one request at a time.
- Links and content: refer to products by name and id and to stores by name; do not republish the shop's photos or product copy, and do not use the answers to copy or rebuild Tesco's catalogue.
- Terms: Scavio does not store Tesco data: each call fetches the public Tesco page at the moment the request asks for it and returns what the page shows as JSON, with no response cache. Tesco's terms include rules for automated agents and for how Tesco content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, promotion ids, dates or store numbers. Only return what the API returned, with its market.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: both or neither of `product_id` and `url` (or `promotion_id` and `url`), a `country` not listed, a `count` other than 24 or 48, a `radius` or `offset` out of range.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged at the market's cost: a product id, browse path or promotion id the shop does not have. A search with no match answers `200` with `count` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api).
- `502` and `503` mean Tesco data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Allow a client timeout of at least 120 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.120.0
npm install scavio@0.121.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.tesco.search({ query: "semi skimmed milk" });
const { data: product } = await scavio.tesco.product({ product_id: "284384444" });
const { data: offer } = await scavio.tesco.offer({ promotion_id: "103531952", country: "ie" });
const { data: stores } = await scavio.tesco.stores({ query: "M1 1AE", radius: 5 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.tesco.search(...)`, `product`, `category`, `categories`, `offers`, `offer` and `stores`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_tesco`, `get_tesco_product`, `get_tesco_category`, `get_tesco_categories`, `get_tesco_offers`, `get_tesco_offer` and `find_tesco_stores`. Tesco is opt-in: add `tesco` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.122.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,tesco"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/tesco-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api), [product](https://scavio.dev/docs/tesco-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api), [category](https://scavio.dev/docs/tesco-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api), [categories](https://scavio.dev/docs/tesco-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api), [offers](https://scavio.dev/docs/tesco-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api), [offer](https://scavio.dev/docs/tesco-offer?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api), [stores](https://scavio.dev/docs/tesco-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api). Platform page: [scavio.dev/tesco-api](https://scavio.dev/tesco-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tesco-grocery-prices-api).
