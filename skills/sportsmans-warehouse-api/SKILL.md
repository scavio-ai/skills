---
name: sportsmans-warehouse-api
description: Search Sportsman's Warehouse, list its categories and online clearance by department, and read tents, boots, fishing and hunting gear with price in USD, original price, rating, and every size with its UPC, price and website availability as structured JSON. Find its stores by US state. US store. 5 endpoints, 1 credit each.
version: 1.0.0
tags: sportsmans-warehouse, sportsmans, sportsmans-warehouse-api, camping-gear, tents, fishing-gear, hunting-gear, outdoor-gear, boots, clearance, upc, store-locator, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/sportsmans-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api
---

# Sportsman's Warehouse API - Outdoor Gear Prices, Clearance, Stores

Read public product and store data from the Sportsman's Warehouse US store (sportsmans.com) as JSON: camping, fishing, hunting and shooting gear, clothing and footwear. Search by words, list a category or one department of the online clearance, open one product with every size, or find stores by state. Prices are in USD. Scavio is not affiliated with Sportsman's Warehouse.

## When to trigger

Use this skill when the user asks to:
- Find Sportsman's Warehouse tents, boots, fishing gear or other products by words
- List a Sportsman's Warehouse category sorted by rating, price, sale or newest
- See what is on Sportsman's Warehouse's online clearance in one department, such as footwear or camping
- Read a Sportsman's Warehouse product's price, sizes, UPCs, features, rating or website availability
- List the Sportsman's Warehouse stores of a US state, or read one store's address, phone and hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free. An empty list and a page the store no longer has are charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/sportsmans/search` | 1 | Search by words: 46 products a page with price, original price, rating, review count, colors, badges, image and link, plus the total number of results. |
| `POST /api/v1/sportsmans/category` | 1 | One category by link or path: 46 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/sportsmans/product` | 1 | One product by link or id: price, availability, description, features and specifications, images, rating, and every size or choice with its sku, price, UPC, availability and clearance mark. |
| `POST /api/v1/sportsmans/clearance` | 1 | One department of the website's clearance: 46 products a page with the same fields as a category. |
| `POST /api/v1/sportsmans/stores` | 1 | The stores of a US state with city and link, or one store's address, ZIP, phone, coordinates and hours by its link. |

A call usually takes 4 to 20 seconds, at times 40 seconds or more. Set a client timeout of 100 seconds on all five.

## Workflow

1. **Find products** with `/search` (`query`), `/category` or `/clearance` (`department`). Use `page` for more; `total_pages` says how many there are.
2. **Go down the categories.** A top category such as `camping-gear-supplies/c/cat100829` returns `subcategories` and no products. Send a `subcategories[].path` until products appear, such as `camping-gear-supplies/tents-shelters/tents/c/cat100834`.
3. **Open a product** with its `product_id` or `url`. Lists have no sizes.
4. **Find a store.** Send `state` to `/stores`, then send the `url` of one store for its address, phone and hours. That is two calls.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `top_rated`, `price_asc`, `price_desc`, `sale`, `newest`. |
| `page` | integer | no | Page number, 1 to 200. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Sportsman's Warehouse category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it. The path always ends in `c/cat` and a number. |
| `sort_by` | string | no | The same values as `/search`. Defaults to relevance. |
| `page` | integer | no | Page number, 1 to 200. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Sportsman's Warehouse product link, as `products[].url` gives it. |
| `product_id` | string | no | Instead of `url`: the product number, such as `p201543`, or one size's sku, such as `1526403`. |

### `/clearance`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `department` | string | yes | One of `ammo`, `guns`, `optics`, `gun_safes`, `shooting`, `hunting`, `archery`, `fishing`, `clothing`, `camo`, `footwear`, `camping`, `cooking`, `knives_tools`, `electronics`, `boating`. |
| `sort_by` | string | no | The same values as `/search`. Defaults to relevance. |
| `page` | integer | no | Page number, 1 to 200. Defaults to 1. |

### `/stores`

Send `state` or `url`, not both.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `state` | string | no | Two-letter US state code, such as `UT`. Returns city, state and link of each store. |
| `url` | string | no | Instead of `state`: one store's link, as `stores[].url` gives it. Returns that store's address, ZIP, phone, coordinates and hours. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Product lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is what the store charges now, the lowest when sizes differ, and `price_max` the highest then: 38.97 to 59.99 for the boots below. `regular_price` is the original price when the store shows a markdown for a single price, `null` otherwise. `promo_price` is always `null`.
- **Sizes differ.** Each entry in `variants` is one size or choice with its own `sku`, `price`, `availability` and `upc`. Quote the variant when the user names a color or size. `option` holds any other choice.
- **Clearance by size.** `variants[].clearance` is true when the store marks that very size as clearance. Other sizes of the same product can be at full price.
- **Clearance list.** It is the website's own. Markdowns made only inside one store are not on the website and not in the answer.
- **Regular price of a product.** With several sizes `/product` gives `null`. Send one size's `sku` as `product_id`: the answer is that size alone, with its original price. For the boots below, `1526390` gives 38.97 and 59.99.
- **Features.** `features` holds the feature list and the specifications, such as `Waterproof: Yes`.
- **Stock.** `availability` is for the website: `in_stock` or `out_of_stock`, without a quantity. It says nothing about a store.
- **Loose matches.** Words that match nothing are answered with loose matches. Check the names before presenting them as results.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/sportsmans"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def call(endpoint, body):
    r = requests.post(f"{BASE}/{endpoint}", headers=HEADERS, json=body, timeout=100)
    r.raise_for_status()
    return r.json()["data"]

tents = call("category", {"category": "camping-gear-supplies/tents-shelters/tents/c/cat100834"})
print(tents["title"], tents["total"])
for p in tents["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["rating"], p["name"])

item = call("product", {"product_id": "p201543"})
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"], v["clearance"])

for s in call("stores", {"state": "UT"})["stores"]:
    print(s["city"], s["url"])
```

Part of `data` for that product, read on 2026-12-31. `variants` has 11 entries and is cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Sportsman's Warehouse",
  "country": "us",
  "currency": "USD",
  "product_id": "p201543",
  "name": "Tamarack Men's Tundra II Waterproof Winter Boots",
  "brand": "Tamarack",
  "url": "https://www.sportsmans.com/footwear-outdoor-casual-men-women-youth/mens-winter-boots/tamarack-mens-tundra-ii-waterproof-winter-boots/p/p201543",
  "availability": "in_stock",
  "price": 38.97,
  "price_max": 59.99,
  "regular_price": null,
  "promo_price": null,
  "rating": null,
  "review_count": null,
  "colors": [
    "Black",
    "Brown"
  ],
  "variants": [
    {
      "sku": "1526403",
      "color": "Black",
      "size": "14",
      "option": null,
      "price": 59.99,
      "regular_price": null,
      "upc": "035102709957",
      "clearance": false,
      "promo_price": null,
      "availability": "in_stock"
    },
    {
      "sku": "1526390",
      "color": "Brown",
      "size": "8",
      "option": null,
      "price": 38.97,
      "regular_price": null,
      "upc": "035102709964",
      "clearance": true,
      "promo_price": null,
      "availability": "in_stock"
    }
  ]
}
```

## Not available

- Stock at a store, and stock quantities.
- Stores near a ZIP code: list them by state.
- Review text and coupons.
- Clearance or prices that exist only inside one store.
- Delivery times and shipping cost.
- Other countries and currencies: the US store only, in USD.
- Alerts when a price or stock changes.

## Guardrails

- Never fabricate prices, ids, sizes, UPCs, availability or stores. Only return data the API returned.
- `null` means Sportsman's Warehouse did not show the value there. It is not zero.
- Do not tell the reader that a store has an item. `availability` is for the website only.
- This is product data only. Give no advice on whether or how someone may buy a regulated item.
- Every call costs 1 credit. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Sportsman's Warehouse no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api).
- `502` / `503` mean Sportsman's Warehouse could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.146.0
npm install scavio@0.145.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.sportsmans.search({ query: "tent", sort_by: "top_rated" });
const { data: page } = await scavio.sportsmans.category({ category: "camping-gear-supplies/tents-shelters/tents/c/cat100834" });
const { data: sale } = await scavio.sportsmans.clearance({ department: "footwear" });
const { data: item } = await scavio.sportsmans.product({ product_id: "p201543" });
const { data: utah } = await scavio.sportsmans.stores({ state: "UT" });
const { data: store } = await scavio.sportsmans.stores({ url: "https://stores.sportsmans.com/sportsmans-warehouse/us/ut/saratoga-springs/851-n.-redwood-rd" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.sportsmans.search(query="tent")`, `client.sportsmans.category(category="camping-gear-supplies/tents-shelters/tents/c/cat100834")`, `client.sportsmans.clearance(department="footwear")`, `client.sportsmans.product(product_id="p201543")` and `client.sportsmans.stores(state="UT")`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_sportsmans`, `get_sportsmans_category`, `get_sportsmans_product`, `get_sportsmans_clearance` and `get_sportsmans_stores`. Sportsman's Warehouse is opt-in: add `sportsmans` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.151.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,sportsmans"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/sportsmans-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api)
- [Browse a Category](https://scavio.dev/docs/sportsmans-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api)
- [Get Product](https://scavio.dev/docs/sportsmans-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api)
- [Clearance](https://scavio.dev/docs/sportsmans-clearance?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api)
- [Find Stores](https://scavio.dev/docs/sportsmans-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api)
- [Sportsman's Warehouse API overview](https://scavio.dev/sportsmans-warehouse-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sportsmans-warehouse-api)
