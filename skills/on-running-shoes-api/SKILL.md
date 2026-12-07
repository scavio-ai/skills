---
name: on-running-shoes-api
description: On running shoes API for On (on.com, the running shoe and sportswear brand's own store; product pages in 7 markets - the US, Germany, Japan, the UK, Canada in French, South Korea and Australia - each in its own currency and language; listings, search and stores on the US store) - what an On Cloud shoe or piece of apparel costs on the brand's own store today and how many units On itself shows online for every size, as shown by On - the price today, the site's own was price and discount percentage where it shows a discount, every size with its EAN and On's own EXACT online units, every color of the style with its price and availability, the style's facts, scales (cushioning, responsiveness, stability), materials, technologies and country of origin, and the site's own flags for members-only, early-access, app-only, retail-only, coming-soon, last-season and subscription items (on 2026-12-07 the LightSpray Cloudmonster 3 Hyper in White | Cherrywood read $280 in each of its 6 colors, with 21 sizes and 39 units online in size W9.5 / M8; on the German store the Cloud 6 in Navy | Black read 160 EUR with 228 units online in size 43); US listing pages (shoes, apparel, accessories, trail-running, shoes/cloudmonster, mens/shoes or the whole shop) in 4 sorts (featured, price low to high, price high to low, newest) with the site's own filter boxes (gender, size, product model, activity, cushioning, conditions, color, technology, terrain and more; one value per filter, no counts on the page), the site's own page size (55 or 24 items) up to 18 pages; what the site's own navigation search box shows for the words typed (its top 6 products, the site's total count of matching styles and up to 8 suggested searches - no paging, sort or filters); On's own stores worldwide (60, in 5 regions) with address, opening hours and map link. 4 endpoints, 1 credit each. Search, category and stores are US only; no reviews, no store stock, no store phone numbers.
version: 1.0.0
tags: on-running, onrunning, on-running-api, on-running-shoes, on-running-shoes-api, on-cloud, on-cloud-shoes, on-cloudmonster, on-cloudsurfer, on-cloud-6, on-cloudrunner, on-cloudultra, on-running-prices, on-running-sale, on-running-stock, on-running-size-stock, on-running-stock-checker, on-running-inventory, on-running-stores, on-running-store-locator, on-com, on-running-germany, on-running-japan, on-running-uk, on-running-canada, on-running-korea, on-running-australia, running-shoes, trail-running-shoes, sportswear, footwear, shoes, size-availability, product-search, product-data, ean, ecommerce, usd, eur, jpy, gbp, cad, krw, aud, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/onrunning-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api
---

# On Running Shoes API (onrunning) - Cloud Prices, Exact Online Stock per Size, Stores

Read On (on.com), the running shoe and sportswear brand's own store: what its own search box shows for a few words, its listing pages, one product color with every size and On's own online units for each, and On's own stores worldwide. All 4 endpoints return structured JSON and cost 1 credit each.

`country` picks the store on product: `us` (the default: on.com/en-us, USD), `de` (Germany, EUR, German), `jp` (Japan, JPY, Japanese), `gb` (the UK, GBP), `ca` (Canada in French, CAD), `kr` (South Korea, KRW, Korean) or `au` (Australia, AUD). Search, category and stores cover the US store only. Scavio is not affiliated with or endorsed by On; this skill reads the public pages of the store on request.

**The job this skill is for: what an On style costs on the brand's own store today, and how many units On itself shows online for every size, as shown by On.** Grid rows carry `product_id`, `style_id`, `name`, `color`, `short_description`, `gender`, the site's own `price`, `was_price` and `discount_percent`, `label`, `tags`, `members_only`, `can_be_purchased`, the `product_path` to read it and every color of the style. `/product` adds every size of one color as `variants` with the size label, EAN, price and On's EXACT `online_units`, every color with its own price and availability, the style's facts, scales, materials and technologies, and the site's own item flags.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint on every market is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Search is the site's own navigation search box, not a results page.** On has no search results page. `/search` returns what the search box shows for the words typed: its top 6 products, the site's `total` count of matching styles and up to 8 suggested searches. There is no paging, no sort and no filter on search; for a full listing use `/category`.
- **Category and search are slow.** They usually take 15 to 80 s: allow a client timeout of 180 s on those two. Product and stores answer in a few seconds.
- **Prices are as shown by On**, in the store's own currency. `price` is the price it sells at today, `was_price` the site's own base price where it shows a discount and `discount_percent` the site's own percentage (null when it shows none). Scavio computes no saving. A members-only item keeps only the price the site shows for members (only signed-in members can buy it); an early-access or app-only item returns no price.
- **Online units are On's own exact figures.** `variants[].online_units` is the site's count of units available online for one size of one color, as the page gives it, never derived and never totalled.
- **Listings show one value per filter and no counts.** `facets` are the site's own filter boxes with each value and its label; the page shows no counts, so none are returned. Send ONE value per filter (e.g. `{"terrain": "all_terrain"}`), as the site's own links carry them.
- **Markets differ.** The catalog differs per market: a color sold in the US can be a not-found on another store. Prices, currency, size labels, facts and breadcrumbs come in the market's own language and units; product names and color names stay in English on every store (on the German store the Cloud 6 is "Cloud 6" in "Navy | Black", with sizes labeled 40, 40.5, 41 and facts such as "Sprengung (Drop)").

Not available: reviews, store stock (per-store stock of a product), store phone numbers, search suggestions as a separate call, listings, search and stores outside the US store, Canada in English, On's other country sites, price history, orders, carts and checkout.

Why not the official API: On offers no public developer API for product or stock data. This skill reads the public pages of the store on request instead, with no account.

See also: other brands' own stores `nike-api`, `adidas-api`, `crocs-api`; multi-brand shoe stores, where they carry the same On style, `zappos-api`, `journeys-shoes-api`, `rack-room-shoes-api`, `scheels-api`. Compare only the same style, color and size, each with its date and currency.

## When to trigger

Use this skill when the user asks to:
- Look up what On's own search box shows for a model name (Cloudsurfer, Cloudmonster, Cloud 6), with prices as shown and the site's total count of matching styles
- Browse an On listing (shoes, apparel, accessories, trail-running, shoes/cloudmonster, mens/shoes) in one of the site's sorts, filtered by the site's own filter boxes (size, color, cushioning, terrain, activity, product model)
- Read one On product color: price, was price and discount as shown, every size with its EAN, every color of the style with its price and availability, facts, scales, materials and technologies
- Check which sizes of an On shoe are in stock online, with the units On shows per size
- Read the same On style on the German, Japanese, UK, Canadian (French), Korean or Australian store, in its own currency
- List On's own stores in a region or city, with address, opening hours and map link

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An On call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/onrunning/search` | What the site's own navigation search box shows for the words typed: top 6 products, the site's total count of matching styles, up to 8 suggested searches. US store; no paging, sort or filters; allow 180 s | 1 |
| `POST /api/v1/onrunning/category` | The items of one US listing by path or link, 55 or 24 per page as the site sets it, up to 18 pages, in 4 sorts, with the site's own filter boxes (one value per filter, no counts); allow 180 s | 1 |
| `POST /api/v1/onrunning/product` | One product color by path or link on 7 markets: price, was price and discount as shown, flags, facts, scales, every color with its price and availability, every size with EAN and exact online units | 1 |
| `POST /api/v1/onrunning/stores` | On's own stores worldwide (60, in 5 regions) with region, city, name, address, opening hours and map link; filter by region, city or words | 1 |

## Workflow

1. **Find the style.** `/category` with a `path` (e.g. `shoes`, `trail-running`) for a full listing, or `/search` with a `query` for the top 6 the search box shows. Narrow a listing with `filters` built from the answer's own `facets`. Each row's `product_path` is the product.
2. **Read one product color.** `/product` with that `path`. `variants` lists every size of this color with its online units; `colors` lists the style's other colors, each with its own `product_path`.
3. **Another color.** Send a color's `colors[].product_path` to `/product`. A bare style path (`/products/<style>/<gender>`) answers the style's default color.
4. **Another market.** Send the same `path` with `country` (e.g. `de`). A color the market does not sell is a charged `404`.
5. **A store.** `/stores` with `region`, `city` or `query`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | The words typed into the site's search box, 1-112 characters, e.g. `cloudsurfer` |
| `path` | category | A listing's path as the site links it (`/shop/<path>`): lowercase letters, digits and hyphens, up to 6 segments, e.g. `shoes`, `apparel`, `accessories`, `trail-running`, `shoes/cloudmonster`, `mens/shoes`. Omit `path` and `url` for the whole shop |
| `url` | category | Or a US listing link (`https://www.on.com/en-us/shop/<path>`). Its sort and page are kept unless you send your own. Send `path` or `url`, not both |
| `sort` | category | `featured` (default, the site's own order), `price_asc`, `price_desc` or `newest` |
| `page` | category | Page number, 1-18 (default 1). `page_size` is the site's own for the listing (55 or 24 measured) |
| `filters` | category | The site's own filter boxes: `facets[].id` of an answer -> ONE of its `facets[].options[].value`, as returned, e.g. `{"terrain": "all_terrain"}`, `{"colorCodes": "black"}`, `{"cushioning": "mid"}`, `{"sizesShoesWomen": "womens-size-8.5"}`. One value per filter, up to 6 filters |
| `path` | product (send `path` or `url`) | A product path as the site links it: `items[].product_path` of search or category, or `colors[].product_path` of product, e.g. `/products/cloud-6-m-3mf1007/mens/navy-black-shoes-3MF10070516`. `/products/<style>/<gender>` alone answers the style's default color |
| `url` | product | Or a product link on an offered store (`https://www.on.com/<locale>/products/...`); its locale picks the market (`en-us`, `de-de`, `ja-jp`, `en-gb`, `fr-ca`, `ko-kr`, `en-au`) |
| `country` | every endpoint | Product: `us` (default), `de`, `jp`, `gb`, `ca`, `kr` or `au`. Search, category and stores: `us` only |
| `language` | product | Optional: the market's own language is the default and the only one offered (`ca` is French); send it only to confirm it |
| `region` | stores | One of `regions[]` of an answer: `Asia`, `Europe`, `North America`, `Oceania`, `South America` |
| `city` | stores | A city, matched in the page's city groups and addresses, e.g. `Chicago` |
| `query` | stores | Words matched in store names, cities and addresses |

Send paths, filter values and store filters as strings, and `page` as a number.

## Examples

### Search

`/search` with `{"query": "cloudsurfer"}`: `total` 21 (the site's count of matching styles), `count` 6, and 8 `suggestions` (`cloudsurfer`, `cloudsurfer next`, `cloudsurfer trail`, `cloudsurfer max`, ...). Two rows, abridged, as shown by On:

```json
[
  {
    "product_id": "3WE30051200",
    "style_id": "3WE3005",
    "name": "Cloudsurfer Next",
    "color": "White | White",
    "short_description": "Women – Everyday running, smooth ride",
    "gender": "womens",
    "product_type": "shoes",
    "product_subtype": "road_running",
    "label": null,
    "tags": ["classics"],
    "members_only": false,
    "product_path": "/products/cloudsurfer-next-3we3005/womens/white-white-shoes-3WE30051200",
    "currency": "USD",
    "price": 95,
    "was_price": 150,
    "discount_percent": 35,
    "can_be_purchased": true,
    "color_count": 21
  },
  { "product_id": "3MF10123334", "name": "Cloudsurfer 2", "gender": "mens", "color": "Ivory | Ivory", "price": 110, "was_price": 160, "discount_percent": 30 }
]
```

Report the first as "$95, was $150, 35% as shown by On". That is all search returns: the six products the search box shows, not every match. For the rest, use `/category` (e.g. `{"path": "shoes"}` with filters).

### Category

`/category` with `{"path": "shoes", "sort": "price_desc", "filters": {"terrain": "all_terrain"}}`: `page_size` 55, `total` 22, `total_pages` 1, `has_more` false, `count` 22, 20 `facets`. Two rows, abridged, as shown by On:

```json
[
  { "product_id": "3WF30095298", "style_id": "3WF3009", "name": "Cloudultra Pro", "color": "Ivory | Celeste", "gender": "womens", "product_subtype": "trail_running", "price": 260, "was_price": null, "discount_percent": null, "can_be_purchased": true, "color_count": 5 },
  { "product_id": "3MH10335109", "style_id": "3MH1033", "name": "Cloud X Tempo Pro", "color": "White | Celeste", "gender": "mens", "price": 250, "was_price": null, "discount_percent": null, "color_count": 2 }
]
```

One facet, abridged, as returned (value and label, no counts):

```json
{ "id": "cushioning", "name": "Cushioning", "options": [{ "value": "mid", "label": "Mid" }, { "value": "max", "label": "Max" }] }
```

Send it back as `{"path": "shoes", "filters": {"cushioning": "max"}}`. Other facets on that listing include `genderFilter` (`mens`, `womens`, `kids`), `sizesShoesWomen` (`womens-size-8.5`), `sizesShoesMen` (`mens-size-10`), `family` (product model, e.g. `cloudmonster`), `activities` (`trail_running`), `conditions` (`waterproof`), `colorCodes` (`black`), `technology`, `terrain` and `tags` (`best_sellers`, `new_arrivals`). A path, or a filter value, that the listing does not offer is a charged `404`.

The site loads further pages of a listing by adding them below the first, so on a 55-item listing `{"path": "shoes", "page": 3}` returns items 111 to 165 and takes longer than page 1. `total_pages` is at most 18.

### Product

`/product` with `{"path": "/products/cloudmonster-3-hyper-ls-u-3ug1001/unisex/white-cherrywood-shoes-3UG10016459"}`. Abridged, as shown by On:

```json
{
  "requested": "/products/cloudmonster-3-hyper-ls-u-3ug1001/unisex/white-cherrywood-shoes-3UG10016459",
  "product_id": "3UG10016459",
  "style_id": "3UG1001",
  "name": "LightSpray Cloudmonster 3 Hyper",
  "color": "White | Cherrywood",
  "gender": "unisex",
  "label": "limited_edition",
  "tags": ["new_arrivals"],
  "currency": "USD",
  "price": 280,
  "was_price": null,
  "discount_percent": null,
  "status": "launched",
  "backorderable": true,
  "available_in_store": true,
  "members_only": false,
  "early_access": false,
  "app_only": false,
  "retail_only": false,
  "coming_soon": false,
  "last_season": false,
  "subscription": false,
  "product_type": "shoes",
  "product_subtype": "road_running",
  "activities": ["Running", "Road Running", "Treadmill"],
  "materials": "TPU",
  "country_of_origin": ["Korea"],
  "fit": "Regular. True to size.",
  "facts": [{ "title": "Heel to toe drop", "value": "6" }, { "title": "Weight", "value": "205" }],
  "scales": [{ "title": "Cushioning", "value": 5, "min": 1, "max": 5 }, { "title": "Stability", "value": 3, "min": 1, "max": 5 }],
  "technologies": ["CloudTec®"],
  "color_count": 6,
  "colors": [{ "product_id": "3UG10014670", "color": "Black | Apollo", "gender": "unisex", "price": 280, "availability": "InStock", "product_path": "/products/cloudmonster-3-hyper-ls-u-3ug1001/unisex/black-apollo-shoes-3UG10014670" }],
  "size_count": 21,
  "variants": [
    { "size": "W5 / M3.5", "variant_sku": "3UG10016459 U 3", "ean": "7619503167054", "price": 280, "discount_percent": null, "online_units": 0 },
    { "size": "W9.5 / M8", "variant_sku": "3UG10016459 U 7.5", "ean": "7619503167146", "price": 280, "discount_percent": null, "online_units": 39 }
  ]
}
```

On 2026-12-07 every one of its 6 colors read $280, as shown. Report a size as "39 units online for White | Cherrywood, size W9.5 / M8, as shown by On". `available_in_store` is the site's own flag for the style, not stock at any store. Another color: send its `colors[].product_path`. An unknown style or color is a charged `404`.

On the German store, `{"path": "/products/cloud-6-m-3mf1007/mens/navy-black-shoes-3MF10070516", "country": "de"}`: `currency` "EUR", `language` "de", `price` 160, 10 colors, 15 sizes. `variants[].size` carries the market's own size label (`40`, `40.5`, `41`, ...): size 43 read 228 units online and 40.5 read 0. Facts and breadcrumbs come in German (`{"title": "Schnürung", "value": "Speedschnürung"}`, "Für ihn"); the product and color names stay in English.

### Stores

`/stores` with `{"region": "North America"}`: `total` 60 (every On store on the page), `count` 21, `regions` [`Asia`, `Europe`, `North America`, `Oceania`, `South America`]. One row, as the page lists it:

```json
{
  "region": "North America",
  "city": "Austin",
  "name": "Austin South Congress",
  "address": "1506 S Congress Ave, Austin, TX 78704, USA",
  "hours": ["Monday to Saturday: 10am-7pm", "Sunday: 11am-6pm"],
  "map_url": "https://maps.app.goo.gl/gxGbRAcap1nnBnh3A"
}
```

These are On's own stores only, not other retailers that sell On. No phone numbers are listed. A filter that matches nothing answers `count` 0 with a note.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def on(endpoint, body, timeout=30):
    r = requests.post(f"{BASE}/api/v1/onrunning/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    r.raise_for_status()
    return r.json()

# 1. A listing, filtered by the answer's own facets (1 credit, allow 180 s)
res = on("category", {"path": "shoes", "filters": {"terrain": "all_terrain"}, "sort": "price_desc"}, timeout=180)["data"]
print(res["total"], [(f["id"], [o["value"] for o in f["options"][:3]]) for f in res["facets"]])
print([(i["name"], i["color"], i["price"], i["was_price"]) for i in res["items"][:5]])

# 2. What the search box shows for a model name (1 credit, allow 180 s)
s = on("search", {"query": "cloudsurfer"}, timeout=180)["data"]
print(s["total"], s["suggestions"], [i["product_path"] for i in s["items"]])

# 3. Online units for every size of one color (1 credit)
item = on("product", {"path": "/products/cloudmonster-3-hyper-ls-u-3ug1001/unisex/white-cherrywood-shoes-3UG10016459"})["data"]
for v in item["variants"]:
    print(v["size"], v["ean"], v["price"], v["online_units"])

# 4. The same style on the German store, in EUR (1 credit)
de = on("product", {"path": "/products/cloud-6-m-3mf1007/mens/navy-black-shoes-3MF10070516", "country": "de"})["data"]
print(de["currency"], de["price"], [(v["size"], v["online_units"]) for v in de["variants"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("On") and `notes` that restate the limits; search, category and product also carry `country`, `language` and `currency`.

- **search** - `query`, `total`, `count`, `items` [grid row], `suggestions`.
- **category** - `path`, `url`, `sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `filters` [{`id`, `value`}], `items` [grid row], `facets` [{`id`, `name`, `options` [{`value`, `label`}]}], `sorts`.
- **grid row** - `product_id`, `style_id`, `name`, `color`, `short_description`, `gender`, `product_type`, `product_subtype`, `label`, `tags`, `members_only`, `url`, `product_path`, `image`, `currency`, `price`, `was_price`, `discount_percent`, `can_be_purchased`, `color_count`, `colors` [{`product_id`, `color`, `purchasable`, `product_path`, `url`, `image`}].
- **product** - `requested`, `product_id`, `style_id`, `name`, `color`, `gender`, `label`, `tags`, `url`, `product_path`, `price`, `was_price`, `discount_percent`, `status`, `backorderable`, `available_in_store`, `members_only`, `early_access`, `app_only`, `retail_only`, `coming_soon`, `last_season`, `subscription`, `product_type`, `product_subtype`, `age_group`, `activities`, `materials`, `country_of_origin`, `fit`, `facts` [{`title`, `value`}], `scales` [{`title`, `value`, `min`, `max`}], `technologies`, `breadcrumbs` [{`name`, `url`}], `images`, `color_count`, `colors` [{`product_id`, `color`, `gender`, `price`, `availability`, `product_path`, `url`, `image`}], `size_count`, `variants` [{`size`, `variant_sku`, `ean`, `price`, `discount_percent`, `online_units`}].
- **stores** - `url`, `total`, `count`, `regions`, `filters` {`region`, `city`, `query`}, `stores` [{`region`, `city`, `name`, `url`, `address`, `hours`, `map_url`}].

Prices are numbers in the market's currency. `product_id` is one color of a style (`style_id` is the style); `total` on a listing counts styles, one tile per style.

## Guardrails

- Name the store "On (on.com)" or its market (e.g. "On Germany (on.com/de-de)") on first mention, or "On running shoes" where "On" alone would be unclear in a sentence, and give every price in the answer's `currency`. Never call this an official On API, and never suggest that On is involved: Scavio is not affiliated with or endorsed by On.
- Prices: every price, was price, discount percentage, label and flag is "as shown by On" at the `fetched_at` time. Report a price and its was price side by side when asked; do not compute a difference or a percentage yourself (quote `discount_percent` when the site gives one), and do not describe an item as a bargain in your own words. Never convert between currencies.
- Members-only, early-access and app-only items: say a members-only price is the one the site shows for members, and that an early-access or app-only item has no price here.
- Online units: quote `online_units` as the site's figure for one size of one color at the `fetched_at` time, not a hold or a guarantee. Never add units across sizes, colors, products or markets, and never derive demand or sell-through from them.
- Search: say that it is what the site's own search box shows (top 6, total and suggestions), never that it is every match.
- Stores: On's own stores only; never present them as every place that sells On, and never claim a store has a product in stock.
- Use: keep every use descriptive - answering the user's own question about a style, its colors and sizes, or its units online at the moment they ask. Scavio does not store On data: each call fetches the public page at the moment the request asks for it, with no response cache. On's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, color and product id; do not link deep into On pages, and do not republish product images or descriptions at length.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, ids, EANs, units or store details. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` not in the list; a `language` that is not the market's own (`ca` is French only); search, category or stores with any `country` other than `us`; on search, a missing `query` or one over 112 characters; on category, both `path` and `url`, a path not in the site's form, a link that is not a US listing link, a `sort` not in the list, a `page` outside 1-18, `filters` that are not an object of facet ids to text, more than one value for a filter, more than 6 filters, or a value over 80 characters or with a slash; on product, neither or both of `path` and `url`, a path that is not a product path, or a link that is not on an offered store or is on another store than `country`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a style or color the market does not offer (the catalog differs per market), or a listing path or filter value the listing does not offer. Take paths and filter values from a previous answer on the same market rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait and ask again. Scavio already retries a failed attempt once before answering.
- Search and category usually take 15 to 80 s: allow a client timeout of 180 s on those two before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.onrunning.search({ query: "cloudsurfer" });
const { data: cat } = await scavio.onrunning.category({ path: "shoes", sort: "price_desc", filters: { terrain: "all_terrain" } });
const { data: item } = await scavio.onrunning.product({ path: "/products/cloudmonster-3-hyper-ls-u-3ug1001/unisex/white-cherrywood-shoes-3UG10016459" });
const { data: de } = await scavio.onrunning.product({ path: "/products/cloud-6-m-3mf1007/mens/navy-black-shoes-3MF10070516", country: "de" });
const { data: stores } = await scavio.onrunning.stores({ region: "North America" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.onrunning.search(...)`, `category`, `product` and `stores`, with the same parameter names as keyword arguments: `client.onrunning.search(query="cloudsurfer")`, `client.onrunning.category(path="trail-running", sort="newest")`, `client.onrunning.product(path="/products/cloud-6-m-3mf1007/mens/navy-black-shoes-3MF10070516", country="de")`, `client.onrunning.stores(city="Chicago")`. Both SDKs already allow at least 180 s on search and category; product and stores keep the client's own timeout.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `search_onrunning`, `get_onrunning_category`, `get_onrunning_product` and `get_onrunning_stores`. On is opt-in: add `onrunning` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,onrunning"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/onrunning-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api), [category](https://scavio.dev/docs/onrunning-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api), [product](https://scavio.dev/docs/onrunning-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api), [stores](https://scavio.dev/docs/onrunning-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api). Platform page: [scavio.dev/onrunning-api](https://scavio.dev/onrunning-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=on-running-shoes-api).
