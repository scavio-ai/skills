---
name: cdiscount-prices-api
description: Cdiscount API for Cdiscount (cdiscount.com, the French store and marketplace; France only, EUR, content in French) - prices with VAT, the eco-participation and the strike-through price with Cdiscount's own label (Prix de comparaison, or Prix le + bas sur 30j) exactly as shown by Cdiscount, who sells each offer (Cdiscount itself or a marketplace shop), delivery fees and dates, ratings and specs, as cdiscount.com shows them to a visitor who is not signed in (on 2026-12-05 the search "aspirateur dyson" matched 91 products, a Dyson V8 Cyclone at 249 EUR sold by Cdiscount with 900 reviews; the AirPods 5 read 139 EUR, 115.83 EUR before VAT, 4.59 stars from 27 reviews; the Dyson V8 Absolute had 2 offers from 299 EUR) with search with the site's own filters, one product in full (EAN, specs, energy label, rating, five reviews, questions), every offer of a product with seller ratings and delivery options, a category's products and one marketplace seller's shop with its company details and listings. 5 endpoints, 2 credits each; offers 5. Relevance order only (no sort); no reviewer names.
version: 1.0.0
tags: cdiscount, cdiscount-com, cdiscount-api, cdiscount-prices, cdiscount-marketplace, cdiscount-sellers, cdiscount-offers, france, french-ecommerce, french-marketplace, ecommerce, marketplace, marketplace-sellers, electronics, appliances, product-search, product-data, product-prices, strike-price, prix-de-comparaison, eco-participation, price-excl-vat, ean, specs, energy-label, ratings, reviews, delivery-dates, seller-ratings, siret, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/cdiscount-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api
---

# Cdiscount Prices API - Search, Product, Marketplace Offers, Sellers

Read Cdiscount (cdiscount.com, the French store and marketplace): search, one product in full, every offer of a product, a category's products and one marketplace seller's shop. All 5 endpoints return structured JSON. Every call costs 2 credits except offers, which costs 5.

**The one fact to get right: a Cdiscount price belongs to one offer.** Cdiscount sells some products itself and lets marketplace shops sell the same product. A search row and a product page show the page's default offer: `seller.id` 0 (`is_cdiscount` true) is Cdiscount itself, any other id is a marketplace shop named by its shop name. `/offers` lists every offer of one product, sorted by price from low to high, each with its seller, condition and delivery options. Always name the seller next to a price.

Five limits shape every answer, so say them plainly:
- **Strike prices are as shown by Cdiscount.** `strike_price` carries Cdiscount's own `label` ("Prix de comparaison", or "Prix le + bas sur 30j", the lowest price of the last 30 days), its `type`, `basis` and `set_at` exactly as the page gives them; it is `null` when none is shown. Scavio computes no saving. Report it as "as shown by Cdiscount", never as a real saving.
- **Relevance order only.** Search, category and seller listings come in Cdiscount's own order; the site offers no sort a request can carry. Narrow with `filters` instead.
- **France only, EUR, French text.** `price` is euros with VAT; `price_excl_vat` and `taxes` {`eco_participation`, `private_copy_levy`, `vat`} are as the site itemises them. Product names, conditions and labels stay in French.
- **No personal names.** Reviewer and question-asker names are never returned. For a marketplace seller that is a sole trader, `legal` gives the legal form only; e-mail, phone, addresses and the shop's own terms are never returned.
- **Credits.** 2 credits a call; `/offers` 5. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Cdiscount publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `fnac-api` for Fnac, `darty-store-stock-api` for Darty, `otto-de-api` for OTTO in Germany.

## When to trigger

Use this skill when the user asks to:
- Search Cdiscount for a product and read its price, seller, rating and delivery label
- Read one Cdiscount product's EAN, specs, energy label, rating breakdown, the five reviews the page shows and its questions
- List every offer for a Cdiscount product (Cdiscount and marketplace sellers) with condition, seller rating and delivery fees and dates
- Browse a Cdiscount category, filtered by brand, price band, condition, seller or delivery option
- Look up one Cdiscount marketplace seller: rating, sales in the last 12 months, company details and the shop's products

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Cdiscount call costs 2 credits (offers 5), so 50 credits cover 25 searches.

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
| `POST /api/v1/cdiscount/search` | Products for keywords, about 50 a page, with price, strike price, seller, condition, rating and the site's filter facets | 2 |
| `POST /api/v1/cdiscount/product` | One product in full: default offer, taxes, EAN, MPN, specs, energy label, variants, rating breakdown, five reviews, questions | 2 |
| `POST /api/v1/cdiscount/offers` | Every offer of one product, sorted by price from low to high: seller with rating and sales count, condition, delivery modes with fee and dates | 5 |
| `POST /api/v1/cdiscount/category` | One category's products by id or link, about 50 a page, with the same facets as search | 2 |
| `POST /api/v1/cdiscount/seller` | One marketplace seller's shop: rating, sales in the last 12 months, company details, the shop's products | 2 |

## Workflow

1. **Find products.** `/search` with `query` (French keywords work best), or `/category` with a `category_id`. Narrow either with `filters` taken from `facets[].values[].id`.
2. **Read one product.** `/product` with `product_id` (`items[].product_id`) for its default offer, specs, rating and reviews. `offers_summary` tells you how many offers exist and the lowest new and used prices.
3. **Compare sellers.** `/offers` with the same `product_id` for every offer, each with seller rating, sales count and delivery fees and dates (5 credits).
4. **Check a seller.** `/seller` with `seller_id` (`seller.id` of an offer, not 0) for the shop's rating, sales and company details.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-100 characters, e.g. `aspirateur dyson` |
| `product_id` | product, offers | A Cdiscount product id (`items[].product_id`, the end of a product link `f-<department>-<product_id>.html`, e.g. `airpods5`). Send `product_id` or `url` |
| `url` | product, offers | A cdiscount.com product link, instead of `product_id` |
| `category_id` | category | A category id: the digits of a category link's `l-<id>.html` (e.g. `14404` = smartphones). Send `category_id` or `url` |
| `url` | category | A cdiscount.com category link (`/.../l-<id>.html`), instead of `category_id` |
| `seller_id` | seller | A marketplace seller id (`seller.id`, e.g. `424506`; 0 is Cdiscount itself, which has no shop page). Send `seller_id` or `url` |
| `url` | seller | A seller shop link (`/mpv-<seller_id>-<name>.html`), instead of `seller_id` |
| `filters` | search, category, seller | Up to 10 facet value ids from `facets[].values[].id`, e.g. `Vendeur/[*;0]` (sold by Cdiscount), `Neuf ou occasion/"neuf"` (new only) |
| `page` | search, category, seller | 1-200, about 50 products a page |

## Examples

### Search

`/search` with `{"query": "aspirateur dyson"}`: `total` 91, `total_pages` 2, 63 rows on page 1. Cdiscount applied a vacuum-cleaner category itself, listed in `filters_applied`. First row, abridged:

```json
{
  "position": 1,
  "product_id": "dys5025155136195",
  "name": "DYSON V8 Cyclone - Aspirateur balai sans fil - Puissance150 AW - 60 min - Noir",
  "price": 249,
  "price_excl_vat": 207.5,
  "currency": "EUR",
  "taxes": { "eco_participation": 2.24, "private_copy_levy": null, "vat": 41.5 },
  "strike_price": null,
  "condition": "Neuf",
  "seller": { "id": 0, "name": "CDISCOUNT", "is_cdiscount": true, "url": null },
  "cdiscount_a_volonte": true,
  "free_shipping_label": "Livraison gratuite",
  "rating": 4.3,
  "review_count": 900
}
```

A row further down, as shown by Cdiscount: DYSON V8 Cyclone Fluffy at 393.58 EUR with `strike_price` {`price` 449, `label` "Prix de comparaison", `type` comparison_price}.

### One product

`/product` with `{"product_id": "airpods5"}`: APPLE AirPods 5 avec boitier de charge USB-C, `ean` 0195951379036, `price` 139, `price_excl_vat` 115.83, `eco_participation` 0.98, sold by Cdiscount with free delivery, `offers_summary` {`total` 2, `lowest_new_price` 139}, `rating` {`average` 4.59, `count` 27} with per-criterion averages (Rapport qualité/prix 4.48), five reviews and `questions` {`total` 3, `answered` 2}.

### Every offer of a product

`/offers` with `{"product_id": "dys1691797538506"}` (Dyson V8 Absolute): `total` 2, sorted by price from low to high. Offer 1: 299 EUR, new, sold by the marketplace shop Darty (`rating` 4.04 from 1,222, `sales_count` 117,823, ships from France), `delivery` Express 7.99 EUR (2026-12-09 to 12-10) and Envoi Suivi free (2026-12-10 to 12-14) for the site's default address. Offer 2: 437.17 EUR sold by Cdiscount.

### A marketplace seller

`/seller` with `{"seller_id": "424506"}`: Anker Official Store, `sales_last_12_months` 1,602, `based_in_department` 75, `legal` {`entity_type` company, `legal_form` SARL, `company_name` Anker Innovations France, `vat_number`, `siret`}, and 40 products in `listing` (best sellers first).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def cdiscount(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/cdiscount/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. New products sold by Cdiscount itself (2 credits)
res = cdiscount("search", {"query": "aspirateur dyson", "filters": ["Vendeur/[*;0]", 'Neuf ou occasion/"neuf"']})["data"]
for i in res["items"][:5]:
    print(i["product_id"], i["name"][:50], i["price"], (i["strike_price"] or {}).get("label"))

# 2. Every offer of one product, sorted by price from low to high (5 credits)
offers = cdiscount("offers", {"product_id": "dys1691797538506"})["data"]
for o in offers["offers"]:
    print(o["price"], o["condition"], o["seller"]["name"], o["seller"]["rating"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` (cdiscount.com), `country` (fr), `language` (fr), `currency` (EUR) and `notes`.

- **prices** (every product and offer) - `price` (EUR with VAT), `price_excl_vat`, `currency`, `taxes` {`eco_participation`, `private_copy_levy`, `vat`}, `strike_price` {`price`, `price_excl_vat`, `label`, `type`, `basis`, `set_at`} or `null`.
- **item** (search, category, seller listing) - `position`, `product_id`, `offer_id`, `name`, `url`, `image`, the prices, `condition` (Neuf, Reconditionné - Excellent état ...), `is_new`, `seller` {`id` (0 = Cdiscount), `name`, `is_cdiscount`, `url`}, `fulfilled_by_cdiscount`, `cdiscount_a_volonte` (Cdiscount's delivery subscription applies), `free_shipping_label`, `other_new_offers`, `lowest_other_new_price`, `used_offers`, `lowest_used_price`, `rating`, `review_count`, `labels` (Bon plan, Promo ...), `specs[]` {`name`, `value`}, `category_code_path`.
- **lists** (search, category) - `filters`, `sort` (relevance), `page`, `total`, `total_pages`, `has_more`, `count`, `filters_applied`, `items[]`, `facets[]` {`id`, `name`, `type`, `multiple`, `values[]` {`id`, `name`, `count`, `selected`}}; search adds `query` and `redirected_to` (when Cdiscount sends a query to a category page), category adds `category_id`, `category_url` and `breadcrumb[]` {`name`, `url`}.
- **product** - `product_id`, `requested_id`, `id_matches`, `url`, `title`, `brand`, `ean`, `mpn`, `offer_id`, the prices, `available`, `preorder`, `condition_id`, `condition`, `min_quantity`, `max_quantity`, `seller` {`id`, `name`, `is_cdiscount`, `url`, `rating`, `rating_count`, `sales_count`}, `fulfilled_by_cdiscount`, `cdiscount_a_volonte`, `shipping` {`free_shipping`, `label`, `ships_from`, `ships_from_department`, `guaranteed_delivery_label`}, `offers_summary` {`total`, `new`, `used`, `lowest_new_price`, `lowest_used_price`}, `labels`, `energy_label` {`class`, `scale`}, `repairability_index`, `short_description`, `specs`, `spec_groups[]` {`group`, `specs`}, `variants` {`options`, `items[]` {`product_id`, `offer_id`, `options`, `price`, `price_excl_vat`, `url`}}, `images`, `breadcrumb`, `category_code_path`, `rating` {`average`, `count`, `recommended_count`, `histogram`, `criteria[]` {`criterion`, `average`}}, `reviews[]` (the five the page shows: `id`, `rating`, `title`, `text`, `submitted_at`, `product_used_since`, `criteria`, `syndicated_from`, `tester_review`, `sponsored`, `influencer`, `helpful_count`, `not_helpful_count`), `questions` {`total`, `answered`, `top[]` {`question`, `submitted_at`, `helpful_count`, `answer_count`, `answers[]` {`text`, `submitted_at`, `from_cdiscount`, `helpful_count`, `not_helpful_count`}}}.
- **offers** - `product_id`, `requested_id`, `id_matches`, `title`, `ean`, `sort` (price_asc), `total`, `total_pages`, `has_more`, `count`, `offers[]` {`position`, `offer_id`, the prices, `condition`, `condition_id`, `seller` {`id`, `name`, `is_cdiscount`, `url`, `rating`, `rating_count`, `sales_count`, `ships_from_country`}, `fulfilled_by_cdiscount`, `cdiscount_a_volonte`, `free_shipping_label`, `min_quantity`, `delivery[]` {`name`, `carrier`, `mode`, `fee`, `earliest_date`, `latest_date`, `express`, `shown_as` (fastest_free, fastest)}, `url`}. Page 1 of the product's offers panel (4 a panel page measured); `total` counts every offer.
- **seller** - `seller_id_requested`, `id_matches`, `seller_id`, `name`, `logo`, `url`, `rating` {`average`, `count`, `histogram`}, `sales_last_12_months`, `based_in_department`, `legal` {`entity_type` (company, sole_trader, unspecified), `legal_form`, `company_name`, `vat_number`, `siret`, `country`}, `listing` {`sort` (best_sellers), `page`, `total`, `total_pages`, `has_more`, `count`, `filters`, `filters_applied`, `items[]`, `facets`}.

## Guardrails

- Name it "Cdiscount (cdiscount.com, the French store and marketplace)" on first mention.
- Seller scope: a price is one offer's. Name the seller (`seller.name`; "Cdiscount" when `is_cdiscount`) next to every price, and never call one offer's price "the Cdiscount price" when `offers_summary.total` is above 1.
- Prices: strike prices are "as shown by Cdiscount", with Cdiscount's own label. Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Delivery dates in `/offers` are for the site's default address, not the user's.
- No personal names: reviewers and askers are never named; a sole trader's shop shows its legal form only. Shop names are business names.
- Use: keep any use descriptive - looking up products, offers, sellers and delivery options for a shopping decision.
- Links and content: refer to products by name and id; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Cdiscount's catalogue.
- Terms: Scavio does not store Cdiscount data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Cdiscount's legal notice includes rules on automated access to its site and on extracting its content; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, seller ids or delivery dates. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`; none of `product_id`, `url`, `category_id` or `seller_id`; more than 10 `filters`; a `page` past 200.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, category or seller (Cdiscount sends unknown ids to its home page).
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api).
- `502` and `503` mean Cdiscount data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- `/offers` takes up to a minute. Allow a client timeout of at least 180 seconds (120 for the other endpoints).
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.121.0
npm install scavio@0.122.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.cdiscount.search({ query: "aspirateur dyson" });
const { data: product } = await scavio.cdiscount.product({ product_id: "airpods5" });
const { data: offers } = await scavio.cdiscount.offers({ product_id: "dys1691797538506" });
const { data: shop } = await scavio.cdiscount.seller({ seller_id: "424506" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.cdiscount.search(...)`, `product`, `offers`, `category` and `seller`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_cdiscount`, `get_cdiscount_product`, `get_cdiscount_offers`, `get_cdiscount_category` and `get_cdiscount_seller`. Cdiscount is opt-in: add `cdiscount` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,cdiscount"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/cdiscount-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api), [product](https://scavio.dev/docs/cdiscount-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api), [offers](https://scavio.dev/docs/cdiscount-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api), [category](https://scavio.dev/docs/cdiscount-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api), [seller](https://scavio.dev/docs/cdiscount-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api). Platform page: [scavio.dev/cdiscount-api](https://scavio.dev/cdiscount-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=cdiscount-prices-api).
