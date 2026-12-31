---
name: boot-barn-api
description: Search Boot Barn, list its categories and online clearance, and read boots, clothing and hats with price in USD, original price, and every size with how many are left online as structured JSON. Find Boot Barn stores near a US ZIP and how many of one size they have. US store. 6 endpoints, 2 credits each.
version: 1.0.0
tags: boot-barn, bootbarn, boot-barn-api, western-boots, cowboy-boots, work-boots, western-wear, clearance, store-stock, store-locator, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/bootbarn-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api
---

# Boot Barn API - Boot Search, Prices, Clearance, Store Stock

Read public product and store data from the Boot Barn US store (bootbarn.com) as JSON: western and work boots, clothing and hats. Search by words, list a category or the online clearance, open one product with every size, find stores near a ZIP, or check how many of one size a store has. Prices are in USD. Scavio is not affiliated with Boot Barn.

## When to trigger

Use this skill when the user asks to:
- Find Boot Barn boots, clothing or hats by words
- List a Boot Barn category sorted by best sellers, newest or price
- See what is on Boot Barn's online clearance, with the price now and the original price
- Read a Boot Barn product's price, sizes, features, rating or how many are left online in a size
- Find Boot Barn stores near a US ZIP code, with address, phone and hours
- Check which Boot Barn stores near a ZIP have a size, or how many one store has

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free. An empty list, `in_stock` false and a page the store no longer has are charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/bootbarn/search` | 2 | Search by words: 24 products a page with price, original price, colors, image and link, plus the total number of results. |
| `POST /api/v1/bootbarn/category` | 2 | One category by link or path: 48 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/bootbarn/product` | 2 | One product by link or id: price, availability, description, features, images, rating, and every size with its sku, price, availability and online quantity. |
| `POST /api/v1/bootbarn/clearance` | 2 | The website's clearance list: 48 products a page with the price now and the original price, and its subcategories. |
| `POST /api/v1/bootbarn/stores` | 2 | Stores near a US ZIP, nearest first: store id, name, distance, address, phone, coordinates and hours by day. |
| `POST /api/v1/bootbarn/store-stock` | 2 | How many of one size the nearest stores have, or one store alone. |

A call usually takes 2 to 13 seconds. Set a client timeout of 100 seconds on all six.

## Workflow

1. **Find products** with `/search` (`query`), `/category` (such as `mens/boots-shoes`) or `/clearance`. Use `page` for more; `total_pages` says how many there are.
2. **One kind of clearance.** Send a `subcategories[].path` of `/clearance`, such as `sale/clearance/mens-clearance-boots`, to `/category`.
3. **Open a product** with its `product_id` or `url`. Search and category rows have no sizes.
4. **Check stores.** Take the `sku` of the wanted size from `variants[]` and send it to `/store-stock` with a `zip`, or with a `store_id` from `/stores`. One sku per call.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 250. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Boot Barn category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `mens/boots-shoes`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `featured`, `customer_favorites`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 250. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Boot Barn product link, such as `https://www.bootbarn.com/ariat-mens-booker-chelsea-boots---square-toe/2000293990.html`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search, category or clearance row, such as `2000293990`. It can have letters, such as `099P14`. |

### `/clearance`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sort_by` | string | no | The same values as `/category`. Defaults to relevance. |
| `page` | integer | no | Page number, 1 to 250. Defaults to 1. |

### `/stores`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `zip` | string | yes | 5-digit US ZIP code, such as `84045`. |
| `radius_miles` | integer | no | How far to look, 1 to 500 miles. Defaults to 100. |

### `/store-stock`

Send `sku` with `zip` or `store_id`, not both.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sku` | string | yes | One size of a product: `variants[].sku` of `/product`, such as `36459600037`. It is not the `product_id`. |
| `zip` | string | no | 5-digit US ZIP code: up to 5 of the nearest stores that have the size. |
| `store_id` | string | no | Instead of `zip`: `store_id` from `/stores`, such as `0287`. That store alone. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Product lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is what the store charges now. `regular_price` is the original price when there is a markdown, `null` otherwise. `price_max`, `regular_price_max` and `promo_price` are normally `null`.
- **Loose matches.** Words that match nothing are answered with loose matches. Check the names before presenting them as results.
- **Clearance.** The list is the website's own. Markdowns made only inside one store are not on the website and not in the answer.
- **Sizes.** `variants` has one row per size with `sku`, `color`, `size`, `price`, `availability` and `online_quantity`, how many are left online. `online_quantity` is not store stock.
- **Ratings.** `/product` can give `rating`; there is no review count.
- **Store stock.** Only stores that have the size are listed, each with its `quantity`. `in_stock` false means no store was listed: Boot Barn does not tell a sold-out size from an unknown sku or store number.
- **ZIP codes.** A ZIP that does not exist is answered with stores from somewhere else. Check the ZIP first, and compare the `state` of the stores with it.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/bootbarn"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def call(endpoint, body):
    r = requests.post(f"{BASE}/{endpoint}", headers=HEADERS, json=body, timeout=100)
    r.raise_for_status()
    return r.json()["data"]

sale = call("clearance", {"sort_by": "newest"})
print(sale["total"], "clearance products")
for p in sale["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

item = call("product", {"product_id": "2000293990"})
for v in item["variants"]:
    print(v["sku"], v["size"], v["price"], v["online_quantity"])

stock = call("store-stock", {"sku": "36459600037", "zip": "84045"})
for s in stock["stores"]:
    print(s["name"], s["quantity"], s["distance_miles"])
```

Part of `data` for that product, read on 2026-12-31. `variants` has 24 sizes and is cut here. Prices and stock change, so call again for current values.

```json
{
  "store": "Boot Barn",
  "country": "us",
  "currency": "USD",
  "product_id": "2000293990",
  "name": "Ariat Men's Booker Chelsea Boots - Square Toe",
  "brand": "Ariat",
  "url": "https://www.bootbarn.com/ariat-mens-booker-chelsea-boots---square-toe/2000293990.html",
  "availability": "in_stock",
  "price": 149.95,
  "price_max": null,
  "regular_price": null,
  "promo_price": null,
  "rating": 4.8,
  "review_count": null,
  "colors": ["Brown"],
  "variants": [
    {
      "sku": "36459600013",
      "color": "Brown",
      "size": "7 D",
      "option": null,
      "price": 149.95,
      "regular_price": null,
      "online_quantity": 35,
      "promo_price": null,
      "availability": "in_stock"
    },
    {
      "sku": "36459600037",
      "color": "Brown",
      "size": "10 D",
      "option": null,
      "price": 149.95,
      "regular_price": null,
      "online_quantity": 495,
      "promo_price": null,
      "availability": "in_stock"
    }
  ]
}
```

`data` of `/store-stock` for size 10 D near ZIP 84045, read the same day. `stores` had 5 rows and is cut here.

```json
{
  "store": "Boot Barn",
  "country": "us",
  "sku": "36459600037",
  "zip": "84045",
  "store_id": null,
  "in_stock": true,
  "count": 5,
  "stores": [
    {
      "store_id": "0287",
      "name": "Saratoga Springs",
      "quantity": 1,
      "distance_miles": 2.19,
      "address": "1233 N Lake Drive, Suite C",
      "city": "Saratoga Springs",
      "state": "UT",
      "zip": "84045-5743"
    },
    {
      "store_id": "0423",
      "name": "West Jordan",
      "quantity": 1,
      "distance_miles": 18.85,
      "address": "7067 S. Plaza Center Drive",
      "city": "West Jordan",
      "state": "UT",
      "zip": "84084-1762"
    }
  ]
}
```

## Not available

- Review text and review counts.
- Coupons, delivery times and shipping cost.
- Clearance or prices that exist only inside one store.
- Stock of several sizes in one call: send one `sku` per call.
- Other countries and currencies: the US store only, in USD.
- Alerts when a price or stock changes.

## Guardrails

- Never fabricate prices, ids, sizes, quantities or stores. Only return data the API returned.
- `null` means Boot Barn did not show the value there. It is not zero.
- Do not say a size is sold out in a store from `in_stock` false alone. Say that no store was listed.
- Every call costs 2 credits. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Boot Barn no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 and `in_stock` false are answers and are charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api).
- `502` / `503` mean Boot Barn could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.146.0
npm install scavio@0.145.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.bootbarn.search({ query: "ariat boots", sort_by: "best_sellers" });
const { data: page } = await scavio.bootbarn.category({ category: "mens/boots-shoes" });
const { data: sale } = await scavio.bootbarn.clearance({ sort_by: "newest" });
const { data: item } = await scavio.bootbarn.product({ product_id: "2000293990" });
const { data: near } = await scavio.bootbarn.stores({ zip: "84045" });
const { data: stock } = await scavio.bootbarn.storeStock({ sku: "36459600037", zip: "84045" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.bootbarn.search(query="ariat boots")`, `client.bootbarn.category(category="mens/boots-shoes")`, `client.bootbarn.clearance(sort_by="newest")`, `client.bootbarn.product(product_id="2000293990")`, `client.bootbarn.stores(zip="84045")` and `client.bootbarn.store_stock(sku="36459600037", zip="84045")`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_bootbarn`, `get_bootbarn_category`, `get_bootbarn_product`, `get_bootbarn_clearance`, `get_bootbarn_stores` and `get_bootbarn_store_stock`. Boot Barn is opt-in: add `bootbarn` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.151.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,bootbarn"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/bootbarn-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api)
- [Browse a Category](https://scavio.dev/docs/bootbarn-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api)
- [Get Product](https://scavio.dev/docs/bootbarn-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api)
- [Clearance](https://scavio.dev/docs/bootbarn-clearance?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api)
- [Find Stores](https://scavio.dev/docs/bootbarn-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api)
- [Store Stock](https://scavio.dev/docs/bootbarn-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api)
- [Boot Barn API overview](https://scavio.dev/boot-barn-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=boot-barn-api)
