---
name: asics-running-shoes-api
description: ASICS running shoes API for ASICS' own online stores in the UK and five EU countries (asics.com; gb in GBP in English, and Germany, France, Italy, Spain and the Netherlands in EUR, each in its own language). The US storefront is not available, and an agent must not present a UK or EU price as the US price. What a GEL-KAYANO, GEL-NIMBUS, NOVABLAST or any ASICS running, tennis, trail or SportStyle shoe, top or cap costs on the brand's own store today, as shown by ASICS, and which sizes are in stock - every size with its EAN and the site's in-stock flag, the site's online stock of the color over all its sizes, the other colors with their ids, surface, cushioning, support, heel drop, weight and features (on 2026-12-07 the men's GEL-KAYANO 33 in Black/Black, product 1011C167-001, read 170 GBP in the UK with 17 of 18 sizes in stock and 3,107 units online over all sizes, and 190 EUR in Germany); keyword search and category lists, 24 items per page, one per color, with the site's total, by popularity, newest or price, and the site's filter values with counts (to read, not to filter by); the categories of the shop menu (150 in the UK). Members-only and app-only products are flagged and have no price. 4 endpoints, 2 credits each; usually 2 to 20 s, allow 120 s. Ratings and reviews, filtering, search suggestions, the outlet, units per size, stores, store stock, other countries, price history and checkout are not offered.
version: 1.0.0
tags: asics, asics-api, asics-com, asics-shoes, asics-running-shoes, asics-running-shoes-api, asics-trainers, asics-sneakers, asics-product-data, asics-prices, asics-price, asics-uk, asics-europe, asics-germany, asics-france, asics-italy, asics-spain, asics-netherlands, asics-gel-kayano, asics-gel-kayano-14, asics-gel-nimbus, asics-novablast, asics-superblast, asics-metaspeed, asics-gel-cumulus, asics-gt-2000, asics-gel-1130, asics-gel-nyc, asics-sportstyle, asics-tennis-shoes, asics-trail-running-shoes, asics-volleyball-shoes, asics-padel-shoes, asics-kids-shoes, asics-mens-running-shoes, asics-womens-running-shoes, asics-clothing, asics-sizes, asics-in-stock, asics-stock, asics-ean, gel-kayano, gel-nimbus, novablast, running-shoes, running-shoe-prices, trainers, sneakers, sportswear, ean-lookup, heel-drop, size-availability, online-stock, product-search, product-data, ecommerce, uk-retail, eu-retail, gbp, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/asics-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api

---

# ASICS Running Shoes API (asics.com, UK and EU) - GEL-KAYANO, GEL-NIMBUS, NOVABLAST Prices, Sizes in Stock, EAN

Read ASICS' own online stores in the UK and five EU countries (asics.com): keyword search, category lists, the categories in the shop menu, and one product with every size and its in-stock flag. All 4 endpoints return structured JSON and cost 2 credits each.

**UK and EU only. The US storefront is not available**: `country` `us` or a link to the US storefront is an uncharged `400`. Never present a UK or EU price as the US price, and never convert one into dollars. If the user asks for a US price, or does not say where they shop, say that these are UK or EU prices and that this skill has no US price.

`country` picks the storefront. Each is that storefront's own products, prices and text:

| `country` | Storefront | Currency | Language |
|---|---|---|---|
| `gb` (default) | United Kingdom | GBP | English |
| `de` | Germany | EUR | German |
| `fr` | France | EUR | French |
| `it` | Italy | EUR | Italian |
| `es` | Spain | EUR | Spanish |
| `nl` | Netherlands | EUR | Dutch |

No other country is offered. Scavio is not affiliated with or endorsed by ASICS; this skill reads the public pages of the stores on request.

**The job this skill is for: what an ASICS shoe or piece of sportswear costs on the brand's own UK or EU store today, and which sizes are in stock online, as shown by ASICS.** Search and category rows carry `product_id`, `name`, `type`, `price`, `color`, `in_stock` and the style's other `colors`. `/product` adds every size with its EAN and in-stock flag, `online_units`, specs and features.

Eight limits shape every answer, so say them plainly:
- **2 credits per call.** Every endpoint in every country is 2 credits. `credits_used` in the response is the truth. A not-found (`404`) and an empty list are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 2 to 20 s. Allow a client timeout of 120 s on every call.
- **Each color is its own item.** A `product_id` is a style and a color (`1011C167-001`), and two colors of one style are two rows.
- **`online_units` covers the whole color.** It is the site's online stock of that color over all its sizes, `null` when the page gives no clear figure. There is no unit count per size: a size has an in-stock flag only. The EU storefronts share one stock, so never add their figures together.
- **Sizes follow the storefront.** Shoes are in UK sizes on `gb` and in EU sizes elsewhere. `size_label` names the scale. Match a size across storefronts by its `ean`, not by its number, and do not convert to US sizes.
- **Filtering is not available.** `facets` shows the site's filter values with counts for the whole list, but a list cannot be narrowed by them. Use a closer keyword or a narrower category.
- **Members-only and app-only products have no price here.** They are flagged (`members_only`, and `app_only` on product) and every price is `null`.
- **Ratings and reviews are not available.** Never state a rating or a review count for an ASICS product from this skill.

Not available: the US storefront and every other country, ratings and reviews, filtering, search suggestions, the outlet, units per size, stores, store stock, price history, member prices, orders, carts and checkout.

Why not the official API: we know of no public ASICS product API. This skill reads the public pages of the stores on request instead, with no account.

See also: `on-running-shoes-api`, `adidas-api` and `nike-api` for other brands' own stores. Compare prices only within one country and currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search ASICS in the UK or an offered EU country by keyword (gel-kayano, novablast, tennis shoes), with prices
- Read an ASICS category (men's running shoes, women's trail running, SportStyle) by popularity, newest or price
- Read one ASICS product: its price, which sizes are in stock online, the EAN of a size, the other colors, heel drop, weight and features
- List the categories in the shop menu of one storefront
- Read the same ASICS product on another offered storefront, in that country's currency

Do not use it for ASICS prices or stock in the US or any country not in the table above.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An ASICS call costs 2 credits, so 50 credits cover up to 25 calls.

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
| `POST /api/v1/asics/search` | The storefront's results for a keyword: 24 per page, one per color, with price, in-stock flag, the style's other colors, the site's total and its filter values with counts | 2 |
| `POST /api/v1/asics/category` | One category by its link: the same rows, total, sorts and filter values | 2 |
| `POST /api/v1/asics/categories` | The product categories in the storefront's menu, each with the link to send to category | 2 |
| `POST /api/v1/asics/product` | One product in one color: price, every size with its EAN and in-stock flag, the online units of the color over all sizes, the other colors, specs, features, images | 2 |

## Workflow

1. **Settle the country.** Pick `gb`, `de`, `fr`, `it`, `es` or `nl` from where the user shops. If that is the US or anywhere else, say it is not available instead of using `gb` as a stand-in.
2. **Find the item.** `/search` with a `query` in the storefront's language. Or `/categories`, then `/category` with one of its `url` values. Category links belong to one storefront.
3. **Sort and page.** Send `sort`, and raise `page` while `has_more` is true. A price sort can put caps and tops that match the keyword before the shoes, so read `type`.
4. **Read one color.** `/product` with a `product_id` and the `country`. Take the size's `in_stock` and `ean`, and quote `price_text`.
5. **Another storefront.** Send the same `product_id` with another `country`. Not every product is sold on every storefront.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords in the storefront's language, up to 100 characters, e.g. `gel-kayano` |
| `url` | category (required) | A category link of an offered storefront: `categories[].url` of categories or product. Its storefront picks the country |
| `sort` | search, category | `most_popular` (default, the site's own order), `newest`, `price_asc` or `price_desc` |
| `page` | search, category | Page number, 1-100 (default 1); 24 items per page |
| `product_id` | product (send `product_id` or `url`, not both) | A style and color, e.g. `1011C167-001`: `items[].product_id` of search or category, or `colors[].product_id` |
| `url` | product | Or a product link of an offered storefront, such as `items[].url`; its storefront picks the country |
| `country` | search, categories, product | `gb` (default), `de`, `fr`, `it`, `es` or `nl`. `uk` is accepted for `gb` |
| `country` | category, or product with a `url` | Not needed. When sent, it must be the link's storefront |

Send ids as strings and `page` as a number.

## Examples

All captured on 2026-12-07, on the UK storefront unless stated.

### Search

`/search` with `{"query": "gel-kayano", "sort": "price_asc"}`: `total` 80, `total_pages` 4, `count` 24, `has_more` true. Three of the rows, abridged, as shown by ASICS:

```json
[
  {
    "product_id": "3013B331-001",
    "style": "3013B331",
    "name": "ASICS 5 PANEL CAP",
    "type": "Unisex Headwear",
    "price": 34,
    "price_text": "£34.00",
    "list_price": null,
    "members_only": false,
    "in_stock": true,
    "color": "Performance Black",
    "badges": []
  },
  {
    "product_id": "1202A056-113",
    "style": "1202A056",
    "name": "GEL-KAYANO 14",
    "type": "Women's SportStyle Shoes",
    "price": 165,
    "price_text": "£165.00",
    "list_price": null,
    "members_only": false,
    "in_stock": true,
    "color": "Cream/Pepper",
    "badges": []
  },
  {
    "product_id": "1203A388-003",
    "style": "1203A388",
    "name": "GEL-KAYANO 20",
    "type": "Unisex SportStyle Shoes",
    "price": null,
    "price_text": null,
    "list_price": null,
    "members_only": true,
    "in_stock": true,
    "color": "Black/Clay Grey",
    "badges": ["Member Access"]
  }
]
```

The cap is the first row because ASICS' own search matches more than the shoe. Report the last one as "GEL-KAYANO 20 in Black/Clay Grey: ASICS UK sells it to members only, so no price is available here".

For some keywords ASICS shows a category instead of search results. The answer is then that category's list, with `category_url` set. A keyword ASICS answers with another kind of page gives an empty list with that page's `url` and a note.

### Categories

`/categories` with `{"country": "gb"}`: `count` 150. Three entries, without their links: `{"name": "Running", "parents": ["Men", "Shoes"]}`, `{"name": "Trail Running", "parents": ["Women", "Shoes"]}`, `{"name": "GEL-KAYANO 14™", "parents": ["SportStyle", "By Style"]}`. Each also carries the `url` to send to `/category`. A few entries are pages without products: `/category` answers an empty list for them, charged as a normal call.

### Category

`/category` with the `url` of Men > Shoes > Running: `category_name` "Running", `sort` "most_popular", `total` 137, `total_pages` 6, `count` 24. Three of the rows, abridged, as shown by ASICS:

```json
[
  { "product_id": "1011C302-022", "name": "GEL-NIMBUS 29", "type": "Men's Running Shoes", "price": 170, "price_text": "£170.00", "list_price": null, "in_stock": true, "color": "Fresh Blackberry/Black" },
  { "product_id": "1011C302-400", "name": "GEL-NIMBUS 29", "type": "Men's Running Shoes", "price": 170, "price_text": "£170.00", "list_price": null, "in_stock": true, "color": "Amazonite/Blue Wave" },
  { "product_id": "1011C302-001", "name": "GEL-NIMBUS 29", "type": "Men's Running Shoes", "price": 170, "price_text": "£170.00", "list_price": null, "in_stock": true, "color": "Black/Black" }
]
```

`facets` held 10 groups, among them `{"name": "Width"}` with Standard, Wide and Extra Wide. They describe the whole list and cannot be sent back as a filter.

### Product

`/product` with `{"product_id": "1011C167-001", "country": "gb"}`. Abridged (3 of 18 sizes, 2 of 14 other colors), as shown by ASICS:

```json
{
  "country": "gb",
  "currency": "GBP",
  "product_id": "1011C167-001",
  "style": "1011C167",
  "name": "GEL-KAYANO 33",
  "type": "Men's Running Shoes",
  "gender": "Men",
  "price": 170,
  "price_text": "£170.00",
  "list_price": null,
  "in_stock": true,
  "online_units": 3107,
  "color": "Black/Black",
  "size_label": "Size (UK)",
  "sizes": [
    { "size": "5", "width": "Standard", "ean": "4571633754289", "price": 170, "in_stock": true },
    { "size": "5.5", "width": "Standard", "ean": "4571633754166", "price": 170, "in_stock": true },
    { "size": "6", "width": "Standard", "ean": "4571633754265", "price": 170, "in_stock": true }
  ],
  "colors": [
    { "product_id": "1011C167-300", "color": "Soft Jade/Neon Lightning", "in_stock": true },
    { "product_id": "1011C167-100", "color": "White/Energy Aqua", "in_stock": true }
  ],
  "pre_order": false,
  "back_order": false,
  "members_only": false,
  "app_only": false,
  "specs": { "surface": "Road", "cushioning": "Maximum", "support": "Neutral", "heel_drop": "8 mm", "weight": "298 g" }
}
```

UK size 15 was the one size of the 18 out of stock. Report it as "GEL-KAYANO 33 in Black/Black, £170.00 on the ASICS UK store, in stock online in every listed size but UK 15". The 3,107 units are the color's total, not a figure for any size.

The same shoe on the German storefront, `{"product_id": "1011C167-001", "country": "de"}`: `type` "Laufschuhe für Herren", `price` 190, `price_text` "190,00 €", `online_units` 5411, EU sizes 39 to 51.5. EAN 4571633754289 is UK size 5 on `gb` and EU size 39 on `de`.

A product the storefront does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def asics(endpoint, body):
    # UK and EU storefronts only. Usually 2 to 20 s
    r = requests.post(f"{BASE}/api/v1/asics/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Search the UK storefront (2 credits)
res = asics("search", {"query": "gel-kayano", "country": "gb", "sort": "price_asc"})["data"]
print(res["total"], res["total_pages"])
for i in res["items"]:
    print(i["product_id"], i["name"], i["type"], i["color"], "members only" if i["members_only"] else i["price_text"])

# 2. The menu, then men's running shoes (2 credits each)
menu = asics("categories", {"country": "gb"})["data"]["categories"]
running = next(c for c in menu if c["parents"] == ["Men", "Shoes"] and c["name"] == "Running")
page = asics("category", {"url": running["url"], "sort": "newest"})["data"]
print(page["category_name"], page["total"], [(i["name"], i["color"], i["price_text"]) for i in page["items"][:5]])

# 3. One product, size by size, in the UK and in Germany (2 credits each)
for country in ("gb", "de"):
    item = asics("product", {"product_id": "1011C167-001", "country": country})["data"]
    print(country, item["name"], item["color"], item["price_text"], "units over all sizes:", item["online_units"])
    print(item["size_label"], [(s["size"], s["ean"], s["in_stock"]) for s in item["sizes"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("ASICS"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search / category** - `query` (search), `category_name`, `category_url`, `url`, `sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items` [list row], `facets` [{`name`, `values` [{`value`, `count`}]}].
- **list row** - `product_id`, `style`, `name`, `type`, `url`, `price`, `price_text`, `list_price`, `list_price_text`, `members_only`, `in_stock`, `color`, `badges`, `image`, `colors` [{`product_id`, `color`, `in_stock`, `url`}].
- **categories** - `count`, `categories` [{`name`, `parents`, `url`}].
- **product** - `product_id`, `style`, `name`, `type`, `gender`, `url`, `price`, `price_text`, `list_price`, `list_price_text`, `in_stock`, `online_units`, `color`, `size_label`, `sizes` [{`size`, `width`, `ean`, `price`, `in_stock`}], `colors` [{`product_id`, `color`, `in_stock`, `url`}], `badges`, `pre_order`, `back_order`, `members_only`, `app_only`, `specs` {`surface`, `cushioning`, `support`, `heel_drop`, `weight`}, `features`, `categories` [{`name`, `url`}], `images`, `notes`.

Prices are numbers in the storefront's currency. `list_price` is the higher price the site shows next to a lower one, `null` when it shows none (it was `null` on every item captured). `colors` lists the style's other colors, without the one asked for. A size's `in_stock` is `null` when the product comes in more than one width, because the site's flag does not say which width it means. Names, types, specs and features are in the storefront's language.

## Guardrails

- Name the store with its country on first mention, e.g. "the ASICS UK store (asics.com)", and give every price in the answer's `currency`. Never call this an official ASICS API, and never suggest that ASICS is involved: Scavio is not affiliated with or endorsed by ASICS.
- US: never present a UK or EU price, size or stock figure as the US one, never convert a price into dollars, and never estimate a US price from it. Say that the US storefront is not available.
- Prices: every price is "as shown by ASICS" at the `fetched_at` time. State a reduction only when `list_price` is there, and quote both figures. A `null` price on a members-only or app-only product means not available here, never free or sold out.
- Stock: `in_stock` and `online_units` are the site's own, for its online store, at the `fetched_at` time, not a hold or a guarantee. Never split `online_units` over sizes, and never describe it as stock in a shop.
- Ratings: none are returned. Never state or guess one.
- Specs: `support`, `cushioning` and the rest are the site's own words. Quote them; do not give medical or injury advice from them.
- Use: keep every use descriptive - answering the user's own question about an item, its price or its sizes at the moment they ask. Scavio does not store ASICS data: each call fetches the public page at the moment the request asks for it, with no response cache. ASICS' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name, color and product id; do not link to ASICS pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, adds to a cart or buys anything.
- Never fabricate prices, product ids, sizes, EANs or unit counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: `country` `us`, a link to the US storefront, or any country outside the 6 listed; a missing `query` or one over 100 characters; a `sort` outside the 4 listed or a `page` outside 1-100; on category, no `url` or one that is not a category link of an offered storefront; on product, neither or both of `product_id` and `url`, or an id without its color; a link and a `country` that disagree.
- On the `400` for the US, do not retry with `gb` and pass the answer off as the US one. Tell the user the US storefront is not available, and offer the UK or EU storefronts by name.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product the storefront does not have, or a category link without a product list. Take ids and links from a previous answer on the same storefront rather than guessing them.
- An empty list is charged too: no match, a page past the last one, or a menu entry without products. `notes` says which.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait before trying again.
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
const { data: res } = await scavio.asics.search({ query: "gel-kayano", country: "gb", sort: "price_asc" });
const { data: menu } = await scavio.asics.categories({ country: "gb" });
const { data: cat } = await scavio.asics.category({ url: menu.categories[0].url, sort: "newest" });
const { data: item } = await scavio.asics.product({ product_id: "1011C167-001", country: "de" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.asics.search(...)`, `category`, `categories` and `product`, with the same parameter names as keyword arguments: `client.asics.search(query="gel-kayano", country="gb")`, `client.asics.product(product_id="1011C167-001", country="de")`. Allow 120 s on every call.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `search_asics`, `get_asics_category`, `get_asics_categories` and `get_asics_product`. ASICS is opt-in: add `asics` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.125.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,asics"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/asics-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api), [category](https://scavio.dev/docs/asics-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api), [categories](https://scavio.dev/docs/asics-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api), [product](https://scavio.dev/docs/asics-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api). Platform page: [scavio.dev/asics-api](https://scavio.dev/asics-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=asics-running-shoes-api).
