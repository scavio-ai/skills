---
name: louis-vuitton-api
description: Louis Vuitton API for Louis Vuitton's own online store (louisvuitton.com; handbags, wallets, shoes, clothing, travel bags, jewelry, watches, perfumes and gifts, on the US storefront in USD in English, the French one in EUR in French and the Japanese one in JPY in Japanese) - what a Louis Vuitton bag, wallet or pair of shoes costs on the brand's own store today, as shown by Louis Vuitton. There is no keyword search - go from the menu's categories to a category to a product. Category lists hold 24 items per page with price, the site's own flag for buying online now, its tag and the site's total; one product has its price, color, material, size, dimensions, details, its other colors and sizes with their prices, and the same design in other materials or models with a link and no price (on 2026-12-07 the US All Handbags category held 355 items, with the Neverfull MM in Monogram, SKU M46987, at $2,240 and not flagged for buying online at that moment, and the Silhouette Ankle Boot in Black, SKU 1ALCJU, read $1,800; the Mocassin Major in Noir read 1 000,00€ on the French storefront); the US stores in Louis Vuitton's store locator (105 entries) by state or city with address, phone, hours, departments and the pickup flag. 4 endpoints, 2 credits each; usually 3 to 15 s, allow 120 s. Keyword search, lookup by SKU alone, sorts, filters, unit counts, store stock, reviews, images, price history, checkout, stores outside the US and Louis Vuitton's other country storefronts are not offered.
version: 1.0.0
tags: louis-vuitton, louis-vuitton-api, louisvuitton, louisvuitton-com, lv, louis-vuitton-product-data, louis-vuitton-prices, louis-vuitton-price, louis-vuitton-price-list, louis-vuitton-bags, louis-vuitton-bag, louis-vuitton-bag-prices, louis-vuitton-handbags, louis-vuitton-neverfull, louis-vuitton-speedy, louis-vuitton-alma, louis-vuitton-onthego, louis-vuitton-pochette, louis-vuitton-monogram, louis-vuitton-wallet, louis-vuitton-wallets, louis-vuitton-belt, louis-vuitton-shoes, louis-vuitton-sneakers, louis-vuitton-boots, louis-vuitton-luggage, louis-vuitton-jewelry, louis-vuitton-watches, louis-vuitton-perfume, louis-vuitton-men, louis-vuitton-women, louis-vuitton-stores, louis-vuitton-store-locator, louis-vuitton-usa, louis-vuitton-france, louis-vuitton-japan, designer-bags, designer-handbags, luxury-handbags, luxury-bags, luxury-fashion, luxury, handbags, handbag-prices, fashion, store-locator, product-data, ecommerce, usd, eur, jpy, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/louisvuitton-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api

---

# Louis Vuitton API (louisvuitton.com) - Prices for Handbags, Travel Bags, Wallets and Shoes, US Stores

Read Louis Vuitton's own online store (louisvuitton.com): the categories in its menu, the items of one category with their prices, one product with its other colors and sizes, and the US stores of its store locator. All 4 endpoints return structured JSON and cost 2 credits each.

**There is no keyword search.** To find an item, go `/categories`, then `/category`, then `/product`. Each step gives the links the next one needs.

`country` picks the storefront. Each is that storefront's own products, prices and text:

| `country` | Currency | Language | Categories, category, product | Stores |
|---|---|---|---|---|
| `us` (default) | USD | English | yes | yes |
| `fr` | EUR | French | yes | no |
| `jp` | JPY | Japanese | yes | no |

Louis Vuitton's other country storefronts are not offered. Scavio is not affiliated with or endorsed by Louis Vuitton; this skill reads the public pages of the store on request.

**The job this skill is for: what a Louis Vuitton bag, wallet or pair of shoes costs on the brand's own store today, as shown by Louis Vuitton, which colors and sizes it comes in, and where the US stores are.** Category rows carry `sku`, `name`, `price`, `buy_online`, `tag` and `material`. `/product` adds color, size, dimensions, details and `variants` with their prices.

Nine limits shape every answer, so say them plainly:
- **2 credits per call.** Every endpoint in every country is 2 credits, and each page of a category is one call. `credits_used` in the response is the truth. A not-found (`404`) and an empty list are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 3 to 15 s. A failed attempt is tried once more, so allow a client timeout of 120 s on every call.
- **No search, sorts or filters.** A category comes in the site's own order, 24 items per page. To find one model, take the narrowest category that fits and read the names page by page.
- **Links, not SKUs.** `/category` and `/product` take a `url`. A SKU alone does not work, and the site answers only the current link of a page: send links exactly as a fresh answer lists them.
- **One price, no was price.** `price` is the price as shown by Louis Vuitton and `price_text` the same price as the site writes it. `price_from` marks a starting price.
- **Some prices are not shown.** `price_on_request` true means the site shows no price for the item: every price of it is `null`. Say "price on request" and never estimate one.
- **No unit counts.** `buy_online` (category) is the site's flag that the item can be bought online at the moment. `sold_online` (product) only says that the site sells the item online: it can stay true while the item is out of stock.
- **Some categories come in sections** (watches, men's all bags). They answer the first items of each section, up to 4 sections per page, with `total` `null` and `total_pages` given. The rest of a section is not available there: a narrower category can hold more.
- **Stores are US only**, with no product stock. A closed store can stay listed with "(CLOSED)" in its name.

Not available: keyword search, suggestions, lookup by SKU alone, sorts, filters, was prices, deals, unit counts, stock in stores, reviews, images, price history, stores outside the US, Louis Vuitton's other country storefronts, orders, carts and checkout.

Why not the official API: Louis Vuitton has no public product API. This skill reads the public pages of the store on request instead, with no account.

See also: `coach-api` for Coach handbags, and `ssense-api` or `saks-fifth-avenue-api` for stores that carry other designer brands.

## When to trigger

Use this skill when the user asks to:
- See what a Louis Vuitton bag, wallet, belt, pair of shoes or other item costs on the brand's own store
- List a Louis Vuitton category (handbags, totes, small leather goods, sneakers, rolling luggage) with prices
- Read one Louis Vuitton product: color, material, size, dimensions, details, and its other colors and sizes with prices
- Browse the categories in the Louis Vuitton menu
- Read the French storefront in EUR or the Japanese one in JPY
- Find Louis Vuitton stores in a US state or city, with address, phone and hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Louis Vuitton call costs 2 credits, so 50 credits cover up to 25 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 120 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/louisvuitton/categories` | Start here: the product categories in the store's menu, each with the link to send to category | 2 |
| `POST /api/v1/louisvuitton/category` | One category by its link: 24 items per page with price, the site's flag for buying online now, its tag, material and the site's total | 2 |
| `POST /api/v1/louisvuitton/product` | One product by its link: price, color, material, size, dimensions, details, its categories, its other colors and sizes with their prices, and the same design in other materials or models | 2 |
| `POST /api/v1/louisvuitton/stores` | The US stores in Louis Vuitton's store locator, by state or city, with address, phone, hours, departments and the pickup flag | 2 |

## Workflow

1. **Get the menu.** `/categories` with a `country`. Match the user's words against `parents` and `name`: the US handbags list is `parents` ["Women", "Handbags"], `name` "View All". Names are in the storefront's language.
2. **List a category.** `/category` with that entry's `url`. Page with `page` while `has_more` is true, and stop once the item is found.
3. **Read one product.** `/product` with the row's `url`. Take `price_text`, `color`, `size` and `variants`.
4. **Another color, size or material.** Colors and sizes in `variants` carry their own prices. A material or model has a `null` price: send its `url` to `/product`.
5. **Find a store.** `/stores` with a `state` or a `city`. It needs no product.

When the user gives a Louis Vuitton product link that ends in the SKU, start at step 3. When they give only a SKU or a model name, start at step 1.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | categories | `us` (default), `fr` or `jp` |
| `url` | category (required) | A category link of an offered storefront: `categories[].url` of categories or of product. It ends in `/_/N-` and an id. Filtered and search links are refused |
| `page` | category | Page number, 1-100 (default 1); 24 items per page |
| `url` | product (required) | A product link of an offered storefront that ends in the SKU: `items[].url` or `items[].variants[].url` of category, `variants[].url` of product, or the link of the product page |
| `country` | category, product | Not needed: the link's storefront picks the country. When sent, it must be the same |
| `state` | stores | A two-letter US state code, e.g. `NY`. Default: every state |
| `city` | stores | Part of the city or store name, up to 60 characters, e.g. `New York` |

Send `page` as a number and everything else as strings.

## Examples

All captured on 2026-12-07.

### Categories

`/categories` with `{}` (US storefront): `count` 231. Three entries, without their links:

```json
[
  { "name": "View All", "parents": ["Women", "Handbags"] },
  { "name": "Totes", "parents": ["Women", "Handbags"] },
  { "name": "Sneakers", "parents": ["Men", "Shoes"] }
]
```

Each also carries the `url` to send to `/category`. `parents` is the menu above a category and has no list of its own: "View All" holds the whole list.

### Category

`/category` with the `url` of "View All" under Women, Handbags: `category_name` "All Handbags", `total` 355, `total_pages` 15, `count` 24, `has_more` true, `sections` []. Two rows, abridged, as shown by Louis Vuitton:

```json
[
  {
    "sku": "M46784",
    "product_id": "nvprod4690067v",
    "name": "High Rise",
    "price": 2020,
    "price_text": "$2,020.00",
    "price_from": false,
    "price_on_request": false,
    "buy_online": true,
    "tag": null,
    "material": "Monogram",
    "variants": []
  },
  {
    "sku": "M46987",
    "name": "Neverfull MM",
    "price": 2240,
    "price_text": "$2,240.00",
    "price_from": false,
    "price_on_request": false,
    "buy_online": false,
    "tag": "Customizable",
    "material": "Monogram"
  }
]
```

Report the second as "Neverfull MM in Monogram (SKU M46987), $2,240.00 as shown by Louis Vuitton; the site did not offer it for buying online at that moment". 22 of the 24 rows had `buy_online` true. One name can be several items: this page also lists a Neverfull MM in Monogram Empreinte Leather at $3,050.00, so give the material and the SKU with every price.

### Product

`/product` with the `url` of the Silhouette Ankle Boot. Abridged, as shown by Louis Vuitton:

```json
{
  "country": "us",
  "currency": "USD",
  "sku": "1ALCJU",
  "product_id": "A1QE3XPC",
  "name": "Silhouette Ankle Boot",
  "price": 1800,
  "price_text": "$1,800.00",
  "price_from": false,
  "price_on_request": false,
  "sold_online": true,
  "sold_by_client_services": true,
  "back_order": false,
  "tag": "New",
  "color": "Black",
  "material": null,
  "size": "38.0",
  "dimensions": null,
  "details": ["Black", "Plain calf leather", "Zipper", "Signature details", "Leather outsole", "Monogram Flower heel, 10cm/3.9 inch", "Made in Italy"],
  "personalizable": false,
  "variants": [
    { "sku": "1ALCJE", "differs_by": "color", "color": "White", "size": "38.0", "price": 1800, "price_text": "$1,800.00", "sold_online": true },
    { "sku": "1ALCJO", "differs_by": "size", "color": "Black", "size": "35.0", "price": 1800, "price_text": "$1,800.00", "sold_online": true }
  ]
}
```

The full answer has 12 `variants` (White in this size, and 11 more sizes in Black) and 22 `skus`. Every size has its own SKU and link. `sold_online` true on a size does not mean that the size is in stock.

On the French storefront, the product page of the Mocassin Major: `currency` "EUR", `sku` "1AL23Y", `price` 1000, `price_text` "1 000,00€", `tag` "Nouveau", `color` "Noir", `size` "08", and 17 `variants` (one in Marron, 16 more sizes).

### Stores

`/stores` with `{"state": "NY"}`: `total` 105, `count` 13. One store, abridged:

```json
{
  "store_id": "USO",
  "name": "Louis Vuitton New York SoHo",
  "street": "116 Greene Street",
  "city": "New York",
  "state": "NY",
  "postal_code": "10012",
  "phone": "+12122749090",
  "hours": [{ "day": "Monday", "hours": "11:00 / 19:00" }, { "day": "Sunday", "hours": "12:00 / 18:00" }],
  "closing_days": "Thanksgiving Day, Christmas Day",
  "pickup": true,
  "flagship": false
}
```

`states` counts the stores of each state: California 17, Florida 14, New York 13, Texas 11 and more. The list is the locator's own: the New York answer also holds a cafe and a chocolate shop, and the East Hampton store had no hours. Read the name, and tell the user to call when the hours are missing.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def louisvuitton(endpoint, body):
    # Usually 3 to 15 s; a failed attempt is tried once more
    r = requests.post(f"{BASE}/api/v1/louisvuitton/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. The menu: there is no search, so start here (2 credits)
menu = louisvuitton("categories", {"country": "us"})["data"]["categories"]
handbags = next(c for c in menu if c["parents"] == ["Women", "Handbags"] and c["name"] == "View All")

# 2. The first page of that category (2 credits)
page = louisvuitton("category", {"url": handbags["url"], "page": 1})["data"]
print(page["category_name"], page["total"], page["total_pages"])
for i in page["items"]:
    print(i["sku"], i["name"], i["material"], "price on request" if i["price_on_request"] else i["price_text"], i["buy_online"])

# 3. One product from the list (2 credits)
item = louisvuitton("product", {"url": page["items"][0]["url"]})["data"]
print(item["name"], item["sku"], item["price_text"], item["color"], item["dimensions"])
for v in item["variants"]:
    print(v["differs_by"], v["name"], v["color"], v["size"], v["price_text"])

# 4. The stores in New York State (2 credits)
for s in louisvuitton("stores", {"state": "NY"})["data"]["stores"]:
    print(s["name"], s["street"], s["city"], s["phone"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Louis Vuitton"), `country` and `notes` that restate the limits. Categories, category and product also carry `language` and `currency`.

- **categories** - `count`, `categories` [{`name`, `parents`, `url`}].
- **category** - `category_name`, `url`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items` [{`sku`, `product_id`, `name`, `url`, price fields, `buy_online`, `tag`, `material`, `variants` [{`sku`, `name`, `url`}]}], `sections` [{`title`, `total`, `skus`}].
- **product** - `sku`, `product_id`, `name`, `url`, price fields, `sold_online`, `sold_by_client_services`, `back_order`, `tag`, `color`, `material`, `size`, `dimensions`, `details`, `personalizable`, `categories` [{`path`, `url`}], `variants` [{`sku`, `differs_by`, `name`, `color`, `material`, `size`, price fields, `sold_online`, `url`}], `skus`.
- **stores** - `state`, `city`, `total`, `count`, `stores` [{`store_id`, `name`, `url`, `street`, `city`, `state`, `postal_code`, `latitude`, `longitude`, `phone`, `hours` [{`day`, `hours`}], `closing_days`, `pickup`, `flagship`, `departments`}], `states` [{`state`, `count`}].
- **price fields** - `price`, `price_text`, `price_from`, `price_on_request`.

Prices are numbers in the storefront's currency. `total` is the site's own count on a category (`null` when it comes in sections, where an item can be on more than one page), and the number of US entries in the locator on stores. `dimensions` is length x height x width. `differs_by` is `color`, `material`, `size`, `model`, `finish`, `fragrance`, `carat` or `language`. `skus` lists every SKU the site groups with the product. `pickup` marks a store that hands out online orders.

## Guardrails

- Name the store "Louis Vuitton (louisvuitton.com)" on first mention, with the storefront's country, and give every price in the answer's `currency`. Never call this an official Louis Vuitton API, and never suggest that Louis Vuitton is involved: Scavio is not affiliated with or endorsed by Louis Vuitton.
- Search: when the user asks to search for a model, say that keyword search is not available, then go through the categories. Not finding a model in one category does not prove that Louis Vuitton does not sell it: name the category and pages you read.
- Prices: every price is "as shown by Louis Vuitton" at the `fetched_at` time. There is no earlier price to compare with, so never state a discount or a price increase. Never convert between currencies, and never fill in a price that is `null`.
- Stock: never say "in stock" from `sold_online`, never state a unit count, and never say that a store has an item. For store stock, tell the user to call the store.
- Flags and tags: `tag`, `back_order`, `sold_by_client_services` and `personalizable` are the site's own. Quote them without explaining them.
- Authenticity: this skill cannot tell whether an item someone owns or is offered is genuine. A SKU or a detail that matches proves nothing.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its colors and sizes or a store at the moment they ask. Scavio does not store Louis Vuitton data: each call fetches the public page at the moment the request asks for it, with no response cache. Louis Vuitton's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name, material, color and SKU; do not link to Louis Vuitton pages, and do not republish product text at length. No images are returned.
- Read-only: this skill never adds to a cart, books an appointment or buys anything.
- Never fabricate prices, SKUs, links, colors, sizes or stores. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us`, `fr` or `jp`, or one that does not match the link; on category, no `url`, a link that is not a category link of an offered storefront, a filtered or search link, or a `page` outside 1-100; on product, no `url`, a SKU alone, or a link that does not end in the SKU; on stores, a `state` that is not two letters or a `city` over 60 characters.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a category the storefront does not have or that has no product list, or a product that is gone. Take the link from a fresh `/categories` or `/category` answer rather than guessing one.
- A page past the last one, and a state or city without a store, answer an empty list, charged as a normal call.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. An outdated link can also answer a `502`: Scavio already tried a failed attempt once more, so if a retry fails too, take the current link from `/categories` or `/category`.
- Allow a client timeout of 120 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.123.0
npm install scavio@0.124.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: menu } = await scavio.louisvuitton.categories({ country: "us" });
const totes = menu.categories.find((c) => c.name === "Totes" && c.parents.includes("Handbags"));
const { data: list } = await scavio.louisvuitton.category({ url: totes.url, page: 1 });
const { data: item } = await scavio.louisvuitton.product({ url: list.items[0].url });
const { data: stores } = await scavio.louisvuitton.stores({ state: "NY" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.louisvuitton.categories(...)`, `category`, `product` and `stores`, with the same parameter names as keyword arguments: `client.louisvuitton.categories(country="fr")`, `client.louisvuitton.category(url=link, page=2)`, `client.louisvuitton.stores(city="New York")`. Allow 120 s on every call.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `get_louisvuitton_categories`, `get_louisvuitton_category`, `get_louisvuitton_product` and `get_louisvuitton_stores`. There is no search tool: call them in that order to find an item. Louis Vuitton is opt-in: add `louisvuitton` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.125.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,louisvuitton"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [categories](https://scavio.dev/docs/louisvuitton-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api), [category](https://scavio.dev/docs/louisvuitton-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api), [product](https://scavio.dev/docs/louisvuitton-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api), [stores](https://scavio.dev/docs/louisvuitton-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api). Platform page: [scavio.dev/louisvuitton-api](https://scavio.dev/louisvuitton-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=louis-vuitton-api).
