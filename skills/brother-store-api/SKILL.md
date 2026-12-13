---
name: brother-store-api
description: Brother USA Store API for the Brother USA Store, Brother International's own US online store (printers, ink and toner, label makers and label printers, scanners, sewing and embroidery machines, cutting and crafting machines, supplies and refurbished items), www.brother-usa.com in USD - what a Brother printer, toner or ink cartridge, label maker or sewing machine costs today as shown on the Brother USA store, the price shown with the list price it replaces where a promotional price applies, the store's tier prices and its own promotion lines as written, whether an item is sold online and orderable, its condition (New or Refurbished) and its options with their own prices, and for one product the store's stock level and units available to sell exactly as its data holds them, backorder and preorder flags, order quantity rules, every option with its id, list price and orderable flag, highlights, spec table and box contents (on 2026-12-13 the Laser Printers category counted 302 products over 21 pages of 15 with 9 filters, 242 New and 60 Refurbished; the refurbished MFC-L2807DW read 139.99 USD with a struck list price of 219.99 USD, orderable; its product page showed 193 units available to sell, 76 spec rows and the New option listed without an online price). Category listings, 15 products a page, in the store's recommended order or by price, narrowed by the store's own filters, with the store's total and page count; one product by product id or link. 2 endpoints, 1 credit each; usually 2 to 15 s, allow 60 s. No keyword search, ratings or reviews, images, store stock, other countries or ordering.
version: 1.0.0
tags: brother, brother-store, brother-store-api, brother-usa, brother-usa-store, brother-usa-com, brother-api, brother-shop, brother-prices, brother-category, brother-product-data, brother-printers, brother-printer-prices, brother-laser-printers, brother-inkjet-printers, brother-all-in-one, brother-mfc, brother-hl, brother-toner, brother-ink, brother-drum, brother-label-makers, brother-p-touch, brother-label-printers, brother-scanners, brother-sewing-machines, brother-embroidery-machines, brother-cutting-machines, brother-refurbished, brother-outlet, brother-promotions, printers, laser-printers, ink-and-toner, toner, label-makers, sewing-machines, embroidery-machines, refurbished-printers, electronics, product-data, category-listing, stock-units, specs, us, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/brother-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=brother-store-api

---

# Brother USA Store API (brother-usa.com) - Printer, Toner, Label Maker and Sewing Machine Prices, Stock Units

Read the Brother USA Store, Brother International's own US online store: printers, ink and toner, label makers and label printers, scanners, sewing and embroidery machines, cutting and crafting machines, supplies and refurbished items. Category listings with the store's own sorts, filters and total, and one product in full with its stock units, its options and its spec table. Both endpoints return structured JSON and cost 1 credit each.

**One store, the United States only.** Every answer is the Brother USA Store at www.brother-usa.com with prices in USD. `country` accepts `us` only and can be left out; there is no language parameter.

Brother is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Brother or Brother International; Scavio fetches the public page on request.

**The job this skill is for: what a Brother printer, toner or ink cartridge, label maker, sewing machine or refurbished item costs on the Brother USA store today, with the list price the store shows struck next to a promotional price, its tier prices and promotion lines, whether it is sold online and orderable, and for one product the stock level and units available to sell exactly as the store's data holds them, with every option and the spec table.** Category rows carry `product_id`, `name`, `url`, `condition`, `price`, `regular_price`, `sellable`, `orderable`, `tier_prices`, `offers` and `variants`. `/product` adds `brand`, `backorderable`, `preorderable`, `stock_level`, `available_to_sell`, `min_order_quantity`, `step_quantity`, `option_attributes`, every option in `variants`, `highlights`, `specs`, `in_the_box` and `launch_date`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, both endpoints.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category or product, or a page past the last) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 15 s; allow 60 s.** Set a client timeout of 60 s on both endpoints, or slower calls will be cut off before they answer.
- **Prices as shown on the Brother USA store, before tax and shipping.** `price` is the price shown: the promotional price where the store shows one, with the list price it replaces as `regular_price` (struck on the page); else the list price, with `regular_price` null. `tier_prices` are the store's list-price tiers by quantity. `offers` are the store's own promotion lines as written, store-wide lines included. Savings are never computed.
- **Some items have no online price.** `sellable` is false for items the store lists without an online price; their `price`, `regular_price` and `tier_prices` are empty.
- **No keyword search.** Browse by category path (`shop/printers/laser-printers`, `shop/printers/inkjet-printers`, `shop/ink-toner/toner`, `shop/ink-toner/ink`, `shop/label-makers-printers/office-home-label-makers`, `shop/sewing-embroidery/sewing`, `shop/cutting-crafting/cutting-machines`, `shop/deals/weekly-deals`, `shop/deals/refurbished`, `outlet`) or a category link, then narrow with the store's own filters.
- **15 products a page, fixed.** `page` runs 1 to 300. `total` is the store's own count for the category with the filters applied, with `pages` and `has_next_page` from it. A page past the last is a charged `404`; a category with no products for the filters answers `total` 0 with no items.

Not available: keyword search, ratings and reviews, images, store stock, other countries, a page size choice, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `canon-store-api` for the Canon USA Store, `hp-store-api` for the HP Store, `staples-ink-prices-api` for Staples, `office-depot-product-data` for Office Depot, `best-buy-product-data` for Best Buy and `amazon-product-data` for Amazon.

## When to trigger

Use this skill when the user asks to:
- List a Brother USA Store category (laser or inkjet printers, toner, ink, label makers, sewing or embroidery machines, cutting machines, weekly deals, refurbished, outlet) with each product's condition, price as shown, struck list price, orderable flag, tier prices, promotion lines and options with their prices
- Sort a Brother category by price, narrow it with the store's own filters (condition New or Refurbished, series, connectivity, function and more) and see each filter's counts and the subcategories below it
- Read one Brother product by its product id or link: price as shown, struck list price, tier prices, the stock level and units available to sell as the store's data holds them, orderable, backorder and preorder flags, minimum and step order quantity, promotion lines, and every option (New or Refurbished, or color and yield for supplies) with its id, list price and orderable flag
- Read a Brother product's highlights, spec table, box contents and launch date as the store shows them

Do not use it for a keyword search, ratings or reviews, images, store stock, Brother stores in other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=brother-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=brother-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Brother USA Store call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Both endpoints: usually 2 to 15 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/brother/category` | One page of 15 products of a Brother USA Store category by its path or link (e.g. `shop/printers/laser-printers`, `shop/ink-toner/toner`, `shop/label-makers-printers/office-home-label-makers`, `shop/sewing-embroidery/sewing`, `shop/deals/refurbished`), in the store's recommended order or by price, narrowed by the store's own filters: each product's id, name, link, condition, price as shown, struck list price, sold-online and orderable flags, tier prices, promotion lines and options (e.g. New or Refurbished) with their own prices, with the store's total, page count, every filter with its values and counts, the subcategories below the category and its breadcrumb | 1 |
| `POST /api/v1/brother/product` | One product by its product id or link: name, brand, condition, price as shown, struck list price, sold-online and orderable flags, backorder and preorder flags, the store's stock level and units available to sell, minimum and step order quantity, tier prices, promotion lines, option attributes, every option with its id, list price and orderable flag, highlights, spec table by group, box contents and launch date | 1 |

## Workflow

1. **Pick a category.** `/category` with `category` set to a path as the store's links name it after `/c/` (`shop/printers/laser-printers`, `shop/printers/inkjet-printers`, `shop/ink-toner/toner`, `shop/ink-toner/ink`, `shop/label-makers-printers/office-home-label-makers`, `shop/sewing-embroidery/sewing`, `shop/cutting-crafting/cutting-machines`, `shop/deals/weekly-deals`, `shop/deals/refurbished` or `outlet`), or a Brother USA Store category link. `subcategories[].category` gives the paths below a category.
2. **Sort and narrow.** `sort` `price_asc` or `price_desc` (default `recommended`, the store's own order); `filters` with ids from `facets[].values[].id` (e.g. `c_productCondition=Refurbished`, `c_productSeries=Workgroup`, or several values of one filter as `c_productSeries=Laser|Workgroup`). Values with `id` null are listed for information only and cannot be used as filters.
3. **Page.** `page` for further pages while `has_next_page` is true.
4. **Read a product.** `/product` with `product_id` set to an item's `product_id` (e.g. `HLL2405W`, `TN229BK`, `RMFCL2807DW`) or `url` set to its `url`, for the stock units, order quantity rules, every option, the specs and the box contents. For an option's own price as shown and its units, send that option's `variants[].product_id`.
5. **Answer.** Quote the price and the struck list price as shown on the Brother USA store, in USD and before tax and shipping; give promotion lines as the store writes them; give `orderable` and `available_to_sell` as shown at that moment; add the `fetched_at` time.

## Parameters

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category path as the store's links name it after `/c/`, e.g. `shop/printers/laser-printers`, `shop/printers/inkjet-printers`, `shop/ink-toner/toner`, `shop/ink-toner/ink`, `shop/label-makers-printers/office-home-label-makers`, `shop/sewing-embroidery/sewing`, `shop/cutting-crafting/cutting-machines`, `shop/deals/weekly-deals`, `shop/deals/refurbished` or `outlet`. Or a Brother USA Store category link such as `https://www.brother-usa.com/c/shop/printers/laser-printers` (its page, sort and filters are read from the link; do not send them again as fields) |
| `page` | Page number, 1 (default) to 300; 15 products a page |
| `sort` | `recommended` (default, the store's own order), `price_asc` or `price_desc` |
| `filters` | Filter ids as `facets[].values[].id` gives them, as a list or one comma-separated string: e.g. `c_productCondition=Refurbished`, `c_productSeries=Workgroup`, or several values of one filter as `c_productSeries=Laser|Workgroup` (they match any of them). Up to 8 values. Values with `id` null are listed for information only and cannot be used as filters |
| `country` | `us` only (the default); can be left out |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `product_id` | The store's product id as `items[].product_id` gives it, e.g. `HLL2405W`, `TN229BK` or `RHLL2405W` for the refurbished option. Printer ids leave out the dash of the model name: HL-L2405W is `HLL2405W`. Send one of `product_id` or `url` |
| `url` | A Brother USA Store product link as `items[].url` gives it, e.g. `https://www.brother-usa.com/p/laser-printers/HLL2405W` |
| `country` | `us` only (the default); can be left out |

Send paths, ids and links as strings; `page` can also be a number.

## Examples

Both captured on 2026-12-13 on the Brother USA Store (USD). Some rows and some fields are left out.

### Category

`/category` with `{"category": "shop/printers/laser-printers"}`: `name` "Laser Printers", `page` 1, `pages` 21, `per_page` 15, `total` 302, `count` 15, `has_next_page` true, `sort` "recommended", and 9 filters in `facets`: Condition (New 242, Refurbished 60), Series (Laser 146, Workgroup 65, Workhorse 20), Print Technology, Connectivity (Wi-Fi 186, Ethernet 175, USB 203), Function (Scan 123, Copy 123, Fax 95), Features, Dealer Model, EPEAT (Gold 9, Silver 151) and Mobile Device Compatibility. Two rows, as shown on the Brother USA store:

```json
[
  {
    "product_id": "RMFCL2807DW",
    "name": "Brother RMFCL2807DW Compact Monochrome Laser All-in-One Printer, Refurbished",
    "url": "https://www.brother-usa.com/p/laser-printers/RMFCL2807DW",
    "condition": "Refurbished",
    "price": 139.99,
    "regular_price": 219.99,
    "sellable": true,
    "orderable": true,
    "tier_prices": [{"min_quantity": 1, "price": 219.99}],
    "offers": ["Apple Pay & Google Pay Now Available", "Free Ground Shipping on All Orders now through 12/14!"],
    "variants": [
      {"product_id": "MFCL2807DW", "name": "Brother MFC-L2807DW Wireless Compact Monochrome Laser All-in-One Printer", "options": {"Condition": "New"}, "price": null, "regular_price": null, "sellable": false, "orderable": false},
      {"product_id": "RMFCL2807DW", "name": "Brother RMFCL2807DW Compact Monochrome Laser All-in-One Printer, Refurbished", "options": {"Condition": "Refurbished"}, "price": 139.99, "regular_price": 219.99, "sellable": true, "orderable": true}
    ]
  },
  {
    "product_id": "MFCL3780CDW",
    "name": "Brother MFC-L3780CDW Digital Color All-in-One Printer",
    "url": "https://www.brother-usa.com/p/laser-printers/MFCL3780CDW",
    "condition": "New",
    "price": 569.99,
    "regular_price": null,
    "sellable": true,
    "orderable": true,
    "tier_prices": [{"min_quantity": 1, "price": 569.99}],
    "offers": ["Apple Pay & Google Pay Now Available", "Free Ground Shipping on All Orders now through 12/14!"],
    "variants": [
      {"product_id": "RMFCL3780CDW", "name": "Brother RMFCL3780CDW Digital Color All-in-One Printer, Refurbished", "options": {"Condition": "Refurbished"}, "price": 454.99, "regular_price": null, "sellable": true, "orderable": true},
      {"product_id": "MFCL3780CDW", "name": "Brother MFC-L3780CDW Digital Color All-in-One Printer", "options": {"Condition": "New"}, "price": 569.99, "regular_price": null, "sellable": true, "orderable": true}
    ]
  }
]
```

One filter, as `facets` gives it (a value with `id` null is listed for information only and cannot be used as a filter):

```json
{
  "id": "c_productPrintTechnology",
  "name": "Print Technology",
  "values": [
    {"id": null, "name": "Color Laser / LED", "value": "Color Laser / LED", "count": 95, "selected": false},
    {"id": "c_productPrintTechnology=Inkjet", "name": "Inkjet", "value": "Inkjet", "count": 0, "selected": false},
    {"id": null, "name": "Black & White Laser", "value": "Black & White Laser", "count": 169, "selected": false}
  ]
}
```

Report it as "The Brother USA Store counts 302 laser printers by the store's own count (21 pages of 15 in its recommended order), 242 New and 60 Refurbished. The refurbished MFC-L2807DW shows 139.99 USD with a struck list price of 219.99 USD, orderable; its New option is listed without an online price. The MFC-L3780CDW shows 569.99 USD New and 454.99 USD Refurbished, as shown on the Brother USA store before tax and shipping". On the same page the HL-L2460DW showed 229.99 USD and the MFC-L6810DW 869.99 USD.

### Product

`/product` with `{"product_id": "RMFCL2807DW"}` (specs and box contents shortened; 76 spec rows in 11 groups on the captured page):

```json
{
  "store": "Brother USA Store",
  "country": "us",
  "currency": "USD",
  "site": "www.brother-usa.com",
  "product_id": "RMFCL2807DW",
  "name": "Brother RMFCL2807DW Compact Monochrome Laser All-in-One Printer, Refurbished",
  "brand": "Brother",
  "url": "https://www.brother-usa.com/p/laser-printers/RMFCL2807DW",
  "primary_category_id": "laser-printers",
  "condition": "Refurbished",
  "price": 139.99,
  "regular_price": 219.99,
  "sellable": true,
  "orderable": true,
  "backorderable": false,
  "preorderable": false,
  "stock_level": 193,
  "available_to_sell": 193,
  "min_order_quantity": 1,
  "step_quantity": 1,
  "tier_prices": [{"min_quantity": 1, "price": 219.99}],
  "offers": ["Apple Pay & Google Pay Now Available", "Free Ground Shipping on All Orders now through 12/14!"],
  "option_attributes": [
    {"id": "Condition", "name": "Condition", "values": [{"value": "New", "name": "New", "orderable": false}, {"value": "Refurb", "name": "Refurbished", "orderable": true}]}
  ],
  "variants": [
    {"product_id": "MFCL2807DW", "name": "Brother MFC-L2807DW Wireless Compact Monochrome Laser All-in-One Printer", "options": {"Condition": "New"}, "list_price": null, "sellable": false, "orderable": false},
    {"product_id": "RMFCL2807DW", "name": "Brother RMFCL2807DW Compact Monochrome Laser All-in-One Printer, Refurbished", "options": {"Condition": "Refurbished"}, "list_price": 219.99, "sellable": true, "orderable": true}
  ],
  "highlights": ["Bonus value with additional in-box toner and extra year of warranty", "Print and copy up to 34ppm", "2.7\" color touchscreen display"],
  "specs": [
    {"group": "Connectivity", "name": "Standard Interface", "value": "Ethernet, Dual Band Wireless: 802.11 b/g/n (2.4GHz), 802.11 a/n (5GHz), Hi-Speed USB 2.0"},
    {"group": "Connectivity", "name": "Mobile Device Compatibility", "value": "AirPrint, BrotherMobileConnect, Mopria, WiFiDirect"}
  ],
  "in_the_box": [
    {"name": "Carton Contents", "value": "Brother MFC-L2807DW, Starter Black Toner Cartridge (1,200 pages), DR830 Drum Unit (15,000 pages), AC Power Cord, ..."},
    {"name": "Warranty", "value": "2 Year Limited"}
  ],
  "launch_date": null
}
```

Report it as "The refurbished MFC-L2807DW (product id RMFCL2807DW) on the Brother USA store: 139.99 USD with a struck list price of 219.99 USD, as shown before tax and shipping; orderable, with 193 units available to sell in the store's data at that moment; 2 Year Limited warranty as the box contents list it. The New option (MFCL2807DW) is listed without an online price". `stock_level` and `available_to_sell` are the store's own figures, exact units as its data holds them; many items read exactly 1000. Options carry their list price and orderable flag only: send an option's `product_id` for its own price as shown and its units.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def brother(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/brother/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. A category in the store's order (1 credit; usually 2 to 15 s, allow 60 s)
c = brother("category", {"category": "shop/printers/laser-printers"})["data"]
print(c["total"], c["pages"], c["has_next_page"])
for f in c["facets"]:
    print(f["name"], [(v["id"], v["name"], v["count"]) for v in f["values"] if v["id"]][:3])
for i in c["items"][:5]:
    print(i["product_id"], i["condition"], i["price"], i["regular_price"], i["orderable"], i["offers"])

# 2. Refurbished only, by price low to high (1 credit)
r = brother("category", {
    "category": "shop/printers/laser-printers",
    "filters": ["c_productCondition=Refurbished"],
    "sort": "price_asc",
})["data"]
print(r["total"], [(i["name"], i["price"]) for i in r["items"][:5]])

# 3. One product: stock units, options, specs (1 credit)
p = brother("product", {"product_id": c["items"][0]["product_id"]})["data"]
print(p["name"], p["price"], p["regular_price"], p["orderable"], p["available_to_sell"])
for v in p["variants"]:
    print(v["product_id"], v["options"], v["list_price"], v["orderable"])
print(len(p["specs"]), [b["name"] for b in p["in_the_box"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Brother USA Store"), `country` ("us"), `currency` ("USD"), `site` ("www.brother-usa.com") and `notes` that restate the limits.

- **category** - `store`, `country`, `currency`, `site`, `category`, `category_id`, `name`, `url`, `page`, `pages`, `per_page`, `total`, `count`, `has_next_page`, `sort`, `applied_filters`, `items` [{`product_id`, `name`, `url`, `condition`, `price`, `regular_price`, `sellable`, `orderable`, `tier_prices` [{`min_quantity`, `price`}], `offers`, `variants` [{`product_id`, `name`, `options`, `price`, `regular_price`, `sellable`, `orderable`}]}], `facets` [{`id`, `name`, `values` [{`id`, `name`, `value`, `count`, `selected`}]}], `subcategories` [{`name`, `category`, `url`}], `breadcrumb` [{`name`, `category`, `url`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `product_id`, `name`, `brand`, `url`, `primary_category_id`, `condition`, `price`, `regular_price`, `sellable`, `orderable`, `backorderable`, `preorderable`, `stock_level`, `available_to_sell`, `min_order_quantity`, `step_quantity`, `tier_prices` [{`min_quantity`, `price`}], `offers`, `option_attributes` [{`id`, `name`, `values` [{`value`, `name`, `orderable`}]}], `variants` [{`product_id`, `name`, `options`, `list_price`, `sellable`, `orderable`}], `highlights`, `specs` [{`group`, `name`, `value`}], `in_the_box` [{`name`, `value`}], `launch_date`, `notes`.

Prices are numbers in USD, before tax and shipping. `regular_price` is null unless the store shows a promotional price, and then it is the list price that price replaces. `sellable` false means the store lists the item without an online price, and its price fields are empty. `tier_prices` are the store's list-price tiers by quantity as its data holds them. `offers` are the store's promotion lines as written, store-wide lines included. `orderable` is the store's own flag (false where the store shows an item as out of stock); `backorderable` and `preorderable` are its own flags too. `stock_level` and `available_to_sell` are the store's own stock figures for the item as its data holds them, exact units, with 1000 the highest figure seen. Category `variants` carry each option's price as shown; product `variants` carry each option's `list_price` and `orderable` flag only. `condition` is New or Refurbished. `specs` and `in_the_box` are the tables shown on the page (supplies show none). `launch_date` is null where the store gives none. Ratings and review texts are not returned.

## Guardrails

- Name the store "the Brother USA Store" and give every price in USD, before tax and shipping. Never call this an official Brother API, and never suggest that Brother is involved: Scavio is not affiliated with, endorsed by or sponsored by Brother or Brother International.
- Prices: quote `price` and the struck `regular_price` "as shown on the Brother USA store" at the `fetched_at` time. Never compute a saving or a total, and never call an option's `list_price` the price it is sold at.
- Promotions: quote `offers` as the store writes them. Never restate a promotion line as a price the item costs.
- Stock: quote `orderable`, `stock_level` and `available_to_sell` as the store's data shows them at the `fetched_at` time ("the store's data shows N units available to sell"). Never predict when an item will be in stock or how long its units will last.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its promotions or its stock at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to come back in stock or a price to change. Scavio does not store Brother USA Store data: each call fetches the public page at the moment the request asks for it, with no response cache. The Brother USA Store's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and product id; do not republish highlights, specs or box contents at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, ids, conditions, promotion lines, stock figures, specs or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The Brother USA Store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The Brother USA Store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the store does not have (`The Brother USA Store has no category ... now.`), a page past the last (`The Brother USA Store has no page ... for ... (past the last page).`) or a product it does not list (`The Brother USA Store has no product ... now.`). Take category paths, ids and links from a previous answer rather than guessing them, and stay within `pages`.
- A category with no products, or none for the filters, answers `total` 0 with no items and a note, and is charged.
- `400` means a missing or invalid parameter, and it is not charged: a `category` that is not a category path or a Brother USA Store category link (a product link sent as `category` is refused with a pointer to `/product`); a `page` outside 1 to 300; an unknown `sort`; a filter that is not a filter id from `facets`, a value with `id` null, or more than 8 filter values; a setting sent both in a category link and as a field; a `country` other than `us`; no `product_id` or `url`, both of them, or a value that is not a Brother USA Store product.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=brother-store-api).
- Allow a client timeout of 60 s on both endpoints before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 60 s
const { data: lasers } = await scavio.brother.category({ category: "shop/printers/laser-printers" });
const { data: refurbished } = await scavio.brother.category({ category: "shop/printers/laser-printers", filters: ["c_productCondition=Refurbished"], sort: "price_asc" });
const { data: toner } = await scavio.brother.category({ category: "shop/ink-toner/toner", page: 2 });
const { data: product } = await scavio.brother.product({ product_id: "HLL2405W" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.brother.category(...)` and `client.brother.product(...)`, with the same parameter names as keyword arguments: `client.brother.category("shop/printers/laser-printers")`, `client.brother.category("shop/printers/laser-printers", filters=["c_productCondition=Refurbished"], sort="price_asc")`, `client.brother.category("shop/ink-toner/toner", page=2)`, `client.brother.product("HLL2405W")` or `client.brother.product(url="https://www.brother-usa.com/p/laser-printers/HLL2405W")`. Both SDKs allow 60 s on these calls.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `get_brother_category` and `get_brother_product`. The Brother USA Store is opt-in: add `brother` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,brother"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/brother-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=brother-store-api), [product](https://scavio.dev/docs/brother-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=brother-store-api). Platform page: [scavio.dev/brother-api](https://scavio.dev/brother-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=brother-store-api).
