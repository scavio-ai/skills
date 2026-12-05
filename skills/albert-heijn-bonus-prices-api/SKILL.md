---
name: albert-heijn-bonus-prices-api
description: Albert Heijn API for Albert Heijn (ah.nl, the Netherlands' largest supermarket chain, and ah.be in Belgium; Dutch, EUR) - the weekly Bonus offers with their texts (25% korting, 2 voor 3.99, 1 + 1 gratis), start and end dates and the products in each Bonus group, prices, was prices and Gall & Gall customer-card prices exactly as shown by Albert Heijn, unit prices, Nutri-Score, ingredients, allergens and nutrition, and the stores in a city with opening days and services, as the shop shows them to a visitor who is not signed in (on 2026-12-05, Bonus week 49 ran 2026-11-30 to 2026-12-06 with "Alle Old Amsterdam" at 25% korting; the Bonus group "Alle Hak 630-720 gram" held 19 products at 2 voor 3.99; Campina Halfvolle melk 1.5 l read 1.89 EUR, 1.26 EUR per litre, Nutri-Score B; the search "kaas" limited to products with a Bonus offer matched 87; Utrecht had 28 Albert Heijn stores) with search with the shop's filters and sorts, one product in full, the Bonus offers of this week or next, one Bonus group's products, the category tree, a category's products, the stores in a city and one store. 8 endpoints, 1 credit each. National online price per market (no store prices); no personal Bonus Box, no reviews.
version: 1.0.0
tags: albert-heijn, albertheijn, ah, ah-nl, ah-be, albert-heijn-api, albert-heijn-bonus, ah-bonus, albert-heijn-prices, albert-heijn-stores, bonus, bonus-offers, weekly-offers, netherlands, belgium, dutch-supermarket, dutch-grocery, supermarket, supermarket-prices, grocery, grocery-prices, grocery-api, unit-price, nutri-score, ingredients, allergens, nutrition, gtin, ean, gall-en-gall, etos, member-price, store-locator, opening-hours, eur, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/albert-heijn-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api
---

# Albert Heijn Bonus Prices API - Search, Product, Weekly Bonus, Stores

Read Albert Heijn (ah.nl, the Netherlands' largest supermarket chain, and ah.be in Belgium): search, one product in full, the weekly Bonus offers, the products in one Bonus group, the category tree, a category's products, the stores in a city and one store. All 8 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: Bonus offers belong to one week and one market.** `/bonus` reads the Bonus page for the current week (and, from midweek, next week with `week`); each promotion carries its own `start` and `end` dates, its texts and labels (25% korting, 2 voor 3.99, 2 + 2 gratis), its `type` (NATIONAL, AHONLINE, ETOS, GALL, GALLCARD ...) and a `promotion_id`. Send that id to `/bonus-group` for the products in it. Promotion ids, prices and offers differ between `country` nl (ah.nl, default) and be (ah.be). Always give the Bonus dates next to a Bonus price.

Five limits shape every answer, so say them plainly:
- **Bonus and was prices are as shown by Albert Heijn.** `price`, `was_price` and the promotion texts are returned exactly as the page shows them; for a multi-buy offer the promotion price can be the price of the whole offer. Scavio computes no saving. Report them as "as shown by Albert Heijn", never as a real saving.
- **Gall & Gall card prices apart.** A Gall & Gall customer-card price is returned in `member_price` {`price`, `text`, `card`, `start`, `end`}, never as the price.
- **National online price.** Albert Heijn's online price is national per market; there are no store prices.
- **Not available: the personal Bonus Box, reviews, search suggestions, store search by postcode.** Stores are found by city.
- **Credits.** 1 credit a call, in both markets. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Albert Heijn publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `jumbo-supermarket-prices-api` for Jumbo, `marktplaats-api` for Marktplaats, `coles-grocery-prices-api` for Coles.

## When to trigger

Use this skill when the user asks to:
- List this week's (or next week's) Albert Heijn Bonus offers, all or in one Bonus category, with their dates
- List the products in one Albert Heijn Bonus group (e.g. "Alle Hak 630-720 gram")
- Search Albert Heijn and read prices, unit prices, Bonus texts and Nutri-Score, filtered by brand, diet, allergy, price band or Bonus
- Read one Albert Heijn product's GTIN, ingredients, allergens, nutrition table, origin and storage advice
- Browse an Albert Heijn category, sorted by price, Nutri-Score or a nutrient
- Find the Albert Heijn stores in a Dutch or Belgian city, or read one store's opening days and services

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Albert Heijn call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/albertheijn/search` | Products for keywords, 36 a page, with the shop's 11 sorts, filters and facet counts | 1 |
| `POST /api/v1/albertheijn/product` | One product in full: price, unit price, Bonus with dates, GTIN, ingredients, allergens, nutrition, origin | 1 |
| `POST /api/v1/albertheijn/bonus` | The weekly Bonus offers (this week or next), optionally one Bonus category | 1 |
| `POST /api/v1/albertheijn/bonus-group` | The products in one Bonus promotion | 1 |
| `POST /api/v1/albertheijn/categories` | The top-level product categories | 1 |
| `POST /api/v1/albertheijn/category` | One category's products, 36 a page, with subcategories and facets | 1 |
| `POST /api/v1/albertheijn/stores` | Every Albert Heijn store in a city, with opening days | 1 |
| `POST /api/v1/albertheijn/store` | One store: address, phone, opening days, services | 1 |

## Workflow

1. **Pick the market.** `country` nl (default) or be on every call.
2. **This week's Bonus.** `/bonus` (add `category`, e.g. `kaas`, or `week` for next week); then `/bonus-group` with a `promotion_id` for its products.
3. **Find products.** `/search` with `query` (Dutch names work best) and filters, or `/categories` then `/category` with `category_id` + `slug`.
4. **Read one product.** `/product` with `product_id` (`items[].product_id`, e.g. `wi441199`).
5. **Stores.** `/stores` with `city`, then `/store` with `store_id`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | all | `nl` (default, ah.nl) or `be` (ah.be) |
| `query` | search (required) | Search text, e.g. `melk`, `kaas` |
| `sort` | search, category | `RELEVANCE` (default), `PRICE_LOW_HIGH`, `PRICE_HIGH_LOW`, `NUTRI_SCORE_A_E`, `CALORIES_LOW_HIGH`, `SUGAR_LOW_HIGH`, `CARBOHYDRATE_LOW_HIGH`, `FAT_LOW_HIGH`, `SALT_LOW_HIGH`, `PROTEIN_HIGH_LOW`, `FIBER_HIGH_LOW` |
| `page` | search, category | 1-100, 36 products a page |
| `brand` | search | A brand value from `facets`, e.g. `la-palma` |
| `diet` | search | A diet value, e.g. `biologisch`, `vegetarisch`, `laag-suiker` |
| `allergy` | search | An allergy value, e.g. `zonder-gluten`, `zonder-lactose` |
| `nutri_score` | search | `a` to `e` |
| `price_range` | search | A price band from `facets`, in euro cents: `[100,200)` is 1.00 to 2.00 EUR |
| `category_id` | search | A product type filter: a facets Soort value (a category id) |
| `bonus` | search | `true`: only products with a Bonus offer this week |
| `product_id` | product | An Albert Heijn product id, e.g. `wi441199`. Send `product_id` or `url` |
| `url` | product, bonus-group, category, store | A link on ah.nl or ah.be instead of the id (a product link with its name answers faster) |
| `week` | bonus, bonus-group | Bonus week number (`bonus_periods[].week`). Default: the current week |
| `category` | bonus | One Bonus category (`categories[].id`), e.g. `kaas`, `ETOS`, `GALL` |
| `promotion_id` | bonus-group | A Bonus promotion id (`promotions[].promotion_id`, e.g. `833037`; some carry a leading minus). Send `promotion_id` or `url` |
| `category_id`, `slug` | category | A category id and its slug exactly as `/categories` or `subcategories` give them, e.g. `6401` + `groente-aardappelen` (a wrong slug is a not-found). Or send `url` |
| `city` | stores (required) | A city or town, e.g. `Amsterdam`, `Utrecht`; in be `Antwerpen`, `Gent` |
| `store_id` | store | An Albert Heijn store id (`stores[].store_id`), e.g. `1177`. Send `store_id` or `url` |

## Examples

### The Bonus offers in one category

`/bonus` with `{"category": "kaas"}`: week 49 (2026-11-30 to 2026-12-06), 6 promotions. First, abridged:

```json
{
  "position": 1,
  "promotion_id": "831676",
  "title": "Alle Old Amsterdam",
  "category": "Kaas",
  "type": "NATIONAL",
  "segment": "AH",
  "store_only": false,
  "card_offer": false,
  "product_count": 20,
  "start": "2026-11-30",
  "end": "2026-12-06",
  "labels": ["25% korting"],
  "price": null,
  "was_price": null,
  "member_price": null
}
```

### One Bonus group

`/bonus-group` with `{"promotion_id": "820432"}`: "Alle Hak 630-720 gram", label "2 voor 3.99", 2026-11-30 to 2026-12-06, 19 products; Hak Doperwtjes met worteltjes at 2.79 EUR each, as shown by Albert Heijn.

### Search and one product

`/search` with `{"query": "kaas", "bonus": true, "sort": "PRICE_LOW_HIGH"}`: `total` 87, 36 a page; the first row Knorr Good potatoes broccoli en kaas 50 g at 2.29 EUR with the Bonus text "2 + 2 gratis", Nutri-Score C. `/product` with `{"product_id": "wi441199"}`: Campina Halfvolle melk voordeelverpakking 1,5 l, `gtin13` 8712800006398, `price` 1.89, `unit_price` 1.26 per LT, Nutri-Score B, in stock, with ingredients, allergens and the nutrition table. On ah.be, `{"query": "melk", "country": "be"}` matched 64 products (AH Biologisch Halfvolle melk at 2.29 EUR).

### Stores

`/stores` with `{"city": "utrecht"}`: 28 stores with format (AH, AH to go, AH XL), address and this week's and next week's opening days. `/store` with `{"store_id": "1177"}`: Albert Heijn Dorpsstraat 25, 3941JK Doorn, open 07:30-22:00, services such as Pakket afhalen en terugsturen, Geldautomaat and Zelfscan.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ah(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/albertheijn/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. This week's Bonus, then the products of the first promotion (1 + 1 credits)
bonus = ah("bonus", {"category": "kaas"})["data"]
first = bonus["promotions"][0]
print(first["title"], first["labels"], first["start"], first["end"])
group = ah("bonus-group", {"promotion_id": first["promotion_id"]})["data"]
print([(i["title"], i["price"]) for i in group["items"][:5]])

# 2. Organic products with a Bonus offer, sorted by price from low to high (1 credit)
res = ah("search", {"query": "melk", "diet": "biologisch", "bonus": True, "sort": "PRICE_LOW_HIGH"})["data"]
print(res["total"], [(i["title"], i["price"], (i["promotion"] or {}).get("text")) for i in res["items"][:3]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store`, `country`, `currency` (EUR) and `language`, plus `notes`.

- **item** (search, category, bonus-group) - `position`, `product_id`, `title`, `brand`, `size`, `url`, `image`, `gtin`, `price`, `was_price`, `member_price` {`price`, `text`, `card`, `start`, `end`}, `promotion` {`text`, `subtitle`, `type`, `segment`, `theme`, `card_offer`, `was_price_shown`, `product_count`, `multi_item`, `labels`, `start`, `end`, `tiered_offers`}, `nutri_score`, `icons`, `shop` (AH, ETOS, GALL), `sponsored`, `orderable`, `max_units`, `availability_label`, `category_ids`, `variant`, `variant_ids`.
- **lists** (search, category) - `sort`, `page`, `page_size` (36), `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets[]` {`name`, `input`, `type`, `values[]` {`value`, `label`, `count`, `selected`}}, `sorts`; search adds `query`, `filters`, `quick_filters` and `related_categories[]` {`category_id`, `name`, `slug`, `url`}; category adds `category` {`category_id`, `name`, `slug`}, `url`, `breadcrumbs` and `subcategories[]` {`category_id`, `name`, `slug`, `url`}.
- **product** - `product_id_requested`, `product_id`, `hq_id`, `gtin13`, `gtin14`, `title`, `brand`, `size`, `url`, `image`, `price`, `was_price`, `member_price`, `unit_price` {`price`, `unit` (KG, LT, ST)}, `is_bonus`, `promotion` (with the Bonus start and end as shown), `price_valid_from`, `price_valid_until`, `in_stock`, `orderable`, `max_units`, `availability_label`, `nutri_score`, `icons`, `properties`, `variant`, `variants[]` {`product_id`, `label`, `url`}, `description`, `description_details[]` {`label`, `value`}, `contents`, `contents_details`, `logos`, `ingredients`, `allergens` {`contains`, `may_contain`, `other`}, `nutrition` {`columns`, `rows[]` {`name`, `values`}, `footnote`}, `storage`, `usage`, `origin` {`text`, `calendar`}, `supplier` {`name`, `address`, `phone`, `websites`} (the producer's published business contact).
- **bonus** - `week`, `period` {`week`, `start`, `end`}, `bonus_periods[]` {`week`, `start`, `end`, `current`, `next_week_visible_from`}, `category`, `categories[]` {`id`, `title`, `type`, `taxonomy_id`, `count`}, `count`, `promotions[]` {`position`, `bonus_category_id`, `promotion_id`, `title`, `subtitle`, `category`, `type`, `segment`, `store_only`, `card_offer`, `product_count`, `size`, `start`, `end`, `period_text`, `labels`, `example_text`, `exception_rule`, `extra_descriptions`, `price`, `was_price`, `member_price`, `url`, `image`, `product` (one-product promotions)}.
- **bonus-group** - `promotion_id`, `promotion` {the promotion fields}, `url`, `count`, `items[]` (with `gtin_revisions`).
- **categories** - `count`, `categories[]` {`category_id`, `name`, `slug`, `product_count`, `subcategory_count`, `url`}.
- **stores** - `city`, `total`, `count`, `stores[]` {`position`, `store_id`, `format` (AH, AH to go, AH XL), `store_type`, `address` {`street`, `house_number`, `house_number_extra`, `city`, `country_code`}, `latitude`, `longitude`, `opening_days[]` {`date`, `open`, `close`, `closed`}}.
- **store** - `store_id_requested`, `store_id`, `name`, `address_line`, `street`, `postal_code`, `city`, `country_code`, `phone` (the store's published business line), `latitude`, `longitude`, `opening_days[]`, `services[]` {`code`, `name`}, `url`.

## Guardrails

- Name it "Albert Heijn (ah.nl, the Netherlands' largest supermarket chain)" on first mention, and ah.be for Belgium.
- Bonus scope: a Bonus price belongs to one week and one market. Give its `start` and `end` next to it; never carry a Bonus price past its end date.
- Prices: Bonus prices, was prices and promotion texts are "as shown by Albert Heijn". Never call them a real discount, a true saving or the lowest price. A Gall & Gall card price is a `member_price`, not the price. Give the `fetched_at` time.
- Not available: store prices, the personal Bonus Box, reviews, search suggestions, postcode store search. Say so when asked.
- Use: keep any use descriptive - looking up prices, Bonus offers, products and stores for a shopping decision.
- Links and content: refer to products by name and id; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Albert Heijn's catalogue.
- Terms: Scavio does not store Albert Heijn data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Albert Heijn's terms cover how its site and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, promotion ids or store ids. Only return what the API returned, with the market and week it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query` or `city`; neither or both of an id and `url`; a `sort` or `nutri_score` not listed; a `page` past 100.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, a promotion id the market does not have, a wrong category slug, a city with no Albert Heijn store, an unknown store id.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api).
- `502` and `503` mean Albert Heijn data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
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
const { data: bonus } = await scavio.albertheijn.bonus({ category: "kaas" });
const { data: group } = await scavio.albertheijn.bonusGroup({ promotion_id: "820432" });
const { data: product } = await scavio.albertheijn.product({ product_id: "wi441199" });
const { data: stores } = await scavio.albertheijn.stores({ city: "Utrecht" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.albertheijn.search(...)`, `product`, `bonus`, `bonus_group`, `categories`, `category`, `stores` and `store`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_albertheijn`, `get_albertheijn_product`, `get_albertheijn_bonus`, `get_albertheijn_bonus_group`, `get_albertheijn_categories`, `get_albertheijn_category`, `get_albertheijn_stores` and `get_albertheijn_store`. Albert Heijn is opt-in: add `albertheijn` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,albertheijn"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/albertheijn-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api), [product](https://scavio.dev/docs/albertheijn-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api), [bonus](https://scavio.dev/docs/albertheijn-bonus?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api), [bonus-group](https://scavio.dev/docs/albertheijn-bonus-group?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api), [categories](https://scavio.dev/docs/albertheijn-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api), [category](https://scavio.dev/docs/albertheijn-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api), [stores](https://scavio.dev/docs/albertheijn-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api), [store](https://scavio.dev/docs/albertheijn-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api). Platform page: [scavio.dev/albert-heijn-api](https://scavio.dev/albert-heijn-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=albert-heijn-bonus-prices-api).
