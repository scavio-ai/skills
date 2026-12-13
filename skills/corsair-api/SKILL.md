---
name: corsair-api
description: Corsair API for Corsair's own online store in 11 store-languages across 10 countries (keyboards, mice, headsets, PC components and cases, power supplies, cooling, memory and streaming gear, including the Elgato and SCUF items it sells; the US in USD, Canada in CAD in English or French, the UK in GBP, Germany, France, Spain and Italy in EUR, Poland in PLN, Sweden in SEK and Japan in JPY, each in its own currency and language) - what a Corsair keyboard, mouse, headset, power supply or other item costs today as shown by Corsair, the current price, the original price Corsair shows next to it and the discount it shows, Corsair's own stock state, the unit figure in Corsair's own product data exactly as given (0 or below for an item sold on backorder) with the backorder ship dates shown, badges, bundle contents with Corsair's own MSRP and bundle prices, the delivery estimate, and for one product its options and every variant with its SKU, price and stock state, the tech specs and images (on 2026-12-13 the US search keyboard counted 196 items by Corsair's figure; the US gaming-headsets category listed 53 items with 9 filters; the K65 PLUS WIRELESS 75% RGB Mechanical Gaming Keyboard - Cyberpunk 2077 Arasaka White Edition, SKU CH-91D401M-NA, read 149.99 USD beside an original price of 169.99 with a discount of 20 shown, in stock, 72 units in Corsair's data, delivery estimate 3-4 days, 31 tech spec lines). Store search, one page of up to 36 items in Corsair's relevance order; one category, up to 24 items, page 1, in Corsair's featured order, newest, popular or by price, narrowed by up to 6 of Corsair's own filters, with every filter and its counts; one product by its link or SKU. 3 endpoints, 1 credit each; usually 3 to 12 s, allow 60 s. No search paging, sorts or filters, category pages past the first, ratings or reviews, suggestions, store stock, Brazil, Korea or other countries, or ordering.
version: 1.0.0
tags: corsair, corsair-api, corsair-com, corsair-store, corsair-store-api, corsair-keyboards, corsair-mice, corsair-headsets, corsair-power-supply, corsair-psu, corsair-cases, corsair-cooling, corsair-memory, corsair-prices, corsair-search, corsair-category, corsair-product-data, corsair-bundles, corsair-tech-specs, corsair-sku, elgato, scuf, gaming-keyboards, mechanical-keyboards, gaming-mice, gaming-headsets, pc-components, pc-cases, power-supplies, cpu-coolers, memory, streaming-gear, pc-gaming, computer-hardware, electronics, product-search, product-data, category-listing, tech-specs, stock-status, backorder, ecommerce, usd, cad, gbp, eur, pln, sek, jpy, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/corsair-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api

---

# Corsair API (corsair.com) - Gaming Keyboard, Mouse, Headset and PC Component Prices, Stock, Specs

Read Corsair's own online store: Corsair keyboards, mice, headsets, PC components and cases, power supplies, cooling, memory and streaming gear, and the Elgato and SCUF items the store sells. Store search, one category listing with Corsair's own sorts and filters, and one product in full. All three endpoints return structured JSON and cost 1 credit each.

**Eleven store-languages in ten countries.** `country` picks the store, and with it the currency and the language of product names; Canada also takes `language`. Each store has its own prices:

| `country` | Store | Currency | Language |
|---|---|---|---|
| `us` (default) | United States | USD | English |
| `ca` | Canada | CAD | English (default) or French (`language` `fr`) |
| `gb` (`uk` is accepted) | United Kingdom | GBP | English |
| `de` | Germany | EUR | German |
| `fr` | France | EUR | French |
| `es` | Spain | EUR | Spanish |
| `it` | Italy | EUR | Italian |
| `pl` | Poland | PLN | Polish |
| `se` | Sweden | SEK | Swedish |
| `jp` | Japan | JPY | Japanese |

Corsair, Elgato and SCUF are trademarks of their owner. Scavio is not affiliated with, endorsed by or sponsored by Corsair, Elgato or SCUF; Scavio fetches the public page on request.

**The job this skill is for: what a Corsair keyboard, mouse, headset, PC component or bundle costs today in one of the stores, the original price and discount Corsair shows beside it, Corsair's own stock state and unit figure, and for one product its variants, bundle contents and tech specs.** Search and category rows carry `sku`, `name`, `url`, `brand`, `kind`, `price`, `regular_price`, `discount`, `price_max`, `stock_status`, `inventory`, `backorder`, `not_sellable`, `badge`, `label`, `free_shipping`, `delivery_days`, `variant_count`, `categories`, `bundle_items` and `image`. `/product` returns the same price and stock fields plus `availability`, `options`, `variants`, `tech_specs` and `images`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`, such as an unknown category or a SKU the store does not list) and a search Corsair matches nothing for are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 3 to 12 s; allow 60 s.** Set a client timeout of 60 s on every endpoint.
- **Prices as shown.** `price` is the current price Corsair shows, in the store's currency; `regular_price` the original price Corsair shows next to it and `discount` the saving Corsair shows (null when it shows none). Savings are never computed. Every price field is null when Corsair shows no price for an item.
- **Corsair's own stock data.** `stock_status` is Corsair's own stock state (`in_stock` or `out_of_stock`). `inventory` is the unit figure in Corsair's own product data, exactly as given: it can be 0 or below for an item sold on backorder, where `backorder` carries the ship dates Corsair shows. The figures are shared between stores: the UK, German, French, Spanish, Italian and Swedish stores read one figure, and so do the US and Canadian stores. They are online store figures; there is no store stock.
- **Search: one page, up to 36 items.** In Corsair's relevance order, with Corsair's own total for the words. Corsair's search offers no further pages, sorts or filters: use `/category` for sorted and filtered lists. Words Corsair matches nothing for answer `no_match` true with no items.
- **Category: page 1 only, up to 24 items.** In the sort asked for, narrowed by up to 6 of Corsair's own filters; `total` is Corsair's count for the category and filters. To see other items, change the sort or narrow with filters. Filter ids Corsair does not apply to the category come back in `filters_ignored`.

Not available: search paging, sorts or filters; category pages past the first; ratings and reviews; search suggestions; store stock (the online store only); Brazil, Korea and other countries; ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `dell-api` for Dell, `msi-store-api` for the MSI Store, `asus-store-api` for the ASUS Store, `lenovo-api` for Lenovo, `newegg-api` for Newegg and `best-buy-product-data` for Best Buy.

## When to trigger

Use this skill when the user asks to:
- Search Corsair's store in the US, Canada, the UK, Germany, France, Spain, Italy, Poland, Sweden or Japan for keyboards, mice, headsets, power supplies, cases, coolers, memory or streaming gear, with each item's price, original price and discount as shown, stock state, unit figure, backorder ship dates, badges and bundle contents
- List one Corsair category (for example gaming keyboards, gaming headsets, gaming mice or power supplies) in Corsair's featured order, newest, popular or by price, narrowed by Corsair's own filters (switch type, connection, colour, in stock only and more), with every filter and its counts
- Read one Corsair product by its link or SKU: price, original price and discount as shown, stock state, unit figure, options (colour, layout, wattage) with every variant's SKU, price and stock state, bundle contents, tech specs and images

Do not use it for ratings or reviews, search suggestions, store stock, Corsair stores outside the ten countries, or to sign in, add to a cart or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Corsair call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 3 to 12 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/corsair/search` | One page of Corsair's store search (up to 36 items) for the words typed, in Corsair's relevance order, with Corsair's total: each item's SKU, name in the store's language, link, kind (single, with options, or bundle with its bundle items), price, original price and discount as shown, stock state, unit figure, backorder ship dates, badge, delivery estimate, variant count, categories (with the slug `/category` takes) and image | 1 |
| `POST /api/v1/corsair/category` | One category (a slug such as `keyboards`, `gaming-headsets`, `gaming-mouse`, `psu` or `keyboards/tkl-keyboards`, or a category link): up to 24 items, page 1, in Corsair's featured order, newest, popular or by price, narrowed by up to 6 of Corsair's own filters, with the same item fields as search, Corsair's total, the category title, every filter with its value counts, the filters Corsair did not apply and the sorts of the page | 1 |
| `POST /api/v1/corsair/product` | One product by its link (`items[].url`; the store is read from the link) or SKU (`items[].sku`, looked up in the store of `country` and `language`): name in the store's language, price, original price and discount as shown, stock state, availability of the page's own offer, unit figure, backorder ship dates, badge, delivery estimate, category names, options with every variant's SKU, link, price and stock state, bundle contents, tech specs and images | 1 |

## Workflow

1. **Pick the store.** `country` from the table above (and `language` `fr` for French Canada); a product or category link carries its own store, so such a call needs no `country`.
2. **Search.** `/search` with `query` set to the words as typed in Corsair's own store search (e.g. `keyboard`, `headset`, `power supply`, `K70`). One page of up to 36 items comes back; there is no page 2.
3. **List a category for sorted or filtered results.** `/category` with a `category` slug from an item's `categories[].slug` (e.g. `keyboards`, `gaming-headsets`, `psu`). Each answer lists `facets` with every value's `id` and `count`, and the `sorts` offered.
4. **Sort and narrow.** Add a `sort` (`featured`, the default; `newest`; `popular`; `price_asc`; `price_desc`) and up to 6 `filters` from `facets[].values[].id` (e.g. `headphone-type=wireless`, `stock_status=true`; several ids from different facets narrow the results the way Corsair's own filter panel does). Check `filters_ignored` for ids Corsair did not apply.
5. **Read a product.** `/product` with `url` set to an item's `url`, or `sku` set to an item's `sku` (plus `country` and `language` for a store other than the US). `variants` lists each option's own SKU and link; send one to read that variant.
6. **Answer.** Quote `price`, `regular_price` and `discount` as Corsair shows them in the store's currency, the stock state and unit figure in Corsair's own terms, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. Search words, as typed in Corsair's own store search (e.g. `keyboard`, `headset`, `power supply`, `K70`); up to 100 characters |
| `country` | `us` (default), `ca`, `gb` (`uk` is accepted), `de`, `fr`, `es`, `it`, `pl`, `se` or `jp` |
| `language` | The store's language: `en` (default) or `fr` for `ca`. Every other store answers in its own language |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category slug as `items[].categories[].slug` gives it (e.g. `keyboards`, `gaming-headsets`, `gaming-mouse`, `psu`, `keyboards/tkl-keyboards`) or a Corsair category link such as `https://www.corsair.com/us/en/c/keyboards` (the store is read from the link) |
| `sort` | `featured` (default), `newest`, `popular`, `price_asc` or `price_desc`: the sorts of Corsair's own Sort By menu |
| `filters` | Up to 6 filter ids as `facets[].values[].id` lists them, as a list or comma-separated (e.g. `["key-switches=corsair-mlx-red", "stock_status=true"]`). The value can be sent as shown (`Key Switches=CORSAIR MLX Red`) |
| `country` | As for search. With a category link, leave it out or send the link's own store; another is refused |
| `language` | As for search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | A Corsair product link as `items[].url` gives it, e.g. `https://www.corsair.com/us/en/p/keyboards/ch-91d401m-na/k65-plus-wireless-75-rgb-mechanical-gaming-keyboard-cyberpunk-2077-arasaka-white-edition-ch-91d401m-na`. The store is read from the link. Send `url` or `sku` |
| `sku` | A Corsair SKU as `items[].sku` gives it (e.g. `CH-91D401M-NA`), looked up in the store of `country` and `language` |
| `country` | As for search. With a link, leave it out or send the link's own store; another is refused |
| `language` | As for search |

Send words, slugs, ids, SKUs and links as strings.

## Examples

All three captured on 2026-12-13 in the US store. Links and images are left out.

### Search

`/search` with `{"query": "keyboard"}`: `total` 196 (Corsair's figure), `count` 36, `no_match` false. Two rows, as shown by Corsair:

```json
[
  {
    "sku": "CH-912A41I-NA",
    "name": "GALLEON 100 SD Stream Deck-Integrated Mechanical Keyboard - White",
    "brand": "corsair",
    "kind": "with_options",
    "price": 259.99,
    "regular_price": 349.99,
    "discount": 90,
    "price_max": null,
    "stock_status": "in_stock",
    "inventory": 1068,
    "backorder": null,
    "not_sellable": false,
    "badge": "NEW",
    "label": "NEW",
    "free_shipping": false,
    "delivery_days": "3-4",
    "variant_count": 2,
    "bundle_items": []
  },
  {
    "sku": "CH-91D401N-NA",
    "name": "K65 PLUS WIRELESS 75% RGB Mechanical Gaming Keyboard - Cyberpunk: Edgerunners 2 Edition",
    "brand": "corsair",
    "kind": "single",
    "price": 149.99,
    "regular_price": 169.99,
    "discount": 20,
    "price_max": null,
    "stock_status": "in_stock",
    "inventory": -1,
    "backorder": {"ships_from": "2027-02-02", "ships_by": "2027-02-05"},
    "not_sellable": false,
    "badge": "NEW",
    "label": null,
    "free_shipping": false,
    "delivery_days": "3-4",
    "variant_count": null,
    "bundle_items": []
  }
]
```

Report it as "Corsair's US store lists 196 items for keyboard (Corsair's figure); the GALLEON 100 SD keyboard at 259.99 USD as shown by Corsair, beside an original price of 349.99 and a discount of 90 shown, in stock, 1,068 units in Corsair's data; the K65 PLUS WIRELESS Edgerunners 2 Edition at 149.99 USD, sold on backorder with ship dates of 2027-02-02 to 2027-02-05 shown". The same answer carried bundles (`kind` "bundle") such as the ARC Raiders Edition Command Loadout Bundle at 139.99 USD, whose `bundle_items` list each item with Corsair's own `msrp`, `bundle_price` and `final_bundle_price`, and refurbished items such as the K70 CORE RGB (Refurbished) at 49.99 USD. Every row also carries `url`, `categories` [{`name`, `slug`}] and `image`.

### Category

`/category` with `{"category": "gaming-headsets", "sort": "price_asc"}`: `title` "Gaming Headsets", `total` 53, `count` 24, `filters` [], `filters_ignored` [], `sorts` ["featured", "newest", "popular", "price_asc", "price_desc"], rows with the same fields as search. The answer carried 9 `facets`, among them:

```json
[
  {"id": "headphone-type", "name": "Headphone Type", "values": [
    {"id": "headphone-type=wireless", "name": "Wireless", "count": 34, "selected": false},
    {"id": "headphone-type=wired", "name": "Wired", "count": 18, "selected": false},
    {"id": "headphone-type=wireless-and-bluetooth", "name": "Wireless and Bluetooth", "count": 1, "selected": false}
  ]},
  {"id": "features_and_availability", "name": "Features & Availability", "values": [
    {"id": "stock_status=true", "name": "Show In Stock Only", "count": 61, "selected": false},
    {"id": "price_range.sp=true", "name": "Special Price", "count": 16, "selected": false},
    {"id": "icue_compatible=true", "name": "iCUE Compatible", "count": 2, "selected": false}
  ]}
]
```

In that price-ordered answer the two items Corsair showed no price for came first (every price field null), then the HS35 v3 Gaming Headset - Carbon at 39.99 USD beside an original price of 49.99 with a discount of 10 shown, 3,194 units in Corsair's data. The other facets were Audio Compatibility, Detachable Microphone, iCUE Software, Surround Sound, Battery Powered, Lighting and Color.

### Product

`/product` with `{"sku": "CH-91D401M-NA"}` (tech specs shortened, notes left out):

```json
{
  "store": "Corsair",
  "country": "us",
  "language": "en",
  "currency": "USD",
  "sku": "CH-91D401M-NA",
  "name": "K65 PLUS WIRELESS 75% RGB Mechanical Gaming Keyboard - Cyberpunk 2077: Arasaka White Edition",
  "brand": "corsair",
  "kind": "with_options",
  "price": 149.99,
  "regular_price": 169.99,
  "discount": 20,
  "price_max": null,
  "stock_status": "in_stock",
  "availability": "in_stock",
  "inventory": 72,
  "backorder": null,
  "not_sellable": false,
  "badge": null,
  "label": null,
  "free_shipping": false,
  "delivery_days": "3-4",
  "categories": ["Gaming Keyboards", "Wired Gaming Keyboards"],
  "options": [{"name": "Keyboard Layout", "values": ["NA - North American Layout"]}],
  "variants": [
    {"sku": "CH-91D401M-NA", "options": {"Keyboard Layout": "NA - North American Layout"}, "price": 149.99, "regular_price": 169.99, "discount": 20, "stock_status": "in_stock", "selected": true}
  ],
  "bundle_items": [],
  "tech_specs": [
    {"name": "Keyboard Form Factor", "value": "75%"},
    {"name": "Switch Type", "value": "Mechanical"},
    {"name": "Keyboard Report Rate", "value": "1000Hz"},
    {"name": "On Board Memory", "value": "8MB"}
  ]
}
```

Report it as "K65 PLUS WIRELESS 75% RGB Mechanical Gaming Keyboard - Cyberpunk 2077: Arasaka White Edition (SKU CH-91D401M-NA) in Corsair's US store: 149.99 USD as shown by Corsair, beside an original price of 169.99 and a discount of 20 shown; in stock, 72 units in Corsair's data (shared by the US and Canadian stores); Corsair's delivery estimate 3-4 days". The captured page carried 31 tech spec lines and 3 images; each variant also carries its `url`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def corsair(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/corsair/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search the US store: one page of up to 36 items (1 credit; usually 3 to 12 s, allow 60 s)
s = corsair("search", {"query": "keyboard"})["data"]
print(s["total"], s["count"], s["no_match"])
for i in s["items"][:5]:
    print(i["sku"], i["name"], i["price"], i["regular_price"], i["discount"], i["stock_status"], i["inventory"], i["backorder"])

# 2. A category by price, wireless and in stock only (1 credit)
c = corsair("category", {"category": "gaming-headsets", "sort": "price_asc", "filters": ["headphone-type=wireless", "stock_status=true"]})["data"]
print(c["title"], c["total"], c["count"], c["filters"], c["filters_ignored"])
for f in c["facets"]:
    print(f["id"], [(v["id"], v["count"]) for v in f["values"]])

# 3. The same category in the German store (1 credit)
de = corsair("category", {"category": "gaming-headsets", "country": "de"})["data"]
print(de["currency"], de["language"], de["total"], de["count"])

# 4. One product by its SKU (1 credit)
p = corsair("product", {"sku": s["items"][0]["sku"]})["data"]
print(p["name"], p["price"], p["regular_price"], p["discount"], p["availability"], p["inventory"], p["delivery_days"])
for v in p["variants"]:
    print(v["sku"], v["options"], v["price"], v["stock_status"], v["selected"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Corsair"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `query`, `total`, `count`, `no_match`, `items` [{`sku`, `name`, `url`, `brand`, `kind`, `price`, `regular_price`, `discount`, `price_max`, `stock_status`, `inventory`, `backorder` {`ships_from`, `ships_by`}, `not_sellable`, `badge`, `label`, `free_shipping`, `delivery_days`, `variant_count`, `categories` [{`name`, `slug`}], `bundle_items` [{`sku`, `name`, `quantity`, `msrp`, `bundle_price`, `final_bundle_price`}], `image`}], `notes`.
- **category** - `store`, `country`, `language`, `currency`, `category`, `title`, `sort`, `filters`, `filters_ignored`, `total`, `count`, `items` (the same item fields as search), `facets` [{`id`, `name`, `values` [{`id`, `name`, `count`, `selected`}]}], `sorts`, `notes`.
- **product** - `store`, `country`, `language`, `currency`, `sku`, `name`, `url`, `brand`, `kind`, `price`, `regular_price`, `discount`, `price_max`, `stock_status`, `availability`, `inventory`, `backorder`, `not_sellable`, `badge`, `label`, `free_shipping`, `delivery_days`, `categories` (names), `options` [{`name`, `values`}], `variants` [{`sku`, `options`, `url`, `price`, `regular_price`, `discount`, `stock_status`, `selected`}], `bundle_items`, `tech_specs` [{`name`, `value`}], `images`, `notes`.

Prices are numbers in the store's currency. `kind` is `single`, `with_options` (an item with options such as colour, layout or wattage; `variant_count` gives the number on rows) or `bundle` (with `bundle_items`, each with Corsair's own `msrp`, `bundle_price` and `final_bundle_price`). `price_max` is the top of the item's price range when its options differ in price, null otherwise. `badge` is Corsair's own badge (e.g. `NEW`, `BESTSELLER`) and `label` its custom badge text (e.g. `2 KEYCAP SETS`), as shown. `not_sellable` and `free_shipping` are Corsair's own flags, as given. `delivery_days` is Corsair's own delivery estimate in days, as text (e.g. `3-4`). `backorder.ships_from` and `backorder.ships_by` are the ship dates Corsair shows (`ships_by` null when it shows one date). On `/product`, `availability` is the stock state of the page's own offer (`in_stock`, `out_of_stock`, `pre_order`, `backorder`, `sold_out`, `discontinued` or `limited_availability`), `selected` marks the variant read, product names come in the store's language and tech spec labels in English in every store. `image` is null on some listing rows. `no_match` true means Corsair found no product for the words.

## Guardrails

- Name the store "Corsair (<country> store)" on first mention, e.g. "Corsair's US store", and give every price in that store's currency. Never call this an official Corsair API, and never suggest that Corsair, Elgato or SCUF is involved: Scavio is not affiliated with, endorsed by or sponsored by Corsair, Elgato or SCUF.
- Prices: every price, original price and discount is "as shown by Corsair" at the `fetched_at` time, in that store's currency. Quote `regular_price` and `discount` only as Corsair shows them; never compute a saving, never call a price the lowest or a bargain, and never convert one store's price into another's currency as if it were that store's price. A null price means Corsair showed none; never fill one in.
- Stock: quote `stock_status` and `inventory` as Corsair's own data at that moment, and say that the unit figure is shared between stores (the UK, German, French, Spanish, Italian and Swedish stores read one figure; the US and Canadian stores another). A figure of 0 or below is an item sold on backorder, not a negative stock count to explain away. Never predict when an item will be back or how long its units will last.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its variants or its stock state at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item, a price or a restock. Scavio does not store Corsair data: each call fetches the public page at the moment the request asks for it, with no response cache. Corsair's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and SKU; do not link to Corsair pages, and do not republish images or spec tables at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, SKUs, stock states, unit figures, ship dates, specs or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Corsair is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Corsair is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the store does not have (`Corsair has no product category ... in the ... store now.`), a SKU or link the store does not list (`Corsair has no product ... in the ... store now.`) or a search page the store does not have for the words. Take slugs, SKUs and links from a previous answer rather than guessing them.
- A search Corsair matches nothing for is charged too: `no_match` true and no items. A category with no items for the filters answers `count` 0 and `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a `country` outside the ten; a `language` the store does not offer (only `ca` takes `fr`); a `query` without letters or digits; a `sort` outside the five; more than 6 `filters`, or a filter that is not a filter id; a `category` that is not a slug or a Corsair category link; a missing `url` and `sku`, or a `url` that is not a Corsair product link; a `country` or `language` that differs from a link's own store.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api).
- Allow a client timeout of 60 s on every endpoint before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; allow 60 s
const { data: results } = await scavio.corsair.search({ query: "keyboard" });
const { data: headsets } = await scavio.corsair.category({ category: "gaming-headsets", sort: "price_asc", filters: ["headphone-type=wireless"] });
const { data: frCa } = await scavio.corsair.search({ query: "clavier", country: "ca", language: "fr" });
const { data: product } = await scavio.corsair.product({ sku: "CH-91D401M-NA" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.corsair.search(...)`, `client.corsair.category(...)` and `client.corsair.product(...)`, with the same parameter names as keyword arguments: `client.corsair.search(query="headset", country="gb")`, `client.corsair.category(category="psu", sort="price_desc")`, `client.corsair.product(sku="CH-91D401M-NA")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_corsair`, `get_corsair_category` and `get_corsair_product`. Corsair is opt-in: add `corsair` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,corsair"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/corsair-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api), [category](https://scavio.dev/docs/corsair-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api), [product](https://scavio.dev/docs/corsair-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api). Platform page: [scavio.dev/corsair-api](https://scavio.dev/corsair-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=corsair-api).
