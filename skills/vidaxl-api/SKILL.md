---
name: vidaxl-api
description: vidaXL API for vidaXL, the online home, garden and furniture store, on its four English storefronts - vidaxl.co.uk in GBP (the default), vidaxl.ie in EUR, vidaxl.com.au in AUD and en.vidaxl.ae in AED, each with its own range and prices - what an item costs on vidaXL today as the site shows it - search by keywords (a kind of item, a material, a colour, a size or an EAN) or list one category (e.g. Sofas, Pots & Planters, Furniture) by id or link, 30 items a page, in the site's own order or by best sellers, price, newest or name, narrowed by a category, a price range or the site's own filters (colour, material, brand, type, quantity, shape, style) with their counts, each item with its EAN, SKU, name, price, the "lowest price in the last 30 days" figure and the site's labels (e.g. New lower price, Less than 3 left) as shown, the variation chips, every colour swatch with its own EAN and price, and the category trail; one item by EAN or link with SKU, brand, colour, price, the 30-day lowest price and "You save" line as printed, the tax line, the site's product status and labels, condition, the delivery time and return period the page states, the Specifications list, the category trail and every variant (colour, size, quantity in package) with its own EAN and stock status (on 2026-12-13 the search planter counted 535 items over 18 pages of 30 on vidaxl.co.uk, a stainless steel garden planter showing 45.48 GBP with a 30-day lowest price of 47.71 GBP and the label New lower price; the Sofas category listed 26 items, its Colour filter counting Grey 22 and Black 16; the black 2-Seater Folding Sofa Bed, EAN 8721364635661, read 203.99 GBP Incl. VAT with the label Less than 3 left, delivery in 3 to 7 days, 30 days to return and 3 colour variants, each in stock; on vidaxl.ie the pink 3-piece velvet sofa set read 318.99 EUR with 8 variants, and on vidaxl.com.au a weathering steel planter 83.99 AUD Incl. GST with 70 variants). 3 endpoints, 1 credit each; usually 3 to 15 s, allow 60 s. No ratings or reviews (the site shows none), a price for every variant in one call, the US store, other-language storefronts or ordering.
version: 1.0.0
tags: vidaxl, vidaxl-api, vidaxl-co-uk, vidaxl-uk, vidaxl-ie, vidaxl-ireland, vidaxl-com-au, vidaxl-australia, vidaxl-ae, vidaxl-uae, vidaxl-search, vidaxl-category, vidaxl-product, vidaxl-ean, vidaxl-prices, vidaxl-furniture, vidaxl-garden, vidaxl-home, vidaxl-variants, vidaxl-filters, furniture-prices, garden-furniture, home-and-garden, sofas, planters, ean-lookup, lowest-price-30-days, product-variants, category-listings, product-data, gb, ie, au, ae, gbp, eur, aud, aed, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/vidaxl-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api

---

# vidaXL API (vidaxl.co.uk, vidaxl.ie, vidaxl.com.au, vidaxl.ae) - Furniture, Home and Garden Prices in GBP, EUR, AUD and AED, 30-Day Lowest Price, EAN Lookup, Variants

Read vidaXL, the online home, garden and furniture store. Search by keywords or an EAN, list one category with the site's own filters and sorts, and read one item by EAN with its specifications and every variant. All three endpoints return structured JSON and cost 1 credit each.

**Four English storefronts.** `country` picks the storefront, and with it the currency, the range and the prices:

| `country` | Storefront | Currency |
|---|---|---|
| `gb` (default; `uk` is accepted) | vidaxl.co.uk, the United Kingdom | GBP |
| `ie` | vidaxl.ie, Ireland | EUR |
| `au` | vidaxl.com.au, Australia | AUD |
| `ae` (`uae` is accepted) | en.vidaxl.ae, the United Arab Emirates in English | AED |

Each storefront has its own range and its own prices, never a conversion. An EAN is the same item on every storefront, but one storefront can sell an item another does not (a `404` there). A vidaXL link from one of the four storefronts sets the storefront by itself. The US store and the storefronts in other languages are not offered.

vidaXL is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by vidaXL; Scavio fetches the public page on request.

**The job this skill is for: catalogue and price lookups on vidaXL - what an item costs on a vidaXL storefront today as the site shows it, with the "lowest price in the last 30 days" figure and the "You save" line where the site prints them, what a search or a category lists and how the site's own filters narrow it, and the full detail of one item by its EAN: specifications, delivery time, return period and every variant with its own EAN.** Listing rows carry `ean`, `sku`, `product_group_id`, `name`, `url`, `image`, `price`, `lowest_price_30_days`, `labels`, `unit_price_label`, `variation_options`, `colour_swatches` and `categories`. `/product` adds `brand`, `colour`, `saving_label`, `tax_label`, `availability`, `in_stock`, `condition`, `delivery_days`, `return_days`, `details`, `features`, `breadcrumb`, `images`, `variant_attributes`, `variant_count` and `variants`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category, an EAN the storefront does not sell, or a page past the last) and a search that matches nothing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 3 to 15 s; allow 60 s.** Set a client timeout of 60 s, or slower calls will be cut off before they answer.
- **Prices as shown on vidaXL, in the storefront's currency.** `price` is the price shown. `lowest_price_30_days` is the figure the site prints struck through beside a price as "The lowest price in the last 30 days has been", null where it shows none. `saving_label` (product only) is the site's own "You save" line where it shows one. Savings are never computed.
- **30 items a page, the site's own count.** `total` is the site's count of matching items and `pages` follows from it at 30 a page (pages 1 to 400). An item the page lists twice is returned once.
- **One variant's price per call.** `/product` lists every variant with its own EAN and the storefront's stock status for it; the price is the price of the EAN asked for. Each other variant's price is its own `/product` call. A listing's `colour_swatches` carry the price the tile shows for each colour.
- **No ratings or reviews.** The site shows none, so none are returned.

Not available: ratings and reviews, the price of every variant in one call, stock counts (only the site's own labels, e.g. "Less than 3 left"), search suggestions, the US store, storefronts in other languages, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `wayfair-api` for Wayfair, `ikea-api` for IKEA, `maisons-du-monde-api` for Maisons du Monde and `ashley-furniture-api` for Ashley.

## When to trigger

Use this skill when the user asks to:
- Search vidaXL by keywords - a kind of item (planter, sofa bed, garden chair), a material, a colour, a size or an EAN - with each item's price and the 30-day lowest price and labels as shown
- List one vidaXL category (Sofas, Pots & Planters, Furniture) in the site's own order or by best sellers, price, newest or name
- Narrow a vidaXL listing by the site's own filters - sub-category, colour, material, brand, type, quantity, shape, style, price range - with the site's count on every value
- Read one vidaXL item by EAN or link: SKU, brand, colour, price, the 30-day lowest price and "You save" line, the tax line, the site's status and labels, condition, delivery time, return period, the Specifications list and the category trail
- See every variant of a vidaXL item (colour, size, quantity in package) with its own EAN and the storefront's stock status for it
- Read the same search, category or item on vidaxl.ie in EUR, vidaxl.com.au in AUD or en.vidaxl.ae in AED

Do not use it for ratings or reviews, stock counts, search suggestions, the US store, storefronts in other languages, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every vidaXL call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 3 to 15 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/vidaxl/search` | One page of vidaXL items for keywords (a kind of item, a material, a colour, a size or an EAN, e.g. `planter`), 30 a page, in the site's own order or by best sellers, price, newest or name, narrowed by a category, a price range or the site's other filters: each item's EAN, SKU, product group, name, link, image, price and 30-day lowest price as shown, the site's labels, the unit price line, the variation chips, every colour swatch with its own EAN and price, and the category trail, with the site's total, every filter with its values and counts, and the span of the price filter. Where the site opens one of its categories for a keyword (e.g. `sofa`), the answer is that category's list with `page_type` "category" | 1 |
| `POST /api/v1/vidaxl/category` | One vidaXL category by its id (e.g. `460` Sofas, `721` Pots & Planters, `436` Furniture) or its link: the items it lists with the same fields, sorts and filters as search, the category's name and id | 1 |
| `POST /api/v1/vidaxl/product` | One vidaXL item by EAN-13 or link: SKU, product group, name, brand, colour, price, the 30-day lowest price and "You save" line as printed, the tax line, the site's product status and labels, condition, the delivery time and return period the page states, the Specifications list, features, the category trail, images, and every variant (colour, size, quantity in package) with its own EAN and the storefront's stock status for it | 1 |

## Workflow

1. **Pick the storefront.** `country` `gb` (default), `ie`, `au` or `ae`; a vidaXL link sets it by itself. Quote every price in that storefront's currency.
2. **Find items.** `/search` with `query` (keywords as typed in the site's search box, or an EAN), or `/category` with `category_id` (e.g. `460`; a product's `breadcrumb[].category_id` and the Categories filter give them) or `url` (a category link such as `https://www.vidaxl.co.uk/g/460/sofas`).
3. **Check the page type.** On `/search`, `page_type` is "search" for a results list and "category" when the site opened one of its categories for the keyword (`name` and `category_id` then name it; the page, sort and filters asked for still apply). A search that matches nothing answers `count` 0 with a note, and is charged.
4. **Read the count.** `total` is the site's own count of matching items; `pages` is that count over 30, and `has_next_page` says whether another page follows.
5. **Sort and narrow.** `sort` `recommended` (the site's own order; the default), `best_selling`, `price_asc`, `price_desc`, `newest`, `a_to_z` or `z_to_a`. Each facet's `param` names the field a value goes in: `filters` (under the facet's `key`, e.g. `{"colourText": "Black"}` or `{"materialText": ["Plastic", "Polyester"]}`; several values of one key match any of them) or `category_id` (on `/search`, the search within that category; on `/category`, another category to list). `price_range` gives the span of the site's price filter for `min_price` and `max_price`. Several filters narrow the list together.
6. **Page.** `page` 2 and up while `has_next_page` is true.
7. **Read an item.** `/product` with `ean` set to an item's `ean` (or a swatch's or a variant's `ean`), or `url` set to its `url`. `variants` lists every combination with its own EAN and `in_stock`; send a variant's `ean` for its own price.
8. **Answer.** Quote prices, 30-day lowest prices, "You save" lines and labels "as shown on vidaXL" in the storefront's currency, with the `fetched_at` time.

## Parameters

### Search (`/search`) and category (`/category`)

| Parameter | Description |
|---|---|
| `query` | `/search` only, required. Keywords as typed in the site's search box: a kind of item, a material, a colour, a size or an EAN (e.g. `planter`); up to 150 characters, with at least one letter or digit |
| `category_id` | `/category`: a category id as a `/g/<id>/` link, a product's `breadcrumb[].category_id` or the Categories filter gives it, e.g. `460` (Sofas), `721` (Pots & Planters), `436` (Furniture). Send `category_id` or `url`. `/search`: the same id narrows the search to that category |
| `url` | `/category`: a vidaXL category link on one of the four storefronts, e.g. `https://www.vidaxl.co.uk/g/460/sofas`; its storefront is the `country` |
| `page` | Page number, 1 (default) to 400; 30 items a page |
| `sort` | `recommended` (the site's own order; the default), `best_selling`, `price_asc`, `price_desc`, `newest`, `a_to_z` or `z_to_a` |
| `filters` | The site's own filters as an object: a `facets[].key` (e.g. `colourText`, `materialText`, `brand`, `instrumentTypeText`, `quantityText`, `shapeText`) to one `facets[].values[].value` or a list of them, e.g. `{"colourText": "Light Grey", "materialText": ["Plastic", "Polyester"]}`; up to 5 keys and 10 values a key |
| `min_price`, `max_price` | Lowest and highest price in the storefront's currency (`price_range` gives the span), at most 2 decimals, `min_price` below `max_price` |
| `country` | `gb` (default; `uk` is accepted), `ie`, `au` or `ae` (`uae` is accepted) |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `ean` | An EAN-13 as `items[].ean`, `colour_swatches[].ean` or `variants[].ean` gives it (e.g. `8721364635661`). Send `ean` or `url`, not both |
| `url` | A vidaXL product link as `items[].url` gives it, e.g. `https://www.vidaxl.co.uk/e/vidaxl-2-seater-folding-sofa-bed-black-124-x-71-x-78-cm-fabric/8721364635661.html`; its storefront is the `country` |
| `country` | `gb` (default), `ie`, `au` or `ae`, as above |

Ids and numbers can be sent as strings or numbers.

## Examples

Captured on 2026-12-13 on vidaxl.co.uk (GBP) unless a line names another storefront. Some rows and some fields are left out.

### Search

`/search` with `{"query": "planter"}`: `page_type` "search", `page` 1, `per_page` 30, `sort` "recommended", `sort_label` "Recommended", `total` 535, `pages` 18, `count` 30, `has_next_page` true, `price_range` {"min": 1, "max": 4207}, and 7 filters in `facets` (Categories, Type, Colour, Material, Brand, Quantity, Shape). One row (`image` left out, sizes cut to three, colour swatches cut to two):

```json
{
  "ean": "8721012364134",
  "sku": "841555",
  "product_group_id": "M3015661",
  "name": "vidaXL Garden Planter Silver 42x40x39 cm Stainless Steel",
  "url": "https://www.vidaxl.co.uk/e/vidaxl-garden-planter-silver-42x40x39-cm-stainless-steel/8721012364134.html",
  "price": 45.48,
  "lowest_price_30_days": 47.71,
  "labels": ["New lower price"],
  "unit_price_label": null,
  "variation_options": [
    {"name": "Size", "values": ["32 x 30 x 29 cm", "42 x 40 x 39 cm", "49 x 47 x 46 cm"]},
    {"name": "Quantity in Package", "values": ["1", "2"]}
  ],
  "colour_swatches": [
    {"colour": "Black", "ean": "8721012363939", "name": "vidaXL Planter Black 32x30x29 cm Cold-rolled Steel", "price": 34.34, "selected": false},
    {"colour": "Silver", "ean": "8721012364134", "name": "vidaXL Garden Planter Silver 42x40x39 cm Stainless Steel", "price": 45.48, "selected": true}
  ],
  "categories": [
    {"name": "Home & Garden", "category_id": "536"},
    {"name": "Lawn & Garden", "category_id": "689"},
    {"name": "Gardening", "category_id": "2962"},
    {"name": "Pots & Planters", "category_id": "721"}
  ]
}
```

The Categories filter, as `facets` gives it (first values only): `{"name": "Categories", "param": "category_id", "key": null, "values": [{"name": "Home & Garden", "value": "536", "count": 1377, "selected": false}, {"name": "Lawn & Garden", "value": "689", "count": 1180, "selected": false}]}`. The Colour filter has `param` "filters" and `key` "colourText". Sending `{"query": "planter", "category_id": "689", "filters": {"colourText": "Black"}, "sort": "price_asc"}` keeps the black planters in Lawn & Garden, lowest price first.

Report it as "vidaXL (vidaxl.co.uk) shows 535 items for planter (18 pages of 30). The vidaXL Garden Planter Silver 42x40x39 cm Stainless Steel shows 45.48 GBP, with the site's lowest price in the last 30 days of 47.71 GBP and the label New lower price; among its colour swatches, the black cold-rolled steel planter 32x30x29 cm shows 34.34 GBP. Prices as shown on vidaXL".

On vidaxl.com.au, `{"query": "planter", "country": "au"}` answered `page_type` "category": the site opened its Pots & Planters category (`category_id` "721") for that keyword, in AUD.

### Category

`/category` with `{"category_id": "460"}`: `page_type` "category", `name` "Sofas", `category_id` "460", `sort` "recommended", `total` 26, `pages` 1, `count` 26, `has_next_page` false, `price_range` {"min": 58, "max": 873}, and 7 filters (Categories, Type, Colour, Material, Brand, Quantity, Interior Design Style). One row (`url` and `image` left out, swatches cut to two):

```json
{
  "ean": "8721364340800",
  "sku": "3406220",
  "product_group_id": "M3700000943",
  "name": "vidaXL Sofa Sets 3 pcs Pink 115 x 56 x 80 cm Velvet",
  "price": 251.99,
  "lowest_price_30_days": null,
  "labels": ["Less than 3 left"],
  "unit_price_label": null,
  "variation_options": [],
  "colour_swatches": [
    {"colour": "Blue", "ean": "8721364340763", "name": "vidaXL Sofa Sets 3 pcs Blue 115 x 56 x 80 cm Velvet", "price": 229.99, "selected": false},
    {"colour": "Pink", "ean": "8721364340800", "name": "vidaXL Sofa Sets 3 pcs Pink 115 x 56 x 80 cm Velvet", "price": 251.99, "selected": true}
  ],
  "categories": [
    {"name": "Furniture", "category_id": "436"},
    {"name": "Sofas", "category_id": "460"}
  ]
}
```

The Colour filter counted Grey 22, Black 16 and Light Grey 5; the Brand filter vidaXL 25 and INTEX 1. Sending `{"category_id": "460", "filters": {"colourText": "Black"}, "sort": "price_desc"}` keeps the black sofas, highest price first.

Report it as "Sofas on vidaXL (vidaxl.co.uk) lists 26 items. The vidaXL Sofa Sets 3 pcs Pink 115 x 56 x 80 cm Velvet shows 251.99 GBP with the site's label Less than 3 left; the blue set shows 229.99 GBP. Prices as shown on vidaXL".

The same EAN on vidaxl.ie, `{"ean": "8721364340800", "country": "ie"}` on `/product`, read 318.99 EUR with 8 variants: the Ireland storefront's own price.

### Product

`/product` with `{"ean": "8721364635661"}` (`images` and `notes` left out):

```json
{
  "store": "vidaXL",
  "country": "gb",
  "currency": "GBP",
  "site": "www.vidaxl.co.uk",
  "ean": "8721364635661",
  "sku": "42030514",
  "product_group_id": "M3700002291",
  "name": "vidaXL 2-Seater Folding Sofa Bed Black 124 x 71 x 78 cm Fabric",
  "url": "https://www.vidaxl.co.uk/e/vidaxl-2-seater-folding-sofa-bed-black-124-x-71-x-78-cm-fabric/8721364635661.html",
  "brand": "vidaXL",
  "colour": "Black",
  "price": 203.99,
  "lowest_price_30_days": null,
  "saving_label": null,
  "tax_label": "Incl. VAT",
  "unit_price_label": null,
  "availability": "in_stock",
  "in_stock": true,
  "labels": ["Less than 3 left"],
  "condition": "new",
  "delivery_days": {"min": 3, "max": 7},
  "return_days": 30,
  "details": [
    {"name": "Upholstery material", "value": "Fabric"},
    {"name": "Frame material", "value": "Engineered wood"},
    {"name": "Overall dimensions", "value": "124 x 71 x 78 cm (L x W x H)"},
    {"name": "Seat width", "value": "110 cm"},
    {"name": "Assembly required", "value": "Yes"}
  ],
  "features": ["Foldable/Convertible", "Stable and sturdy frame", "Removable back cushions", "Indoor use only"],
  "breadcrumb": [
    {"name": "Furniture", "category_id": "436", "url": "https://www.vidaxl.co.uk/g/436/furniture"},
    {"name": "Sofas", "category_id": "460", "url": "https://www.vidaxl.co.uk/g/460/sofas"}
  ],
  "variant_attributes": [
    {"key": "color", "name": "Colour", "values": ["Light grey", "Dark grey", "Black"]}
  ],
  "variant_count": 3,
  "variants": [
    {"ean": "8721364635647", "attributes": {"Colour": "Light grey"}, "selected": false, "in_stock": true},
    {"ean": "8721364635654", "attributes": {"Colour": "Dark grey"}, "selected": false, "in_stock": true},
    {"ean": "8721364635661", "attributes": {"Colour": "Black"}, "selected": true, "in_stock": true}
  ]
}
```

Report it as "vidaXL 2-Seater Folding Sofa Bed, black fabric, 124 x 71 x 78 cm (EAN 8721364635661): 203.99 GBP Incl. VAT on vidaxl.co.uk, with the site's label Less than 3 left; delivery in 3 to 7 days and 30 days to return, as the page states. It also comes in light grey and dark grey, each in stock. As shown on vidaXL".

Where the site prints them, the price block carries both lines: the vidaXL Artificial Plant Fiddle Leaves with Pot Green 45 cm (EAN 8719883553313) read `price` 15.40 GBP, `lowest_price_30_days` 16.51 and `saving_label` "You save £ 1.11 (- 7%)", exactly as printed. On vidaxl.com.au the weathering steel garden planter 40 x 40 x 40 cm (EAN 8721158675507) read 83.99 AUD with `tax_label` "Incl. GST" and 70 variants; on en.vidaxl.ae a 5-seater black Chesterfield corner sofa (EAN 8718475525035) read 2,984.99 AED.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def vidaxl(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/vidaxl/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Keywords (1 credit; usually 3 to 15 s, allow 60 s)
s = vidaxl("search", {"query": "planter", "sort": "price_asc"})
print(s["page_type"], s["name"], s["total"], s["pages"], s["has_next_page"], s["price_range"])
for f in s["facets"]:
    print(f["name"], f["param"], f["key"], [(v["name"], v["count"]) for v in f["values"][:3]])
for i in s["items"][:5]:
    print(i["ean"], i["name"], i["price"], i["lowest_price_30_days"], i["labels"])

# 2. A category narrowed by one colour (1 credit)
c = vidaxl("category", {"category_id": "460", "filters": {"colourText": "Black"}})
print(c["name"], c["total"], [(i["name"], i["price"]) for i in c["items"][:5]])

# 3. One item by EAN, on the Ireland storefront (1 credit)
p = vidaxl("product", {"ean": "8721364340800", "country": "ie"})
print(p["name"], p["currency"], p["price"], p["saving_label"], p["tax_label"], p["labels"], p["delivery_days"])
print(p["variant_count"], [(v["attributes"], v["ean"], v["in_stock"]) for v in p["variants"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("vidaXL"), `country`, `currency`, `site` (e.g. "www.vidaxl.co.uk") and `notes` that restate the limits.

- **search, category** - `store`, `country`, `currency`, `site`, `query` (search), `page_type`, `name`, `category_id`, `url`, `page`, `per_page`, `sort`, `sort_label`, `filters` {`category_id` (search), `filters`, `min_price`, `max_price`}, `total`, `pages`, `count`, `has_next_page`, `items` [{`ean`, `sku`, `product_group_id`, `name`, `url`, `image`, `price`, `lowest_price_30_days`, `labels`, `unit_price_label`, `variation_options` [{`name`, `values`}], `colour_swatches` [{`colour`, `ean`, `name`, `url`, `price`, `selected`}], `categories` [{`name`, `category_id`}]}], `facets` [{`name`, `param`, `key`, `values` [{`name`, `value`, `count`, `selected`, `url`}]}], `price_range` {`min`, `max`}, `notes`.
- **product** - `store`, `country`, `currency`, `site`, `ean`, `sku`, `product_group_id`, `name`, `url`, `brand`, `colour`, `price`, `lowest_price_30_days`, `saving_label`, `tax_label`, `unit_price_label`, `availability`, `in_stock`, `labels`, `condition`, `delivery_days` {`min`, `max`}, `return_days`, `details` [{`name`, `value`}], `features`, `breadcrumb` [{`name`, `category_id`, `url`}], `categories`, `images`, `variant_attributes` [{`key`, `name`, `values`}], `variant_count`, `variants` [{`ean`, `attributes`, `selected`, `in_stock`}], `notes`.

Prices are numbers in the storefront's currency. `lowest_price_30_days` is the site's struck "lowest price in the last 30 days" figure, null where it shows none; `saving_label` is the site's own "You save" text, never a computed figure; `tax_label` is the tax line under the price (e.g. "Incl. VAT", "Incl. GST"); `unit_price_label` is the unit price line where shown. `labels` are the site's own lines for an item (e.g. "New lower price", "Less than 3 left"), as shown. `availability` is the site's product status (`in_stock`, `out_of_stock`, `pre_order`, `back_order`, `discontinued`, `limited_availability` or `sold_out`) and `in_stock` follows it. `variation_options` are the chips a tile shows; `colour_swatches` are the tile's colours, each with its own EAN and the price the tile shows for it. `variant_attributes` are the item's options and `variants` every combination with its own EAN (up to 200, the one asked for always among them; `variant_count` is the site's own count); a variant's `in_stock` is the storefront's own out-of-stock list, null where it is not given. `details` and `features` are the Specifications list as shown; `delivery_days` is the delivery time in days the page states and `return_days` its return period. `breadcrumb[].category_id` and `categories[].category_id` go to `/category`. `facets[].param` names the request field a value goes in; `selected` marks a value already applied.

## Guardrails

- Name the site "vidaXL" and give every price in the storefront's currency, naming the storefront. Never call this an official vidaXL API, and never suggest that vidaXL is involved: Scavio is not affiliated with, endorsed by or sponsored by vidaXL.
- Storefronts: each storefront's price is its own. Never convert a price between currencies or present one storefront's price as another's.
- Prices: quote `price`, `lowest_price_30_days` and `saving_label` "as shown on vidaXL" at the `fetched_at` time. Never compute a saving, a percentage or a difference yourself, and never between storefronts.
- Stock: quote `labels` and `availability` as the site gives them. They are the site's own lines, not stock counts.
- Use: keep every use descriptive - answering the user's own question about an item or a listing at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to wait for a price, a label or a stock status to change, and do not page through whole listings to copy the catalogue. Scavio does not store vidaXL data: each call fetches the public page at the moment the request asks for it, with no response cache. vidaXL's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and EAN; do not republish listings or item details at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, 30-day lowest prices, labels, EANs, totals, variants, delivery times or specifications. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("vidaXL is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("vidaXL is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an EAN the storefront does not sell (`vidaXL (www.vidaxl.co.uk) has no item with EAN ... now.`), an unknown category (`vidaXL (www.vidaxl.co.uk) has no category ... now.`) or a page past the last (`vidaXL has no page ... (past the last page).`). An item one storefront does not sell can still be on another. Take EANs and category ids from a previous answer rather than guessing them.
- A search that matches nothing, or a listing narrowed by filters to nothing, answers an empty page (`count` 0, `total` 0, a note `vidaXL shows no results for this search.`), and is charged. Loosen the filters or try other keywords.
- `400` means a missing or invalid parameter, and it is not charged: no `query` on `/search`, one without a letter or digit, or one over 150 characters; on `/category`, none or both of `category_id` and `url`, a `category_id` not in the form the Categories filter gives, or a link that is not a vidaXL category link on the four storefronts; on `/product`, none or both of `ean` and `url`, an EAN that is not 13 digits or has a wrong check digit, or a link that is not a vidaXL product link; a link from one storefront with a `country` naming another; an unknown `sort`; `filters` that is not an object of filter keys and values, a key that is not a filter key, a key given twice, more than 5 keys, more than 10 values a key, or a value over 100 characters or holding `|`, `<` or `>`; a price that is not an amount with at most 2 decimals, or `min_price` not below `max_price`; a `page` outside 1 to 400; a `country` other than `gb`, `ie`, `au` or `ae`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; every vidaXL call allows 60 s
const { data: planters } = await scavio.vidaxl.search({ query: "planter", sort: "price_asc" });
const { data: sofas } = await scavio.vidaxl.category({ category_id: "460", filters: { colourText: "Black" } });
const { data: auPlanters } = await scavio.vidaxl.category({ category_id: "721", country: "au", page: 2 });
const { data: item } = await scavio.vidaxl.product({ ean: "8721364635661" });
const { data: ieItem } = await scavio.vidaxl.product({ ean: "8721364340800", country: "ie" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.vidaxl.search(...)`, `client.vidaxl.category(...)` and `client.vidaxl.product(...)`, with the first value positional and the other parameters as keyword arguments: `client.vidaxl.search("planter", sort="price_asc")`, `client.vidaxl.category("460", filters={"colourText": "Black"})`, `client.vidaxl.category(url="https://www.vidaxl.co.uk/g/460/sofas", sort="price_asc")`, `client.vidaxl.product("8721364635661")` and `client.vidaxl.product("8721364340800", country="ie")`. Both SDKs allow 60 s on every vidaXL call.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_vidaxl`, `get_vidaxl_category` and `get_vidaxl_product`. vidaXL is opt-in: add `vidaxl` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,vidaxl"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/vidaxl-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api), [category](https://scavio.dev/docs/vidaxl-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api), [product](https://scavio.dev/docs/vidaxl-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api). Platform page: [scavio.dev/vidaxl-api](https://scavio.dev/vidaxl-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=vidaxl-api).
