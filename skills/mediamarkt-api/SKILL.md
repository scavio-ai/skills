---
name: mediamarkt-api
description: MediaMarkt API for MediaMarkt, Saturn and MediaWorld (the European electronics chains; MediaMarkt in Germany, Austria, the Netherlands, Belgium, Switzerland, Spain, Poland, Hungary and Turkey, MediaWorld in Italy, Saturn in Germany; prices in EUR, CHF, PLN, HUF or TRY) - prices with the reference price and its label (UVP in Germany) and the difference exactly as shown by the retailer, EAN, energy label, delivery dates, marketplace and refurbished offers with business seller names, Saturn's price for the same product in Germany, ratings and the first 10 reviews, as each storefront shows them to a visitor who is not signed in (on 2026-12-05 the search "iphone 16" on mediamarkt.de matched 348 products; a Bosch Serie 6 washing machine read 499 EUR with a UVP of 1,179 EUR as shown by MediaMarkt, the same price at Saturn, 4.77 stars from 362 reviews; mediaworld.it listed 157 stores in 17 regions) with search with sorts and filters, category listings, the category navigation, one product in full, deals pages, brand listings, the store directory and one store's address, hours and legal entity. 8 endpoints, 1 credit each; Spain 2. No store stock, no search suggestions, no reviews past the first 10.
version: 1.0.0
tags: mediamarkt, mediamarkt-api, saturn, saturn-de, mediaworld, mediamarkt-prices, mediamarkt-deals, mediamarkt-stores, mediamarkt-marketplace, electronics, consumer-electronics, home-appliances, europe, germany, austria, netherlands, belgium, switzerland, italy, spain, poland, hungary, turkey, ecommerce, product-search, product-data, product-prices, uvp, rrp, strike-price, ean, energy-label, refurbished, marketplace-offers, reviews, ratings, store-locator, store-hours, eur, chf, pln, huf, try, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/mediamarkt-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api
---

# MediaMarkt API - Saturn, MediaWorld Prices, Deals, Stores

Read MediaMarkt, Saturn and MediaWorld (the European electronics chains): search, category listings, the category navigation, one product in full, deals, brand listings, the store directory and one store. All 8 endpoints return structured JSON and cost 1 credit each, 2 in Spain.

**The one fact to get right: every answer belongs to one storefront.** Pick it with `country` (de default, at, nl, be, ch, it, es, pl, hu, tr), `language` where a country has several (Belgium nl or fr, Switzerland de, fr or it) and `site` (mediamarkt, or saturn for Saturn in Germany). Italy is MediaWorld (`country` it). Prices, currency, labels and availability are that storefront's; every answer echoes `country`, `language`, `site`, `storefront`, `host` and `currency`. A link sent as `url` decides the storefront itself.

Five limits shape every answer, so say them plainly:
- **Reference prices are as shown by the retailer.** `price.strike_price` is the reference price with its `type` and the retailer's own `label` (RRP labelled UVP in Germany), and `shown_discount` is the difference as the page shows it; Scavio verifies neither. Report them as "as shown by MediaMarkt" (or Saturn, MediaWorld), never as a real saving.
- **Filters on search only.** A category page does not take filters on request; for a filtered category listing use `/search` with a category value in `filters`. A filter value containing a space cannot be applied and is refused with a `400`.
- **12 a page, 30 pages at most.** A listing serves at most 360 products per filter set (`max_page`).
- **Not available: store stock, search suggestions, reviews past the first 10, price history.** `pickup` is the storefront's overall status only; `/product` carries the first 10 reviews with `reviews_total` and the rating distribution for all.
- **Credits.** 1 credit a call; Spain (`country` es, or a mediamarkt.es link) 2. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

MediaMarkt publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `otto-de-api` for OTTO, `media-expert-api` for Media Expert in Poland, `pccomponentes-prices-api` for PcComponentes.

## When to trigger

Use this skill when the user asks to:
- Search MediaMarkt, Saturn or MediaWorld in a given country and read prices, the UVP or reference price as shown, delivery dates and ratings
- Read one product's EAN, model, energy class and label, specs, documents, marketplace and refurbished offers and first reviews
- Compare a product's price at MediaMarkt and Saturn in Germany, or across MediaMarkt countries
- List a storefront's deals: campaign pages and their product collections, or a search's campaign products
- Browse a category or a brand's products, sorted by price, rating, top sellers or newest
- List a country's MediaMarkt stores, or read one store's address, phone, opening hours, holiday closures and legal entity

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A MediaMarkt call costs 1 credit (Spain 2), so 50 credits cover 50 calls.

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
| `POST /api/v1/mediamarkt/search` | Products for keywords, 12 a page, with sorts, filters, facets, delivery and marketplace seller | 1 (es 2) |
| `POST /api/v1/mediamarkt/category` | One category's products by id or link, 12 a page, sorted | 1 (es 2) |
| `POST /api/v1/mediamarkt/categories` | The storefront's category navigation (categories, campaigns, brands, specials) | 1 (es 2) |
| `POST /api/v1/mediamarkt/product` | One product in full: price, reference price, EAN, energy, specs, documents, offers, sister-chain price, first 10 reviews | 1 (es 2) |
| `POST /api/v1/mediamarkt/deals` | A campaign page with its product collections and promotion tiles, or a search's campaign products | 1 (es 2) |
| `POST /api/v1/mediamarkt/brand` | A brand's page and products, or a search filtered by the brand | 1 (es 2) |
| `POST /api/v1/mediamarkt/stores` | The storefront's store directory by region (every country except Turkey) | 1 (es 2) |
| `POST /api/v1/mediamarkt/store` | One store: address, location, phone, hours, holiday closures, legal entity | 1 (es 2) |

## Workflow

1. **Pick the storefront.** Set `country` (and `language` in Belgium or Switzerland, `site` saturn for Saturn). Keep it on every call.
2. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `category_id`, or `/brand`, or `/deals`.
3. **Narrow.** Send `brand`, `seller`, `campaign`, `refurbished`, `price_min` / `price_max`, or a `facets[].values[].filter` in `filters` to `/search`.
4. **Read one product.** `/product` with `product_id` (`items[].id`) for the reference price, energy data, offers, `other_chain` (Germany) and reviews.
5. **Stores.** `/stores` for the directory, then `/store` with `store` (`stores[].store`).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | all | `de` (default), `at`, `nl`, `be`, `ch`, `it` (MediaWorld), `es`, `pl`, `hu`, `tr` |
| `language` | all | Belgium: `nl` (default) or `fr`. Switzerland: `de` (default), `fr` or `it`. Leave out elsewhere |
| `site` | all | `mediamarkt` (default) or `saturn` (Germany only: same product ids, its own prices and reviews) |
| `query` | search (required), deals, brand | Keywords, 1-120 characters, e.g. `iphone 16`. On deals: with `campaign`, the search to filter. On brand: filter this search by the brand |
| `sort` | search, category, deals, brand | `relevance` (default), `price_asc`, `price_desc`, `rating`, `top_sellers`, `newest` |
| `page` | search, category, deals, brand | 1-30, 12 a page |
| `brand` | search, deals; brand (required) | Brand as the brand facet writes it, e.g. `APPLE`, `BOSCH`. A brand with a space cannot be applied |
| `seller` | search, deals, brand | `mediamarkt` (sold by the store) or `marketplace` (partner sellers; refused in nl, be, ch, it, hu, tr) |
| `campaign` | search, deals, brand | A campaign filter value (field wsvCampaign of a listing's facets), e.g. `Coupon` |
| `refurbished` | search, deals, brand | `true`: refurbished only; `false`: new only (where the storefront shows the filter) |
| `price_min`, `price_max` | search, deals, brand | Price range in the storefront's currency |
| `filters` | search, deals, brand | Up to 10 site filters from `facets[].values[].filter` (field:value), e.g. `marketplace:MediaMarkt` |
| `category_id` | category | A category id (`categories[].category_id`, a facet's `category_id`), e.g. `3`. Send `category_id` or `url` |
| `product_id` | product | A product id (`items[].id`), e.g. `2919001`. Send `product_id` or `url` |
| `url` | category, product, store | A storefront link instead of the id (the link decides the market) |
| `campaign_page` | deals | A campaign page slug (`campaign_pages[].campaign_page`) or link. Default: the storefront's main offers page (Belgium has none: pass one) |
| `brand_page` | brand | Without `query`: a brand page path (`sub_pages[].brand_page`), e.g. `samsung/smartphones`. Default: the brand's main page |
| `store` | store | A store's link name (`stores[].store`), e.g. `jena-city`. Send `store` or `url` |

## Examples

### Search

`/search` with `{"query": "iphone 16"}` (Germany): `total` 348, 12 a page. First row, abridged:

```json
{
  "position": 1,
  "id": "2944270",
  "name": "ISY ISC 1122 MagISY, Backcover, Apple, iPhone 16, Clear Pink",
  "brand": "ISY",
  "ean": "4049011203051",
  "price": { "amount": 5, "currency": "EUR", "strike_price": null, "shown_discount": null, "shipping_cost": 0, "vat_rate": 0.19 },
  "marketplace": false,
  "seller": null,
  "online_status": "AVAILABLE",
  "delivery": { "status": "AVAILABLE_WITHIN_REASONABLE_TIME_FRAME", "earliest": "2026-12-07T07:00:00.000Z", "latest": "2026-12-09T17:00:00.000Z" },
  "rating": { "average": 4.75, "count": 4 }
}
```

### One product

`/product` with `{"product_id": "2919001"}`: BOSCH WGG244ZECO Serie 6 Waschmaschine (9 kg, 1400 U/Min., A), `ean` 4242005456314, `price.amount` 499 with `strike_price` {`amount` 1179, `type` RRP, `label` UVP} and `shown_discount` {680, 57%} as shown by MediaMarkt, shipping 39.90 EUR, an 18-month instalment offer, energy class A with label and datasheet links, a refurbished offer at 399 EUR (condition GOOD), `other_chain` Saturn at 499 EUR, `rating` 4.77 from 362 and the first 10 reviews.

### Deals, stores and one store

`/deals` (Germany, default page `angebote-aktionen`): "Die besten Angebote & Aktionen" with collections such as Cyber Week, Unser Tipp and Wochenend-Knaller. `/stores` with `{"country": "it"}`: 157 MediaWorld stores in 17 regions. `/store` with `{"store": "jena-city"}`: MediaMarkt Jena City, Goethestrasse 3, 07743 Jena, phone, hours Monday 09:00-19:00, `legal_entity` {`company_name` MM Jena City, `vat_id`, `trade_register` {court Amtsgericht Jena}}.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def mediamarkt(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/mediamarkt/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. The same product at MediaMarkt and Saturn in Germany (1 credit each)
for site in ("mediamarkt", "saturn"):
    p = mediamarkt("product", {"product_id": "2919001", "site": site})["data"]
    sp = p["price"]["strike_price"] or {}
    print(site, p["price"]["amount"], p["currency"], sp.get("label"), sp.get("amount"))

# 2. A filtered search in Austria (1 credit)
res = mediamarkt("search", {"query": "waschmaschine", "country": "at", "brand": "BOSCH", "sort": "price_asc"})["data"]
print(res["total"], [(i["name"][:40], i["price"]["amount"]) for i in res["items"][:3]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country`, `language`, `site`, `storefront`, `host` and `currency`, plus `notes`.

- **price** - `amount`, `currency`, `unit_price_text`, `strike_price` {`amount`, `type`, `label`, `description`, `shown_struck`}, `shown_discount` {`amount`, `percent`}, `promo_price`, `member_price` (shown for loyalty members), `shipping_cost`, `vat_rate`, `installment` {`months`, `monthly_rate`, `total_amount`, `interest_effective_pct`, `interest_nominal_pct`}.
- **item** (search, category, deals, brand) - `position`, `id`, `name`, `brand`, `ean`, `price`, `marketplace`, `seller` {`id`, `name`, `rating`} (a partner seller's business name), `online_status`, `buyable`, `delivery` {`status`, `earliest`, `latest`}, `pickup` {`status`}, `energy` {`efficiency_class`, `label_url`, `datasheet_url`}, `refurbished_offer`, `rating` {`average`, `count`}, `highlights[]` {`name`, `value`}, `categories[]` {`category_id`, `name`}, `image`, `url`.
- **lists** (search, category, brand) - `total`, `page`, `per_page` (12), `page_count`, `max_page`, `has_more`, `count`, `sort_applied`, `filters_applied`, `filters_not_applied`, `items[]`, `facets[]` {`name`, `field`, `style`, `values[]` {`label`, `count`, `selected`, `category_id`, `filter`, `applicable`}, `min`, `max`}, `sorts`; search adds `query` and `redirect` {`type`, `path`, `url`, `category_id`} when the storefront sends a query to a category, brand or curated page; category adds `category` {`category_id`, `name`, `url`}.
- **categories** - `count`, `link_count`, `category_count`, `categories[]` {`name`, `kind` (category, campaign, brand, specials, promo_list, other), `category_id`, `url`, `children[]` {`name`, `kind`, `category_id`, `heading`, `url`}}.
- **product** - `id_requested`, `id`, `id_matches`, `name`, `brand`, `ean`, `model`, `manufacturer_part_number`, `product_type`, `categories`, `price`, `marketplace`, `seller`, `online_status`, `buyable`, `delivery`, `pickup`, `energy`, `refurbished_offer`, `offers[]` {`offer_id`, `price`, `condition` (NEW, EXCELLENT, VERY_GOOD, GOOD), `seller` {`id`, `name`, `rating`, `review_count`}, `delivery_cost`, `delivery_earliest`, `delivery_latest`, `best_offer`}, `other_chain` {`chain`, `price`, `url`}, `description_snippet`, `highlights`, `specs[]` {`group`, `items[]` {`name`, `value`, `unit`}}, `documents[]` {`type`, `title`, `url`}, `manufacturer_legal_name`, `variants`, `accessory_ids`, `successor_ids`, `predecessor_ids`, `images`, `rating`, `rating_distribution`, `reviews_total`, `reviews[]` (first 10: `rating`, `title`, `text`, `pros`, `cons`, `date`, `verified_purchaser`, `syndicated`, `source_site`, `locale`, `photos`), `url`.
- **deals** - `mode` (campaign_page or campaign_filter), `campaign_page`, `title`, `count`, `item_count`, `collections[]` {`title`, `total`, `count`, `url`, `campaign_page`, `items[]`} (up to 6 products each), `promotions[]` {`title`, `text`, `labels`, `kind`, `campaign_page`, `category_id`, `url`}, `campaign_pages[]` {`name`, `campaign_page`, `url`}. With `campaign` and `query`: the search answer.
- **brand** - with `query`: the search answer (`mode` brand_filter). Without: `brand`, `brand_page`, `title`, `sub_pages[]` {`name`, `brand_page`, `url`} and the page's product listing when it has one.
- **stores** - `count`, `region_count`, `regions[]` {`region`, `count`}, `stores[]` {`store`, `name`, `region`, `url`}.
- **store** - `store_requested`, `id`, `store`, `name`, `short_name`, `state`, `region`, `address` {`name`, `street`, `house_number`, `zip`, `city`, `state`, `country`}, `location` {`lat`, `lng`}, `phone`, `timezone`, `utc_offset_minutes`, `hours[]` {`day`, `open`, `close`}, `holiday_closures[]` {`date`, `day`, `open`, `close`, `closed_all_day`, `description`}, `special_hours`, `legal_entity` {`company_name`, `vat_id`, `trade_register` {`court`, `number`}}, `url`.

## Guardrails

- Name it "MediaMarkt (the European electronics chain)" on first mention, and Saturn or MediaWorld by name when the answer is theirs.
- Storefront scope: every price is one storefront's, in its currency. Name the country (and Saturn or MediaWorld) next to a price; convert nothing unless the user asks, and say when you do.
- Prices: reference prices, UVP and shown discounts are "as shown by MediaMarkt" (or Saturn, MediaWorld). Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Not available: stock per store or postcode, search suggestions, reviews past the first 10, price history, Portugal, Sweden and Luxembourg. Say so when asked.
- No personal names: reviewer names, a store's e-mail and its managing directors are never returned. Seller names are business names.
- Use: keep any use descriptive - looking up products, prices, offers and stores for a shopping decision.
- Links and content: refer to products by name and id; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild the retailer's catalogue.
- Terms: Scavio does not store MediaMarkt data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. The storefronts' terms cover how their sites and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, category ids or store names. Only return what the API returned, with the storefront it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query` or `brand`; neither id nor `url`; a `language` the country does not have; `site` saturn outside Germany; a filter value with a space; `seller` marketplace where the storefront does not allow it; filters sent to `/category`; `sort` or `page` on a brand page without `query`; `/stores` in Turkey (its stores are on an interactive map only); a `page` past 30.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, category, brand page, campaign page or store.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api).
- `502` and `503` mean the storefront's data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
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
const { data: res } = await scavio.mediamarkt.search({ query: "iphone 16", country: "de" });
const { data: product } = await scavio.mediamarkt.product({ product_id: "2919001", site: "saturn" });
const { data: deals } = await scavio.mediamarkt.deals({ country: "nl" });
const { data: store } = await scavio.mediamarkt.store({ store: "jena-city" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.mediamarkt.search(...)`, `category`, `categories`, `product`, `deals`, `brand`, `stores` and `store`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_mediamarkt`, `get_mediamarkt_category`, `get_mediamarkt_categories`, `get_mediamarkt_product`, `get_mediamarkt_deals`, `get_mediamarkt_brand`, `get_mediamarkt_stores` and `get_mediamarkt_store`. MediaMarkt is opt-in: add `mediamarkt` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,mediamarkt"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/mediamarkt-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api), [category](https://scavio.dev/docs/mediamarkt-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api), [categories](https://scavio.dev/docs/mediamarkt-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api), [product](https://scavio.dev/docs/mediamarkt-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api), [deals](https://scavio.dev/docs/mediamarkt-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api), [brand](https://scavio.dev/docs/mediamarkt-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api), [stores](https://scavio.dev/docs/mediamarkt-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api), [store](https://scavio.dev/docs/mediamarkt-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api). Platform page: [scavio.dev/mediamarkt-api](https://scavio.dev/mediamarkt-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=mediamarkt-api).
