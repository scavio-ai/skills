---
name: crocs-api
description: Crocs API for Crocs (crocs.com and 11 of its country storefronts - Canada in English or French, the UK, Germany, France, the Netherlands, Finland, the pan-European crocs.eu, Japan, South Korea, Australia and Singapore; 13 storefront-languages, each in its own currency) - what a Crocs clog, sandal, slipper or Jibbitz charm costs on the brand's own store today and how many units Crocs itself shows online for every color and size, as shown by Crocs - the price today and the site's own list price beside it, the top of the product's price span, the on-sale flag, badges, the site's own discount percentage on listings, every color with its hex code, and every color and size with its UPC, price, Crocs' own EXACT online units, orderable flag, back-in-stock alert flag and coming-soon date (on 2026-12-07 the Classic Clog, product 10001, read $30 in 9 of its 24 colors and $49.99 in 7, beside a list price of $49.99, as shown, with 315 color and size variants and 21,837 units online for Black in size M7W9; on crocs.de the Classic Cozzzy Slipper read 44.99 EUR in Black beside 49.99 EUR, with 71 units online in size 36-37); keyword search and US category pages, 24 items per page up to 42 pages, in 6 sorts (recommended, price low to high, price high to low, newest, best sellers, top rated) with the site's own filters and their counts (style, size, color, Jibbitz compatibility, Jibbitz theme) and a price range; the site's rating summary and rating count. 3 endpoints, 1 credit each. Category is US only; no store locator, no store stock, no review text, no search suggestions, no gender filter.
version: 1.0.0
tags: crocs, crocs-com, crocs-api, crocs-product-api, crocs-product-data, crocs-prices, crocs-sale, crocs-stock, crocs-stock-checker, crocs-size-stock, crocs-size-availability, crocs-inventory, crocs-clogs, crocs-classic-clog, crocs-jibbitz, jibbitz, crocs-sandals, crocs-slippers, crocs-canada, crocs-uk, crocs-germany, crocs-france, crocs-netherlands, crocs-finland, crocs-europe, crocs-japan, crocs-korea, crocs-australia, crocs-singapore, clogs, footwear, shoes, size-availability, product-search, product-data, upc, ecommerce, usd, cad, gbp, eur, jpy, krw, aud, sgd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/crocs-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api
---

# Crocs API - Clog Prices, Exact Online Stock by Size, 12 Storefronts

Read Crocs (crocs.com), the footwear brand's own store, and 11 of its country storefronts: keyword search, category pages and one product with every color and size and Crocs' own online units for each. All 3 endpoints return structured JSON and cost 1 credit each.

`country` picks the storefront: `us` (the default: crocs.com, USD), `ca` (crocs.ca, CAD; `language` `en` or `fr`), `gb` (crocs.co.uk, GBP), `de` (crocs.de, EUR), `fr` (crocs.fr, EUR), `nl` (crocs.nl, EUR), `fi` (crocs.fi, EUR), `eu` (crocs.eu, the pan-European storefront in English, EUR), `jp` (crocs.co.jp, JPY), `kr` (crocs.co.kr, KRW), `au` (crocs.com.au, AUD) or `sg` (crocs.com.sg, SGD). Search and product cover every storefront, 13 storefront-languages in all; category covers crocs.com only. Scavio is not affiliated with or endorsed by Crocs; this skill reads the public pages of the store on request.

**The job this skill is for: what a Crocs style costs on the brand's own store today, and how many units Crocs itself shows online for every color and size, as shown by Crocs.** Grid rows carry `product_id`, `name`, the site's own `sale_price_low` / `sale_price_high` and `regular_price` / `regular_price_low` / `regular_price_high` for the style's colors, its own `discount_percent`, `rating_percent`, `rating_count`, `badges`, `promo_text`, `colors` and `sizes`. `/product` adds `price`, `list_price`, `price_max`, `on_sale`, the star `rating`, every color with its hex code, and every color and size as `variants` with UPC, price, list price, the site's EXACT `online_units`, `orderable`, the back-in-stock alert flag and the coming-soon date.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint on every storefront is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Prices are as shown by Crocs**, in the storefront's own currency. On a product `price` is the price it sells at today, `list_price` the site's own list price beside it and `price_max` the top of the product's price span; each variant carries its own `price` and `list_price`. On a grid row the price fields are the site's own ranges for the style's colors, and `discount_percent` is the site's own percentage (null when it shows none). Scavio computes no saving.
- **Online units are Crocs' own exact figures.** `variants[].online_units` is the site's count of units available online for that color and size, as the page gives it, never derived and never totalled.
- **The European storefronts share one figure.** On crocs.co.uk, crocs.de, crocs.fr, crocs.nl, crocs.fi and crocs.eu the site gave the same online units for the same variant on every variant measured: say it is the same figure on those six storefronts, not six separate counts.
- **Jibbitz charms carry no unit count.** A charm is a simple product (`simple_product` true, no colors or sizes): the site gives no unit count for it, only `orderable`.
- **Listings stop at 42 pages.** The site lists the first 1,000 or so items of a listing (24 per page, `total_pages` at most 42) while `total` counts every match: narrow with `filters`, a price range or a sort to reach the rest.
- **Facet counts are the site's own and often approximate.** When `facet_counts_exact` is false the site marks its counts as approximate, so a filtered `total` can differ from the option's count. A sorted page with filters can also list fewer items than its own `total`: returned as the site gives it, with a note.

Language: facets, badges and size labels come in the storefront's own language; many product and color names on the European storefronts stay in English, as the site shows them (on crocs.de the Classic Cozzzy Slipper carries the badge "Neue Farben", its colors are named Black and Slate Grey, and its sizes are labeled 33-34, 36-37 and so on).

Not available: store locator, store stock, review text (the rating summary only), search suggestions, a gender filter, category pages outside crocs.com, Crocs' other country sites, crocs.co.kr in English, price history, orders, carts and checkout.

Why not the official API: Crocs offers no public developer API for product or stock data. This skill reads the public pages of the store on request instead, with no account.

See also: other brands' own stores `adidas-api`, `nike-api`; multi-brand shoe stores, where they carry the same Crocs style, `zappos-api`, `journeys-shoes-api`, `rack-room-shoes-api`. Compare only the same style, color and size, each with its date and currency.

## When to trigger

Use this skill when the user asks to:
- Search Crocs by keyword (clog, Classic Clog, slipper, Jibbitz) with prices as shown, the site's own discount percentage, ratings, colors and sizes
- Browse a Crocs category page (e.g. women/footwear, footwear/clogs, sale, jibbitz, jibbitz-deal) in one of the site's sorts with its own filters (style, size, color, Jibbitz compatibility, Jibbitz theme) and a price range
- Read one Crocs product: price and list price as shown, badges, rating summary, every color with its hex code, every size and every color and size with its UPC
- Check which sizes of a Crocs clog or sandal are in stock online, with the units Crocs shows per color and size
- Read the same Crocs style on the Canadian (English or French), UK, German, French, Dutch, Finnish, pan-European, Japanese, Korean, Australian or Singapore storefront, in its own currency

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Crocs call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/crocs/search` | Keyword search on any storefront: 24 items per page, the site's sorts and its own filters with counts, a price range, prices as shown | 1 |
| `POST /api/v1/crocs/category` | The items of one crocs.com category page by path or link, with the same pages, sorts and filters, plus its title and breadcrumbs | 1 |
| `POST /api/v1/crocs/product` | One product by id or link on any storefront: prices as shown, rating summary, every color and size, and every variant with UPC, price, exact online units and flags | 1 |

## Workflow

1. **Find the style.** `/search` with `query`, or `/category` with a `path` (e.g. `women/footwear`). Narrow with `filters` built from the answer's own `facets`, or with `price_min` / `price_max`. Each row's `product_id` is the product.
2. **Read one product.** `/product` with the `id` (e.g. `10001`). `colors` lists every color by `color_id`, `sizes` every size with the site's label, and `variants` every color and size with its online units.
3. **Narrow to one color or size.** `/product` with `color` (e.g. `{"id": "10001", "color": "001"}`), or an `id` in the form product-color-size (`10001-001-M7W9`, a `variants[].variant_id`) for `selected_variant`.
4. **Another storefront.** Send the same `query` or `id` with `country` (and `language` `fr` on `ca`). Product ids are shared across storefronts, but a product may not be sold on every one.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-100 characters, e.g. `clog` |
| `path` | category (send `path` or `url`) | A category's path as the site links it (`/c/<path>`): lowercase letters, digits, hyphens and underscores, up to 6 segments, e.g. `women/footwear`, `footwear/clogs`, `sale`, `jibbitz`, `jibbitz-deal` |
| `url` | category | Or a crocs.com category link (`https://www.crocs.com/c/<path>`). Its sort, page, filters and price range are kept unless you send your own |
| `id` | product (send `id` or `url`) | A product id (`10001`), a color of it (`10001-001`) or one size (`10001-001-M7W9`, `variants[].variant_id`); `items[].product_id` of search or category |
| `url` | product | Or a product link on an offered storefront (`https://www.crocs.com/p/<name>/<id>.html`); its `?cid=` color is kept |
| `color` | product | One color, `colors[].color_id` (e.g. `001`): `variants` then lists that color's sizes only |
| `sort` | search, category | `recommended` (default, the site's own order), `price_asc`, `price_desc`, `newest`, `best_sellers` or `top_rated` |
| `page` | search, category | Page number, 24 items per page, 1-42 (default 1) |
| `filters` | search, category | The site's own filters: `facets[].id` of an answer (`lifestyle`, `size`, `color`, `jibbitable`, `jibbitz`) -> one `facets[].options[].value` or a list of them, as returned, e.g. `{"lifestyle": "Platforms and Wedges"}`, `{"color": ["black", "white"]}`, `{"size": "W8"}`, `{"jibbitz": "Food & Drink"}`. Several values of one facet match any of them. Up to 20 values per facet |
| `price_min`, `price_max` | search, category | A price range in the storefront's currency, as numbers |
| `country` | every endpoint | `us` (default), `ca`, `gb`, `de`, `fr`, `nl`, `fi`, `eu`, `jp`, `kr`, `au` or `sg` on search and product; `us` only on category |
| `language` | search, product | Optional: the storefront's own language is the default. `ca` also takes `fr` (French); every other storefront takes its own language only |

Send ids, color ids and filter values as strings, and `page`, `price_min` and `price_max` as numbers.

## Examples

### Search

`/search` with `{"query": "clog"}`: `total` 393, `total_pages` 17, `count` 24, `has_more` true, 5 `facets`, `facet_counts_exact` false, `price_range` {`min` 1.97, `max` 100}. Two rows, abridged, as shown by Crocs:

```json
[
  {
    "product_id": "10001",
    "name": "Classic Clog",
    "brand": "Crocs",
    "currency": "USD",
    "sale_price_low": 30,
    "sale_price_high": 30,
    "regular_price": 49.99,
    "regular_price_low": 49.99,
    "regular_price_high": 49.99,
    "discount_percent": null,
    "rating_percent": 90,
    "rating_count": 28392,
    "badges": ["New Colors"],
    "promo_text": null,
    "color_count": 17,
    "colors": [{ "color_id": "001", "name": "Black" }, { "color_id": "100", "name": "White" }],
    "sizes": ["M2", "W4", "M3", "W5", "M4", "W6"]
  },
  { "product_id": "209366", "name": "Dylan Clog", "sale_price_low": 29.99, "regular_price": 54.99, "discount_percent": 45 }
]
```

Report the second as "$29.99, regular price $54.99, 45% as shown by Crocs". Where `sale_price_low` is null the row shows its regular price only. `rating_percent` is the listing's own rating summary as a percentage; the product's star `rating` comes from `/product`. One facet, abridged, as returned:

```json
{ "id": "lifestyle", "name": "Style", "options": [{ "value": "Clogs", "label": "Clogs", "count": 220 }, { "value": "Platforms and Wedges", "label": "Platforms and Wedges", "count": 3 }] }
```

Send it back as `{"query": "clog", "filters": {"lifestyle": "Platforms and Wedges"}}`. The other facets are `size` (e.g. `W8`), `color` (e.g. `black`), `jibbitable` (`true` or `false`: holds Jibbitz charms) and `jibbitz` (a charm theme, e.g. `Food & Drink`). When the site answers a keyword with one of its category pages, `redirected_to` and `category` say so and that page's items are returned in its own order (sort, page and filters sent with the keyword are not applied there).

On crocs.de, `{"query": "hausschuhe", "country": "de"}`: `currency` "EUR", `total` 25. The first row, abridged: `{"product_id": "209386", "name": "Classic Cozzzy Slipper", "sale_price_low": 44.99, "regular_price": 44.99, "badges": ["Neue Farben"]}`. Facet values come in German (`lifestyle` `Pantoletten`, `Plateauschuhe`) and sizes as EU sizes (`37`, `38`): send them back as returned.

### Category

`/category` with `{"path": "women/footwear", "filters": {"lifestyle": "Flip Flops"}}`: `title` "Style", `category_id` "women-footwear", `breadcrumbs` Women > Style as the site names them, `total` 7, `count` 7. Two rows, abridged, as shown by Crocs:

```json
[
  { "product_id": "202492", "name": "Kadee II Flip", "sale_price_low": 16.24, "sale_price_high": 16.24, "regular_price": 24.99, "discount_percent": 35, "rating_percent": 80, "rating_count": 3085 },
  { "product_id": "11033", "name": "Crocband™ Flip", "sale_price_low": 22.49, "sale_price_high": 22.49, "regular_price": 22.49, "discount_percent": null, "rating_percent": 90, "rating_count": 4456 }
]
```

The site's own Sale page: `{"path": "sale", "sort": "price_asc"}`. A path that is not one of the site's pages is a charged `404`. Category is crocs.com only: any other `country` is a refused `400`.

### Product

`/product` with `{"id": "10001"}`. Abridged, as shown by Crocs:

```json
{
  "requested": "10001",
  "product_id": "10001",
  "name": "Classic Clog",
  "brand": "Crocs",
  "currency": "USD",
  "price": 30,
  "list_price": 49.99,
  "price_max": 49.99,
  "on_sale": true,
  "rating": 4.5,
  "rating_count": 28392,
  "badges": ["New Colors"],
  "gender": "unisex",
  "silhouette": "Clog",
  "material_group": "Footwear",
  "jibbitz_compatible": true,
  "jibbitz_charm": false,
  "simple_product": false,
  "one_size": false,
  "orderable": true,
  "color_count": 24,
  "size_count": 16,
  "variant_count": 315,
  "colors": [{ "color_id": "001", "name": "Black", "hex": "#000000", "orderable": true, "size_count": 16 }],
  "sizes": [{ "size": "M7W9", "name": "M7W9", "orderable": true }],
  "variants": [
    { "variant_id": "10001-001-M7W9", "color_id": "001", "color_name": "Black", "size": "M7W9", "upc": "841158002443", "price": 49.99, "list_price": 49.99, "online_units": 21837, "orderable": true, "back_in_stock_alerts": false, "coming_soon": false, "coming_soon_date": null, "shown_in_search": true }
  ]
}
```

On 2026-12-07 the Classic Clog read $30 in 9 colors, $37.49 in 8 and $49.99 in 7, each beside a list price of $49.99, as shown; 162 of its 315 variants read 0 units online. Report a variant as "21,837 units online for Black, size M7W9, as shown by Crocs". One color only: `{"id": "10001", "color": "001"}` (or `{"id": "10001-001"}`); one size: `{"id": "10001-001-M7W9"}` fills `selected_variant`. An unknown product, color or size is a charged `404`.

On crocs.de, `{"id": "209386", "country": "de"}`: `currency` "EUR", `price` 44.99, `list_price` 49.99. `sizes` pairs the site's size code with its local label (`{"size": "M4W6", "name": "36-37"}`); `variants[].size` carries the code, so name a size by `sizes[].name`. Black in 36-37 read 71 units online and in 33-34 read 0 with `orderable` false.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def crocs(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/crocs/{endpoint}", headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. Search, then narrow by one style from the answer's own facets (1 credit each)
res = crocs("search", {"query": "clog"})["data"]
print(res["total"], [(f["id"], [o["value"] for o in f["options"][:3]]) for f in res["facets"]])
res = crocs("search", {"query": "clog", "filters": {"lifestyle": "Platforms and Wedges"}, "sort": "price_asc"})["data"]
print([(i["product_id"], i["name"], i["sale_price_low"], i["regular_price"]) for i in res["items"][:5]])

# 2. Online units for every size of one color (1 credit)
item = crocs("product", {"id": "10001", "color": "001"})["data"]
for v in item["variants"]:
    print(v["size"], v["price"], v["online_units"], v["orderable"])

# 3. The same product on crocs.ca in French, in CAD (1 credit)
ca = crocs("product", {"id": "10001", "country": "ca", "language": "fr"})["data"]
print(ca["currency"], ca["price"], ca["list_price"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Crocs"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `query`, `url`, `redirected_to`, `category`, `sort`, `page`, `page_size` (24), `total`, `total_pages`, `has_more`, `count`, `filters` [{`id`, `values`}], `price_min`, `price_max`, `items` [{`product_id`, `name`, `brand`, `url`, `image`, `currency`, `sale_price_low`, `sale_price_high`, `regular_price`, `regular_price_low`, `regular_price_high`, `discount_percent`, `rating_percent`, `rating_count`, `badges`, `promo_text`, `primary_category`, `color_count`, `colors` [{`color_id`, `name`, `url`, `image`}], `sizes`}], `facets` [{`id`, `name`, `options` [{`value`, `label`, `count`}]}], `facet_counts_exact`, `price_range` {`min`, `max`}, `sorts`.
- **category** - `path`, `url`, `title`, `category_id`, `breadcrumbs` [{`name`, `url`}], and the same grid fields as search (no `query`, `redirected_to`, `category`).
- **product** - `requested`, `product_id`, `name`, `brand`, `url`, `price`, `list_price`, `price_max`, `on_sale`, `rating`, `rating_count`, `badges`, `gender`, `silhouette`, `material_group`, `primary_category` {`id`, `url`}, `jibbitz_compatible`, `jibbitz_charm`, `simple_product`, `one_size`, `back_in_stock_alerts`, `min_order_quantity`, `orderable`, `color_count`, `size_count`, `variant_count`, `colors` [{`color_id`, `name`, `hex`, `orderable`, `size_count`, `image`}], `sizes` [{`size`, `name`, `orderable`}], `selected_color`, `selected_variant`, `images`, `variants` [{`variant_id`, `color_id`, `color_name`, `size`, `upc`, `price`, `list_price`, `online_units`, `orderable`, `back_in_stock_alerts`, `coming_soon`, `coming_soon_date`, `shown_in_search`}].

Prices are decimals in the storefront's currency. `price_range` is the price span of the matching items as the site states it, not a filter. `hex` is null where the site gives no color code.

## Guardrails

- Name the store "Crocs (crocs.com)" or its storefront (e.g. "Crocs Germany (crocs.de)") on first mention and give every price in the answer's `currency`. Never call this an official Crocs API, and never suggest that Crocs is involved: Scavio is not affiliated with or endorsed by Crocs.
- Prices: every price, list price, discount percentage, badge and flag is "as shown by Crocs" at the `fetched_at` time. Report a price and its list price side by side when asked; do not compute a difference or a percentage yourself (quote `discount_percent` when the site gives one), and do not describe an item as a bargain in your own words. Never convert between currencies.
- Online units: quote `online_units` as the site's figure for one color and size at the `fetched_at` time, not a hold or a guarantee. Never add units across sizes, colors, products or storefronts, and never derive demand or sell-through from them. On the six European storefronts say the figure is the same on each, as the site gives it.
- Jibbitz charms: a simple product has no unit count; say the site gives `orderable` only.
- Ratings: `rating`, `rating_count` and `rating_percent` are the site's own summary. Review text is not available; never describe what reviewers say.
- Use: keep every use descriptive - answering the user's own question about a style, its colors and sizes, or its units online at the moment they ask. Scavio does not store Crocs data: each call fetches the public page at the moment the request asks for it, with no response cache. Crocs' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, product id and color; do not link deep into Crocs pages, and do not republish product images or descriptions at length.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, ids, UPCs, units or ratings. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` not in the list, or a `language` the storefront does not offer (`fr` is for `ca` only); category with any `country` other than `us`; on search, a missing `query` or one over 100 characters; a `sort` not in the list; a `page` outside 1-42; `filters` that are not an object of facet ids (`lifestyle`, `size`, `color`, `jibbitable`, `jibbitz`) to text values, or more than 20 values of one facet; a negative `price_min` or `price_max`, or `price_min` above `price_max`; on category, neither or both of `path` and `url`, a path not in the site's form, or a link that is not a crocs.com category link; on product, neither or both of `id` and `url`, an id not in one of the site's forms, a link that is not a product link on an offered storefront or is on another storefront than `country`, or a `color` that is not a color id or differs from the color in `id`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, a color or size the product does not have, or a category path that is not one of the site's pages. Take ids, color ids and paths from a previous answer on the same storefront rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait and ask again.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.crocs.search({ query: "clog" });
const { data: de } = await scavio.crocs.search({ query: "hausschuhe", country: "de" });
const { data: cat } = await scavio.crocs.category({ path: "women/footwear", filters: { lifestyle: "Flip Flops" } });
const { data: item } = await scavio.crocs.product({ id: "10001" });
const { data: black } = await scavio.crocs.product({ id: "10001", color: "001" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.crocs.search(...)`, `category` and `product`, with the same parameter names as keyword arguments: `client.crocs.search(query="clog")`, `client.crocs.category(path="sale", sort="price_asc")`, `client.crocs.product(id="209386", country="de")`.

## MCP

The Scavio MCP server exposes all 3 endpoints as tools: `search_crocs`, `get_crocs_category` and `get_crocs_product`. Crocs is opt-in: add `crocs` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,crocs"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/crocs-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api), [category](https://scavio.dev/docs/crocs-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api), [product](https://scavio.dev/docs/crocs-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api). Platform page: [scavio.dev/crocs-api](https://scavio.dev/crocs-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=crocs-api).
