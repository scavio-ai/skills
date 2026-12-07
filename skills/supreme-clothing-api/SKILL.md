---
name: supreme-clothing-api
description: Supreme clothing API for the streetwear brand Supreme's own online stores (supreme.com, Supreme New York; jackets, shirts, sweaters, hooded sweatshirts, pants, hats, bags, accessories, shoes and skate items, in the US in USD, the EU in EUR as shown in Germany, the UK in GBP and Japan in JPY) - what Supreme lists at the moment, what it costs and which sizes are available, as shown by Supreme. There is no site search - start from the catalog, a snapshot of the store's whole current list or of one category, with an optional keyword filter over that list. Each color is its own item with price, style code, the store's new and sold-out flags and its sizes with availability; one product adds the description, images, and the price, SKU and barcode of every size (on 2026-12-07 the US store listed 189 items and the Japanese one 246; the Box Logo Hooded Sweatshirt in Black, style SW31, read $168 and sold out, and the Facemask Cordura Down Puffer Jacket in Purple read 73,700 JPY in Japan with all 5 sizes available); Supreme's own shops worldwide (19) by city with address, position, phone and hours. 3 endpoints, 1 credit each; usually 1 to 6 s, at times about 25 s, allow 120 s. While Supreme's online store is closed or shows a waiting page, the answer is an uncharged 503 that says to try again later. Site search, season previews, unit counts, stock in shops, reviews, price history, cart and checkout are not offered.
version: 1.0.0
tags: supreme, supreme-api, supreme-clothing, supreme-clothing-api, supreme-new-york, supreme-newyork, supreme-nyc, supreme-com, supreme-brand, supreme-streetwear, supreme-product-data, supreme-catalog, supreme-prices, supreme-price, supreme-price-list, supreme-box-logo, supreme-hoodie, supreme-hoodies, supreme-hooded-sweatshirt, supreme-sweatshirts, supreme-jacket, supreme-jackets, supreme-shirts, supreme-sweater, supreme-pants, supreme-jeans, supreme-hat, supreme-hats, supreme-beanie, supreme-bag, supreme-bags, supreme-backpack, supreme-accessories, supreme-shoes, supreme-skateboard, supreme-sizes, supreme-stores, supreme-shops, supreme-store-locations, supreme-usa, supreme-uk, supreme-eu, supreme-japan, streetwear, streetwear-brand, streetwear-prices, skatewear, hoodies, clothing, fashion, store-locator, product-data, ecommerce, usd, eur, gbp, jpy, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/supreme-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api

---

# Supreme Clothing API (supreme.com, Supreme New York) - Prices, Available Sizes, Shop Locations

Read the online stores of Supreme, the New York streetwear brand (supreme.com): what a store lists at the moment with prices and available sizes, one product in detail, and Supreme's own shops worldwide. All 3 endpoints return structured JSON and cost 1 credit each.

**There is no site search.** Start from `/catalog`. One call returns the store's whole current list, or one category of it, and `keyword` filters that one list.

`market` picks the online store. Each is that store's own items, prices and availability:

| `market` | Currency | Notes |
|---|---|---|
| `us` (default) | USD | |
| `eu` | EUR | Prices and availability as shown in Germany |
| `uk` | GBP | |
| `jp` | JPY | The store is set to Japanese; product names and most text are in English |

Scavio is not affiliated with or endorsed by Supreme; this skill reads the public pages of the stores on request.

**The job this skill is for: what Supreme lists on its own online store at the moment, what it costs and which sizes are available, as shown by Supreme, and where its shops are.** Catalog rows carry `name`, `color`, `style`, `price`, `is_new`, `sold_out` and `sizes`. `/product` adds the description, images, and each size's price, SKU and barcode.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint in every market is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty list are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 1 to 6 s, at times about 25 s. Allow a client timeout of 120 s on every call.
- **The online store can be closed.** When Supreme has closed it, or shows a waiting page, the answer is an uncharged `503` that says to try again later. Tell the user and stop: do not call again in a loop.
- **A snapshot.** An answer is the page at the `fetched_at` time. Items and sizes can sell out at any moment.
- **`keyword` is a filter, not a search.** Each of its words must start a word of the name, color, style code or category. "hooded" finds the Hooded Sweatshirts, "hoodie" does not. Past items that the store no longer lists cannot be found.
- **Each color is its own item** with its own `handle`. Colors of one design share `style`. The same item has another handle in each market.
- **Flags, not unit counts.** `available` and `sold_out` are the store's own flags. The site gives no quantities.
- **Shops have no product stock.** `/stores` gives address, phone and hours only.

Not available: site search, season previews, unit counts, product stock in shops, reviews, price history, other online stores than the four above, orders, carts and checkout.

Why not the official API: Supreme has no public product API. This skill reads the public pages of the stores on request instead, with no account.

See also: `stone-island-api` for Stone Island and `nike-api` for Nike, each on the brand's own store.

## When to trigger

"Supreme" here is the clothing brand. Do not use this skill for the Supreme Court, food, or any other use of the word.

Use this skill when the user asks to:
- See what Supreme lists on its online store now, whole or by category (jackets, sweatshirts, pants, hats, bags, accessories)
- See what a Supreme hooded sweatshirt, jacket, hat or bag costs on the brand's own store
- See which colors and sizes of a listed Supreme item are available at the moment
- Read one Supreme product: description, sizes, SKUs, barcodes
- Read the EU store in EUR, the UK store in GBP or the Japanese one in JPY
- Find a Supreme shop, with address, phone and hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Supreme call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/supreme/catalog` | Start here: what one online store lists at the moment, whole or by category, each color with its price, the store's new and sold-out flags, and its sizes with availability | 1 |
| `POST /api/v1/supreme/product` | One item by its handle or link: price, description, images, and every size with its availability, price, SKU and barcode | 1 |
| `POST /api/v1/supreme/stores` | Supreme's own shops worldwide, or those of one city, with address, position, phone and hours | 1 |

## Workflow

1. **Get the list.** `/catalog` with a `market`, plus a `category` or a `keyword` when the user names one. One call holds every match: there are no pages.
2. **Answer from the rows.** Price, color, `sold_out` and `sizes` are already there. Group rows by `style` to show the colors of one design.
3. **Read one product** only when the user wants the description, images, SKUs or barcodes: `/product` with the row's `handle` and the same `market`.
4. **Another market.** Call `/catalog` again with that `market` and match on `style` and `color`. Never send a handle to another market.
5. **Find a shop.** `/stores` with a `city`. It needs no product.

When the user gives a Supreme product link, start at step 3 with `url`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `market` | catalog, product | `us` (default), `eu`, `uk` or `jp`. Not needed with a product `url`: the link's store picks it. When sent, it must be the same |
| `category` | catalog | `all` (default), `new`, `sale`, `jackets`, `shirts`, `tops-sweaters`, `sweatshirts`, `pants`, `shorts`, `t-shirts`, `hats`, `bags`, `accessories`, `shoes` or `skate` |
| `keyword` | catalog | Filter over this one list, up to 100 characters, e.g. `box logo`. Use English words in every market |
| `limit` | catalog | The most items to return, 1-500 (default: every match) |
| `handle` | product | `items[].handle` of catalog, from the same market. Send `handle` or `url`, not both |
| `url` | product | A product link of the us, eu, uk or jp store: `items[].url` of catalog, or the link of the product page |
| `city` | stores | Part of the shop name or address, up to 60 characters, e.g. `Seoul`. Default: every shop |

Send `limit` as a number and everything else as strings.

## Examples

All captured on 2026-12-07.

### Catalog

`/catalog` with `{"category": "sweatshirts", "limit": 10}` (US store): `catalog_total` 189, `total` 19, `count` 10. Two rows, abridged, as shown by Supreme:

```json
[
  {
    "handle": "zwliej0szfmljotq",
    "name": "Overprint Fade Hooded Sweatshirt",
    "color": "Charcoal",
    "style": "SW76",
    "category": "sweatshirts",
    "price": 168,
    "was_price": null,
    "on_sale": false,
    "is_new": true,
    "sold_out": true,
    "sizes": [{ "size": "Small", "available": false }, { "size": "Medium", "available": false }]
  },
  {
    "handle": "szp0aexaujcgmwae",
    "name": "Box Logo Hooded Sweatshirt",
    "color": "Black",
    "style": "SW31",
    "category": "sweatshirts",
    "price": 168,
    "was_price": null,
    "on_sale": false,
    "is_new": true,
    "sold_out": true,
    "sizes": [{ "size": "Small", "available": false }, { "size": "Medium", "available": false }]
  }
]
```

Each row has 5 `sizes`, Small to XXLarge. Report the second as "Box Logo Hooded Sweatshirt in Black (style SW31), $168 as shown by Supreme, sold out on the US online store at that moment". `limit` cut the list: `total` 19 is the number of matches, `count` 10 the rows returned.

`categories` counts the whole list: accessories 34, pants 32, bags 30, hats 29, sweatshirts 19, tops-sweaters 15, jackets 14, shirts 8, skate 6, shoes 2. Shorts and t-shirts held nothing at that time, and neither did `sale` on the EU store: such a call answers an empty list.

The Overprint Jacquard Denim Trucker Jacket in Brown on the four stores that day: 368 USD, 368 EUR, 318 GBP and 68,200 JPY.

### Product

`/product` with `{"handle": "_woxrpfxobuojlkl", "market": "jp"}`. Abridged, as shown by Supreme:

```json
{
  "store": "Supreme",
  "market": "jp",
  "language": "ja",
  "currency": "JPY",
  "handle": "_woxrpfxobuojlkl",
  "name": "Facemask Cordura® Down Puffer Jacket",
  "color": "Purple",
  "style": "J64",
  "category": "jackets",
  "price": 73700,
  "was_price": null,
  "on_sale": false,
  "is_new": true,
  "sold_out": false,
  "sizes": [
    { "size": "Small", "available": true, "price": 73700, "was_price": null, "sku": "FW26J64-PUR-S", "barcode": "0199310213689" },
    { "size": "Medium", "available": true, "price": 73700, "was_price": null, "sku": "FW26J64-PUR-M", "barcode": "0199310213672" }
  ]
}
```

The full answer has 5 `sizes`, all available at that moment, the `description` and 5 `images`. The same jacket in Digi Camo was sold out: it is another item with its own handle and the same `style`.

### Stores

`/stores` with `{"city": "Seoul"}`: `total` 19, `count` 2. One shop:

```json
{
  "store_id": "seoul",
  "name": "Supreme Seoul - Dosan",
  "address": "648 Sinsa-dong, Gangnam-gu, Seoul 06027",
  "latitude": 37.524587,
  "longitude": 127.036365,
  "phone": "+82-02-2138-0948",
  "hours": ["Open 11 - 8 (MON-SUN)"]
}
```

The 19 shops: New York, Brooklyn, San Francisco, West Hollywood, Chicago, Miami, London, Paris, Milan, Berlin, Shibuya, Harajuku, Daikanyama, Osaka, Nagoya, Fukuoka, Shanghai and two in Seoul. The Tokyo shops are listed by district, so `Tokyo` finds none: send `Shibuya`, `Harajuku` or `Daikanyama`, or no `city` at all.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def supreme(endpoint, body):
    # Usually 1 to 6 s, at times about 25 s
    r = requests.post(f"{BASE}/api/v1/supreme/{endpoint}", headers=HEADERS, json=body, timeout=120)
    if r.status_code == 503:
        # Closed store, waiting page or busy: show the message and stop, no retry loop
        raise SystemExit(r.json()["error"])
    r.raise_for_status()
    return r.json()

# 1. There is no site search, so start from the catalog (1 credit)
page = supreme("catalog", {"market": "us", "category": "jackets"})["data"]
print(page["catalog_total"], page["total"], page["currency"])
for i in page["items"]:
    sizes = [s["size"] for s in i["sizes"] if s["available"]]
    print(i["style"], i["name"], i["color"], i["price"], "sold out" if i["sold_out"] else sizes)

# 2. One item from the list, in the same market (1 credit)
if page["items"]:
    item = supreme("product", {"handle": page["items"][0]["handle"], "market": "us"})["data"]
    print(item["name"], item["color"], item["price"], item["description"])
    for s in item["sizes"]:
        print(s["size"], s["available"], s["sku"], s["barcode"])

# 3. The shops in Seoul (1 credit)
for s in supreme("stores", {"city": "Seoul"})["data"]["stores"]:
    print(s["name"], s["address"], s["phone"], s["hours"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Supreme") and `notes` that restate the limits. Catalog and product also carry `market`, `language` and `currency`.

- **catalog** - `category`, `keyword`, `url`, `catalog_total`, `total`, `count`, `items` [{item fields, `image`, `sizes` [{`size`, `available`}]}], `categories` [{`category`, `count`}].
- **product** - item fields, `description`, `sizes` [{`size`, `available`, `price`, `was_price`, `sku`, `barcode`}], `images`.
- **stores** - `city`, `total`, `count`, `stores` [{`store_id`, `name`, `address`, `latitude`, `longitude`, `phone`, `hours`}].
- **item fields** - `handle`, `name`, `color`, `style`, `category`, `url`, `price`, `was_price`, `on_sale`, `is_new`, `sold_out`.

Prices are numbers in the store's currency. `catalog_total` is the store's own count of everything it lists; `total` is the number of items in the category that match the keyword. `was_price` is the store's own earlier price and is `null` when the store gives none, as in every capture so far. Size `OS` is one size.

## Guardrails

- Name the store "Supreme (supreme.com)" on first mention, with the market, and give every price in the answer's `currency`. Never call this an official Supreme API, and never suggest that Supreme is involved: Scavio is not affiliated with or endorsed by Supreme.
- Search: when the user asks to search for an item, say that the site has no search, then filter the catalog. An empty answer means that this store does not list a match at the moment, not that Supreme never made the item. Try a shorter keyword or the category before saying so.
- Prices: every price is "as shown by Supreme" at the `fetched_at` time. State a discount only when `was_price` is set. Never convert between currencies.
- Availability: say "available" or "sold out on the online store at that moment". Never state a unit count, never say that a shop has an item, and never predict when an item will be available. For a shop's stock, tell the user to call the shop.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its sizes or a shop at the moment they ask. One question needs one or two calls. Do not call on a schedule, and do not repeat a call to wait for an item, a size or the store to open. Scavio does not store Supreme data: each call fetches the public page at the moment the request asks for it, with no response cache. Supreme's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name, color and style code; do not link to Supreme pages, and do not republish images or product text at length.
- Authenticity: this skill cannot tell whether an item someone owns or is offered is genuine. A matching SKU or barcode proves nothing.
- Read-only: this skill never joins a waiting line, adds to a cart or buys anything.
- Never fabricate prices, handles, SKUs, barcodes, colors, sizes or shops. Only return what the API returned.

## Failure handling

- `503` with "Supreme's online store is not open to normal visits at the moment" means that Supreme has closed the online store or shows a waiting page. It is not charged. **Tell the user that the online store is closed or has a waiting page and that they can ask again later, then stop.** Do not retry in a loop, and do not try another market or endpoint to get around it. `Retry-After` is 900 seconds: the earliest time for a new call, and only when the user asks again.
- Any other `503` means requests are busy, and `502` means the page could not be read right now. Neither is charged. Try once more after `Retry-After` or a few seconds, then tell the user.
- `400` means a missing or invalid parameter, and it is not charged: a `market` other than the four, or one that does not match the link; an unknown `category`; a `keyword` over 100 characters; a `limit` outside 1-500; on product, no `handle` or `url`, both of them, or a link that is not a product link of the four stores; a `city` over 60 characters.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: the item is gone, or the handle belongs to another market. Take the handle from a fresh `/catalog` answer with the same `market`.
- An empty category, a keyword without a match and a city without a shop answer an empty list, charged as a normal call.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api).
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
const { data: list } = await scavio.supreme.catalog({ market: "us", category: "hats" });
const { data: item } = await scavio.supreme.product({ handle: list.items[0].handle, market: "us" });
const { data: shops } = await scavio.supreme.stores({ city: "Seoul" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.supreme.catalog(...)`, `product` and `stores`, with the same parameter names as keyword arguments: `client.supreme.catalog(market="jp", keyword="box logo")`, `client.supreme.product(handle=handle, market="jp")`, `client.supreme.stores(city="London")`. Allow 120 s on every call.

## MCP

The Scavio MCP server exposes all 3 endpoints as tools: `get_supreme_catalog`, `get_supreme_product` and `get_supreme_stores`. There is no search tool: start with `get_supreme_catalog`. Supreme is opt-in: add `supreme` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.125.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,supreme"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [catalog](https://scavio.dev/docs/supreme-catalog?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api), [product](https://scavio.dev/docs/supreme-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api), [stores](https://scavio.dev/docs/supreme-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api). Platform page: [scavio.dev/supreme-api](https://scavio.dev/supreme-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=supreme-clothing-api).
