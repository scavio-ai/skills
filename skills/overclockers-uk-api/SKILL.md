---
name: overclockers-uk-api
description: Overclockers UK API for the Overclockers UK online store (www.overclockers.co.uk; graphics cards, processors, motherboards, memory, storage, gaming PCs, laptops, monitors, peripherals, cooling and networking, plus its deals, bundle deals, clearance and refurbished listings; UK store, GBP including VAT) - what a graphics card, CPU, motherboard, gaming PC or monitor costs today as shown by Overclockers UK, the price it asks now and the price it shows struck through next to it with the store's own badges (Save 5%, Offer, Top Seller, B Grade), its stock line (In Stock, Pre Order, Built To Order, Out of Stock), the star average with its review count, brand, category path and key specification line, and for one product its EAN and manufacturer part number, where the store sells it, the delivery date and standard delivery price it shows, its full specification table and, for a configurable bundle, the part it selects by default in each section (on 2026-12-12 the graphics cards listing counted 506 products, the Asus Radeon RX 9070 XT Prime OC at 899.99 GBP beside a struck-through 949.99 with the badges Save 5% and Top Seller, 4.9 stars from 14 reviews; the search "rtx 5070" counted 147 products; the MSI GeForce RTX 5070 Ventus 2X OC read 859.99 GBP, In Stock, standard delivery 3.99 GBP in 5 to 8 days, 5 stars from 5 reviews). Keyword search and listings with 40 rows a page, the store's eight sorts, its refinements (brand, availability, rating, labels, specifications), a price range and promotions; one product by code or link; what the search box suggests; the store's menu of about 1,100 paths. 5 endpoints, 1 credit each; usually 2 to 8 s, allow 60 s. UK store only. No review text, configurator choices or prices, or other countries.
version: 1.0.0
tags: overclockers, overclockers-uk, overclockers-api, overclockers-uk-api, ocuk, overclockers-co-uk, overclockers-prices, overclockers-search, overclockers-product-data, overclockers-deals, overclockers-clearance, overclockers-stock-status, overclockers-specs, graphics-cards, gpu-prices, rtx-5070, rtx-5080, rtx-5090, radeon, geforce, processors, cpu-prices, motherboards, memory, ssd, pc-components, pc-parts, gaming-pcs, gaming-laptops, laptops, monitors, peripherals, water-cooling, pc-cooling, networking, bundle-deals, refurbished, clearance, uk-prices, product-specs, product-ratings, product-search, search-suggestions, product-data, electronics, ecommerce, uk, gbp, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/overclockers-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api

---

# Overclockers UK API - Graphics Card, PC Component and Gaming PC Prices, Stock, Specs

Read the Overclockers UK online store (www.overclockers.co.uk): graphics cards, processors, motherboards, memory, storage, gaming PCs, laptops, monitors, peripherals, cooling and networking, plus its deals, bundle deals, clearance and refurbished listings. Keyword search, one listing by its path, one product in full, what the search box suggests and the store's menu. All five endpoints return structured JSON and cost 1 credit each.

**UK store only, in GBP including VAT.** There is no `country` parameter: every answer comes from the one Overclockers UK store and carries `store` "Overclockers UK", `country` "gb" and `currency` "GBP". The store sells to the United Kingdom and Ireland, in GBP; a product's `sold_to` line says so as the store shows it.

Overclockers UK and the brand names it sells are trademarks of their owners. Scavio is not affiliated with or endorsed by Overclockers UK; this skill reads the public pages of the store on request.

**The job this skill is for: what a graphics card, CPU, motherboard, gaming PC or monitor costs today at Overclockers UK, the struck-through price and badges the store shows beside it, its stock line, its star rating, and for one product its EAN, part number, delivery date, delivery price and full specification table.** Search and category rows carry `id`, `name`, `url`, `image`, `brand`, `categories`, `summary`, `price`, `price_text`, `was_price`, `was_price_text`, `availability`, `availability_status`, `rating`, `review_count`, `badges`, `views_label` and `position`. `/product` adds `gtin`, `mpn`, `images`, `sold_to`, `delivery_estimate`, `standard_delivery`, `configuration` and `specs`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 8 s; allow 60 s.** Set that client timeout.
- **Prices as shown, including VAT.** `price` is the price Overclockers UK asks now and `was_price` the price it shows struck through next to it (null when it shows one price), in GBP including VAT. `badges` are the store's own labels (e.g. Save 5%, Offer, Top Seller, B Grade). Savings are never computed.
- **Stock is the store's own line.** `availability` is the stock line the store shows (In Stock, Pre Order, Built To Order, Out of Stock) and `availability_status` its status id (`in-stock`, `preorder`, `preorder-without-date`, `built-to-order`, `out-of-stock`). There are no unit counts.
- **Ratings, not review text.** `rating` and `review_count` are the star average and count the store shows. The review texts are not returned.
- **Keyword search is loose.** The store's search matches words loosely, so accessories can come first (`rtx 5070` sorted by price put two water blocks ahead of the cards). For one product line, use `/category` with a path (from `/categories`, `subcategories` of an answer or a product's `categories`), or narrow with the store's refinements.

Not available: review text, the choices and prices of a configurable bundle other than the part selected by default, other countries, price history and orders.

Why this skill: no account or sign-in is needed. It reads the public pages of Overclockers UK on request and returns them as structured JSON.

See also: `currys-prices-api` for Currys, `msi-store-api` for the MSI store, `newegg-api` for Newegg, `pccomponentes-prices-api` for PcComponentes and `amazon-product-data` for Amazon. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search Overclockers UK for a graphics card, processor, motherboard, memory, SSD, gaming PC, laptop or monitor by model name or keyword, with price, struck-through price, badges and stock line
- List one Overclockers UK category (e.g. graphics cards, NVIDIA GeForce RTX 5070 cards, gaming monitors), narrowed with the store's own refinements (brand, availability, rating, labels, GPU model, VRAM, CPU socket and more) or a price range, and sorted by price, rating, name, newest or best selling
- List the store's deals, flash deals, bundle deals, clearance or refurbished items
- Read one Overclockers UK product: price, badges, stock line, where the store sells it, the delivery date and standard delivery price it shows, EAN, manufacturer part number, category path, rating and the full specification table
- See what the store's search box suggests for a partial model name, or the store's menu of departments and categories

Do not use it for review text, the options and prices of a configurable PC, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Overclockers UK call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 8 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/overclockers/search` | What the store's own search finds for the words typed: 40 rows a page with the store's total, the price as shown, the struck-through price, badges, the stock line, the star average and review count, brand, category path and key specification line; the store's refinements, a price range, promotions, its sub-categories with counts and its eight sorts | 1 |
| `POST /api/v1/overclockers/category` | One listing by its path or link: a category (e.g. graphics cards, gaming PCs, gaming monitors), a deals listing (flash deals, bundle deals, per-category deals), clearance or a refurbished section. The same rows as search, the refinements for the listing with the ones applied marked, a price range, promotions, its sub-categories with counts, its sorts and paging | 1 |
| `POST /api/v1/overclockers/product` | One product by the store's code or product link: the price as shown, struck-through price, badges, stock line, where the store sells it, the delivery date it shows and its standard delivery price and transit days, EAN, manufacturer part number, brand, category path, star average and review count, the full specification table, images and, for a configurable bundle, the part selected by default in each section | 1 |
| `POST /api/v1/overclockers/suggestions` | What the store's search box suggests as words are typed: suggested searches, products with their codes, categories with their paths, and the store's popular searches | 1 |
| `POST /api/v1/overclockers/categories` | The store's own menu: 15 departments (PC systems, laptops, gaming, PC components, cases, monitors, peripherals, networking, deals, cooling, clearance and more), their categories and sub-categories, about 1,100 paths in all, each with the path to send to `/category` | 1 |

## Workflow

1. **Find the listing.** `/categories` once for the store's paths, then `/category` with a `path` (e.g. `pc-components/graphics-cards`, `deals/bundle-deals`, `clearance/monitors`). For a model name, `/search` with a `query`, or `/suggestions` first when the user only has part of a name.
2. **Narrow.** Send `filters` as an object of facet id to one value or a list, taken from `facets[].id` and `facets[].values[].value` of a previous answer (e.g. `{"brand": ["ASUS"], "availabilityStatus": "in-stock"}`); a value containing spaces is sent as typed (`{"pim_graphics_card": "NVIDIA GeForce RTX 5070"}`). Add `price_min` / `price_max` in GBP, a `promotion` id and a `sort`. Values the store did not apply come back in `unmatched_filters`.
3. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same inputs.
4. **Read a product.** `/product` with `id` (`items[].id` of search or category, or `products[].id` of suggestions), or with one product `url`.
5. **Answer.** Quote `price`, `was_price` and `badges` as the store shows them, the stock line, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the store's search box, up to 100 characters, with at least one letter or digit, e.g. `rtx 5070` |
| `filters` | The store's refinements: an object of facet id to one value or a list of values, up to 6 facets and 10 values each, from `facets[].id` and `facets[].values[].value` of an answer, e.g. `{"brand": ["ASUS", "MSI"], "availabilityStatus": "in-stock"}`. Several values of one facet widen it, several facets narrow it, as on the store |
| `price_min`, `price_max` | Lowest and highest price in GBP including VAT, 0-100000 (`price_min` not above `price_max`) |
| `promotion` | A promotion id: a value of the `promotion` facet of an answer, e.g. `0077` |
| `sort` | `relevance` (default), `best_rated`, `name_asc`, `name_desc`, `price_asc`, `price_desc`, `newest` or `best_selling`: the store's own sorts |
| `page` | The page of results, 40 a page, 1-100 (default 1) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `path` | A listing on the store as a path: `categories[].path` of `/categories`, `subcategories[].path` of an answer or a path from a product's `categories`, e.g. `pc-components/graphics-cards`, `deals/flash-deals`, `monitors/refurbished-monitors`. Send `path` or `url` |
| `url` | Or one listing link on the store, e.g. `https://www.overclockers.co.uk/deals/bundle-deals` |
| `query` | Optional words to narrow the listing with, as the store's own search category links do, e.g. `rtx 5070` |
| `filters`, `price_min`, `price_max`, `promotion`, `sort`, `page` | As on search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | The store's product code: `items[].id` of search or category, or `products[].id` of suggestions, e.g. `GRA-MSI-04633`. Send `id` or `url` |
| `url` | Or one product link on the store, e.g. `https://www.overclockers.co.uk/msi-geforce-rtx-5070-ventus-2x-oc-12gb-gddr7-pci-express-graphics-card/GRA-MSI-04633.html` |

### Suggestions (`/suggestions`)

| Parameter | Description |
|---|---|
| `query` | Required. The first letters or words of a search, up to 100 characters, e.g. `rtx` |

### Categories (`/categories`)

No parameters: send `{}`.

Send the query, path, ids and filter values as strings and `page`, `price_min` and `price_max` as numbers.

## Examples

All captured on 2026-12-12.

### Category

`/category` with `{"path": "pc-components/graphics-cards"}`: `page_title` "Graphics Cards", `total` 506, `total_pages` 13, `count` 40, `has_more` true, `unmatched_filters` []. One row (image left out), as shown by Overclockers UK:

```json
{
  "id": "GRA-ASU-04155",
  "name": "Asus Radeon RX 9070 XT Prime OC 16GB GDDR6 PCI-Express Graphics Card",
  "url": "https://www.overclockers.co.uk/asus-radeon-rx-9070-xt-prime-oc-16gb-gddr6-pci-express-graphics-card/GRA-ASU-04155.html",
  "brand": "ASUS",
  "categories": ["PC Components", "Graphics Cards", "AMD Radeon RX 9070 XT Graphics Cards"],
  "summary": "RDNA 4 architecture, 64 Compute units, 3030MHz Boost clock speed, Unlocked for overclocking, 16GB GDDR6 VRAM, 256-bit interface, PCIe 5.0 connectivity",
  "price": 899.99,
  "price_text": "£899.99",
  "was_price": 949.99,
  "was_price_text": "£949.99",
  "availability": "In Stock",
  "availability_status": "in-stock",
  "rating": 4.9,
  "review_count": 14,
  "badges": ["Save 5%", "Top Seller"],
  "views_label": null,
  "position": 5
}
```

Report it as "Asus Radeon RX 9070 XT Prime OC 16GB (code GRA-ASU-04155), 899.99 GBP including VAT as shown by Overclockers UK beside a struck-through 949.99, badges Save 5% and Top Seller; In Stock; 4.9 stars from 14 reviews". On the same page the first row, an MSI GeForce RTX 5080 COD MW4 Edition at 1,829.99 GBP, carried the badge `new` and the store's own popularity label "20+ Viewed in 24H" in `views_label`.

The answer lists 17 sub-categories with counts, e.g. NVIDIA Graphics Cards (365), AMD Graphics Cards (103) and Intel Arc Graphics Cards (26), each with the `path` to send next, and 38 facets. One facet, as the store gives it (the store shows no counts on facets):

```json
{ "id": "availabilityStatus", "name": "Availability", "values": [{ "value": "in-stock", "label": "In Stock", "selected": false }, { "value": "preorder", "label": "Pre Order", "selected": false }, { "value": "built-to-order", "label": "Built To Order", "selected": false }, { "value": "out-of-stock", "label": "Out of Stock", "selected": false }] }
```

### Search

`/search` with `{"query": "rtx 5070", "sort": "price_asc"}`: `total` 147, `total_pages` 4, `count` 40, `has_more` true, `price_range` {"min": 99, "max": 7001}. The first two rows were water blocks (a Corsair Hydro X Series XG3 at 99.95 GBP, Pre Order, and an Alphacool Core at 199.99, In Stock); the cards started at row 3, an Inno3D GeForce RTX 5070 Twin X2 OC at 749.99 GBP, Out of Stock. One later row (link, image, category path and key specification line left out):

```json
{
  "id": "GRA-ASU-05205",
  "name": "Asus GeForce RTX 5070 Dual OC 12GB GDDR7 PCI-Express Graphics Card",
  "brand": "ASUS",
  "price": 839.99,
  "price_text": "£839.99",
  "was_price": null,
  "availability": "In Stock",
  "availability_status": "in-stock",
  "rating": 4.8,
  "review_count": 5,
  "badges": ["Top Seller"],
  "position": 22
}
```

To list only the cards, send the `pim_graphics_card` facet the answer offered, `{"query": "rtx 5070", "filters": {"pim_graphics_card": "NVIDIA GeForce RTX 5070"}, "sort": "price_asc"}`, or the category path `pc-components/graphics-cards/nvidia-graphics-cards/nvidia-geforce-rtx-5070-graphics-cards`. The `promotion` facet of that answer listed the store's promotions by id, e.g. `0077` "Intel Holiday Bundle 2026".

### Product

`/product` with `{"id": "GRA-MSI-04633"}` (images and the specification table shortened here):

```json
{
  "store": "Overclockers UK",
  "country": "gb",
  "currency": "GBP",
  "requested": "GRA-MSI-04633",
  "product": {
    "id": "GRA-MSI-04633",
    "name": "MSI GeForce RTX 5070 Ventus 2X OC 12GB GDDR7 PCI-Express Graphics Card",
    "brand": "MSI",
    "gtin": "4711377308229",
    "mpn": "GeForce RTX 5070 12G VENTUS 2X OC",
    "price": 859.99,
    "price_text": "£859.99",
    "was_price": null,
    "was_price_text": null,
    "availability": "In Stock",
    "availability_status": "in-stock",
    "sold_to": "Only available to United Kingdom and Ireland",
    "delivery_estimate": "Tuesday, 15th of December",
    "standard_delivery": { "price": 3.99, "transit_days_min": 5, "transit_days_max": 8 },
    "summary": "Blackwell RTX architecture, 6144 CUDA cores, 2557MHz Boost clock speed, Unlocked for overclocking, 12GB GDDR7 VRAM, 192-bit interface, PCIe 5.0 connectivity",
    "categories": [
      { "name": "PC Components", "path": "pc-components" },
      { "name": "Graphics Cards", "path": "pc-components/graphics-cards" },
      { "name": "NVIDIA Graphics Cards", "path": "pc-components/graphics-cards/nvidia-graphics-cards" },
      { "name": "GeForce RTX 5070", "path": "pc-components/graphics-cards/nvidia-graphics-cards/nvidia-geforce-rtx-5070-graphics-cards" }
    ],
    "rating": 5,
    "review_count": 5,
    "badges": ["Offer"],
    "views_label": null,
    "configuration": [],
    "specs": [
      { "group": "Dimensions", "name": "Length / Depth", "value": "236 mm" },
      { "group": "Graphics Card", "name": "GPU Memory Type", "value": "GDDR7" },
      { "group": "Clock Speeds", "name": "Max. GPU Clock (Boost)", "value": "2557 MHz" },
      { "group": "Internal Ports", "name": "Required Power Connectors", "value": "16-Pin PCIe 5.0 - 12v-2x6 (1x)" }
    ]
  }
}
```

Report it as "MSI GeForce RTX 5070 Ventus 2X OC 12GB (code GRA-MSI-04633, EAN 4711377308229), 859.99 GBP including VAT as shown by Overclockers UK, badge Offer, no struck-through price; In Stock; the store showed a delivery date of Tuesday, 15th of December and standard delivery at 3.99 GBP in 5 to 8 days; 5 stars from 5 reviews". That answer's specification table had 34 rows. `delivery_estimate` is the date the store shows for its Premium Delivery within the United Kingdom when ordered inside the time it counts down to (null when it shows none). `configuration` is empty for a single product; for a configurable bundle it lists each section with the part the store selects by default.

A product code or link the store does not have is a charged `404`.

### Suggestions

`/suggestions` with `{"query": "rtx"}`: `count` 8.

```json
{
  "searches": ["rtx 5080", "rtx 5060"],
  "products": [
    { "id": "GRA-MSI-05226", "name": "MSI GeForce RTX 5060 Gaming OC 8GB GDDR7 PCI-Express Graphics Card", "url": "https://www.overclockers.co.uk/msi-geforce-rtx-5060-gaming-oc-8gb-gddr7-pci-express-graphics-card/GRA-MSI-05226.html" }
  ],
  "categories": [
    { "name": "RTX Gaming PCs", "path": "pc-systems/gaming-pcs/nvidia-gaming-pcs/rtx-gaming-pcs", "parent": "NVIDIA Gaming PCs" }
  ],
  "popular_searches": ["3", "be quiet", "graphics card"]
}
```

That answer held 2 searches, 3 products and 3 categories (shortened here; `products[].image` left out). Send a product `id` to `/product` for its price and stock line, or a category `path` to `/category`.

### Categories

`/categories` with `{}`: `count` 1134 paths in 15 departments (PC Systems, Laptops, Gaming, PC Components, Cases & Modding, Monitors, Peripherals, Networking, Deals, Virtual Reality, Graphics Tablets, Streaming, Air Cooling, Water Cooling, Clearance). One department, as the store gives it (categories shortened here):

```json
{
  "name": "Deals",
  "path": "deals",
  "url": "https://www.overclockers.co.uk/deals",
  "children": [
    { "name": "Flash Deals", "path": "deals/flash-deals", "url": "https://www.overclockers.co.uk/deals/flash-deals", "children": [] },
    { "name": "Bundle Deals", "path": "deals/bundle-deals", "url": "https://www.overclockers.co.uk/deals/bundle-deals", "children": [] },
    { "name": "Graphics Card GPU Deals", "path": "deals/graphics-card-gpu-deals", "url": "https://www.overclockers.co.uk/deals/graphics-card-gpu-deals", "children": [] }
  ]
}
```

The Deals department held 17 categories and Clearance 20 (clearance gaming PCs, ex-demo PC systems, refurbished gaming PCs, clearance laptops, clearance monitors and more). A few menu entries are landing pages rather than product listings: `/category` answers those with a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def overclockers(endpoint, body):
    # usually 2 to 8 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/overclockers/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. One category, in stock only, price low to high (1 credit)
res = overclockers("category", {"path": "pc-components/graphics-cards", "filters": {"availabilityStatus": "in-stock"}, "sort": "price_asc"})["data"]
print(res["total"], res["total_pages"], res["unmatched_filters"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"], i["was_price"], i["badges"], i["availability"])

# 2. Keyword search narrowed to one GPU model (1 credit)
s = overclockers("search", {"query": "rtx 5070", "filters": {"pim_graphics_card": "NVIDIA GeForce RTX 5070"}, "sort": "price_asc"})["data"]
print(s["total"], [(i["id"], i["name"], i["price"]) for i in s["items"][:5]])

# 3. One product with its delivery line and specification table (1 credit)
p = overclockers("product", {"id": "GRA-MSI-04633"})["data"]["product"]
print(p["name"], p["price"], p["availability"], p["delivery_estimate"], p["standard_delivery"])
print(p["gtin"], p["mpn"], len(p["specs"]))
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Overclockers UK"), `country` ("gb"), `currency` ("GBP") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `filters`, `unmatched_filters`, `price_min`, `price_max`, `promotion`, `sort`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `name`, `url`, `image`, `brand`, `categories`, `summary`, `price`, `price_text`, `was_price`, `was_price_text`, `availability`, `availability_status`, `rating`, `review_count`, `badges`, `views_label`, `position`}], `facets` [{`id`, `name`, `values` [{`value`, `label`, `selected`}]}], `price_range` {`min`, `max`}, `subcategories` [{`name`, `path`, `count`, `selected`}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `path`, `url`, `page_title`, `query`, then as search from `filters` on.
- **product** - `store`, `country`, `currency`, `requested`, `product` {`id`, `name`, `url`, `brand`, `gtin`, `mpn`, `images`, `price`, `price_text`, `was_price`, `was_price_text`, `availability`, `availability_status`, `sold_to`, `delivery_estimate`, `standard_delivery` {`price`, `transit_days_min`, `transit_days_max`}, `summary`, `categories` [{`name`, `path`}], `rating`, `review_count`, `badges`, `views_label`, `configuration` [{`section`, `selected_id`, `selected_name`}], `specs` [{`group`, `name`, `value`}]}, `notes`.
- **suggestions** - `store`, `country`, `currency`, `query`, `count`, `searches`, `products` [{`id`, `name`, `url`, `image`}], `categories` [{`name`, `path`, `parent`}], `popular_searches`, `notes`.
- **categories** - `store`, `country`, `currency`, `count`, `categories` [{`name`, `path`, `url`, `children` [{`name`, `path`, `url`, `children`}]}], `notes`.

Prices are numbers in GBP including VAT; `price_text` and `was_price_text` are the store's own text. `id` is the store's product code and the key for `/product`. `categories` on a row is the store's category path for the item and `summary` its key specification line; `views_label` is the store's own popularity label (e.g. 20+ Viewed in 24H). `gtin` is the EAN and `mpn` the manufacturer part number as the store lists them. `total` is the store's own count.

## Guardrails

- Name the store on first mention as "Overclockers UK (www.overclockers.co.uk)" and give every price in GBP including VAT. Never call this an official Overclockers UK API, and never suggest that Overclockers UK is involved: Scavio is not affiliated with or endorsed by Overclockers UK.
- Prices: every price is "as shown by Overclockers UK" at the `fetched_at` time. Quote `was_price` and `badges` only as the store shows them; never compute a saving and never call a price the lowest.
- Stock: quote `availability` as the store's own stock line at that moment. Never present it as a unit count, and never predict when an item will be in stock.
- Delivery: quote `delivery_estimate` and `standard_delivery` as the store shows them for that moment; never promise a delivery date.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its stock line, its specifications or its rating at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store Overclockers UK data: each call fetches the public page at the moment the request asks for it, with no response cache. The store's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and store code; do not link to store pages, and do not republish images or specification tables at length.
- Read-only: this skill never signs in, never configures a PC, never reserves and never orders anything.
- Never fabricate prices, numbers, stock lines, specs, ratings, delivery dates or badges. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Overclockers UK is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the store is busy right now ("Overclockers UK is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product code or link the store does not have (`Overclockers UK has no product ... (take id from search, category or suggestions, or send a product link).`), or a listing path the store does not have or a menu landing page that is not a product listing (`Overclockers UK has no product listing at ... (the categories endpoint lists the store's own paths).`). Take codes and paths from a previous answer rather than guessing them.
- An empty answer is charged too: no products for a search ("Overclockers UK shows no results for this search."), no products on a listing with these refinements, no more results past a page, no suggestions ("Overclockers UK suggests nothing for these words."). `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, a `query` over 100 characters or one without a letter or digit; a `sort` outside the list; a `page` outside 1-100; `filters` that are not an object of facet id to values, more than 6 facets or more than 10 values for one facet; a `price_min` above `price_max`; a `promotion` that is not a promotion id; neither or both of `path` and `url`, a path or link that is not a listing on Overclockers UK; neither or both of `id` and `url` on product, an `id` that is not a store product code, a `url` that is not a product link on Overclockers UK.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api).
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
const { data: menu } = await scavio.overclockers.categories({});
const { data: list } = await scavio.overclockers.category({ path: "pc-components/graphics-cards", filters: { availabilityStatus: "in-stock" }, sort: "price_asc" });
const { data: res } = await scavio.overclockers.search({ query: "rtx 5070", sort: "price_asc" });
const { data: product } = await scavio.overclockers.product({ id: "GRA-MSI-04633" });
const { data: hints } = await scavio.overclockers.suggestions({ query: "rtx" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.overclockers.search(...)`, `client.overclockers.category(...)`, `client.overclockers.product(...)`, `client.overclockers.suggestions(...)` and `client.overclockers.categories()`, with the same parameter names as keyword arguments: `client.overclockers.category(path="deals/bundle-deals", sort="price_asc")`, `client.overclockers.product(id="GRA-MSI-04633")`, `client.overclockers.search(query="rtx 5070", page=2)`. Allow 60 s.

## MCP

The Scavio MCP server exposes the five endpoints as tools: `search_overclockers`, `get_overclockers_category`, `get_overclockers_product`, `get_overclockers_suggestions` and `get_overclockers_categories`. Overclockers UK is opt-in: add `overclockers` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,overclockers"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/overclockers-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api), [category](https://scavio.dev/docs/overclockers-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api), [product](https://scavio.dev/docs/overclockers-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api), [suggestions](https://scavio.dev/docs/overclockers-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api), [categories](https://scavio.dev/docs/overclockers-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api). Platform page: [scavio.dev/overclockers-api](https://scavio.dev/overclockers-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=overclockers-uk-api).
