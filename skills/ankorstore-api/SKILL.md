---
name: ankorstore-api
description: Ankorstore API for Ankorstore (ankorstore.com, the European wholesale marketplace where independent shops buy from brands; storefronts in English, French, German, Spanish and Italian) - which products and brands it lists for a keyword or category, each product's retail price (MSRP), Ankorstore's retail-to-wholesale margin band, its pack multiple and stock flag, and each brand's minimum first order and reorder, lead time, location, rating and the countries it ships to, as the site shows them to a visitor without an account (on 2026-11-30 the search "candle" for a UK visitor hit Ankorstore's 10,000-result cap; the first product, LC Flower Bike by Home Fashion, listed an MSRP of 10.85 GBP in the 2.0_2.5 margin band; the brand small foot from Bremen asked 150 EUR for a first order and 100 EUR for a reorder with a 3-5 day lead time and 1,500 products; the Fragrance category held 3,637 products) with search and category listings for one visitor country (GB, FR, DE, ES, IT; up to 100 a page), one product with its attributes and brand, a brand's public profile and the category tree. 5 endpoints; search and category 5 credits, product, brand and categories 1. Wholesale prices are not returned (signed-in retailers only).
version: 1.0.0
tags: ankorstore, ankorstore-api, ankorstore-com, ankorstore-search, ankorstore-products, ankorstore-brands, ankorstore-categories, wholesale-marketplace, b2b-marketplace, wholesale, independent-retail, independent-shops, retail-buyers, msrp, retail-price, margin, wholesale-margin, minimum-order, lead-time, brand-sourcing, product-sourcing, supplier-discovery, brand-research, retail-sourcing, home-decor, gifts, candles, beauty, food-and-drink, kids, europe, uk, france, germany, spain, italy, gbp, eur, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/ankorstore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api
---

# Ankorstore API - Wholesale Marketplace Products, Retail Prices, Margins, Brands

Read Ankorstore (ankorstore.com, the European wholesale marketplace where independent shops buy from brands) as a visitor without an account sees it: keyword search and category listings for one visitor country, one product with its attributes and its brand's terms, a brand's public profile and the category tree. All 5 endpoints return structured JSON; search and category cost 5 credits, product, brand and categories 1.

**The one fact to get right: wholesale prices are not returned.** Ankorstore shows wholesale prices to signed-in retailers only, so `wholesale_price` is always null and `wholesale_price_visible` false. What the public view gives is the retail price (MSRP, `retail_price`), Ankorstore's retail-to-wholesale margin band (`margin`: label `2.0_2.5` means the retail price is 2.0 to 2.5 times the wholesale price) and the pack multiple (`pack_multiplier`, "Sold by N"). Never compute, estimate or present a wholesale price from the margin band.

Five limits shape every answer, so say them plainly:
- **Visitor country.** Listings are shown for one visitor country (`country`: GB, FR, DE, ES, IT; default the language's home market, GB for en). Prices follow it (GBP for GB, EUR for the others) and only brands that ship there are listed. `market.country` and `market.currency` are what the page states; `country_matches` flags an answer for another market.
- **Language.** `language` (en, fr, de, es, it) sets the storefront: names, descriptions, tags and category names come back in it when the brand provides them. Category paths are localized: use the path `/categories` gives for the same language.
- **Pages.** Up to 100 products a page on search, 99 on category pages plus sponsored tiles (`sponsored` marks them, kept in page order); `total` is capped by Ankorstore at 10,000.
- **MSRP and pack multiple.** The page lists the MSRP next to "Sold by N" without saying whether it is per item or per lot, so the two are never multiplied. Quote them side by side.
- **Credits and time.** search and category cost 5 credits and typically take 20-45 seconds (allow at least 180 s); product, brand and categories cost 1. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and an upstream failure (`502`, `503`) are not.

Ankorstore publishes no public developer API for this data. This skill reads ankorstore.com's public pages on request instead.

See also: for consumer marketplaces use `etsy-product-data` or `amazon-product-data`; for liquidation lots use `b-stock-api`.

## When to trigger

Use this skill when the user asks to:
- Find Ankorstore products for a keyword (candles, tea, toys) for a UK, French, German, Spanish or Italian shop
- See a product's retail price (MSRP), margin band, pack multiple and stock flag on Ankorstore
- Look up an Ankorstore brand: minimum first order and reorder, lead time, location, rating, countries it ships to, product count
- Browse an Ankorstore category, or get the category tree in one language
- Compare brands in a category by margin band, lead time or rating

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits: 10 searches or category pages at 5 credits, or 50 product, brand or categories calls at 1.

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
| `POST /api/v1/ankorstore/search` | Products for a keyword, for one visitor country, up to 100 a page, with retail price, margin band, pack multiple, stock flag, variants and brand | 5 |
| `POST /api/v1/ankorstore/product` | One product by link or brand + product slug-id: retail price, 'Sold by' line, availability, attributes, tags and the brand's terms | 1 |
| `POST /api/v1/ankorstore/brand` | One brand's public profile: minimum orders, lead time, location, shipping countries, product count, story | 1 |
| `POST /api/v1/ankorstore/categories` | The shop tree in one storefront language, up to 3 levels, with the paths category takes | 1 |
| `POST /api/v1/ankorstore/category` | One category's products for one visitor country, 99 a page plus sponsored tiles | 5 |

## Workflow

1. **Pick language and country.** `language` en, fr, de, es or it; `country` GB, FR, DE, ES or IT (default the language's home market).
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `path` from the same language. Each row carries `url` (`/brand/<brand>/<product>`) and `brand` {`id`, `name`, `url`, `lead_time_days`, `rating`, `opened_countries`}.
3. **Read one product.** `/product` with the product `url` (or `brand` + `product` slug-ids from it) for attributes, `sold_by`, `availability` and the brand's minimum orders.
4. **Read the brand.** `/brand` with the brand slug-id (the end of `brand.url`, e.g. `small-foot-12652`) for its minimum first order and reorder, lead time, location and the countries it ships to.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords as typed in Ankorstore's search box, 1-200 characters, e.g. `candle` |
| `language` | every endpoint | `en` (default), `fr`, `de`, `es` or `it`. On product, brand and category the default is the link's language, else `en` |
| `country` | search, category | Visitor country: `GB`, `FR`, `DE`, `ES` or `IT`. Default: the language's home market |
| `page` | search, category | 1-100 (default 1) |
| `url` | product, brand | An Ankorstore product or brand link (www, fr, de, es or it) |
| `brand` | product (with `product`), brand | The brand's slug-id, e.g. `small-foot-12652` |
| `product` | product | The product's slug-id, e.g. `wasserspielzeug-aufzieh-wal-1010892`. Send `url`, or `brand` + `product`, not both |
| `category` | category (required) | A category path from `/categories` in the same language, e.g. `beauty-wellness-1279/fragrance-1281`, a `/shop/...` path or a `/shop` link |

## Examples

### Search for one visitor country

Request `{"query": "candle", "language": "en", "country": "GB"}`: `market` {`language` en, `country` GB, `country_matches` true, `currency` GBP}, `total` 10000 (the cap), 100 a page. The first product, abridged:

```json
{
  "position": 1,
  "id": 6617752,
  "name": "LC Flower Bike Ø 99 mm",
  "url": "https://www.ankorstore.com/brand/home-fashion-6841/lc-flower-bike-o-99-mm-6617752",
  "retail_price": { "amount": 10.85, "amount_cents": 1085, "currency": "GBP" },
  "wholesale_price": null,
  "wholesale_price_visible": false,
  "margin": { "label": "2.0_2.5", "min": 2, "max": 2.5 },
  "pack_multiplier": 1,
  "out_of_stock": false,
  "sponsored": false,
  "brand": { "id": 6841, "name": "Home Fashion", "country_code": "DE", "lead_time_days": { "min": 3, "max": 5 }, "rating": 5, "reviews_count": 13, "is_open": true }
}
```

### One brand

`/brand` with `{"brand": "small-foot-12652"}`, abridged:

```json
{
  "name": "small foot",
  "founded": 1989,
  "minimum_order": {
    "first_order": { "amount": 150, "amount_cents": 15000, "currency": "EUR" },
    "reorder": { "amount": 100, "amount_cents": 10000, "currency": "EUR" }
  },
  "lead_time_days": { "min": 3, "max": 5 },
  "location": { "city": "Bremen", "region": "Free Hanseatic City of Bremen", "country": "Germany", "country_code": "DE" },
  "main_category": { "id": 1316, "name": "Baby & Kids" },
  "product_count": 1500,
  "original_language": "de"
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

def ankorstore(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/ankorstore/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Products for a keyword, for a French shop (5 credits)
res = ankorstore("search", {"query": "bougie", "language": "fr", "country": "FR"})["data"]
for p in res["products"][:5]:
    print(p["name"], p["retail_price"]["amount"], p["retail_price"]["currency"], p["margin"]["label"], p["brand"]["name"])

# 2. The first brand's terms (1 credit)
slug = res["products"][0]["brand"]["url"].rstrip("/").split("/")[-1]
brand = ankorstore("brand", {"brand": slug})["data"]
print(brand["name"], brand["minimum_order"], brand["lead_time_days"], brand["opened_countries"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Each call fetches the page when the request asks for it.

- **search / category** - `query` (search), `category` {`id`, `path`, `url`} (category), `market` {`language`, `country_requested`, `country`, `country_matches`, `currency`}, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `products[]` {`position`, `id`, `name`, `original_name`, `url`, `images`, `description`, `product_type`, `tags`, `retail_price` {`amount`, `amount_cents`, `currency`}, `wholesale_price` (null), `wholesale_price_visible` (false), `margin` {`label`, `min`, `max`}, `pack_multiplier`, `out_of_stock`, `is_new`, `sponsored`, `variants[]` {`id`, `sku`, `gtin`, `options[]` {`name`, `value`}, `retail_price`, `out_of_stock`}, `brand` {`id`, `name`, `url`, `country_code`, `country`, `lead_time_days` {`min`, `max`}, `rating`, `reviews_count`, `opened_countries`, `is_open`}}, `notes`.
- **product** - `language`, `requested`, `id`, `name`, `url`, `images`, `description`, `sku`, `gtin`, `retail_price`, `wholesale_price` (null), `wholesale_price_visible` (false), `sold_by`, `pack_multiplier`, `availability`, `country_of_origin`, `category`, `category_url`, `attributes[]` {`name`, `value`}, `tags`, `brand_name`, `brand` (as in brand), `notes`.
- **brand** - `language`, `requested`, `id`, `name`, `url`, `active`, `coming_soon`, `founded`, `on_ankorstore_since`, `minimum_order` {`first_order`, `reorder`: {`amount`, `amount_cents`, `currency`}}, `lead_time_days` {`min`, `max`}, `location` {`city`, `region`, `country`, `country_code`}, `opened_countries`, `made_in`, `main_category` {`id`, `name`, `url`}, `product_count`, `original_language`, `holiday_mode` {`enabled`, `start_date`, `end_date`}, `images` {`logo`, `square`, `cover`}, `story`, `notes`.
- **categories** - `language`, `count`, `top_level_count`, `categories[]` {`id`, `name`, `path`, `url`, `level`, `parent_id`, `children[]`}, `notes`.

## Guardrails

- Name it "Ankorstore (ankorstore.com, the European wholesale marketplace where independent shops buy from brands)" on first mention.
- Wholesale prices: never state, compute or estimate a wholesale price. `retail_price` is the MSRP; `margin` is a band as Ankorstore labels it; say that wholesale prices are shown to signed-in retailers only.
- Prices: quote `retail_price` with its `currency`, the visitor country (`market.country`) and the `fetched_at` time. Product pages are priced for the storefront's default market; the currency is the one the page states.
- MSRP and pack multiple: quote them side by side; never multiply them.
- Brands: minimum orders, lead time and location are the brand's as its page lists them (no street, postal code or coordinates). Ratings and review counts come from search and category rows; never attribute a review to a person.
- Use: keep any use descriptive - finding products and brands and comparing their public terms for a purchasing decision.
- Links and content: refer to products and brands by name and id; do not republish Ankorstore's photos or product copy, and do not use the answers to copy or rebuild its catalogue.
- Not covered: wholesale prices, a brand's full product list on the brand endpoint (search returns products with their brand), reviews text, more than 10,000 results, cart, ordering and checkout, price history.
- Terms: Scavio does not store Ankorstore data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Ankorstore's terms restrict automated extraction of its content; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, margin bands, minimum orders, ids or brands. Only return what the API returned, with the visitor country it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: "Send url, or brand + product, not both."; "url (an Ankorstore product link) or brand + product is required."; a link that is not an ankorstore.com link; a `language` other than en, fr, de, es, it; a `country` other than GB, FR, DE, ES, IT; `page` above 100.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown or removed product, brand or category.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api).
- `502` and `503` mean Ankorstore data was temporarily unavailable. They are not charged.
- search and category typically take 20-45 seconds: allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.116.0
npm install scavio@0.117.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.ankorstore.search({ query: "candle", language: "en", country: "GB" });
const { data: brand } = await scavio.ankorstore.brand({ brand: "small-foot-12652" });
const { data: tree } = await scavio.ankorstore.categories({ language: "fr" });
const { data: cat } = await scavio.ankorstore.category({ category: "beauty-wellness-1279/fragrance-1281", country: "GB" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.ankorstore.search(...)`, `product`, `brand`, `categories` and `category`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_ankorstore`, `get_ankorstore_product`, `get_ankorstore_brand`, `get_ankorstore_categories` and `get_ankorstore_category`. Ankorstore is opt-in: add `ankorstore` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.118.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ankorstore"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/ankorstore-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api), [product](https://scavio.dev/docs/ankorstore-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api), [brand](https://scavio.dev/docs/ankorstore-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api), [categories](https://scavio.dev/docs/ankorstore-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api), [category](https://scavio.dev/docs/ankorstore-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api). Platform page: [scavio.dev/ankorstore-api](https://scavio.dev/ankorstore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ankorstore-api).
