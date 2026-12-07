---
name: currys-prices-api
description: Currys API for Currys (currys.co.uk, the UK electronics retailer, GBP, and Currys Ireland, currys.ie, EUR) - prices with the was price and save text verbatim as shown by Currys, including the date window Currys prints for the was price, offers and cashback texts, delivery rates, care plans, energy class, specs, ratings with star counts and review text, the stores near a point with hours and services, as each site shows them to a visitor who is not signed in (on 2026-12-05 the search "samsung galaxy buds" on currys.co.uk matched 315 products; Samsung Galaxy Buds3 FE read £99 with "Was £129.00 (from 28/10/26 to 18/11/26)" and "Save £30.00" as shown by Currys; a JVC 40-inch Roku TV read £169, 4.6 stars from 33 reviews, energy class E; 9 stores were listed near central Manchester) with search with sorts and filters, category, brand and deal listings, one product in full, customer reviews, the stores near a point, search box suggestions and the category menu. 7 endpoints, 1 credit each; search 2. No delivery by postcode and no store stock or click and collect.
version: 1.0.0
tags: currys, currys-co-uk, currys-ie, currys-api, currys-prices, currys-deals, currys-was-price, currys-reviews, currys-stores, uk, ireland, uk-electronics, electronics, consumer-electronics, home-appliances, tvs, laptops, ecommerce, product-search, product-data, product-prices, was-price, save-text, cashback, care-plans, ean, energy-class, specs, reviews, ratings, store-locator, store-hours, search-suggestions, gbp, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/currys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api
---

# Currys Prices API - UK and Ireland Prices, Was Prices, Reviews, Stores

Read Currys (currys.co.uk, the UK electronics retailer, and currys.ie): search, category, brand and deal listings, one product in full, customer reviews, the stores near a point, search box suggestions and the category menu. All 7 endpoints return structured JSON. Every call costs 1 credit except search, which costs 2.

**The one fact to get right: a Currys was price comes with its own date window.** `was_price_text` and `save_text` are verbatim as shown by Currys, and the was price text carries the reference period Currys prints, e.g. "Was £129.00 (from 28/10/26 to 18/11/26)". `was_price` is the number from that text. Quote the text with its dates; never present a was price without them, and never call the difference a real saving.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by Currys.** `price` is the selling price the page shows; offers, cashback and monthly credit texts are returned verbatim. Scavio computes no saving.
- **Two markets.** `country` gb (currys.co.uk, GBP, default) or ie (currys.ie, EUR). A link sent as `url` decides the market itself.
- **No delivery by postcode, no store stock.** Delivery options by postcode and store stock or click and collect are not available. `/product` gives the delivery rates and whether delivery and collection are offered at all.
- **Stores take coordinates.** `/stores` takes `lat` and `lng`, not a postcode.
- **Credits.** 1 credit a call; `/search` 2. `credits_used` in the response is the truth. A not-found (`404`) is charged 1 credit; a refused input (`400`) and a failed call (`502`, `503`) are not.

Currys publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `argos-stock-checker-api` for Argos, `jb-hi-fi-prices-api` for JB Hi-Fi, `darty-store-stock-api` for Darty in France.

## When to trigger

Use this skill when the user asks to:
- Search Currys in the UK or Ireland and read prices, was prices with their date windows and save texts as shown by Currys, and ratings
- Read one Currys product's EAN, product code, delivery rates, return days, care plans, installation options, energy class and full specs
- Filter a Currys listing by brand, type, minimum rating, price range or any facet Currys lists
- Read a Currys category, a brand page or a deals page (e.g. Epic Deals)
- Read Currys customer reviews, newest or by rating, with the star counts and attribute ratings
- Find the Currys stores near a point with today's hours and services, or read the search box suggestions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Currys call costs 1 credit (search 2), so 50 credits cover 25 searches.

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
| `POST /api/v1/currys/search` | Products for keywords, 20, 30 or 50 a page, with sorts, filters, facets, was price and save text as shown | 2 |
| `POST /api/v1/currys/category` | A category, brand or deals listing by path or link, with the same sorts and filters | 1 |
| `POST /api/v1/currys/product` | One product in full: price, was price, offers, delivery rates, returns, care plans, variants, specs | 1 |
| `POST /api/v1/currys/reviews` | One product's customer reviews with star counts and attribute ratings | 1 |
| `POST /api/v1/currys/stores` | Currys stores near a point (lat / lng), nearest first, with hours and services | 1 |
| `POST /api/v1/currys/suggestions` | The search box suggestions: categories, products and pages | 1 |
| `POST /api/v1/currys/categories` | The category menu with listing paths | 1 |

## Workflow

1. **Pick the market.** `country` gb or ie on every call (or send a link).
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `path`. A term Currys sends to a category page comes back as that category's listing with `redirected_to_category`.
3. **Narrow.** `brand`, `type`, `min_rating`, `price_min` / `price_max` from the facets, or other facets as `{param, value}` in `filters`.
4. **Read one product.** `/product` with `id` (`items[].id`, 8 digits); `/reviews` with the same `id`.
5. **Stores.** `/stores` with `lat` and `lng`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | all | `gb` (default, currys.co.uk, GBP) or `ie` (currys.ie, EUR) |
| `query` | search (required) | Keywords, 1-100 characters, e.g. `samsung galaxy buds` |
| `query` | suggestions (required) | What a visitor has typed, 1-60 characters, e.g. `iphone` |
| `category` | category (required) | A listing path (`groups[].categories[].path` of `/categories`, or a browse-by-category facet value), e.g. `/computing/laptops/laptops`, or a Currys listing link. Brand pages (`/tv-and-audio/televisions/tvs/sony`) and deal pages (`/epic-deals/tvs-epic-deals`) work too |
| `sort` | search, category | `best_match`, `price_asc`, `price_desc`, `rating`, `newest`. Without it: the site's own order |
| `page` | search, category | 1-200 |
| `page_size` | search, category | 20 (default), 30 or 50 |
| `brand` | search, category | A brand as the brand facet writes it, e.g. `SAMSUNG` |
| `type` | search, category | A product type as the type facet writes it, e.g. `Smart TVs` |
| `min_rating` | search, category | 1-5: customer rating of at least this many stars |
| `price_min`, `price_max` | search, category | Price range in GBP or EUR |
| `filters` | search, category | Other facet values as `{param, value}` from `facets[].param` and `values[].value`, e.g. `{"param": "searchFilter14", "value": "8 kg"}`; one value per facet, at most 6 |
| `id` | product, reviews | An 8-digit Currys product id (`items[].id`), e.g. `10274386`. Send `id` or `url` |
| `url` | product, reviews | A currys.co.uk or currys.ie product link, instead of `id` |
| `sort` | reviews | `newest` (default), `highest_rating`, `lowest_rating` |
| `page`, `page_size` | reviews | Page 1-500; 20 (default) or 50 reviews a page |
| `lat`, `lng` | stores (required) | Latitude and longitude in decimal degrees, e.g. `53.4794`, `-2.2453` |

## Examples

### Search

`/search` with `{"query": "samsung galaxy buds"}`: `total` 315, 20 a page. First row, abridged:

```json
{
  "position": 1,
  "id": "10299058",
  "name": "SAMSUNG Galaxy Buds4 Pro Wireless Bluetooth Noise-Cancelling Earbuds - Black",
  "brand": "SAMSUNG",
  "ean": "8806097984818",
  "price": 219,
  "price_text": "£219.00",
  "currency": "GBP",
  "was_price_text": null,
  "save_text": null,
  "rating": 4.8,
  "review_count": 1171,
  "offer": "Claim up to £50 cashback on Selected Samsung Galaxy Buds.",
  "delivery_available": true,
  "collection_available": true,
  "condition": "new"
}
```

A row further down, as shown by Currys: SAMSUNG Galaxy Buds3 FE at £99, `was_price_text` "Was £129.00 (from 28/10/26 to 18/11/26)", `save_text` "Save £30.00".

### One product and its reviews

`/product` with `{"id": "10274386"}`: JVC LT-40CR350 40" Roku Smart Full HD LED TV with Freely, `ean` 4975769485176, `price` 169, `was_price_text` "Was £219.99 (from 06/05/26 to 29/09/26)", `save_text` "Save £50.99", in stock, delivery £3.99 (free over £40 for small items), 30-day returns, care plans from £1.50 a month, energy class E. `/reviews` with the same id: 4.6 from 33, star counts 5: 23, 4: 8, 3: 1, 1: 1, "Value for money" 4.6; reviews carry rating, text, date, verified purchase and helpful votes, never a name.

### Stores and suggestions

`/stores` with `{"lat": 53.4794, "lng": -2.2453}`: 9 stores; nearest Manchester Arndale, 93 Arndale Centre, M4 2HU, 0.3 miles, "Open 09:00 - 20:00". `/suggestions` with `{"query": "iphone"}`: categories (Phones) and products such as APPLE iPhone 17 - 256 GB at £899.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def currys(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/currys/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Laptops under £600 rated 4 stars or more, sorted by price from low to high (1 credit)
res = currys("category", {"category": "/computing/laptops/laptops", "price_max": 600, "min_rating": 4, "sort": "price_asc"})["data"]
for i in res["items"][:5]:
    print(i["id"], i["name"][:50], i["price_text"], i["was_price_text"])

# 2. The same product in Ireland (1 credit)
p = currys("product", {"id": "10274386", "country": "ie"})["data"]
print(p["price"], p["currency"], p["was_price_text"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country`, `site` and `currency`, plus `notes`.

- **item** (search, category) - `position`, `id`, `name`, `brand`, `product_code`, `ean`, `price`, `price_text`, `currency`, `save_text`, `was_price_text`, `was_price`, `monthly_credit_text`, `rating`, `review_count`, `key_features[]` {`name`, `value`}, `offer`, `more_offers`, `energy_class`, `energy_label_url`, `product_fiche_url`, `delivery_available`, `collection_available`, `category_path`, `condition` (new or refurbished), `condition_grade`, `image`, `url`.
- **lists** (search, category) - `sort`, `filters`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets[]` {`key`, `label`, `param`, `values[]` {`label`, `value`, `count`, `selected`}}; search adds `query`, `options_applied` and `redirected_to_category` {`path`, `name`, `category_id`}; category adds `category` {`path`, `name`, `category_id`, `url`}.
- **product** - `id_requested`, `id_matches`, `id`, `product_code`, `name`, `brand`, `ean`, `category_id`, the price fields, `monthly_credit_text`, `offers`, `availability`, `delivery_methods`, `delivery_available`, `collection_available`, `delivery_rates[]` {`label`, `price`}, `return_days`, `condition`, `condition_grade`, `rating`, `review_count`, `energy_class`, `energy_label_url`, `product_fiche_url`, `care_plans[]` {`name`, `price`}, `installation_options[]` {`name`, `price`, `price_text`}, `variants[]` {`id`, `name`, `size`, `color`, `price`, `url`}, `varies_by`, `specifications[]` {`group`, `items[]` {`name`, `value`}}, `images`, `breadcrumbs`, `url`.
- **reviews** - `product_id`, `sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `summary` {`average_rating`, `review_count`, `star_counts`, `attribute_ratings`}, `reviews[]` {`id`, `rating`, `text`, `created_at`, `helpful_votes`, `verified_purchase`, `attribute_ratings[]` {`name`, `rating`, `max`}, `product_name`, `locale`, `source`}.
- **stores** - `lat`, `lng`, `site_radius`, `count`, `stores[]` {`position`, `id`, `name`, `address` {`line1`, `line2`, `city`, `postcode`, `country`}, `latitude`, `longitude`, `distance_miles`, `today_hours`, `hours`, `services`, `closure_dates`, `collection_only`, `url`}.
- **suggestions** - `query`, `count`, `categories[]` {`name`, `url`, `path`}, `products[]` {`position`, `id`, `name`, `price`, `price_text`, `currency`, `rating`, `review_count`, `condition`, `condition_grade`, `image`, `url`}, `pages[]` {`title`, `url`}.
- **categories** - `count`, `groups[]` {`key`, `name`, `path`, `url`, `categories[]` {`name`, `id`, `path`, `url`, `children`}}.

## Guardrails

- Name it "Currys (currys.co.uk, the UK electronics retailer)" on first mention, and Currys Ireland for currys.ie.
- Prices: was prices, save texts, offers and cashback are "as shown by Currys", quoted with the date window Currys prints. Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Not available: delivery options by postcode, store stock, click and collect, price history. Say so when asked; do not infer stock from `collection_available`.
- No personal names: reviewer names and locations are never returned.
- Use: keep any use descriptive - looking up products, prices, reviews and stores for a shopping decision.
- Links and content: refer to products by name and id; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Currys' catalogue.
- Terms: Scavio does not store Currys data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Currys' terms include a reservation against text and data mining and automated extraction of its content; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids or store names. Only return what the API returned, with the market it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `category`, `lat` or `lng`; neither `id` nor `url`; a `sort` not listed; a `page_size` other than 20, 30 or 50; more than 6 `filters`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged 1 credit: an unknown product id, or a path that is not a product listing.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api).
- `502` and `503` mean Currys data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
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
const { data: res } = await scavio.currys.search({ query: "samsung galaxy buds" });
const { data: product } = await scavio.currys.product({ id: "10274386" });
const { data: reviews } = await scavio.currys.reviews({ id: "10274386", sort: "lowest_rating" });
const { data: stores } = await scavio.currys.stores({ lat: 53.4794, lng: -2.2453 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.currys.search(...)`, `category`, `product`, `reviews`, `stores`, `suggestions` and `categories`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_currys`, `get_currys_category`, `get_currys_product`, `get_currys_reviews`, `get_currys_stores`, `get_currys_suggestions` and `get_currys_categories`. Currys is opt-in: add `currys` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,currys"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/currys-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api), [category](https://scavio.dev/docs/currys-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api), [product](https://scavio.dev/docs/currys-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api), [reviews](https://scavio.dev/docs/currys-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api), [stores](https://scavio.dev/docs/currys-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api), [suggestions](https://scavio.dev/docs/currys-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api), [categories](https://scavio.dev/docs/currys-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api). Platform page: [scavio.dev/currys-api](https://scavio.dev/currys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=currys-prices-api).
