---
name: playstation-direct-api
description: PlayStation Direct API for PlayStation Direct (direct.playstation.com, Sony's own US online store; USD) - what a PS5 console, a DualSense controller, a headset, an accessory, a game or Certified Refurbished hardware costs today as shown by PlayStation Direct, the price it asks now and, during a promotion, the regular price it shows beside it with the promotion's start and end dates, the store's own stock status (in stock, out of stock, coming soon) with its low-stock flag, pre-order and release date, purchasable, the per-order limit, sign-in-to-buy and PlayStation Plus flags, the store's badge (DEAL, EXCLUSIVE, COMING_SOON), category path and compatibility notices (on 2026-12-12 the search "controller" with the DEAL badge, sorted price low to high, counted 38 items, the PlayStation VR2 Sense Controller Charging Station reading 19.99 USD beside a regular 49.99; the DualSense Edge wireless controller, id 1000035016, read 169 USD beside a regular 199 with a promotion ending 2026-12-14, in stock, limit 5 per order; the DualSense Wireless Controller, id 1000039935, read 74 USD, out of stock; with no keyword the whole store listed 205 items). Keyword search or the whole store, up to 100 items a page with the store's total, its five sorts and its filters with counts (playable device, featured games, genre, age rating, several values each), plus category and badge filters; up to 100 products by code in one call, or one by its page link. 2 endpoints, 1 credit each; usually 2 to 15 s, allow 60 s. On busy release days, when the store holds visitors in its waiting room, the answer is an uncharged 503 that says to try again later. US store only. No reviews, search suggestions, stores, other countries or color variants.
version: 1.0.0
tags: playstation-direct, playstation-direct-api, playstationdirect, direct-playstation-com, playstation-direct-prices, playstation-direct-search, playstation-direct-product-data, playstation-direct-in-stock, playstation-direct-stock-status, playstation-direct-pre-order, playstation-direct-release-dates, sony-playstation, ps5, ps5-api, ps5-console, ps5-prices, ps5-accessories, ps5-console-covers, ps5-games, dualsense, dualsense-edge, dualsense-controller, playstation-vr2, psvr2, certified-refurbished, playstation-plus, game-consoles, controllers, headsets, video-games, electronics, pre-order, release-dates, stock-status, product-search, product-data, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/playstationdirect-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=playstation-direct-api

---

# PlayStation Direct API - PS5 Console, Controller and Game Prices, Stock Status, Release Dates

Read PlayStation Direct (direct.playstation.com), Sony's own US online store: PS5 consoles, DualSense controllers, headsets, PlayStation VR2 and other accessories, games, Certified Refurbished hardware and merchandise. Keyword search (or the whole store), and up to 100 products by code in one call. Both endpoints return structured JSON and cost 1 credit each.

**US store only.** PlayStation Direct is served for the United States store, in USD. `country` takes `us` only (the default); no other country is offered.

PlayStation, PS5, DualSense and PlayStation Direct are trademarks of Sony Interactive Entertainment. Scavio is not affiliated with or endorsed by Sony; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs on PlayStation Direct today, whether the store shows it in stock, on pre-order or coming soon, and when it is released.** Search rows carry `id`, `name`, `price`, `list_price`, the promotion's dates, `stock_status`, `low_stock`, `pre_order`, `release_date`, the sign-in-to-buy and PlayStation Plus flags and the store's `badge`. `/product` adds `purchasable`, the per-order limit, the store's release-date wording, the category path and compatibility notices, for up to 100 codes in one call.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Search and product cost 1 credit each; product costs 1 credit for up to 100 codes. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 2 to 15 s; allow 60 s. Set a client timeout of 60 s on every call.
- **Busy release days.** When the store holds visitors in its waiting room (its queue on busy release days), the answer is an uncharged `503` that says to try again later, with `Retry-After` 300. Tell the user so and stop.
- **Prices as shown.** `price` is what PlayStation Direct asks now, in USD. While the store runs a promotion on an item, `list_price` is the regular price it shows beside it and `promotion_start` / `promotion_end` are the promotion's own dates (UTC). Savings are never computed.
- **A DEAL badge is not a price claim.** `badge` is the store's own badge (`DEAL`, `EXCLUSIVE`, `COMING_SOON`). The store can show `DEAL` on an item without a promotional price, so a DEAL badge does not always mean a lower price: state a reduction only when `list_price` is there.
- **Stock is the store's own status.** `stock_status` is `inStock`, `outOfStock` or `comingSoon` as the store shows it, with its `low_stock` flag. The store shows no unit counts.
- **Filters the store did not apply** come back in `unmatched_filters`, and `notes` names them.

Not available: reviews, search suggestions, physical stores (PlayStation Direct has none), other countries, color variants as one product (each color is its own product code), price history and orders.

Why not the official API: PlayStation Direct offers no public product API for its store. This skill reads the store's public pages on request instead, with no account.

See also: `microsoft-store-api` for Xbox hardware on the Microsoft Store, `nintendo-eshop-api` for the Nintendo eShop, `best-buy-product-data` for Best Buy, `target-product-data` for Target, `walmart-product-data` for Walmart and `amazon-product-data` for Amazon. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search PlayStation Direct for PS5 consoles, controllers, headsets, accessories or games by keyword, with prices, regular prices during a promotion and the store's badge
- List the whole store, or one category of it, in the store's sorts (newest, name, price)
- Read one or many PlayStation Direct products by code or link: price, stock status, pre-order, release date, per-order limit and compatibility notices
- Check whether the store shows a console, a controller or a game in stock, out of stock, coming soon or on pre-order right now
- See which items the store marks with its DEAL, EXCLUSIVE or COMING_SOON badge, and their prices as shown
- Filter games by playable device, featured games, genre or age rating

Do not use it for the PlayStation Store's digital catalogue, PlayStation Plus subscriptions, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=playstation-direct-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=playstation-direct-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every PlayStation Direct call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 60 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/playstationdirect/search` | Items for the words typed, or the whole store when no words are sent: up to 100 a page with the store's total, price and regular price with the promotion's dates, stock status and low-stock flag, pre-order, release date, sign-in-to-buy and PlayStation Plus flags and the store's badge; the store's filters with counts and its five sorts | 1 |
| `POST /api/v1/playstationdirect/product` | Up to 100 products by code, or one by its page link: price and regular price with the promotion's dates, stock status and low-stock flag, purchasable, pre-order, release date, the per-order limit, sign-in-to-buy and PlayStation Plus flags, the store's badge, category path and compatibility notices | 1 |

## Workflow

1. **Find items.** `/search` with a `query`, or without one to list the whole store. Send a `sort` and, from an answer's `facets`, filters to narrow it; add `category` (a code from a product's `category_path`) or `badge`.
2. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same `query`, `sort`, `filters` and `page_size`.
3. **Read products.** `/product` with `ids` (up to 100 codes from search rows, 1 credit for all of them), one `id`, or one product page `url`. Codes the store does not know come back in `not_found`.
4. **Answer.** Quote `price`, `list_price` with the promotion's dates, `stock_status`, `pre_order` and `release_date` as the store shows them, with the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into the store's search box, up to 100 characters, e.g. `dualsense`. Leave it out to list the whole store |
| `country` | `us` (the only store served; default) |
| `sort` | `newest` (default, the store's own Most Recent order), `name_asc`, `name_desc`, `price_asc` or `price_desc` |
| `filters` | The store's own filters, one value or a list per facet, as `{facet id: value or [values]}`, e.g. `{"genre": ["Action", "Adventure"]}`, `{"badge": "DEAL"}` or `{"category": "SIECategory112"}`. Facet ids: `playable_device`, `featured_games`, `genre`, `age_rating` (values from `facets[].options[].value` of an answer), `category` (a category code, `category_path[].code` of a product) and `badge` (`DEAL`, `EXCLUSIVE`, `COMING_SOON`). At most 10 values per facet and 20 in all |
| `page` | The page of results, 1-50 (default 1) |
| `page_size` | Items per page, 1-100 (default 24) |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `ids` | Up to 100 product codes in one request, as a list or one string with commas, e.g. `["1000039935", "1000035016"]`. Codes are `items[].id` of search. Send one of `ids`, `id` or `url` |
| `id` | Or one product code, e.g. `1000039935` |
| `url` | Or one product page link, e.g. `https://direct.playstation.com/en-us/buy-accessories/dualsense-wireless-controller` |
| `country` | `us` (the only store served; default) |

Send the query and codes as strings and `page` / `page_size` as numbers.

## Examples

All captured on 2026-12-12 on the US store.

### Search

`/search` with `{"query": "controller", "sort": "price_asc", "filters": {"badge": "DEAL"}}`: `total` 38, `pages` 2, `count` 24, `has_more` true, `unmatched_filters` {}. A row, as shown by PlayStation Direct:

```json
{
  "id": "1000036546",
  "name": "PlayStation VR2 Sense™ Controller Charging Station",
  "url": "https://direct.playstation.com/en-us/buy-accessories/playstation-vr2-sense-controller-charging-station",
  "image": "https://media.direct.playstation.com/is/image/sierialto/PSVR2-Charging-Station-Hero-1",
  "price": 19.99,
  "list_price": 49.99,
  "price_text": "$19.99",
  "list_price_text": "$49.99",
  "promotion_start": "2026-11-16T05:00:00.000Z",
  "promotion_end": "2027-01-05T19:59:59.000Z",
  "stock_status": "inStock",
  "low_stock": false,
  "pre_order": false,
  "release_date": null,
  "sign_in_required": false,
  "ps_plus_required": false,
  "badge": "DEAL",
  "base_product": "1000036546Base"
}
```

Report it as "PlayStation VR2 Sense Controller Charging Station, 19.99 USD as shown by PlayStation Direct, beside a regular price of 49.99 USD during a promotion running to January 5, 2027; shown in stock". The same search listed The Last of Us Part I - PS5 at 29.99 USD beside 69.99, and Certified Refurbished DualSense Wireless Controllers at 44 USD beside 59.

A facet, as the store gives it for these results:

```json
{ "id": "genre", "name": "Genre", "multi_select": true, "options": [{ "value": "Action", "name": "Action", "count": 1, "selected": false }, { "value": "Adventure", "name": "Adventure", "count": 1, "selected": false }] }
```

`keyword_page` is the store page PlayStation Direct shows for the words, when it has one. With no `query`, search lists the whole store (205 items on 2026-12-12).

### Product

`/product` with `{"ids": ["1000039935", "1000035016"]}` (1 credit for both): `count` 2, `not_found` []. One product, as shown by PlayStation Direct:

```json
{
  "id": "1000035016",
  "name": "DualSense Edge® wireless controller",
  "overline": null,
  "base_product": "1000035016Base",
  "price": 169,
  "list_price": 199,
  "price_text": "$169.00",
  "list_price_text": null,
  "promotion_start": "2026-11-16T05:00:00.000Z",
  "promotion_end": "2026-12-14T19:59:59.000Z",
  "stock_status": "inStock",
  "low_stock": false,
  "purchasable": true,
  "pre_order": false,
  "release_date": "2023-01-26T05:00:00.000Z",
  "release_date_text": "Jan 26, 2023",
  "max_order_quantity": 5,
  "sign_in_required": false,
  "ps_plus_required": false,
  "badge": "DEAL",
  "primary_category": "Accessories",
  "category_path": [
    { "code": "SIECategory112", "name": "PS5 Accessories" },
    { "code": "SIECategory102", "name": "Accessories" }
  ],
  "compatibility_notices": []
}
```

Report it as "DualSense Edge wireless controller, 169 USD as shown by PlayStation Direct, beside a regular price of 199 USD during a promotion ending December 14, 2026; shown in stock, limit 5 per order". The other code, the DualSense Wireless Controller (1000039935), read 74 USD with no promotion, `stock_status` "outOfStock", `max_order_quantity` null and the compatibility notice "Compatible with PlayStation®5 console, PC, Mac® and mobile devices."

`SIECategory112` from `category_path` works as `filters.category` in search. A code the store does not know is listed in `not_found`; when none of the codes is known the answer is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def psd(endpoint, body):
    # Usually 2 to 15 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/playstationdirect/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code == 503:
        # the store's waiting room is on, or it is busy: not charged, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Controllers the store marks as DEAL, lowest price first (1 credit)
res = psd("search", {"query": "controller", "sort": "price_asc", "filters": {"badge": "DEAL"}})["data"]
print(res["total"], res["unmatched_filters"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"], i["list_price"], i["promotion_end"], i["stock_status"])

# 2. Up to 100 products in one call (1 credit)
p = psd("product", {"ids": ["1000039935", "1000035016"]})["data"]
for x in p["products"]:
    print(x["name"], x["price"], x["list_price"], x["stock_status"], x["pre_order"], x["release_date_text"], x["max_order_quantity"])
print("not found:", p["not_found"])

# 3. PS5 accessories, newest first (1 credit)
acc = psd("search", {"filters": {"category": "SIECategory112"}, "page_size": 100})["data"]
print(acc["total"], [(i["name"], i["price"]) for i in acc["items"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("PlayStation Direct"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `sort`, `filters`, `unmatched_filters`, `page`, `page_size`, `total`, `pages`, `count`, `has_more`, `items` [{`id`, `name`, `url`, `image`, `price`, `list_price`, `price_text`, `list_price_text`, `promotion_start`, `promotion_end`, `stock_status`, `low_stock`, `pre_order`, `release_date`, `sign_in_required`, `ps_plus_required`, `badge`, `base_product`}], `facets` [{`id`, `name`, `multi_select`, `options` [{`value`, `name`, `count`, `selected`}]}], `sorts`, `keyword_page`, `notes`.
- **product** - `store`, `country`, `currency`, `requested`, `url`, `count`, `products` [{`id`, `name`, `overline`, `base_product`, `price`, `list_price`, `price_text`, `list_price_text`, `promotion_start`, `promotion_end`, `stock_status`, `low_stock`, `purchasable`, `pre_order`, `release_date`, `release_date_text`, `max_order_quantity`, `sign_in_required`, `ps_plus_required`, `badge`, `primary_category`, `category_path` [{`code`, `name`}], `compatibility_notices` [{`text`, `bold`}]}], `not_found`, `notes`.

Prices are numbers in USD; `price_text` and `list_price_text` are the store's own text where it gives one. `list_price` and the promotion dates are `null` when no promotion runs. `sign_in_required` true means the store sells the item only to signed-in shoppers (price and status are still shown); `ps_plus_required` true means it is offered to PlayStation Plus members only. `max_order_quantity` is the store's own per-order limit, `null` when it sets no number (a compatibility notice can still state one). `release_date` is the store's own street date (UTC) and `release_date_text` its own wording. `category_path` runs from the item's own category to the top. Products come back in the order the codes were asked.

## Guardrails

- Name the store on first mention as "PlayStation Direct (direct.playstation.com, US)" and give every price in USD. Never call this an official PlayStation or Sony API, and never suggest that Sony is involved: Scavio is not affiliated with or endorsed by Sony Interactive Entertainment.
- Prices: every price is "as shown by PlayStation Direct" at the `fetched_at` time. State a reduction only when `list_price` is there, and quote both figures with the promotion's end date. A `DEAL` badge alone is not a lower price.
- Stock: quote `stock_status`, `low_stock`, `pre_order` and `release_date` as the store's own online status at that moment. Never present them as unit counts, and never predict when an item will be available.
- Busy release days: when the waiting room is on, say so plainly and stop. Never suggest ways around the store's waiting room, and never call again and again to get through it.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its stock status or its release date at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item, a price or the store's queue. Scavio does not store PlayStation Direct data: each call fetches the public page at the moment the request asks for it, with no response cache. PlayStation Direct's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and code; do not link to PlayStation Direct pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never reserves and never orders anything.
- Never fabricate prices, codes, stock statuses, badges or release dates. Only return what the API returned.

## Failure handling

- `503` with "PlayStation Direct is holding visitors in its waiting room right now (the store's queue is active). Nothing was charged: try again later." means the store's waiting room is on, as it can be on busy release days. It is not charged. **Tell the user that PlayStation Direct is holding visitors in its waiting room and that they can ask again later, then stop.** Do not retry in a loop. `Retry-After` is 300 seconds: the earliest time for a new call, and only when the user asks again.
- Any other `503` means the store is busy right now (`Retry-After` 5 seconds), and `502` means the data could not be read right now. Neither is charged. Try once more after `Retry-After` or a few seconds, then tell the user.
- `404` means not found, and it is charged: none of the product codes asked is known to the store (`PlayStation Direct has no product ... (take id from search)`), a page link with no product, or a search the store answers as not found. Some unknown codes among known ones are listed in `not_found` in a normal answer. Take codes from a previous answer rather than guessing them.
- An empty answer is charged too: no items for a search, no more items past a page. `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us`; a `query` over 100 characters or one without a letter or digit; a `sort` outside the list; `filters` that are not an object, a facet id outside the list, a value with a colon, a `category` that is not a category code, more than 10 values for one facet or 20 in all; a `page` outside 1-50 or `page_size` outside 1-100. On product, none of `id`, `ids` or `url`, more than one of them, a code that is not the store's product code (5 to 12 digits), more than 100 codes, or a link that is not a PlayStation Direct product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=playstation-direct-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.126.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.playstationdirect.search({ query: "controller", sort: "price_asc", filters: { badge: "DEAL" } });
const { data: all } = await scavio.playstationdirect.search({ page_size: 100 });
const { data: products } = await scavio.playstationdirect.product({ ids: ["1000039935", "1000035016"] });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.playstationdirect.search(...)` and `client.playstationdirect.product(...)`, with the same parameter names as keyword arguments: `client.playstationdirect.search(query="dualsense", sort="price_asc")`, `client.playstationdirect.product(ids=["1000039935", "1000035016"])`. Allow 60 s on every call.

## MCP

The Scavio MCP server exposes both endpoints as tools: `search_playstationdirect` and `get_playstationdirect_product`. PlayStation Direct is opt-in: add `playstationdirect` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,playstationdirect"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/playstationdirect-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=playstation-direct-api), [product](https://scavio.dev/docs/playstationdirect-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=playstation-direct-api). Platform page: [scavio.dev/playstationdirect-api](https://scavio.dev/playstationdirect-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=playstation-direct-api).
