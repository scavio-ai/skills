---
name: marktplaats-api
description: Marktplaats API for Marktplaats (marktplaats.nl, the Netherlands' largest classifieds marketplace) plus its Belgian sites 2dehands.be (Dutch) and 2ememain.be (French), in EUR - live ads with their asking price and price type, condition, delivery options and costs, city, bids (amounts and times only), views and favourites, business sellers' names and ratings, and the asking-price range of similar live ads, as the sites show them to a visitor who is not signed in (on 2026-12-05 the search "iphone 13" on marktplaats.nl returned 5,172 ads; an iPhone 13 Pro Max ad asked 299 EUR with bidding open, 4 bids up to 245 EUR, 76 views and 8 favourites, pickup or parcel delivery from 4.29 EUR; Batavus women's bikes listed 2,946 ads at an average asking price of 215.55 EUR; the price guide for "playstation 5" put similar live ads in three asking-price bands averaging 233, 721 and 1,083 EUR) with search (keywords, top-level category, condition, facet values, price range, postcode and radius, five sorts), a subcategory's listing page, one ad in full, one seller, a seller's live ads, the category tree with live counts, search suggestions and the price guide (marktplaats.nl only). 8 endpoints, 1 credit each; seller-listings past page 1 up to 2. Private sellers' names, bidders and contact details are never returned; asking prices only, never sold prices.
version: 1.0.0
tags: marktplaats, marktplaats-nl, marktplaats-api, 2dehands, 2dehands-be, 2ememain, 2ememain-be, classifieds, classified-ads, second-hand, tweedehands, used-goods, marketplace, netherlands, dutch, belgium, flemish, french, listings, asking-price, price-guide, bids, sellers, business-sellers, seller-ratings, delivery-options, shipping-costs, categories, search-suggestions, bikes, fietsen, phones, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/marktplaats-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api
---

# Marktplaats API - 2dehands, 2ememain Listings, Sellers, Price Guide

Read Marktplaats (marktplaats.nl, the Netherlands' largest classifieds marketplace) and its Belgian sites 2dehands.be and 2ememain.be: search live ads, a subcategory's listing page, one ad, one seller, a seller's live ads, the category tree, search suggestions and the price guide. All 8 endpoints return structured JSON and cost 1 credit each (seller-listings past page 1 up to 2).

**The one fact to get right: these are asking prices of live ads.** `price` is what the seller asks, with `price_type` (fixed, min_bid, fast_bid, see_description, free). Sold listings and sold prices are not shown on the sites. The price guide gives the asking-price bands of similar live ads on marktplaats.nl - never call it a sold price or a market value.

Five limits shape every answer, so say them plainly:
- **Pick the site.** `site` marktplaats.nl (default; Netherlands, Dutch), 2dehands.be (Belgium, Dutch) or 2ememain.be (Belgium, French), all EUR. A link decides the site. Labels (conditions, categories, dates) come in the site's language.
- **Privacy.** Private sellers' names, bidders, contact details, coordinates and licence plates are never returned. A business seller's name and rating are returned; its address, phone, email and chamber-of-commerce number are not. Phone numbers, emails and plates are removed from ad descriptions.
- **Paid placements are flagged.** `paid_placement` and `placement` (top_ad, day_topper, top_block) mark ads that paid to appear; say so when ranking results.
- **Depth.** 30 ads a page, at most 167 pages per search; browse has no sort or distance (search takes them, by top-level category).
- **Credits.** 1 credit a call; `/seller-listings` page 2 and later 2 when the link sent does not carry the seller's current link name, else 1. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Marktplaats has a partner API that needs registration and approval. This skill reads the public pages on request instead, with no account.

See also: `olx-api` for OLX Europe, `vinted-api` for Vinted, `bol-com-api` for bol.com.

## When to trigger

Use this skill when the user asks to:
- Search Marktplaats, 2dehands or 2ememain ads by keywords, category, condition, asking price or distance from a postcode
- Read one ad: asking price, bids, condition, delivery options and costs, views, favourites, city
- See the asking-price range of similar live ads for an item on marktplaats.nl before buying or selling
- Look up a business seller's rating and live ads, or a private seller's rating and member-since
- Browse a subcategory with one facet (e.g. a bike brand) and read its average asking price
- Get the category tree with live counts or the search box's suggestions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Marktplaats call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/marktplaats/search` | Live ads for keywords and/or a top-level category, 30 a page, with filters, five sorts and facet counts | 1 |
| `POST /api/v1/marktplaats/browse` | A subcategory's listing page with one facet value, keywords and paging, plus its average asking price | 1 |
| `POST /api/v1/marktplaats/listing` | One ad in full: asking price, bids, views, favourites, delivery options, attributes, seller type | 1 |
| `POST /api/v1/marktplaats/seller` | One seller: type, business name (business only), member since, rating, review count, city, live ads count | 1 |
| `POST /api/v1/marktplaats/seller-listings` | A seller's live ads, 30 a page | 1; page 2+ up to 2 |
| `POST /api/v1/marktplaats/categories` | Top-level categories, or one category's subcategories with live counts | 1 |
| `POST /api/v1/marktplaats/suggestions` | The search box's suggestions for typed text, each with its category | 1 |
| `POST /api/v1/marktplaats/price-guide` | The asking-price bands (low, mid, high) of similar live ads, marktplaats.nl only | 1 |

## Workflow

1. **Narrow the search.** `/suggestions` with `prefix`, `/categories` for ids and keys.
2. **Search.** `/search` with `query` and/or `category_id`, plus `condition`, `price_min`, `price_max`, `postcode` with `distance_km`, `attribute_ids` from `facets`, and `sort`. Or `/browse` with a `category` and `subcategory` key and one `filter_value_id`.
3. **Read one ad.** `/listing` with an `id` (`items[].id`, m or a followed by digits).
4. **Read the seller.** `/seller` with `items[].seller.id`; `/seller-listings` for its live ads.
5. **Gauge asking prices.** `/price-guide` with `query` on marktplaats.nl.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `site` | every endpoint | `marktplaats.nl` (default), `2dehands.be` or `2ememain.be`. price-guide: marktplaats.nl only |
| `query` | search | Keywords, e.g. `iphone 13`. `query` or `category_id` is required |
| `category_id` | search | A top-level category id (`categories[].id`, e.g. `820` Telecommunicatie). For a subcategory use browse |
| `condition` | search | `new`, `refurbished`, `as_good_as_new`, `used` or `not_working` |
| `attribute_ids` | search | Up to 10 facet value ids from `facets[].values[].id` (e.g. `34` = shipping offered) |
| `price_min`, `price_max` | search | Asking-price range in euros |
| `postcode`, `distance_km` | search | A postcode in the site's country (NL `1234AB`, BE `1234`) with a radius of 1-250 km; send both |
| `sort` | search | `relevance`, `newest`, `oldest`, `price_asc` or `price_desc`. Without it: the site's own order |
| `page` | search, browse, seller-listings | 1-167, 30 a page |
| `category` | browse (required) | A top-level category key (`categories[].key`, e.g. `fietsen-en-brommers`), in the site's language |
| `subcategory` | browse (required) | A subcategory key of that category (e.g. `fietsen-dames-damesfietsen`) |
| `filter_value_id` | browse | One facet value id of the subcategory (e.g. `3408` = Batavus) |
| `query` | browse | Keywords within the subcategory |
| `id` | listing | A listing id (`items[].id`, e.g. `m2473524999`). Send `id` or `url` |
| `url` | listing | An ad link from one of the three sites (the link decides the site) |
| `seller_id` | seller, seller-listings | A seller id (`items[].seller.id`, e.g. `19190757`). Send `seller_id` or `url` |
| `url` | seller, seller-listings | A seller link (/u/<name>/<id>/) from one of the three sites |
| `category_id` | categories | A top-level category id: its subcategories with live counts. Without it: the top-level categories |
| `prefix` | suggestions (required) | What a visitor has typed, e.g. `fatb` |
| `query` | price-guide (required) | What to price, e.g. `playstation 5` |

## Examples

### One ad

`/listing` with `{"id": "m2473524999"}`, abridged (bids are amounts and times only, never who bid):

```json
{
  "id": "m2473524999",
  "title": "iPhone 13 Pro Max zo goed als nieuw",
  "price": 299,
  "price_type": "min_bid",
  "currency": "EUR",
  "condition": "refurbished",
  "bidding": {
    "enabled": true,
    "bid_count": 4,
    "bids": [{ "amount": 245, "placed_at": "2026-12-05T09:23:52Z" }, { "amount": 225, "placed_at": "2026-12-04T23:04:07Z" }]
  },
  "views": 76,
  "favorites": 8,
  "posted_at": "2026-12-04T19:33:27Z",
  "shipping": { "delivery": "Ophalen", "options": [{ "method": "Stuur naar afhaalpunt", "carrier": "dhl-nl", "price": 4.29 }, { "method": "Thuis laten bezorgen", "carrier": "postnl", "price": 6.69 }] },
  "location": { "city": "Hoensbroek", "country": "Nederland" },
  "seller": { "id": 20965736, "type": "private", "business_name": null, "member_for_years": 12 }
}
```

### Search, browse, price guide

`/search` with `{"query": "iphone 13", "sort": "newest"}`: `total` 5,172, `max_page` 167; the first row was a paid `day_topper` placement. `/search` with `{"query": "velo", "site": "2ememain.be"}`: 33,049 ads, labels in French. `/browse` with `{"category": "fietsen-en-brommers", "subcategory": "fietsen-dames-damesfietsen", "filter_value_id": 3408}`: 2,946 Batavus women's bikes, `stats.average_asking_price` 215.55. `/price-guide` with `{"query": "playstation 5"}`: low 12-500 EUR (average 233.04, 123 similar ads), mid 525-850 (720.81, 261), high 875-1,400 (1,083.38, 92) - asking prices of live ads.

### A business seller

`/seller` with `{"seller_id": "19190757"}`: 020-Fietsen BV, `type` business, member since 2013, `rating` 4.6 from 21 reviews, Amsterdam, `verified` true, 52 live ads (`/seller-listings` pages through them).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def marktplaats(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/marktplaats/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Used bikes near Utrecht, lowest asking price first (1 credit)
res = marktplaats("search", {"query": "gazelle", "condition": "used", "postcode": "3511AB", "distance_km": 10, "sort": "price_asc"})["data"]
for ad in res["items"][:5]:
    print(ad["id"], ad["title"], ad["price"], ad["price_type"], ad["city"], ad["distance_km"], ad["paid_placement"])

# 2. One ad in full (1 credit)
ad = marktplaats("listing", {"id": res["items"][0]["id"]})["data"]
print(ad["price"], ad["bidding"], ad["shipping"]["options"])

# 3. Asking-price bands for similar ads (1 credit, marktplaats.nl only)
guide = marktplaats("price-guide", {"query": "gazelle"})["data"]
print([(b["band"], b["min_price"], b["max_price"], b["average_price"]) for b in guide["bands"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site`, `country`, `language` and `currency` (EUR), plus `notes`.

- **ad card** (search, browse, seller-listings) - `position`, `id`, `title`, `description_snippet`, `price`, `price_type`, `currency`, `condition`, `delivery`, `attributes[]` {`key`, `value`}, `city`, `country`, `distance_km` (with a postcode), `posted_label` (as the site writes it), `image`, `image_count`, `category_id`, `l1_category_id`, `reserved`, `paid_placement`, `placement`, `seller` {`id`, `type` (business, else null), `business_name` (business only), `verified`}, `url`.
- **search** - `query`, `suggested_query`, `category_id`, `sort`, `page`, `per_page`, `total`, `max_page`, `has_more`, `count`, `items[]`, `paid_placements` (the paid block above the results, page 1), `facets[]` {`id`, `key`, `label`, `values[]` {`id`, `key`, `label`, `count`, `selected`}}, `categories[]` {`id`, `key`, `name`, `parent_id`, `count`, `selected`}, `price_filter`, `filters_applied`.
- **browse** - `category`, `subcategory`, `filter_value_id`, `filter_applied`, `query`, `page`, `per_page`, `total`, `max_page`, `has_more`, `count`, `items[]`, `paid_placements`, `stats` {`total`, `average_asking_price`, `top_facets`}, `facets`, `categories`.
- **listing** - `id_requested`, `id_matches`, `id`, `title`, `description` (phone numbers, emails and plates removed), `description_truncated`, `price`, `price_type`, `currency`, `condition`, `ad_type`, `bidding` {`enabled`, `minimum_next_bid`, `bid_count`, `bids[]` {`amount`, `placed_at`}}, `views`, `favorites`, `posted_at`, `reserved`, `buy_it_now`, `buyer_protection`, `category` {`id`, `name`, `full_name`, `parent_id`, `parent_name`}, `attributes[]` {`label`, `value`}, `vehicle` (cars: make, model, trim, year, mileage_km, fuel, transmission, body_type, power_hp, apk_expiry ...; never the plate), `shipping` {`delivery`, `options[]` {`method`, `option`, `size_limit`, `carrier`, `price`, `price_text`}, `labels`}, `location` {`city`, `country`}, `seller` {`id`, `type` (private or business), `business_name`, `member_for_years`, `member_for_text`}, `images`, `image_count`, `url`.
- **seller** - `seller_id_requested`, `id`, `type`, `business_name` (business only), `member_since`, `member_for_text`, `rating`, `review_count`, `city`, `city_source` (profile or listings), `verified`, `url` (business only), `listings_total`.
- **seller-listings** - `seller` {`id`, `type`, `business_name`}, `page`, `per_page`, `total`, `max_page`, `has_more`, `count`, `items[]`.
- **categories** - `category_id`, `parent`, `total`, `count`, `categories[]` {`id`, `key`, `name`, `parent_id`, `count`}. Ids are the same on all three sites; keys and names are in each site's language.
- **suggestions** - `prefix`, `count`, `suggestions[]` {`position`, `text`, `category_id`, `category_name`, `parent_id`, `parent_name`}.
- **price-guide** - `query`, `total_results`, `count`, `bands[]` {`band` (low, mid, high), `label`, `min_price`, `max_price`, `average_price`, `similar_ads_count`}.

## Guardrails

- Name it "Marktplaats (the Netherlands' largest classifieds marketplace) plus its Belgian sites 2dehands and 2ememain" on first mention, and say which site an ad is from.
- Prices: say "asking price" and the `price_type`. The price guide is the asking-price range of similar live ads; never call it a sold price, a market value or what an item is worth. Give the `fetched_at` time.
- People: never name or try to identify a private seller or a bidder; refer to a private seller as "a private seller". Business sellers may be named by their business name.
- Paid placements: say when an ad in a ranking is a paid placement.
- Scope: answer the user's question with the ads it needs, one request at a time. Do not offer bulk exports, watch every listing in a category, or build a database or copy of Marktplaats' ads.
- Links and content: refer to ads by title and id; do not republish ad photos or full descriptions.
- Not covered: sold listings, contact details, messaging, bidding, buying, review texts.
- Terms: Scavio does not store Marktplaats data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Marktplaats' terms claim a database right in its collection of ads and limit the use of advertisers' personal data; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, ad ids, seller ids or bands. Only return what the API returned, with its site.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: neither `query` nor `category_id` on search, `price_min` above `price_max`, `postcode` without `distance_km` (or the reverse), `sort` or distance on browse, a Belgian site on price-guide.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a sold or removed ad, an unknown seller, an unknown category key.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api).
- `502` and `503` mean Marktplaats data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Allow a client timeout of at least 120 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.120.0
npm install scavio@0.121.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.marktplaats.search({ query: "iphone 13", sort: "newest" });
const { data: ad } = await scavio.marktplaats.listing({ id: "m2473524999" });
const { data: ads } = await scavio.marktplaats.sellerListings({ seller_id: "19190757" });
const { data: guide } = await scavio.marktplaats.priceGuide({ query: "playstation 5" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.marktplaats.search(...)`, `browse`, `listing`, `seller`, `seller_listings`, `categories`, `suggestions` and `price_guide`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_marktplaats`, `browse_marktplaats`, `get_marktplaats_listing`, `get_marktplaats_seller`, `get_marktplaats_seller_listings`, `get_marktplaats_categories`, `get_marktplaats_suggestions` and `get_marktplaats_price_guide`. Marktplaats is opt-in: add `marktplaats` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.122.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,marktplaats"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/marktplaats-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api), [browse](https://scavio.dev/docs/marktplaats-browse?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api), [listing](https://scavio.dev/docs/marktplaats-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api), [seller](https://scavio.dev/docs/marktplaats-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api), [seller-listings](https://scavio.dev/docs/marktplaats-seller-listings?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api), [categories](https://scavio.dev/docs/marktplaats-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api), [suggestions](https://scavio.dev/docs/marktplaats-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api), [price-guide](https://scavio.dev/docs/marktplaats-price-guide?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api). Platform page: [scavio.dev/marktplaats-api](https://scavio.dev/marktplaats-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=marktplaats-api).
