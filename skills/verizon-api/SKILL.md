---
name: verizon-api
description: Verizon API for Verizon's own US online device shop (smartphones, basic phones, smartwatches, tablets, hotspots, certified pre-owned phones and accessories), www.verizon.com in USD - what a phone, smartwatch, tablet or accessory costs at Verizon today as Verizon shows it, the full retail price, the monthly device payment price with its term and down payment, and Verizon's own promotion lines as written (trade-in, bill credit, deal, buy more save more) with the buying paths they apply to (new customer, add a line, upgrade) and their line and plan conditions; for one device every SKU (color, capacity, condition) with its UPC, full retail price, monthly device payment price per term, the monthly price shown with an offer and the offer it needs, Verizon's own payment disclosure as written, in stock, units shown as available online, back-order and pre-order flags, ship date and store-pickup flag, with rating, review count, release date, specs, box contents and category path (on 2026-12-13 the smartphones category in its featured order counted 129 phones over 6 pages by Verizon's figure, Samsung 49, Apple 37, Motorola 19 and Google 17; the Samsung Galaxy Z Fold8 read a full retail price of 1,899.99 USD and a monthly device payment price of 52.77 USD for 36 months with 0 down, 4.86 stars from 1,980 reviews; its product page listed 6 SKUs in Graphite, Cream and Lavender at 256 GB and 512 GB, 1,899.99 and 2,099.99 USD full retail, terms of 12, 24, 36 and 48 months, 1,926 units shown as available for Graphite 256 GB and 6 promotion lines). Category listings, 24 products a page, in the shop's featured order, for every brand or one brand, with Verizon's total, page count and brand counts; one product by slug or link. 2 endpoints, 1 credit each; usually 3 to 25 s, allow 90 s. No keyword search, sorting, review texts, images, store stock, prepaid prices, the business shop or ordering.
version: 1.0.0
tags: verizon, verizon-api, verizon-com, verizon-shop, verizon-phones, verizon-phone-prices, verizon-device-prices, verizon-category, verizon-product-data, verizon-smartphones, verizon-iphone, verizon-galaxy, verizon-pixel, verizon-smartwatches, verizon-tablets, verizon-hotspots, verizon-accessories, verizon-certified-pre-owned, verizon-promotions, verizon-trade-in, device-payment, monthly-device-payment, full-retail-price, smartphones, phones, smartwatches, tablets, hotspots, phone-accessories, electronics, product-data, category-listing, promotions, units-available, upc, specs, us, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/verizon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=verizon-api

---

# Verizon API (verizon.com) - Phone, Smartwatch and Tablet Prices, Device Payments, Promotions

Read Verizon's own US online device shop: smartphones, basic phones, smartwatches, tablets, hotspots, certified pre-owned phones and accessories. Category listings for every brand or one brand, and one device or accessory in full with every SKU, its full retail price, its monthly device payment price per term and Verizon's own promotion lines. Both endpoints return structured JSON and cost 1 credit each.

**One shop, the United States only.** Every answer is Verizon's online shop at www.verizon.com with prices in USD. There is no country or language parameter.

Verizon is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Verizon; Scavio fetches the public page on request.

**The job this skill is for: what a phone, smartwatch, tablet, hotspot or accessory costs at Verizon today, as its full retail price and as Verizon's monthly device payment price for a term, which promotion lines Verizon shows for it and what they require, and for one device every color and capacity with its UPC, stock flags and the units shown as available online.** Category rows carry `name`, `brand`, `product_id`, `slug`, `url`, `product_type`, `default_sku_id`, `default_model`, `storage`, `colors` (each with its out-of-stock flag), `certified_pre_owned`, `all_out_of_stock`, `rating`, `review_count`, `full_retail_price`, `monthly_price`, `promotions` and `release_date`. `/product` adds every SKU in `skus` with its `device_payment` terms, the promotions' `line_requirement` and `plan_requirement`, `conditions`, `specs`, `in_the_box` and `breadcrumb`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, both endpoints.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category, brand or product, or a page past the last) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 3 to 25 s; allow 90 s.** Set a client timeout of 90 s on both endpoints, or slower calls will be cut off before they answer.
- **Two prices, each as Verizon shows it, before tax.** `full_retail_price` is the device's full retail price (`original_price`, and `discounted_price` where Verizon shows one). `monthly_price` (listing) and `device_payment` (product) are Verizon's monthly device payment price for the term shown, with its `down_payment`. They are two ways Verizon shows the price of the same device; a monthly price is never the device's price, and no plan price is included in either.
- **Promotions are Verizon's own offer lines, as written.** Each has its `text`, a `type` (`trade_in`, `bill_credit`, `deal`, `buy_more_save_more`, `featured`) and the buying paths it applies to in `for` (`new_customer`, `add_a_line`, `upgrade`); on `/product` also the `line_requirement` and `plan_requirement` Verizon states. `offer_monthly_price` is the monthly price Verizon shows with the `offer` it names, for the buying paths in `offer_for`. Savings are never computed.
- **No keyword search and no sorting.** Browse by category (`smartphones`, `basic-phones`, `connected-smartwatches`, `tablets`, `internet-devices`, `certified-pre-owned`, `accessories` or an accessory category such as `phone-cases`), narrowed to one `brand` if you like; the listing is in the shop's featured order.
- **24 products a page.** A category answers one page of up to 24 products; `page` runs 1 to 100. `total` is Verizon's own count for the category and brand, with `pages` and `has_next_page` from it, and `facets.brands` gives each brand with its count. A page past the last is a charged `404`; a category with no products answers `total` 0 with no items.

Not available: keyword search, sorting, review texts, images, store stock, prepaid prices, the business shop, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `best-buy-product-data` for Best Buy, `microsoft-store-api` for the Microsoft Store, `dell-api` for Dell, `hp-store-api` for the HP Store, `target-product-data` for Target and `walmart-product-data` for Walmart.

## When to trigger

Use this skill when the user asks to:
- List a Verizon shop category (smartphones, basic phones, smartwatches, tablets, hotspots, certified pre-owned phones, accessories or an accessory category such as phone cases, chargers or audio) with each product's full retail price, monthly device payment price and term, promotion lines, colors, rating and review count
- Narrow a Verizon category to one brand (Apple, Samsung, Google, Motorola, OtterBox and others the category lists) and see how many products each brand has
- Read one Verizon device or accessory by its slug or link: every color and capacity with its UPC, full retail price, monthly device payment price for each term, the monthly price shown with an offer, Verizon's payment disclosure, in-stock, back-order and pre-order flags, ship date and the units shown as available online
- Read the promotion lines Verizon shows for a device, the buying paths they apply to (new customer, add a line, upgrade) and the line and plan conditions Verizon states
- Read a device's specs, box contents, release date, rating and review count as Verizon shows them

Do not use it for a keyword search, sorting, review texts, images, store stock, prepaid prices, plan prices, the business shop, or to sign in, add to a cart or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=verizon-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=verizon-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Verizon call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Both endpoints: usually 3 to 25 s; allow 90 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/verizon/category` | One page of a Verizon shop category by its name or link (e.g. `smartphones`, `connected-smartwatches`, `tablets`, `phone-cases`), for every brand or one `brand`, in the shop's featured order: each product's name, brand, product id, slug, link, default SKU and model, storage, colors with their out-of-stock flags, certified pre-owned flag, rating, review count, full retail price, monthly device payment price with its term and down payment, Verizon's promotion lines with their type and buying paths, and release date, with Verizon's total, page count and every brand with its count | 1 |
| `POST /api/v1/verizon/product` | One device or accessory by its slug or link: name, brand, category, operating system, certified pre-owned, coming soon and out-of-stock flags, rating, review count, release date, Verizon's promotion lines with their buying paths and line and plan conditions, and every SKU (color, capacity, condition) with its UPC, full retail price, monthly device payment price per term with the down payment, the monthly price shown with an offer and the offer it needs, Verizon's payment disclosure as written, in-stock flag, units shown as available online, back-order and pre-order flags, ship date and store-pickup flag; plus box contents, specs and the category path | 1 |

## Workflow

1. **Pick a category.** `/category` with `category` set to `smartphones`, `basic-phones`, `connected-smartwatches`, `tablets`, `internet-devices` (hotspots), `certified-pre-owned`, `accessories` (every accessory) or an accessory category such as `phone-cases`, `audio`, `chargers` or `screen-protectors`, or a Verizon category link.
2. **Narrow to a brand.** `brand` takes a value from `facets.brands[].value` (e.g. `apple`, `samsung`, `google`, `motorola`, `otterbox`). Leave it out for every brand.
3. **Page.** `page` for further pages while `has_next_page` is true (24 products a page).
4. **Read a product.** `/product` with `slug` set to an item's `slug` (e.g. `smartphones/samsung-galaxy-z-fold8`), or `url` set to its `url`, for every SKU with its device payment terms, the promotions' conditions, specs and box contents.
5. **Answer.** Quote the full retail price and the monthly device payment price (with its term and down payment) as Verizon shows them, in USD and before tax; give promotion lines as Verizon's own text with the buying paths and conditions it names; give stock flags and `units_available` as shown at that moment; add the `fetched_at` time.

## Parameters

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category as the shop's links name it: `smartphones`, `basic-phones`, `connected-smartwatches`, `tablets`, `internet-devices`, `certified-pre-owned`, `accessories`, or an accessory category such as `phone-cases`, `audio`, `chargers` or `screen-protectors`; short names such as `phones`, `smartwatches` and `hotspots` work too. Or a Verizon category link such as `https://www.verizon.com/smartphones/apple/` (its brand and page are read from the link) |
| `brand` | One brand as `facets.brands[].value` gives it (e.g. `apple`, `samsung`, `google`, `motorola`, `otterbox`). Leave it out for every brand. Not with a category link that already names a brand |
| `page` | Page number, 1 (default) to 100; 24 products a page |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `slug` | A product as `items[].slug` gives it: its category and name, e.g. `smartphones/samsung-galaxy-z-fold8`, `tablets/apple-ipad-a16` or `products/apple-airpods-5`. Send `slug` or `url` |
| `url` | A Verizon product link as `items[].url` gives it, e.g. `https://www.verizon.com/smartphones/samsung-galaxy-z-fold8/` |

Send names and links as strings; `page` can also be a number.

## Examples

Both captured on 2026-12-13 in Verizon's US shop (USD). Some rows and some fields are left out.

### Category

`/category` with `{"category": "smartphones"}`: `name` "Smartphones", `page` 1, `pages` 6, `per_page` 24, `total` 129, `count` 24, `has_next_page` true, and `facets.brands` Samsung (`samsung`, 49), Apple (`apple`, 37), Motorola (`motorola`, 19), Google (`google`, 17), Kyocera (3) and four brands with 1 each. One row, as shown by Verizon (promotions shortened):

```json
{
  "name": "Samsung Galaxy Z Fold8",
  "brand": "Samsung",
  "product_id": "dev21415577",
  "slug": "smartphones/samsung-galaxy-z-fold8",
  "url": "https://www.verizon.com/smartphones/samsung-galaxy-z-fold8/",
  "product_type": "device",
  "default_sku_id": "sku6049305",
  "default_model": "SMF971ULVV",
  "storage": "256 GB",
  "colors": [
    {"name": "Lavender", "out_of_stock": false},
    {"name": "Graphite", "out_of_stock": false},
    {"name": "Cream", "out_of_stock": false}
  ],
  "certified_pre_owned": false,
  "all_out_of_stock": false,
  "rating": 4.86,
  "review_count": 1980,
  "full_retail_price": {"original_price": 1899.99, "discounted_price": null},
  "monthly_price": {"price": 52.77, "discounted_price": null, "term_months": 36, "down_payment": 0},
  "promotions": [
    {"text": "Trade in and save up to $1200. New line req'd.", "type": "trade_in", "for": ["new_customer"]},
    {"text": "Save $1020. New line req'd.", "type": "bill_credit", "for": ["new_customer", "add_a_line"]},
    {"text": "Save $1020. Upgrade req'd.", "type": "bill_credit", "for": ["upgrade"]},
    {"text": "Save $460.", "type": "deal", "for": ["new_customer", "add_a_line", "upgrade"]}
  ],
  "release_date": "2026-07-22"
}
```

Report it as "Verizon counts 129 smartphones (6 pages of 24) in its featured order, Samsung 49, Apple 37, Motorola 19 and Google 17 by Verizon's count. The Samsung Galaxy Z Fold8 (256 GB) shows a full retail price of 1,899.99 USD, or a monthly device payment price of 52.77 USD for 36 months with 0 down, 4.86 stars from 1,980 reviews; Verizon's promotion lines include Save $1020. New line req'd. (new customer, add a line)". On the same page the Apple iPhone 18 Pro showed 1,199.99 USD full retail or 33.33 USD a month for 36 months, and the Samsung Galaxy A17 5G 269.99 USD or 7.49 USD a month.

### Product

`/product` with `{"slug": "smartphones/samsung-galaxy-z-fold8"}` (one of 6 SKUs, one of 4 terms, 2 of 6 promotions; specs, box contents and the notes left out):

```json
{
  "store": "Verizon",
  "country": "us",
  "currency": "USD",
  "site": "www.verizon.com",
  "product_id": "dev21415577",
  "name": "Samsung Galaxy Z Fold8",
  "display_name": "Galaxy Z Fold8",
  "brand": "Samsung",
  "category": "Smartphones",
  "slug": "smartphones/samsung-galaxy-z-fold8",
  "url": "https://www.verizon.com/smartphones/samsung-galaxy-z-fold8/",
  "operating_system": "Android",
  "certified_pre_owned": false,
  "coming_soon": false,
  "out_of_stock": false,
  "rating": 4.8,
  "review_count": 2856,
  "release_date": "2026-07-22",
  "default_sku_id": "sku6049305",
  "conditions": [],
  "promotions": [
    {"text": "Save $1020. New line req'd.", "type": "bill_credit", "for": ["new_customer", "add_a_line"], "line_requirement": "New line req'd.", "plan_requirement": "Unlimited Ultimate plan required."},
    {"text": "Save $460.", "type": "deal", "for": ["new_customer", "add_a_line", "upgrade"], "line_requirement": null, "plan_requirement": "Simplicity Plan required."}
  ],
  "skus": [
    {
      "sku_id": "sku6049309",
      "model": "SMF971UZKV",
      "name": "Samsung Galaxy Z Fold8 256GB in Graphite",
      "color": "Graphite",
      "capacity": "256 GB",
      "condition": null,
      "upc": "198957397813",
      "in_stock": true,
      "units_available": 1926,
      "backorder": false,
      "preorder": false,
      "ship_date": null,
      "coming_soon": false,
      "store_pickup_eligible": true,
      "full_retail_price": {"original_price": 1899.99, "discounted_price": null},
      "device_payment": [
        {"term_months": 36, "monthly_price": 52.77, "down_payment": 0, "offer_monthly_price": 24.44, "offer": "Save $1020. Upgrade req'd.", "offer_for": ["upgrade"]}
      ],
      "default_term_months": 36
    }
  ],
  "breadcrumb": [
    {"name": "Home", "url": "https://www.verizon.com/"},
    {"name": "Smartphones", "url": "https://www.verizon.com/smartphones/"},
    {"name": "Samsung", "url": "https://www.verizon.com/smartphones/samsung/"}
  ]
}
```

Report it as "The Samsung Galaxy Z Fold8 at Verizon, 256 GB in Graphite (UPC 198957397813): full retail price 1,899.99 USD, or a monthly device payment price of 52.77 USD for 36 months with 0 down, as shown by Verizon before tax; Verizon shows 24.44 USD a month with the offer Save $1020. Upgrade req'd. (upgrade, Unlimited Ultimate plan required); in stock with 1,926 units shown as available online; 4.8 stars from 2,856 reviews". The captured page listed 6 SKUs (Graphite, Cream and Lavender at 256 GB for 1,899.99 USD and at 512 GB for 2,099.99 USD full retail) and terms of 12, 24, 36 and 48 months (158.33, 79.16, 52.77 and 39.58 USD a month for the 256 GB SKU).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def verizon(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/verizon/{endpoint}", headers=HEADERS, json=body, timeout=90)
    if r.status_code in (502, 503):
        # not charged: the shop is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. A category, every brand (1 credit; usually 3 to 25 s, allow 90 s)
c = verizon("category", {"category": "smartphones"})["data"]
print(c["total"], c["pages"], c["has_next_page"], [(b["value"], b["count"]) for b in c["facets"]["brands"]])
for i in c["items"][:5]:
    m = i["monthly_price"] or {}
    print(i["name"], i["full_retail_price"]["original_price"], m.get("price"), m.get("term_months"))

# 2. One brand, page 2 (1 credit)
a = verizon("category", {"category": "smartphones", "brand": "apple", "page": 2})["data"]
print(a["total"], a["count"])

# 3. One device: every SKU with its terms and stock flags (1 credit)
p = verizon("product", {"slug": c["items"][0]["slug"]})["data"]
for s in p["skus"]:
    print(s["color"], s["capacity"], s["full_retail_price"]["original_price"], s["in_stock"], s["units_available"])
    for t in s["device_payment"]:
        print("  ", t["term_months"], t["monthly_price"], t["down_payment"], t["offer_monthly_price"], t["offer"])
print([(x["text"], x["for"], x["plan_requirement"]) for x in p["promotions"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Verizon"), `country` ("us"), `currency` ("USD"), `site` ("www.verizon.com") and `notes` that restate the limits.

- **category** - `store`, `country`, `currency`, `site`, `category`, `brand`, `name`, `url`, `page`, `pages`, `per_page`, `total`, `count`, `has_next_page`, `items` [{`name`, `brand`, `product_id`, `slug`, `url`, `product_type`, `default_sku_id`, `default_model`, `storage`, `colors` [{`name`, `out_of_stock`}], `certified_pre_owned`, `all_out_of_stock`, `rating`, `review_count`, `full_retail_price` {`original_price`, `discounted_price`}, `monthly_price` {`price`, `discounted_price`, `term_months`, `down_payment`}, `promotions` [{`text`, `type`, `for`}], `release_date`}], `facets` {`brands` [{`name`, `value`, `count`}]}, `notes`.
- **product** - `store`, `country`, `currency`, `site`, `product_id`, `name`, `display_name`, `brand`, `category`, `slug`, `url`, `operating_system`, `certified_pre_owned`, `coming_soon`, `out_of_stock`, `rating`, `review_count`, `release_date`, `default_sku_id`, `conditions` [{`name`, `description`}], `promotions` [{`text`, `type`, `for`, `line_requirement`, `plan_requirement`}], `skus` [{`sku_id`, `model`, `name`, `color`, `capacity`, `condition`, `upc`, `in_stock`, `units_available`, `backorder`, `preorder`, `ship_date`, `coming_soon`, `store_pickup_eligible`, `full_retail_price` {`original_price`, `discounted_price`}, `device_payment` [{`term_months`, `monthly_price`, `down_payment`, `offer_monthly_price`, `offer`, `offer_for`, `terms_text`}], `default_term_months`}], `in_the_box`, `specs`, `breadcrumb` [{`name`, `url`}], `notes`.

Prices are numbers in USD, before tax. `full_retail_price.discounted_price` is null unless Verizon shows a discounted full retail price. `monthly_price` is null where the listing shows no monthly price (accessories show none). `promotions` on a listing row are the promotion badges Verizon shows on the listing; on `/product` they are the offer lines shown for the default SKU (`default_sku_id`), and each SKU's own term offer is in its `device_payment`. `terms_text` is Verizon's own payment disclosure as written. `units_available` is the shop's own available quantity for online orders, only where it shows the SKU in stock (null otherwise); `store_pickup_eligible` is the shop's flag, not store stock. `conditions` lists the conditions Verizon names for a certified pre-owned device (empty when none is shown). `specs` is Verizon's own spec table, grouped by section. `rating` and `review_count` are Verizon's own and can differ between a listing and the product page.

## Guardrails

- Name the shop "Verizon" and give every price in USD, before tax. Never call this an official Verizon API, and never suggest that Verizon is involved: Scavio is not affiliated with, endorsed by or sponsored by Verizon.
- Prices: say "full retail price" and "monthly device payment price" (with its term and down payment), each "as shown by Verizon" at the `fetched_at` time. Never call a monthly price or an offer monthly price the device's price, never compute a saving or a total, and never add a plan price. Never compare carriers.
- Promotions: quote `text`, `line_requirement` and `plan_requirement` as Verizon writes them, with the buying paths in `for` (new customer, add a line, upgrade). Never restate an offer as a price the device costs.
- Stock: quote `in_stock`, `backorder`, `preorder`, `ship_date` and `units_available` as shown at that moment ("Verizon shows 1,926 units as available online"). Never predict when a SKU will be in stock or how long its units will last.
- Use: keep every use descriptive - answering the user's own question about a device, its prices, its promotions or its stock flags at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a SKU to come back in stock or a price or offer to change. Scavio does not store Verizon data: each call fetches the public page at the moment the request asks for it, with no response cache. Verizon's own website terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name, slug and SKU; do not republish specs, disclosures or promotion text at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, terms, offers, ids, UPCs, stock flags, units, ratings or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Verizon's shop is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Verizon's shop is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the shop does not have (`Verizon's shop has no category ... now.`), a brand the category does not list (`Verizon's shop has no ... for brand ... now.`), a page past the last (`Verizon's shop has no page ... for ... (past the last page).`) or a product it does not list (`Verizon's shop has no product ... now.`). Take categories, brands, slugs and links from a previous answer rather than guessing them, and stay within `pages`.
- A category with no products answers `total` 0 with no items and a note, and is charged.
- `400` means a missing or invalid parameter, and it is not charged: a `category` that is not a category name or a Verizon category link; a brand both in a category link and as `brand`; a `brand` that is not a brand value; a `page` outside 1 to 100; a missing `slug` and `url`, or a `url` or `slug` that is not a Verizon product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=verizon-api).
- Allow a client timeout of 90 s on both endpoints before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 90 s
const { data: phones } = await scavio.verizon.category({ category: "smartphones" });
const { data: apple } = await scavio.verizon.category({ category: "smartphones", brand: "apple", page: 2 });
const { data: cases } = await scavio.verizon.category({ category: "phone-cases", brand: "otterbox" });
const { data: product } = await scavio.verizon.product({ slug: "smartphones/samsung-galaxy-z-fold8" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.verizon.category(...)` and `client.verizon.product(...)`, with the same parameter names as keyword arguments: `client.verizon.category("smartphones")`, `client.verizon.category("smartphones", brand="apple", page=2)`, `client.verizon.product("smartphones/samsung-galaxy-z-fold8")` or `client.verizon.product(url="https://www.verizon.com/smartphones/samsung-galaxy-z-fold8/")`. Both SDKs allow 90 s on these calls.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `get_verizon_category` and `get_verizon_product`. Verizon is opt-in: add `verizon` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 90 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,verizon"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/verizon-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=verizon-api), [product](https://scavio.dev/docs/verizon-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=verizon-api). Platform page: [scavio.dev/verizon-api](https://scavio.dev/verizon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=verizon-api).
