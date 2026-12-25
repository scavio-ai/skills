---
name: columbia-sportswear-api
description: Search Columbia Sportswear, list its categories and read jackets, clothing and shoes with price in USD, regular price, rating, review count, fabric, and every color and size with its own price and availability as structured JSON. US store. 3 endpoints, 2 credits each.
version: 1.0.0
tags: columbia, columbia-sportswear, columbia-sportswear-api, jackets, outerwear, outdoor-clothing, hiking, clothing-prices, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/columbia-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api
---

# Columbia Sportswear API - Jackets, Product Search, Prices, Sizes

Read public product data from the Columbia Sportswear US store (columbia.com) as JSON: outerwear, clothing and shoes. Search by words, list a category, or open one product with every color and size. Prices are in USD. Scavio is not affiliated with Columbia Sportswear.

## When to trigger

Use this skill when the user asks to:
- Find Columbia jackets, fleece, clothing or shoes by words
- List a Columbia category sorted by newest, price or rating
- Read a Columbia product's price, regular price, fabric, rating or review count
- Check which colors and sizes of a Columbia product are available online, and what each one costs

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/columbia/search` | 2 | Search by words: the first 47 products of the chosen order with price, regular price, colors, image and link, plus the total number of results. No second page. |
| `POST /api/v1/columbia/category` | 2 | One category by link or path: the first 47 products of the chosen order, the total, the breadcrumb and the subcategories. No second page. |
| `POST /api/v1/columbia/product` | 2 | One product by link or id: price range, availability, description, features, images, rating, and every color and size with its own price and availability. |

A call usually takes 3 to 24 seconds. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query`, or open a **category** such as `c/womens-jackets`. Each returns the first 47 products of the chosen order.
2. When `total` is higher (232 in that category), reach other products with another `sort_by` or with a `path` from `subcategories`, such as `c/womens-fleece-jackets`. Each is a new call and costs 2 credits.
3. **Open a product** with its `product_id` or `url` for sizes, fabric, rating and prices by color. Search and category rows have none of these.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `newest`, `price_asc`, `price_desc`, `top_rated`. |
| `page` | integer | no | Only `1`. Columbia gives no further page. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Columbia category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `c/womens-jackets`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `newest`, `price_asc`, `price_desc`, `top_rated`. |
| `page` | integer | no | Only `1`. Columbia gives no further page. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Columbia product link, such as `https://www.columbia.com/p/womens-powder-lite-ii-hooded-jacket-2089391.html`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row, such as `2089391`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is the lowest price charged now and `price_max` the highest: 99 to 165 for the jacket below, with `regular_price` 165.
- **Colors differ.** Each entry in `variants` is one color and size with its own `sku`, `price`, `regular_price` and `availability`. Quote the variant when the user names a color or size.
- **Sold out colors.** The headline `price` covers what can be bought. A color that is sold out can keep an older, lower price in `variants`, so read `availability` before quoting it.
- **Features.** `features` holds the activity, such as `Hiking`, and the fabric.
- **Ratings.** Only `/product` gives `rating` and `review_count`; they are `null` in search and category.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/columbia"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "jacket", "sort_by": "price_asc"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "c/womens-jackets"}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "2089391"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. `colors` and `variants` are cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Columbia",
  "country": "us",
  "currency": "USD",
  "product_id": "2089391",
  "name": "Women's Powder Lite II Hooded Jacket",
  "brand": "Columbia",
  "url": "https://www.columbia.com/p/womens-powder-lite-ii-hooded-jacket-2089391.html",
  "availability": "in_stock",
  "price": 99,
  "price_max": 165,
  "regular_price": 165,
  "promo_price": null,
  "rating": 4.59,
  "review_count": 450,
  "colors": [
    "Collegiate Navy",
    "Purple Tint",
    "Tea Light"
  ],
  "variants": [
    {
      "sku": "195981271492",
      "color": "Black",
      "size": "S",
      "option": null,
      "price": 99,
      "regular_price": 165,
      "availability": "out_of_stock"
    },
    {
      "sku": "195981271485",
      "color": "Black",
      "size": "XS",
      "option": null,
      "price": 99,
      "regular_price": 165,
      "availability": "in_stock"
    }
  ]
}
```

## Not available

- Review text. Only the rating and the review count are returned.
- Stock in a given store, store locations, delivery times or shipping cost. `availability` is for the online store.
- Other countries and currencies: the US store only, in USD.
- More than 47 products from one search or category call.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means Columbia did not show the value there. It is not zero.
- Say that a list is the first 47 of `total` when `total` is higher.
- Every call costs 2 credits. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Columbia no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api).
- `502` / `503` mean Columbia could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.columbia.search({ query: "jacket", sort_by: "price_asc" });
const { data: page } = await scavio.columbia.category({ category: "c/womens-jackets" });
const { data: item } = await scavio.columbia.product({ product_id: "2089391" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.columbia.search(query="jacket", sort_by="price_asc")`, `client.columbia.category(category="c/womens-jackets")` and `client.columbia.product(product_id="2089391")` or `client.columbia.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_columbia`, `get_columbia_category` and `get_columbia_product`. Columbia is opt-in: add `columbia` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,columbia"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/columbia-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api)
- [Browse a Category](https://scavio.dev/docs/columbia-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api)
- [Get Product](https://scavio.dev/docs/columbia-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api)
- [Columbia Sportswear API overview](https://scavio.dev/columbia-sportswear-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=columbia-sportswear-api)
