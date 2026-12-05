---
name: woolworths-grocery-prices-api
description: Woolworths Australia API for Woolworths Australia (woolworths.com.au, Australia's largest supermarket chain; Australia only, AUD; not Woolworths New Zealand or South Africa) - what a product costs online, the was price, saving and promotion tags exactly as shown by Woolworths (half price, Lower Shelf Price, multibuys, "lowest in 14 days"), the unit price, Health Star Rating, the Australian ingredients percentage, and whether the stores nearest a postcode show it as available, as woolworths.com.au shows them to a visitor who is not signed in (on 2026-12-05 the search "milk" matched 287 products; Dairy Farmers Full Cream Milk 2L read $4.70, $2.35 per litre, Health Star Rating 4, 100% Australian ingredients; 2,666 products were in the Half Price group, a Philadelphia Light Cream Cheese Block 250g at $2.85 with a was price of $5.70 as shown by Woolworths; all 5 stores nearest Fremantle (6160) showed one product as available) with search, one product in full (ingredients, allergens, nutrition, country-of-origin label), the category tree, a category's products, five specials groups, search suggestions, the supermarkets nearest a postcode or suburb, one store, store availability and product reviews. 10 endpoints; 1 credit, category and specials 2, store-stock 2 (3 with a postcode). One national online price, with no per-store prices, no Everyday Rewards member prices.
version: 1.0.0
tags: woolworths, woolworths-australia, woolworths-com-au, woolworths-api, woolies, woolworths-prices, woolworths-specials, woolworths-half-price, woolworths-stores, woolworths-stock, woolworths-reviews, australian-supermarket, australia, australian-grocery, grocery, grocery-prices, grocery-api, supermarket, supermarket-prices, unit-price, half-price, lower-shelf-price, multibuy, specials, was-price, health-star-rating, country-of-origin, nutrition, ingredients, allergens, barcode, gtin, store-availability, store-locator, click-and-collect, search-suggestions, product-reviews, aud, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/woolworths-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api
---

# Woolworths Australia Grocery Prices API - Search, Specials, Unit Price, Store Stock

Read Woolworths Australia (woolworths.com.au, Australia's largest supermarket chain): search, one product in full, the category tree, a category's products, the specials groups, search suggestions, the supermarkets near a postcode or suburb, one store, whether nearby stores show a product as available, and product reviews. All 10 endpoints return structured JSON.

**The one fact to get right: the price is Woolworths' national online price.** A visitor without an account sees one online price for Woolworths' default store, and that is what every price here is. Per-store prices and Everyday Rewards member prices are not shown without an account and are not returned. Say "Woolworths Australia online price" next to a price, never "the price at store X". This is Woolworths Australia, not Woolworths New Zealand (a different site) and not South Africa's Woolworths (an unrelated company).

Five limits shape every answer, so say them plainly:
- **Was prices and tags are as shown by Woolworths.** `was_price`, `savings_amount`, `was_price_text`, `lowest_price_in_14_days` and every `promo_tags[].text` are returned verbatim; Scavio computes no saving. Report them as "as shown by Woolworths", never as a real or true saving.
- **Store stock is yes / no.** `/store-stock` answers `in_store_available` true or false for up to 5 stores nearest a postcode or point. Woolworths shows no unit counts and no store prices there.
- **Sponsored rows.** `sponsored` true marks a product Woolworths promotes on the page, mixed in on top of its 36 a page, so `count` can pass 36.
- **Australia only, AUD.** Prices are Australian dollars as numbers (4.7 = $4.70).
- **Credits.** 1 credit; `/category` and `/specials` 2; `/store-stock` 2 with `latitude` and `longitude`, 3 with a `postcode`. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Woolworths Australia publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `coles-grocery-prices-api` for Coles (prices per store), `aldi-grocery-data` for ALDI, `bunnings-stock-checker-api` for Bunnings.

## When to trigger

Use this skill when the user asks to:
- Look up what a Woolworths Australia product costs online, with its unit price and promotion tags
- List a Woolworths specials group: Half Price, Lower Shelf Price, Buy More Save More, Everyday Low Price or Seasonal Price
- Read one product's barcode, ingredients, allergens, nutrition, Health Star Rating and country-of-origin label
- Check whether the Woolworths stores nearest a postcode show a product as available
- Find Woolworths supermarkets near an Australian postcode or suburb, with hours and Click & Collect
- Read a product's reviews and rating breakdown, or the search suggestions for a partial term

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Most Woolworths Australia calls cost 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/woolworths/search` | Products for keywords, 36 a page, with 5 sorts and the site's category counts | 1 |
| `POST /api/v1/woolworths/product` | One product in full: price, was price, promo tags, unit price, nutrition, ingredients, allergens, Health Star Rating, country of origin, variants | 1 |
| `POST /api/v1/woolworths/categories` | The category tree with the specials groups, or one category and its subcategories | 1 |
| `POST /api/v1/woolworths/category` | One category's products, 36 a page, with sort | 2 |
| `POST /api/v1/woolworths/specials` | One specials group, 36 a page: half_price, lower_shelf, buy_more_save_more, everyday_low or seasonal | 2 |
| `POST /api/v1/woolworths/suggestions` | The search suggestions for the start of a search | 1 |
| `POST /api/v1/woolworths/stores` | Up to 20 supermarkets nearest a postcode or suburb, with hours and facilities | 1 |
| `POST /api/v1/woolworths/store` | One supermarket by store number | 1 |
| `POST /api/v1/woolworths/store-stock` | Whether up to 5 stores nearest a postcode or point show a product as available (yes / no) | 2, 3 with a postcode |
| `POST /api/v1/woolworths/reviews` | A product's reviews, 10 a page, newest first, with the rating summary | 1 |

## Workflow

1. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `category_id`, or `/specials` with a `type`. Each item carries `stockcode`.
2. **Read one product.** `/product` with `stockcode` for nutrition, ingredients, allergens, country of origin and variants.
3. **Check nearby stores.** `/store-stock` with `stockcode` and a `postcode` (or `latitude` and `longitude`) for the yes / no at the nearest stores; `/stores` and `/store` for addresses and hours.
4. **Read reviews.** `/reviews` with `stockcode`, page by page.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, as typed in the search box, e.g. `milk` |
| `query` | suggestions (required) | The start of a search, e.g. `tim t` |
| `stockcode` | product, store-stock (required), reviews (required) | A Woolworths stockcode (`items[].stockcode`, e.g. `88436`). On product send `stockcode` or `url` |
| `url` | product | A woolworths.com.au/shop/productdetails/<stockcode>/... link, instead of `stockcode` |
| `category_id` | category (required), categories | A category id (`categories[].category_id`, e.g. `1_6E4F4E4` Dairy, Eggs & Fridge; `1_223D9D6` Milk). On categories: only that category and its subcategories |
| `type` | specials | `half_price` (default), `lower_shelf`, `buy_more_save_more`, `everyday_low` or `seasonal` |
| `sort` | search, category, specials | `relevance` (default), `price_asc`, `price_desc`, `unit_price_asc` or `name` |
| `page` | search, category, specials | 1-300, 36 a page |
| `page` | reviews | 1-200, 10 a page |
| `postcode` | stores, store-stock | A 4-digit Australian postcode, e.g. `2000`. Stores: send `postcode` or `suburb`; store-stock: `postcode` or `latitude` and `longitude` |
| `suburb` | stores | An Australian suburb, e.g. `Fremantle`, instead of `postcode` |
| `latitude`, `longitude` | store-stock | A point in Australia, instead of `postcode` (2 credits instead of 3) |
| `max` | stores | 1-20 stores (default 10) |
| `max` | store-stock | 1-5 stores (default 5) |
| `facility` | stores | `click_and_collect`: only stores that offer Click & Collect |
| `in_stock_only` | store-stock | `true`: only stores where the product shows as available |
| `store_no` | store (required) | A Woolworths supermarket store number (`stores[].store_no`, e.g. `8964`) |

## Examples

### One product

`/product` with `{"stockcode": 88436}`, abridged:

```json
{
  "stockcode": 88436,
  "name": "Dairy Farmers Full Cream Milk 2L",
  "brand": "Dairy Farmers",
  "size": "2L",
  "price": 4.7,
  "was_price": null,
  "unit_price_text": "$2.35 / 1L",
  "in_stock": true,
  "health_star_rating": 4,
  "promo_tags": [{ "type": "image", "promotion": null, "text": "Australian Milk" }],
  "country_of_origin": {
    "country": "Australia",
    "australian_ingredients_percent": 100,
    "label": "Product of Australia"
  }
}
```

### Half Price specials

`/specials` with `{"type": "half_price"}`: `specials_group` {`category_id` specialsgroup.3676, `name` Half Price}, `total` 2,666, 36 a page. One row, as shown by Woolworths: Philadelphia Light Cream Cheese Block 250g, `price` 2.85, `was_price` 5.7, `savings_amount` 2.85, `unit_price_text` "$11.40 / 1KG", `promo_tags` "Save $2.85" and "Half Price". Other tags read verbatim, e.g. "Lower shelf price", "Was $18 - 11/08/2026", "2 for $7.50 - $3.13/100G" or "Everyday Market lowest price in 14 days".

### Store availability near a postcode

`/store-stock` with `{"stockcode": 208064, "postcode": "6160"}` (3 credits): `location` Fremantle WA 6160, 5 stores, `available_count` 5. Nearest: Palmyra (`store_no` 4302), 2.2 km, `in_store_available` true, with the store's phone and the next 7 days of hours. `/reviews` for the same stockcode: `rating` {`average` 4.65, `review_count` 77}, 10 a page.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def woolworths(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/woolworths/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, lowest unit price first (1 credit)
res = woolworths("search", {"query": "milk", "sort": "unit_price_asc"})["data"]
print(res["total"], [(i["name"], i["price"], i["unit_price_text"]) for i in res["items"][:3]])

# 2. The Half Price group (2 credits)
sp = woolworths("specials", {"type": "half_price"})["data"]
print(sp["total"], [(i["name"], i["price"], i["was_price"]) for i in sp["items"][:3]])

# 3. Is it available near Fremantle? (2 credits with a point)
st = woolworths("store-stock", {"stockcode": 208064, "latitude": -32.0525, "longitude": 115.7609})["data"]
print([(s["name"], s["distance_km"], s["in_store_available"]) for s in st["stores"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country` (au) and `currency` (AUD), and most carry `notes`.

- **item** (search, category, specials; product carries the same fields) - `position`, `stockcode`, `barcode` (GTIN), `name`, `brand`, `size`, `url`, `image`, `price`, `was_price`, `savings_amount`, `instore_price`, `unit_price`, `unit_measure`, `unit_price_text`, `sold_by`, `minimum_quantity`, `on_special`, `half_price`, `online_only`, `everyday_rewards_offer`, `promo_tags[]` {`type` (header, centre, footer, image), `promotion`, `text`}, `multi_buy` {`quantity`, `price`, `unit_price_text`}, `was_price_text`, `lowest_price_in_14_days`, `in_stock`, `available`, `purchasable`, `supply_limit`, `age_restricted`, `delivery`, `pickup`, `express_delivery`, `is_new`, `sponsored`, `health_star_rating`, `departments`, `currency`.
- **lists** - `total`, `page`, `page_size` (36), `max_page`, `count`, `has_more`, `items[]`, `facets` {`categories`, `subcategories`, `brands`, `allergens`, `lifestyle`, `health_star_rating`: [{`value`, `name`, `count`}]} (often only the category counts are filled); search adds `query`, `sort`, `suggested_term`; category adds `category_id`, `sort`; specials adds `type`, `specials_group` {`category_id`, `name`}, `sort`.
- **product** - `requested_stockcode`, the item fields, `description`, `weight_grams`, `category` {`department`, `aisle`}, `ingredients`, `allergens` {`contains`, `may_contain`, `statement`}, `lifestyle`, `nutrition` {`serving_size`, `servings_per_pack`, `rows[]` {`name`, `per_serving`, `per_100`}}, `country_of_origin` {`country`, `australian_ingredients_percent`, `label`}, `storage`, `warnings`, `directions`, `images`, `variants[]` {`stockcode`, `name`, `size`, `price`, `in_stock`}.
- **categories** - `category_id`, `count`, `categories[]` {`category_id`, `name`, `slug`, `level`, `parent_id`, `is_special`, `children[]`}, `specials_types` {type: category_id}.
- **suggestions** - `query`, `auto_corrected_term`, `count`, `suggestions` (strings).
- **store row** (stores, store, store-stock) - `store_no`, `name`, `division`, `address` {`line1`, `line2`, `suburb`, `state`, `postcode`}, `latitude`, `longitude`, `distance_km`, `phone` (the store's own number), `utc_offset`, `open_now`, `trading_hours[]` {`day`, `hours`, `display`} (the next 7 days, from Today), `facilities`.
- **stores** - `postcode`, `suburb_match` {`suburb`, `state`, `postcode`, `latitude`, `longitude`}, `facility`, `max`, `count`, `stores[]` {`position`, store row}.
- **store-stock** - `stockcode`, `location` {`postcode`, `suburb`, `state`, `latitude`, `longitude`}, `in_stock_only`, `max`, `count`, `available_count`, `stores[]` {`position`, store row, `in_store_available`}.
- **reviews** - `stockcode`, `rating` {`average`, `review_count`, `rating_count`, `distribution` {5, 4, 3, 2, 1}}, `total`, `page`, `page_size`, `max_page`, `count`, `has_more`, `reviews[]` {`position`, `rating`, `body`, `created_at`, `syndicated`, `collected_by`}.

## Guardrails

- Name it "Woolworths Australia (woolworths.com.au, Australia's largest supermarket chain)" on first mention, and always "Woolworths Australia" in titles.
- Price scope: every price is the national online price for a visitor without an account. Never present it as a store's price or as a member price.
- Prices: was prices, savings and tags are "as shown by Woolworths", quoted verbatim. Never call them a real discount, a true saving or the lowest price, and quote "lowest price in 14 days" only as Woolworths' own tag. Give the `fetched_at` time.
- Store stock: yes / no at a store, never a unit count.
- Reviews: summarise; reviewer names are not returned. A syndicated review (`syndicated` true) came to Woolworths from the brand named in `collected_by`, and some say they were written in a promotion: say so when quoting one.
- Not covered: per-store prices, Everyday Rewards member prices, Woolworths New Zealand, delivery slots, the printed catalogue.
- Use: keep any use descriptive - looking up prices, specials and nearby availability for a shopping decision.
- Links and content: refer to products by name and stockcode and to stores by name; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Woolworths' catalogue.
- Terms: Scavio does not store Woolworths data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Woolworths' terms cover how its site may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, stockcodes, store numbers or availability. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `postcode` or `suburb` on stores (or both), no `postcode` or point on store-stock (or both), a `sort` or `type` not listed, a `page` past its limit.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown stockcode, category id or store number, an unknown suburb or a postcode with no store, a category with no products.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api).
- `502` and `503` mean Woolworths data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- `/category`, `/specials` and `/store-stock` are slower: allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.120.0
npm install scavio@0.121.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.woolworths.search({ query: "milk" });
const { data: product } = await scavio.woolworths.product({ stockcode: 88436 });
const { data: specials } = await scavio.woolworths.specials({ type: "half_price" });
const { data: stock } = await scavio.woolworths.storeStock({ stockcode: 208064, postcode: "6160" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.woolworths.search(...)`, `product`, `categories`, `category`, `specials`, `suggestions`, `stores`, `store`, `store_stock` and `reviews`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_woolworths`, `get_woolworths_product`, `get_woolworths_categories`, `get_woolworths_category`, `get_woolworths_specials`, `get_woolworths_suggestions`, `find_woolworths_stores`, `get_woolworths_store`, `get_woolworths_store_stock` and `get_woolworths_reviews`. Woolworths Australia is opt-in: add `woolworths` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.122.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,woolworths"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/woolworths-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [product](https://scavio.dev/docs/woolworths-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [categories](https://scavio.dev/docs/woolworths-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [category](https://scavio.dev/docs/woolworths-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [specials](https://scavio.dev/docs/woolworths-specials?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [suggestions](https://scavio.dev/docs/woolworths-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [stores](https://scavio.dev/docs/woolworths-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [store](https://scavio.dev/docs/woolworths-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [store-stock](https://scavio.dev/docs/woolworths-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api), [reviews](https://scavio.dev/docs/woolworths-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api). Platform page: [scavio.dev/woolworths-api](https://scavio.dev/woolworths-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=woolworths-grocery-prices-api).
