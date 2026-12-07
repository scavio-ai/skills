---
name: stone-island-api
description: Stone Island API for Stone Island's own online store (stoneisland.com; jackets, knitwear, sweatshirts, overshirts, pants, shoes and accessories, on the US storefront in USD, the UK in GBP, Germany in EUR in German, Japan in JPY in Japanese, Korea in KRW in Korean, and Australia in AUD, Switzerland in CHF, Sweden in SEK and Poland in PLN in English) - what a Stone Island jacket, sweater or cap costs on the brand's own store today, as shown by Stone Island, and which sizes it has - the price, every size of a color with its own price and the site's own quantity online (often 1 or 2), every other color with its own id, composition, care, country of manufacture, fit and the site's limited availability flag; which Stone Island stores of one country hold one size, with the site's own quantity per store (US, UK, Germany, Japan and Korea; stores that take reservations on the site, so no outlets; call the store before a trip) (on 2026-12-07 the Loose-fit crewneck sweater with ribbed trims in Biscuit Melange, product L2S155100031S0N20V0M94, read $720 with 1 unit online in S, M and XL and 2 in L, and size M showed at 4 US stores, 1 unit in New York and 3 in Miami; a black coach jacket read 192,500 JPY on the Japanese storefront); keyword or article number search and category lists, 25 items per page, one per color, with paging and the site's total, in the site's own order or by price, with the site's own filters (color, category, style, size, collection such as Stone Island Ghost, material, fit); the shop menu's categories; the 95 stores of Stone Island's store locator worldwide with address, phone, hours and services. 6 endpoints, 1 credit each; usually 1 to 6 s, allow 120 s. A list or was price, reviews, search suggestions, images, price history, reservations, checkout and Stone Island's other country storefronts are not offered.
version: 1.0.0
tags: stone-island, stone-island-api, stoneisland, stoneisland-com, stone-island-product-data, stone-island-prices, stone-island-price, stone-island-jacket, stone-island-jackets, stone-island-coach-jacket, stone-island-down-jacket, stone-island-parka, stone-island-overshirt, stone-island-sweater, stone-island-knitwear, stone-island-sweatshirt, stone-island-hoodie, stone-island-cargo-pants, stone-island-jeans, stone-island-t-shirt, stone-island-beanie, stone-island-cap, stone-island-ghost, stone-island-stellina, stone-island-denim-research, stone-island-junior, stone-island-stock, stone-island-in-stock, stone-island-sizes, stone-island-stores, stone-island-store-stock, stone-island-article-number, stone-island-uk, stone-island-germany, stone-island-japan, stone-island-korea, designer-clothing, designer-jackets, menswear, luxury-fashion, fashion, store-locator, store-stock, size-stock, online-stock, product-search, product-data, ecommerce, usd, gbp, eur, jpy, krw, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/stoneisland-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api

---

# Stone Island API (stoneisland.com) - Jacket and Clothing Prices, Online Stock by Size, Stock in Stores

Read Stone Island's own online store (stoneisland.com): keyword or article number search and category lists with the site's own filters, one product with every size, its price and the site's own quantity online, the stores of one country that hold a size, and the brand's store locator. All 6 endpoints return structured JSON and cost 1 credit each.

`country` picks the storefront on search, category, categories and product. Each is that storefront's own products, prices and text:

| `country` | Currency | Language | Store availability |
|---|---|---|---|
| `us` (default) | USD | English | yes |
| `gb` | GBP | English | yes |
| `de` | EUR | German | yes |
| `jp` | JPY | Japanese | yes |
| `kr` | KRW | Korean | yes |
| `au` | AUD | English | no |
| `ch` | CHF | English | no |
| `se` | SEK | English | no |
| `pl` | PLN | English | no |

Stone Island's other country storefronts are not offered. `/stores` lists the stores of every country in the store locator. Scavio is not affiliated with or endorsed by Stone Island; this skill reads the public pages of the store on request.

**The job this skill is for: what a Stone Island jacket, sweater or cap costs on the brand's own store today, which sizes it has online, and which Stone Island stores of a country hold a size, as shown by Stone Island.** Search and category rows carry `product_id`, `name`, `model`, `price`, `color`, `fit`, `sizes` with units and `colors`. `/product` adds each size's own price and `sku`, composition, care, country of manufacture and the site's flags. `/store-availability` answers for one size at a time.

Nine limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint in every country is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty list are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 1 to 6 s. A failed attempt is tried once more, so allow a client timeout of 120 s on every call.
- **One price, no was price.** `price` is the price as shown by Stone Island in the storefront's currency and `price_text` the same price as the site writes it. No list, was or struck-through price is returned, so never say whether an item is reduced.
- **Each color is its own item.** Every color has its own `product_id`, and two colors of one model are two rows. A model id without the color works on `/product`, but returns the colors only, with `sizes` empty.
- **Online units are the site's own quantity**, often 1 or 2, at the time of the request. The US, Japan and Korea each have their own; `gb`, `de`, `ch`, `se`, `pl` and `au` showed the same units for the same item.
- **Sold-out items stay in the lists.** Read `available` and the `sizes` before saying an item can be bought. The `size` filter is the site's own and can include an item whose chosen size now shows 0 units.
- **Store availability covers stores that take reservations on the site.** Outlets do not. A store that is not listed shows none of that size or takes no reservations. The figure can differ from the shelf: call the store before a trip.
- **Filter values are in the storefront's language.** A value the storefront does not use gives an empty list, charged as a normal call. Category ids are the same in every language.
- **Kids' items have a price range.** They are on the European storefronts and cost more in larger sizes: `price` is the lowest, `price_max` the highest. On every other item `price_max` is `null`.

Not available: list or was prices, reviews, search suggestions, images, price history, Stone Island's other country storefronts, stock at outlets or at other retailers, reservations, orders, carts and checkout.

Why not the official API: Stone Island has no public product API. This skill reads the public pages of the store on request instead, with no account.

See also: `ssense-api` for a multi-brand designer store, and `grailed-api`, `vestiaire-collective-api` or `ebay-product-data` for second-hand listings. Compare only the same article number, color and size, each with its date and currency, and never present a second-hand price as a store price.

## When to trigger

Use this skill when the user asks to:
- Search Stone Island by keyword (jacket, overshirt, beanie) or article number, with prices and sizes
- Read a Stone Island category (coats and jackets, knitwear, shoes) by price, or narrowed by style, size, color, material, fit or a collection such as Stone Island Ghost
- Read one Stone Island product: every size with its price and units online, the other colors, composition, care and where it is made
- See which Stone Island stores in the US, the UK, Germany, Japan or Korea hold a size
- Find Stone Island stores by country or city, with address, phone and hours
- Read an item on another offered storefront in that country's currency

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Stone Island call costs 1 credit, so 50 credits cover up to 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 120 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/stoneisland/search` | The store's results for the words typed or an article number: 25 per page, one per color, with price, sizes and units online, the site's total, its price sorts and its own filters | 1 |
| `POST /api/v1/stoneisland/category` | One category by id or link: the same rows, total, sorts and filters, with the category's name and breadcrumbs | 1 |
| `POST /api/v1/stoneisland/categories` | The product categories in the shop menu, each with the link to send to category | 1 |
| `POST /api/v1/stoneisland/product` | One product in one color: every size with its price and units online, every other color with its id, composition, care, country of manufacture, fit, the site's flags | 1 |
| `POST /api/v1/stoneisland/store-availability` | The stores of one country that hold one size, with the site's own quantity per store, address, phone and hours (us, gb, de, jp, kr) | 1 |
| `POST /api/v1/stoneisland/stores` | The 95 stores of Stone Island's store locator worldwide, by country or city, with address, phone, hours and services | 1 |

## Workflow

1. **Find the item.** `/search` with a `query` (words in the storefront's language, or an article number such as `4100027`), or `/category` with a `category` id (e.g. `main-coats-jackets`). `/categories` lists the menu; send one of its `url` values to `/category`.
2. **Narrow it.** Send `filters` built from the answer's own `facets`, and a `sort`. Page with `page` while `has_more` is true.
3. **Read one color.** `/product` with a `product_id` (e.g. `L2S155100031S0N20V0M94`). Take the size's `price`, `online_units`, `available` and `sku`.
4. **Check stores.** `/store-availability` with the `product_id` and a `size`, or with a `sku` as `product_id`, and a `country`. Send `latitude` and `longitude` together to add each store's distance. Tell the user to call the store before a trip.
5. **Another storefront.** Send the same `product_id` with another `country`. Not every item is sold in every country.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | The words typed into the site's search box, in the storefront's language, or an article number, up to 100 characters, e.g. `jacket` |
| `category` | category (send `category` or `url`, not both) | A category id, e.g. `main-coats-jackets`, `main-knitwear`, `main-shoes`: `category` of a category answer, or a product's `breadcrumbs[].category`. The same in every language |
| `url` | category | Or a category link from `categories[].url`; its storefront picks the country |
| `sort` | search, category | `relevance` (default, the site's own order), `price_asc` or `price_desc` |
| `page` | search, category | Page number, 1-100 (default 1); 25 items per page |
| `filters` | search, category | The site's own filters: `color`, `category`, `style`, `size`, `collection`, `material` or `fit` -> one of that facet's `options[].value` as listed, or an array of up to 10, e.g. `{"style": "Coach Jackets", "size": ["L", "XL"]}` |
| `product_id` | product, store-availability (send `product_id` or `url`) | A product id, model and color: `items[].product_id` of search or category, or the id that ends a product link, e.g. `L2S155100031S0N20V0M94`. Store availability also takes a `sku` (`sizes[].sku`), which already holds the size |
| `url` | product, store-availability | Or a product link of an offered storefront, such as `items[].url`; its storefront picks the country |
| `size` | store-availability (required unless `product_id` is a `sku`) | `sizes[].size` of product, e.g. `L`, `32` or `UN` (one size). The site writes 3XL as `3X`; `3XL` is accepted too |
| `latitude`, `longitude` | store-availability | A point, both together: adds each store's `distance` from it. The whole country is still listed |
| `country` | search, category, categories, product | `us` (default), `gb`, `de`, `jp`, `kr`, `au`, `ch`, `se` or `pl` |
| `country` | store-availability | The country whose stores are checked: `us` (default), `gb`, `de`, `jp` or `kr` |
| `country` | stores | Any two-letter country code, e.g. `it`. Default: every country |
| `city` | stores | Part of the city or store name, in English, e.g. `New York` or `Munich` |

Send ids, sizes and filter values as strings, and `page`, `latitude` and `longitude` as numbers.

## Examples

All captured on 2026-12-07.

### Search

`/search` with `{"query": "jacket"}` (US storefront): `total` 152, `count` 25, `has_more` true, 7 `facets`. Two rows, abridged, as shown by Stone Island:

```json
[
  {
    "product_id": "L2S154100018S0F24V0029",
    "name": "Padded short parka with anti-drop",
    "model": "4100018 WOOL NYLON FLANNEL_S.I. GHOST",
    "price": 1900,
    "price_text": "$1,900.00",
    "price_max": null,
    "color": "Black",
    "fit": "Regular",
    "available": true,
    "coming_soon": false,
    "early_access": false,
    "sizes": [{ "size": "S", "online_units": 1 }, { "size": "M", "online_units": 1 }, { "size": "L", "online_units": 2 }, { "size": "XL", "online_units": 1 }, { "size": "XXL", "online_units": 1 }],
    "colors": [{ "product_id": "L2S154100018S0F24V0029", "color": "Black" }, { "product_id": "L2S154100018S0F24V0054", "color": "Military Green" }]
  },
  {
    "product_id": "L2S156100063S0051V0001",
    "name": "Regular-fit track jacket with pockets",
    "price": 490,
    "price_text": "$490.00",
    "color": "White",
    "available": true
  }
]
```

The results are the site's own: this search also lists vests, a cardigan and an overshirt, so read the names before counting jackets. `model` starts with the article number. One option of the `style` facet, as returned: `{"value": "Coach Jackets", "count": 17, "selected": false}`. Send it back as `"filters": {"style": "Coach Jackets"}`. The `color` facet has no counts (`count` is `null`). Words the site finds nothing for answer an empty list, charged as a normal call.

### Category

`/category` with `{"category": "main-coats-jackets", "sort": "price_desc", "filters": {"style": "Coach Jackets"}}`: `category_name` "Coats & Jackets", `total` 17, `count` 17, `has_more` false. Two rows, abridged, as shown by Stone Island:

```json
[
  {
    "product_id": "L2S15Q100028S0F33V0029",
    "name": "Coach jacket with anti-drop finish",
    "model": "Q100028 DAVID LIGHT-TC_S.I. GHOST",
    "price": 1300,
    "price_text": "$1,300.00",
    "color": "Black",
    "sizes": [{ "size": "S", "online_units": 1 }, { "size": "M", "online_units": 0 }, { "size": "L", "online_units": 1 }, { "size": "XL", "online_units": 1 }, { "size": "XXL", "online_units": 1 }]
  },
  {
    "product_id": "L2S144100006S00J7VJ201",
    "name": "Coach jacket with button fastening",
    "price": 900,
    "price_text": "$900.00",
    "color": "Blue Rinse",
    "sizes": [{ "size": "S", "online_units": 1 }, { "size": "M", "online_units": 4 }, { "size": "L", "online_units": 1 }, { "size": "XL", "online_units": 1 }, { "size": "XXL", "online_units": 1 }, { "size": "3X", "online_units": 1 }]
  }
]
```

Report the first as "Coach jacket with anti-drop finish in Black, $1,300.00 as shown by Stone Island, 1 unit online in S, L, XL and XXL, none in M". A category the storefront does not have is a charged `404`.

### Categories

`/categories` with `{}`: `count` 14. Three entries, without their links: `{"name": "COATS & JACKETS", "group": "Stone Island"}`, `{"name": "Knitwear", "group": "Stone Island"}`, `{"name": "STONE ISLAND GHOST", "group": "Stone Island"}`. Each also carries the `url` to send to `/category`. The menu does not list every subcategory: the `style` filter of a category narrows it further.

### Product

`/product` with `{"product_id": "L2S155100031S0N20V0M94"}`. Abridged, as shown by Stone Island:

```json
{
  "requested": "L2S155100031S0N20V0M94",
  "product_id": "L2S155100031S0N20V0M94",
  "model_id": "L2S155100031S0N20",
  "name": "Loose-fit crewneck sweater with ribbed trims",
  "model": "5100031 SPECKLED WOOL NYLON",
  "currency": "USD",
  "price": 720,
  "price_text": "$720.00",
  "price_max": null,
  "color": "Biscuit Melange",
  "available": true,
  "limited_availability": false,
  "coming_soon": false,
  "early_access": false,
  "online_exclusive": false,
  "store_exclusive": false,
  "composition": "80% Wool 20% Polyamide / Nylon",
  "made_in": "Made in Romania",
  "fit": "Loose",
  "model_wears": "Model height: 187 - size: L",
  "sizes": [
    { "size": "S", "size_label": "S", "sku": "L2S155100031S0N20V0M94S", "price": 720, "online_units": 1, "available": true },
    { "size": "M", "size_label": "M", "sku": "L2S155100031S0N20V0M94M", "price": 720, "online_units": 1, "available": true },
    { "size": "L", "size_label": "L", "sku": "L2S155100031S0N20V0M94L", "price": 720, "online_units": 2, "available": true },
    { "size": "XL", "size_label": "XL", "sku": "L2S155100031S0N20V0M94XL", "price": 720, "online_units": 1, "available": true }
  ],
  "colors": [
    { "product_id": "L2S155100031S0N20V0M94", "color": "Biscuit Melange", "selected": true, "available": true },
    { "product_id": "L2S155100031S0N20V0M62", "color": "Lead Grey Melange", "selected": false, "available": true }
  ]
}
```

A product the storefront does not sell is a charged `404`.

On the Japanese storefront, `{"product_id": "L2S15Q100028S0F33V0029", "country": "jp"}`: `currency` "JPY", `name` "撥水 コーチジャケット", `price` 192500, `price_text` "¥ 192,500", `color` "ブラック", `limited_availability` true, and 4 sizes: S 1 unit, M 2, L 0 (`available` false), XL 1.

### Store availability

`/store-availability` with `{"product_id": "L2S155100031S0N20V0M94", "size": "M", "latitude": 40.7484, "longitude": -73.9857}`: `sku` "L2S155100031S0N20V0M94M", `count` 4. Two of the four stores, abridged, as shown by Stone Island:

```json
[
  {
    "store_id": "S200",
    "name": "Stone Island New York",
    "type": "Standard Shop",
    "city": "New York",
    "postal_code": "10012",
    "phone": "+16469186549",
    "hours": [{ "days": "Monday - Saturday", "hours": "11:00-19:00" }, { "days": "Sunday", "hours": "12:00-18:00" }],
    "units": 1,
    "distance": "3.1km"
  },
  {
    "store_id": "S202",
    "name": "Stone Island Miami",
    "type": "Standard Shop",
    "city": "Miami",
    "postal_code": "33137",
    "phone": "+13059098971",
    "units": 3,
    "distance": "1756.7km"
  }
]
```

Report it as "size M: Stone Island shows 1 unit at its New York store (3.1 km) and 3 in Miami; call the store before a trip". `distance` is there only when a point is sent, and is a straight line. A size no store holds is an empty list, charged as a normal call; an unknown product or size is a charged `404`.

### Stores

`/stores` with `{"country": "us"}`: `total` 95, `count` 6. The six are Costa Mesa, Los Angeles, Miami, New York, New York Bloomingdales (`type` "Shop In Shop") and Woodbury Outlet (`type` "Outlet", `services` []). `countries` counts the stores of each country: Korea 24, Japan 15, Italy 14, China 12 and 13 more countries. Hours are as published: Costa Mesa read "Closed" from Monday to Sunday, so call when the hours look odd.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def stoneisland(endpoint, body):
    # Usually 1 to 6 s; a failed attempt is tried once more
    r = requests.post(f"{BASE}/api/v1/stoneisland/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Search (1 credit)
res = stoneisland("search", {"query": "jacket"})["data"]
print(res["total"], [(f["id"], f["name"]) for f in res["facets"]])
print([(i["product_id"], i["name"], i["color"], i["price_text"]) for i in res["items"][:5]])

# 2. A category, narrowed by the site's own filter (1 credit)
coach = stoneisland("category", {"category": "main-coats-jackets", "sort": "price_desc", "filters": {"style": "Coach Jackets"}})["data"]
print(coach["total"], [(i["name"], i["color"], i["price_text"]) for i in coach["items"]])

# 3. One product, size by size (1 credit)
item = stoneisland("product", {"product_id": "L2S155100031S0N20V0M94"})["data"]
for s in item["sizes"]:
    print(item["name"], item["color"], s["size"], s["price"], item["currency"], s["online_units"])

# 4. The US stores that hold size M (1 credit)
held = stoneisland("store-availability", {"product_id": item["product_id"], "size": "M", "latitude": 40.7484, "longitude": -73.9857})["data"]
for s in held["stores"]:
    print(s["name"], s["units"], s["distance"], s["phone"])

# 5. The menu's categories, and the stores in Japan (1 credit each)
print([c["name"] for c in stoneisland("categories", {})["data"]["categories"]])
print([(s["name"], s["city"]) for s in stoneisland("stores", {"country": "jp"})["data"]["stores"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Stone Island") and `notes` that restate the limits. Search, category, categories and product carry `country`, `language` and `currency`; store availability carries `country` and `language`.

- **search / category** - `query` (search) or `category`, `category_name`, `url`, `breadcrumbs` (category), `sort`, `filters`, `page`, `page_size`, `total`, `has_more`, `count`, `items` [list row], `facets` [{`id`, `name`, `options` [{`value`, `count`, `selected`}]}].
- **list row** - `product_id`, `name`, `model`, `url`, `price`, `price_text`, `price_max`, `price_max_text`, `color`, `fit`, `available`, `coming_soon`, `early_access`, `sizes` [{`size`, `online_units`}], `colors` [{`product_id`, `color`}].
- **categories** - `count`, `categories` [{`name`, `group`, `url`}].
- **product** - `requested`, `product_id`, `model_id`, `name`, `model`, `url`, `price`, `price_text`, `price_max`, `price_max_text`, `color`, `available`, `limited_availability`, `coming_soon`, `early_access`, `online_exclusive`, `store_exclusive`, `description`, `style_notes`, `composition`, `care`, `made_in`, `fit`, `model_wears`, `breadcrumbs` [{`name`, `category`, `url`}], `sizes` [{`size`, `size_label`, `sku`, `price`, `online_units`, `available`}], `colors` [{`product_id`, `color`, `selected`, `available`, `online_exclusive`, `store_exclusive`, `url`}].
- **store-availability** - `product_id`, `size`, `sku`, `latitude` and `longitude` when sent, `count`, `stores` [store + `units`, and `distance` when a point is sent].
- **stores** - `country`, `city`, `total`, `count`, `stores` [store], `countries` [{`country`, `count`}].
- **store** - `store_id`, `name`, `type`, `address`, `city`, `state`, `postal_code`, `country`, `country_name`, `latitude`, `longitude`, `phone`, `hours` [{`days`, `hours`}], `services`.

Prices are numbers in the storefront's currency. `total` is the site's own count on search and category, and the number of stores worldwide on stores. An `early_access` item has no price here. `services` can hold `reserve_in_store`, `pick_up_in_store`, `return_in_store`, `exchange_in_store` and `book_an_appointment`. `/stores` text is in English ("Munich"); `/store-availability` gives store names in the storefront's language where the site does.

## Guardrails

- Name the store "Stone Island (stoneisland.com)" on first mention, with the storefront's country, and give every price in the answer's `currency`. Never call this an official Stone Island API, and never suggest that Stone Island is involved: Scavio is not affiliated with or endorsed by Stone Island.
- Prices: every price is "as shown by Stone Island" at the `fetched_at` time. There is no earlier price to compare with, so never state a discount, and do not describe an item as a bargain in your own words. Never convert between currencies.
- Online stock: `online_units` is the site's own quantity at the `fetched_at` time, not a hold or a guarantee. Never estimate one, and never add it to a store's units.
- Store stock: say "Stone Island shows N units at this store", and tell the user to call the store before a trip. Never call it live shelf stock, never say every store was checked, and never read a missing store as proof that it has none.
- Flags: `limited_availability`, `online_exclusive` and `store_exclusive` are the site's own. Quote them without explaining them.
- Authenticity: this skill cannot tell whether an item someone owns or is offered is genuine. An article number that matches proves nothing.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its sizes or a store at the moment they ask. Scavio does not store Stone Island data: each call fetches the public page at the moment the request asks for it, with no response cache. Stone Island's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, color and product id; do not link to Stone Island pages, and do not republish product text at length. No images are returned.
- Read-only: this skill never adds to a cart, reserves, books or buys anything.
- Never fabricate prices, product ids, sizes, unit counts or stores. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` the endpoint does not offer; a missing `query` or one over 100 characters; on search and category, a `sort` outside the 3 listed, a `page` outside 1-100, a filter id outside the 7 listed or more than 10 values for one; on category, neither or both of `category` and `url`, or a link that is not a category link of an offered storefront; on product and store availability, no `product_id` or `url`, an id not in the site's form, or a `product_id` and a `url` (or a link and `country`) that disagree; on store availability, a model id without the color, no `size`, or `latitude` without `longitude`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product the storefront does not sell, a category it does not have, or an unknown product or size on store availability. Take ids and sizes from a previous answer on the same storefront rather than guessing them.
- An empty list with a filter can mean the storefront does not use that value. Send it exactly as `facets` lists it on the same storefront.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already tries a failed attempt once more before answering a `502`.
- Allow a client timeout of 120 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.123.0
npm install scavio@0.124.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.stoneisland.search({ query: "jacket" });
const { data: cat } = await scavio.stoneisland.category({ category: "main-coats-jackets", sort: "price_desc", filters: { style: "Coach Jackets" } });
const { data: menu } = await scavio.stoneisland.categories({ country: "gb" });
const { data: item } = await scavio.stoneisland.product({ product_id: "L2S155100031S0N20V0M94" });
const { data: held } = await scavio.stoneisland.storeAvailability({ product_id: "L2S155100031S0N20V0M94", size: "M" });
const { data: stores } = await scavio.stoneisland.stores({ country: "jp" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.stoneisland.search(...)`, `category`, `categories`, `product`, `store_availability` and `stores`, with the same parameter names as keyword arguments: `client.stoneisland.search(query="jacket")`, `client.stoneisland.product(product_id="L2S15Q100028S0F33V0029", country="jp")`, `client.stoneisland.store_availability(product_id="L2S155100031S0N20V0M94", size="M")`. Allow 120 s on every call.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_stoneisland`, `get_stoneisland_category`, `get_stoneisland_categories`, `get_stoneisland_product`, `get_stoneisland_store_availability` and `get_stoneisland_stores`. Stone Island is opt-in: add `stoneisland` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.125.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,stoneisland"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/stoneisland-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api), [category](https://scavio.dev/docs/stoneisland-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api), [categories](https://scavio.dev/docs/stoneisland-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api), [product](https://scavio.dev/docs/stoneisland-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api), [store availability](https://scavio.dev/docs/stoneisland-store-availability?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api), [stores](https://scavio.dev/docs/stoneisland-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api). Platform page: [scavio.dev/stoneisland-api](https://scavio.dev/stoneisland-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=stone-island-api).
