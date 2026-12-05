---
name: fnac-api
description: Fnac API for Fnac (the French retailer of electronics, books, music and games; fnac.com in France, fnac.be in French and Dutch, fnac.pt, fnac.es and fnac.ch; EUR, CHF on fnac.ch) - prices with the crossed-out price, the eco-participation and member offer texts exactly as shown by Fnac, marketplace offers by condition with professional seller names and ratings, store stock at the Fnac stores near a postcode, reviews with the star histogram, Labo Fnac scores and energy classes, as each storefront shows them to a visitor who is not signed in (on 2026-12-05 the search "iphone 15" on fnac.com matched 11,425 products; the Apple iPhone 15 128 Go read 809.99 EUR sold by Fnac, 4.5 stars from 429 reviews, with "40 occasions dès 403,99 €" on the marketplace; near postcode 69002, 25 stores were listed and 3 showed it on the shelf in limited quantity) with search with sorts and filters, category and deal listings, the site plan, one product in full, marketplace offers, customer reviews, store stock and the stores near a point. 9 endpoints, 1 credit each; reviews 2. Used-offer seller names withheld; no search suggestions.
version: 1.0.0
tags: fnac, fnac-com, fnac-api, fnac-prices, fnac-marketplace, fnac-offers, fnac-store-stock, fnac-stores, fnac-reviews, france, belgium, portugal, spain, switzerland, french-ecommerce, electronics, books, music, video-games, ecommerce, marketplace, marketplace-offers, refurbished, product-search, product-data, product-prices, strike-price, eco-participation, ean, labo-fnac, energy-class, store-stock, click-and-collect, store-locator, reviews, ratings, eur, chf, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/fnac-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api
---

# Fnac API - Prices, Marketplace Offers, Reviews, Store Stock

Read Fnac (the French retailer of electronics, books, music and games): search, category and deal listings, the site plan, one product in full, marketplace offers, customer reviews, store stock near a point and the Fnac stores near a point. All 9 endpoints return structured JSON. Every call costs 1 credit except reviews, which costs 2.

**The one fact to get right: every answer belongs to one storefront.** Pick it with `site`: `fr` (fnac.com, default), `be-fr` (fr.fnac.be), `be-nl` (nl.fnac.be), `pt` (fnac.pt), `es` (fnac.es) or `ch` (fr.fnac.ch, prices in CHF, no marketplace). A link sent as `url` decides the storefront itself. Product numbers (`prid`), prices, stock and text are that storefront's; every answer echoes `site`, `host`, `country`, `language` and `currency`.

Five limits shape every answer, so say them plainly:
- **Crossed-out prices are as shown by Fnac.** `strike_price`, `discount_text`, `price_labels` and `promotions` are returned exactly as the page shows them; member (adherent / Fnac+) offers are the text shown, never a computed price. Scavio computes no saving. Report them as "as shown by Fnac", never as a real saving.
- **Seller scope.** A product page shows Fnac's own offer (or a seller's); `/offers` lists the marketplace offers. Seller names are returned for new and refurbished offers; on used offers the name is withheld (`name_withheld`), since private individuals can sell used items.
- **Store stock is a label, not a count.** `/store-stock` gives each nearby store's `stock_label` as the store writes it and `availability_status` (CandC, Few, InStore, NotAvailable, NoStoreStock). No unit counts.
- **Not available: search suggestions, price history.**
- **Credits.** 1 credit a call; `/reviews` 2. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Fnac publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `darty-store-stock-api` for Darty, `cdiscount-prices-api` for Cdiscount, `el-corte-ingles-api` for El Corte Ingles.

## When to trigger

Use this skill when the user asks to:
- Search Fnac in France, Belgium, Portugal, Spain or Switzerland and read prices, crossed-out prices as shown, availability and ratings
- Read one Fnac product's EAN, eco-participation, delivery options, specs, Labo Fnac score, energy class, variants and offer texts
- List the marketplace offers for a Fnac product (new, used or refurbished) with seller rating, condition and shipping fee
- Check whether a product is on the shelf at the Fnac stores near a postcode or a point, with click and collect labels
- Read Fnac customer reviews with the star histogram, newest or most helpful first
- Browse a Fnac category or a deal page (Ventes Flash, Bons plans), or find the Fnac stores near a postcode

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Fnac call costs 1 credit (reviews 2), so 50 credits cover 50 searches.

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
| `POST /api/v1/fnac/search` | Products for keywords, 20 a page, with sorts, facet filters, seller, availability and marketplace summary | 1 |
| `POST /api/v1/fnac/category` | A product family, listing or hub page by id or link, with sorts and filters on lists | 1 |
| `POST /api/v1/fnac/categories` | The site plan: sections with listing and hub ids, plus the deal pages | 1 |
| `POST /api/v1/fnac/deals` | A deal page (Ventes Flash, Bons plans) with prices and crossed-out prices as shown | 1 |
| `POST /api/v1/fnac/product` | One product in full: price, eco-part, seller, availability, delivery options, marketplace summary, specs, variants, histogram | 1 |
| `POST /api/v1/fnac/offers` | One product's marketplace offers, 10 a page, by condition and sort | 1 |
| `POST /api/v1/fnac/reviews` | One product's customer reviews, 10 a page, with the star histogram | 2 |
| `POST /api/v1/fnac/store-stock` | One product's availability at the Fnac stores nearest a postcode or a point | 1 |
| `POST /api/v1/fnac/stores` | The Fnac stores nearest a postcode or a point, with hours | 1 |

## Workflow

1. **Pick the storefront.** Set `site` on every call (or send a link).
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a listing id, or `/deals` with a deal page id from `deal_pages`.
3. **Read one product.** `/product` with `prid` (`items[].prid`). `marketplace.offers` says how many used, new or refurbished offers exist.
4. **Compare offers.** `/offers` with the same `prid`, `condition` and `sort` (e.g. `price_asc`).
5. **Check a store.** `/store-stock` with `prid` and a `postcode` (or `latitude` + `longitude`) for each nearby store's shelf label.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `site` | all | `fr` (default), `be-fr`, `be-nl`, `pt`, `es`, `ch` |
| `query` | search (required) | Search text (the storefront's language works best), e.g. `iphone 15` |
| `category` | category (required) | A category id as the site writes it (`f7795` product family, `nsh130385` listing, `shi59030` hub; from `/categories`) or a link to that page |
| `deal` | deals (required) | A deal page id (`nsh...` listing or `shi...` hub; `deal_pages` of `/categories`, e.g. `nsh469037`) or a link |
| `sort` | search, category, deals | `relevance` (default), `price_asc`, `price_desc`, `best_sellers`, `rating` |
| `filters` | search, category, deals | Up to 10 facet values from `facets[].values[].filter`, e.g. `21!16181` |
| `page` | search, category, deals | 1-100, 20 products a page |
| `prid` | product, offers, reviews, store-stock | A Fnac product number (`items[].prid`, the digits after `/a` in a product link), e.g. `18573408`. Send `prid` or `url` |
| `url` | product, offers, reviews, store-stock | A product link on any storefront; the link decides the storefront |
| `condition` | offers | `all` (default), `new` or `used` (includes refurbished) |
| `sort` | offers | `relevance` (default), `best_sellers`, `price_asc`, `price_desc`, `seller_rating`, `delivery_time` |
| `page` | offers | 1-50, 10 offers a page |
| `sort` | reviews | `newest` (default), `most_helpful`, `rating_desc`, `rating_asc` |
| `page` | reviews | 1-500, 10 reviews a page |
| `postcode` | store-stock, stores | A postcode of the storefront's country (75001, 1000, 28013, 1200-195, 1201). Send `postcode` or `latitude` + `longitude` |
| `latitude`, `longitude` | store-stock, stores | The point to search around |

## Examples

### Search

`/search` with `{"query": "iphone 15"}` (fnac.com): `total` 11,425, 20 a page. First row, abridged:

```json
{
  "position": 1,
  "prid": "18573408",
  "title": "Apple iPhone 15 6,1\" 5G Double SIM 128 Go Noir",
  "brand": "Apple",
  "price": 809.99,
  "currency": "EUR",
  "strike_price": null,
  "condition": "new",
  "seller": { "name": "FNAC.COM", "type": "fnac", "fulfilled_by_fnac": true },
  "availability_store": "En stock en magasin",
  "delivery_text": "Livraison gratuite",
  "rating": 4.5,
  "review_count": 429,
  "labo_fnac_score": 4,
  "energy_class": "B",
  "marketplace_offers": [{ "label": "Plus d'offres à partir de", "count": null, "min_price": 403.99, "condition": "all" }]
}
```

### One product and its offers

`/product` with `{"prid": "18573408"}`: `ean` 0195949036064, `price` 809.99 sold by Fnac, `eco_part` 3.07 EUR included ("dont 3,07 € d'éco-part deee et 14 € de rcp"), `availability` "Bientôt en stock", in stock in store, free store pickup, `marketplace.offers` "40 occasions dès" 403.99 EUR. `/offers` with `{"prid": "18573408", "sort": "price_asc"}`: 4 pages; the first offer 403.99 EUR, refurbished "Reconditionné - État : Parfait", from a professional seller rated 4.3 (224 reviews), free delivery between 08/12 and 09/12.

### Store stock near a postcode

`/store-stock` with `{"prid": "18573408", "postcode": "69002"}`: 25 stores, `availability_counts` {NoStoreStock 20, NotAvailable 2, Few 1, CandC 2}. Lyon Bellecour (1.66 km): "Indisponible en rayon", free store pickup; Mâcon: "En rayon- Quantité limitée" (Few).

### Deals and reviews

`/deals` with `{"deal": "nsh469037"}`: "Vente Flash Montres & Bracelets connectés", 157 products; one row, as shown by Fnac: an Apple Watch Series 12 at 399 EUR, `strike_price` 449, `discount_text` "Economisez 11%". `/reviews` with `{"prid": "18573408"}`: 4.5 from 429, histogram 5 stars 335, 4 stars 56, 3 stars 15, 2 stars 8, 1 star 15; reviews carry rating, title, text, verified, dates, never a name.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def fnac(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/fnac/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Used or refurbished offers, sorted by price (1 credit)
offers = fnac("offers", {"prid": "18573408", "condition": "used", "sort": "price_asc"})["data"]
print([(o["price"], o["condition_label"], o["seller"]["rating"]) for o in offers["offers"][:3]])

# 2. Which stores near Lyon have it on the shelf (1 credit)
stock = fnac("store-stock", {"prid": "18573408", "postcode": "69002"})["data"]
print([(s["name"], s["stock_label"]) for s in stock["stores"] if s["availability_status"] in ("Few", "InStore", "CandC")])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site`, `host`, `country`, `language` and `currency`, plus `notes`.

- **item** (search, category, deals) - `position`, `prid`, `catalog`, `title`, `url`, `image`, `family`, `brand`, `price`, `currency`, `strike_price`, `discount_text`, `member_offer_text`, `store_pickup_price` {`price`, `label`} (books), `condition` (new, like-new, very-good, good, acceptable), `seller` {`name`, `type` (fnac, professional, other), `fulfilled_by_fnac`}, `availability_online`, `availability_store`, `delivery_text`, `rating`, `review_count`, `labo_fnac_score`, `energy_class`, `promotions[]` {`code`, `text`}, `marketplace_offers[]` {`label`, `count`, `min_price`, `condition`}, `key_specs[]` {`label`, `value`}.
- **lists** (search, category, deals) - `kind` (listing), `title`, `sort`, `filters_requested`, `filters_applied[]` {`facet_id`, `name`, `values`, `labels`}, `page`, `per_page` (20), `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets[]` {`name`, `values[]` {`filter`, `label`, `count`, `selected`, `available`}}, `breadcrumbs[]` {`id`, `name`}. A hub page answers `kind` hub with `items[]` and `listings[]` {`name`, `url`, `id`, `kind`}; a search that lands on one product answers `kind` product with `product`.
- **categories** - `sections[]` {`title`, `groups[]` {`title`, `links[]` {`name`, `url`, `id`, `kind` (listing, hub, other)}}}, `deal_pages[]` {`name`, `id`, `url`, `kind`}, `count`, `link_count`.
- **product** - `prid_requested`, `prid_matches`, `prid`, `title`, `url`, `brand`, `ean`, `sku`, `product_type`, `authors` (books), `images`, `breadcrumbs[]`, `price`, `currency`, `strike_price`, `price_labels`, `eco_part` {`amount`, `text`}, `store_pickup_price`, `condition`, `seller`, `availability` {`status`, `online_text`, `ship_text`, `store_text`, `store_pickup_text`}, `delivery_options[]` {`name`, `price_text`, `date_text`}, `marketplace` {`offers[]` {`label`, `count`, `min_price`, `condition`}, `featured_offers[]` {`seller` {`name`, `rating`, `sales_count`, `name_withheld`}, `condition`, `condition_label`, `price`, `strike_price`, `badge`, `delivery_text`}}, `rating`, `review_count`, `rating_histogram[]` {`stars`, `count`}, `labo_fnac_score`, `energy_class`, `specs[]` {`label`, `value`}, `variants[]` {`name`, `selected`, `options[]` {`label`, `prid`, `url`, `selected`, `available`}}, `promotions`.
- **offers** - `prid`, `product_url`, `condition`, `sort`, `page`, `per_page` (10), `total_pages`, `has_more`, `count`, `conditions[]` {`condition`, `label`, `available`, `selected`}, `offers[]` {`position`, `seller` {`name`, `rating`, `review_count`, `name_withheld`}, `condition` (new, used, refurbished), `condition_label`, `price`, `strike_price`, `badge`, `delivery_text`, `shipping_fee`, `shipping_text`}.
- **reviews** - `prid`, `product_title`, `rating`, `review_count`, `histogram[]` {`stars`, `count`}, `sort`, `page`, `per_page` (10), `total_pages`, `has_more`, `count`, `reviews[]` {`id`, `rating`, `title`, `text`, `verified`, `origin_label`, `posted_date`, `purchase_date`, `trust_status`, `helpful_yes`, `helpful_no`}.
- **store-stock** - `prid`, `latitude`, `longitude`, `postcode`, `count`, `availability_counts`, `stores[]` {the store fields, plus `stock_label`, `availability_status`, `pickup_label`, `can_reserve`}.
- **stores** - `latitude`, `longitude`, `postcode`, `count`, `stores[]` {`store_id`, `name`, `address_lines`, `postcode`, `city`, `latitude`, `longitude`, `distance_text`, `distance_km`, `phone` (store switchboard), `opening_hours_text`, `exceptional_hours_text`, `store_type`, `url`}.

## Guardrails

- Name it "Fnac (the French retailer of electronics, books, music and games)" on first mention.
- Storefront scope: every price and stock label is one storefront's. Name the storefront next to a price; fnac.ch prices are CHF.
- Prices: crossed-out prices, discount texts and member offers are "as shown by Fnac". Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Store stock is a label per store, not a quantity. Never turn "Quantité limitée" into a number.
- No personal names: reviewer names and profile links are never returned, and used-offer seller names are withheld.
- Use: keep any use descriptive - looking up products, offers, reviews and store availability for a shopping decision.
- Links and content: refer to products by name and `prid`; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Fnac's catalogue.
- Terms: Scavio does not store Fnac data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Fnac's terms of use license its site for personal, non-commercial use; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product numbers, store names or stock labels. Only return what the API returned, with the storefront it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `category` or `deal`; neither or both of `prid` and `url`; neither a `postcode` nor `latitude` + `longitude`; `/offers` on `ch` (no marketplace); a `sort` not listed; more than 10 `filters`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown `prid`, category id or postcode.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api).
- `502` and `503` mean Fnac data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- fnac.com pages can take 20-60 seconds. Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.121.0
npm install scavio@0.122.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.fnac.search({ query: "iphone 15" });
const { data: product } = await scavio.fnac.product({ prid: "18573408" });
const { data: offers } = await scavio.fnac.offers({ prid: "18573408", sort: "price_asc" });
const { data: stock } = await scavio.fnac.storeStock({ prid: "18573408", postcode: "69002" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.fnac.search(...)`, `category`, `categories`, `deals`, `product`, `offers`, `reviews`, `store_stock` and `stores`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 9 endpoints as tools: `search_fnac`, `get_fnac_category`, `get_fnac_categories`, `get_fnac_deals`, `get_fnac_product`, `get_fnac_offers`, `get_fnac_reviews`, `get_fnac_store_stock` and `get_fnac_stores`. Fnac is opt-in: add `fnac` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,fnac"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/fnac-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [category](https://scavio.dev/docs/fnac-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [categories](https://scavio.dev/docs/fnac-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [deals](https://scavio.dev/docs/fnac-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [product](https://scavio.dev/docs/fnac-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [offers](https://scavio.dev/docs/fnac-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [reviews](https://scavio.dev/docs/fnac-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [store-stock](https://scavio.dev/docs/fnac-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api), [stores](https://scavio.dev/docs/fnac-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api). Platform page: [scavio.dev/fnac-api](https://scavio.dev/fnac-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=fnac-api).
