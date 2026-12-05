---
name: vestiaire-collective-api
description: Vestiaire Collective API for Vestiaire Collective (vestiairecollective.com, the pre-owned luxury fashion resale marketplace; one global catalogue, 16 buyer countries, 12 currencies, 10 site languages) - what a pre-owned designer piece is listed at on Vestiaire Collective, as shown by Vestiaire Collective to a visitor who is not signed in - the price, the seller's own earlier price (struck through on the page, never a retail price), the site's price-drop figure, condition, measurements and the item's authentication line as the page shows it (on 2026-12-05 a Chanel Timeless/Classique leather crossbody bag in good condition, item 74535422, read USD 987 against the seller's earlier USD 1,313 for a buyer in the US and EUR 1,133 against EUR 1,507 for a buyer in Italy; the search "hermes birkin" showed 689 sold listings) with keyword search with Vestiaire Collective's own filters (designer, model, category, condition, colour, material, size, item location, seller badge, vintage, price bucket, price drop), sorted by relevance, newest or price; the sold listings the site still shows; one item in full; a seller's public stats and listings; the designer directory; one designer's listings; the category tree with counts; one category's listings; search suggestions. 10 endpoints, 1 credit each; category by catalog page path 2. No price history, no seller reviews (none public), no similar items.
version: 1.0.0
tags: vestiaire-collective, vestiaire, vestiairecollective-com, vestiaire-collective-api, vestiaire-api, vestiaire-prices, vestiaire-sold, vestiaire-sold-listings, vestiaire-search, vestiaire-designers, vestiaire-categories, vestiaire-sellers, pre-owned-luxury, preowned-fashion, second-hand-luxury, luxury-resale, resale, resale-prices, designer-bags, designer-fashion, luxury-fashion, handbags, vintage-fashion, sold-listings, condition, price-drop, multi-country, multi-currency, marketplace, fashion-api, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/vestiaire-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api
---

# Vestiaire Collective API - Search, Sold Listings, Product, Seller

Read Vestiaire Collective (vestiairecollective.com, the pre-owned luxury fashion resale marketplace): keyword search with the site's own filters, the sold listings it still shows, one item in full, a seller's public stats and listings, the designer directory, one designer's listings, the category tree, one category's listings and search suggestions, for a buyer in any of 16 countries. All 10 endpoints return structured JSON and cost 1 credit each; `/category` by catalog page path costs 2.

**The job this skill is for: what a pre-owned designer piece is listed at on Vestiaire Collective, in the buyer's country and currency.** Every listing row carries `price` {`amount`, `currency`, `formatted`}, `original_price` (the seller's own earlier price), `price_drop_percent`, the designer, the model, the item's country, `listed_at` and the seller's id and badge. `/product` adds the condition, measurements, the seller's description, the authentication line the page shows, and the seller's public stats.

Six limits shape every answer, so say them plainly:
- **Prices are as shown by Vestiaire Collective.** `price`, `original_price` and `price_drop_percent` are the site's own figures; Scavio computes no saving. Report them as "as shown by Vestiaire Collective", with the buyer country, the currency and the `fetched_at` time.
- **`original_price` is the seller's own earlier price, never a retail price.** It is the price the seller first asked, struck through on the page after a price cut. Call it "the seller's earlier price", never "retail", "RRP" or "list price".
- **The buyer country sets the item page price.** `country` (default `US`) is the buyer's country; `currency` and `language` default to what a buyer there sees. On listings the price converts by currency and the ranking puts local items first; on `/product` the price also depends on the buyer country: item 74535422 read USD 987 (seller's earlier USD 1,313) for a US buyer and EUR 1,133 (EUR 1,507) for a buyer in Italy. Every answer echoes `market` {`country`, `currency`, `language`}.
- **Sold listings are a partial record.** `/sold` and `/seller-listings` with `status: "sold"` return the sold listings Vestiaire Collective still shows; a seller's profile can count more sales than are listed. The price is the listing's last price as shown; the sale date is `/product`'s `sold_at`.
- **Search depth is capped by the site.** `total` stops at 10,000 (`total_capped` true), and results are served only up to offset 1,000 ((page - 1) x limit), so about 1,050 results are reachable per query; narrow with filters for more. Prices filter by the site's three buckets only (`0-100`, `100-500`, `500+` in the market currency); there is no exact minimum or maximum.
- **Authentication is the site's own line, as shown.** `authentication` {`included`, `title`, `text`, `tag`, `status`} is the block the item page shows (an included inspection, or an option offered at checkout). Quote it as Vestiaire Collective shows it; it is never a claim by Scavio or by you about the item.

Not available: price history (the site shows none), seller reviews (none public), similar items, campaign pages (use `price_drop_min`), the price breakdown or fees, CNY prices. This API cannot buy, make an offer, like an item or manage an account.

Vestiaire Collective publishes no public API. This skill reads the public pages on request instead, with no account.

See also: `ssense-api`, `saks-fifth-avenue-api` and `nordstrom-product-data` for new designer fashion prices; `poshmark-api`, `depop-api`, `vinted-api`, `thredup-api` and `mercari-api` for other second-hand fashion marketplaces; `goat-sneaker-prices-api` and `stockx-market-data-api` for sneaker resale prices.

## When to trigger

Use this skill when the user asks to:
- Check what a pre-owned designer bag, shoe or garment is listed at on Vestiaire Collective, with the seller's earlier price and the condition, as shown by Vestiaire Collective
- Search Vestiaire Collective by keywords, designer, model, category, condition, colour, material, size, item location, vintage or price bucket
- See the sold listings Vestiaire Collective still shows for a designer, a model or a search
- Read one Vestiaire Collective item in full: condition, measurements, description, where it ships from and its authentication line
- Compare one item's price for buyers in different countries and currencies
- Look up a Vestiaire Collective seller's public stats (items sold and listed, recent sales history, badges) or browse their listings
- Find a designer's id in the designer directory, browse one designer's listings, or list the category tree with the site's counts
- Get the search suggestions Vestiaire Collective shows for the start of a query

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Vestiaire Collective call costs 1 credit (2 for a category by catalog page path), so 50 credits cover 50 searches or item reads.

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
| `POST /api/v1/vestiaire/search` | Listings for keywords and / or filters, for sale (default), sold or all, sorted by relevance, newest or price, with the listing's facets, price range and suggested refinements | 1 |
| `POST /api/v1/vestiaire/sold` | The sold listings Vestiaire Collective still shows for keywords and / or filters (a partial record) | 1 |
| `POST /api/v1/vestiaire/product` | One item by id or link, priced for the buyer country: price, seller's earlier price, condition, size, measurements, designer, model, colour, material, category, description, ships from, authentication line, seller stats, `sold_at` | 1 |
| `POST /api/v1/vestiaire/seller` | A seller's public profile: country, segment (C2C / B2C), badges, items sold and listed, followers, ships within, on vacation | 1 |
| `POST /api/v1/vestiaire/seller-listings` | A seller's listings, for sale (default) or sold, newest first by default | 1 |
| `POST /api/v1/vestiaire/brands` | The designer directory (about 13,700 designers) with ids, optionally filtered by name | 1 |
| `POST /api/v1/vestiaire/brand` | One designer's listings by `brand_id` | 1 |
| `POST /api/v1/vestiaire/categories` | The category tree (universe, top category, category, subcategory) with ids and the site's counts, in the market language | 1 |
| `POST /api/v1/vestiaire/category` | One category's listings by category ids (1 credit) or by a catalog page path such as `/women-bags/chanel/` (2 credits) | 1; by path 2 |
| `POST /api/v1/vestiaire/suggestions` | The search suggestions the site shows for the start of a query | 1 |

## Workflow

1. **Pick the market.** Send `country` (the buyer country) on every call; `currency` and `language` default to what a buyer there sees. Without it the answer is for a US buyer in US dollars.
2. **Find items.** `/search` with `query`, or with filters alone. Each row carries `id` (the input of `/product`), `brand.id`, `model.id` and `seller.id`. To narrow, read the answer's `facets[]`: each facet names the `filter` it feeds and its `values[].value`.
3. **Read one item.** `/product` with `id` for the buyer-country price, the condition, the measurements, the authentication line and the seller's stats.
4. **Sold listings.** `/sold` with the same query and filters; for a sale date, read the item with `/product` (`sold_at`).
5. **Browse.** `/brands` (with `query`) for a designer id, then `/brand`; `/categories` for category ids, then `/category`; `/seller` and `/seller-listings` with `items[].seller.id`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, sold (required unless a filter is set); suggestions (required); brands (name filter) | Keywords as typed in the search box, 1-200 characters (suggestions and brands: 1-100), e.g. `chanel bag` |
| `id` | product | A Vestiaire Collective item id (`items[].id`, digits, e.g. `74535422`) |
| `url` | product | A vestiairecollective.com item link (ending in `-<id>.shtml`), instead of `id` (send one of the two, not both) |
| `seller_id` | seller, seller-listings (required); search, sold, brand, category (filter) | A seller id (`items[].seller.id`, digits) or a vestiairecollective.com `/profile/<id>/` link |
| `status` | seller-listings | `for_sale` (default) or `sold` |
| `brand_id` | brand (required, one id); search, sold, category, seller-listings (filter, up to 10) | Designer ids (`brands[].id`, e.g. `50` Chanel) |
| `path` | category | A catalog page path or link (category and / or designer pages, e.g. `/women-bags/chanel/`, `/men-shoes/`), instead of category ids: 2 credits, and the ids it stands for come back as `resolved_filters` |
| `top_category_id`, `category_id`, `subcategory_id` | category (one of them, or `path`); listings (filter) | Category ids from `/categories` (e.g. `5` women's bags, `59` handbags, `203` crossbody bags), up to 10 each |
| `availability` | search, brand, category | `for_sale` (default), `sold` or `all` |
| `sort` | every listing endpoint | `relevance` (default), `newest` (listing date), `price_asc` or `price_desc` |
| `model_id` | listings (filter) | Model ids (`items[].model.id`, e.g. `7597` Timeless/Classique), up to 10 |
| `universe` | listings (filter); categories, suggestions | `women`, `men` or `kids` |
| `condition` | listings (filter) | `never_worn_with_tag`, `never_worn`, `very_good`, `good`, `fair` (the site's own condition grades) |
| `color_id`, `material_id` | listings (filter) | Ids from the listing's facets (e.g. colour `14` black, material `3` leather) |
| `size` | listings (filter) | Values from the size facets, `"<group>:<id>"` (e.g. `"size3:6#33"`) |
| `item_country` | listings (filter) | Where the item is located, 2-letter codes (e.g. `FR`) |
| `seller_badge` | listings (filter) | `trusted` or `expert` (the site's seller badges) |
| `vintage`, `direct_shipping` | listings (filter) | `true`: items the site marks as vintage / eligible for direct shipping from the seller |
| `price_range` | listings (filter) | The site's price buckets in the market currency: `0-100`, `100-500`, `500+` |
| `price_drop_min` | listings (filter) | `20`, `30`, `40` or `50`: the price is at least this % below the seller's own earlier price |
| `feed` | listings (filter) | A curated feed the home page lists: `vintage`, `we_love`, `new_items_for_you`, `trendy_items` |
| `page` | listing endpoints | 1-based; (page - 1) x limit must be at most 1,000 |
| `limit` | listing endpoints | Results per page, 1-60 (default 48) |
| `country` | every endpoint | The buyer country (default `US`): US, GB, FR, DE, IT, ES, NL, SE, DK, CH, KR, HK, JP, SG, AU, CA (`UK` is read as GB) |
| `currency` | every endpoint | USD, EUR, GBP, HKD, KRW, CHF, SEK, AUD, JPY, CAD, SGD, DKK; default: the buyer country's |
| `language` | every endpoint | Language of names, conditions and categories: `en`, `us` (English for the United States), `fr`, `de`, `es`, `it`, `nl`, `sv`, `ko`, `zh-HK`; default: the buyer country's |

"Listings" above means search, sold, brand, category and seller-listings. The filters take ids, so read them from `/brands`, `/categories` or a listing's `facets[]` first.

## Examples

### Search

`/search` with `{"query": "chanel bag", "limit": 12}`: US buyer, USD, `total` 10,000 with `total_capped` true, `price_stats` {min 105, max 95,300}, refinements such as "chanel bag vintage" and "chanel bag mini". First row, abridged, as shown by Vestiaire Collective:

```json
{
  "position": 1,
  "id": "74620257",
  "name": "Boy leather mini bag",
  "brand": { "id": "50", "name": "Chanel" },
  "model": { "id": "4", "name": "Boy" },
  "price": { "amount": 663, "currency": "USD", "formatted": "$663" },
  "original_price": null,
  "price_drop_percent": null,
  "sold": false,
  "size": null,
  "colors": ["Black"],
  "item_country": "US",
  "likes": 21,
  "universe": "women",
  "listed_at": "2026-12-04T20:18:29.000Z",
  "vintage": false,
  "direct_shipping_eligible": true,
  "seller": { "id": "37774690", "rating_badge": null, "official_store": false }
}
```

### Product

`/product` with `{"id": "74535422"}`: a Chanel Timeless/Classique leather crossbody bag, condition "Good condition", ships from the United States. Abridged, as shown by Vestiaire Collective for a US buyer:

```json
{
  "market": { "country": "US", "currency": "USD", "language": "us" },
  "id": "74535422",
  "name": "Timeless/Classique leather crossbody bag",
  "price": { "amount": 987, "currency": "USD", "formatted": "$987" },
  "original_price": { "amount": 1313, "currency": "USD", "formatted": "$1,313" },
  "sold": false,
  "sold_at": null,
  "available": true,
  "condition": { "id": "4", "key": "good", "name": "Good condition" },
  "measurements": [{ "name": "Width", "value": "7.3" }, { "name": "Height", "value": "4" }, { "name": "Depth", "value": "1.2" }],
  "unit": "in",
  "brand": { "id": "50", "name": "Chanel" },
  "model": { "id": "7597", "name": "Timeless/Classique" },
  "subcategory": { "id": "203", "name": "Crossbody bags" },
  "ships_from": "United States",
  "authentication": { "included": false, "title": null, "text": null, "tag": null, "status": "Add Authentication & Quality Control at checkout" },
  "seller": {
    "id": "12682332",
    "country_iso": "US",
    "segment": "C2C",
    "business": false,
    "rating_badge": "Common",
    "products_sold": 149,
    "products_listed": 45,
    "sales_history": { "sold": 163, "shipped": 156, "cancelled": 7, "from": "2026-06-05T00:00:00.000Z", "to": "2026-12-05T00:00:00.000Z" },
    "ships_within": "Usually ships in 1-2 days"
  }
}
```

The seller here is a private (C2C) seller, so no name, username or picture is returned.

### Sold, seller, designers, categories and suggestions

`/sold` with `{"query": "hermes birkin", "limit": 12}`: `total` 689 sold listings still shown; first a Hermès Birkin 25 leather bag at USD 16,903 (the listing's last price as shown), located in Cyprus, seller badge Trusted. `/seller` with `{"seller_id": "19199976"}`: a business (B2C) seller in Germany with badges direct-shipping and pro, 14,231 items sold, 7,277 listed, 25,235 followers, ships within 1-2 days; `/seller-listings` for the same id: `total` 7,203, newest first. `/brands` with `{"query": "chanel"}`: 3 of 13,694 designers, among them Chanel (id 50); `/brand` with `{"brand_id": "50"}`: `total` 10,000 (capped), prices from USD 34 to USD 173,080. `/categories` with `{"universe": "women"}`: Women (359,868 listings, for sale and sold) with 5 top categories, 52 categories and 144 subcategories, e.g. Bags (top_category_id 5, 96,955). `/category` with `{"category_id": "59"}` (Handbags): `total` 10,000 (capped), first a Fendi Baguette Chain leather handbag at USD 398. `/suggestions` with `{"query": "birk"}`: 10 suggestions, from "birkin" and "birkin 25" to "birkenstock".

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def vestiaire(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/vestiaire/{endpoint}", headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. Search for a buyer in France, euros, French names (1 credit)
item = vestiaire("search", {"query": "chanel bag", "country": "FR", "condition": "very_good"})["data"]["items"][0]

# 2. Read the item for the same buyer (1 credit)
p = vestiaire("product", {"id": item["id"], "country": "FR"})["data"]
print(p["name"], p["price"]["formatted"], p["original_price"], p["condition"]["name"])
print(p["authentication"]["status"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `market` {`country`, `currency`, `language`}; most carry `notes`.

- **listing row** (search, sold, brand, category, seller-listings) - `position`, `id`, `name`, `brand` {`id`, `name`}, `model` {`id`, `name`}, `url`, `price` {`amount`, `currency`, `formatted`}, `original_price`, `price_drop_percent`, `sold`, `size`, `colors`, `item_country` (where the item is), `likes`, `universe`, `listed_at`, `image`, `images`, `vintage`, `we_love`, `exceptional_piece`, `direct_shipping_eligible`, `seller` {`id`, `rating_badge` (Trusted / Expert as the site shows), `official_store`, `shop_name` for official stores only}.
- **listings** - the inputs echoed (`query`, `brand`, `seller_id` and `status`, `path` and `resolved_filters`), `sort`, `availability`, `filters`, `total` (capped at 10,000), `total_capped`, `page`, `limit`, `offset`, `has_more`, `count`, `items[]`, `price_stats` {`min`, `max`}, `facets[]` {`filter` (the input it feeds), `field`, `values[]` {`value`, `name`, `count`, `parent_id`}}, `refinements[]` {`label`, `query`}.
- **product** - `requested_id`, `id`, `name`, `url`, `price`, `original_price`, `sold`, `sold_at`, `reserved`, `available`, `make_an_offer`, `likes`, `condition` {`id`, `key`, `name`}, `size` {`size`, `standard`}, `measurements[]` {`name`, `value`}, `measurements_text`, `unit`, `brand`, `model`, `color`, `material`, `universe`, `top_category`, `category`, `subcategory` (each {`id`, `name`}), `description` (the seller's text as shown, up to 2,000 characters), `description_language`, `description_translated`, `images`, `flags`, `listed_at`, `ships_from`, `buyable`, `authentication` {`included`, `title`, `text`, `tag`, `status`}, `seller` {`id`, `profile_url`, `country_iso`, `segment`, `business`, `badges`, `rating_badge`, `products_sold`, `products_listed`, `sales_history` {`sold`, `shipped`, `cancelled`, `from`, `to`} (the last 6 months as shown), `ships_within`, `on_vacation`; `shop_name` and `username` for business sellers only}.
- **seller** - `id`, `profile_url`, `country_iso`, `segment` (C2C / B2C), `business`, `badges`, `rating_badge`, `products_sold`, `products_listed`, `followers`, `ships_within`, `on_vacation`; `shop_name` and `username` for business sellers only.
- **brands** - `query`, `total`, `count`, `brands[]` {`id` (the input of brand and `brand_id`), `name`, `slug`, `url`}.
- **categories** - `universe`, `universes[]` {`universe`, `universe_id`, `name`, `count`, `top_categories[]` {`top_category_id`, `name`, `count`, `categories[]` {`category_id`, `name`, `count`, `subcategories[]` {`subcategory_id`, `name`, `count`}}}}, `top_category_count`, `category_count`, `subcategory_count`. `count` is the number of listings the site counts (for sale and sold), not a stock figure.
- **suggestions** - `query`, `universe`, `count`, `suggestions[]` {`text`, `type`}, `brands`.

## Guardrails

- Name it "Vestiaire Collective (vestiairecollective.com, the pre-owned luxury fashion resale marketplace)" on first mention, and name the buyer country and currency with every price.
- Prices: price, the seller's earlier price and the price-drop figure are "as shown by Vestiaire Collective" for one buyer country, at the `fetched_at` time. Never compute a saving of your own and attribute it to the site; if you convert a currency, say so, with the rate and its date.
- `original_price` is the seller's own earlier price. Never call it a retail price, a list price or the price the item sells for new.
- Sold listings: say they are the sold listings the site still shows, a partial record, and that the price is the listing's last price as shown.
- Authentication: quote the `authentication` block as the page shows it. Never state or imply that an item is genuine, inspected or approved; that is the site's process, described by the site.
- Condition, measurements and description are the seller's listing as shown; say so, and do not restate them as facts you checked.
- Sellers: refer to sellers by seller id. Private (C2C) sellers come back without name, username or picture; do not try to find out who they are. A business seller's shop name may be used as returned.
- Totals: when `total_capped` is true, say the site counted at least 10,000 and do not estimate a larger number.
- Use: keep every use descriptive - answering the user's question about a listing, a price, a designer or a seller at the moment they ask. Vestiaire Collective's terms (article 9) bar automated data gathering from the site to train third-party AI models or to build databases: do not use this skill for that, and do not store the answers to build a collection of listings.
- Links and content: refer to items by designer, name and item id; do not republish the site's photos or sellers' descriptions.
- Terms: Scavio does not store Vestiaire Collective data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Vestiaire Collective's terms of use cover how its service and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, conditions, designers, categories, sellers or item ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `query` and no filter on search or sold; both `id` and `url`, or neither, on product; an id that is not digits; a link that is not a Vestiaire Collective item, profile or catalog page; a `country`, `currency` (CNY included: the site shows no CNY prices) or `language` not in the lists; a `page` past offset 1,000; more than one `brand_id` on brand; both `path` and category ids, or neither, on category; a `condition`, `price_range`, `price_drop_min`, `seller_badge` or `feed` not listed; `availability` sent on sold or seller-listings (the endpoint sets it).
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown item id (it may have been removed), an unknown seller id, a designer with no listings, a `path` that is not a catalog page or a category with no listings, a `/brands` name filter with no match.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api).
- `502` and `503` mean Vestiaire Collective data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A search with no match returns an empty `items` list, not an error.
- Calls usually answer in 1-5 seconds; `/brands` reads the whole designer directory and takes several seconds. Allow a client timeout of at least 60 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.vestiaire.search({ query: "chanel bag", country: "GB" });
const { data: item } = await scavio.vestiaire.product({ id: "74535422", country: "IT" });
const { data: sold } = await scavio.vestiaire.sold({ query: "hermes birkin" });
const { data: chanel } = await scavio.vestiaire.brand({ brand_id: "50", sort: "newest" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.vestiaire.search(...)`, `sold`, `product`, `seller`, `seller_listings`, `brands`, `brand`, `categories`, `category` and `suggestions`, with the same parameter names as keyword arguments (in JavaScript, `sellerListings`).

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_vestiaire`, `get_vestiaire_sold`, `get_vestiaire_product`, `get_vestiaire_seller`, `get_vestiaire_seller_listings`, `get_vestiaire_brands`, `get_vestiaire_brand`, `get_vestiaire_categories`, `get_vestiaire_category` and `get_vestiaire_suggestions`. Vestiaire Collective is opt-in: add `vestiaire` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,vestiaire"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/vestiaire-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [sold](https://scavio.dev/docs/vestiaire-sold?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [product](https://scavio.dev/docs/vestiaire-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [seller](https://scavio.dev/docs/vestiaire-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [seller listings](https://scavio.dev/docs/vestiaire-seller-listings?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [brands](https://scavio.dev/docs/vestiaire-brands?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [brand](https://scavio.dev/docs/vestiaire-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [categories](https://scavio.dev/docs/vestiaire-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [category](https://scavio.dev/docs/vestiaire-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api), [suggestions](https://scavio.dev/docs/vestiaire-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api). Platform page: [scavio.dev/vestiaire-api](https://scavio.dev/vestiaire-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=vestiaire-collective-api).
