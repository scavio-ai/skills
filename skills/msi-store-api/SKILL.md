---
name: msi-store-api
description: MSI Store API for MSI's own US online store (us-store.msi.com; laptops, desktops, monitors, graphics cards, motherboards, PC components, gaming gear, last chance clearance and certified refurbished; US store, USD) - what an MSI gaming laptop, desktop, monitor, graphics card or motherboard costs today as shown by the MSI store, the price it asks now, the price it shows struck through next to it with its offer text and the store's own discount figure, whether the store shows its buy button or Notify Me and its stock line, the category path and key points, and for one product its model number, condition, warranty, the bundle options it offers with the add-on price of each choice and its full specification table, plus the store's own reviews with the star average, per-star counts and aspect scores (on 2026-12-12 the search "rtx 5070" sorted price high to low counted 41 products, the PRO DP400 AI 2NVR-024US workstation reading 2,999 USD beside a struck-through 3,499 with the offer text Limited Time Offer and the store's discount of 500; the Stealth GS series listing counted 13 laptops, the Stealth 18 AI Studio at 2,699 beside 3,199.99; the MAG 271QPX QD-OLED monitor read 579.99 USD, In Stock, 3-YEARS Limited Warranty, 5 stars from 18 reviews). Keyword search with up to 100 rows a page and nine sorts; one listing (a product line, a series, deals, last chance clearance or certified refurbished) by path or link with the store's filters; one product by id or link; its reviews 3 a page; what the search box suggests; the store's menu. 6 endpoints, 1 credit each; usually 1 to 5 s, allow 60 s. US store only. No other countries, prices for a chosen set of options, product compare, reviews by star, the PC configurator or rebates.
version: 1.0.0
tags: msi, msi-store, msi-api, msi-store-api, us-store-msi-com, msi-prices, msi-search, msi-product-data, msi-laptops, msi-gaming-laptops, msi-desktops, msi-monitors, msi-graphics-cards, msi-motherboards, msi-refurbished, msi-clearance, msi-reviews, msi-specs, msi-stock-status, stealth, raider, titan, vector, katana, crosshair, aegis, mag, mpg, gaming-laptops, laptop-prices, gaming-desktops, gaming-monitors, monitors, graphics-cards, gpu-prices, motherboards, pc-components, gaming-gear, refurbished, clearance, product-reviews, product-specs, product-search, search-suggestions, product-data, electronics, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/msi-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api

---

# MSI Store API - Gaming Laptop, Graphics Card and Monitor Prices, Specs, Reviews

Read MSI's own US online store (us-store.msi.com): laptops, desktops, monitors, graphics cards, motherboards, PC components and gaming gear, plus its deals, last chance clearance and certified refurbished listings. Keyword search, one listing by its path, one product in full, the store's own reviews, what the search box suggests and the store's menu. All six endpoints return structured JSON and cost 1 credit each.

**US store only, in USD.** There is no `country` parameter: every answer comes from the US store and carries `store` "MSI Store", `country` "us" and `currency` "USD".

MSI and its product line names (Stealth, Raider, MAG, MPG and others) are trademarks of their owner. Scavio is not affiliated with or endorsed by MSI; this skill reads the public pages of the MSI store on request.

**The job this skill is for: what an MSI laptop, desktop, monitor, graphics card or motherboard costs today in the MSI store, the struck-through price, offer text and discount the store shows beside it, whether the store offers it for purchase now, its full specification table and what its own reviewers say.** Search and category rows carry `id`, `name`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `offer_label`, `discount`, `available`, `categories`, `highlights` and `position`. `/product` adds `images`, `availability`, `model`, `condition`, `warranty`, `options` and `specs`. `/reviews` returns the store's review panel: the star average, the review count, the count per star, the average per aspect and each review's stars, title, text, date, use answers and aspect stars.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 1 to 5 s (up to about 15 s for 100 rows a page); allow 60 s.** Set that client timeout.
- **Prices as shown.** `price` is the price the MSI store asks now and `was_price` the price it shows struck through next to it (null when it shows one price), in USD. `offer_label` is the store's own text above them (e.g. Limited Time Offer) and `discount` is the store's own discount figure in USD (0 when it gives none). Savings are never computed.
- **Availability is the site's own state.** `available` is true when the store shows its buy button for the item and false when it shows Notify Me in its place; on `/product`, `availability` is the store's own stock line (e.g. In Stock). There are no unit counts.
- **Keyword search is loose.** The store's search matches words in product names, so accessories often come first (`laptop` finds power adapters). For a product line, use `/category` with a path from `/categories` (e.g. `Laptops/Gaming-Series/Stealth-GS-Series`), which also gives the store's filters.
- **Options are listed, not priced together.** `/product` lists each option the store offers with the add-on price shown next to each choice; the total for a chosen set of options is not calculated.

Not available: other countries, a price for a chosen set of options, product compare, reviews by star, the PC configurator, rebates, price history and orders.

Why this skill: no account or sign-in is needed. It reads the MSI store's public pages on request and returns them as structured JSON.

See also: `lenovo-api` for Lenovo, `newegg-api` for Newegg, `micro-center-api` for Micro Center, `best-buy-product-data` for Best Buy, `bh-photo-api` for B&H Photo and `amazon-product-data` for Amazon. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search the MSI store for a laptop, desktop, monitor, graphics card or motherboard by model name or keyword, with price, struck-through price and the store's offer text
- List one MSI product line or series (e.g. Stealth GS gaming laptops, MAG gaming monitors), narrowed with the store's own filters (processor, graphics, memory, storage, screen size) and sorted by price, name, rating or model
- List the store's deals, last chance clearance or certified refurbished items
- Read one MSI store product: price, offer text, stock line, model number, condition, warranty, bundle options with their add-on prices and the full specification table
- Read the MSI store's own reviews of a product: star average, per-star counts, aspect scores and review texts
- See what the store's search box suggests for a partial model name, or the store's menu of product lines and series

Do not use it for other countries, a price for a chosen set of options, product compare, the PC configurator, rebates, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every MSI Store call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 1 to 5 s (up to about 15 s for 100 rows a page); allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/msi/search` | What the store's own search finds for the words typed: up to 100 rows a page (12 by default) with the store's total and page count, the price as shown, the struck-through price and offer text, the store's discount figure, whether it offers the item for purchase now, its category path and key points; the store's nine sorts | 1 |
| `POST /api/v1/msi/category` | One listing by its path or link: a product line or series, or a deals, last chance clearance or certified refurbished listing. The same rows as search, up to 60 a page, the page title, the store's filters for the listing with the ones applied marked, filter ids it did not apply, its sorts and paging | 1 |
| `POST /api/v1/msi/product` | One product by the store's id or product link: the price as shown, struck-through price, offer text, discount, buy button state and stock line, category path, model number, condition, warranty, key points, options (required bundles with the add-on price of each choice, included offers), the full specification table and images | 1 |
| `POST /api/v1/msi/reviews` | The store's own reviews of one product, 3 a page, newest first: star average, review count, count per star, average per aspect (Performance, Feature, Value, Reliability), and each review's stars, title, text, date, use answers and aspect stars. Reviewer names are not returned | 1 |
| `POST /api/v1/msi/suggestions` | The products the store's search box suggests for the words typed (up to 5), each with its id, name and link | 1 |
| `POST /api/v1/msi/categories` | The store's own menu: groups (laptops, desktops, monitors, graphics cards, motherboards, components, gaming gear, EV solutions, sales), their product lines and series, each with the path to send to `/category` | 1 |

## Workflow

1. **Find the product line.** `/categories` once for the store's paths, then `/category` with a `path` (e.g. `Laptops/Gaming-Series/Stealth-GS-Series`, `Sale/LAST-CHANCE-CLEARANCE/Laptop-Deals`, `Sale/Refurbished/Certified-NB`). For a model name, `/search` with a `query`, or `/suggestions` first when the user only has part of a name.
2. **Narrow.** On `/category`, send `filters` as option ids from `facets[].options[].id` of a previous answer (e.g. `["158"]` for GeForce RTX 50 Series on the Stealth GS listing) and a `sort`. Ids the store did not apply come back in `unmatched_filters`.
3. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same inputs.
4. **Read a product.** `/product` with `id` (`items[].id` of search or category, or `suggestions[].id`), or with one product `url`.
5. **Read its reviews.** `/reviews` with the same `id`; `page` for more, 3 a page.
6. **Answer.** Quote `price`, `was_price`, `offer_label` and `discount` as the store shows them, the buy button state and stock line, with the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the store's search box, up to 100 characters, with at least one letter or digit, e.g. `rtx 5070`. A model name works best (e.g. `MAG 271QPX`) |
| `sort` | `relevance` (default), `name_asc`, `name_desc`, `price_asc`, `price_desc`, `rating_desc`, `rating_asc`, `model_asc` or `model_desc`: the store's own sorts |
| `page` | The page of results, 1-200 (default 1) |
| `page_size` | Rows a page, 1-100 (default 12, as on the store's own page) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `path` | A listing on the store as a path: `categories[].path` of `/categories`, e.g. `Laptops/Gaming-Series/Stealth-GS-Series`, `Monitors/Gaming-Monitors`, `Sale/Refurbished/Certified-NB`. Send `path` or `url` |
| `url` | Or one listing link on the store, e.g. `https://us-store.msi.com/Sale/LAST-CHANCE-CLEARANCE/Laptop-Deals` |
| `filters` | The store's filter ids, a list of up to 20 from `facets[].options[].id` of a category answer, e.g. `["158"]`. Several ids narrow the listing as the store does |
| `sort`, `page` | As on search |
| `page_size` | Rows a page, 1-60 (default 12) |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | The store's product id: `items[].id` of search or category, or `suggestions[].id`, e.g. `2134` (the `SKU_2134` form works too). Send `id` or `url` |
| `url` | Or one product link on the store, e.g. `https://us-store.msi.com/MAG-271QPX-QD-OLED` |

### Reviews (`/reviews`)

| Parameter | Description |
|---|---|
| `id` | Required. The store's product id, e.g. `2134` |
| `page` | The page of reviews, 3 a page, 1-200 (default 1) |

### Suggestions (`/suggestions`)

| Parameter | Description |
|---|---|
| `query` | Required. The first letters or words of a product name, up to 100 characters, e.g. `stealth` |

### Categories (`/categories`)

No parameters: send `{}`.

Send the query, path and ids as strings (an id may also be a number) and `page` and `page_size` as numbers.

## Examples

All captured on 2026-12-12.

### Search

`/search` with `{"query": "rtx 5070", "sort": "price_desc"}`: `total` 41, `total_pages` 4, `count` 12, `has_more` true. One row (key points shortened here), as shown by the MSI store:

```json
{
  "id": "3157",
  "name": "PRO DP400 AI 2NVR-024US Workstation Desktop",
  "url": "https://us-store.msi.com/PRO-DP400-AI-2NVR-024US",
  "price": 2999,
  "price_text": "$2,999.00",
  "was_price": 3499,
  "was_price_text": "$3,499.00",
  "offer_label": "Limited Time Offer",
  "discount": 500,
  "available": true,
  "categories": ["Desktops", "BUSINESS & PRODUCTIVITY", "Pro Series"],
  "highlights": ["Intel® Core™ Ultra 7 265F 2.4 - 5.3 GHz", "NVIDIA® GeForce RTX 5070 Ti 16G GDDR7", "2TB M.2 NVMe SSD"],
  "position": 2
}
```

Report it as "PRO DP400 AI 2NVR-024US workstation desktop (id 3157), 2,999 USD as shown by the MSI store beside a struck-through 3,499, offer text Limited Time Offer, the store's discount 500 USD; buy button shown". The first row of that answer, the Infinite ZS 9NVR-1482US gaming desktop at 3,699 USD, had `available` false: the store showed Notify Me in place of its buy button.

### Category

`/category` with `{"path": "Laptops/Gaming-Series/Stealth-GS-Series"}`: `page_title` "MSI Stealth GS Gaming Laptops | Slim Gaming Notebooks | MSI-US Store", `total` 13, `total_pages` 2, `count` 12, `has_more` true, `unmatched_filters` []. One row (key points left out):

```json
{
  "id": "2336",
  "name": "Stealth 18 AI Studio A1VHG-008US 18\" UHD Gaming Laptop",
  "price": 2699,
  "price_text": "$2,699.00",
  "was_price": 3199.99,
  "was_price_text": "$3,199.99",
  "offer_label": "Limited Time Offer",
  "discount": 500.99,
  "available": true,
  "categories": ["Laptops", "GAMING LAPTOPS", "Stealth GS Series"],
  "position": 2
}
```

One of the ten facets on that answer, as the store gives it (the store shows no counts):

```json
{ "name": "VIDEO GRAPHICS", "options": [{ "id": "158", "name": "GeForce RTX 50 Series", "selected": false }, { "id": "112", "name": "GeForce RTX 40 Series", "selected": false }] }
```

The ten facets were AI, processor, video graphics, memory, storage size, screen size, display type, display feature, form factor and operating system. Send `{"path": "Laptops/Gaming-Series/Stealth-GS-Series", "filters": ["158"]}` to narrow the listing to the RTX 50 Series laptops.

### Product

`/product` with `{"id": "2134"}` (images, key points, option choices and the specification table shortened here):

```json
{
  "store": "MSI Store",
  "country": "us",
  "currency": "USD",
  "requested": "2134",
  "product": {
    "id": "2134",
    "name": "MAG 271QPX QD-OLED 27\" QHD 360Hz Flat Gaming Monitor",
    "price": 579.99,
    "price_text": "$579.99",
    "was_price": null,
    "was_price_text": null,
    "offer_label": null,
    "discount": 0,
    "available": true,
    "availability": "In Stock",
    "categories": ["Monitors", "GAMING MONITORS", "MAG Series"],
    "model": "MAG 271QPX QD-OLED",
    "condition": "New",
    "warranty": "3-YEARS Limited Warranty",
    "highlights": ["Limited Time Offer: Get the MPG MT161DR for just $84.99!", "27\" Flat Gaming display", "Fastest 0.03ms (GtG) Response Time and 360Hz Refresh Rate"],
    "options": [
      {
        "id": "12893",
        "name": "Bundle & Save on Monitor Arms",
        "required": true,
        "values": [
          { "id": "39843", "name": "Monitor Only / Without Bundle", "price_add": 0, "price_add_text": "+$0.00" },
          { "id": "60738", "name": "MPG MT161DR RGB Dual Monitor Mounting Kit", "price_add": 84.99, "price_add_text": "+$84.99" }
        ]
      }
    ],
    "specs": [
      { "name": "Panel Type", "value": "QD-OLED" },
      { "name": "Resolution", "value": "2560 x 1440 (QHD)" },
      { "name": "Refresh Rate", "value": "360Hz" },
      { "name": "Manufacturer Warranty", "value": "3 Year" }
    ]
  }
}
```

Report it as "MAG 271QPX QD-OLED 27-inch QHD 360 Hz gaming monitor (id 2134), 579.99 USD as shown by the MSI store, no struck-through price; In Stock; new, 3-YEARS Limited Warranty; its required option Bundle & Save on Monitor Arms runs from +$0.00 (monitor only) to +$129.99 for a mounting kit". That answer's specification table had 38 rows and the option 9 choices.

A product id or link the store does not have is a charged `404`.

### Reviews

`/reviews` with `{"id": "2134"}`: `total_pages` 6, `has_more` true, `count` 3.

```json
{
  "rating": {
    "average": 5,
    "count": 18,
    "distribution": { "1": 0, "2": 0, "3": 0, "4": 0, "5": 18 },
    "aspects": { "Performance": 4.9, "Feature": 4.9, "Value": 4.9, "Reliability": 5 }
  },
  "reviews": [
    {
      "rating": 5,
      "title": "Works well!",
      "text": "This is my first OLED monitor and I'm impressed with its quality. The only downside is that text is slightly blurry but it doesn't make things difficult to read. Overall I love this monitor, it's good for the price!! :^]",
      "date": "2026-02-21",
      "answers": [
        { "question": "What is the Primary Use of this Product?", "answer": "Gaming" },
        { "question": "What is the Secondary Use of this Product?", "answer": "School" }
      ],
      "aspects": { "Performance": 5, "Feature": 5, "Value": 5, "Reliability": 5 }
    }
  ]
}
```

Report it as "the MSI store shows 5 stars from 18 reviews for the MAG 271QPX QD-OLED, all 18 at 5 stars; aspect averages Performance 4.9, Feature 4.9, Value 4.9, Reliability 5. A review from 2026-02-21: first OLED monitor, impressed with the quality, text slightly blurry". The store answers an id it does not have with the same empty panel as a product without reviews: check the id with `/product` when it matters.

### Suggestions

`/suggestions` with `{"query": "stealth"}`: `count` 5.

```json
{
  "suggestions": [
    { "id": "3394", "name": "Refurbished | Stealth 18 HX AI A2XWIG-028US 18\" QHD+ Gaming Laptop", "url": "https://us-store.msi.com/Stealth-18-HX-AI-A2XWIG-028US-RF" },
    { "id": "2687", "name": "Stealth 16 AI A2HWFG-041US 16\" QHD Gaming Laptop", "url": "https://us-store.msi.com/Stealth-16-AI-A2HWFG-041US" }
  ]
}
```

Three of the five were refurbished units. A suggestion that links to a listing rather than a product has `id` null. Send a product `id` to `/product` for its price and stock line.

### Categories

`/categories` with `{}`: `count` 9 groups (LAPTOPS, DESKTOPS, MONITORS, GRAPHIC CARDS, MOTHERBOARDS, COMPONENTS, GAMING GEARS, EV SOLUTIONS, SALES). One product line, as the store gives it (series shortened here):

```json
{
  "name": "GAMING LAPTOPS",
  "path": "Laptops/Gaming-Series",
  "url": "https://us-store.msi.com/Laptops/Gaming-Series",
  "children": [
    { "name": "Titan GT Series", "path": "Laptops/Gaming-Series/Titan-GT-Series", "url": "https://us-store.msi.com/Laptops/Gaming-Series/Titan-GT-Series", "children": [] },
    { "name": "Stealth GS Series", "path": "Laptops/Gaming-Series/Stealth-GS-Series", "url": "https://us-store.msi.com/Laptops/Gaming-Series/Stealth-GS-Series", "children": [] }
  ]
}
```

The SALES group holds PROMOTIONS (Flash Deals, Combo Deals, Free Monitor Deals), LAST CHANCE CLEARANCE (Laptop Deals, Component Deals) and CERTIFIED REFURBISHED (Certified System, Certified Component). A group the store does not link has `path` null. A few entries are landing pages rather than product listings (Lucky Deals, Copilot+ PC): `/category` answers those with a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def msi(endpoint, body):
    # usually 1 to 5 s (up to about 15 s for 100 rows a page); allow 60 s
    r = requests.post(f"{BASE}/api/v1/msi/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. One series with a filter, price low to high (1 credit)
res = msi("category", {"path": "Laptops/Gaming-Series/Stealth-GS-Series", "filters": ["158"], "sort": "price_asc"})["data"]
print(res["total"], res["total_pages"], res["unmatched_filters"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"], i["was_price"], i["offer_label"], i["available"])

# 2. Keyword search (1 credit)
s = msi("search", {"query": "rtx 5070", "sort": "price_desc"})["data"]
print(s["total"], [(i["id"], i["name"], i["price"]) for i in s["items"][:5]])

# 3. One product with its options and specification table (1 credit)
p = msi("product", {"id": "2134"})["data"]["product"]
print(p["name"], p["price"], p["availability"], p["condition"], p["warranty"])
print([(o["name"], [(v["name"], v["price_add"]) for v in o["values"]]) for o in p["options"]])

# 4. The store's own reviews, 3 a page (1 credit)
rv = msi("reviews", {"id": "2134"})["data"]
print(rv["rating"], [(x["rating"], x["title"], x["date"]) for x in rv["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("MSI Store"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `sort`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `name`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `offer_label`, `discount`, `available`, `categories`, `highlights`, `position`}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `path`, `url`, `page_title`, `filters`, `unmatched_filters`, `sort`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [as search], `facets` [{`name`, `options` [{`id`, `name`, `selected`}]}], `sorts`, `notes`.
- **product** - `store`, `country`, `currency`, `requested`, `product` {`id`, `name`, `url`, `images`, `price`, `price_text`, `was_price`, `was_price_text`, `offer_label`, `discount`, `available`, `availability`, `categories`, `model`, `condition`, `warranty`, `highlights`, `options` [{`id`, `name`, `required`, `values` [{`id`, `name`, `price_add`, `price_add_text`}]}], `specs` [{`name`, `value`}]}, `notes`.
- **reviews** - `store`, `country`, `currency`, `product_id`, `page`, `total_pages`, `has_more`, `rating` {`average`, `count`, `distribution`, `aspects`}, `count`, `reviews` [{`rating`, `title`, `text`, `date`, `answers` [{`question`, `answer`}], `aspects`}], `notes`.
- **suggestions** - `store`, `country`, `currency`, `query`, `count`, `suggestions` [{`id`, `name`, `url`}], `notes`.
- **categories** - `store`, `country`, `currency`, `count`, `categories` [{`name`, `path`, `url`, `children` [{`name`, `path`, `url`, `children`}]}], `notes`.

Prices are numbers in USD; `price_text`, `was_price_text` and `price_add_text` are the store's own text. `id` is the key for `/product` and `/reviews`. `categories` is the store's category path for the item and `highlights` its listed key points. `model` and `condition` (new or certified refurbished) come from the store's specification table; `warranty` is its warranty badge text. Required `options` are lists with the add-on price shown next to each choice; the others are offers included with the product as the store lists them. `total` is the store's own count.

## Guardrails

- Name the store on first mention as "the MSI store (us-store.msi.com, US)" and give every price in USD. Never call this an official MSI API, and never suggest that MSI is involved: Scavio is not affiliated with or endorsed by MSI.
- Prices: every price is "as shown by the MSI store" at the `fetched_at` time. Quote `was_price`, `offer_label` and `discount` only as the store shows them; never compute a saving, never add option prices into a total and never call a price the lowest.
- Availability: describe `available` as the store showing its buy button or Notify Me at that moment, and quote `availability` as the store's own stock line. Never present it as a unit count, and never predict when an item will be available.
- Reviews: quote ratings and review text as the store shows them, and keep quotes short. Reviewer names are never returned; do not try to identify reviewers.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its availability, its specifications or its reviews at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store MSI store data: each call fetches the public page at the moment the request asks for it, with no response cache. The MSI store's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and store id; do not link to MSI store pages, and do not republish images, specification tables or review text at length.
- Read-only: this skill never signs in, never configures a PC, never reserves and never orders anything.
- Never fabricate prices, numbers, availability, specs, ratings, reviews or offer text. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The MSI store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the store is busy right now ("The MSI store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product id or link the store does not have (`The MSI store has no product ... (take id from search, category or suggestions, or send a product link).`), or a listing path the store does not have or a menu landing page that is not a product listing (`The MSI store has no product listing at ... (the categories endpoint lists the store's own paths).`). Take ids and paths from a previous answer rather than guessing them.
- An empty answer is charged too: no products for a search ("The MSI store shows no results for this search."), no products on a listing with these filters, no more results past a page, no reviews for a product (also the answer for an id the store does not have), no suggestions ("The MSI store suggests nothing for these words."). `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, a `query` over 100 characters or one without a letter or digit; a `sort` outside the list; a `page` outside 1-200 or a `page_size` outside 1-100 on search and 1-60 on category; neither or both of `path` and `url`, a path or link that is not a page on the MSI store; more than 20 `filters` or a filter that is not a numeric id (an unknown numeric id comes back in `unmatched_filters` instead); neither or both of `id` and `url` on product, an `id` that is not a store product id, a `url` that is not a product link on the MSI store.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api).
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
const { data: menu } = await scavio.msi.categories({});
const { data: list } = await scavio.msi.category({ path: "Laptops/Gaming-Series/Stealth-GS-Series", filters: ["158"], sort: "price_asc" });
const { data: res } = await scavio.msi.search({ query: "rtx 5070", sort: "price_desc" });
const { data: product } = await scavio.msi.product({ id: "2134" });
const { data: reviews } = await scavio.msi.reviews({ id: "2134" });
const { data: hints } = await scavio.msi.suggestions({ query: "stealth" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.msi.search(...)`, `client.msi.category(...)`, `client.msi.product(...)`, `client.msi.reviews(...)`, `client.msi.suggestions(...)` and `client.msi.categories()`, with the same parameter names as keyword arguments: `client.msi.category(path="Monitors/Gaming-Monitors", sort="price_asc")`, `client.msi.product(id="2134")`, `client.msi.reviews(id="2134", page=2)`. Allow 60 s.

## MCP

The Scavio MCP server exposes the six endpoints as tools: `search_msi`, `get_msi_category`, `get_msi_product`, `get_msi_reviews`, `get_msi_suggestions` and `get_msi_categories`. The MSI Store is opt-in: add `msi` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,msi"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/msi-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api), [category](https://scavio.dev/docs/msi-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api), [product](https://scavio.dev/docs/msi-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api), [reviews](https://scavio.dev/docs/msi-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api), [suggestions](https://scavio.dev/docs/msi-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api), [categories](https://scavio.dev/docs/msi-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api). Platform page: [scavio.dev/msi-api](https://scavio.dev/msi-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=msi-store-api).
