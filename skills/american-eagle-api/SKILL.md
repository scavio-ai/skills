---
name: american-eagle-api
description: American Eagle & Aerie API for American Eagle's own online store (www.ae.com, one store for American Eagle and Aerie, with OFFLINE by Aerie; jeans, clothing, intimates, activewear, pajamas and gifts; the US store in English, Canada in English or French and Mexico in Spanish or English, each in its own currency) - what an American Eagle or Aerie item costs today as shown by American Eagle, the price it asks now and the higher list price it shows beside a sale price, the site's own labels and offer texts, and for one product (one color of a style) every size with its own price and the site's own online stock level as shown (available, Only a Few Left Online or Sold Out; no unit counts), the style's other colors, details, materials, fit notes and breadcrumbs (on 2026-12-12 the US AE Slim Jean in Midnight Blue read 35.97 USD beside a list price of 59.95 with the label High Stretch, 40 sizes from 26 X 28 to 44 X 32, one shown as Only a Few Left Online and one as Sold Out, in 6 colors; the Aerie women's clothing listing (tops, bottoms and dresses) counted 1,233 items, sorted by price low to high the first at 11.98 USD beside 29.95). One listing by id or link with its first 30 items and the site's total, its filters with counts (category, size, color, price, brand) and five sorts (featured, price low to high, price high to low, new arrivals, online exclusives); the main menu of either brand with every listing id. 3 endpoints, 1 credit each; usually 2 to 12 s, allow 60 s. No keyword search, search suggestions, store pickup or store stock, reviews, the international store or items past the first 30 of a listing.
version: 1.0.0
tags: american-eagle, american-eagle-api, american-eagle-outfitters, ae-com, aerie, aerie-api, offline-by-aerie, american-eagle-jeans, american-eagle-prices, american-eagle-sale, american-eagle-clearance, american-eagle-product-data, american-eagle-sizes, american-eagle-stock, american-eagle-canada, american-eagle-mexico, aerie-prices, aerie-leggings, aerie-activewear, aerie-pajamas, aerie-clearance, jeans, denim, leggings, activewear, intimates, pajamas, clothing, apparel, fashion, sizes, sku, category-listing, product-data, ecommerce, usd, cad, mxn, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/americaneagle-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api

---

# American Eagle & Aerie API - Jeans and Clothing Prices, Sizes, Stock Levels

Read American Eagle's own online store (www.ae.com), one store for both of its brands, American Eagle and Aerie (with OFFLINE by Aerie): jeans and clothing, intimates, activewear, pajamas and gifts. One product in full, one listing with its filters and sorts, and the main menu of either brand. All three endpoints return structured JSON and cost 1 credit each.

**Three countries, each store in its own language and currency.** Pick the store with `country` and, where it has two languages, `language`: `us` (English, USD), `ca` (`en` default or `fr`, CAD) and `mx` (`es` default or `en`, MXN). Default `us` in English. Every answer carries `store` "American Eagle & Aerie", `country`, `language` and `currency`. Mexico has its own catalog: an id taken from the US or Canada store may not exist there, and that is a charged `404`.

American Eagle, Aerie and their marks are trademarks of their owner. Scavio is not affiliated with or endorsed by American Eagle Outfitters; this skill reads the public pages of its store on request.

**The job this skill is for: what an American Eagle or Aerie item costs today in one country, the list price the site shows beside a sale price, and for one color of a style every size with its own price and the site's own online stock level.** Listing items carry `id`, `name`, `brand`, `url`, `price`, `list_price`, `clearance`, `sold_out`, `coming_soon`, `flags`, `promotions`, `image` and `colors`. `/product` adds `style_id`, `color_id`, `gender`, `color`, `price_range`, `online_only`, `description`, `details`, `materials`, `fit`, `category`, `breadcrumbs`, `images`, `size_count`, `available_sizes` and `sizes` with each size's `sku`, `price`, `list_price`, `online_only`, `stock_level` and `stock_status`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty listing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 12 s; allow 60 s.** Set that client timeout.
- **No keyword search.** The store's search is not offered, and neither are its suggestions. Find items by listing: read the menu with `/categories`, list one listing with `/category`, and narrow it with the site's filters and sorts.
- **The first 30 items of a listing.** `/category` returns the listing's first 30 items in the site's order for the sort and filters sent, with the site's `total` for the whole listing. There is no page parameter: narrow the listing with `filters` or another `sort` to reach other items.
- **Prices as shown, in the store's currency.** `price` is what American Eagle asks now and `list_price` the higher price it shows beside it (null when it shows one price). `promotions` are the site's own offer texts (some need its card or rewards program) and never change a price. Savings are never computed.
- **The site's own stock level, per size, online.** `stock_status` is how the site shows a size: `available` (no label), `few_left` (Only a Few Left Online) or `sold_out` (Sold Out), with the site's own `stock_level` (0, 1 or 2) behind it. There are no unit counts and no store stock.

Not available: keyword search, search suggestions, store pickup and store stock, reviews, the international store, items past the first 30 of a listing, price history and orders.

Why this skill: no account or sign-in is needed. It reads the public pages of the store on request and returns them as structured JSON.

See also: `abercrombie-hollister-api` for Abercrombie & Fitch and Hollister, `gap-old-navy-api` for Gap and Old Navy, `pacsun-api` for PacSun and `victorias-secret-api` for Victoria's Secret and PINK. Compare prices only with each answer's date and currency.

## When to trigger

Use this skill when the user asks to:
- Read one American Eagle or Aerie product: the price it asks now and the list price beside it, every size with its own price and the site's online stock level, the style's other colors, details, materials and fit notes
- List one American Eagle or Aerie listing (e.g. men's jeans, Aerie leggings, new arrivals, clearance) with its first 30 items and the site's total, sorted by price, new arrivals or online exclusives
- Narrow a listing with the site's own filters (category, size, color, price range, brand) and read the counts it shows for each
- Read the main menu of American Eagle or Aerie to find the id of a listing
- Compare what one style costs in the US, Canada and Mexico stores, each in its own currency

Do not use it for keyword search, search suggestions, store stock or pickup, reviews, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every American Eagle call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 12 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/americaneagle/product` | One product by its id or link, one color of a style: name, brand, color, the price asked now and the list price during a sale, every size with its own price and the site's own online stock level, the style's other colors, the site's labels and offer texts, details, materials, fit notes, breadcrumbs and images | 1 |
| `POST /api/v1/americaneagle/category` | One listing by its id or link (e.g. women's jeans, Aerie bras, new arrivals, clearance): its first 30 items in the site's order with the site's total, its filters with counts, its five sorts and its sub-listings | 1 |
| `POST /api/v1/americaneagle/categories` | The main menu of American Eagle (`brand` `ae`, the default) or Aerie (`aerie`): its sections and every listing link with the id to send to category | 1 |

## Workflow

1. **Pick the store.** `country` (`us`, `ca`, `mx`) and, for `ca` and `mx`, `language`. Send the same `country` and `language` on every call of one question.
2. **Find the listing.** `/categories` with `brand` `ae` or `aerie`. Every node with `listing` true has an `id` (e.g. `cat870009`, `clrcat4840006`, `brg_dyn_m7gbahcw5m`); nodes with `listing` false are pages without a product grid.
3. **List it.** `/category` with that `id` (or a listing `url`), optionally a `sort` (`featured`, `price_asc`, `price_desc`, `newest`, `online_exclusives`).
4. **Narrow it.** To reach items past the first 30, send `filters` built from `facets` of the answer: `{facet id: value or [values]}`, e.g. `{"Color": "white"}`. Check `unmatched_filters`: values the site did not apply are listed there.
5. **Read a product.** `/product` with `id` (`items[].id` of a listing, or `colors[].id` of a product answer for another color) and the same `country` and `language`, or with one product `url`.
6. **Answer.** Quote prices as the site shows them, in the answer's `currency`, the stock level as the site's own label for each size, and the `fetched_at` time.

## Parameters

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | The product id, one color of a style: `items[].id` of category or `colors[].id` of product, the last part of a product link, e.g. `0117_6981_483`. Send `id` or `url` |
| `url` | Or a product link, e.g. `https://www.ae.com/us/en/p/men/jeans/slim-fit-jeans/ae-slim-jean/0117_6981_483`; its market is read from it |
| `country` | `us` (default), `ca` or `mx`. With `url` it may be left out; if sent it must match the link |
| `language` | `en` on `us`; `en` (default) or `fr` on `ca`; `es` (default) or `en` on `mx` |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `id` | A listing id as categories gives it (`categories[].id`, `children[].id`) or `subcategories[].id` of a listing answer, e.g. `cat870009`. Send `id` or `url`, not both |
| `url` | Or a listing link, e.g. `https://www.ae.com/us/en/c/aerie/clothing/cat870009`; its market, and any filter and sort it carries, are read from it |
| `country`, `language` | As on product |
| `sort` | `featured` (default), `price_asc`, `price_desc`, `newest` (new arrivals) or `online_exclusives` |
| `filters` | The site's own filters: `{facet id: value or [values]}` from `facets[].id` and `facets[].options[].value` of an answer, e.g. `{"Color": "white"}` or `{"Size": ["Dresses#XS#3070", "Dresses#S#3240"]}`. Several values of one facet match any of them. Up to 10 facets and 20 values each |

### Categories (`/categories`)

| Parameter | Description |
|---|---|
| `brand` | `ae` (American Eagle, the default) or `aerie` (Aerie) |
| `country`, `language` | As on product |

## Examples

All captured on 2026-12-12 on the US store (www.ae.com, English, USD).

### Product

`/product` with `{"id": "0117_6981_483"}` (links, images, description, breadcrumbs and notes left out; three of 40 sizes, one of six colors and part of `materials` and `fit` shown):

```json
{
  "store": "American Eagle & Aerie",
  "country": "us",
  "language": "en",
  "currency": "USD",
  "requested": "0117_6981_483",
  "id": "0117_6981_483",
  "style_id": "6981",
  "color_id": "483",
  "name": "AE Slim Jean",
  "brand": "AE",
  "gender": "Men",
  "color": "Midnight Blue",
  "price": 35.97,
  "list_price": 59.95,
  "price_range": { "min": 35.97, "max": 35.97 },
  "clearance": false,
  "sold_out": false,
  "coming_soon": false,
  "online_only": false,
  "flags": "High Stretch",
  "promotions": ["Extra 10% off with Real Rewards credit card"],
  "details": ["Flex+: Authentic denim look with lightweight flexibility and comfort you have to feel to believe.", "High stretch level that keeps its shape", "Dark wash"],
  "materials": ["79% Cotton, 20% Recycled Cotton, 1% Elastane", "Imported"],
  "fit": ["Slim through thigh and leg", "Slim 13.5\" leg opening"],
  "category": { "name": "Jeans", "id": "cat6430041" },
  "colors": [
    { "id": "0117_6980_001", "name": "Black" }
  ],
  "size_count": 40,
  "available_sizes": 39,
  "sizes": [
    { "sku": "0041381492", "size": "26 X 28", "size_code": "2628", "price": 35.97, "list_price": 59.95, "online_only": false, "stock_level": 0, "stock_status": "available" },
    { "sku": "0041490657", "size": "26 X 30", "size_code": "2630", "price": 35.97, "list_price": 59.95, "online_only": true, "stock_level": 1, "stock_status": "few_left" },
    { "sku": "0041381575", "size": "30 X 34", "size_code": "3034", "price": 35.97, "list_price": 59.95, "online_only": false, "stock_level": 2, "stock_status": "sold_out" }
  ]
}
```

Report it as "AE Slim Jean in Midnight Blue (id 0117_6981_483 on the US store): 35.97 USD as shown by American Eagle, with a list price of 59.95 beside it and the label High Stretch; 40 sizes from 26 X 28 to 44 X 32, 39 of them not sold out; 26 X 30 shown as Only a Few Left Online and 30 X 34 as Sold Out; 6 colors". The site's offer text Extra 10% off with Real Rewards credit card is quoted as shown and does not change the price.

### Category

`/category` with `{"id": "cat870009", "sort": "price_asc"}` on Aerie: `name` "Women's Clothing: Tops, Bottoms & Dresses", `brand` "AERIE", `total` 1233, `count` 30, five `facets` (brand, Category, Size, Price, Color) and 7 `subcategories` (Tops, Bottoms, Dresses & Skirts, Base Layers, Matching Sets, Loungewear, Go-To Collection). The first item (link and image left out):

```json
{
  "id": "0447_5078_073",
  "name": "OFFLINE By Aerie OG Cotton Legging",
  "brand": "OFFLINE",
  "price": 11.98,
  "list_price": 29.95,
  "clearance": false,
  "sold_out": false,
  "coming_soon": false,
  "flags": null,
  "promotions": ["Extra 10% off with Real Rewards credit card"],
  "colors": [{ "id": "0447_5078_073", "name": "True Black" }]
}
```

One facet as the site shows it, with its counts:

```json
{
  "id": "sale_price_AEO_US",
  "name": "Price",
  "options": [
    { "value": "10-25", "name": "$10 - $25", "group": null, "count": 333, "selected": false },
    { "value": "25-50", "name": "$25 - $50", "group": null, "count": 825, "selected": false },
    { "value": "50-75", "name": "$50 - $75", "group": null, "count": 165, "selected": false },
    { "value": "75-*", "name": "Over $75", "group": null, "count": 6, "selected": false }
  ]
}
```

Report it as "Aerie, Women's Clothing: Tops, Bottoms & Dresses: 1,233 items on the US store; sorted by price low to high, the first is the OFFLINE By Aerie OG Cotton Legging at 11.98 USD as shown by American Eagle, with a list price of 29.95 beside it". To see the items past the first 30, send a filter such as `{"sale_price_AEO_US": "25-50"}` or one of the `subcategories`.

### Categories

`/categories` with `{"brand": "aerie"}`: `count` 121 listing links under 8 top links - Gifts (`cat6770012`), New (`brg_dyn_m7gbahcw5m`), Clothing + Accessories (`cat870009`), Pajamas (`cat6460089`), Bras (`cat4840012`), Undies (`cat6460002`), Activewear (`cat1090003`) and Clearance (a page without a product grid, `listing` false, whose columns hold listings such as View All `clrcat4840006`). One top link, children shortened:

```json
{
  "name": "Clothing + Accessories",
  "url": "https://www.ae.com/us/en/c/aerie/clothing-accessories/cat870009",
  "id": "cat870009",
  "listing": true,
  "children": [
    { "name": "View All", "url": "https://www.ae.com/us/en/c/aerie/clothing-accessories/cat870009", "id": "cat870009", "listing": true, "group": "Clothing" },
    { "name": "Tops", "url": "https://www.ae.com/us/en/c/aerie/tops/cat4130031", "id": "cat4130031", "listing": true, "group": "Clothing" }
  ]
}
```

A product id or a listing id the store does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def americaneagle(endpoint, body):
    # usually 2 to 12 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/americaneagle/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. The Aerie menu on the US store (1 credit)
menu = americaneagle("categories", {"brand": "aerie"})["data"]
for c in menu["categories"]:
    print(c["name"], c["id"], c["listing"], len(c["children"]))

# 2. One listing, price low to high, narrowed by a filter (1 credit)
cat = americaneagle("category", {"id": "cat870009", "sort": "price_asc", "filters": {"Color": "white"}})["data"]
print(cat["name"], cat["total"], cat["count"], cat["unmatched_filters"])
for i in cat["items"]:
    print(i["id"], i["name"], i["price"], i["list_price"], i["sold_out"])

# 3. One product with every size (1 credit)
p = americaneagle("product", {"id": "0117_6981_483"})["data"]
print(p["name"], p["currency"], p["price"], p["list_price"], p["available_sizes"], p["size_count"])
for s in p["sizes"]:
    print(s["size"], s["price"], s["stock_status"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store`, `country`, `language`, `currency` and `notes` that restate the limits.

- **product** - `store`, `country`, `language`, `currency`, `requested`, `id`, `style_id`, `color_id`, `name`, `brand`, `gender`, `color`, `url`, `price`, `list_price`, `price_range` {`min`, `max`}, `clearance`, `sold_out`, `coming_soon`, `online_only`, `flags`, `promotions`, `description`, `details`, `materials`, `fit`, `category` {`name`, `id`}, `breadcrumbs` [{`id`, `name`, `url`}], `colors` [{`id`, `name`, `url`, `image`}], `images`, `size_count`, `available_sizes`, `sizes` [{`sku`, `size`, `size_code`, `price`, `list_price`, `online_only`, `stock_level`, `stock_status`}], `notes`.
- **category** - `store`, `country`, `language`, `currency`, `id`, `name`, `brand`, `sort`, `filters`, `unmatched_filters`, `total`, `count`, `items` [{`id`, `name`, `brand`, `url`, `price`, `list_price`, `clearance`, `sold_out`, `coming_soon`, `flags`, `promotions`, `image`, `colors`}], `facets` [{`id`, `name`, `options` [{`value`, `name`, `group`, `count`, `selected`}]}], `sorts`, `subcategories` [{`name`, `url`, `id`}], `breadcrumbs`, `notes`.
- **categories** - `store`, `country`, `language`, `currency`, `brand`, `count`, `categories` [{`name`, `url`, `id`, `listing`, `children` [{`name`, `url`, `id`, `listing`, `group`}]}], `notes`. `count` is the number of listing links; `group` is the title of the menu column a link sits in.

Prices are numbers in the answer's `currency`. A product `id` is one color of a style (style group, style and color, e.g. `0117_6981_483`); `colors` lists the style's other colors with their ids. `price_range` is the lowest and highest current price over all sizes, and `available_sizes` counts the sizes not sold out. `flags` is the site's own label text (e.g. New, Bestseller, High Stretch) and `promotions` its offer texts. `description`, `details`, `materials` and `fit` are the site's own text blocks. Size options in `facets` carry the size group they belong to (`group`, e.g. Dresses); the facet `brand` is the site's own brand list (e.g. Aerie, OFFLINE). `total` is the site's count for the whole listing; `count` is the number of items returned (at most 30).

## Guardrails

- Name the store with its country on first mention, e.g. "American Eagle (ae.com, US)" or "Aerie (ae.com, Canada)", and give every price in the answer's `currency`. Never call this an official American Eagle or Aerie API, and never suggest that American Eagle Outfitters is involved: Scavio is not affiliated with or endorsed by American Eagle Outfitters.
- Prices: every price is "as shown by American Eagle" at the `fetched_at` time. Quote `list_price` and `promotions` only as the site shows them; never compute a saving, never call a price the lowest, and never convert between currencies.
- Stock: quote `stock_status` as the site's own online label for a size (no label, Only a Few Left Online, Sold Out) at that moment. Never present it as a unit count or as store stock, and never predict when a size will be available.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its colors and sizes or a listing at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a size or a price. Scavio does not store American Eagle data: each call fetches the public page at the moment the request asks for it, with no response cache. American Eagle's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not link to American Eagle pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never adds to a bag, never reserves and never orders anything.
- Never fabricate prices, ids, SKUs, sizes, labels, stock levels or listing totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("American Eagle is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("American Eagle is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product the store does not have (`American Eagle has no product ... in the ... store (take id from category or a product link of that store).`) or a listing it does not have (`American Eagle has no listing ... in the ... store (ids come from categories).`). Mexico has its own catalog, so an id from the US or Canada store may be a charged `404` there. Take ids from a previous answer of the same store rather than guessing them.
- An empty listing is charged too: `total` 0 and no items, and `notes` says "American Eagle shows no items in this listing here."
- `400` means a missing or invalid parameter, and it is not charged: a `country` outside `us`, `ca` and `mx`, or a `language` that store does not have; a product `id` that is not in the form `0117_6981_483`; neither or both of `id` and `url` on category; a link that is not a product or listing link of the store, or one on a market not served; a `country` or `language` that does not match the link; a `sort` outside the five; `filters` that are not `{facet id: value or [values]}`, a value with `|` or `,`, more than 10 facets or 20 values; a `brand` other than `ae` or `aerie`; a brand landing page id (`cat4840006`, `cat200005`), which has no product grid.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: menu } = await scavio.americaneagle.categories({ brand: "aerie" });
const { data: list } = await scavio.americaneagle.category({ id: "cat870009", sort: "price_asc", filters: { Color: "white" } });
const { data: product } = await scavio.americaneagle.product({ id: "0117_6981_483" });
const { data: mx } = await scavio.americaneagle.categories({ brand: "ae", country: "mx", language: "es" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.americaneagle.product(...)`, `client.americaneagle.category(...)` and `client.americaneagle.categories(...)`, with the same parameter names as keyword arguments: `client.americaneagle.product(id="0117_6981_483")`, `client.americaneagle.category(id="cat870009", sort="newest", filters={"Color": "white"})`, `client.americaneagle.categories(brand="aerie")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `get_americaneagle_product`, `get_americaneagle_category` and `get_americaneagle_categories`. American Eagle is opt-in: add `americaneagle` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,americaneagle"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [product](https://scavio.dev/docs/americaneagle-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api), [category](https://scavio.dev/docs/americaneagle-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api), [categories](https://scavio.dev/docs/americaneagle-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api). Platform page: [scavio.dev/americaneagle-api](https://scavio.dev/americaneagle-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=american-eagle-api).
