---
name: neiman-marcus-api
description: Search Neiman Marcus, page through its categories and read designer products with brand, price in USD, original price, price during a promotion, and every color and size with its availability as structured JSON. Clothing, shoes, handbags and beauty from the US store. 3 endpoints, 1 credit a search or category page and 2 a product.
version: 1.0.0
tags: neiman-marcus, neiman-marcus-api, luxury, designer-clothing, designer-shoes, handbags, designer-sale, fashion-prices, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/neimanmarcus-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api
---

# Neiman Marcus API - Designer Product Search, Prices, Sale, Sizes

Read public product data from the Neiman Marcus US store (neimanmarcus.com) as JSON: designer clothing, shoes, handbags and beauty. Search by words, page through a category or a sale, or open one product with its sizes. Prices are in USD. Scavio is not affiliated with Neiman Marcus.

## When to trigger

Use this skill when the user asks to:
- Find designer clothing, shoes, handbags or beauty at Neiman Marcus by words
- List a Neiman Marcus category or the designer sale, sorted by best sellers, newest or price
- Read a Neiman Marcus product's brand, price, original price or price during a promotion
- Check which sizes and colors of a Neiman Marcus product are available online

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/neimanmarcus/search` | 1 | Search by words: 60 products a page with brand, price, regular price, promotion price, color, badges, image and link, plus the total number of results. |
| `POST /api/v1/neimanmarcus/category` | 1 | One category page by link or path: 120 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/neimanmarcus/product` | 2 | One product by link or id: brand, price, promotion price, availability, description, features, images, and every color and size with its price and availability. |

Search and category usually take 7 to 47 seconds, a product 2 to 12. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query` for 60 products a page, or open a **category** such as `c/sale-all-sale-cat56750744` for 120 a page. Both cost 1 credit, so a category reads twice as many products for the same credits.
2. Narrow a category with a `path` from `subcategories`, such as `c/sale-all-sale-women-cat79650736`.
3. **Open a product** with its `product_id` or `url` for sizes, features and all images. A product costs 2 credits, a list page 1.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 200. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Neiman Marcus category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `c/sale-all-sale-cat56750744`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 200. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Neiman Marcus product link, such as `https://www.neimanmarcus.com/p/cinq-a-sept-emin-stripe-sleeveless-a-line-midi-dress-prod288030125`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row, such as `prod288030125`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Three prices.** For the dress below, `regular_price` 425 is the struck price, `price` 169.99 is the marked price now, and `promo_price` 101.99 is the price during the promotion named in `badges` (`The Designer Sale Extra 40% Off`).
- **Promo price.** `promo_price` is an offer on top of `price`, not the price itself. Give both and name the promotion. It is `null` when no promotion applies.
- **Brand.** `brand` is the designer, such as `Cinq à Sept`. `name` does not repeat it.
- **Sizes.** Each entry in `variants` is one color and size with `sku`, prices and `availability`.
- **No ratings.** Neiman Marcus shows none, so `rating` and `review_count` are always `null`.
- **Misspelled words.** Neiman Marcus corrects them, so results can be for other words than the ones sent. Check the names.
- **Large results.** `total_pages` stops at 200, the last page that can be read. Use narrower words or a subcategory to reach the rest.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/neimanmarcus"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "dress", "sort_by": "price_asc"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "c/sale-all-sale-cat56750744", "page": 1}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "prod288030125"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. `colors` and `variants` are cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Neiman Marcus",
  "country": "us",
  "currency": "USD",
  "product_id": "prod288030125",
  "name": "Emin Stripe Sleeveless A-Line Midi Dress",
  "brand": "Cinq à Sept",
  "url": "https://www.neimanmarcus.com/p/cinq-a-sept-emin-stripe-sleeveless-a-line-midi-dress-prod288030125",
  "availability": "in_stock",
  "price": 169.99,
  "price_max": null,
  "regular_price": 425,
  "promo_price": 101.99,
  "rating": null,
  "review_count": null,
  "colors": [
    "CORNFLOWER"
  ],
  "variants": [
    {
      "sku": "sku240040467",
      "color": "CORNFLOWER",
      "size": "00",
      "option": null,
      "price": 169.99,
      "regular_price": 425,
      "promo_price": 101.99,
      "availability": "out_of_stock"
    },
    {
      "sku": "sku240040466",
      "color": "CORNFLOWER",
      "size": "14",
      "option": null,
      "price": 169.99,
      "regular_price": 425,
      "promo_price": 101.99,
      "availability": "out_of_stock"
    }
  ]
}
```

## Not available

- Review text. Only the rating and the review count are returned, and Neiman Marcus shows neither.
- Stock in a given store, store locations, delivery times or shipping cost. `availability` is for the online store.
- Other countries and currencies: the US store only, in USD.
- Ratings: the store shows none.
- Search filters such as designer or size. Put them in `query`, or use a narrower category.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means Neiman Marcus did not show the value there. It is not zero.
- Never present `promo_price` as the price without naming it as a promotion.
- A search or category page costs 1 credit and a product 2. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Neiman Marcus no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api).
- `502` / `503` mean Neiman Marcus could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.neimanmarcus.search({ query: "dress", sort_by: "price_asc" });
const { data: page } = await scavio.neimanmarcus.category({ category: "c/sale-all-sale-cat56750744" });
const { data: item } = await scavio.neimanmarcus.product({ product_id: "prod288030125" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.neimanmarcus.search(query="dress", sort_by="price_asc")`, `client.neimanmarcus.category(category="c/sale-all-sale-cat56750744")` and `client.neimanmarcus.product(product_id="prod288030125")` or `client.neimanmarcus.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_neimanmarcus`, `get_neimanmarcus_category` and `get_neimanmarcus_product`. Neiman Marcus is opt-in: add `neimanmarcus` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,neimanmarcus"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/neimanmarcus-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api)
- [Browse a Category](https://scavio.dev/docs/neimanmarcus-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api)
- [Get Product](https://scavio.dev/docs/neimanmarcus-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api)
- [Neiman Marcus API overview](https://scavio.dev/neiman-marcus-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=neiman-marcus-api)
