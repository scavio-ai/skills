---
name: hp-store-api
description: HP Store API for HP's own US online store (laptops, desktops, printers, ink and toner, monitors and accessories, business and gaming PCs), www.hp.com/us-en/shop in USD - what an HP laptop, desktop, printer, ink cartridge or monitor costs today as shown by the HP Store, the public price shown to any visitor, the struck regular price shown next to it and the store's own instant-savings line, the store's stock line as shown (In Stock, Limited Stock, Hurry, last few remaining) with its low stock, coming soon and back order flags, the available date and the units left where the store gives a figure, ready to ship or built to order, badges, rating and review count, UPC / GTIN, series, form factor, operating system, key points, the store's offers, ship date and delivery estimate, and for one product its model, warranty line, country of origin and category path (on 2026-12-13 the printers category in its recommended order counted 204 products over 5 pages by the HP Store's figure, the HP OfficeJet Pro 8125 All-in-One first at 109.99 USD beside a regular price of 179.99 with the line Save $70 instantly, In Stock; the HP Color LaserJet Pro MFP 3301fdw read 639 USD with Hurry, last few remaining and 1 unit left shown; the OfficeJet Pro 8125 product page carried UPC 199485544946, 4.2 stars from 1,029 reviews, a 1-Year Standard Warranty line and Ships in 1 business day). Category listings, 48 products a page, in the category's own order or by best selling, price, newest, rating, best deals or name, narrowed by up to 8 of the store's own filters (use, processor, screen size, sale, availability and more) with their counts, with the store's total and page count; one product by slug or link. 2 endpoints, 1 credit each; usually 5 to 45 s, allow 180 s. No keyword search, member, employee or rewards prices, full tech spec sheets, review texts, images, other countries or ordering.
version: 1.0.0
tags: hp-store, hpstore, hp-store-api, hp-com, hp-shop, hp-store-prices, hp-store-category, hp-store-product-data, hp-laptops, hp-laptop-prices, hp-desktops, hp-printers, hp-printer-prices, hp-ink, hp-toner, ink-and-toner, hp-monitors, hp-accessories, hp-omnibook, hp-envy, hp-officejet, hp-laserjet, hp-deskjet, hp-omen, laptops, desktops, printers, monitors, computers, electronics, product-data, category-listing, stock-status, units-left, instant-savings, upc, gtin, delivery-estimate, us, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/hpstore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hp-store-api

---

# HP Store API (hp.com) - Laptop, Desktop, Printer and Ink Prices, Stock Shown, Offers

Read the HP Store, HP's own US online store: laptops, desktops, printers, ink and toner, monitors and accessories, and its business and gaming ranges. Category listings with the store's own sorts and filters, and one product in full with its price, the store's stock line, offers, ship date and delivery estimate. Both endpoints return structured JSON and cost 1 credit each.

**One store, the United States only.** Every answer is the HP Store at www.hp.com/us-en/shop with prices in USD. There is no country or language parameter.

HP is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by HP; Scavio fetches the public page on request.

**The job this skill is for: what an HP laptop, desktop, printer, ink cartridge or monitor costs today at the HP Store, the regular price and instant-savings line it shows, the store's stock line for it, and for one product its ids, offers, ship date, delivery estimate and warranty line.** Category rows carry `sku`, `name`, `item_id`, `slug`, `url`, `brand`, `price`, `regular_price`, `promo_message`, the stock fields (`in_stock`, `stock_message`, `low_stock`, `units_left`, `coming_soon`, `backorder`, `available_date`), `product_type`, `badges`, `rating`, `review_count`, `upc`, `gtin`, `category`, `series`, `form_factor`, `operating_system`, `highlights`, `offers`, `ship_date`, `delivery_estimate` and `is_new`. `/product` adds `model`, `offers` with their text, `ship_message`, `warranty`, `country_of_origin` and `breadcrumb`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, both endpoints.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category or product, or a page past the last) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 5 to 45 s; allow 180 s.** Set a client timeout of 180 s on both endpoints, or slower calls will be cut off before they answer.
- **The public price shown to any visitor, before tax.** `price` is the price the HP Store shows, in USD; `regular_price` the struck price it shows next to it (null when it shows none); `promo_message` the store's own instant-savings line (e.g. Save $70 instantly). Savings are never computed. Member, employee and rewards prices are never returned.
- **The store's stock line, as shown.** `stock_message` is the store's own wording (In Stock, Limited Stock, Hurry, last few remaining), with its `in_stock`, `low_stock`, `coming_soon` and `backorder` flags and the `available_date` it gives for a back-ordered item. `units_left` is the store's own figure, which it gives on some low-stock items only (null otherwise). They are as shown at the moment of the call.
- **No keyword search.** Browse by category: `laptops`, `desktops`, `printers`, `monitors`, `accessories`, `ink`, `business-solutions`, `gaming` or a narrower category such as `17-inch-laptops`, or send a category link.
- **48 products a page.** A category answers one page of up to 48 products; `page` runs 1 to 100. `total` is the HP Store's own count for the category and filters, with `pages` and `has_next_page` from it. A page past the last is a charged `404`; a category with no products for the filters answers `total` 0 with no items.

Not available: keyword search, member, employee or rewards prices, full tech spec sheets, review texts, images, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `dell-api` for Dell, `lenovo-api` for Lenovo, `asus-store-api` for the ASUS Store, `microsoft-store-api` for the Microsoft Store, `staples-ink-prices-api` for Staples and `best-buy-product-data` for Best Buy.

## When to trigger

Use this skill when the user asks to:
- List an HP Store category (laptops, desktops, printers, monitors, accessories, ink and toner, business, gaming, or a narrower one such as 17-inch laptops or printers on sale) with each product's price, regular price, instant-savings line and the store's stock line
- Sort an HP Store category by best selling, price, newest, rating, best deals or name, or keep the category's own order
- Narrow a category by the store's own filters: use (home or business), processor, memory, screen size, printer type, sale, in stock and more
- Read one HP Store product by its slug or link: price, regular price, instant-savings line, stock line, SKU, UPC / GTIN, series, model, key points, offers, ship date, delivery estimate, warranty line and country of origin
- Compare what several HP laptops, desktops, printers or monitors cost at the HP Store (one category call, or one product call each)

Do not use it for a keyword search, member or employee prices, full spec sheets, review texts, images, other countries, or to sign in, add to a cart or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=hp-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=hp-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every HP Store call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Both endpoints: usually 5 to 45 s; allow 180 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/hpstore/category` | One page of an HP Store category by its name or link (e.g. `laptops`, `printers`, `monitors`, `ink`), in the category's own order or by best selling, price, newest, rating, best deals or name, narrowed by up to 8 of the store's own filters: each product's SKU, item id, name, slug, link, price, regular price and instant-savings line as shown, the store's stock line and flags with units left where shown, ready to ship or built to order, badges, rating, review count, UPC, GTIN, series, form factor, operating system, key points, offer titles, ship date and delivery estimate, with the store's total and page count, the filters on offer with their counts and the category's sorts | 1 |
| `POST /api/v1/hpstore/product` | One product by its slug or link: SKU, item id, name, brand, price, regular price and instant-savings line as shown, the store's stock line and flags with units left where shown, the available date of a back-ordered item, ready to ship or built to order, badges, rating, review count, UPC, GTIN, category, series, model, form factor, operating system, key points, the store's offers (title and text), ship date and message, delivery estimate, warranty line, country of origin and the category path | 1 |

## Workflow

1. **Pick a category.** `/category` with `category` set to a name such as `laptops`, `desktops`, `printers`, `monitors`, `accessories`, `ink` (ink, toner and paper), `business-solutions`, `gaming` or a narrower one such as `17-inch-laptops`, or an HP Store category link.
2. **Sort and narrow.** `sort` picks the store's order (`recommended`, `best_selling`, `price_asc`, `price_desc`, `newest`, `rating`, `best_deals`, `name`); leave it out for the category's own default order. The answer's `sorts` lists the sorts this category's menu shows. `filters` takes ids from `facets[].values[].id`, e.g. `segm=Home`, `proc=Intel-Core-i7`, `Deal=Sale` or `availability=In-Stock`.
3. **Page.** `page` for further pages while `has_next_page` is true (48 products a page).
4. **Read a product.** `/product` with `slug` set to an item's `slug`, or `url` set to its `url`, for the offers with their text, ship message, warranty line, country of origin and category path.
5. **Answer.** Quote `price`, `regular_price` and `promo_message` as the HP Store shows them, in USD and before tax; give `stock_message` (and `units_left` where it is a number) as the store shows it at that moment; add the `fetched_at` time.

## Parameters

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category as the store's category links name it: `laptops`, `desktops`, `printers`, `monitors`, `accessories`, `ink` (ink, toner and paper), `business-solutions`, `gaming`, or a narrower one such as `17-inch-laptops` or `printers-on-sale`; or an HP Store category link such as `https://www.hp.com/us-en/shop/vwa/laptops/segm=Home` (its filters, sort and page are read from the link). `monitors` is the store's accessories category with the filter `subcat=Monitors` |
| `sort` | `recommended`, `best_selling`, `price_asc`, `price_desc`, `newest`, `rating`, `best_deals` or `name`: the sorts of the store's own sort menu (each category shows some of them; `sorts` in the answer lists them). Leave it out for the category's own default order (recommended on laptops, desktops and printers; best selling on accessories and ink) |
| `filters` | Up to 8 filter ids as `facets[].values[].id` gives them, as a list or joined with `&`: e.g. `segm=Home`, `proc=Intel-Core-i7`, `scrs=17-`, `Deal=Sale`, `availability=In-Stock` or `subcat=Monitors` (in accessories). Several values of one filter match any of them (one item can join them with a comma, e.g. `segm=Home,Business`); different filters must all match. With a category link, send its filters in the link or as `filters`, not both |
| `page` | Page number, 1 (default) to 100; 48 products a page |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `slug` | A product page name as `items[].slug` gives it (the part of the link after `/pdp/`, e.g. `hp-officejet-pro-8125-all-in-one-printer`). Send `slug` or `url` |
| `url` | An HP Store product link as `items[].url` gives it, e.g. `https://www.hp.com/us-en/shop/pdp/hp-officejet-pro-8125-all-in-one-printer` |

Send names, filters and links as strings; `page` can also be a number.

## Examples

Both captured on 2026-12-13 in the US store (USD). Some rows and some fields are left out.

### Category

`/category` with `{"category": "printers"}`: `name` "HP Printers", `sort` "recommended" (the category's own order), `page` 1, `pages` 5, `per_page` 48, `total` 204, `count` 48, `has_next_page` true, `sorts` recommended, best_selling, price_asc, price_desc, newest, rating and best_deals, and 16 filters, among them Sale (`Deal=Sale`), Use (`segm=Business` 112), Type (`prnttyp=Laser` 132, `prnttyp=InkJet` 28) and Product availability (`availability=In-Stock` 170, `availability=Out-of-Stock` 34). The first row and a low-stock row, as shown by the HP Store (highlights shortened):

```json
[
  {
    "sku": "C2VJ4A#B1H",
    "name": "HP OfficeJet Pro 8125 All-in-One Printer with 3 months free Instant Ink, AI-capable",
    "item_id": "3074457345622336340",
    "slug": "hp-officejet-pro-8125-all-in-one-printer",
    "url": "https://www.hp.com/us-en/shop/pdp/hp-officejet-pro-8125-all-in-one-printer",
    "brand": "HP",
    "price": 109.99,
    "regular_price": 179.99,
    "promo_message": "Save $70 instantly",
    "in_stock": true,
    "stock_message": "In Stock",
    "low_stock": false,
    "units_left": null,
    "coming_soon": false,
    "backorder": false,
    "available_date": null,
    "product_type": "ready_to_ship",
    "badges": ["Free 2-3 business day delivery!"],
    "rating": 4.2,
    "review_count": 1029,
    "upc": "199485544946",
    "gtin": "0199485544946",
    "category": "Printers",
    "series": "OfficeJet Pro",
    "highlights": ["Print up to 20 ppm, copy, scan, wireless printing", "Perfectly formatted prints with HP AI"],
    "ship_date": "Ships on Dec. 14, 26",
    "delivery_estimate": "Estimated arrival date: Wed, Dec 16 - Mon, Dec 21"
  },
  {
    "sku": "499Q5F#BGJ",
    "name": "HP Color LaserJet Pro MFP 3301fdw Wireless Printer, AI-Capable",
    "slug": "hp-color-laserjet-pro-mfp-3301fdw",
    "price": 639,
    "regular_price": null,
    "promo_message": null,
    "in_stock": true,
    "stock_message": "Hurry, last few remaining",
    "low_stock": true,
    "units_left": 1,
    "product_type": "ready_to_ship",
    "rating": 4,
    "review_count": 136,
    "series": "LaserJet Pro",
    "form_factor": "Multifunction"
  }
]
```

Report it as "The HP Store counts 204 printers (5 pages of 48), in its recommended order; first, the HP OfficeJet Pro 8125 All-in-One at 109.99 USD beside a regular price of 179.99, with the store's line Save $70 instantly, In Stock, 4.2 stars from 1,029 reviews; the HP Color LaserJet Pro MFP 3301fdw at 639 USD, shown as Hurry, last few remaining with 1 unit left shown". On the same page 31 products showed In Stock, 7 Limited Stock and 10 Hurry, last few remaining, and 23 carried a regular price; the HP DeskJet 2955 All-in-One showed 49.99 USD.

### Product

`/product` with `{"slug": "hp-officejet-pro-8125-all-in-one-printer"}` (highlights shortened, some offers and the notes left out):

```json
{
  "store": "HP Store",
  "country": "us",
  "currency": "USD",
  "site": "www.hp.com/us-en/shop",
  "sku": "C2VJ4A#B1H",
  "name": "HP OfficeJet Pro 8125 All-in-One Printer with 3 months free Instant Ink, AI-capable",
  "item_id": "3074457345622336340",
  "slug": "hp-officejet-pro-8125-all-in-one-printer",
  "url": "https://www.hp.com/us-en/shop/pdp/hp-officejet-pro-8125-all-in-one-printer",
  "brand": "HP",
  "price": 109.99,
  "regular_price": 179.99,
  "promo_message": "Save $70 instantly",
  "in_stock": true,
  "stock_message": "In Stock",
  "low_stock": false,
  "units_left": null,
  "coming_soon": false,
  "backorder": false,
  "available_date": null,
  "product_type": "ready_to_ship",
  "badges": ["Free 2-3 business day delivery!"],
  "rating": 4.2,
  "review_count": 1029,
  "upc": "199485544946",
  "gtin": "0199485544946",
  "category": "Printers",
  "series": "Printers",
  "model": "HP OfficeJet Pro 8125 All-in-One Printer",
  "form_factor": null,
  "operating_system": null,
  "highlights": ["Print up to 20 ppm, copy, scan, wireless printing", "Get 3 months FREE Instant Ink"],
  "offers": [
    {"title": "FREE Storewide Shipping", "text": "HP offers free standard shipping storewide"},
    {"title": "Free 2-3 business day delivery!", "text": null}
  ],
  "ship_date": "Ships on Dec. 14, 26",
  "ship_message": "Ships in 1 business day",
  "delivery_estimate": "Estimated arrival date: Wed, Dec 16 - Mon, Dec 21",
  "warranty": "1-Year Standard Warranty",
  "country_of_origin": "Thailand",
  "is_new": false,
  "breadcrumb": [
    {"name": "HOME", "url": "https://www.hp.com/us-en/shop"},
    {"name": "BUSINESS", "url": "https://www.hp.com/us-en/shop/cat/business-solutions"},
    {"name": "PRINTERS", "url": "https://www.hp.com/us-en/shop/mlp/printers-240508--1"},
    {"name": "HP OFFICEJET PRO", "url": "https://www.hp.com/us-en/shop/mdp/hp-officejet-pro-3074457345617827170--1"}
  ]
}
```

Report it as "The HP OfficeJet Pro 8125 All-in-One (SKU C2VJ4A#B1H, UPC 199485544946) at the HP Store: 109.99 USD as shown, before tax, beside a regular price of 179.99 with the line Save $70 instantly; In Stock, ships in 1 business day, estimated arrival Wed, Dec 16 - Mon, Dec 21; 1-Year Standard Warranty; 4.2 stars from 1,029 reviews". The captured page carried 5 offers.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def hpstore(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/hpstore/{endpoint}", headers=HEADERS, json=body, timeout=180)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. A category by price, low to high, in stock only (1 credit; usually 5 to 45 s, allow 180 s)
c = hpstore("category", {"category": "printers", "sort": "price_asc", "filters": ["availability=In-Stock"]})["data"]
print(c["total"], c["pages"], c["has_next_page"])
for i in c["items"][:5]:
    print(i["sku"], i["name"], i["price"], i["regular_price"], i["promo_message"], i["stock_message"], i["units_left"])

# 2. Laptops for home use on sale, the store's own filters (1 credit)
l = hpstore("category", {"category": "laptops", "filters": ["segm=Home", "Deal=Sale"]})["data"]
print(l["sort"], l["total"], [(f["id"], f["name"]) for f in l["facets"]][:5])

# 3. One product: price, stock line, offers, ship date (1 credit)
p = hpstore("product", {"slug": c["items"][0]["slug"]})["data"]
print(p["price"], p["regular_price"], p["promo_message"], p["stock_message"], p["ship_message"], p["warranty"])
print([o["title"] for o in p["offers"]], p["rating"], p["review_count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("HP Store"), `country` ("us"), `currency` ("USD"), `site` ("www.hp.com/us-en/shop") and `notes` that restate the limits.

- **category** - `store`, `country`, `currency`, `site`, `category`, `name`, `url`, `sort`, `filters`, `page`, `pages`, `per_page`, `total`, `count`, `has_next_page`, `items` [{`sku`, `name`, `item_id`, `slug`, `url`, `brand`, `price`, `regular_price`, `promo_message`, `in_stock`, `stock_message`, `low_stock`, `units_left`, `coming_soon`, `backorder`, `available_date`, `product_type`, `badges`, `rating`, `review_count`, `upc`, `gtin`, `category`, `series`, `form_factor`, `operating_system`, `highlights`, `offers`, `ship_date`, `delivery_estimate`, `is_new`}], `facets` [{`id`, `name`, `values` [{`id`, `name`, `count`, `selected`}]}], `sorts`, `notes`.
- **product** - `store`, `country`, `currency`, `site`, `sku`, `name`, `item_id`, `slug`, `url`, `brand`, `price`, `regular_price`, `promo_message`, `in_stock`, `stock_message`, `low_stock`, `units_left`, `coming_soon`, `backorder`, `available_date`, `product_type`, `badges`, `rating`, `review_count`, `upc`, `gtin`, `category`, `series`, `model`, `form_factor`, `operating_system`, `highlights`, `offers` [{`title`, `text`}], `ship_date`, `ship_message`, `delivery_estimate`, `warranty`, `country_of_origin`, `is_new`, `breadcrumb` [{`name`, `url`}], `notes`.

Prices are numbers in USD, before tax. `category` in a category answer is the store's own category path (e.g. `accessories-88342--1` for accessories). `product_type` is `ready_to_ship`, `customizable` (built to order), `bundle` or `third_party` (another brand sold by the HP Store). `highlights` are the key points the listing or page shows; `offers` on a listing row are the titles of the store's offers on the product, on `/product` each with its text. `ship_date`, `ship_message` and `delivery_estimate` are the store's own wording. A facet value's `count` is the store's own figure, null where it shows none. An item with `price` null had no price in the store's price list for that page (a note says so). On `/product`, if the store's stock line could not be read, `stock_message`, `low_stock`, `units_left`, `coming_soon`, `backorder` and `available_date` are null, `in_stock` is the product page's own flag, and a note says so.

## Guardrails

- Name the store "HP Store" and give every price in USD, before tax. Never call this an official HP API, and never suggest that HP is involved: Scavio is not affiliated with, endorsed by or sponsored by HP.
- Prices: every price is "as shown by the HP Store" at the `fetched_at` time, the public price shown to any visitor. Quote `regular_price` and `promo_message` only as the store shows them; never compute a saving and never call a price the lowest or a bargain. Member, employee and rewards prices are not returned and should not be guessed.
- Stock: quote `stock_message` as the store's own wording, and `units_left` only where it is a number ("the HP Store shows 1 unit left"). Never predict when an item will be in stock or how long its units will last.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its offers or its stock line at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to come back in stock or a price to change. Scavio does not store HP Store data: each call fetches the public page at the moment the request asks for it, with no response cache. HP's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name, SKU and slug; do not republish key points or offer text at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, ids, stock lines, units, offers, ratings or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The HP Store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The HP Store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the store does not have (`The HP Store has no category ... now.`), a page past the last (`The HP Store has no page ... for category ... with these filters (past the last page, or not a category).`) or a product it does not list (`The HP Store has no product ... now.`). Take category names, slugs and links from a previous answer rather than guessing them, and stay within `pages`.
- A category with no products for the filters answers `total` 0 with no items and a note, and is charged.
- `400` means a missing or invalid parameter, and it is not charged: a `category` that is not a category name or an HP Store category link; filters sent both in a category link and as `filters`; a `sort` outside the list; a `page` outside 1 to 100; a filter that is not a `facets[].values[].id`, a page number sent as a filter, or more than 8 filter ids or values; a missing `slug` and `url`, or a `url` or `slug` that is not an HP Store product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=hp-store-api).
- Allow a client timeout of 180 s on both endpoints before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 180 s
const { data: printers } = await scavio.hpstore.category({ category: "printers", sort: "price_asc" });
const { data: homeLaptops } = await scavio.hpstore.category({ category: "laptops", filters: ["segm=Home", "Deal=Sale"] });
const { data: monitors } = await scavio.hpstore.category({ category: "monitors", sort: "price_asc" });
const { data: product } = await scavio.hpstore.product({ slug: "hp-officejet-pro-8125-all-in-one-printer" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.hpstore.category(...)` and `client.hpstore.product(...)`, with the same parameter names as keyword arguments: `client.hpstore.category("printers", sort="price_asc")`, `client.hpstore.category("laptops", filters=["segm=Home", "Deal=Sale"])`, `client.hpstore.product("hp-officejet-pro-8125-all-in-one-printer")` or `client.hpstore.product(url="https://www.hp.com/us-en/shop/pdp/hp-officejet-pro-8125-all-in-one-printer")`. Both SDKs allow 180 s on these calls.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `get_hpstore_category` and `get_hpstore_product`. The HP Store is opt-in: add `hpstore` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 180 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,hpstore"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/hpstore-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=hp-store-api), [product](https://scavio.dev/docs/hpstore-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=hp-store-api). Platform page: [scavio.dev/hpstore-api](https://scavio.dev/hpstore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hp-store-api).
