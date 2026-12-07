---
name: darty-store-stock-api
description: Darty API for Darty (darty.com, the French electronics and home appliance retailer; France only, EUR) - click and collect per store near a French postcode (one-hour pickup from that store's stock, or the pickup date), prices with the struck-through price, its label (e.g. Prix le plus bas sur 30j) and the promo badge exactly as shown by Darty, every offer of a product (Darty and marketplace sellers, new, refurbished and used), after-purchase and long-term reviews, energy class and durability or repairability index, as darty.com shows them to a visitor who is not signed in (on 2026-12-05 the search "lave linge" matched 1,440 products; an Electrolux washing machine read 399.99 EUR with a struck-through 479.99 EUR "Prix le plus bas sur 30j" and a Bon Plan 17% badge as shown by Darty, 4.6 stars from 1,844 after-purchase reviews, durability index 8.3/10; near postcode 75001 the 5 nearest stores offered pickup from 08/12 at 14:00; an iPhone 16e had 8 offers, 7 of them refurbished) with search, category and Bons Plans listings, categories, one product in full, offers, reviews, store stock, one store, the store directory and search suggestions. 11 endpoints, 1 credit each; offers 2. No unit counts; nothing is reserved.
version: 1.0.0
tags: darty, darty-com, darty-api, darty-prices, darty-store-stock, darty-click-and-collect, darty-stores, darty-reviews, darty-offers, darty-bons-plans, france, french-ecommerce, electronics, home-appliances, appliances, washing-machine, ecommerce, marketplace, marketplace-offers, refurbished, product-search, product-data, product-prices, strike-price, eco-participation, ean, energy-class, durability-index, repairability-index, store-stock, click-and-collect, store-pickup, store-locator, store-hours, reviews, long-term-reviews, search-suggestions, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/darty-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api
---

# Darty Store Stock API - Prices, Offers, Reviews, Click and Collect

Read Darty (darty.com, the French electronics and home appliance retailer): search, category and Bons Plans listings, categories, one product in full, every offer of a product, reviews, click and collect per store near a postcode, one store, the store directory and search box suggestions. All 11 endpoints return structured JSON. Every call costs 1 credit except offers, which costs 2.

**The one fact to get right: store stock means click and collect at one store.** `/store-stock` takes a product `codic` and a French `zip_code` and returns the nearest stores, each with the pickup text as shown ("Retrait en 1h" or "Retrait le 08/12/2026 dès 14:00"), `one_hour_pickup` (true when the item is in that store's own stock), the pickup date and time, and whether the model is on display. No unit counts, and nothing is reserved. Always name the store next to a pickup time.

Five limits shape every answer, so say them plainly:
- **Struck-through prices are as shown by Darty.** `strike_price`, `strike_price_label` (verbatim, e.g. "Prix le plus bas sur 30j"), `strike_price_note` (Darty's explanation) and `promo_badge` (e.g. Bon Plan 17%) are returned exactly as the page shows them; Scavio computes no saving. Report them as "as shown by Darty", never as a real saving.
- **Seller scope.** A product page shows Darty's own offer or a marketplace seller's (`sold_by_darty`, `seller`); `/offers` lists every offer with condition (new, refurbished, used) and seller rating.
- **Two kinds of reviews.** `type` after_purchase (Avis après achat, default) or long_term (Avis longue durée, posted after months of use). Reviewer first names and postcodes are never returned.
- **France only, EUR, French text.**
- **Credits.** 1 credit a call; `/offers` 2. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Darty publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `fnac-api` for Fnac, `cdiscount-prices-api` for Cdiscount, `currys-prices-api` for Currys in the UK.

## When to trigger

Use this skill when the user asks to:
- Check which Darty stores near a French postcode can hand over a product today (one-hour pickup) or on which date
- Search Darty and read prices, struck-through prices and promo badges as shown, energy class and ratings
- Read one Darty product's EAN, model, eco-participation, durability or repairability index, delivery options and specs
- List every offer for a Darty product (Darty and marketplace sellers, new, refurbished or used)
- Read Darty after-purchase or long-term reviews with the recommend percentage and criteria scores
- Browse a Darty category or its Bons Plans page, find Darty stores by region or city, or read one store's hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Darty call costs 1 credit (offers 2), so 50 credits cover 50 calls.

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
| `POST /api/v1/darty/search` | Products for keywords, 30 a page, with sorts, facet filters, struck-through price, energy class and delivery promise | 1 |
| `POST /api/v1/darty/category` | One category's products by category link, 30 a page, with subcategories and facets | 1 |
| `POST /api/v1/darty/categories` | The site plan, or one category's subcategories | 1 |
| `POST /api/v1/darty/deals` | A category's Bons Plans page (products with a promotion running) | 1 |
| `POST /api/v1/darty/product` | One product in full: price, struck-through price, eco-part, seller, delivery, click and collect, other offer, specs | 1 |
| `POST /api/v1/darty/offers` | Every offer of a product (Darty and marketplace; new, refurbished, used) with seller rating and delivery | 2 |
| `POST /api/v1/darty/reviews` | After-purchase or long-term reviews, 20 a page, with criteria scores | 1 |
| `POST /api/v1/darty/store-stock` | Click and collect per store near a French postcode | 1 |
| `POST /api/v1/darty/store` | One store by store code: address, phone, hours, special hours | 1 |
| `POST /api/v1/darty/stores` | The store directory by region, department or city | 1 |
| `POST /api/v1/darty/suggestions` | Search box suggestions: suggested searches and products | 1 |

## Workflow

1. **Find products.** `/search` with `query`, or `/categories` then `/category` with a category link, or `/deals` with the same link for its Bons Plans page.
2. **Read one product.** `/product` with `codic` (`items[].codic`) for price, struck-through price, delivery and click and collect at the default store.
3. **Pickup near the user.** `/store-stock` with `codic` and `zip_code`; then `/store` with a `store_code` for hours.
4. **Offers and reviews.** `/offers` with `codic` for every seller (2 credits); `/reviews` with `codic` and `type`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Search text, as typed in the site's search box, e.g. `lave linge` |
| `query` | suggestions (required) | The start of a search, 2-100 characters, e.g. `dyson` |
| `sort` | search, category, deals | `relevance` (default), `price_asc`, `price_desc`, `rating`, `newest` |
| `page` | search, category, deals | 1-100, 30 products a page |
| `filters` | search | Filters from a previous answer's `facets[].values[].filter`, e.g. `{"m": "SAMSU"}` (brand), `{"cat": "29052"}`, `{"avis": "400"}` |
| `url` | category (required), deals (required), categories | A Darty category link (`.../index.html`), one of its facet or brand pages, or a link from `facets` / `sort_options`. On categories: list that category's subcategories; without it, the site plan |
| `codic` | product, offers (required), reviews (required), store-stock (required) | A Darty product code (`items[].codic`): digits for Darty's own range (e.g. `7460252`), MC + digits for a marketplace listing. On product: send `codic` or `url` |
| `url` | product | A darty.com product link, instead of `codic` |
| `sort` | offers | `relevance` (default), `price_asc`, `price_desc`, `seller_rating`, `delivery` |
| `type` | reviews | `after_purchase` (default) or `long_term` |
| `sort` | reviews | `newest` (default), `oldest`, `rating_desc`, `rating_asc` |
| `page` | reviews | 1-200, 20 reviews a page |
| `zip_code` | store-stock (required) | A French postcode, 5 digits, e.g. `75001` |
| `store_code` | store (required) | A Darty store code (`stores[].store_code` of store-stock), e.g. `907037` |
| `region` | stores | A region slug (`regions[].region`), optionally with a department: `auvergne-rhone-alpes/rhone` |
| `city` | stores | A city slug (`cities[].city` or `top_cities[].city`), e.g. `lyon` |
| `url` | stores | A magasin.darty.com directory link |
| `page` | stores | Page of a region or department, 50 stores a page |

## Examples

### Search

`/search` with `{"query": "lave linge"}`: `total` 1,440, 30 a page. First row, abridged:

```json
{
  "position": 1,
  "codic": "8075859",
  "title": "Proline FP6120A10WH",
  "family": "Lave-linge hublot",
  "seller": "Darty",
  "sold_by_darty": true,
  "price": 229.99,
  "currency": "EUR",
  "strike_price": null,
  "promo_badge": null,
  "rating": 4.7,
  "review_count": 124,
  "energy_class": "A",
  "labels": ["Choix technicien"],
  "delivery": { "promise": "Livré dès le 10/12", "price_text": null, "install": null }
}
```

### One product

`/product` with `{"codic": "7460252"}`: Electrolux EW2F7814FA Top amovible, `ean` 7332543978113, `price` 399.99 with `strike_price` 479.99, `strike_price_label` "Prix le plus bas sur 30j" and `promo_badge` {Bon Plan, 17%} as shown by Darty, "Dont 15,42 € d'éco-part. DEEE", `durability_index` "8,3 /10", `rating` 4.6 from 1,844, delivery "Livré dès demain", click and collect at Darty FORUM "Retrait mardi 08/12 dès 13h".

### Click and collect near a postcode

`/store-stock` with `{"codic": "7460252", "zip_code": "75001"}`: 5 stores. Darty Les Halles (0.2 km): "Retrait le 08/12/2026 dès 14:00", `one_hour_pickup` false, not on display; Darty La Madeleine (1.7 km): "Retrait le 09/12/2026 dès 14:00". `/store` with `{"store_code": "907037"}`: Les Halles, Forum des halles - Niveau 2, 75001 Paris, Monday 10:00 - 20:30.

### Offers, reviews and suggestions

`/offers` with `{"codic": "7916809"}` (Apple iPhone 16e 128 Go): `counts` {all 8, new 1, refurbished 7}; Darty 699.99 EUR new, a marketplace seller 499 EUR "Reconditionné - Parfait". `/reviews` with `{"codic": "7460252"}`: Avis après achat, 4.6 from 1,844, 93% recommend, criteria such as Facilité d'utilisation 5. `/suggestions` with `{"query": "dyson"}`: dyson cheveux, dyson, dyson v8, dyson v15, dyson v12.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def darty(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/darty/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Stores near Lyon that can hand it over within the hour (1 credit)
stock = darty("store-stock", {"codic": "7460252", "zip_code": "69002"})["data"]
for s in stock["stores"]:
    print(s["name"], s["distance_km"], s["pickup_text"], "1h" if s["one_hour_pickup"] else "")

# 2. Long-term reviews, lowest rating first (1 credit)
rev = darty("reviews", {"codic": "7460252", "type": "long_term", "sort": "rating_asc"})["data"]
print(rev["rating"], rev["total"], [(r["rating"], r["title"]) for r in rev["reviews"][:3]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` (darty.com), `country`, `currency` (EUR) and `language`, plus `notes`.

- **item** (search, category, deals) - `position`, `codic`, `title`, `family`, `url`, `image`, `seller`, `sold_by_darty`, `seller_origin`, `condition`, `price`, `currency`, `strike_price`, `strike_price_label`, `strike_price_note`, `promo_badge` {`label`, `discount`}, `rating`, `review_count`, `energy_class`, `labels`, `delivery` {`promise`, `price_text`, `install`}, `commercial_offers`, `all_offers_from`.
- **lists** (search, category, deals) - `sort`, `title`, `page`, `page_size` (30), `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets[]` {`id`, `name`, `values[]` {`name`, `url`, `filter`, `selected`}}; search adds `query` and `filters`; category and deals add `url`, `breadcrumbs[]` {`position`, `name`, `url`} and `subcategories[]` {`name`, `url`}; deals adds `category_url`.
- **categories** - without `url`: `groups[]` {`name`, `links[]` {`name`, `url`}}; with `url`: `title`, `total_products`, `breadcrumbs`, `subcategories[]` {`name`, `url`}.
- **product** - `codic_requested`, `codic`, `ean`, `title`, `model`, `brand`, `family`, `condition`, `url`, `price`, `currency`, the strike fields and `promo_badge`, `amount_saved_text`, `eco_part`, `eco_part_text`, `private_copy_levy`, `private_copy_levy_text`, `availability`, `stock_text`, `seller`, `sold_by_darty`, `seller_rating`, `seller_origin`, `ships_from`, `rating`, `review_count`, `energy_class`, `durability_index`, `repairability_index`, `labels`, `highlights`, `delivery` {`promise`, `options[]` {`type`, `date`, `price_text`}}, `click_and_collect` {`store`, `pickup_text`, `one_hour_pickup`}, `other_offer` {`label`, `price`, `condition`, `saving_text`, `url`}, `all_offers` {`from_price`, `url`}, `commercial_offers`, `specs[]` {`name`, `value`}, `breadcrumbs`, `images`, `offers_url`.
- **offers** - `codic`, `sort`, `title`, `family`, `url`, `product_url`, `counts` {`all`, `new`, `refurbished`, `used`}, `count`, `offers[]` {`position`, `seller`, `seller_id`, `sold_by_darty`, `seller_rating`, `seller_origin`, `condition`, `condition_group` (new, refurbished, used), `description`, `price`, `currency`, the strike fields, `eco_part_text`, `shipped_by`, `services`, `delivery` {`promise`, `price_text`}, `click_and_collect` {`store`, `pickup_text`}, `offer_id`, `offer_codic`, `url`}.
- **reviews** - `codic`, `type`, `sort`, `page`, `page_size` (20), `kind`, `rating`, `total`, `total_pages`, `has_more`, `recommend_percent`, `criteria[]` {`name`, `score`}, `count`, `reviews[]` {`rating`, `title`, `text`, `date`, `date_text`, `purchase_date`, `purchase_channel`, `mastery_level`, `pros`, `cons`}.
- **store-stock** - `codic`, `zip_code`, `count`, `stores[]` {`position`, `store_code`, `name`, `address`, `distance_text`, `distance_km`, `pickup_text`, `one_hour_pickup`, `pickup_date`, `pickup_time`, `model_on_display`, `display_text`}, `more_stores_on_site`, `product_url`.
- **store** - `store_code`, `name`, `address`, `phone` (the line Darty publishes), `phone_text`, `store_page`, `open_now_text`, `hours[]` {`day`, `hours`, `closed`}, `special_hours[]` {`day`, `date`, `hours`, `closed`}, `transit`.
- **stores** - `area`, `url`, `title`, `page`, `page_size`, `total`, `has_more`, `count`, `stores[]` {`position`, `directory_id`, `name`, `address` {`street`, `postal_code`, `city`, `country_code`}, `latitude`, `longitude`, `phone`, `hours[]` {`day`, `open`, `close`}, `status_text`, `store_page`}, `regions`, `departments`, `cities`, `top_cities[]` {`name`, `region` or `city`, `url`}.
- **suggestions** - `query`, `count`, `terms`, `products_count`, `products[]` {`position`, `codic`, `title`, `family`, `url`, `image`, `price`, `currency`, `strike_price`, `strike_price_label`, `strike_price_note`}.

## Guardrails

- Name it "Darty (darty.com, the French electronics and home appliance retailer)" on first mention.
- Store scope: a pickup time belongs to one store. Name the store next to it, and never turn a pickup label into a unit count.
- Prices: struck-through prices, labels and promo badges are "as shown by Darty". Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Seller scope: name the seller next to an offer's price; `sold_by_darty` false means a marketplace seller.
- No personal names: reviewer first names and postcodes are never returned.
- Use: keep any use descriptive - looking up products, offers, reviews and pickup options for a shopping decision.
- Links and content: refer to products by name and `codic`; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Darty's catalogue.
- Terms: Scavio does not store Darty data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Darty's terms cover how its site and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product codes, store codes or pickup times. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `url`, `codic`, `zip_code` or `store_code`; a postcode that is not 5 digits; a filter key not listed; a `sort` or `type` not listed.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product code, category link or store code Darty does not have, or a category without a Bons Plans page.
- A search with no match, or a product with no review of the type asked, answers `200` with `count` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api).
- `502` and `503` mean Darty data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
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
const { data: res } = await scavio.darty.search({ query: "lave linge" });
const { data: product } = await scavio.darty.product({ codic: "7460252" });
const { data: stock } = await scavio.darty.storeStock({ codic: "7460252", zip_code: "75001" });
const { data: offers } = await scavio.darty.offers({ codic: "7916809" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.darty.search(...)`, `category`, `categories`, `deals`, `product`, `offers`, `reviews`, `store_stock`, `store`, `stores` and `suggestions`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 11 endpoints as tools: `search_darty`, `get_darty_category`, `get_darty_categories`, `get_darty_deals`, `get_darty_product`, `get_darty_offers`, `get_darty_reviews`, `get_darty_store_stock`, `get_darty_store`, `get_darty_stores` and `get_darty_suggestions`. Darty is opt-in: add `darty` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,darty"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/darty-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [category](https://scavio.dev/docs/darty-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [categories](https://scavio.dev/docs/darty-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [deals](https://scavio.dev/docs/darty-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [product](https://scavio.dev/docs/darty-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [offers](https://scavio.dev/docs/darty-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [reviews](https://scavio.dev/docs/darty-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [store-stock](https://scavio.dev/docs/darty-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [store](https://scavio.dev/docs/darty-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [stores](https://scavio.dev/docs/darty-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api), [suggestions](https://scavio.dev/docs/darty-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api). Platform page: [scavio.dev/darty-api](https://scavio.dev/darty-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=darty-store-stock-api).
