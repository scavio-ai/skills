---
name: jumbo-supermarket-prices-api
description: Jumbo Supermarkten API for Jumbo Supermarkten (jumbo.com, the second-largest supermarket chain in the Netherlands; Dutch, EUR) - online prices with the offer price and offer tags (10% korting, 2e halve prijs, Alleen online) exactly as shown by Jumbo, the full start and end of every promotion and the products in it, unit prices, availability, ingredients, allergens and nutrition, and the stores near a Dutch town with delivery and collection flags and holiday hours, as jumbo.com shows them to a visitor who is not signed in (on 2026-12-05 the search "melk" matched 331 products; the offers page listed 165 promotions, 140 weekly and 25 seasonal; "Campina, Optimel en Vifit" at 10% korting ran 2 to 27 December with 9 products, a Campina Halfvolle Melk Voordeelpack 4 x 2.4 L at 11.16 EUR with an offer price of 10.04 EUR as shown by Jumbo; Eindhoven had 25 Jumbo stores within 10 km) with search with filters and sorts, one product in full, the current offers, one promotion's products, the category tree, a category's products, the stores near a town and one store. 8 endpoints, 1 credit each. National online price (no store prices); no reviews, no search suggestions, no personal Jumbo Extra's offers.
version: 1.0.0
tags: jumbo-supermarkten, jumbo-com, jumbo-supermarkt, jumbo-supermarket, jumbo-supermarkt-api, jumbo-aanbiedingen, jumbo-offers, jumbo-prices, jumbo-stores, netherlands, dutch-supermarket, dutch-grocery, supermarket, supermarket-prices, grocery, grocery-prices, grocery-api, weekly-offers, aanbiedingen, promotions, offer-price, unit-price, ingredients, allergens, nutrition, gtin, ean, store-locator, opening-hours, holiday-hours, home-delivery, click-and-collect, eur, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/jumbo-supermarkt-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api
---

# Jumbo Supermarkten Prices API - Search, Product, Offers, Stores

Read Jumbo Supermarkten (jumbo.com, the second-largest supermarket chain in the Netherlands): search, one product in full, the current offers, the products in one promotion, the category tree, a category's products, the stores near a Dutch town and one store. All 8 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: an offer price belongs to one promotion and its dates.** `/offers` lists every current promotion, grouped by period and aisle, each with its `tags` as shown (e.g. "10% korting", "2e halve prijs", "Alleen online"), its full `start` and `end`, its validity text and conditions. `/offer` with a `promotion_id` returns the products in it, each with its regular `price` and `promo_price`. A multibuy such as "2 voor 3,99" has no single offer price: its text is in the tags and `promo_price` is null. Always give the promotion's dates next to an offer price.

Five limits shape every answer, so say them plainly:
- **Offer prices and tags are as shown by Jumbo.** `promo_price`, `old_price`, `new_price` and the offer tags are returned exactly as the page shows them; Scavio computes no saving. Report them as "as shown by Jumbo", never as a real saving.
- **National online price.** Jumbo's online prices are national, not per store. Prices are euros as decimal numbers.
- **The Netherlands only.** Jumbo Belgium has no online shop.
- **Not available: reviews (Jumbo shows none), search suggestions, store search by postcode, personal Jumbo Extra's offers.** Stores are found by town or city.
- **Credits.** 1 credit a call. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Jumbo Supermarkten publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `albert-heijn-bonus-prices-api` for Albert Heijn, `marktplaats-api` for Marktplaats, `tesco-grocery-prices-api` for Tesco.

## When to trigger

Use this skill when the user asks to:
- List the current Jumbo Supermarkten offers (aanbiedingen) with their tags, dates and conditions
- List the products in one Jumbo promotion with regular and offer prices
- Search Jumbo Supermarkten and read prices, unit prices and availability, filtered by category, brand, offers or diet
- Read one Jumbo product's GTIN, ingredients, allergens, nutrition per 100 g and per portion, storage and origin
- Browse the Jumbo category tree or a category's products, sorted by price or unit price
- Find the Jumbo stores near a Dutch town or city, or read one store's hours, holiday hours and facilities

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Jumbo call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/jumbo/search` | Products for keywords, 24 a page, with category, brand, offer and attribute filters and four sorts | 1 |
| `POST /api/v1/jumbo/product` | One product in full: price, offer price, unit price, promotions, GTIN, ingredients, allergens, nutrition | 1 |
| `POST /api/v1/jumbo/offers` | The current offers page: promotions by period and aisle, with tags, dates and conditions | 1 |
| `POST /api/v1/jumbo/offer` | The products in one promotion | 1 |
| `POST /api/v1/jumbo/categories` | The category tree, one level at a time, with product counts | 1 |
| `POST /api/v1/jumbo/category` | One category's products, 24 a page, with the same filters and sorts | 1 |
| `POST /api/v1/jumbo/stores` | Jumbo stores within 10 km of a Dutch town or city | 1 |
| `POST /api/v1/jumbo/store` | One store: address, phone, facilities, hours, holiday hours | 1 |

## Workflow

1. **This week's offers.** `/offers` (no input); then `/offer` with a `promotion_id` for its products.
2. **Find products.** `/search` with `query` (Dutch names work best), or `/categories` then `/category` with a `category` path. Narrow with `brand`, `on_offer` and `filters` from the facets.
3. **Read one product.** `/product` with `sku` (`items[].sku`, e.g. `293407STK`).
4. **Stores.** `/stores` with `city`, then `/store` with `store_id`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Search text, e.g. `melk` |
| `category` | search, category (required), categories | A category path (`subcategories[].category`, e.g. `koffie-en-thee/koffiebonen`) or a jumbo.com category link. On search: narrow to it. On categories: list the level under it (default: the top level) |
| `brand` | search, category | One brand as the brand facet returns it (`values[].apply.brand`), e.g. `douwe-egberts` |
| `on_offer` | search, category | `true`: products the shop lists as on offer |
| `filters` | search, category | Up to 10 attribute filters as the facets return them ("Group:Value"), e.g. `Dieetvoorkeur:Biologisch`. Values of one group widen the list; different groups narrow it |
| `sort` | search, category | `popularity` (default), `price_asc`, `price_desc`, `unit_price_asc` |
| `page` | search, category | 1-500, 24 products a page |
| `sku` | product | A Jumbo sku (`items[].sku`, e.g. `713205ZK`). Send `sku` or `url` |
| `url` | product, offer, store | A jumbo.com link instead of the id |
| `promotion_id` | offer | A promotion id from `/offers` (e.g. `3024022` or `wa49_rollade`). Send `promotion_id` or `url` |
| `city` | stores (required) | A Dutch town or city, e.g. `Eindhoven`, `Den Haag`, or a jumbo.com/winkel/<city> link |
| `store_id` | store | A Jumbo store id (`stores[].store_id`), e.g. `4730`. Send `store_id` or `url` |

## Examples

### One promotion and its products

`/offer` with `{"promotion_id": "3024022"}`, abridged:

```json
{
  "promotion_id": "3024022",
  "promotion": {
    "title": "Campina, Optimel en Vifit",
    "subtitle": "Diverse soorten",
    "group": "Week",
    "tags": ["10% korting", "Alleen online"],
    "start": "2026-12-02T00:01:00+01:00",
    "end": "2026-12-27T23:59:59+01:00",
    "validity_text": "Geldig van wo 2 t/m zo 27 dec"
  },
  "count": 9
}
```

One of the 9 products, as shown by Jumbo: Campina Halfvolle Melk Voordeelpack 4 x 2.4 L, `price` 11.16, `promo_price` 10.04.

### Offers, search and one product

`/offers`: 165 promotions (Week 140, Seizoen 25) in the period "Nu in de aanbieding" from 2026-12-02, grouped by aisle. `/search` with `{"query": "melk"}`: `total` 331, 24 a page, each row with sku, price, unit price and unit, availability and any promotions. `/product` with `{"sku": "713205ZK"}`: Chio Oven Sticks Mild Cheese 160 g, `gtin13` 8710532474317, `price` 1.69, "€ 10,56 per kilo", with ingredients, allergens and nutrition.

### Stores

`/stores` with `{"city": "Eindhoven"}`: 25 stores within 10 km, 20 listed, each with address, in-store, delivery and collection flags and weekly hours. `/store` with `{"store_id": "4730"}`: Jumbo Amersfoort Leusderweg, Leusderweg 152, 3817KD, Monday 08:00-21:00, home delivery, and a dated holiday exception on 2026-12-13 (09:00-21:00, Aanloop feestdagen).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def jumbo(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/jumbo/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Every current promotion with its tags and end date (1 credit)
offers = jumbo("offers", {})["data"]
for period in offers["periods"]:
    for section in period["sections"]:
        for p in section["promotions"][:2]:
            print(section["section"], p["title"], p["tags"], p["end"])

# 2. Organic milk on offer, lowest unit price first (1 credit)
res = jumbo("search", {"query": "melk", "on_offer": True, "filters": ["Dieetvoorkeur:Biologisch"], "sort": "unit_price_asc"})["data"]
print(res["total"], [(i["title"], i["price"], i["promo_price"]) for i in res["items"][:3]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store`, `country` (nl), `currency` (EUR) and `language` (nl-NL), plus `notes`.

- **item** (search, category, offer) - `position`, `sku`, `title`, `brand`, `size`, `category`, `url`, `image`, `price` (the regular price), `promo_price` (null on a multibuy), `unit_price`, `unit` (l, kg or pieces), `currency`, `available`, `availability`, `availability_label`, `availability_reason`, `stock_limit`, `orderable`, `max_quantity`, `freshness`, `badges`, `promotions[]` {`promotion_id`, `title`, `group` (Week or Seizoen), `tags`, `start` and `end` as the row shows them {`weekday`, `day`, `month`}, `period_text`, `kies_en_mix`, `max_promotion_quantity`, `url`}, `sponsored`, `retail_set`, `set_products[]` {`sku`, `title`, `size`}.
- **lists** (search, category) - `filters_applied` {`category`, `brand`, `on_offer`, `filters`}, `sort`, `page`, `page_size` (24), `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets[]` {`key`, `name`, `multi_select`, `values[]` {`id`, `name`, `count`, `selected`, `apply`}}; search adds `query`; category adds `category`, `category_id`, `name`, `url`, `breadcrumbs[]` {`name`, `category`} and `subcategories`.
- **product** - `sku_requested`, `sku`, `gtin13`, `title`, `brand`, `size`, `category`, `breadcrumbs`, `url`, `image`, `price`, `promo_price`, `old_price`, `new_price`, `unit_price`, `unit`, `unit_price_text`, `currency`, `promotions[]` {`promotion_id`, `tags`, `validity_text`, `conditions`, `url`}, `ingredients`, `allergens` {`contains`, `may_contain`}, `nutrition` {`columns`, `rows[]` {`name`, `values`}, `notes`}, `storage`, `preparation`, `origin[]` {`label`, `value`}, `manufacturer` {`website`, `address`, `phone`} (the brand owner's published business contact), `other_products[]`.
- **promotion** (offers, offer) - `promotion_id`, `title`, `subtitle`, `group`, `tags`, `start`, `end` (full ISO times), `validity_text`, `period_text`, `conditions`, `age_restriction` (e.g. NIX18), `kies_en_mix`, `sponsored`, `store_text`, `image`, `url`.
- **offers** - `url`, `count`, `groups` (count per group), `periods[]` {`period_id`, `title`, `subtitle`, `start`, `active`, `sections[]` {`section`, `aisle`, `count`, `promotions[]`}}.
- **offer** - `promotion_id`, `promotion`, `products_listed`, `count`, `items[]`.
- **categories** - `category`, `category_id`, `name`, `url`, `total_products`, `breadcrumbs`, `count`, `subcategories[]` {`category_id`, `name`, `count`, `category`, `url`, `image`}.
- **stores** - `city`, `url`, `center` {`latitude`, `longitude`}, `radius_km`, `total`, `count`, `stores[]` {`position`, `store_id`, `name`, `address` {`street`, `house_number`, `city`}, `location_type`, `in_store`, `home_delivery`, `collection`, `hours[]` {`day`, `closed`, `opens`, `closes`}, `holiday_hours[]` {`date`, `closed`, `opens`, `closes`, `reason`}, `store_page`}.
- **store** - `store_id`, `name`, `address` {`street`, `house_number`, `postal_code`, `city`}, `latitude`, `longitude`, `phone` (the store's published line), `location_type`, `facilities`, `in_store`, `home_delivery`, `collection`, `hours[]`, `holiday_hours[]`, `store_page`.

## Guardrails

- Name it "Jumbo Supermarkten (jumbo.com, the second-largest supermarket chain in the Netherlands)" on first mention; never "Jumbo" alone in a title.
- Offer scope: an offer price belongs to one promotion. Give its `start` and `end` (or `validity_text`) next to it; never carry it past its end.
- Prices: offer prices, old and new prices and offer tags are "as shown by Jumbo". Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Not available: store prices, reviews, search suggestions, postcode store search, personal Jumbo Extra's offers, Jumbo Belgium. Say so when asked.
- Use: keep any use descriptive - looking up prices, offers, products and stores for a shopping decision.
- Links and content: refer to products by name and sku; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Jumbo's catalogue or database.
- Terms: Scavio does not store Jumbo data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Jumbo's website terms include rules on automated extraction of its content and claim database rights; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, skus, promotion ids or store ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `category` or `city`; neither or both of an id and `url`; a `sort` not listed; more than 10 `filters`; a `page` past 500.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown sku, promotion id, category path or store id, or a place Jumbo has no city page for.
- A search with no match answers `200` with `count` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api).
- `502` and `503` mean Jumbo data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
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
const { data: offers } = await scavio.jumbo.offers({});
const { data: promo } = await scavio.jumbo.offer({ promotion_id: "3024022" });
const { data: res } = await scavio.jumbo.search({ query: "melk", sort: "unit_price_asc" });
const { data: store } = await scavio.jumbo.store({ store_id: "4730" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.jumbo.search(...)`, `product`, `offers`, `offer`, `categories`, `category`, `stores` and `store`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_jumbo`, `get_jumbo_product`, `get_jumbo_offers`, `get_jumbo_offer`, `get_jumbo_categories`, `get_jumbo_category`, `get_jumbo_stores` and `get_jumbo_store`. Jumbo Supermarkten is opt-in: add `jumbo` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,jumbo"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/jumbo-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api), [product](https://scavio.dev/docs/jumbo-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api), [offers](https://scavio.dev/docs/jumbo-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api), [offer](https://scavio.dev/docs/jumbo-offer?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api), [categories](https://scavio.dev/docs/jumbo-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api), [category](https://scavio.dev/docs/jumbo-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api), [stores](https://scavio.dev/docs/jumbo-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api), [store](https://scavio.dev/docs/jumbo-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api). Platform page: [scavio.dev/jumbo-supermarkt-api](https://scavio.dev/jumbo-supermarkt-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=jumbo-supermarket-prices-api).
