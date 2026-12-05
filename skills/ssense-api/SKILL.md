---
name: ssense-api
description: SSENSE API for SSENSE (ssense.com, the luxury and designer fashion retailer; 36 storefront countries, each in the currency SSENSE shows for it) - what a designer piece costs on SSENSE in a given country, as shown by SSENSE to a visitor who is not signed in - the price, the regular price and the sale price with SSENSE's own price source (full price or markdown) and final-sale flag, and stock per size (on 2026-12-05 the VETEMENTS Black Zip Up 'Hoodie Definition' Hoodie, product 19660831, read USD 655 against a USD 1,310 regular price in the US, a markdown SSENSE shows as 50% off, with five sizes in stock and SSENSE's low-stock number on four; in Britain the same hoodie read GBP 600 against GBP 1,000; the men's sneakers category listed 1,945 products) with keyword search in a department (men, women, everything else), within one designer, one category or the sale, 120 a page, sorted by relevance, price, discount, trending or latest arrivals, filtered by SSENSE's own colours and sizes; one product with style code, per-size SKU, composition, country of origin and garment measurements; one designer's products; one category's products; the sale; every designer with SSENSE's product counts; the category tree with its counts. 7 endpoints, 1 credit each. No reviews (SSENSE has none), no search suggestions, no related products.
version: 1.0.0
tags: ssense, ssense-com, ssense-api, ssense-prices, ssense-sale, ssense-sale-prices, ssense-stock, ssense-designers, ssense-categories, ssense-products, luxury-fashion, designer-fashion, designer-clothing, luxury-retail, fashion-api, fashion-data, apparel, sneakers, bags, accessories, menswear, womenswear, sale-prices, markdown, final-sale, stock-by-size, size-availability, style-code, sku-lookup, garment-measurements, multi-country, multi-currency, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/ssense-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api
---

# SSENSE API - Designer Fashion Prices, Sale Prices and Stock by Size

Read SSENSE (ssense.com, the luxury and designer fashion retailer): keyword search in a department, one product in full, one designer's products, one category's products, the sale, every designer and the category tree, for any of SSENSE's 36 storefront countries. All 7 endpoints return structured JSON and cost 1 credit each.

**The job this skill is for: SSENSE prices, sale prices and stock per size, in the country you choose.** Every listing row and every product carries `price` (the price SSENSE shows now), `regular_price`, `sale_price` (set when SSENSE shows a price below the regular one), `price_source` (`full_price` or `markdown`) and `final_sale`, in the `currency` SSENSE shows for the country. `/product` adds stock per size (`variants[]`), the style code, a SKU per size, composition, country of origin and garment measurements.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by SSENSE.** Price, regular price, sale price, price source, final sale and `discount_percent` are SSENSE's own; Scavio computes no discount. A field is `null` where the page does not show it. Report them as "as shown by SSENSE", with the country, the currency and the `fetched_at` time.
- **The country sets the price.** `country` (default `us`) picks the storefront, and with it the currency, the price and the sale depth: the hoodie above read USD 1,310 to 655 in the US and GBP 1,000 to 600 in Britain on the same day. Every answer echoes `country`, `language`, `locale` and `currency`. Where a country has two languages (`ca` and `ch`: en or fr; `jp`: en or ja; `kr`: en or ko; `cn`: en or zh; France is fr only), `language` picks one and the text comes back in that language as SSENSE shows it, not translated. French storefronts use French category slugs (`sacs`).
- **Stock per size comes in one of two forms.** SSENSE serves two page builds at random. `stock_detail` says which one a product answer came from: `units` (exact units per size in `variants[].stock_units`) or `in_stock_low_stock` (`variants[].in_stock` per size plus SSENSE's low-stock number in `variants[].low_stock` when only a few are left).
- **Listing totals can be missing.** `total` is the product count SSENSE shows, `null` when the page shows only the number of pages (`total_pages` is then given). `price_source`, `final_sale` and `style_code` on a listing row can be `null` for the same reason.
- **Not available: reviews (SSENSE has none), search suggestions, related products, size guides, a price-range filter (SSENSE has none).** This API cannot buy, add to a bag, make a wishlist or manage an account.

SSENSE publishes no public API. This skill reads the public pages on request instead, with no account.

See also: `saks-fifth-avenue-api` and `nordstrom-product-data` for US department-store designer prices, `asos-api`, `zara-api` and `hm-api` for high-street fashion, `stockx-market-data-api` and `goat-sneaker-prices-api` for sneaker resale prices.

## When to trigger

Use this skill when the user asks to:
- Check what a designer item costs on SSENSE, with its regular price, sale price and final-sale flag, as shown by SSENSE
- Compare SSENSE's price and sale depth for one product across countries and currencies
- See which sizes of an SSENSE product are in stock, with exact units or SSENSE's low-stock number
- Search SSENSE by keywords in the men's, women's or everything-else department, within one designer, one category or the sale, sorted by price, discount, trending or latest arrivals
- Browse one designer's products on SSENSE, or only that designer's sale products
- Browse one SSENSE category (sneakers, bags, hoodies and zip-ups, ...) or the sale of a department
- List the designers SSENSE carries in a department with SSENSE's product counts, or its category tree with counts
- Look up an SSENSE product's style code, per-size SKU, composition, country of origin or garment measurements

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An SSENSE call costs 1 credit, so 50 credits cover 50 product or listing reads.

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
| `POST /api/v1/ssense/search` | Products for keywords in one department, optionally within a designer, a category or the sale, 120 a page, with sorts, colour and size filters and the listing's facets | 1 |
| `POST /api/v1/ssense/product` | One product by id or link: prices, price source, final sale, discount as shown, style code, stock per size with SKU, composition, description, country of origin, category, images, garment measurements | 1 |
| `POST /api/v1/ssense/designer` | One designer's products in a department, optionally on sale only, within a category or with keywords | 1 |
| `POST /api/v1/ssense/category` | One category's products (any level of the tree) in a department, optionally with keywords | 1 |
| `POST /api/v1/ssense/sale` | The sale of one department, optionally within a category or with keywords | 1 |
| `POST /api/v1/ssense/designers` | Every designer in SSENSE's designer filter for a department, sorted by name, with SSENSE's product counts | 1 |
| `POST /api/v1/ssense/categories` | SSENSE's category tree for a department, with the product count SSENSE shows for each node | 1 |

## Workflow

1. **Pick the market.** Send `country` (and `language` where the country has two) on every call; the default is the US storefront in US dollars.
2. **Find products.** `/search` with `query` and `gender` (`men`, `women` or `everything-else`). Each row carries `id` (the input of product), the brand, the prices and `in_stock`. To narrow, add `designer` (a slug from `/designers`), `category` (a slug from `/categories` for the same country and language) or `sale` true.
3. **Read one product.** `/product` with `id` (or an ssense.com product `url`; its storefront is used when `country` is not sent) for the price, sale fields and stock per size.
4. **Browse.** `/designer` with a designer slug, `/category` with a category slug, `/sale` for a department's sale. `color` and `size` take values from the listing's own `facets.colors[].key` and `facets.sizes[].key`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `gender` | every endpoint except product (required) | SSENSE's department: `men`, `women` or `everything-else` |
| `query` | search (required); designer, category, sale | Keywords as typed in the SSENSE search box, 1-200 characters, e.g. `hoodie` |
| `id` | product | An SSENSE product id (`items[].id`, digits, e.g. `19660831`) |
| `url` | product | An ssense.com product link, instead of `id` (send one of the two, not both) |
| `designer` | designer (required); search (filter) | A designer slug (`designers[].slug`, e.g. `acne-studios`, `rick-owens`). On designer, an ssense.com designer link is accepted too |
| `category` | category (required); search, designer, sale (filter) | A category slug for the same country and language (`categories[].slug` at any level, e.g. `sneakers`, `bags`, `hoodies-zipups`; French storefronts: French slugs such as `sacs`) |
| `sale` | search, designer | `true`: sale products only |
| `sort` | search, designer, category, sale | `relevance`, `price_asc`, `price_desc`, `discount_desc`, `discount_asc`, `popularity` (SSENSE's Trending) or `newest` (Latest arrivals). Omit for SSENSE's default order |
| `color` | search, designer, category, sale | A colour as the storefront lists it (`facets.colors[].key`, e.g. `black`; French storefronts: `noir`; English names are also taken on the French and Japanese storefronts) |
| `size` | search, designer, category, sale | A size as the listing's size filter shows it (`facets.sizes[].key`, e.g. `43`, `M`, `UNI`) |
| `page` | search, designer, category, sale | 1-500, 120 products a page |
| `country` | every endpoint | Storefront country (default `us`): us, ca, gb, au, fr, de, it, es, nl, at, ch, dk, se, no, ie, jp, kr, cn, hk, tw, sg, my, th, ph, vn, in, nz, ae, sa, bh, om, il, mx, ar, co, pr. It sets the currency and the prices |
| `language` | every endpoint | Where a country has two: `ca` and `ch` en or fr, `jp` en or ja, `kr` en or ko, `cn` en or zh (default en; France is fr only) |

A `color` or `size` SSENSE does not list for the listing is refused with a `400` that names the ones it does list, so a filter never comes back silently unapplied.

## Examples

### Search

`/search` with `{"query": "hoodie", "gender": "men", "sort": "price_desc"}`: US storefront, USD, `total` null with `total_pages` 11, 120 rows on page 1, `facets.sale_count` 1,004. First row, abridged, as shown by SSENSE:

```json
{
  "position": 1,
  "id": "19298911",
  "name": "Red Double Face Wool Half Zip Jacket",
  "brand": { "id": "80", "name": "TOM FORD", "slug": "tom-ford" },
  "style_code": "262076M202002",
  "price": 3390,
  "regular_price": 3390,
  "sale_price": null,
  "price_source": null,
  "final_sale": null,
  "currency": "USD",
  "in_stock": true,
  "category_ids": ["3", "203", "206"],
  "gender": "men"
}
```

### Product

`/product` with `{"id": "19660831"}`: VETEMENTS Black Zip Up 'Hoodie Definition' Hoodie, style code 262669M202006, category HOODIES & ZIPUPS, country of origin Portugal. Abridged, as shown by SSENSE on the US storefront:

```json
{
  "country": "us",
  "currency": "USD",
  "id": "19660831",
  "price": 655,
  "regular_price": 1310,
  "sale_price": 655,
  "price_source": "markdown",
  "final_sale": false,
  "discount_percent": 50,
  "in_stock": true,
  "stock_detail": "in_stock_low_stock",
  "composition": "Body: 100% cotton. Trim: 96% cotton, 4% elastane.",
  "variants": [
    { "sku": "262669M20200600", "gtin": null, "size": "XS", "in_stock": true, "stock_units": null, "low_stock": 3 },
    { "sku": "262669M20200602", "gtin": null, "size": "M", "in_stock": true, "stock_units": null, "low_stock": 1 },
    { "sku": "262669M20200604", "gtin": null, "size": "XL", "in_stock": true, "stock_units": null, "low_stock": null }
  ]
}
```

Each variant also carries `size_system` and `measurements` (garment measurements in cm and inches, e.g. chest, length, shoulder, sleeve length).

### Sale, designer, category, designers and categories

`/sale` with `{"gender": "women", "sort": "discount_desc"}`: `total` 15,878, 133 pages; first the Miaou Green Katia Long Sleeve T-Shirt at USD 29 against a USD 195 regular price, `price_source` markdown, `final_sale` true. `/category` with `{"category": "sneakers", "gender": "men"}`: `total` 1,945, 17 pages; first the Burberry Black Check & Mesh Discover Sneakers at USD 920, `price_source` full_price. `/designer` with `{"designer": "acne-studios", "gender": "women"}`: 5 pages, first the Black Leather Bomber Jacket at USD 3,000. `/designers` with `{"gender": "men"}`: 342 designers, e.g. Rick Owens with 976 products. `/categories` with `{"gender": "women"}`: 128 nodes under CLOTHING (13,973), ACCESSORIES (4,268), SHOES (4,249) and BAGS (2,676).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ssense(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/ssense/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Find products in the men's department, US storefront (1 credit)
item = ssense("search", {"query": "hoodie", "gender": "men"})["data"]["items"][0]

# 2. The same product on the British storefront, with stock per size (1 credit)
p = ssense("product", {"id": item["id"], "country": "gb"})["data"]
print(p["name"], p["currency"], p["price"], p["regular_price"], p["price_source"], p["final_sale"])
for v in p["variants"]:
    print(v["size"], v["in_stock"], v["stock_units"], v["low_stock"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country`, `language`, `locale`, `currency` and `notes`.

- **price fields** (listing rows and product) - `price`, `regular_price`, `sale_price`, `price_source` (`full_price` or `markdown`), `final_sale`, `currency`; `null` where the page does not show them.
- **search, designer, category, sale** - `gender`, the inputs echoed (`query`, `designer`, `category`, `sale`), `sort`, `filters` {`color`, `size`}, `page`, `page_size` (120), `total` (null when SSENSE shows only the number of pages), `total_pages`, `count`, `has_more`, `items[]` {`position`, `id`, `name`, `brand` {`id`, `name`, `slug`}, `style_code`, `url`, `image`, the price fields, `in_stock`, `category_ids`, `gender`}, `facets` {`sizes[]` {`key`, `count`}, `colors[]` {`key`, `count`}, `sale_count`}.
- **product** - `requested_id`, `id`, `name`, `brand` {`id`, `name`, `slug`}, `gender`, `style_code`, `url`, the price fields, `discount_percent` (as shown by SSENSE, else null), `in_stock`, `stock_detail` (`units` or `in_stock_low_stock`), `color`, `composition`, `description` (plain text, up to 1,000 characters), `country_of_origin`, `category` {`id`, `name`, `slug`}, `category_ids`, `images`, `created_at`, `model_size_worn`, `variants[]` {`sku`, `gtin`, `size`, `size_system`, `in_stock`, `stock_units`, `low_stock`, `measurements[]` {`name`, `cm`, `inch`}}.
- **designers** - `gender`, `count`, `designers[]` {`id`, `name`, `slug`, `product_count`} sorted by name; `product_count` is null when the page shows no counts.
- **categories** - `gender`, `count` (every node), `categories[]` {`id`, `name`, `slug`, `level`, `product_count`, `children[]`}. Names and slugs are the storefront's own.

## Guardrails

- Name it "SSENSE (ssense.com, the luxury and designer fashion retailer)" on first mention, and name the country and currency with every price.
- Prices: price, regular price, sale price, price source, final sale and discount percent are "as shown by SSENSE" for one country, at the `fetched_at` time. Never compute a discount, a saving or a converted price of your own and attribute it to SSENSE; if you convert a currency, say so, with the rate and its date.
- Countries: never set prices from two storefronts side by side without naming both currencies; the sale depth itself can differ between countries.
- Stock: say which form `stock_detail` gives. `low_stock` is SSENSE's own low-stock number, not a full count; with `in_stock_low_stock`, never present it as the exact units.
- Listings: when `total` is null, say SSENSE showed only the number of pages; do not estimate a product count.
- Make no claims about delivery times, duties or returns: none of it is returned beyond the prices as SSENSE displays them for the country.
- Use: keep any use descriptive - looking up prices, sale prices, sizes and stock for a shopping decision.
- Links and content: refer to products by designer, name and product id; do not republish SSENSE's photos or product copy, and do not use the answers to copy or rebuild SSENSE's catalogue.
- Terms: Scavio does not store SSENSE data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. SSENSE's terms of service cover how its service and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, sizes, stock, designers, categories or product ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `query` on search; no `gender` (every endpoint except product); both `id` and `url`, or neither, on product; an id that is not digits or a link that is not an ssense.com product link; a `country` not in the list, or a `language` the country does not offer; a `sort` not listed; a `page` past 500; a designer or category slug in the wrong form; a `color` or `size` SSENSE does not list for the listing (the answer lists the ones it does).
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged (1 credit): an unknown product id, designer slug or category slug for that country and language. Category slugs differ between English and French storefronts; read `/categories` for the same `country` and `language`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api).
- `502` and `503` mean SSENSE data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A search with no match returns an empty `items` list, not an error.
- A filtered listing can take up to about 30 s: allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.ssense.search({ query: "hoodie", gender: "men", sort: "price_desc" });
const { data: product } = await scavio.ssense.product({ id: "19660831", country: "gb" });
const { data: sale } = await scavio.ssense.sale({ gender: "women", sort: "discount_desc" });
const { data: designers } = await scavio.ssense.designers({ gender: "men" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.ssense.search(...)`, `product`, `designer`, `category`, `sale`, `designers` and `categories`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_ssense`, `get_ssense_product`, `get_ssense_designer`, `get_ssense_category`, `get_ssense_sale`, `get_ssense_designers` and `get_ssense_categories`. SSENSE is opt-in: add `ssense` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ssense"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/ssense-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api), [product](https://scavio.dev/docs/ssense-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api), [designer](https://scavio.dev/docs/ssense-designer?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api), [category](https://scavio.dev/docs/ssense-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api), [sale](https://scavio.dev/docs/ssense-sale?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api), [designers](https://scavio.dev/docs/ssense-designers?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api), [categories](https://scavio.dev/docs/ssense-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api). Platform page: [scavio.dev/ssense-api](https://scavio.dev/ssense-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ssense-api).
