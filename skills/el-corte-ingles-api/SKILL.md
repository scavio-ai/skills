---
name: el-corte-ingles-api
description: El Corte Ingles API for El Corte Ingles (elcorteingles.es, Spain's department store chain, and elcorteingles.pt in Portugal; EUR) - prices with the PVPR (the supplier's recommended retail price) and the discount percent exactly as shown by El Corte Ingles, every variant's availability, home delivery date, in-store stock and pickup flags per store by province (no unit counts), ratings and review text, as each site shows them to a visitor who is not signed in (on 2026-12-05 the search "funda movil" on elcorteingles.es matched 136 products; an LG OLED 48-inch TV read 1,149 EUR with a PVPR of 1,899 EUR (39%) as shown by El Corte Ingles, delivery from 2026-12-11, 4.9 stars from 3,714 reviews; a bath towel was in stock at 2 of 7 stores in the Barcelona province, with pickup from 2026-12-07; Madrid province had 25 pickup centres) with search, one product in full, store stock by province or store, the stores, the menu tree, category, brand and discount listings with the site's filters, search box suggestions and reviews (Spain only). 10 endpoints, 1 credit each. Search takes no filters; no unit counts.
version: 1.0.0
tags: el-corte-ingles, elcorteingles, elcorteingles-es, elcorteingles-pt, el-corte-ingles-api, el-corte-ingles-prices, el-corte-ingles-stock, el-corte-ingles-stores, hipercor, spain, portugal, spanish-ecommerce, department-store, ecommerce, fashion, electronics, home, beauty, product-search, product-data, product-prices, pvpr, recommended-retail-price, discounts, variants, ean, energy-class, store-stock, store-pickup, click-and-collect, store-locator, delivery-date, reviews, ratings, search-suggestions, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/elcorteingles-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api
---

# El Corte Ingles API - Prices, Store Stock, Deals, Reviews

Read El Corte Ingles (elcorteingles.es, Spain's department store chain, and elcorteingles.pt in Portugal): search, one product in full, store stock, the stores, the menu tree, category, brand and discount listings, search box suggestions and reviews. All 10 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: the struck-through price is the PVPR, not a was price.** `pvpr` is the price El Corte Ingles labels PVPR, the supplier's recommended retail price, shown struck through next to the selling `price`, with `discount_percent` as shown. It is not a price El Corte Ingles charged before. Always call it "the PVPR (recommended retail price) as shown by El Corte Ingles", never a was price or a real saving.

Five limits shape every answer, so say them plainly:
- **Store stock is flags, not counts.** `/store-stock` gives each store `in_stock` (the site's "stock available"), `pickup_available` with `pickup_date`, and express 2-hour and click and car flags. El Corte Ingles shows no unit counts. In Spain send a `province` or `store_ids`; in Portugal both stores are returned by default. Marketplace items are not stocked in stores.
- **Search takes no filters.** The search page has no filter paths: sending `filters` to `/search` is a `400`. Use `/category` or `/brand` with `filters`. A brand-like query may be sent by the site to a brand or category page (`redirected_to`).
- **Reviews on Spain only.** The Portuguese site publishes no review pages. Page 1 carries the site's own review summary (`summary`, with El Corte Ingles' disclaimer that it is machine-generated from customer reviews).
- **Variants.** A product can have many sizes or colours; send a variant's `ean` to pick one. Facet value counts are not returned.
- **Credits.** 1 credit a call. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

El Corte Ingles publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `pccomponentes-prices-api` for PcComponentes, `fnac-api` for Fnac, `mediamarkt-api` for MediaMarkt.

## When to trigger

Use this skill when the user asks to:
- Check which El Corte Ingles stores in a Spanish province (or in Portugal) have a product or variant in stock, and when it can be picked up
- Search El Corte Ingles and read prices, the PVPR and discount as shown, availability and seller
- Read one product's EAN, reference, every variant's availability, home delivery date, specs, financing and return terms
- Browse an El Corte Ingles category or brand with the site's filters (brand, price, discount, colour, energy class, rating)
- Read a category's discounts page (descuentos) or the search box suggestions
- Read El Corte Ingles customer reviews and the site's review summary, or list the pickup centres of a province

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every El Corte Ingles call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/elcorteingles/search` | Products for keywords, 12 a page, with the site's sorts (no filters) | 1 |
| `POST /api/v1/elcorteingles/product` | One product in full: price, PVPR, every variant's availability, delivery, seller, promotions, specs, returns, financing | 1 |
| `POST /api/v1/elcorteingles/store-stock` | In-store stock and pickup flags per store, for a province or a list of stores | 1 |
| `POST /api/v1/elcorteingles/stores` | The pickup centres, optionally of one province, with hours | 1 |
| `POST /api/v1/elcorteingles/categories` | The menu tree, or one branch, to a chosen depth | 1 |
| `POST /api/v1/elcorteingles/category` | One category's products with the site's filters, sorts and paging | 1 |
| `POST /api/v1/elcorteingles/brand` | One brand's products, optionally in a category, with filters | 1 |
| `POST /api/v1/elcorteingles/deals` | A category's discounts page: products shown with a struck-through PVPR | 1 |
| `POST /api/v1/elcorteingles/suggestions` | The search box suggestions: keywords, brands, categories, products | 1 |
| `POST /api/v1/elcorteingles/reviews` | One product's customer reviews and the site's summary (Spain only) | 1 |

## Workflow

1. **Pick the market.** `country` es (default) or pt on every call (or send a link).
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `path` and `filters`, or `/brand`, or `/deals`.
3. **Read one product.** `/product` with `id` (`items[].id`, e.g. `A200840930`), and `ean` for one variant.
4. **Store stock.** `/stores` for province codes and store ids, then `/store-stock` with the product and `province` or `store_ids`.
5. **Reviews.** `/reviews` with `id` (Spain).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | all | `es` (default, elcorteingles.es, Spanish) or `pt` (elcorteingles.pt, Portuguese). Reviews: `es` only |
| `query` | search (required) | Keywords, e.g. `funda movil` |
| `sort` | search, category, brand, deals | `recommended`, `best_sellers`, `price_asc`, `price_desc`, `newest`, `availability`, `name_asc`, `name_desc`, `discount_desc`, `rating_desc`. Without it: the site's own order |
| `page` | search, category, brand, deals | 1-300, 12 products a page |
| `id` | product, store-stock, reviews | A product id (`items[].id`): A followed by digits, or `MP_<seller>_<EAN>` for a marketplace item. Send `id` or `url` |
| `url` | product, store-stock, reviews | A product link from elcorteingles.es or .pt (the link decides the country and, with an EAN, the variant) |
| `ean` | product, store-stock | A variant's EAN (`variants[].ean`) to pick one size or colour |
| `province` | store-stock, stores | A 2-digit Spanish province code (`provinces[].code`, e.g. `08` Barcelona, `28` Madrid). On store-stock in Spain, `province` or `store_ids` is required |
| `store_ids` | store-stock | Up to 20 store ids (`stores[].id`, e.g. `["0974", "0994"]`), in at most 2 provinces |
| `path` | categories | One branch of the tree (`categories[].path`, e.g. `/electronica/`). Without it: the whole tree |
| `depth` | categories | Levels to return, 1-6 (default 2) |
| `path` | category (required) | A category path (`categories[].path`), e.g. `/electronica/tv/` |
| `brand` | brand (required) | A brand slug (`items[].brand.slug`, e.g. `lg`, `el-corte-ingles`) or a `/marcas/<brand>/` link |
| `category` | brand, deals (required) | A category path, e.g. `electronica` or `/electronica/tv/` |
| `filters` | category, brand | The site's facets as facet to values, at most 6 facets: `brand`, `price`, `discount`, `delivery_time`, `basic_colour`, `energy_classification`, `rating`, `attr.<name>`, e.g. `{"brand": ["LG"], "discount": ["11->21"]}` |
| `term` | suggestions (required) | What a visitor has typed, e.g. `zapatillas` |
| `page` | reviews | 1-500: page 1 has the 8 newest reviews, every later page 30 |

## Examples

### Search

`/search` with `{"query": "funda movil"}`: `total` 136, 12 a page. First row, abridged:

```json
{
  "position": 1,
  "id": "A204124138",
  "title": "Móvil Honor 600 Lite 6,6\" Dimensity 7100 Elite (Reacondicionado Grado A) Verde",
  "brand": { "name": "Honor", "slug": "honor" },
  "price": 279,
  "pvpr": 399,
  "discount_percent": 30,
  "currency": "EUR",
  "promo_texts": ["REACONDICIONADO"],
  "ean": "2102719595728",
  "energy_class": "B",
  "available": true,
  "seller": { "name": "El Corte Ingles, S.A.", "marketplace": false },
  "variant_count": 1
}
```

### One product and its reviews

`/product` with `{"id": "A200840930"}`: TV OLED evo 121 cm (48") LG OLED48G66LS 4K, `ean` 8806096707142, `price` 1149 with `pvpr` 1899 and `discount_percent` 39 as shown by El Corte Ingles, home delivery from 2026-12-11, sold by El Corte Ingles, energy class E. `/reviews` with the same id: 4.9 from 3,714 reviews, 125 pages, each review with rating, title, text and date (no names), and page 1's `summary` with the site's disclaimer that it is generated from customer reviews.

### Store stock in a province

`/store-stock` with `{"id": "A200998377", "province": "08"}` (a bath towel, 100x150 cm): 7 stores in Barcelona province, `in_stock_count` 2. El Corte Inglés Can Dragó: in stock, pickup from 2026-12-07, express 2 hours available; Plaça de Catalunya: not in stock, pickup from 2026-12-17. `/stores` with `{"province": "28"}`: 25 pickup centres in Madrid, e.g. El Corte Inglés Callao, PZ Callao 2, 28013 Madrid, Monday 10:00-22:00.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def eci(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/elcorteingles/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. LG TVs, largest discount first (1 credit)
tvs = eci("category", {"path": "/electronica/tv/", "filters": {"brand": ["LG"]}, "sort": "discount_desc"})["data"]
print(tvs["total"], [(i["title"][:40], i["price"], i["pvpr"]) for i in tvs["items"][:3]])

# 2. Which Madrid stores have it, and when it can be picked up (1 credit)
stock = eci("store-stock", {"id": "A200998377", "province": "28"})["data"]
print([(s["name"], s["in_stock"], s["pickup_date"]) for s in stock["stores"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country`, `language` and `currency` (EUR), plus `notes`.

- **item** (search, category, brand, deals) - `position`, `id`, `title`, `brand` {`name`, `slug`}, `price`, `pvpr`, `discount_percent`, `currency`, `price_range` {`min`, `max`}, `promo_texts`, `ean`, `reference`, `mpn`, `energy_class`, `status`, `available`, `seller` {`name` (business name), `marketplace`}, `categories`, `variant_count`, `variants[]` {`colour`, `label`, `value`, `ean`, `reference`, `price`, `pvpr`, `discount_percent`, `status`, `available`}, `image`, `url`.
- **lists** (search, category, brand, deals) - `sort`, `page_type`, `page`, `per_page` (12), `total`, `total_pages`, `has_more`, `count`, `items[]`, `sorts_available[]` {`sort`, `label`}; search adds `query` and `redirected_to`; category adds `path`, `category`, `filters` and `resolved_path`; brand adds `brand`, `brand_name`, `category`, `filters` and `resolved_path`; deals adds `category` and `resolved_path`.
- **product** - `id_requested`, `id`, `id_matches`, `title`, `brand`, `categories`, `breadcrumb`, `ean`, `reference`, `mpn`, `colour`, `variant_label`, `variant_value`, `price`, `pvpr`, `discount_percent`, `currency`, `minimum_prices[]` {`origin`, `total_price`}, `status`, `available`, `availability` {`status`, `available`, `home_delivery`, `store_pickup`, `express_2h`, `click_and_car`, `pickup_at_partner_points`, `delivery_date`, `delivery_date_exact`, `delivery_type`}, `delivery_estimate` {`from`, `to`}, `energy_class`, `seller` {`name`, `marketplace`, `id`}, `promotions[]` {`title`, `details`, `badge`}, `specs[]` {`name`, `value`}, `returns` {`policy`, `costs`}, `financing[]` {`type`, `min_annual_rate`, `max_annual_rate`}, `insurance`, `manufacturer` {`legal_name`}, `variant_count`, `variants[]` (with `availability`), `images`, `url`.
- **store-stock** - `id_requested`, `id`, `title`, `ean`, `reference`, `province`, `store_ids`, `count`, `in_stock_count`, `stores[]` {`id`, `name`, `locality`, `province_code`, `in_stock`, `pickup_available`, `pickup_date`, `express_2h_available`, `click_and_car_available`, `pickup_points`}.
- **stores** - `province`, `count`, `stores[]` {`id`, `name`, `phone` (store switchboard), `address` {`street`, `postal_code`, `locality`, `province_code`, `province_name`}, `latitude`, `longitude`, `hours[]` {`day`, `opens`, `closes`}, `click_and_collect`}, `provinces[]` {`code`, `name`}.
- **categories** - `path`, `depth`, `parent`, `count`, `node_count`, `categories[]` {`label`, `id`, `level`, `path`, `url`, `external`, `supermarket`, `child_count`, `children`}.
- **suggestions** - `term`, `count`, `keywords[]` {`label`, `query`, `path`}, `brands`, `categories`, `products`.
- **reviews** - `id`, `product_name`, `page`, `rating` (1-5), `review_count`, `total_pages`, `has_more`, `count`, `reviews[]` {`id`, `rating`, `title`, `text`, `date`}, `summary` {`text`, `disclaimer`, `created_at`} (page 1).

## Guardrails

- Name it "El Corte Ingles (elcorteingles.es, Spain's department store chain)" on first mention.
- Prices: `pvpr` is the supplier's recommended retail price as shown by El Corte Ingles, never a was price; discounts and promotions are "as shown by El Corte Ingles". Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Store scope: stock is a yes or no per store with a pickup date. Name the store next to it, and never turn the flags into unit counts.
- The review summary is El Corte Ingles' own machine-generated text; quote its disclaimer with it.
- No personal names: reviewer names and locations are never returned.
- Use: keep any use descriptive - looking up products, prices, store availability and reviews for a shopping decision.
- Links and content: refer to products by name and id; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild El Corte Ingles' catalogue.
- Terms: Scavio does not store El Corte Ingles data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. El Corte Ingles' terms cover how its site and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, EANs or store ids. Only return what the API returned, with the market it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `path`, `brand`, `category` or `term`; neither `id` nor `url`; `filters` sent to `/search`; neither `province` nor `store_ids` on Spanish store stock; more than 20 store ids or more than 6 facets; `/reviews` with `country` pt; a `sort` not listed.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, category path or brand.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api).
- `502` and `503` mean El Corte Ingles data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.121.0
npm install scavio@0.122.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.elcorteingles.search({ query: "funda movil" });
const { data: product } = await scavio.elcorteingles.product({ id: "A200840930" });
const { data: stock } = await scavio.elcorteingles.storeStock({ id: "A200998377", province: "08" });
const { data: reviews } = await scavio.elcorteingles.reviews({ id: "A200840930" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.elcorteingles.search(...)`, `product`, `store_stock`, `stores`, `categories`, `category`, `brand`, `deals`, `suggestions` and `reviews`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_elcorteingles`, `get_elcorteingles_product`, `get_elcorteingles_store_stock`, `get_elcorteingles_stores`, `get_elcorteingles_categories`, `get_elcorteingles_category`, `get_elcorteingles_brand`, `get_elcorteingles_deals`, `get_elcorteingles_suggestions` and `get_elcorteingles_reviews`. El Corte Ingles is opt-in: add `elcorteingles` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,elcorteingles"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/elcorteingles-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [product](https://scavio.dev/docs/elcorteingles-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [store-stock](https://scavio.dev/docs/elcorteingles-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [stores](https://scavio.dev/docs/elcorteingles-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [categories](https://scavio.dev/docs/elcorteingles-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [category](https://scavio.dev/docs/elcorteingles-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [brand](https://scavio.dev/docs/elcorteingles-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [deals](https://scavio.dev/docs/elcorteingles-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [suggestions](https://scavio.dev/docs/elcorteingles-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api), [reviews](https://scavio.dev/docs/elcorteingles-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api). Platform page: [scavio.dev/elcorteingles-api](https://scavio.dev/elcorteingles-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=el-corte-ingles-api).
