---
name: pacsun-api
description: PacSun API for PacSun (pacsun.com, the US store; USD) - what a piece costs at PacSun and whether the PacSun stores near a US ZIP code show one size as available for pickup, as shown by PacSun - the price, the struck-through list price shown beside it, the site's own sale flag, its promotion lines and product tags exactly as shown, the site's own like count, every size of a color with its variant id and the site's own in-stock flag, and for one size the status the site's own pickup check shows at each nearby store (Available, Out of Stock), with address, published phone and hours (on 2026-12-06 the Pacsun Parallel Applique Striped Fleece Hoodie, product 0193519271044, showed USD 67.96 beside a list price of USD 84.95 in 5 sizes, and the site's pickup check for size MED near Chicago ZIP 60601 listed 8 stores, nearest first, one of them reading Available) with keyword search, category pages, brand pages and the sale pages, up to 48 a page, in the site's five sorts with the site's own filters (brand, size, color, gender, style, special offer); the stores near a ZIP code or a point within the store finder's own radius choices and one store's page with weekly hours and its in-store pickup line; search box suggestions. 9 endpoints, 1 credit each. US store only, USD only, store stock is a status (no unit counts), no reviews.
version: 1.0.0
tags: pacsun, pacsun-com, pacsun-api, pacific-sunwear, pacsun-prices, pacsun-search, pacsun-store-stock, pacsun-stock-checker, pacsun-in-store-pickup, pacsun-stores, pacsun-store-locator, pacsun-store-hours, pacsun-sale, pacsun-brands, fear-of-god-essentials, streetwear, apparel, graphic-tees, hoodies, jeans, store-stock, in-store-pickup, store-locator, product-search, product-data, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/pacsun-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api
---

# PacSun API - Product Search, Prices, Store Stock Status, Stores

Read PacSun (pacsun.com), the US apparel and streetwear store: keyword search, category pages, brand pages and the sale pages, one product with every size of its color, the pickup status of one size at the PacSun stores near a US ZIP code, the stores near a ZIP code or a point, one store's page and the search box's suggestions. All 9 endpoints return structured JSON and cost 1 credit each.

This skill covers the US PacSun store only, with prices in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by PacSun; this skill reads the public pages of the store on request.

**The job this skill is for: what a piece costs at PacSun, and whether the nearby PacSun stores show one size as available for pickup, as shown by PacSun.** Grid rows carry `pid`, `name`, `brand`, `price`, `list_price`, `on_sale`, `promotions`, `badges`, `likes`, the sizes the tile lists and its other colors. `/product` adds every size of the color with its variant id (`sku`), the site's own `in_stock` and `availability`. `/store-stock` takes a variant id (or a product with a size) and a US `zip` and returns the nearby stores with the site's own status for that size.

Six limits shape every answer, so say them plainly:
- **Prices are as shown by PacSun, in USD.** `price` is the price the site shows and `list_price` the struck-through list price it shows beside it (null when it shows none); `on_sale` only says the site shows the price as reduced. `promotions` (e.g. `Extra 30% Off - Applies in cart`) and `badges` are the site's own lines and tags, returned exactly as shown and labelled as PacSun's; any end date or time limit in them is PacSun's text, not Scavio's. Scavio computes no saving, no percentage and no cart price. Every answer is checked for US dollar prices; prices in another currency are never returned.
- **Store stock is a status, never a count.** `/store-stock` returns the nearby stores the site's own pickup check lists for one size and one ZIP code, nearest first, each with the site's own `status` for that size exactly as shown (e.g. `Available`, `Out of Stock`). `available` only says the status reads Available. PacSun shows no unit counts here, and none are returned.
- **`likes` is PacSun's own figure.** It is the site's like count for the item exactly as shown. Scavio derives nothing from it and totals nothing.
- **Search is the site's own matching.** `/search` returns PacSun's own matches for the keywords, which are loose: a misspelled or nonsense query can still return items. Read `total` and the rows rather than assuming every row contains the words.
- **Filters are the grid's own.** `filters` is an object of a facet's `attribute` (e.g. `brand`, `size`, `color`, `gender`, `special-offers`) to one of its `options[].value` or an array of them, in plain text exactly as the facets show them (e.g. `Fear of God ESSENTIALS`, `Graphics & Tees`). Up to 6 filters, 10 values each. `applied_filters` is the site's own echo of what it applied; a value the site did not apply gets a note.
- **Pages hold up to 48 items.** `page_size` is 1-48 and defaults to 48. The examples below were captured at `page_size` 12 to keep them short, so their `total_pages` are counted in pages of 12.

Not available: reviews (not offered), other countries and converted prices, unit counts at stores, store prices (the site shows one price), UPCs, price history, orders, carts and checkout.

Why not the official API: PacSun offers no public developer API for product or store data. This skill reads the public pages of pacsun.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search PacSun by keyword with prices, list prices, the site's sale flag, promotion lines, product tags and like counts
- Browse a PacSun category page (e.g. men's graphic tees, women's baggy jeans, kids hoodies, new arrivals), a brand page (e.g. adidas, Levi's, Fear of God ESSENTIALS) or the sale pages, sorted by the site's own sorts and narrowed by its own filters (brand, size, color, gender, style, special offer)
- Read one PacSun product: price, list price, promotion lines, tags, fact lines (fabric, care, fit), breadcrumbs, colors and every size with its variant id and the site's in-stock flag
- Check whether the PacSun stores near a US ZIP code show one size as available for in-store pickup, with address, phone and hours
- Find the PacSun stores near a US ZIP code or a point, or read one store's weekly hours and pickup line
- Get the search box's suggestions for what the user has typed

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A PacSun call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/pacsun/search` | Keyword search: sorted, filtered and paged (up to 48 a page), with total, total pages, the site's filters and the site's echo of what it applied | 1 |
| `POST /api/v1/pacsun/category` | The items of one listing page (a category, collection or brand page as the site's menu links it) by path or link, with the same controls | 1 |
| `POST /api/v1/pacsun/brand` | The items of one brand page, or its mens, womens or kids page, by brand slug, with the same controls | 1 |
| `POST /api/v1/pacsun/sale` | The items of the sale page (all, mens, womens or kids), with the same controls | 1 |
| `POST /api/v1/pacsun/product` | One product by product id, variant id or link: price, list price, promotion lines, tags, likes, fact lines, breadcrumbs, colors and every size with its variant id and the site's stock flags | 1 |
| `POST /api/v1/pacsun/store-stock` | The site's own pickup status of one size at the stores near a US ZIP code, nearest first, with address, phone and hours | 1 |
| `POST /api/v1/pacsun/stores` | The stores the site's store finder lists near a US ZIP code or a point, nearest first, with address, phone, map point and hours | 1 |
| `POST /api/v1/pacsun/store` | One store's page: address, phone, map point, in-store pickup line and weekly hours | 1 |
| `POST /api/v1/pacsun/suggestions` | The search box's suggestions: terms and products | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, `/category` with a `path` (e.g. `/mens/graphic-tees/`), `/brand` with a `brand` slug (e.g. `adidas`), `/sale`, or `/suggestions` for what has been typed.
2. **Narrow.** Send a facet's `attribute` and one or more of its `options[].value` back in `filters`; add `sort`, `page` and `page_size`.
3. **Read one product.** `/product` with a row's `pid` (e.g. `0193519271044`) or `url`. A tile's `pid` can be a variant id; the product endpoint then answers with that variant's product and a note says so.
4. **Check the stores.** `/store-stock` with a size's `sku` from the product's `sizes` (e.g. `10043635`) and a US `zip`, or with the product's `pid` and a `size` (its `size` text, e.g. `MED`, or its `size_code`).
5. **Find a store.** `/stores` with a US `zip` (or `latitude` and `longitude`) and an optional `radius`, then `/store` with a store's `slug` for its weekly hours.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), suggestions (required) | Keywords, 1-100 characters, e.g. `graphic tee`. On suggestions, what has been typed so far, 1-60 characters, e.g. `jean` |
| `path` | category (send `path` or `url`) | A listing path as the site's menu links it, lower case words and dashes, e.g. `/mens/graphic-tees/`, `/womens/jeans/baggy/`, `/kids/hoodies/`, `/new-arrivals/mens/`, or a brand page such as `/adidas/mens/` |
| `url` | category | Or a pacsun.com listing link. Its own filters and sort are kept unless you send your own |
| `brand` | brand (required) | The brand page's slug as the site links it, lower case, words joined by `-`, e.g. `adidas`, `levis`, `north-face`, `john-galt` |
| `department` | brand, sale | Optional: `mens`, `womens` or `kids`. On brand, the brand's department page (`/adidas/mens/`); on sale, that department's sale page. Omitted: the brand's main page, or the whole sale page |
| `sort` | search, category, brand, sale | `featured`, `newest`, `best_sellers`, `price_asc` or `price_desc` (the site's five sorts). Omitted: the site's default order |
| `page` | search, category, brand, sale | Page 1-100 |
| `page_size` | search, category, brand, sale | Items per page, 1-48 (default 48) |
| `filters` | search, category, brand, sale | An object of a facet's `attribute` to one value or an array of up to 10 values (several values of one facet match any of them), e.g. `{"brand": "Fear of God ESSENTIALS"}` or `{"brand": "adidas", "size": ["M", "L"]}`. Attributes and values come from an answer's `facets`, in plain text as `options[].value` gives them; the same value works on search, category, brand and sale. A value may not contain `|`. At most 6 attributes |
| `pid` | product, store-stock (send `pid` or `url`) | A product id (`items[].pid` of search or a listing, e.g. `0193519271044`) or a variant id (`sizes[].sku` of product), digits only, as a string |
| `url` | product, store-stock | Or a pacsun.com product link, `https://www.pacsun.com/<brand>/<name>-<pid>.html` as the site links it |
| `sku` | store-stock (send `sku` alone, or `pid` / `url` with `size`) | A variant id: one size of one color, `sizes[].sku` of product, e.g. `"10043635"` |
| `size` | store-stock (with `pid` or `url`) | The size as the product's size picker shows it (`sizes[].size`, e.g. `MED` or `KIDS 8`) or its `size_code` (e.g. `9300`) |
| `zip` | store-stock (required), stores (send `zip` or a point) | A 5-digit US ZIP code as a string, e.g. `"60601"`: the stores near it |
| `latitude`, `longitude` | stores | Or a point, both as numbers, e.g. `33.648` and `-117.921` |
| `radius` | stores | Miles: `15`, `30` (default), `50`, `100` or `300`, the store finder's own choices |
| `slug` | store (send `slug` or `url`) | A store's slug, `stores[].slug` of stores, ending in its store number, e.g. `fashion-island-newport-beach-ca-1237` |
| `url` | store | Or a pacsun.com store link (`https://www.pacsun.com/store/<slug>`) |
| `country` | every endpoint | Optional, `us` only (the default) |

Leave `filters` out rather than sending an empty object. Never join several values into one string: send them as an array.

## Examples

### Search

`/search` with `{"query": "hoodie", "filters": {"brand": "Fear of God ESSENTIALS"}, "page_size": 12}`: `total` 23, `total_pages` 2 (pages of 12; one page at the default 48), `count` 12, `has_more` true, `applied_filters` {"brand": ["Fear of God ESSENTIALS"]}, `landing_page` null. The first row, abridged, as shown by PacSun:

```json
{
  "pid": "0192611980012070",
  "name": "Women's Yellow Modern Hoodie",
  "brand": "Fear of God ESSENTIALS",
  "url": "https://www.pacsun.com/fear-of-god-essentials/womens-yellow-modern-hoodie-0192611980012070.html",
  "color": "YELLOW",
  "color_code": "070",
  "price": 126,
  "price_text": "$126.00",
  "list_price": 180,
  "list_price_text": "$180.00",
  "on_sale": true,
  "promotions": [],
  "badges": [],
  "likes": 51,
  "category": "fear-ofgod",
  "sizes": [
    { "size": "SML", "size_code": "9200" },
    { "size": "MED", "size_code": "9300" },
    { "size": "LRG", "size_code": "9400" }
  ],
  "colors": []
}
```

(Rows also carry `markdown_type`, the site's own label for the price, and `image`.) `sizes` on a tile are the sizes its quick-shop lists; they do not say which are in stock (`/product` does). The facets on that answer are `gender`, `refineWomenStyle`, `refineMenStyle`, `refineKidsStyle`, `brand` (88 values), `size` and `color`, each {`attribute`, `label`, `options` [{`value`, `label`, `count`, `selected`}]}; search facets mostly show no counts. A search with no matches answers 200 with `total` 0. PacSun answers some keywords with one of its own pages: the answer names it in `landing_page` and its items are that page's.

### Category

`/category` with `{"path": "/mens/graphic-tees/", "sort": "best_sellers", "page_size": 12}`: `site_sort` "best_sellers", `total` 3062, `total_pages` 256 (pages of 12), `count` 12, `has_more` true. One row, abridged, as shown by PacSun:

```json
{
  "pid": "0125611980114120",
  "name": "Bright White Classic T-Shirt",
  "brand": "Fear of God ESSENTIALS",
  "color": "BRIGHT WHITE",
  "price": 70,
  "price_text": "$70.00",
  "list_price": null,
  "list_price_text": null,
  "on_sale": false,
  "promotions": [],
  "badges": [],
  "likes": 579,
  "category": "fear-ofgod"
}
```

The facets on that answer: `brand`, `size`, `special-offers`, `style-mens-pop-tees` (Type), `color` and `22-sale`, with the site's own counts where it shows them. A path that is not a listing page is a charged `404`; filters that match nothing answer 200 with `total` 0.

### Brand

`/brand` with `{"brand": "adidas", "department": "mens", "sort": "price_desc", "page_size": 12}`: `path` "/adidas/mens/", `total` 111, `total_pages` 10 (pages of 12), `count` 12. The first row, abridged:

```json
{
  "pid": "0399089",
  "name": "Silver Faux Leather Airliner Duffel Bag",
  "brand": "adidas",
  "url": "https://www.pacsun.com/adidas/silver-faux-leather-airliner-duffel-bag-0644505030016.html",
  "color": "SILVER",
  "price": 125,
  "list_price": null,
  "on_sale": false,
  "badges": ["Low Stock"],
  "likes": 50,
  "sizes": [{ "size": "1SZ", "size_code": "9900" }]
}
```

Here the tile's `pid` is a variant id: `/product` accepts it and answers with that variant's product. `badges` such as `Low Stock` are the site's own tags. A brand without that page is a charged `404`.

### Sale

`/sale` with `{"department": "womens", "filters": {"special-offers": "Now 15% Off"}, "page_size": 12}`: `path` "/womens/sale/", `total` 215, `total_pages` 18 (pages of 12), `applied_filters` {"special-offers": ["Now 15% Off"]}. `Now 15% Off` is a value of the site's own Special Offer facet, sent back exactly as the facet shows it. The first row, abridged, as shown by PacSun:

```json
{
  "pid": "0563387",
  "name": "Bondi Halter Top",
  "brand": "Beverly and Beck",
  "color": "BROWN",
  "price": 26.34,
  "price_text": "$26.34",
  "list_price": 30.99,
  "list_price_text": "$30.99",
  "on_sale": true,
  "promotions": ["15% Off Markdown", "Extra 30% Off - Applies in cart"],
  "badges": ["PS Exclusive"],
  "likes": 882,
  "colors": [
    { "color": "BROWN", "color_code": null },
    { "color": "PINK", "color_code": null },
    { "color": "IVORY", "color_code": null }
  ]
}
```

`promotions` are PacSun's own lines, returned verbatim: Scavio does not apply them to `price`.

### Product

`/product` with `{"pid": "0193519271044"}`. Abridged, as shown by PacSun:

```json
{
  "requested_pid": "0193519271044",
  "pid": "0193519271044",
  "name": "Pacsun Parallel Applique Striped Fleece Hoodie",
  "brand": "Pacsun",
  "color": "MULTI",
  "color_code": "089",
  "price": 67.96,
  "price_text": "$67.96",
  "list_price": 84.95,
  "list_price_text": "$84.95",
  "on_sale": true,
  "promotions": ["20% Off Savings", "Extra 30% Off - Applies in cart"],
  "badges": ["New Arrival"],
  "likes": 95,
  "breadcrumbs": [
    { "name": "Men's", "url": "https://www.pacsun.com/mens/" },
    { "name": "Tops", "url": "https://www.pacsun.com/mens/tops/" },
    { "name": "Parallel Applique Striped Fleece Hoodie", "url": null }
  ],
  "features": ["Striped hoodie", "Soft fleece lining", "Boxy cropped fit", "50% cotton 50% polyester", "Machine washable"],
  "colors": [{ "color": "MULTI", "color_code": "089", "selected": true, "in_stock": true }],
  "sizes": [
    { "size": "MED", "size_code": "9300", "sku": "10043635", "in_stock": true, "selectable": true, "availability": "in stock" },
    { "size": "XXLRG", "size_code": "9600", "sku": "10043641", "in_stock": false, "selectable": false, "availability": "out of stock" }
  ]
}
```

The answer also carries `brand_url`, `url` and `images`; the sample has 5 sizes, 3 promotion lines and 12 fact lines. `features` are the fact lines of the description (fabric, care, fit, model measurements). Each color is its own product id on PacSun; `colors` lists the colors of this product page. The size picker shows stock words, never unit counts. A dead product id is a charged `404`.

### Store stock

`/store-stock` with `{"pid": "0193519271044", "size": "MED", "zip": "60601"}` (or `{"sku": "10043635", "zip": "60601"}`): `sku` "10043635", `size` "MED", `size_code` "9300", `count` 8, `stores_available` 1. Two of the stores, abridged, as the site's pickup check shows them:

```json
[
  { "store_id": "0140", "name": "Old Orchard Shopping Center", "address": "153 OLD ORCHARD RD E16", "city": "SKOKIE", "state": "IL", "postal_code": "60077", "phone": "(847) 675-2931", "distance_miles": 13.7, "status": "Out of Stock", "available": false },
  { "store_id": "0155", "name": "Woodfield", "address": "WOODFIELD MALL D-350", "city": "SCHAUMBURG", "state": "IL", "postal_code": "60173", "phone": "(847) 413-0424", "distance_miles": 24, "status": "Available", "available": true }
]
```

Each store also carries `hours` [{`day`, `hours`}], e.g. `{"day": "Monday", "hours": "10:00 AM - 8:00 PM"}`. `status` is the site's own word for the size at that store; there is no unit count. The answer also carries `pid`, `name` and `color`. A size the product does not offer is a charged `404` whose message lists the sizes it offers. A ZIP with no stores nearby answers 200 with `count` 0.

### Stores and store

`/stores` with `{"zip": "92627", "radius": 50}`: `latitude` 33.648, `longitude` -117.921 (the ZIP code's center point), `radius` 50, `count` 19, nearest first. The first store, abridged:

```json
{ "store_id": "1237", "name": "Fashion Island", "slug": "fashion-island-newport-beach-ca-1237", "address": "1009 NEWPORT CENTER DR", "city": "NEWPORT BEACH", "state": "CA", "postal_code": "92660", "phone": "(714) 656-3999", "latitude": 33.6149, "longitude": -117.87825, "distance_miles": 3.36 }
```

(Each also carries `url` and `hours`; `phone` is the store's published phone.) `/store` with `{"slug": "fashion-island-newport-beach-ca-1237"}` returns that store's page: `store_id`, `name`, `title` ("Pacsun - Fashion Island"), address, `phone`, map point, `in_store_pickup` (true on the sample) and `hours` as shown, e.g. `{"day": "Sunday", "hours": "11:00 AM - 6:00 PM"}`. Holiday hours can differ; the site sets them. A dead slug is a charged `404`.

### Suggestions

`/suggestions` with `{"query": "jean"}`: `count` 9. Abridged:

```json
{
  "terms": [
    { "term": "jeans", "query": "Jeans" },
    { "term": "jean shorts", "query": "Jean Shorts" }
  ],
  "products": [
    { "pid": "0860602840148", "name": "Zoe Low Rise Girlfriend Jeans Light Blue Wash", "brand": "Pacsun", "price": 41.96, "list_price": 59.95, "on_sale": true, "badges": ["Sustainable"], "likes": 3035 }
  ]
}
```

Products carry the same fields as grid rows. Send a term's `query` to `/search`, a product's `pid` to `/product`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def pacsun(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/pacsun/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, one brand (1 credit, allow 180 s)
res = pacsun("search", {"query": "hoodie", "filters": {"brand": "Fear of God ESSENTIALS"}})["data"]
print(res["total"], res["applied_filters"], [(i["pid"], i["price"], i["list_price"]) for i in res["items"][:5]])

# 2. A category page in the site's best-sellers sort (1 credit)
page = pacsun("category", {"path": "/mens/graphic-tees/", "sort": "best_sellers"})["data"]
print(page["total"], [(i["name"], i["price"], i["on_sale"]) for i in page["items"][:5]])

# 3. One product with every size of its color (1 credit)
item = pacsun("product", {"pid": "0193519271044"})["data"]
print(item["name"], item["price"], [(s["size"], s["sku"], s["availability"]) for s in item["sizes"]])

# 4. The pickup status of one size at the stores near a ZIP code (1 credit, allow 180 s)
stock = pacsun("store-stock", {"sku": "10043635", "zip": "60601"})["data"]
print(stock["size"], [(s["name"], s["city"], s["distance_miles"], s["status"]) for s in stock["stores"]])

# 5. Stores near a ZIP code, then one store's hours (1 credit each)
near = pacsun("stores", {"zip": "92627", "radius": 50})["data"]
store = pacsun("store", {"slug": near["stores"][0]["slug"]})["data"]
print(store["name"], store["hours"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("PacSun"), `country`, `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `landing_page`, `filters`, `sort`, `site_sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items` [{`pid`, `name`, `brand`, `url`, `color`, `color_code`, `price`, `price_text`, `list_price`, `list_price_text`, `on_sale`, `markdown_type`, `promotions`, `badges`, `likes`, `category`, `sizes` [{`size`, `size_code`}], `colors` [{`color`, `color_code`}], `image`}], `applied_filters`, `facets` [{`attribute`, `label`, `options` [{`value`, `label`, `count`, `selected`}]}].
- **category** - `path`, `url`, `filters`, and the same grid fields as search.
- **brand** - `brand`, `department`, `path`, `url`, `filters`, and the same grid fields as search.
- **sale** - `department`, `path`, `url`, `filters`, and the same grid fields as search.
- **product** - `requested_pid`, `pid`, `name`, `brand`, `brand_url`, `url`, `color`, `color_code`, `price`, `price_text`, `list_price`, `list_price_text`, `on_sale`, `promotions`, `badges`, `likes`, `breadcrumbs` [{`name`, `url`}], `features`, `images`, `colors` [{`color`, `color_code`, `selected`, `in_stock`}], `sizes` [{`size`, `size_code`, `sku`, `in_stock`, `selectable`, `availability`}].
- **store-stock** - `pid`, `name`, `color`, `sku`, `size`, `size_code`, `zip`, `count`, `stores_available`, `stores` [{`store_id`, `name`, `address`, `city`, `state`, `postal_code`, `phone`, `distance_miles`, `status`, `available`, `hours` [{`day`, `hours`}]}].
- **stores** - `zip`, `latitude`, `longitude`, `radius`, `count`, `stores` [{`store_id`, `name`, `slug`, `url`, `address`, `city`, `state`, `postal_code`, `phone`, `latitude`, `longitude`, `distance_miles`, `hours` [{`day`, `hours`}]}].
- **store** - `store_id`, `name`, `title`, `slug`, `url`, `address`, `city`, `state`, `postal_code`, `country`, `phone`, `latitude`, `longitude`, `in_store_pickup`, `hours` [{`day`, `hours`}].
- **suggestions** - `query`, `count`, `terms` [{`term`, `query`}], `products` [the grid row fields].

Prices are decimals in USD.

## Guardrails

- Name the store "PacSun (pacsun.com)" on first mention and give every price in USD. This skill covers the US PacSun store only; do not offer it for other countries, other currencies or other retailers. Never call it an official or PacSun API, and never suggest that PacSun is involved: Scavio is not affiliated with or endorsed by PacSun.
- Prices and promotions: every price, list price, sale flag, promotion line and tag is "as shown by PacSun" at the `fetched_at` time. Report `price` and `list_price` side by side when asked; do not compute a difference, a percentage or a price after a promotion yourself. Quote promotion lines verbatim as PacSun's own text, and never restate a sale end date, a time limit or any urgency as your own claim. Do not describe an item as a bargain or a saving in your own words.
- Store stock: `status` is the site's own word for one size at one store, a snapshot at the `fetched_at` time. Never turn it into a quantity ("several left", "plenty"), and never present it as a hold or a guarantee that the item will be there.
- Figures: `likes` and facet `count` values are PacSun's own figures as shown. Quote them as PacSun's; never add them up and never derive sales, demand or popularity rankings from them.
- Reviews: not offered by this skill. If asked, say that reviews are not available here.
- Use: keep every use descriptive - answering the user's own question about a product, a listing, a size at nearby stores or a store at the moment they ask. Scavio does not store PacSun data: each call fetches the public page at the moment the request asks for it, with no response cache. PacSun's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and `pid`; do not republish product images or descriptions at length.
- Never fabricate prices, ids, sizes, statuses, store details or promotion text. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search and suggestions, a missing `query` or one too long (100 characters on search, 60 on suggestions); on search, category, brand and sale, a `sort` not in the list, a `page` outside 1-100, a `page_size` outside 1-48, `filters` that are not an object, a filter name that is not a refinement id, a facet given twice, more than 6 facets or more than 10 values for one, or a value containing `|`; on category, neither or both of `path` and `url`, or a path or link that is not a listing page; on brand, a malformed slug; on brand and sale, a `department` other than mens, womens or kids; on product, neither `pid` nor `url`, a `pid` that is not 6-18 digits, a link that is not a pacsun.com product link, or a `pid` and `url` that name different products; on store-stock, a missing or malformed `zip`, `sku` sent together with `pid`, `url` or `size`, neither `sku` nor a `size`, or a malformed `size`; on stores, neither or both of `zip` and a point, a ZIP code that is not a known US ZIP code, only one of `latitude` and `longitude`, or a `radius` not in the list; on store, neither or both of `slug` and `url`, or a slug without its store number; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a dead product or variant id, a path that is not a listing page, a brand without that page, a size the product does not offer (the message lists its sizes), a variant that is not a size of the product, or a dead store slug. A search or a filtered listing with no matches is not an error: it answers 200 with `total` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api).
- `502` and `503` mean the site could not be read right now, including an answer whose prices were not in US dollars after a retry. They are not charged; a `503` carries `Retry-After`.
- Most answers take 2-15 s and some about 30 s (a retry included); category, brand, product and store-stock are the slowest. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.pacsun.search({ query: "hoodie", filters: { brand: "Fear of God ESSENTIALS" } });
const { data: cat } = await scavio.pacsun.category({ path: "/mens/graphic-tees/", sort: "best_sellers" });
const { data: brand } = await scavio.pacsun.brand({ brand: "adidas", department: "mens", sort: "price_desc" });
const { data: sale } = await scavio.pacsun.sale({ department: "womens" });
const { data: item } = await scavio.pacsun.product({ pid: "0193519271044" });
const { data: stock } = await scavio.pacsun.storeStock({ sku: "10043635", zip: "60601" });
const { data: near } = await scavio.pacsun.stores({ zip: "92627", radius: 50 });
const { data: store } = await scavio.pacsun.store({ slug: "fashion-island-newport-beach-ca-1237" });
const { data: sug } = await scavio.pacsun.suggestions({ query: "jean" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.pacsun.search(...)`, `category`, `brand`, `sale`, `product`, `store_stock`, `stores`, `store` and `suggestions`, with the same parameter names as keyword arguments: `client.pacsun.search(query="hoodie")`, `client.pacsun.product(pid="0193519271044")`, `client.pacsun.store_stock(sku="10043635", zip="60601")`.

## MCP

The Scavio MCP server exposes all 9 endpoints as tools: `search_pacsun`, `get_pacsun_category`, `get_pacsun_brand`, `get_pacsun_sale`, `get_pacsun_product`, `get_pacsun_store_stock`, `get_pacsun_stores`, `get_pacsun_store` and `get_pacsun_suggestions`. PacSun is opt-in: add `pacsun` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,pacsun"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/pacsun-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [category](https://scavio.dev/docs/pacsun-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [brand](https://scavio.dev/docs/pacsun-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [sale](https://scavio.dev/docs/pacsun-sale?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [product](https://scavio.dev/docs/pacsun-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [store stock](https://scavio.dev/docs/pacsun-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [stores](https://scavio.dev/docs/pacsun-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [store](https://scavio.dev/docs/pacsun-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api), [suggestions](https://scavio.dev/docs/pacsun-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api). Platform page: [scavio.dev/pacsun-api](https://scavio.dev/pacsun-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pacsun-api).
