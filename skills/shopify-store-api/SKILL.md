---
name: shopify-store-api
description: Shopify store API for any store built on Shopify, read by its domain (public storefronts only - no store-owner access, no Admin API, not affiliated with Shopify) - the catalog a store shows to a visitor without an account, as shown by the store - each product's title, vendor, type, tags, price range and compare-at prices in the currency the store answered in, its variants with price, compare-at price, availability true or false, SKU, barcode and weight, the store's collections, its own product search, its search-box suggestions and the products it recommends with a product, priced for one country when the store runs that country as a market (on 2026-12-06 www.leatherman.com listed 124 published products and 74 collections and answered in USD; totalcards.net answered in GBP and store.wizardtower.com in CAD) with the store's identity, primary currency and ship-to countries; the newest products, up to 250 a page; one product by handle or link; the store's collections; one collection's products in the store's default order or one of 8 sorts; the store's product search with 7 sorts, an availability filter and a price range; search suggestions; product recommendations. 8 endpoints, 1 credit each. No stock counts, no reviews, no order or customer data.
version: 1.0.0
tags: shopify, shopify-api, shopify-store-api, shopify-stores, shopify-storefront, shopify-store-data, shopify-products, shopify-product-data, shopify-catalog, shopify-collections, shopify-search, shopify-prices, shopify-variants, shopify-recommendations, any-shopify-store, online-stores, product-catalog, product-data, compare-at-price, multi-currency, markets, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/shopify-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api
---

# Shopify Store API - Products, Prices, Collections of Any Public Store Built on Shopify

Read any store built on Shopify by its domain: the store's identity, its newest products, one product, its collections, one collection's products, the store's own product search, its search-box suggestions and the products it recommends with a product. All 8 endpoints return structured JSON and cost 1 credit each. Scavio is not affiliated with Shopify: Shopify is named only as the platform the store is built on.

**The job this skill is for: what a store built on Shopify shows for sale, as shown by that store.** Every call takes the store's `domain` (for example `www.leatherman.com`). Catalog rows carry `id`, `handle`, `title`, `vendor`, `product_type`, `tags`, `available`, `currency`, `price_min`, `price_max`, the compare-at prices, dates, `options` and `variants` (each with `price`, `compare_at_price`, `sku` and `available`). `/product` adds the description, images, each variant's `barcode` and weight, and the store's subscription plans when it has them.

Six limits shape every answer, so say them plainly:
- **Values are as shown by the store.** Prices and compare-at prices are the store's own figures, in the currency in `market.currency`. Scavio computes no price, discount or saving. Report them as "as shown by the store", with the `fetched_at` time.
- **One market per call.** Pass `country` (two letters, e.g. `GB`) to see the prices the store shows a visitor from that country. A store prices a country separately only when it runs that country as a market; for any other country it answers its primary market without saying so. So always read `market.currency` (the currency the store actually answered in), never assume the one you asked for. With no `country`, the answer is what a visitor from the United States sees.
- **Availability, not stock.** `available` is true or false as the store shows it. There are no stock counts. On a store whose storefront is a custom (headless) site, `/product` returns `available` null with a note.
- **No totals on search.** `/search` and sorted `/collection-products` are the store's own pages: the number per page is set by the store's theme (often 16 to 24), there is no total, and a search reaches about the first 1,000 results. Ask the next page until a page comes back empty.
- **Catalog depth.** `/products` lists the newest published products first, up to 250 a page, and reaches the newest 25,000 at most (`page` x `limit` must stay within 25,000). `/store` reports a large catalog as `25000+` (`published_products.capped` true), not as a total.
- **Collection counts are the store's own.** `products_count` on `/collections` is the store's figure and can be higher than what the collection lists (on Wizard's Tower one collection said 3,003 while 1,718 were listed).

Not available: stock counts, product reviews (stores run them through separate review apps), orders, customers, carts, checkout, shipping rates, and any store that is password protected.

Why not the official API: Shopify's Admin API needs the store owner's access; the Storefront API needs a token issued by each store. This skill reads the store's public pages on request instead, with no account.

See also: `url-to-markdown-api` to read one page of a store that is not built on Shopify.

## When to trigger

Use this skill when the user asks to:
- Check whether a store is built on Shopify and read its name, description, location, primary currency, ship-to countries and catalog size
- List a store's newest products with prices, compare-at prices, options, variants, SKUs and availability
- Read one product of a store by handle or product link: description, images, variants with price, compare-at price, availability, SKU, barcode and weight
- List a store's collections, or one collection's products in the store's default order or sorted by price, title, date or best-selling
- Run a store's own product search with sort, an in-stock-only filter or a price range, or read its search-box suggestions
- Read the products a store recommends with one of its products ("you may also like")
- See a store's prices for a visitor from another country, when the store runs that country as a market

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Shopify store call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/shopify/store` | The store's identity: name, description, city, province, country, primary currency, ship-to countries, published product and collection counts, whether its catalog can be read | 1 |
| `POST /api/v1/shopify/products` | The store's products, newest published first, up to 250 a page, with variants | 1 |
| `POST /api/v1/shopify/product` | One product by handle or product link: description, images, options, variants with price, compare-at price, availability, SKU, barcode, weight; subscription plans | 1 |
| `POST /api/v1/shopify/collections` | The store's published collections, up to 250 a page, with the store's own product count | 1 |
| `POST /api/v1/shopify/collection-products` | One collection's products: the store's default order (up to 250 a page, full rows) or one of 8 sorts (the store's own page) | 1 |
| `POST /api/v1/shopify/search` | The store's own product search with 7 sorts, an availability filter and a price range | 1 |
| `POST /api/v1/shopify/suggestions` | The store's search-box suggestions: up to 10 products, collections and queries | 1 |
| `POST /api/v1/shopify/recommendations` | The products the store recommends with one product, up to 10 | 1 |

## Workflow

1. **Check the store.** `/store` with `domain`. `catalog_readable` false means the products, product, collections and search endpoints will answer that the catalog cannot be read. `store.currency` is the primary currency; `ships_to_countries` lists the countries the store ships to.
2. **Browse the catalog.** `/products` for the newest products, or `/collections` then `/collection-products` with a collection's `handle`. Each product row carries `handle` (the input of `/product`) and `id` (the input of `/recommendations`).
3. **Find by words.** `/search` with `query`, optionally `sort`, `available_only`, `price_min` and `price_max` (in the store's currency); `/suggestions` with the first letters of a search.
4. **Read one product.** `/product` with `handle` or `url` (a product link on the same store) for the variants, availability, SKU, barcode and weight.
5. **Related products.** `/recommendations` with `product_id` (or `handle`) for the products the store shows with it.
6. **Another market.** Add `country` to any call except `/collections`, then read `market.currency` and `market.country` in the answer.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `domain` | every endpoint (required) | The store's domain, bare: `www.leatherman.com`, `shop.pbs.org`. A leading `https://` and a trailing `/` are accepted; no path, query or port. IP addresses, `localhost` and internal names are refused |
| `country` | every endpoint except collections | Two-letter country code (ISO 3166-1 alpha-2), e.g. `GB`, `CA`, `US`. Prices for a visitor from that country when the store runs it as a market; otherwise the store's primary market. Without it: what a US visitor sees |
| `page`, `limit` | products, collections | `limit` 1-250 (default 50); `page` 1 or more; `page` x `limit` at most 25,000 |
| `handle` | product (send `handle` or `url`) | The product's handle, as in its link (`/products/<handle>`), e.g. `curl` |
| `url` | product | A product link on the same store, instead of `handle`, e.g. `https://www.leatherman.com/products/curl` |
| `handle` | collection-products (required) | The collection's handle (`collections[].handle`), e.g. `multi-tools` |
| `sort` | collection-products | `manual`, `best-selling`, `title-ascending`, `title-descending`, `price-ascending`, `price-descending`, `created-ascending`, `created-descending`. Without it: the collection's default order |
| `page`, `limit` | collection-products | Without `sort`: `limit` 1-250 (default 50), `page` x `limit` at most 25,000. With `sort`: `page` 1-100 and the store's own page size (`limit` does not apply) |
| `query` | search (required) | Keywords as typed in the store's search box, 1-200 characters, e.g. `knife` |
| `sort` | search | `relevance` (default), `price-ascending`, `price-descending`, `title-ascending`, `title-descending`, `created-ascending`, `created-descending` |
| `page` | search | 1-100; the number per page is the store's own |
| `available_only` | search | `true`: only products the store shows as available |
| `price_min`, `price_max` | search | A price range in the store's currency, 0-10,000,000 |
| `query` | suggestions (required) | The start of a search, 1-100 characters |
| `limit` | suggestions | Suggestions per type, 1-10 (default 10) |
| `product_id` | recommendations (send `product_id` or `handle`) | The product's numeric id (`products[].id`), e.g. `7818495262813` |
| `handle` | recommendations | The product's handle, instead of `product_id` |
| `limit` | recommendations | 1-10 (default 10) |

## Examples

### Store

`/store` with `{"domain": "www.leatherman.com"}`. Abridged, as shown by the store:

```json
{
  "domain": "www.leatherman.com",
  "store": {
    "name": "Leatherman",
    "city": "Portland",
    "province": "Oregon",
    "country": "US",
    "currency": "USD",
    "ships_to_countries": ["AE", "AT", "AU", "BE", "CA", "..."],
    "published_products": { "count": 124, "label": "124", "capped": false },
    "published_collections_count": 74
  },
  "catalog_readable": true,
  "market": { "requested_country": null, "country": null, "currency": "USD" }
}
```

`ships_to_countries` listed 28 countries. The same call on `totalcards.net` answered `market.currency` GBP.

### Products

`/products` with `{"domain": "shop.pbs.org", "limit": 5}`: 5 products, newest published first, `has_more` true. The first row, abridged, as shown by the store:

```json
{
  "position": 1,
  "id": "15511066902701",
  "handle": "pbs-1970s-single-color-garment-dyed-shirt",
  "title": "PBS 1970s Single Color Garment Dyed Shirt",
  "vendor": "PBS Shop",
  "available": true,
  "currency": "USD",
  "price_min": 29.99,
  "price_max": 29.99,
  "compare_at_price_min": null,
  "published_at": "2026-12-04T10:32:41-06:00",
  "options": [{ "name": "Color", "values": ["Caribbean Blue (Comfort Colors)"] }, { "name": "Size", "values": ["S", "M", "L", "XL", "2XL", "3XL"] }, { "name": "Ink Color", "values": ["White Ink"] }],
  "variant_count": 6,
  "variants": [{ "id": "68555929714861", "title": "Caribbean Blue (Comfort Colors) / S / White Ink", "sku": null, "available": true, "price": 29.99, "compare_at_price": null, "grams": 318 }]
}
```

### Product

`/product` with `{"domain": "www.leatherman.com", "handle": "curl"}`. Abridged, as shown by the store:

```json
{
  "requested_handle": "curl",
  "market": { "requested_country": null, "country": null, "currency": "USD" },
  "product": {
    "id": "7818495262813",
    "handle": "curl",
    "title": "Curl®",
    "vendor": "Leatherman Tool Group, Inc.",
    "product_type": "Multi-Tool",
    "available": false,
    "currency": "USD",
    "price_min": 89.95,
    "price_max": 89.95,
    "compare_at_price_min": null,
    "variant_count": 1,
    "variants": [{ "id": "43009459421277", "title": "Stainless Steel", "sku": "832930", "barcode": "037447007521", "available": false, "price": 89.95, "compare_at_price": null, "currency": "USD", "weight": 212.62, "weight_unit": "g" }],
    "requires_selling_plan": false,
    "selling_plan_groups": []
  }
}
```

USD 89.95 is the price as shown by the store; `available` false means the store showed the product as not available at `fetched_at`.

### Collections and collection products

`/collections` with `{"domain": "www.leatherman.com", "limit": 10}`: 10 collections, `has_more` true; the fifth is "Best Sellers" (`handle` `bestsellers`, `products_count` 20, the store's own figure).

`/collection-products` with `{"domain": "www.leatherman.com", "handle": "multi-tools", "sort": "price-ascending"}`: collection "Multi-tools", `order` `price-ascending`, 24 rows on the store's own page, `has_more` true, `market.country` US. Sorted rows carry the variant the page shows:

```json
{
  "position": 2,
  "product_id": "7818493657181",
  "variant_id": "43009456603229",
  "handle": "rev",
  "title": "Rev®",
  "variant_title": "Stainless Steel",
  "vendor": "Leatherman Tool Group, Inc.",
  "product_type": "Multi-Tool",
  "sku": "832127",
  "price": 44.95,
  "currency": "USD"
}
```

### Search, suggestions and recommendations

`/search` with `{"domain": "www.leatherman.com", "query": "knife"}`: 16 rows on page 1 (the store's page size), no total, `has_more` true; the first is "Skeletool® KB" (variant Onyx, USD 39.95). On `store.wizardtower.com`, `{"query": "sleeves", "available_only": true, "price_min": 10}` returned 24 rows priced in CAD, `market.country` CA.

`/suggestions` with `{"domain": "www.leatherman.com", "query": "knife", "limit": 5}`: 3 products (Knifeless Rebar®, Rebar®, Bit Kit #3), 1 collection (Folding Knife) and 1 query (knifeless rebar).

`/recommendations` with `{"domain": "www.leatherman.com", "product_id": "7818495262813", "limit": 5}`: the 5 products the store shows with the Curl®, led by Rebar® (USD 99.95) and Wave® Plus (USD 129.95).

### Another market

`/product` with `country` `US` on `totalcards.net` (a UK store) answered in GBP: the store prices US visitors without leaving pounds, and on 2026-12-06 one item showed GBP 24.96 for a US visitor against GBP 29.95 with no country. Always quote `market.currency` from the answer.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def shopify(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/shopify/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

DOMAIN = "www.leatherman.com"

# 1. The store's identity and currency (1 credit)
s = shopify("store", {"domain": DOMAIN})["data"]
print(s["store"]["name"], s["store"]["currency"], s["catalog_readable"])

# 2. A collection, cheapest first, on the store's own page (1 credit)
rows = shopify("collection-products", {"domain": DOMAIN, "handle": "multi-tools", "sort": "price-ascending"})["data"]["products"]

# 3. One product's variants (1 credit)
p = shopify("product", {"domain": DOMAIN, "handle": rows[1]["handle"]})["data"]["product"]
print(p["title"], p["currency"], [(v["title"], v["price"], v["available"], v["sku"]) for v in p["variants"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `domain` and `notes` that restate the limits; every answer except `/collections` carries `market` {`requested_country`, `country` (the market the store answered, when it says), `currency` (the currency the answer is priced in)}.

- **store** - `store` {`shop_id`, `name`, `domain`, `url`, `description`, `city`, `province`, `country`, `currency` (primary), `ships_to_countries`, `published_products` {`count`, `label`, `capped`}, `published_collections_count`}, `catalog_readable`, `market`.
- **product row** (products, collection-products without sort) - `position`, `id`, `handle`, `title`, `vendor`, `product_type`, `tags`, `url`, `available`, `currency`, `price_min`, `price_max`, `compare_at_price_min`, `compare_at_price_max`, `published_at`, `created_at`, `updated_at`, `image`, `image_count`, `options` [{`name`, `values`}], `variant_count`, `variants` [{`id`, `title`, `options`, `sku`, `available`, `price`, `compare_at_price`, `grams`, `requires_shipping`, `taxable`}].
- **page row** (search, collection-products with sort) - `position`, `product_id`, `variant_id`, `handle`, `title`, `variant_title`, `vendor`, `product_type`, `sku`, `price`, `currency`, `image`, `url`.
- **products** - `page`, `limit`, `count`, `has_more`, `products[]`.
- **product** - `requested_handle`, `product` {`id`, `handle`, `title`, `url`, `vendor`, `product_type`, `tags`, `description` (plain text, shortened past 2,000 characters), `available`, `currency`, `price_min`, `price_max`, `compare_at_price_min`, `compare_at_price_max`, `created_at`, `published_at`, `updated_at`, `options`, `images` [{`src`, `width`, `height`, `alt`}], `variant_count`, `variants` [{`id`, `title`, `options`, `sku`, `barcode`, `available`, `price`, `compare_at_price`, `currency`, `weight`, `weight_unit`, `grams`, `requires_shipping`, `taxable`, `quantity_rule`, `image_id`}], `requires_selling_plan`, `selling_plan_groups` [{`name`, `plans`}]}. When the store redirects an old handle, `product.handle` is the one it answered and a note says so.
- **collections** - `page`, `limit`, `count`, `has_more`, `collections[]` {`position`, `id`, `handle`, `title`, `url`, `description`, `products_count` (the store's own figure), `published_at`, `updated_at`, `image`}.
- **collection-products** - `handle`, `collection` (without sort: null, or {`id`, `title`, `products_count`} when page 1 is empty; with sort: {`id`, `title`}), `order` (`store_default` or the sort), `page`, `limit` or `page_size`, `count`, `has_more`, `products[]`.
- **search** - `query`, `page`, `sort`, `filters` {`available_only`, `price_min`, `price_max`}, `count`, `has_more` (true while a page has rows), `products[]`.
- **suggestions** - `query`, `limit`, `count` (products), `products[]` {`position`, `id`, `handle`, `title`, `vendor`, `product_type`, `available`, `price`, `price_min`, `price_max`, `compare_at_price_min`, `compare_at_price_max`, `image`, `url`}, `collections[]` {`position`, `id`, `handle`, `title`, `url`}, `queries[]` {`position`, `text`}.
- **recommendations** - `product_id`, `handle`, `count`, `products[]` {`position`, `id`, `handle`, `title`, `vendor`, `product_type`, `available`, `currency`, `price`, `price_min`, `price_max`, `compare_at_price`, `image`, `url`, `variant_count`}.

Prices are decimals in `currency`. Dates are ISO timestamps with the store's own offset.

## Guardrails

- Name it "a store built on Shopify" (or the store's own name and domain). Never call the data official, never say Scavio is affiliated with, partnered with or endorsed by Shopify, and never present one store's answer as Shopify's.
- Prices: prices and compare-at prices are "as shown by the store" in `market.currency` at the `fetched_at` time. Never compute a discount, saving or "real" price from a compare-at price, never call a product the cheapest or a bargain, and never convert currencies yourself. When `country` was asked for, say whether the store answered that market (`market.country`, `market.currency`) or its primary one.
- Availability: say "available" or "not available" as the store shows it; never give or estimate a stock count.
- Lists: say search has no total and reaches about 1,000 results; say sorted pages follow the store's own page size; say `products_count` is the store's own figure and can overstate what the collection lists; say `/products` reaches the newest 25,000 products at most.
- Use: keep every use descriptive - answering the user's own question about a store, a product or a collection at the moment they ask. Each store's own terms of service apply to its site. Do not store the answers, build a collection of products, prices or stores from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store store data: each call fetches the store's public page at the moment the request asks for it, with no response cache. Read the store's current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to products by title and handle; do not republish photos or descriptions.
- Never fabricate prices, ids, handles, SKUs, barcodes or counts. Only return what the API returned.

## Failure handling

- `400` with code `invalid_request` means a missing or invalid parameter, and it is not charged: a `domain` with a path, query or port, an IP address, `localhost` or an internal name; a `country` that is not a two-letter code; `page` x `limit` above 25,000; a `sort` not in the lists (the error lists the allowed values); `price_min` above `price_max`; a `handle` with slashes or spaces; a `url` that is not a product link on the same store; a `product_id` that is not digits; no `handle` or `url` on product, no `product_id` or `handle` on recommendations.
- `400` with code `not_shopify_store` means the domain is not a store built on Shopify. It is charged. Use `url-to-markdown-api` for one page of such a store.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `403` with code `store_password_protected` means the store is not open to visitors. It is charged.
- `404` means not found, and it is charged when the store answered: `store_not_found`, `product_not_found` (an unknown handle or product id) or `collection_not_found`.
- `422` means the store runs on Shopify but this part of it cannot be read, and it is charged: `catalog_not_readable` (the store has turned its public catalog off) or `page_not_readable` (a store whose storefront is a custom site: search and sorted collection pages cannot be read there; use `/products` or `/collection-products` without `sort`).
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api).
- `502` and `503` mean the store could not be reached right now. They are not charged; a `503` carries `Retry-After`.
- A search with no match, or a page past the last, returns an empty list, not an error.
- Most calls answer in 1-6 seconds. Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: store } = await scavio.shopify.store({ domain: "www.leatherman.com" });
const { data: list } = await scavio.shopify.collectionProducts({ domain: "www.leatherman.com", handle: "multi-tools", sort: "price-ascending" });
const { data: item } = await scavio.shopify.product({ domain: "www.leatherman.com", handle: "curl" });
const { data: hits } = await scavio.shopify.search({ domain: "store.wizardtower.com", query: "sleeves", available_only: true });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.shopify.store(...)`, `products`, `product`, `collections`, `collection_products`, `search`, `suggestions` and `recommendations`, with the same parameter names as keyword arguments (in JavaScript, `collectionProducts`).

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `get_shopify_store`, `get_shopify_products`, `get_shopify_product`, `get_shopify_collections`, `get_shopify_collection_products`, `search_shopify`, `get_shopify_suggestions` and `get_shopify_recommendations`. Shopify stores are opt-in: add `shopify` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,shopify"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [store](https://scavio.dev/docs/shopify-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api), [products](https://scavio.dev/docs/shopify-products?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api), [product](https://scavio.dev/docs/shopify-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api), [collections](https://scavio.dev/docs/shopify-collections?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api), [collection products](https://scavio.dev/docs/shopify-collection-products?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api), [search](https://scavio.dev/docs/shopify-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api), [suggestions](https://scavio.dev/docs/shopify-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api), [recommendations](https://scavio.dev/docs/shopify-recommendations?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api). Platform page: [scavio.dev/shopify-api](https://scavio.dev/shopify-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopify-store-api).
