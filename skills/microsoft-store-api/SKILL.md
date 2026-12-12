---
name: microsoft-store-api
description: Microsoft Store API for the hardware side of the Microsoft Store (microsoft.com; Surface, Xbox consoles, controllers and accessories; 13 storefronts - the US, Canada in English or French, the UK, Ireland, Germany, France, Italy, Spain, the Netherlands, Australia, New Zealand and Japan, each in its own language and currency) - what a Surface, an Xbox console, a controller or an accessory costs today as shown by the Microsoft Store, the price asked now and the original price it shows struck through, the site's own badge, in-stock and pre-order flags, and for Surface and Xbox consoles every configuration (processor, color, memory, storage) with its own price, stock flag, pre-order release date and the site's stock code (on 2026-12-12 the US search "xbox controller" counted 37 items and the XBOX Wireless Controller, id 8xn59crbsqgz, read 49.06 USD beside 64.99 with the badge "Save up to $17.69"; the XBOX Series X, id 8wj714n3rbtl, listed 3 versions at 749.99 to 799.99 USD, all out of stock; the Surface Pro 13-inch (12th Edition) ran 1,160 to 2,545 GBP over 18 configurations in the UK and 1,265 to 2,849 EUR in Germany). Keyword search, about 90 items a page with the site's total, its filters with counts and four sorts; one product by id or link; what the store's search box suggests (products and search terms). 3 endpoints, 1 credit each; usually 2 to 10 s, allow 60 s. Hardware only - apps, games and subscriptions are not offered. No reviews (the store shows none), trade-in values, delivery dates, or sale and category pages.
version: 1.0.0
tags: microsoft-store, microsoft-store-api, microsoftstore, microsoft-com-store, microsoft-store-hardware, microsoft-store-prices, microsoft-store-search, microsoft-store-product-data, microsoft-store-suggestions, microsoft-hardware, surface, surface-api, surface-pro, surface-laptop, surface-prices, surface-configurations, surface-keyboard, xbox, xbox-api, xbox-series-x, xbox-series-s, xbox-console-prices, xbox-controller, xbox-elite-controller, xbox-accessories, certified-refurbished, microsoft-store-uk, microsoft-store-canada, microsoft-store-germany, microsoft-store-france, microsoft-store-japan, microsoft-store-australia, laptops, tablets, game-consoles, controllers, pc-accessories, electronics, pre-order, configurations, product-search, product-data, ecommerce, usd, cad, gbp, eur, aud, nzd, jpy, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/microsoftstore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api

---

# Microsoft Store API - Surface and Xbox Hardware Prices, Configurations, Stock

Read the hardware side of Microsoft's own online store (microsoft.com): Surface devices, Xbox consoles, controllers, accessories, Certified Refurbished devices and replacement parts. Keyword search, one product with every version the store sells, and what the store's search box suggests. All 3 endpoints return structured JSON and cost 1 credit each.

**Hardware only.** Apps, games and subscriptions are sold through the same store but are not offered here: search reads the store's Hardware and Accessories results, and a product id of an app, a game or a subscription answers a charged `404`.

**13 storefronts.** `country` picks the storefront, and with it the language and currency; `language` matters only in Canada:

| `country` | Storefront | `language` | Currency |
|---|---|---|---|
| `us` (default) | United States | `en` | USD |
| `ca` | Canada | `en` (default) or `fr` | CAD |
| `gb` | United Kingdom | `en` | GBP |
| `ie` | Ireland | `en` | EUR |
| `de` | Germany | `de` | EUR |
| `fr` | France | `fr` | EUR |
| `it` | Italy | `it` | EUR |
| `es` | Spain | `es` | EUR |
| `nl` | Netherlands | `nl` | EUR |
| `au` | Australia | `en` | AUD |
| `nz` | New Zealand | `en` | NZD |
| `jp` | Japan | `ja` | JPY |

No other Microsoft storefront is offered. Product names come in the storefront's language ("Manette sans fil XBOX" in France, "XBOX ワイヤレス コントローラー" in Japan).

**The job this skill is for: what a Surface, an Xbox console, a controller or an accessory costs today on the Microsoft Store, in which configurations, and whether the store shows it in stock or on pre-order.** Search rows carry `id`, `name`, `price`, `original_price`, `starting_from`, `in_stock`, `pre_order` and the site's `badge`. `/product` adds every version the store sells: for Surface and Xbox consoles each configuration (processor, color, memory, storage) with its own price, stock flag, pre-order flag and release date, and the site's stock code; for controllers and accessories each version on the buy box with its price and whether the store offers it for sale now.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 2 to 10 s; allow 60 s. Set a client timeout of 60 s on every call.
- **Prices as shown.** `price` is what the Microsoft Store asks now and `original_price` the price it shows struck through next to it (`null` when it shows only one), in the storefront's currency; `price_text` and `original_price_text` are the site's own text, including its tax wording where it shows one ("incl. VAT" in the UK, "inkl. MwSt." in Germany). `starting_from` true means the site shows the price as a starting price. Savings are never computed.
- **Badges are the site's own words.** `badge` is quoted as the store shows it ("Save up to $17.69", "Pre-order"). Scavio does not restate or check it.
- **Stock is the site's own flag.** `in_stock`, `availability_text` and `pre_order` are what the store shows for online orders at that moment. There are no unit counts and nothing about delivery dates or physical stores.
- **Pages can overlap.** The store's own pages can repeat a few items of the page before, so keep the first row of each `id` when reading several pages.

Not available: reviews (the Microsoft Store shows none on its product pages), trade-in values, delivery dates, the store's sale, category and refurbished listing pages (refurbished items come through search), apps, games and subscriptions, other Microsoft storefronts, price history and orders.

Why not the official API: Microsoft offers no public product API for the hardware sold on its online store. This skill reads the store's public pages on request instead, with no account.

See also: `best-buy-product-data` for Best Buy, `newegg-api` for Newegg, `micro-center-api` for Micro Center, `amazon-product-data` for Amazon, `currys-prices-api` for Currys in the UK, `mediamarkt-api` for MediaMarkt, and `jb-hi-fi-prices-api` for JB Hi-Fi in Australia and New Zealand. Compare prices only within one storefront and currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search the Microsoft Store for Surface devices, Xbox consoles, controllers or accessories by keyword, with prices, struck-through prices, badges and the site's filters
- Read one Microsoft Store product by link or id: every configuration or version with its price, stock flag, pre-order status and release date
- Compare Surface configurations (processor, memory, storage, color) and what each costs on the store
- Check whether the store shows an Xbox console, controller or Surface configuration in stock or on pre-order right now
- Compare what one item costs on several Microsoft storefronts (US, UK, Germany, Japan and others), each in its own currency
- See what the store's search box suggests for a few typed words

Do not use it for apps, games, subscriptions or Xbox Game Pass, and do not use it to place orders, reserve items, sign in or read reviews. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Microsoft Store call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 60 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/microsoftstore/search` | Hardware and accessories for the words typed: about 90 a page with the site's total, price and struck-through original price, starting-price flag, in-stock and pre-order flags and the site's badge, its filters with counts, its four sorts and related searches | 1 |
| `POST /api/v1/microsoftstore/product` | One hardware product by id or link: every version the store sells with its price, original price, badge and availability; for Surface and Xbox consoles also each configuration's choices, stock flag, pre-order flag with release date and the site's stock code | 1 |
| `POST /api/v1/microsoftstore/suggestions` | What the store's search box suggests for the words typed so far: up to 5 products with id, link and product type, and up to 5 search terms | 1 |

## Workflow

1. **Pick the storefront.** `country` from the table above (and `language` `en` or `fr` in Canada). Keep the same `country` and `language` for every call that follows from one answer.
2. **Find items.** `/search` with `query`. Send a `sort` and, from an answer's `facets`, a filter to narrow it. `/suggestions` helps when the user has only a partial name.
3. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same `query`, `country`, `language`, `sort` and `filters`. Keep the first row of each `id`.
4. **Read one product.** `/product` with a row's `id` and the same `country`, or its `url`. Quote each version's `price`, `original_price`, `in_stock`, `pre_order` and `release_date` as the store shows them.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into the store's search box, up to 100 characters, e.g. `xbox controller` (required) |
| `country` | `us` (default), `ca`, `gb`, `ie`, `de`, `fr`, `it`, `es`, `nl`, `au`, `nz` or `jp` |
| `language` | `en` (default) or `fr` in `ca`; every other storefront has one language |
| `sort` | `relevance` (the site's own order when no sort is sent), `newest`, `price_asc` or `price_desc` |
| `filters` | The site's own filters, one value per facet, as `{facet id: value}` from `facets[].id` and `facets[].options[].value` of an answer, e.g. `{"category": "Microsoft Surface"}` or `{"price": "100To"}`. Facet ids: `category`, `price`, `manufacturer`, `harddrivesizeingb`, `processor`, `features`, `producttype`, `color` |
| `page` | The page of results, 1-30 (default 1) |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | The store's 12-character product id: `items[].id` of search, the last part of a product link, e.g. `8xn59crbsqgz`. Send `id` or `url` |
| `url` | Or a product link, e.g. `https://www.microsoft.com/en-us/d/xbox-wireless-controller/8xn59crbsqgz`; the link's storefront is used |
| `country`, `language` | As on search. With a `url`, they must match the link's storefront when sent |

### Suggestions (`/suggestions`)

| Parameter | Description |
|---|---|
| `query` | The words typed so far, up to 100 characters, e.g. `surface key` (required) |
| `country`, `language` | As on search |

Send the query and ids as strings and `page` as a number.

## Examples

All captured on 2026-12-12 on the US storefront unless noted.

### Search

`/search` with `{"query": "xbox controller", "sort": "price_asc"}`: `total` 37, `count` 36, `has_more` false; three facets (`category`, `price`, `color`) and 8 `related_searches`. A row, as shown by the Microsoft Store:

```json
{
  "id": "8xn59crbsqgz",
  "sku_id": "QP6M",
  "name": "XBOX Wireless Controller",
  "url": "https://www.microsoft.com/en-us/d/xbox-wireless-controller/8xn59crbsqgz",
  "image": "https://cdn-dynmedia-1.microsoft.com/is/image/microsoftcorp/Xbox-Wireless-Controller_CP-0_8-Controllers_2000x2000-1",
  "price": 49.06,
  "original_price": 64.99,
  "price_text": "$49.06",
  "original_price_text": "$64.99",
  "starting_from": true,
  "in_stock": true,
  "pre_order": false,
  "badge": "Save up to $17.69"
}
```

Report it as "XBOX Wireless Controller, from 49.06 USD as shown by the Microsoft Store, beside 64.99 USD struck through, with the store's badge 'Save up to $17.69'; shown in stock". The same search listed the XBOX Series S (Certified Refurbished) at 399.99 USD beside 499.99, not in stock, and a Replacement Battery for XBOX Nano Controller at 17.99 USD with `pre_order` true and the badge "Pre-order".

A facet, abridged:

```json
{ "id": "price", "name": "Price", "options": [{ "value": "To25", "name": "<$25.00", "count": null }, { "value": "100To", "name": "$100.00+", "count": null }] }
```

`count` is the site's own count where it shows one; `category` options can carry `children` (sub-categories), sent the same way.

On other storefronts the same day, `{"query": "surface pro", "country": "gb"}` counted 164 items in GBP, `{"query": "surface pro", "country": "jp", "language": "ja"}` 155 in JPY and `{"query": "surface pro", "country": "ca", "language": "fr"}` 164 in CAD.

### Product

`/product` with `{"id": "8wj714n3rbtl"}`: `name` "XBOX Series X", `page` "configurator", options `storage` (1TB, 1TB - All-Digital, 2TB) and `color` (Carbon Black, Robot White, Galaxy Black), `sku_count` 3, `in_stock` false, `price_range` {`min` 749.99, `max` 799.99}. One version, as shown by the Microsoft Store:

```json
{
  "sku_id": "5L6N",
  "name": "XBOX Series X – 1TB, Disc Drive, Carbon Black",
  "options": { "storage": "1TB", "color": "Carbon Black" },
  "price": 799.99,
  "original_price": null,
  "price_text": "$799.99",
  "original_price_text": null,
  "starting_from": false,
  "badge": null,
  "in_stock": false,
  "availability_text": "Out of stock",
  "pre_order": false,
  "release_date": null,
  "pre_order_text": null,
  "inventory_sku": "EP2-63830",
  "image": "https://cdn-dynmedia-1.microsoft.com/is/image/microsoftcorp/b00-Xbox-Series-X-Carbon-Black-Console-Angled"
}
```

Report it as "XBOX Series X, 1TB disc drive in Carbon Black, 799.99 USD as shown by the Microsoft Store, shown as out of stock". `inventory_sku` is the site's own stock code for the version.

A controller has a buy box rather than a configurator: `{"id": "8xn59crbsqgz"}` returned `page` "buy_box" with 6 versions at 49.06 to 52.30 USD, each version named on the selector, e.g. `options` {`option`: "Carbon Black"}. The Surface Pro 13-inch (12th Edition), `{"id": "8mzbmmcjzpmr", "country": "gb"}`, listed 18 configurations at 1,160 to 2,545 GBP; with `"country": "jp", "language": "ja"` the same 18 ran 291,280 to 659,780 JPY.

### Suggestions

`/suggestions` with `{"query": "surface key"}`: `count` 10, five products and five terms. A product, and the terms:

```json
{
  "products": [
    {
      "id": "8mzbmmcjzqtz",
      "name": "Surface Pro 12-inch Keyboard with Slim Pen",
      "url": "https://www.microsoft.com/en-us/d/surface-pro-12-inch-keyboard-with-slim-pen/8mzbmmcjzqtz",
      "product_type": "Devices",
      "image": "https://cdn-dynmedia-1.microsoft.com/is/image/microsoftcorp/B02-Surface-Pro-12-inch-Keyboard-with-Slim-Pen-Slate-Top"
    }
  ],
  "terms": ["surface keyboard driver", "surface keyboard", "surface keyboard not detected", "surface keyboard firmware update", "surface keyboard driver download"]
}
```

`product_type` "Devices" is hardware: send its `id` to `/product`. Other product types are apps, games or subscriptions, which `/product` does not read. A term can go to `/search` as `query`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ms(endpoint, body):
    # Usually 2 to 10 s; allow 60 s
    url = f"{BASE}/api/v1/microsoftstore/{endpoint}"
    r = requests.post(url, headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. Xbox controllers, lowest price first (1 credit)
res = ms("search", {"query": "xbox controller", "sort": "price_asc"})["data"]
seen = set()
for i in res["items"]:
    if i["id"] in seen:
        continue
    seen.add(i["id"])
    print(i["id"], i["name"], i["price"], i["original_price"], i["in_stock"], i["badge"])

# 2. One product: every version with its price and stock flag (1 credit)
p = ms("product", {"id": "8wj714n3rbtl"})["data"]
for s in p["skus"]:
    print(s["name"], s["price"], s["in_stock"], s["availability_text"], s["pre_order"], s["release_date"])

# 3. The same Surface on the UK storefront (1 credit)
uk = ms("product", {"id": "8mzbmmcjzpmr", "country": "gb"})["data"]
print(uk["currency"], uk["sku_count"], uk["price_range"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Microsoft Store"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `query`, `sort`, `filters`, `unmatched_filters`, `page`, `total`, `count`, `has_more`, `items` [{`id`, `sku_id`, `name`, `url`, `image`, `price`, `original_price`, `price_text`, `original_price_text`, `starting_from`, `in_stock`, `pre_order`, `badge`}], `facets` [{`id`, `name`, `options` [{`value`, `name`, `count`, `children`}]}], `sorts`, `related_searches`, `notes`.
- **product** - `store`, `country`, `language`, `currency`, `requested`, `id`, `name`, `page` (`configurator` or `buy_box`), `category`, `url`, `brand`, `image`, `badge`, `options` [{`id`, `name`, `values` [{`value`, `name`}]}], `skus` [{`sku_id`, `name`, `options`, `price`, `original_price`, `price_text`, `original_price_text`, `starting_from`, `badge`, `in_stock`, `availability_text`, `pre_order`, `release_date`, `pre_order_text`, `inventory_sku`, `image`}], `sku_count`, `in_stock`, `price_range` {`min`, `max`}, `notes`.
- **suggestions** - `store`, `country`, `language`, `currency`, `query`, `count`, `products` [{`id`, `name`, `url`, `product_type`, `image`}], `terms`, `notes`.

Prices are numbers in the storefront's currency; `price_text` keeps the site's own format and tax wording (`$49.06`, `£49.99`, `1.265,00 € inkl. MwSt.` on a Surface in Germany). On a configurator page (Surface, Xbox consoles) `options` lists the choices and each sku names its choice per option; on a buy-box page (controllers, accessories) `options` carries the version's name on its selector, `in_stock` is whether the store offers it for sale now and `availability_text` is the site's own text. Product-level `in_stock` is true when any version is. `unmatched_filters` lists filter values the site did not apply; `notes` names them.

## Guardrails

- Name the store with its storefront on first mention, e.g. "the Microsoft Store (microsoft.com, US)" or "the Microsoft Store in Germany", and give every price in the answer's `currency`. Never call this an official Microsoft API: Scavio is not affiliated with or endorsed by Microsoft. Microsoft, Surface and Xbox are trademarks of Microsoft Corporation.
- Prices: every price is "as shown by the Microsoft Store" at the `fetched_at` time, with the site's own tax wording where `price_text` carries it. State a reduction only when `original_price` is there, and quote both figures. Never convert between currencies.
- Stock: quote `in_stock`, `availability_text`, `pre_order` and `release_date` as the store's own online flags at that moment. Never present them as store-shelf stock, never predict when an item will be back, and never restate a badge as Scavio's own claim.
- Use: keep every use descriptive - answering the user's own question about an item, its configurations or its price at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store Microsoft Store data: each call fetches the public page at the moment the request asks for it, with no response cache. Microsoft's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not link to Microsoft Store pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never adds to a cart, never reserves and never orders anything.
- Never fabricate prices, ids, configurations, stock flags or release dates. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: a product id the storefront does not have (`The Microsoft Store has no hardware product ... in this storefront`), including the id of an app, a game or a subscription, or a search the store shows no results page for. Take ids from a previous answer rather than guessing them.
- An empty answer is charged too: no hardware for a search, no more items past a page, no suggestions for the words typed. `notes` says so.
- `502` means the data could not be read right now. It is not charged. Try once more after a few seconds, then tell the user.
- `503` means the store is busy right now. It is not charged. Wait for `Retry-After` (5 seconds) and try once more.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, one over 100 characters or one without a letter or digit; a `country` outside the list or a `language` the storefront does not have; a `sort` outside the list; `filters` that are not an object, a facet id outside the list, several values for one facet or a facet given twice; a `page` outside 1-30. On product, no `id` or `url`, an id that is not the store's 12-character product id, a link that is not a Microsoft Store product link, a link on a storefront not offered, `country` or `language` naming another storefront than the link, or `id` and `url` naming different products.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.microsoftstore.search({ query: "xbox controller", sort: "price_asc" });
const { data: product } = await scavio.microsoftstore.product({ id: "8wj714n3rbtl" });
const { data: uk } = await scavio.microsoftstore.product({ id: "8mzbmmcjzpmr", country: "gb" });
const { data: hints } = await scavio.microsoftstore.suggestions({ query: "surface key" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.microsoftstore.search(...)`, `product` and `suggestions`, with the same parameter names as keyword arguments: `client.microsoftstore.search(query="surface pro", country="de")`, `client.microsoftstore.product(id="8xn59crbsqgz", country="ca", language="fr")`. Allow 60 s on every call.

## MCP

The Scavio MCP server exposes all 3 endpoints as tools: `search_microsoftstore`, `get_microsoftstore_product` and `get_microsoftstore_suggestions`. The Microsoft Store is opt-in: add `microsoftstore` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,microsoftstore"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/microsoftstore-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api), [product](https://scavio.dev/docs/microsoftstore-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api), [suggestions](https://scavio.dev/docs/microsoftstore-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api). Platform page: [scavio.dev/microsoftstore-api](https://scavio.dev/microsoftstore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=microsoft-store-api).
