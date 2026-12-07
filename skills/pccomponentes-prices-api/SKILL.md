---
name: pccomponentes-prices-api
description: PcComponentes API for PcComponentes (pccomponentes.com, Spain's PC hardware and electronics store, and its storefronts in Portugal, France, Italy, Germany and Belgium; EUR) - prices with VAT, the PVPR (recommended retail price) and discount, and PcComponentes' own 30, 60 and 90-day lows exactly as shown by PcComponentes, every seller offer on a product (PcComponentes and marketplace sellers with ratings), PcComponentes' own stock units, stock yes or no at its six Spanish shops, delivery dates, ratings and review text, as each storefront shows them to a visitor who is not signed in (on 2026-12-05 the search "ssd 1tb" on pccomponentes.com matched 289 products; the Crucial BX500 1TB read 169.95 EUR with a PVPR of 196.33 EUR as shown by PcComponentes, 18 units in stock, 4.71 stars from 2,401 ratings, with offers from PcComponentes and marketplace sellers; the search "rtx 5070" on the German storefront matched 1,044) with search with sorts and filters, one product in full, customer reviews, the category menu, category and brand listings, the weekly top offers and one marketplace seller's store. 8 endpoints, 1 credit each. Deals on the Spanish storefront only; no reviewer names.
version: 1.0.0
tags: pccomponentes, pccomponentes-com, pccomponentes-api, pccomponentes-prices, pccomponentes-offers, pccomponentes-marketplace, pccomponentes-deals, pccomponentes-reviews, spain, portugal, france, italy, germany, belgium, spanish-ecommerce, pc-hardware, pc-components, graphics-cards, ssd, laptops, electronics, ecommerce, marketplace, marketplace-sellers, refurbished, product-search, product-data, product-prices, pvpr, recommended-retail-price, price-lows, stock-units, store-stock, ean, mpn, energy-label, reviews, ratings, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/pccomponentes-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api
---

# PcComponentes Prices API - Search, Product, Price Lows, Reviews, Sellers

Read PcComponentes (pccomponentes.com, Spain's PC hardware and electronics store, and its storefronts in Portugal, France, Italy, Germany and Belgium): search, one product in full, customer reviews, the category menu, a category's products, a brand's products, the weekly top offers and one marketplace seller. All 8 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: one product, many offers and many storefronts.** `/product` returns the page's buy-box price plus every seller offer on the page in `offers` (PcComponentes itself and marketplace sellers, each with condition, price, rating, delivery and stock). The `product_id` is the same on every storefront, but slugs, prices, sellers and delivery text differ per storefront: pick it with `country` (es default, pt, fr, it, de, be; Belgium in `language` nl or fr). Always name the seller and storefront next to a price.

Five limits shape every answer, so say them plainly:
- **Reference prices and lows are as shown by PcComponentes.** `strike_price` (type PVPR, the recommended retail price, with its discount and `valid_until`), `discount_percent`, `lowest_prices` {`last_30_days`, `last_60_days`, `last_90_days`, `all_time`} and `price_badges` are copied as the page shows them; Scavio computes none of them. Report them as "as shown by PcComponentes", never as a real saving or a verified low.
- **Stock.** `stock_units` is PcComponentes' own exact unit count (negative means backorder); `store_stock` is in stock yes or no at the six Spanish shops, on `country` es only.
- **Deals on Spain only.** `/deals` reads the weekly top offers of pccomponentes.com; on other storefronts use `/search` with `sort` discount.
- **No personal names.** Reviewer names are never returned; a seller whose legal identity is a person has its legal name, tax id and policy text withheld; e-mails, phone numbers and street addresses are never returned.
- **Credits.** 1 credit a call. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

PcComponentes publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `mediamarkt-api` for MediaMarkt, `el-corte-ingles-api` for El Corte Ingles, `fnac-api` for Fnac.

## When to trigger

Use this skill when the user asks to:
- Search PcComponentes for PC parts or electronics and read prices, the PVPR and discount as shown, delivery dates and ratings
- Read one PcComponentes product's EAN, MPN, specs, energy label, stock units and every seller offer on the page
- Check whether a product is in stock at PcComponentes' Spanish shops
- Compare a product across the Spanish, Portuguese, French, Italian, German and Belgian storefronts
- Browse a category (e.g. graphics cards) or a brand's products, filtered by price, condition, seller type or brand
- Read customer reviews, the weekly top offers, or one marketplace seller's rating, company details and products

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every PcComponentes call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/pccomponentes/search` | Products for keywords, 40 a page, with sorts, price range, condition, seller type and brand filters | 1 |
| `POST /api/v1/pccomponentes/product` | One product in full: prices, PVPR, lows as shown, stock units, every seller offer, Spanish shop stock, specs, rating breakdown, questions | 1 |
| `POST /api/v1/pccomponentes/reviews` | One product's customer reviews, up to 50 a page | 1 |
| `POST /api/v1/pccomponentes/categories` | The storefront's category menu | 1 |
| `POST /api/v1/pccomponentes/category` | One category's products by path, 40 a page, sorted | 1 |
| `POST /api/v1/pccomponentes/brand` | One brand's products, optionally in one category, 40 a page | 1 |
| `POST /api/v1/pccomponentes/deals` | The weekly top offers (Spain), 20 a page | 1 |
| `POST /api/v1/pccomponentes/seller` | One marketplace seller: rating, company details, products (20 a page) | 1 |

## Workflow

1. **Pick the storefront.** `country` (and `language` for Belgium) on every call.
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `path`, or `/brand` with a brand slug.
3. **Read one product.** `/product` with `product_id` for the buy-box price, every seller offer, stock and specs.
4. **Reviews and sellers.** `/reviews` with `product_id`; `/seller` with an offer's `seller_slug`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | all | `es` (default, pccomponentes.com), `pt`, `fr`, `it`, `de`, `be` |
| `language` | all | For `be`: `nl` (default) or `fr`. Other countries have one language each |
| `query` | search (required) | Keywords as a shopper types them (a product id also works), e.g. `ssd 1tb` |
| `sort` | search, category, brand, deals | `relevance` (default), `price_asc`, `price_desc`, `best_selling`, `discount` (largest discount as shown), `top_rated`, `newest` |
| `page` | search, category, brand, deals, seller | 1-based page (`total_pages` in the answer) |
| `price_min`, `price_max` | search | Price range in EUR |
| `condition` | search | `new` or `refurbished` |
| `seller_type` | search | `pccomponentes` or `marketplace` |
| `brands` | search | Up to 10 brand ids from `facets.brands[].id`, e.g. `["486"]` (Crucial) |
| `product_id` | product, reviews (required) | The PcComponentes product id (`items[].product_id`), e.g. `307638`; the same on every storefront. On product: send `product_id`, `slug` or `url` |
| `slug` | product | The product slug on the requested storefront (`items[].slug`); slugs differ per storefront |
| `url` | product | A product link on any storefront; with a different `country`, the same product on that storefront is returned |
| `refurbished` | product | A refurbished unit's grade as a card's link carries it (e.g. `functional`) |
| `page_size` | reviews | Reviews per page, at most 50 (default 20) |
| `order` | reviews | `relevance`: the site's own order (the only order offered) |
| `category` | category (required) | A category path as `/categories` lists it (e.g. `tarjetas-graficas/nvidia` on es) or a category link |
| `brand` | brand (required) | A brand slug (`facets.brands[].slug`, e.g. `msi`) or a brand link |
| `category` | brand | Optional: one category slug of the brand, e.g. `placas-base` |
| `seller` | seller (required) | A marketplace store slug (`offers[].seller_slug`, e.g. `ocasionia-store`) or a store link; es, pt, fr, it or de |

## Examples

### Search

`/search` with `{"query": "ssd 1tb"}` (Spain): `total` 289, 40 a page. First row, abridged:

```json
{
  "position": 1,
  "product_id": "10329695",
  "name": "Goodram CX400 1TB SSD 2.5\" SATA 3",
  "brand": "GoodRam",
  "mpn": "SSDPR-CX400-01T-G2",
  "condition": "new",
  "price": 128.99,
  "currency": "EUR",
  "strike_price": null,
  "lowest_prices": { "all_time": 56, "last_30_days": 125, "last_60_days": 125, "last_90_days": 125 },
  "free_shipping": true,
  "rating": 4.63,
  "rating_count": 36,
  "seller": "PcComponentes",
  "sold_by_pccomponentes": true
}
```

### One product with its offers

`/product` with `{"product_id": "307638"}`: Crucial BX500 1tb Disco SSD SATA3 540MB/S, `ean` 0649528821553, `price` 169.95, `strike_price` {`price` 196.33, `type` PVPR, `discount_percent` 13, `valid_until` 2026-12-14} as shown by PcComponentes, `lowest_prices` as shown (30, 60 and 90 days 172.07; all time 41.21), `stock_units` 18, delivery "el miércoles 9 de diciembre", `rating` 4.71 from 2,401. `offers`: PcComponentes 169.95 (buy box), marketplace sellers OCASIONIA 196.34 and Vendiamonoi 196.94. `store_stock`: Barcelona, Madrid, Murcia and three more shops, all out of stock that day. The same `product_id` with `{"country": "fr"}` returns the French storefront's page.

### Seller, deals and reviews

`/seller` with `{"seller": "ocasionia-store"}`: OCASIONIA, a company (`legal_name` Toys2Help S.L.) in Gerona, rating 4.7 from 7,768, 493 pages of products. `/deals`: "Ofertas TOP de la semana", 3,641 products. `/reviews` with `{"product_id": "307638"}`: rating, 0-10 score, recommended, text, pros and cons, date, likes, and whether the text was machine-translated, never a name.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def pcc(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/pccomponentes/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Every seller offer for one product (1 credit)
p = pcc("product", {"product_id": "307638"})["data"]
for o in p["offers"]:
    print(o["seller"], o["condition"], o["price"], o["seller_rating"], o["buy_box"])

# 2. The same product on three storefronts (1 credit each)
for c in ("es", "pt", "de"):
    q = pcc("product", {"product_id": "307638", "country": c})["data"]
    print(c, q["price"], q["in_stock"], q["delivery"]["text"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country`, `language`, `locale`, `currency` (EUR) and `site`.

- **item** (search, category, brand, deals, seller) - `position`, `product_id`, `name`, `brand`, `mpn`, `url`, `slug`, `condition` (new, refurbished), `refurbished_grade`, `price`, `currency`, `strike_price`, `discount_percent`, `discount_amount`, `lowest_prices`, `price_badges`, `deal_labels`, `shipping_cost`, `free_shipping`, `delivery` {`from`, `to`}, `rating` (0-5), `rating_count`, `seller` (business name), `sold_by_pccomponentes`, `category` {`id`, `name`, `slug`}, `top_attributes`, `variants[]` {`axis`, `values[]` {`name`, `slug`}}, `image`.
- **lists** (search, category, brand, deals) - `url`, `page`, `page_size`, `sort`, `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets` {`price_range`, `categories`, `brands[]` {`id`, `name`, `slug`, `count`}, `condition`, `seller_type`}, `filters_applied`; search adds `query`; category adds `category` and `category_info` {`name`, `breadcrumbs`, `other_markets`}; brand adds `brand`, `category` and `brand_info`; deals adds `campaign` {`name`, `title`}.
- **product** - `product_id`, `name`, `url`, `slug`, `ean`, `mpn`, `brand`, `category`, `department`, `breadcrumbs`, `condition`, `refurbished_grade`, `defect_detail`, `highlights`, `price`, `strike_price` {`price`, `type` (PVPR), `discount_percent`, `discount_amount`, `valid_until`}, `msrp`, `lowest_prices` {`last_30_days`, `last_60_days`, `last_90_days`, `all_time`, `previous_price`}, `price_badges`, `in_stock`, `stock_units`, `backorder`, `delivery` {`from`, `to`, `text`}, `shipping_cost`, `free_shipping`, `energy_label` {`class`, `label_image`, `label`, `product_information_sheet`}, `attributes`, `specs[]` {`name`, `value`}, `offers[]` {`seller`, `seller_slug`, `sold_by_pccomponentes`, `buy_box`, `seller_rating`, `seller_rating_count`, `condition`, `price`, `price_excl_vat`, `vat_percent`, `shipping_from`, `free_shipping`, `delivery`, `availability`, `stock_units`, `quantity`}, `store_stock[]` {`store`, `in_stock`} (es only), `rating`, `rating_10`, `rating_count`, `reviews_with_text`, `recommend_count`, `rating_breakdown`, `review_summary` (PcComponentes' own pros and cons summary), `questions_total`, `questions` (up to 16, with answers, no names), `faqs`, `variants`, `images`, `other_markets[]` {`country`, `language`, `url`}.
- **reviews** - `product_id`, `order`, `page`, `page_size`, `count`, `has_more`, `reviews[]` {`review_id`, `rating` (0-5), `rating_10`, `price_rating_10`, `recommended`, `text`, `advantages`, `disadvantages`, `language`, `original_language`, `machine_translated`, `date`, `likes`, `replies`, `images`, `product`}. The total is on the product (`rating_count`, `reviews_with_text`).
- **categories** - `count`, `sections`, `categories[]` {`name`, `kind` (category, brand, other), `path`, `url`, `children`}.
- **seller** - `seller_slug`, `seller_id`, `name`, `legal_entity`, `legal_name` and `vat_number` (companies), `city`, `country`, `ships_from`, `status`, `premium`, `rating` (0-5), `rating_count`, `description`, `return_policy` (companies), `logo`, `other_markets`, `page`, `page_size` (20), `total_pages`, `has_more`, `count`, `items[]`.

## Guardrails

- Name it "PcComponentes (pccomponentes.com, Spain's PC hardware and electronics store)" on first mention.
- Seller and storefront scope: name the seller and storefront next to every price; the buy box is one offer among `offers`.
- Prices: the PVPR, discounts, 30, 60 and 90-day lows and price badges are "as shown by PcComponentes". Never call them a real discount, a true saving or a verified lowest price. Give the `fetched_at` time.
- Stock: `stock_units` is PcComponentes' own count; Spanish shop stock is yes or no only.
- No personal names: reviewer names, sellers' e-mails, phone numbers and street addresses are never returned.
- Use: keep any use descriptive - looking up products, offers, stock and reviews for a shopping decision.
- Links and content: refer to products by name and id; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild PcComponentes' catalogue.
- Terms: Scavio does not store PcComponentes data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. PcComponentes' terms cover how its site and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, seller slugs or stock figures. Only return what the API returned, with the storefront it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `category`, `brand`, `seller` or `product_id`; none of `product_id`, `slug` or `url`; a `sort` not listed; more than 10 `brands`; a `language` the country does not have; `/deals` outside Spain; `/seller` on the Belgian storefront.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, category, brand or store.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api).
- `502` and `503` mean PcComponentes data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Answers usually take 2-15 seconds. Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.121.0
npm install scavio@0.122.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.pccomponentes.search({ query: "ssd 1tb", sort: "price_asc" });
const { data: product } = await scavio.pccomponentes.product({ product_id: "307638" });
const { data: gpus } = await scavio.pccomponentes.category({ category: "tarjetas-graficas/nvidia" });
const { data: shop } = await scavio.pccomponentes.seller({ seller: "ocasionia-store" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.pccomponentes.search(...)`, `product`, `reviews`, `categories`, `category`, `brand`, `deals` and `seller`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_pccomponentes`, `get_pccomponentes_product`, `get_pccomponentes_reviews`, `get_pccomponentes_categories`, `get_pccomponentes_category`, `get_pccomponentes_brand`, `get_pccomponentes_deals` and `get_pccomponentes_seller`. PcComponentes is opt-in: add `pccomponentes` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,pccomponentes"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/pccomponentes-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api), [product](https://scavio.dev/docs/pccomponentes-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api), [reviews](https://scavio.dev/docs/pccomponentes-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api), [categories](https://scavio.dev/docs/pccomponentes-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api), [category](https://scavio.dev/docs/pccomponentes-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api), [brand](https://scavio.dev/docs/pccomponentes-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api), [deals](https://scavio.dev/docs/pccomponentes-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api), [seller](https://scavio.dev/docs/pccomponentes-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api). Platform page: [scavio.dev/pccomponentes-api](https://scavio.dev/pccomponentes-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pccomponentes-prices-api).
