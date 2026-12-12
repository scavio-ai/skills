---
name: michael-kors-api
description: Michael Kors API for Michael Kors' own online shops (michaelkors.com in the US in English or Spanish and in Canada in English or French, michaelkors.co.uk, michaelkors.de and michaelkors.fr; handbags, wallets, watches, jewelry, shoes, clothing and the outlet section, each shop in its own language and currency) - what a Michael Kors handbag, watch or pair of shoes costs today as shown by Michael Kors, the price it shows now (a range when colors or sizes differ) and the price it shows struck through, the site's own discount text and offer callouts, the line it names (Michael Kors Collection, MICHAEL Michael Kors, Michael Kors Outlet) and the other colors of each style, and for one product every color and size with the site's selectable and in-stock flags, the UPC once a variant is picked, the site's discount figure, its availability flags, the item's details (materials, measurements), images and the review rating with its count (on 2026-12-12 the US search "crossbody" counted 255 items, the Bryant Medium Signature Logo Camera Crossbody Bag at 47.99 to 189.50 USD beside a struck-through 189.50 with the text Up to 74% OFF; the Voyager Large Color-Block Signature Logo Tote Bag from the outlet read 95.20 USD beside 398.00 with a discount of 76% as the site shows it, available online, 4.8 stars from 937 reviews). Keyword search in all five countries and category listings on the US and Canada shops, 12 rows a page by default and up to 48, the shop's own sorts, its filters with counts (color, category, size, gender, bag group and more) and a price range; one product by id or link, with color and size to pick one variant. 3 endpoints, 1 credit each; usually 2 to 10 s (the gb, de and fr shops up to 20 s), allow 60 s. No store stock, store locator, review text, search suggestions, category tree or other countries.
version: 1.0.0
tags: michael-kors, michael-kors-api, michaelkors, michaelkors-com, michael-kors-outlet, michael-kors-handbags, michael-kors-bags, michael-kors-purses, michael-kors-watches, michael-kors-shoes, michael-kors-wallets, michael-kors-prices, michael-kors-sale, michael-kors-search, michael-kors-product-data, michael-kors-canada, michael-kors-uk, michael-kors-germany, michael-kors-france, michael-michael-kors, michael-kors-collection, jet-set, voyager, crossbody-bags, tote-bags, shoulder-bags, handbags, wallets, watches, jewelry, shoes, clothing, designer-handbags, outlet, colors, sizes, upc, product-ratings, product-search, product-data, fashion, ecommerce, usd, cad, gbp, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/michaelkors-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api

---

# Michael Kors API - Handbag, Watch and Outlet Prices, Colors, Sizes

Read Michael Kors' own online shops: handbags, wallets, watches, jewelry, shoes, clothing and the outlet section, which is sold on the same shops. Keyword search, one category listing and one product in full. All three endpoints return structured JSON and cost 1 credit each.

**Five countries, each shop in its own language and currency.** Pick the shop with `country` and, where it has two languages, `language`: `us` (`en` default or `es`, USD), `ca` (`en` default or `fr`, CAD), `gb` (English, GBP), `de` (German, EUR) and `fr` (French, EUR). Default `us` in English. Every answer carries `store` "Michael Kors", `country`, `language` and `currency`. `/category` serves the `us` and `ca` shops only; for `gb`, `de` and `fr` use `/search`.

Michael Kors and its marks are trademarks of their owner. Scavio is not affiliated with or endorsed by Michael Kors; this skill reads the public pages of its shops on request. Michael Kors is not Michaels, the arts and crafts store: for Michaels use `michaels-craft-prices-api`.

**The job this skill is for: what a Michael Kors handbag, watch, pair of shoes or outlet item costs today in one country, the struck-through price and the discount text the site shows beside it, its offer callouts, and for one product every color and size with the site's own stock flags.** Search and category rows carry `id`, `style_id`, `name`, `brand_line`, `url`, `image`, `price`, `price_max`, `price_text`, `was_price`, `was_price_text`, `discount_text`, `promotions` and `colors`. `/product` adds `upc`, `discount_percent`, `available`, `ready_to_order`, `availability_messages`, `in_stock_date`, `preorder`, `coming_soon`, `final_sale`, `store_pickup_offered`, `colors` and `sizes` with flags, `details`, `images` and `rating`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty search are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 10 s (the gb, de and fr shops up to 20 s); allow 60 s.** Set that client timeout.
- **Prices as shown, in the shop's currency.** `price` is the price Michael Kors shows now (the lowest when it shows a range across colors or sizes, `price_max` the highest) and `was_price` the price it shows struck through. `price_text`, `was_price_text` and `discount_text` are the site's own text. `promotions` are the site's offer callouts, returned as shown: an extra reduction they name (e.g. "EXTRA 40% OFF PRICE AS MARKED") is not applied to `price`. Savings are never computed.
- **Stock is the site's own online flags.** `colors[].in_stock`, `sizes[].in_stock`, `selectable`, `available` and `ready_to_order` are the site's flags for its online shop. There are no unit counts and no store stock; `store_pickup_offered` only says the site offers store pickup for the item.
- **A rating, not review text.** `rating` is the review average and count the site shows for the style (null when it shows none). Review texts are not returned.
- **Category on the us and ca shops only.** A category link is read on the US shop in English; for the US shop in Spanish and the Canada shop send the category `id` (`category_id` of an answer: the same ids serve both shops in every language).

Not available: store stock, the store locator, review text, search suggestions, the category tree, other countries (the Netherlands, Australia, Mexico and the rest), price history and orders.

Why this skill: no account or sign-in is needed. It reads the public pages of the Michael Kors shops on request and returns them as structured JSON.

See also: `coach-api` for Coach and Kate Spade Outlet, `louis-vuitton-api` for Louis Vuitton, `victorias-secret-api` for Victoria's Secret, `nordstrom-product-data` for Nordstrom and `macys-product-data` for Macy's. Compare prices only with each answer's date and currency.

## When to trigger

Use this skill when the user asks to:
- Search Michael Kors for a handbag, crossbody bag, tote, wallet, watch, piece of jewelry, pair of shoes or clothing by name or keyword, with the price, struck-through price, discount text and offer callouts as shown
- Compare what one Michael Kors item costs in the US, Canada, the UK, Germany and France, each in its own currency
- List one Michael Kors category on the US or Canada shop (e.g. women's crossbody bags, men's watches, outlet totes, sale), narrowed by the site's own filters (color, size, bag group, gender and more) or a price range, and sorted by price, newest, featured or top rated
- Read one Michael Kors product: the price as shown, the struck-through price and discount figure, every color and size with the site's selectable and in-stock flags, the UPC of one variant, the line it belongs to, its details (materials, measurements), images and its review rating with the count

Do not use it for Michaels (the craft store), store stock, store addresses, review text, search suggestions, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Michael Kors call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 10 s (the gb, de and fr shops up to 20 s); allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/michaelkors/search` | What the shop's own search finds for the words typed, in any of the five countries: 12 rows a page by default and up to 48, with the site's total, the price as shown (a range when colors or sizes differ), the struck-through price, the site's discount text and offer callouts, the line it names and the other colors of each style; the site's filters with counts and the shop's sorts | 1 |
| `POST /api/v1/michaelkors/category` | One category of the US or Canada shop by its link or id (e.g. women's crossbody bags, men's watches, outlet totes, sale): the same rows, filters and sorts as search, with the category's id and title | 1 |
| `POST /api/v1/michaelkors/product` | One product by its id or link, in any of the five countries: the price as shown, the struck-through price and discount figure, availability flags and messages, every color and size with the site's selectable and in-stock flags, the UPC once a variant is picked, the offer callouts, the item's details, images and the review rating with its count | 1 |

## Workflow

1. **Pick the shop.** `country` (`us`, `ca`, `gb`, `de`, `fr`) and, for `us` and `ca`, `language`. Send the same pair on every call of one question.
2. **Find the items.** `/search` with a `query`, or on the `us` and `ca` shops `/category` with a category `url` (US shop in English) or `id` (`category_id` of an earlier answer, e.g. `womens-crossbody-bags`).
3. **Narrow and sort.** Send `filters` as an object of facet id to one value or a list, from `facets[].id` and `facets[].options[].value` of a previous answer (e.g. `{"color_family_label": "Black"}`); several values of one facet match any of them. Add `price_min` / `price_max` in the shop's currency and a `sort` from the answer's `sorts`. Values the site did not apply come back in `unmatched_filters`.
4. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same inputs and `page_size`.
5. **Read a product.** `/product` with `id` (`items[].id` of search or category) and the same `country` and `language`, or with one product `url`. To pick one variant, add `color` (`colors[].id`) and `size` (`sizes[].id`).
6. **Answer.** Quote `price`, `was_price` and `discount_text` as the site shows them, in the answer's `currency`, the stock flags as the site's own, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the shop's search box, up to 100 characters, with at least one letter or digit, e.g. `crossbody` |
| `country` | `us` (default), `ca`, `gb`, `de` or `fr` |
| `language` | `us`: `en` (default) or `es`; `ca`: `en` (default) or `fr`. `gb` is `en`, `de` is `de`, `fr` is `fr` |
| `sort` | `relevance` (default, the site's own order) or a sort the shop offers: `us` and `ca` offer `featured`, `new_arrivals`, `price_asc`, `price_desc`, `top_rated`; `de` and `fr` offer `best_matches`, `featured`, `new_arrivals`, `price_asc`, `price_desc`; `gb` offers `best_matches`, `featured`, `price_asc`, `price_desc`. `sorts` in an answer lists them |
| `filters` | The site's own filters: an object of facet id to one value or a list, up to 6 facets and 10 values each, from `facets[].id` and `facets[].options[].value` of an answer (e.g. `color_family_label`, `gender`, `refinement_gift_category`, `refinementSize`, `refinement_bag_group`) |
| `price_min`, `price_max` | Lowest and highest price in the shop's currency, 0-1000000 (`price_min` not above `price_max`) |
| `page` | The page of results, 1-100 (default 1) |
| `page_size` | Rows a page, 1-48 (default 12, as on the site's own page) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `url` | A category link on www.michaelkors.com, the US shop in English, e.g. `https://www.michaelkors.com/women/handbags/crossbody-bags/`. Send `url` or `id` |
| `id` | Or a category id as the site names it: `category_id` of an earlier category answer, e.g. `womens-crossbody-bags`. The same ids serve the `us` and `ca` shops in every language; use `id` for the US shop in Spanish and the Canada shop |
| `country` | `us` (default) or `ca`. For `gb`, `de` and `fr` use search |
| `language` | As on search |
| `sort`, `filters`, `price_min`, `price_max`, `page`, `page_size` | As on search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | Michael Kors' product id: `items[].id` of search or category (style and color, e.g. `35S5SV6T7B_1596`), a style id (`35S5SV6T7B`) or a variant id. Send `id` or `url` |
| `url` | Or one product link on a shop served here (www.michaelkors.com incl. its Spanish US and Canada pages, www.michaelkors.co.uk, www.michaelkors.de, www.michaelkors.fr); its country, language and selected color are read from it |
| `color` | A color id from `colors[].id` of an answer, e.g. `2615` |
| `size` | A size id from `sizes[].id` of an answer (a shoe size such as `7.5` is accepted too) |
| `country`, `language` | As on search, with `id`. With `url` they may be left out; if sent they must match the link |

Send the query, ids and filter values as strings and `page`, `page_size`, `price_min` and `price_max` as numbers.

## Examples

All captured on 2026-12-12 on the US shop in English.

### Search

`/search` with `{"query": "crossbody", "sort": "price_asc"}`: `total` 255, `total_pages` 22, `count` 12, `has_more` true, `unmatched_filters` {}. One row (link and image left out), as shown by Michael Kors:

```json
{
  "id": "32S5GYTC5V_0301",
  "style_id": "32S5GYTC5V",
  "name": "Bryant Medium Signature Logo Camera Crossbody Bag",
  "brand_line": "MICHAEL Michael Kors",
  "price": 47.99,
  "price_max": 189.5,
  "price_text": "$47.99 - $189.50",
  "was_price": 189.5,
  "was_price_text": "$189.50",
  "discount_text": "Up to 74% OFF",
  "promotions": ["EXTRA 40% OFF PRICE AS MARKED"],
  "colors": [{ "id": "0632", "name": "DEEP RED" }, { "id": "0301", "name": "LODEN" }, { "id": "1717", "name": "BALLET" }]
}
```

Report it as "Bryant Medium Signature Logo Camera Crossbody Bag (MICHAEL Michael Kors, id 32S5GYTC5V_0301), 47.99 to 189.50 USD as shown by Michael Kors beside a struck-through 189.50, with the site's text Up to 74% OFF and its callout EXTRA 40% OFF PRICE AS MARKED (not applied to the price); 3 colors". The same page carried an outlet row, the Voyager Extra-Small Signature Logo Convertible Crossbody Bag with `brand_line` "Michael Kors Outlet", at 47.99 to 60 USD beside 328.

The answer listed four facets with the site's counts: Color (`color_family_label`, 13 options such as Black 81 and Brown 121), Category (`refinement_gift_category`: handbags 222, mens_bags 33), Size (`refinementSize`) and Gender (`gender`: female 222, male 33). One facet option, as the site gives it:

```json
{ "value": "Black", "name": "Black", "group": null, "count": 81, "selected": false }
```

### Category

`/category` with `{"url": "https://www.michaelkors.com/women/handbags/crossbody-bags/", "filters": {"color_family_label": "Black"}}`: `category_id` "womens-crossbody-bags", `title` "Women's Black Crossbody Bags", `total` 35, `total_pages` 3, `count` 12, `has_more` true; the Black option of `color_family_label` came back with `selected` true. One row (link and image left out):

```json
{
  "id": "32F6GNXT1L_0001",
  "style_id": "32F6GNXT1L",
  "name": "Hamilton Extra-Small Leather Crossbody Bag",
  "brand_line": "MICHAEL Michael Kors",
  "price": 179.5,
  "price_max": null,
  "price_text": "$179.50",
  "was_price": null,
  "was_price_text": null,
  "discount_text": null,
  "promotions": [],
  "colors": [{ "id": "0301", "name": "LODEN" }, { "id": "0632", "name": "DEEP RED" }, { "id": "0201", "name": "CHOCOLATE" }, { "id": "0001", "name": "BLACK" }, { "id": "0230", "name": "LUGGAGE" }]
}
```

Report it as "Hamilton Extra-Small Leather Crossbody Bag (id 32F6GNXT1L_0001), 179.50 USD as shown by Michael Kors, no struck-through price; 5 colors". That listing offered the facets `color_family_label`, `refinement_bag_size` (Extra Small 14, Medium 7, Large 3 ...) and `refinement_bag_group` (Bryant 5, Hudson 5, Hamilton 3 ...). The same listing on the Canada shop in French is `{"id": "womens-crossbody-bags", "country": "ca", "language": "fr"}`.

### Product

`/product` with `{"id": "35S5SV6T7B_1596"}` (link and images left out, details shortened):

```json
{
  "store": "Michael Kors",
  "country": "us",
  "language": "en",
  "currency": "USD",
  "requested": "35S5SV6T7B_1596",
  "unmatched": {},
  "product": {
    "id": "785343216",
    "style_id": "35S5SV6T7B",
    "type": "variant",
    "name": "Voyager Large Color-Block Signature Logo Tote Bag",
    "brand_line": "Michael Kors Outlet",
    "upc": "197853432161",
    "currency": "USD",
    "price": 95.2,
    "price_max": null,
    "price_text": "$95.20",
    "was_price": 398,
    "was_price_text": "$398.00",
    "discount_percent": 76,
    "available": true,
    "ready_to_order": true,
    "availability_messages": [],
    "in_stock_date": null,
    "preorder": false,
    "coming_soon": false,
    "final_sale": null,
    "store_pickup_offered": true,
    "color": "1596",
    "size": null,
    "colors": [
      { "id": "2615", "name": "PALE BLUE MULTI", "selected": false, "selectable": true, "in_stock": true },
      { "id": "2970", "name": "ROSEWOOD MULTI", "selected": false, "selectable": true, "in_stock": true },
      { "id": "2326", "name": "MAROON", "selected": false, "selectable": true, "in_stock": true },
      { "id": "1596", "name": "OPWHT MULTI", "selected": true, "selectable": true, "in_stock": true }
    ],
    "sizes": [],
    "promotions": ["EXTRA 20% OFF PRICE AS MARKED", "+12% OFF CODE: DOUBLESDAY"],
    "details": ["Tote bag", "Logo-print canvas", "Silver-tone hardware", "6\"W X 11\"H X 12\"D", "Handle drop: 8.5\""],
    "rating": { "average": 4.8, "count": 937 }
  }
}
```

Report it as "Voyager Large Color-Block Signature Logo Tote Bag from the Michael Kors Outlet line (style 35S5SV6T7B, color OPWHT MULTI, UPC 197853432161), 95.20 USD as shown by Michael Kors beside a struck-through 398.00, the site's discount figure 76%; the site's callouts EXTRA 20% OFF PRICE AS MARKED and +12% OFF CODE: DOUBLESDAY are not applied to that price; available online, the other 3 colors shown in stock; 4.8 stars from 937 reviews". That answer's details had 10 lines. The style has one size, so the style-color id came back as its one variant with a UPC; for a style with sizes, send `size` (and `color`) to get the variant's id, UPC, price and flags.

A product id or link the shop does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def michaelkors(endpoint, body):
    # usually 2 to 10 s (the gb, de and fr shops up to 20 s); allow 60 s
    r = requests.post(f"{BASE}/api/v1/michaelkors/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the shop is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Keyword search on the US shop, price low to high (1 credit)
res = michaelkors("search", {"query": "crossbody", "sort": "price_asc"})["data"]
print(res["total"], res["total_pages"], res["unmatched_filters"])
for i in res["items"]:
    print(i["id"], i["name"], i["brand_line"], i["price"], i["price_max"], i["was_price"], i["discount_text"])

# 2. One category on the Canada shop in French, black only (1 credit)
cat = michaelkors("category", {"id": "womens-crossbody-bags", "country": "ca", "language": "fr", "filters": {"color_family_label": "Black"}})["data"]
print(cat["title"], cat["currency"], cat["total"])

# 3. One product with its colors, sizes and rating (1 credit)
p = michaelkors("product", {"id": "35S5SV6T7B_1596"})["data"]["product"]
print(p["name"], p["price"], p["was_price"], p["discount_percent"], p["available"], p["rating"])
print([(c["id"], c["name"], c["in_stock"]) for c in p["colors"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Michael Kors"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `query`, `sort`, `filters`, `price_min`, `price_max`, `unmatched_filters`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `style_id`, `name`, `brand_line`, `url`, `image`, `price`, `price_max`, `price_text`, `was_price`, `was_price_text`, `discount_text`, `promotions`, `colors` [{`id`, `name`}]}], `facets` [{`id`, `name`, `options` [{`value`, `name`, `group`, `count`, `selected`}]}], `sorts`, `notes`.
- **category** - `store`, `country`, `language`, `currency`, `requested`, `category_id`, `title`, then as search from `sort` on.
- **product** - `store`, `country`, `language`, `currency`, `requested`, `unmatched`, `product` {`id`, `style_id`, `type`, `name`, `brand_line`, `upc`, `url`, `currency`, `price`, `price_max`, `price_text`, `was_price`, `was_price_text`, `discount_percent`, `available`, `ready_to_order`, `availability_messages`, `in_stock_date`, `preorder`, `coming_soon`, `final_sale`, `store_pickup_offered`, `color`, `size`, `colors` [{`id`, `name`, `selected`, `selectable`, `in_stock`}], `sizes` [{`id`, `name`, `selected`, `selectable`, `in_stock`}], `promotions`, `details`, `images`, `rating` {`average`, `count`}}, `notes`.

Prices are numbers in the answer's `currency`; `price_text`, `was_price_text` and `discount_text` are the site's own text. `id` on a row is the style and color and the key for `/product`; `colors` on a row are the other colors the site shows for the style. `brand_line` is the line the site names on the item (Michael Kors Collection, MICHAEL Michael Kors, Michael Kors Outlet, Michael Kors). `total` is the site's own count; the size facet shows no counts. `unmatched` on product lists a `color` or `size` the site did not select. Some names on the Canada shop in French come back in English, as the site shows them.

## Guardrails

- Name the shop with its country on first mention, e.g. "Michael Kors (michaelkors.com, US)" or "Michael Kors (michaelkors.de)", and give every price in the answer's `currency`. Never call this an official Michael Kors API, and never suggest that Michael Kors is involved: Scavio is not affiliated with or endorsed by Michael Kors.
- Prices: every price is "as shown by Michael Kors" at the `fetched_at` time. Quote `was_price`, `discount_text` and `discount_percent` only as the site shows them; never compute a saving, never apply a callout from `promotions` to a price, never call a price the lowest, and never convert between currencies.
- Stock: quote the in-stock and availability flags as the site's own online flags at that moment. Never present them as a unit count or as store stock, and never predict when a color or size will be back.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its colors and sizes or its rating at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a size, a color or a price. Scavio does not store Michael Kors data: each call fetches the public page at the moment the request asks for it, with no response cache. Michael Kors' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not link to Michael Kors pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never adds to a bag, never reserves and never orders anything.
- Never fabricate prices, ids, UPCs, colors, sizes, stock flags or ratings. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Michael Kors is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Michael Kors is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product the shop does not have (`Michael Kors' us shop has no product ... (take id from search or a product link).`), a category id the shop does not have (`Michael Kors' us shop has no category ... (take category_id from an answer, or send a category link).`) or a category link it does not have. Take ids from a previous answer rather than guessing them.
- An empty answer is charged too: no products for a search ("Michael Kors shows no results for this search here."), no products in a category with these filters ("Michael Kors shows no products in this category with these filters."), no more results past a page. `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, one over 100 characters or without a letter or digit; a `country` outside the five, or a `language` the country does not offer; a `sort` the shop does not offer (the message lists the shop's sorts); `filters` that are not an object of facet id to values, more than 6 facets, more than 10 values for one facet, a value containing "|" or a facet given twice; a `price_min` above `price_max`; a `page` outside 1-100 or a `page_size` outside 1-48; `/category` for `gb`, `de` or `fr`; neither or both of `id` and `url`; a category link that is not a listing on the US shop in English (other shops take `id`); an `id` that is not a category id or a product id; a `url` that is not a product link on a shop served here; a `country` or `language` that does not match the link; a `color` or `size` that is not an id from an answer.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api).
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
const { data: res } = await scavio.michaelkors.search({ query: "crossbody", sort: "price_asc" });
const { data: list } = await scavio.michaelkors.category({ id: "womens-crossbody-bags", country: "ca", language: "fr" });
const { data: product } = await scavio.michaelkors.product({ id: "35S5SV6T7B_1596" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.michaelkors.search(...)`, `client.michaelkors.category(...)` and `client.michaelkors.product(...)`, with the same parameter names as keyword arguments: `client.michaelkors.search(query="crossbody", country="gb")`, `client.michaelkors.category(url="https://www.michaelkors.com/women/handbags/crossbody-bags/", sort="price_asc")`, `client.michaelkors.product(id="35S5SV6T7B_1596", country="de")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_michaelkors`, `get_michaelkors_category` and `get_michaelkors_product`. Michael Kors is opt-in: add `michaelkors` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,michaelkors"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/michaelkors-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api), [category](https://scavio.dev/docs/michaelkors-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api), [product](https://scavio.dev/docs/michaelkors-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api). Platform page: [scavio.dev/michaelkors-api](https://scavio.dev/michaelkors-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=michael-kors-api).
