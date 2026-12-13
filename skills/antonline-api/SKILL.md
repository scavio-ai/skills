---
name: antonline-api
description: ANTOnline API for ANTOnline (www.antonline.com), a US online electronics store (graphics cards, laptops and desktops, monitors, consoles, networking, audio and more), in USD - what a product costs on ANTOnline today as the store shows it, the price next to the struck MSRP and the "Save" amount exactly as the store prints them, availability, bullet points and badges for every product on a search page, and for one product the MPN, GTIN and UPC to match it to the same item elsewhere, its condition, stock and shipping labels, the date the page gives its price, the spec table by group, images and category path (on 2026-12-13 the search rtx 5070 counted 22 products over 2 pages of 20 with 53 filters; the HyperX OMEN 15.3-inch gaming laptop with a GeForce RTX 5070 read 1449.99 USD next to a struck MSRP of 2389 USD and a printed Save amount of 939.01 USD; its product page gave MPN CS3N8UA#ABA, GTIN 199764375414, In Stock, Free Ground Shipping and 121 spec rows in 17 groups). Search by keywords, a category path or a listing link, 20, 40, 60 or 80 products a page, in the store's own order or by price, narrowed by brand and the store's own filters, with the store's total and page count; one product by link, or by inventory id with its brand. 2 endpoints, 1 credit each; search usually 3 to 35 s, allow 180 s; product usually 3 to 10 s, allow 60 s. No ratings or reviews, search suggestions, bundles, shipping estimates, other countries or ordering.
version: 1.0.0
tags: antonline, antonline-api, antonline-com, ant-online, antonline-prices, antonline-search, antonline-product, antonline-product-data, antonline-msrp, antonline-specs, antonline-graphics-cards, antonline-gpu-prices, antonline-laptops, antonline-gaming-laptops, antonline-desktops, antonline-monitors, antonline-networking, antonline-consoles, antonline-electronics, graphics-cards, gpu-prices, laptops, gaming-laptops, desktops, monitors, networking, consoles, electronics, electronics-prices, msrp, gtin, mpn, upc, product-matching, spec-comparison, specs, product-data, product-search, us, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/antonline-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=antonline-api

---

# ANTOnline API (antonline.com) - Graphics Card, Laptop and Electronics Prices, MSRP, GTIN, Specs

Read ANTOnline, a US online electronics store: graphics cards, laptops and desktops, monitors, consoles, networking, audio and more. Search by keywords, a category path or a listing link with the store's own filters, sorts and total, and one product in full with its MPN, GTIN, UPC and spec table. Both endpoints return structured JSON and cost 1 credit each.

**One store, the United States only.** Every answer is ANTOnline at www.antonline.com with prices in USD. `country` accepts `us` only and can be left out; there is no language parameter.

ANTOnline is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by ANTOnline; Scavio fetches the public page on request.

**The job this skill is for: catalog and price research on ANTOnline - what a graphics card, laptop, desktop, monitor or other electronics item costs on ANTOnline today, the price next to the struck MSRP and the "Save" amount exactly as the store lists them, and for one product the MPN, GTIN and UPC to match it to the same item at other stores, plus the spec table by group for comparing models side by side.** Search rows carry `product_id`, `name`, `brand`, `url`, `image`, `price`, `msrp`, `save_amount`, `available`, `availability_label`, `highlights` and `badges`. `/product` adds `full_name`, `mpn`, `gtin`, `upc`, `condition`, `availability`, `stock_label`, `shipping_label`, `price_valid_until`, `max_order_quantity`, `purchase_limit`, `specs`, `images` and `breadcrumb`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, both endpoints.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category, link or product, or a page past the last) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Search usually 3 to 35 s, allow 180 s; product usually 3 to 10 s, allow 60 s.** Set a client timeout of 180 s on `/search` and 60 s on `/product`, or slower calls will be cut off before they answer. The first page in the store's own order at 20 a page is the quickest search; another page, sort or page size takes longer.
- **Prices as shown on ANTOnline, before tax and shipping.** `price` is the price shown, `msrp` the struck MSRP and `save_amount` the "Save" amount, each only where the store prints it (else null). Savings are never computed: `save_amount` is the store's own figure.
- **Some items have no price.** An item the store shows as not available (`available` false, with the store's own line in `availability_label`, such as Not Available) has every price field null.
- **The store decides what kind of page a search lands on.** `page_type` says what came back: `results` (the store's total, pages and filters), `landing_page` (one of the store's own curated pages, with its products but no total, sort or further pages), `product` (the search opened one product page; `items` holds it) or `no_results`. `name`, `url` and `redirected` say where the listing landed, so you always know what was answered.
- **20, 40, 60 or 80 products a page.** `page` runs 1 to 100. `total` is the store's own count for the listing with the brand and filters applied, with `pages` and `has_next_page` from it. A page past the last is a charged `404`.

Not available: search suggestions, ratings and reviews (ANTOnline shows none), bundles, shipping estimates, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `newegg-api` for Newegg, `micro-center-api` for Micro Center, `best-buy-product-data` for Best Buy, `canada-computers-api` for Canada Computers and `amazon-product-data` for Amazon - match the same item across them by its MPN or GTIN.

## When to trigger

Use this skill when the user asks to:
- Search ANTOnline by keywords (a graphics card model, a laptop line, a monitor size) or browse a category path, with each product's price as shown, struck MSRP, printed "Save" amount, availability, bullet points and badges
- Sort ANTOnline results by price, narrow them by brand and the store's own filters (product type, processor, operating system, screen, memory, graphics and more) and see each filter's values and counts
- Read one ANTOnline product by its link, or its inventory id with its brand: price, MSRP and "Save" amount as listed, condition, stock and shipping labels, the date the page gives its price, badges and bullet points
- Get an ANTOnline product's MPN, GTIN and UPC to match it to the same item at another store, or its spec table by group to compare models side by side

Do not use it for ratings or reviews, search suggestions, bundles, shipping estimates, ANTOnline in other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=antonline-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=antonline-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every ANTOnline call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Search: usually 3 to 35 s; allow 180 s. Product: usually 3 to 10 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/antonline/search` | One page of ANTOnline products for keywords (e.g. `rtx 5070`, `laptop`), a category path (e.g. `Computers/Computer_Displays/Monitors`) or a listing link, in the store's own order or by price, 20 to 80 a page, narrowed by brand and the store's own filters: each product's id, name, brand, link, image, price as shown, struck MSRP, printed "Save" amount, availability, bullet points and badges, with the store's total, page count, every filter with its values, counts and links, subcategories, breadcrumb and the kind of page the store answered | 1 |
| `POST /api/v1/antonline/product` | One product by its link, or its inventory id with its brand: name and full name, brand, MPN, GTIN, UPC, condition, availability, price as shown, struck MSRP, printed "Save" amount, the date the page gives its price, stock and shipping labels, the most one order can hold and the store's limit line, badges, bullet points, spec table by group, images and category path | 1 |

## Workflow

1. **Search.** `/search` with one of `query` (keywords as typed in the store's search box, up to 8 words), `category` (a path as the store's links name it, e.g. `Computers/Computer_Displays/Monitors`, `Computers/Computer_Systems/Notebooks`, `Electronics/Gaming_Devices`, `Audio_Electronics/Headphones+Earphones`) or `url` (an ANTOnline listing link, as `facets[].values[].url`, `subcategories[].url` or `breadcrumb[].url` give it).
2. **Check what came back.** Read `page_type`. On `results`, `total`, `pages` and the filters apply. On `landing_page`, the store sent the keywords on to one of its own curated pages: its products are in `items`, with no total, sort or further pages; for a full list send more keywords, a category path or a link from its `breadcrumb`. On `product`, send `items[0].url` to `/product`. On `no_results`, try other keywords.
3. **Sort and narrow.** `sort` `price_asc` or `price_desc` (default `relevance`, the store's own order); `per_page` 20, 40, 60 or 80; `brand` with a value of the Brand filter (e.g. `Lenovo`); `filters` with values as `facets[].values[].value` gives them for every other filter (e.g. `Product Type=Notebook`, `Operating System=Windows 11 Pro`, or a category value such as `Computer Systems`). Several filters narrow the list together. Or send a value's `url` as `url`.
4. **Page.** `page` for further pages while `has_next_page` is true.
5. **Read a product.** `/product` with `url` set to an item's `url`, or `product_id` set to its `product_id` together with `brand` set to its `brand`, for the MPN, GTIN, UPC, condition, labels and the spec table.
6. **Answer.** Quote the price, the struck MSRP and the "Save" amount as listed on ANTOnline, in USD and before tax and shipping; give `availability_label`, `stock_label` and `shipping_label` as the store writes them; add the `fetched_at` time. To compare with another store, match by `mpn` or `gtin`, not by name.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Keywords as typed in the store's search box, e.g. `rtx 5070`, `nintendo switch 2` or `laptop`; up to 8 words. Send one of `query`, `category` or `url` |
| `category` | A category path as the store's links name it, e.g. `Computers/Computer_Displays/Monitors`, `Computers/Computer_Systems/Notebooks`, `Electronics/Gaming_Devices` or `Audio_Electronics/Headphones+Earphones`. A path, never a link (send a link as `url`) |
| `url` | An ANTOnline listing link as `facets[].values[].url`, `subcategories[].url` or `breadcrumb[].url` gives it, e.g. `https://www.antonline.com/rtx/5070/Product_Type=Notebook`, without `?parameters` (use `page`, `sort` and `per_page`). A product link is refused here with a pointer to `/product` |
| `brand` | A brand as the Brand filter's `facets[].values[].value` gives it, e.g. `Lenovo`, `Asus` or `HP` |
| `filters` | Filter values as `facets[].values[].value` gives them for every filter except Brand, e.g. `Product Type=Notebook`, `Operating System=Windows 11 Pro` or a category value such as `Computer Systems`, as a list or one comma-separated string; up to 6. Several filters narrow the list together |
| `page` | Page number, 1 (default) to 100 |
| `per_page` | Products a page: 20 (default), 40, 60 or 80 |
| `sort` | `relevance` (default, the store's own order), `price_asc` or `price_desc` |
| `country` | `us` only (the default); can be left out |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | An ANTOnline product link as `items[].url` gives it, e.g. `https://www.antonline.com/HP/Computers/Computer_Systems/Notebooks/1578372`. Send `url`, or `product_id` with `brand` |
| `product_id` | The store's inventory id as `items[].product_id` gives it, e.g. `1578372`. Needs `brand` |
| `brand` | The brand the store files the product under, as `items[].brand` gives it (e.g. `HP` for the HyperX OMEN above, `Lenovo`, `Asus`). Required with `product_id` |
| `country` | `us` only (the default); can be left out |

Send paths, links and filter values as strings; `page`, `per_page` and `product_id` can also be numbers.

## Examples

Both captured on 2026-12-13 on ANTOnline (USD). Some rows and some fields are left out.

### Search

`/search` with `{"query": "rtx 5070"}`: `page_type` "results", `url` "https://www.antonline.com/rtx/5070", `redirected` false, `page` 1, `pages` 2, `per_page` 20, `total` 22, `count` 20, `has_next_page` true, `sort` "relevance", and 53 filters in `facets` (Brand with HP, Dell, Lenovo, Asus, CLX and MSI; Categories; Product Type; Processor Type; Operating System; Graphics Controller Model and more). Two rows, as listed on ANTOnline:

```json
[
  {
    "product_id": "1578372",
    "name": "HyperX OMEN 15.3\" 2.5K WQXGA 180Hz Gaming Laptop AMD Ryzen 9 8940HX 16GB RAM 1TB SSD NVIDIA GeForce RTX 5070 Shadow Black",
    "brand": "HP",
    "url": "https://www.antonline.com/HP/Computers/Computer_Systems/Notebooks/1578372",
    "image": "https://images.antonline.com/gallery/500/HXOM15GB0090WM0.jpg",
    "price": 1449.99,
    "msrp": 2389,
    "save_amount": 939.01,
    "available": true,
    "availability_label": null,
    "highlights": ["AMD Ryzen 9 8940HX Dodecahexa-core Processor", "NVIDIA GeForce RTX 5070 8GB GDDR7 Graphics", "15.3\" 2.5K WQXGA 180Hz IPS Display", "16GB DDR5 RAM", "1TB PCIe NVMe SSD"],
    "badges": []
  },
  {
    "product_id": "1536955",
    "name": "Lenovo ThinkPad T1g Gen 8 21TD000UUS 16\" Notebook",
    "brand": "Lenovo",
    "url": "https://www.antonline.com/Lenovo/Miscellaneous/1536955",
    "image": "https://images.antonline.com/images/500/1087191120.jpg",
    "price": 4575.15,
    "msrp": null,
    "save_amount": null,
    "available": true,
    "availability_label": null,
    "highlights": ["WQUXGA", "Intel Core Ultra 9 2nd Gen 285H", "32 GB", "1 TB SSD", "Windows 11 Pro"],
    "badges": []
  }
]
```

One filter, as `facets` gives it (send a `value` in `filters`, or its `url` as `url`):

```json
{
  "name": "Product Type",
  "param": "filters",
  "values": [
    {"name": "Notebook", "value": "Product Type=Notebook", "count": 3, "url": "https://www.antonline.com/rtx/5070/Product_Type=Notebook"},
    {"name": "Gaming Desktop Computer", "value": "Product Type=Gaming Desktop Computer", "count": 2, "url": "https://www.antonline.com/rtx/5070/Product_Type=Gaming_Desktop_Computer"},
    {"name": "Gaming Notebook", "value": "Product Type=Gaming Notebook", "count": 1, "url": "https://www.antonline.com/rtx/5070/Product_Type=Gaming_Notebook"}
  ]
}
```

Report it as "ANTOnline lists 22 products for rtx 5070 by the store's own count (2 pages of 20 in its own order). The HyperX OMEN 15.3-inch gaming laptop with a GeForce RTX 5070 shows 1449.99 USD next to a struck MSRP of 2389 USD and a printed Save amount of 939.01 USD; the Lenovo ThinkPad T1g Gen 8 shows 4575.15 USD with no MSRP printed. Prices as listed on ANTOnline before tax and shipping". On the same page 9 of the 20 rows carried an MSRP and a Save amount; the Lenovo Legion 5i showed 1779.99 USD next to an MSRP of 2699.99 USD.

### Product

`/product` with `{"url": "https://www.antonline.com/HP/Computers/Computer_Systems/Notebooks/1578372"}` (the same as `{"product_id": 1578372, "brand": "HP"}`; specs, highlights and images shortened; 121 spec rows in 17 groups on the captured page):

```json
{
  "store": "ANTOnline",
  "country": "us",
  "currency": "USD",
  "site": "www.antonline.com",
  "product_id": "1578372",
  "name": "HyperX OMEN 15.3\" 2.5K WQXGA 180Hz Gaming Laptop AMD Ryzen 9 8940HX 16GB RAM 1TB SSD NVIDIA GeForce RTX 5070 Shadow Black",
  "brand": "HP",
  "mpn": "CS3N8UA#ABA",
  "gtin": "199764375414",
  "upc": "199764375414",
  "url": "https://www.antonline.com/HP/Computers/Computer_Systems/Notebooks/1578372",
  "condition": "New",
  "availability": "InStock",
  "available": true,
  "availability_label": null,
  "stock_label": "In Stock",
  "shipping_label": "Free Ground Shipping",
  "price": 1449.99,
  "msrp": 2389,
  "save_amount": 939.01,
  "price_valid_until": "2026-12-13T20:27:00-05:00",
  "max_order_quantity": 947,
  "purchase_limit": null,
  "badges": ["Quick Ship Item: Use FedEx 2-day shipping for Christmas delivery"],
  "highlights": ["AMD Ryzen 9 8940HX Dodecahexa-core Processor", "NVIDIA GeForce RTX 5070 8GB GDDR7 Graphics"],
  "specs": [
    {"group": "Product Information", "name": "Manufacturer Part Number", "value": "CS3N8UA#ABA"},
    {"group": "Processor", "name": "Processor Model", "value": "8940HX"},
    {"group": "Memory", "name": "Standard Memory", "value": "16 GB"},
    {"group": "Display & Graphics", "name": "Screen Resolution", "value": "2560 x 1600"},
    {"group": "Display & Graphics", "name": "Standard Refresh Rate", "value": "180 Hz"},
    {"group": "Display & Graphics", "name": "Graphics Controller Model", "value": "GeForce RTX 5070"},
    {"group": "Display & Graphics", "name": "Graphics Memory Capacity", "value": "8 GB"}
  ],
  "images": ["https://images.antonline.com/gallery/500/HXOM15GB0090WM0.jpg", "https://images.antonline.com/gallery/500/HXOM154.jpg"],
  "breadcrumb": [
    {"name": "HP", "url": "https://www.antonline.com/HP"},
    {"name": "Computers", "url": "https://www.antonline.com/HP/Computers"},
    {"name": "Computer Systems", "url": "https://www.antonline.com/HP/Computers/Computer_Systems"},
    {"name": "Notebooks", "url": "https://www.antonline.com/HP/Computers/Computer_Systems/Notebooks"}
  ]
}
```

Report it as "The HyperX OMEN 15.3-inch gaming laptop (ANTOnline item 1578372, MPN CS3N8UA#ABA, GTIN 199764375414) on ANTOnline: 1449.99 USD next to a struck MSRP of 2389 USD and a printed Save amount of 939.01 USD, as listed before tax and shipping; New, In Stock, Free Ground Shipping as the page shows it; Ryzen 9 8940HX, 16 GB DDR5, GeForce RTX 5070 with 8 GB GDDR7, 2560 x 1600 at 180 Hz per the store's spec table". To find the same laptop at another store, search there by the MPN or the GTIN.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}
TIMEOUTS = {"search": 180, "product": 60}  # allow 180 s on search, 60 s on product

def antonline(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/antonline/{endpoint}", headers=HEADERS, json=body, timeout=TIMEOUTS[endpoint])
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Keywords in the store's own order (1 credit; usually 3 to 35 s, allow 180 s)
s = antonline("search", {"query": "rtx 5070"})["data"]
print(s["page_type"], s["total"], s["pages"], s["has_next_page"])
for f in s["facets"][:4]:
    print(f["name"], [(v["value"], v["count"]) for v in f["values"]][:3])
for i in s["items"][:5]:
    print(i["product_id"], i["brand"], i["price"], i["msrp"], i["save_amount"], i["available"])

# 2. Notebooks only, by price low to high, 40 a page (1 credit)
n = antonline("search", {
    "query": "rtx 5070",
    "filters": ["Product Type=Notebook"],
    "sort": "price_asc",
    "per_page": 40,
})["data"]
print(n["total"], [(i["name"], i["price"]) for i in n["items"][:5]])

# 3. One product: MPN, GTIN, labels, specs (1 credit; usually 3 to 10 s, allow 60 s)
first = s["items"][0]
p = antonline("product", {"product_id": first["product_id"], "brand": first["brand"]})["data"]
print(p["name"], p["mpn"], p["gtin"], p["price"], p["msrp"], p["stock_label"])
print(len(p["specs"]), sorted({x["group"] for x in p["specs"]}))
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("ANTOnline"), `country` ("us"), `currency` ("USD"), `site` ("www.antonline.com") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `site`, `query`, `category`, `brand`, `filters`, `page_type`, `name`, `url`, `redirected`, `page`, `pages`, `per_page`, `sort`, `total`, `count`, `has_next_page`, `items` [{`product_id`, `name`, `brand`, `url`, `image`, `price`, `msrp`, `save_amount`, `available`, `availability_label`, `highlights`, `badges`}], `facets` [{`name`, `param`, `values` [{`name`, `value`, `count`, `url`}]}], `subcategories` [{`name`, `url`}], `breadcrumb` [{`name`, `url`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `product_id`, `name`, `full_name`, `brand`, `mpn`, `gtin`, `upc`, `url`, `condition`, `availability`, `available`, `availability_label`, `stock_label`, `shipping_label`, `price`, `msrp`, `save_amount`, `price_valid_until`, `max_order_quantity`, `purchase_limit`, `badges`, `highlights`, `specs` [{`group`, `name`, `value`}], `images`, `breadcrumb` [{`name`, `url`}], `notes`.

Prices are numbers in USD, before tax and shipping. `msrp` and `save_amount` are null unless the store prints them; `save_amount` is the store's own figure, never a computed one. An item the store shows as not available has `price`, `msrp` and `save_amount` null, with the store's line in `availability_label`. On `landing_page`, `total`, `pages`, `per_page` and `sort` are null; on a keyword search that opens a product page, `items` holds that one product. `facets[].param` says where a value goes: `brand` for the Brand filter, `filters` for every other; `count` is null where the store prints none. `brand` is the brand the store files a product under (HP for the HyperX OMEN). `availability` and `condition` are the page's own product data; `stock_label` and `shipping_label` are the labels shown. `price_valid_until` is the date the page gives its price. `max_order_quantity` is the most the page lets one order hold and `purchase_limit` the store's limit line as shown (null where it shows none). `highlights` are the bullet points shown with the product and can include the store's own offer lines; `specs` is the store's spec table by group. Ratings and reviews are not shown on ANTOnline product pages and are not returned.

## Guardrails

- Name the store "ANTOnline" and give every price in USD, before tax and shipping. Never call this an official ANTOnline API, and never suggest that ANTOnline is involved: Scavio is not affiliated with, endorsed by or sponsored by ANTOnline.
- Prices: quote `price`, the struck `msrp` and the `save_amount` "as listed on ANTOnline" at the `fetched_at` time. Never compute a saving, a percentage or a total yourself, and never present the MSRP as a price the item is sold at.
- Matching: match an ANTOnline product to the same item at another store by `mpn` or `gtin`, and say which one you matched on. A similar name is not the same item.
- Availability: quote `available`, `availability_label`, `stock_label` and `shipping_label` as the page shows them at the `fetched_at` time. Never predict when an item will be available or for how long.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its MSRP, its identifiers or its specs at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to become available or a price to change. Scavio does not store ANTOnline data: each call fetches the public page at the moment the request asks for it, with no response cache. ANTOnline's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and item id; do not republish bullet points or spec tables at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, MSRPs, ids, MPNs, GTINs, labels, specs or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("ANTOnline is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("ANTOnline is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category path or link the store does not have (`ANTOnline has no listing ... now.`), a page past the last, including any page after 1 of a curated landing page (`ANTOnline has no page ... for ... (past the last page).`), or a product the store does not list under that brand (`ANTOnline has no product ... under ... now.`). Take category paths, links, ids and brands from a previous answer rather than guessing them, and stay within `pages`.
- Keywords with no results answer `page_type` "no_results" with `total` 0 and no items, and are charged.
- `400` means a missing or invalid parameter, and it is not charged: none or more than one of `query`, `category` and `url`; more than 8 words in `query`; a link sent as `category`; a `url` that is not an ANTOnline listing link, carries `?parameters`, or is a product link (send it to `/product`); a `brand` or filter value not in the form `facets` gives it (e.g. a bare number, or a name=value pair sent as `brand`), or more than 6 filters; a `page` outside 1 to 100; a `per_page` other than 20, 40, 60 or 80; an unknown `sort`; a `country` other than `us`; on `/product`, no `url` and no `product_id`, a `product_id` without `brand`, both `url` and `product_id`, or a link that is not an ANTOnline product link.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=antonline-api).
- Allow a client timeout of 180 s on `/search` and 60 s on `/product` before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; search allows 180 s, product 60 s
const { data: gpus } = await scavio.antonline.search({ query: "rtx 5070" });
const { data: notebooks } = await scavio.antonline.search({ query: "rtx 5070", filters: ["Product Type=Notebook"], sort: "price_asc", per_page: 40 });
const { data: monitors } = await scavio.antonline.search({ category: "Computers/Computer_Displays/Monitors", brand: "Dell", page: 2 });
const { data: product } = await scavio.antonline.product({ product_id: 1578372, brand: "HP" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.antonline.search(...)` and `client.antonline.product(...)`, with the same parameter names as keyword arguments: `client.antonline.search("rtx 5070")`, `client.antonline.search("rtx 5070", filters=["Product Type=Notebook"], sort="price_asc", per_page=40)`, `client.antonline.search(category="Computers/Computer_Displays/Monitors", brand="Dell", page=2)`, `client.antonline.product("https://www.antonline.com/HP/Computers/Computer_Systems/Notebooks/1578372")` or `client.antonline.product(product_id=1578372, brand="HP")`. Both SDKs allow 180 s on search and 60 s on product.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `search_antonline` and `get_antonline_product`. ANTOnline is opt-in: add `antonline` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 180 s (search; product answers within 60 s).

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,antonline"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/antonline-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=antonline-api), [product](https://scavio.dev/docs/antonline-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=antonline-api). Platform page: [scavio.dev/antonline-api](https://scavio.dev/antonline-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=antonline-api).
