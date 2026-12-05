---
name: sainsburys-grocery-prices-api
description: Sainsbury's API for Sainsbury's (sainsburys.co.uk, one of the UK's largest supermarket chains; GBP) - what a product costs in the online shop without a Nectar card, its Nectar Price with the non-Nectar price and the offer's start and end dates exactly as shown by Sainsbury's, multibuy offers and their product lists, the unit price, ingredients, nutrition and reviews, as the shop shows them to a visitor who is not signed in (on 2026-12-05 the search "semi skimmed milk" matched 29 products, Sainsbury's British Semi Skimmed Milk SO Organic 2.27L at GBP 2.55, 1.12 a litre, rated 4.53 from 285; Nescafe Gold Blend Intense 190g read GBP 8.35 without Nectar and a GBP 6 Nectar Price from 2026-11-25 to 2026-12-15 as shown by Sainsbury's; the offer "Buy any 2 for GBP 9.00 with Nectar" listed 12 products; 425 stores lay within 15 miles of Westminster) with search (four sorts, brand and offers filters), one product in full, its reviews (10 a page with quality and value ratings), the category tree (2,417 nodes), a category's products, offers by promotion, search or category, the supermarkets and Local stores near a latitude and longitude, one store with its facilities and in-store Argos or cafe, and the trending searches. 9 endpoints, 1 credit each. National online price, with no store prices, no search suggestions; stores take a point, not a postcode.
version: 1.0.0
tags: sainsburys, sainsbury, sainsburys-co-uk, sainsburys-api, sainsburys-groceries, sainsburys-prices, nectar, nectar-prices, sainsburys-nectar, sainsburys-offers, sainsburys-multibuy, sainsburys-stores, sainsburys-local, sainsburys-reviews, uk-supermarket, uk-grocery, supermarket, grocery, grocery-prices, grocery-api, unit-price, multibuy, offers, nutrition, ingredients, allergy-advice, ean, barcode, product-reviews, store-locator, store-hours, trending-searches, gbp, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/sainsburys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api
---

# Sainsbury's Grocery Prices API - Nectar Prices, Offers, Reviews, Stores

Read Sainsbury's (sainsburys.co.uk, one of the UK's largest supermarket chains) online groceries and store locator: search, one product in full, its reviews, the category tree, a category's products, offers, the stores near a point, one store and the trending searches. All 9 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: two prices, and they are told apart.** `price` is the price without a Nectar card. A single-item Nectar Price sits in `nectar` {`price`, `unit_price`, `non_nectar_price`, `non_nectar_unit_price`, `offer`, `promotion_id`, `start`, `end`}, exactly as Sainsbury's shows it; it needs a Nectar card. Nectar multibuys ("Buy any 2 for £9.00 with Nectar") sit in `promotions[]` with their dates, and `price` stays the single-unit price. Always say which price you quote.

Five limits shape every answer, so say them plainly:
- **Offers and was prices are as shown by Sainsbury's.** `nectar`, `was_price` (an earlier price shown beside a price reduction) and `promotions[]` are returned as the shop shows them; Scavio computes no saving. Report them as "as shown by Sainsbury's", never as a real or true saving or the lowest price.
- **National online price.** Sainsbury's online price is the same across the UK: no store or postcode prices.
- **Stores take a point.** `/stores` needs `lat` and `lng`; there is no postcode input. Geocode the place first, or use a known point.
- **Not available.** Search suggestions, store stock and delivery slots.
- **Credits.** Every call costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Sainsbury's publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `tesco-grocery-prices-api` and `asda-grocery-prices-api` for the other UK supermarkets, `argos-stock-checker-api` for Argos.

## When to trigger

Use this skill when the user asks to:
- Look up what a Sainsbury's product costs online, with and without a Nectar card, and the unit price
- List the products in a Sainsbury's offer (a Nectar multibuy), or the products on offer for a search or a category
- Read one product's ingredients, allergy advice, nutrition, origin, storage and reviews
- Browse the Sainsbury's category tree or one category's products, sorted by price or rating
- Find Sainsbury's supermarkets and Local stores near a point, with hours, facilities and in-store Argos or cafe
- See what shoppers are searching for on Sainsbury's right now

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Sainsbury's call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/sainsburys/search` | Products for a search, 30, 60 or 90 a page, four sorts, brand and offers filters, facet counts | 1 |
| `POST /api/v1/sainsburys/product` | One product in full: price, Nectar Price with dates, offers, ingredients, allergy advice, nutrition, origin | 1 |
| `POST /api/v1/sainsburys/reviews` | A product's reviews, 10 a page, newest first, with quality and value ratings | 1 |
| `POST /api/v1/sainsburys/categories` | The whole grocery category tree | 1 |
| `POST /api/v1/sainsburys/category` | One category's products by id or link, with sort and paging | 1 |
| `POST /api/v1/sainsburys/offers` | One offer's products by promotion id, or the products on offer for a search or a category | 1 |
| `POST /api/v1/sainsburys/stores` | Supermarkets and Local stores within 15 miles of a point, 25 a page, nearest first | 1 |
| `POST /api/v1/sainsburys/store` | One store by code or link: hours, holiday hours, facilities, stores inside it | 1 |
| `POST /api/v1/sainsburys/trending` | The searches Sainsbury's lists as trending now | 1 |

## Workflow

1. **Find products.** `/search` with `query` (add `offers_only: true` for offers), or `/categories` then `/category` with a `category_id`. Each row carries `product_uid` and `slug`.
2. **Read one product.** `/product` with `slug` (or `product_uid`, or `url`) for the Nectar Price, dates and details; `/reviews` for its reviews.
3. **Read an offer.** `/offers` with a `promotion_id` from `promotions[]` for every product a multibuy covers; or with `query` or `category` and `nectar_only` for what is on offer.
4. **Find stores.** `/stores` with `lat` and `lng`; `/store` with a `code` for its facilities and the stores inside it.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Search text, as typed in the site's search box, e.g. `semi skimmed milk` |
| `slug` | product, reviews | The product link's last part (`items[].slug`, e.g. `sainsburys-british-semi-skimmed-milk-2-27l-4-pint`). Send one of `slug`, `product_uid` or `url` |
| `product_uid` | product, reviews | A Sainsbury's product id (`items[].product_uid`, e.g. `357937`) |
| `url` | product, reviews | A sainsburys.co.uk/gol-ui/product/<slug> link |
| `category` | category (required), offers | A category id (`categories[].category_id`, e.g. `1019342` Fresh milk) or a category link ending in /c:<id> |
| `promotion_id` | offers | A promotion id (`items[].promotions[].promotion_id`, e.g. `10779119`) or its promo-lister link. Send one of `promotion_id`, `query` or `category` |
| `query` | offers | The products on offer for a search |
| `nectar_only` | offers | `true`: keep the rows with a Nectar Price or a Nectar offer |
| `brand` | search | One brand as the Brand facet lists it, e.g. `Warburtons` |
| `offers_only` | search | `true`: products on offer (the site's Offers & Nectar Prices filter) |
| `sort` | search, category, offers | `relevance` (default), `price_asc`, `price_desc` or `rating` |
| `page_size` | search, category, offers | 30 (default), 60 or 90 |
| `page` | search, category, offers | Page (default 1, up to 200) |
| `page` | reviews | Review page, 10 a page (default 1) |
| `lat`, `lng` | stores (required) | A point in the UK, e.g. `51.5014`, `-0.1419` |
| `page` | stores | Page of 25 stores (default 1, up to 60) |
| `code` | store | A store code (`stores[].code`), 4 digits with leading zeros, e.g. `0009`. Send `code` or `url` |
| `url` | store | A stores.sainsburys.co.uk/<code>/<name> link (`stores[].store_url`) |

## Examples

### A Nectar Price

`/product` with `{"slug": "nescafe-gold-blend-intense-instant-coffee-190g"}`, abridged:

```json
{
  "product_uid": "7327949",
  "name": "Nescafe Gold Blend Intense Instant Coffee 190g",
  "brand": "Nescafe",
  "price": 8.35,
  "unit_price": { "price": 43.95, "measure": "kg", "measure_amount": 1 },
  "nectar": {
    "price": 6,
    "unit_price": { "price": 31.58, "measure": "kg", "measure_amount": 1 },
    "non_nectar_price": 8.35,
    "offer": "Buy 1 for 6",
    "promotion_id": "10779460",
    "start": "2026-11-25T00:00:00Z",
    "end": "2026-12-15T00:00:00Z"
  },
  "was_price": null,
  "rating": { "average": 4.25, "count": 32 }
}
```

### A multibuy's products

`/offers` with `{"promotion_id": "10779119"}`: `promotion` {`offer` "Buy any 2 for £9.00 with Nectar", `group` multi_buy, `is_nectar` true, 2026-11-25 to 2026-12-15}, 12 products, e.g. Tassimo Kenco Americano Grande XL Coffee Pods x16 at `price` 5.3.

### Search, reviews, stores, trending

`/search` with `{"query": "semi skimmed milk"}`: `total` 29; first Sainsbury's British Semi Skimmed Milk, SO Organic 2.27L (4 pint), `price` 2.55, `unit_price` 1.12 a litre, `labels` ORGANIC and BRITISH, `rating` 4.53 from 285. `/reviews` for `product_uid` 357937: 2,250 ratings averaging 4.61, 225 pages. `/stores` with `{"lat": 51.5014, "lng": -0.1419}`: 425 stores within 15 miles, nearest Westminster Rochester Row Local (`code` 4462), 0.47 miles. `/store` with `{"code": "0009"}`: Pimlico, with Pimlico Argos inside. `/trending`: tomatoes, eggs, milk, bread, bananas ... (20 terms).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def sainsburys(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/sainsburys/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Products on offer for a search, Nectar rows only (1 credit)
res = sainsburys("offers", {"query": "coffee", "nectar_only": True})["data"]
for i in res["items"][:5]:
    print(i["name"], i["price"], (i["nectar"] or {}).get("price"), [p["offer"] for p in i["promotions"]])

# 2. One product's reviews (1 credit)
rv = sainsburys("reviews", {"product_uid": "357937"})["data"]
print(rv["rating"], [(r["rating"], r["title"]) for r in rv["reviews"][:3]])

# 3. Stores near a point (1 credit)
st = sainsburys("stores", {"lat": 53.4808, "lng": -2.2426})["data"]
print([(s["code"], s["name"], s["type"], s["distance_miles"]) for s in st["stores"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` (sainsburys), `country` (gb), `currency` (GBP) and `language`, plus `notes`.

- **item** (search, category, offers) - `position`, `product_uid`, `slug`, `name`, `url`, `image`, `eans`, `price`, `currency`, `unit_price` {`price`, `measure`, `measure_amount`}, `nectar` {`price`, `unit_price`, `non_nectar_price`, `non_nectar_unit_price`, `offer`, `promotion_id`, `start`, `end`}, `was_price`, `promotions[]` {`promotion_id`, `offer`, `type`, `group`, `is_nectar`, `start`, `end`, `original_price`, `url`}, `available`, `labels`, `rating` {`average`, `count`}, `is_alcoholic`.
- **lists** - `sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets` {`groups[]` {`key`, `name`, `values[]` {`name`, `value`, `count`, `selected`}}, `categories[]` {`category_id`, `name`, `count`}}; search adds `query`, `brand`, `offers_only`; category adds `category_id`; offers adds `mode` (promotion, query or category), `promotion_id`, `promotion` {`promotion_id`, `offer`, `type`, `group`, `is_nectar`, `start`, `end`}, `nectar_only`, `page_rows`.
- **product** - the item fields plus `brand`, `images`, `description`, `breadcrumbs[]` {`name`, `category_id`, `url`}, `main_category`, `department`, `zone`, `ingredients`, `allergy_advice`, `dietary_information`, `nutrition[]` {`title`, `columns`, `rows[]` {`name`, `values`}}, `nutrition_notes`, `origin`, `size`, `storage`, `preparation`, `packaging`, `manufacturer` (the manufacturer's business address), `warnings`.
- **reviews** - `product_uid`, `name`, `slug`, `url`, `rating` {`average`, `count`}, `page`, `page_size`, `total_pages`, `has_more`, `count`, `reviews[]` {`review_id`, `title`, `text`, `rating`, `quality_rating`, `value_rating`, `submitted_at`, `date_text`, `recommends`, `incentivised`, `variant` {`name`, `url`, `slug`}}.
- **categories** - `total_nodes`, `leaves`, `with_category_id`, `count`, `categories[]` {`name`, `category_id`, `path`, `url`, `children[]`}.
- **stores** - `lat`, `lng`, `within_miles`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `stores[]` {`position`, `code`, `name`, `short_name`, `type` (main or local), `address` {`line1`, `line2`, `city`, `county`, `region`, `postcode`, `country`, `country_code`}, `phone` (the store's business line), `latitude`, `longitude`, `distance_miles`, `closed`, `open` {`is_open`, `open_until`, `status`, `as_of`, `today`, `tomorrow`}, `hours[]` {`day`, `closed`, `intervals[]`}, `holiday_hours[]`, `facilities[]` {`group`, `facilities`}, `substores[]`, `store_url`}.
- **store** - `code_requested`, `code`, the store fields, `substores[]` {`code`, `name`, `type`, `phone`, `status`, `open`, `hours`, `holiday_hours`} (an Argos, a cafe, a pharmacy inside the store).
- **trending** - `count`, `terms[]` {`position`, `term`}.

## Guardrails

- Name it "Sainsbury's (sainsburys.co.uk, one of the UK's largest supermarket chains)" on first mention.
- Prices: say whether a price is with or without a Nectar card. Nectar Prices, multibuys and was prices are "as shown by Sainsbury's", with their dates and the note that Nectar Prices need a Nectar card. Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Price scope: national online price; never present it as a store's price.
- Reviews: summarise; reviewer names are not returned. Say when a review is marked incentivised.
- Not covered: store or postcode prices, search suggestions, store stock, delivery slots, Argos, Habitat and Tu products.
- Use: keep any use descriptive - answering a shopper's question about a product, its price, an offer or a nearby store.
- Links and content: refer to products by name and id and to stores by name; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Sainsbury's catalogue.
- Terms: Scavio does not store Sainsbury's data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Sainsbury's terms cover how its website may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, promotion ids, dates or store codes. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: more or fewer than one of `slug`, `product_uid` and `url`; more or fewer than one of `promotion_id`, `query` and `category` on offers; both or neither of `code` and `url` on store; a point outside the UK; a `page_size` other than 30, 60 or 90.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product, category id or store code the site does not have, or a promotion with no product list (a single-item Nectar Price has none). A search with no match answers `200` with `count` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api).
- `502` and `503` mean Sainsbury's data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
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
const { data: res } = await scavio.sainsburys.search({ query: "semi skimmed milk", sort: "price_asc" });
const { data: product } = await scavio.sainsburys.product({ product_uid: "7327949" });
const { data: offer } = await scavio.sainsburys.offers({ promotion_id: "10779119" });
const { data: stores } = await scavio.sainsburys.stores({ lat: 51.5014, lng: -0.1419 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.sainsburys.search(...)`, `product`, `reviews`, `categories`, `category`, `offers`, `stores`, `store` and `trending`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 9 endpoints as tools: `search_sainsburys`, `get_sainsburys_product`, `get_sainsburys_reviews`, `get_sainsburys_categories`, `get_sainsburys_category`, `get_sainsburys_offers`, `find_sainsburys_stores`, `get_sainsburys_store` and `get_sainsburys_trending`. Sainsbury's is opt-in: add `sainsburys` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.122.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,sainsburys"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/sainsburys-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [product](https://scavio.dev/docs/sainsburys-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [reviews](https://scavio.dev/docs/sainsburys-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [categories](https://scavio.dev/docs/sainsburys-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [category](https://scavio.dev/docs/sainsburys-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [offers](https://scavio.dev/docs/sainsburys-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [stores](https://scavio.dev/docs/sainsburys-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [store](https://scavio.dev/docs/sainsburys-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api), [trending](https://scavio.dev/docs/sainsburys-trending?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api). Platform page: [scavio.dev/sainsburys-api](https://scavio.dev/sainsburys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sainsburys-grocery-prices-api).
