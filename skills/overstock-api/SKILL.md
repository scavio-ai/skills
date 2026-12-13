---
name: overstock-api
description: Overstock API for Overstock (overstock.com), the online furniture, rugs and home store, United States only, prices in USD - what an item costs on Overstock today as the site shows it - read the first page of one Overstock category by link or path (rugs, lighting, sofas, outdoor furniture ...), up to 69 items in the site's own order with the page count the site states, each item with its product id, name, link, price, rating, review count and image; one item by link with brand, SKU, price, the reference price (e.g. MSRP) with the saving and percent only as the site prints them, the sale flag, availability, rating and review count, every option (size, colour, set) with its own price, reference price, status and units available as the site gives them, the specifications, the category path and the images (on 2026-12-13 the Rugs category stated 84 pages, its first page holding 69 items in Best Selling order, the Nourison Sandy Indoor / Outdoor Solid Area Rug showing 21.33 USD with a 4.39 rating over 49 reviews; the Alexander Home Charlotte Modern Ombre Area Rug read 49.71 USD with the reference price MSRP 99 USD as printed, in stock, rated 4.48 over 267 reviews, in 10 sizes from 49.71 to 807.70 USD, the 5' 3" x 7' 6" size with 109 units available). 2 endpoints, 1 credit each; usually 3 to 12 s, allow 60 s. No keyword search, category pages after the first, sort, review texts or other countries.
version: 1.0.0
tags: overstock, overstock-api, overstock-com, overstock-category, overstock-product, overstock-prices, overstock-furniture, overstock-rugs, overstock-home, overstock-lighting, overstock-msrp, overstock-sku, area-rugs, rug-prices, furniture-prices, home-decor, outdoor-furniture, lighting, reference-price, product-options, units-available, product-specifications, category-pages, product-data, us, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/overstock-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=overstock-api

---

# Overstock API (overstock.com) - Furniture, Rugs and Home Prices in USD, Category Pages, Item Options, Specs

Read Overstock (overstock.com), the online furniture, rugs and home store. List the first page of one Overstock category by link or path, and read one item by link with its reference price as printed, every option with its own price and units available, and its specifications. Both endpoints return structured JSON and cost 1 credit each.

**One market: the United States, prices in USD.** There is no `country` parameter; overstock.com shows one range and one set of prices.

Overstock is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Overstock; Scavio fetches the public page on request.

**The job this skill is for: catalogue and price lookups on Overstock - what an item costs on overstock.com today as the site shows it, with the reference price (e.g. MSRP) and the saving the site prints next to it, what the first page of a category holds and in which order, and the full detail of one item: brand, SKU, availability, rating, every option (size, colour, set) with its own price, status and units available, and the specifications (material, style, room, country of origin).** Category rows carry `product_id`, `item_id`, `name`, `url`, `price`, `rating`, `review_count` and `image`. `/product` adds `brand`, `sku`, `reference_price`, `on_sale`, `availability`, `in_stock`, `variations`, `specifications`, `categories` and `images`.

Five limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`: an unknown item, or a link without an item list) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 3 to 12 s; allow 60 s.** Set a client timeout of 60 s, or slower calls will be cut off before they answer.
- **Prices as shown on Overstock, in USD.** `price` is the price shown (on `/product`, the lowest-priced option). `reference_price` is the struck-through figure the page prints next to it, with its `type` as the page names it (e.g. MSRP) and `savings` and `savings_percent` exactly as the page gives them; null where the page shows none. Savings are never computed.
- **First page of a category only.** `/category` returns page 1, up to 69 items in the site's own order (`sort` gives its name, e.g. Best Selling). `pages` is the page count the site states, returned as stated; later pages are not offered.
- **No keyword search and no sort.** Start from a category link (the site's menus, or `categories[].url` on a product) or an item link.

Not available: keyword search, category pages after the first, sort, filters, review texts, questions and answers, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `wayfair-api` for Wayfair, `costway-api` for Costway, `bed-bath-and-beyond-api` for Bed Bath & Beyond and `ashley-furniture-api` for Ashley.

## When to trigger

Use this skill when the user asks to:
- List what the first page of an Overstock category holds (rugs, area rugs, lighting, sofas, outdoor furniture) with each item's price, rating and review count, in the site's own order
- Read one Overstock item by link: price, the reference price (e.g. MSRP) and saving as printed, sale flag, availability, brand, SKU, rating and review count
- See every option of an Overstock item (size, colour, set) with its own price, reference price, status and units available as the site gives them
- Read the specifications of an Overstock item: material, pattern, style, room, dimensions, model number, country of origin

Do not use it for keyword search, category pages after the first, sorting, review texts, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=overstock-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=overstock-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Overstock call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 3 to 12 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/overstock/category` | Page 1 of one Overstock category by link or path (e.g. `/c/rugs?t=17602`): up to 69 items in the site's own order, each with its product id, item id, name, link, price as shown, rating, review count and image, with the category name, the site's order and the page count the site states | 1 |
| `POST /api/v1/overstock/product` | One Overstock item by link: name, brand, SKU, price, reference price (e.g. MSRP) with the saving and percent as printed, sale flag, availability, rating and review count, every option with its own price, reference price, status and units available, the specifications, the category path and the images | 1 |

## Workflow

1. **Find a category.** Take a category link from the site's menus (`https://www.overstock.com/c/<name>?t=<number>`) or from `categories[].url` on a product you already read.
2. **List it.** `/category` with `url` (the full link) or `path` (e.g. `/c/rugs?t=17602`). It returns page 1 only; there is no page or sort option.
3. **Read an item.** `/product` with `url` set to an item's `url` from the category (`/<department>/<name>/<number>/product.html`). Category rows carry no reference price, options or specifications; `/product` has them.
4. **Answer.** Quote prices and reference prices "as shown on Overstock" in USD, with the `fetched_at` time.

## Parameters

### Category (`/category`)

| Parameter | Description |
|---|---|
| `url` | An Overstock category link (`/c/<name>?t=<number>`), as the site's menus and a product's `categories[].url` give it, e.g. `https://www.overstock.com/c/rugs?t=17602`. Send `url` or `path`, not both |
| `path` | The category link's path with its `t` number, e.g. `/c/lighting?t=31087` |
| `page` | `1` only (the default and the one value accepted): page 1 of the category, up to 69 items |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | Required. An Overstock product link as `items[].url` gives it, e.g. `https://www.overstock.com/Home-Garden/Alexander-Home-Charlotte-Modern-Ombre-Area-Rug/33416090/product.html` |

## Examples

Captured on 2026-12-13 on overstock.com (USD). Some rows and some fields are left out.

### Category

`/category` with `{"url": "https://www.overstock.com/c/rugs?t=17602"}`: `category` "Rugs", `page` 1, `per_page` 69, `pages` 84, `sort` "Best Selling", `count` 69. One row:

```json
{
  "product_id": "40503288",
  "item_id": "43959497",
  "name": "SAFAVIEH, Handmade Marietje Blossom French Country Wool Area Rug",
  "url": "https://www.overstock.com/Home-Garden/SAFAVIEH-Handmade-Marietje-Blossom-French-Country-Wool-Area-Rug/40503288/product.html",
  "price": 33.11,
  "rating": 4.73,
  "review_count": 3206
}
```

On the same page, the Nourison Sandy Indoor / Outdoor Solid Area Rug read `price` 21.33 with a 4.39 rating over 49 reviews.

Report it as "The first page of Overstock's Rugs category holds 69 items in Best Selling order; the site states 84 pages. The SAFAVIEH Handmade Marietje Blossom French Country Wool Area Rug shows 33.11 USD, rated 4.73 over 3,206 reviews. Prices as shown on Overstock".

### Product

`/product` with `{"url": "https://www.overstock.com/Home-Garden/Alexander-Home-Charlotte-Modern-Ombre-Area-Rug/33416090/product.html"}` (`image`, `images` and `notes` left out, variations cut to two, specifications to four):

```json
{
  "store": "Overstock",
  "country": "us",
  "currency": "USD",
  "site": "overstock.com",
  "product_id": "33416090",
  "name": "Alexander Home Charlotte Modern Ombre Area Rug",
  "brand": "Alexander Home",
  "sku": "37854616",
  "price": 49.71,
  "reference_price": {"price": 99, "type": "MSRP", "savings": 49.29, "savings_percent": 49},
  "on_sale": true,
  "availability": "InStock",
  "in_stock": true,
  "rating": 4.48,
  "review_count": 267,
  "variations": [
    {"variation_id": "62469308", "sku": "37854616-000-000", "option": "5' 3\" x 7' 6\" - Runner/Rectangle", "price": 113.36,
     "reference_price": {"price": 199, "type": "MSRP", "savings": 85.64, "savings_percent": 43},
     "on_sale": true, "status": "SELLABLE", "units_available": 109, "low_stock_warning": false},
    {"variation_id": "62469310", "sku": "37854616-000-002", "option": "2'-8\" x 4' - Runner/Rectangle", "price": 49.71,
     "reference_price": {"price": 99, "type": "MSRP", "savings": 49.29, "savings_percent": 49},
     "on_sale": true, "status": "SELLABLE", "units_available": 55, "low_stock_warning": false}
  ],
  "specifications": [
    {"name": "Material", "values": ["Polyester", "Polypropylene"]},
    {"name": "Color", "values": ["Blue", "Cream", "Grey"]},
    {"name": "Weave Type", "values": ["Machine-Made"]},
    {"name": "Country of Origin", "values": ["Turkey"]}
  ],
  "categories": [
    {"name": "Rugs", "url": "https://www.overstock.com/c/rugs?t=17602"},
    {"name": "Area Rugs", "url": "https://www.overstock.com/c/rugs/area-rugs?t=17603"}
  ]
}
```

Report it as "The Alexander Home Charlotte Modern Ombre Area Rug shows 49.71 USD on overstock.com, next to a reference price of 99 USD (MSRP) as shown on Overstock; in stock, rated 4.48 over 267 reviews. It comes in 10 sizes from 49.71 to 807.70 USD; the 5' 3\" x 7' 6\" size shows 113.36 USD with 109 units available. Machine-made polyester and polypropylene, made in Turkey. As shown on Overstock".

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def overstock(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/overstock/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Page 1 of a category by link (1 credit; usually 3 to 12 s, allow 60 s)
c = overstock("category", {"url": "https://www.overstock.com/c/rugs?t=17602"})
print(c["category"], c["sort"], c["pages"], c["count"])
for i in c["items"][:5]:
    print(i["name"], i["price"], i["rating"], i["review_count"])

# 2. The same by path (1 credit)
lights = overstock("category", {"path": "/c/lighting?t=31087"})
print(lights["category"], [(i["name"], i["price"]) for i in lights["items"][:3]])

# 3. One item by link (1 credit)
p = overstock("product", {"url": "https://www.overstock.com/Home-Garden/Alexander-Home-Charlotte-Modern-Ombre-Area-Rug/33416090/product.html"})
print(p["name"], p["brand"], p["price"], p["reference_price"], p["availability"], p["rating"], p["review_count"])
print([(v["option"], v["price"], v["status"], v["units_available"]) for v in p["variations"]])
print([(s["name"], s["values"]) for s in p["specifications"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Overstock"), `country` ("us"), `currency` ("USD"), `site` ("overstock.com") and `notes` that restate the limits.

- **category** - `store`, `country`, `currency`, `site`, `category`, `url`, `page`, `per_page`, `pages`, `sort`, `count`, `items` [{`product_id`, `item_id`, `name`, `url`, `price`, `rating`, `review_count`, `image`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `product_id`, `name`, `url`, `brand`, `sku`, `price`, `reference_price` {`price`, `type`, `savings`, `savings_percent`}, `on_sale`, `availability`, `in_stock`, `rating`, `review_count`, `variations` [{`variation_id`, `sku`, `option`, `price`, `reference_price`, `on_sale`, `status`, `units_available`, `low_stock_warning`}], `specifications` [{`name`, `values`}], `categories` [{`name`, `url`}], `image`, `images`, `notes`.

Prices are numbers in USD. On `/category`, `rating` and `review_count` are the listing's own figures (null where the tile shows none), and `url` is null where the tile carries no link. On `/product`, `price` is the price the page shows for the item (the lowest-priced option); `reference_price` is null where the page prints none; `on_sale` is the page's own sale flag. `availability` is the status the page gives (`InStock`, `OutOfStock` ...). `rating` and `review_count` are the page's own figures (null and 0 on an item without reviews). Each entry of `variations` is one option (size, colour, set) with its own price, reference price, `status` as the site gives it (e.g. `SELLABLE`), `units_available` as the site's own data gives it and the site's `low_stock_warning` flag. `specifications` lists each attribute with every value the page gives. `items[].url` goes to `/product`; `categories[].url` goes to `/category`.

## Guardrails

- Name the site "Overstock" (overstock.com) and give every price in USD. Never call this an official Overstock API, and never suggest that Overstock is involved: Scavio is not affiliated with, endorsed by or sponsored by Overstock.
- Prices: quote `price` and `reference_price` (with its `type`, `savings` and `savings_percent`) "as shown on Overstock" at the `fetched_at` time. The reference price and saving are Overstock's figures, not a claim of yours or of Scavio's. Never compute a saving, a percentage or a difference yourself, and never fill a reference price the page did not print.
- Stock: quote `availability`, `in_stock`, `status` and `units_available` as the site gives them.
- Use: keep every use descriptive - answering the user's own question about an item or a category at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to wait for a price or a status to change, and do not walk whole categories to copy the catalogue. Scavio does not store Overstock data: each call fetches the public page at the moment the request asks for it, with no response cache. Overstock's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name; do not republish listings or specifications at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, reference prices, savings, ratings, page counts, options, units or specifications. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Overstock is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Overstock is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an unknown item (`Overstock has no item ... now.`), an unknown category (`Overstock has no category at ... now.`) or a link without an item list (`Overstock lists no items at ...`). Take links from a previous answer or the site's menus rather than guessing them.
- `400` means a missing or invalid parameter, and it is not charged: on `/category`, none or both of `url` and `path`, a link that is not an Overstock category link with its `t` number, or a `page` other than 1; on `/product`, no `url` or a link that is not an Overstock product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=overstock-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; every Overstock call allows 60 s
const { data: rugs } = await scavio.overstock.category({ url: "https://www.overstock.com/c/rugs?t=17602" });
const { data: lighting } = await scavio.overstock.category({ path: "/c/lighting?t=31087" });
const { data: item } = await scavio.overstock.product({ url: "https://www.overstock.com/Home-Garden/Alexander-Home-Charlotte-Modern-Ombre-Area-Rug/33416090/product.html" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.overstock.category(...)` and `client.overstock.product(...)`, with `url` as the first positional value and `path` as a keyword argument: `client.overstock.category("https://www.overstock.com/c/rugs?t=17602")`, `client.overstock.category(path="/c/lighting?t=31087")` and `client.overstock.product("https://www.overstock.com/Home-Garden/Alexander-Home-Charlotte-Modern-Ombre-Area-Rug/33416090/product.html")`. Both SDKs allow 60 s on every Overstock call.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `get_overstock_category` and `get_overstock_product`. Overstock is opt-in: add `overstock` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,overstock"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/overstock-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=overstock-api), [product](https://scavio.dev/docs/overstock-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=overstock-api). Platform page: [scavio.dev/overstock-api](https://scavio.dev/overstock-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=overstock-api).
