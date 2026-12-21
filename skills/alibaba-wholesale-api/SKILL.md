---
name: alibaba-wholesale-api
description: Alibaba.com API for Alibaba.com (the global B2B marketplace where buyers source from manufacturers and wholesale suppliers) - what a product costs per unit at each quantity tier, its minimum order quantity, the lead time per quantity band, the sample price, every variant with its stock and ships-from country, and the supplier's business metrics (years on the platform, verification, rating, response time, on-time delivery, reorder and dispute rates against the industry average), as alibaba.com shows them to a visitor who is not signed in (on 2026-12-02 the search "led strip lights" matched 311,878 products; an IP67 COB LED strip from a 15-year Shenzhen manufacturer read $1.80 a meter from 5 meters, $1.60 from 500 and $1.45 from 1,000, MOQ 5 meters, 25 days lead time up to 5,000 meters, 38,319 sold; that supplier's dispute rate read 0.3% against an industry average of 3.6%) with product search (48 a page, filters for supplier country, Trade Assurance, verified suppliers, price, MOQ, rating, samples and delivery date), one product in full, the shipping line a US buyer sees for a product, about 100 related products, supplier search, one supplier's company profile, a supplier's product list, category listings with subcategories and search suggestions, plus the buying-request (RFQ) board for sourcing leads, listing open requests for quotation with the quantity, delivery country, when posted, quotes left and buyer badges, and one request in full with its specifications and details (on 2026-12-21 the search "led strip" matched 105 open requests shipping to the US; the newest asked for 2 meters of a 5V side-bending LED strip, 9 quotes left). Display currency (10) and display language (English plus 15) over one global catalogue; category, shipping and related are USD only and shipping is US only. 11 endpoints, 1 credit each. Buyer names and contact details are never returned. No review text, top-ranking or deals pages, or image search.
version: 1.1.1
tags: alibaba, alibaba-com, alibaba-api, alibaba-wholesale, alibaba-suppliers, alibaba-supplier-search, alibaba-product-search, alibaba-moq, alibaba-price-tiers, alibaba-categories, alibaba-rfq, alibaba-buying-requests, alibaba-shipping, alibaba-related-products, b2b-marketplace, wholesale, wholesale-prices, bulk-prices, quantity-pricing, price-tiers, moq, minimum-order-quantity, lead-time, sample-price, fob, manufacturers, factories, trading-companies, supplier-discovery, supplier-vetting, product-sourcing, sourcing, procurement, rfq, buying-requests, request-for-quotation, sourcing-leads, buyer-leads, b2b-leads, shipping-cost, shipping-estimate, related-products, similar-products, trade-assurance, verified-supplier, ships-from, china, usd, eur, gbp, product-data, price-monitoring, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/alibaba-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api
---

# Alibaba.com API - B2B Wholesale Products, Quantity Price Tiers, MOQ, Suppliers, RFQ

Read Alibaba.com (the global B2B marketplace where buyers source from manufacturers and wholesale suppliers): product search, one product in full with its quantity price tiers, the shipping line a US buyer sees for a product, its related products, supplier search, one supplier's company profile, a supplier's product list, category listings, search suggestions, and the buying-request (RFQ) board where buyers ask suppliers for quotes. All 11 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: a price is a quote per quantity, not one number.** A product carries `price.type` tiers (a unit price per quantity band: `min_quantity` to `max_quantity`, null meaning "and above") or range (a min-max unit price), next to `moq` (the minimum order quantity), `order_multiple` (the quantity must be a multiple of it; 1 means any), `lead_times` (days to ship per quantity band) and `trade_price_type` (e.g. FOB). Measured 2026-12-02: an IP67 COB LED strip read $1.80 a meter for 5-495 meters, $1.60 for 500-995 and $1.45 from 1,000, MOQ 5, ordered in multiples of 5, 25 days lead time up to 5,000 meters. Always quote the quantity band with the price.

Five limits shape every answer, so say them plainly:
- **One catalogue, display currency and language.** Suppliers set prices in USD; `currency` (USD, EUR, GBP, CAD, AUD, BRL, INR, JPY, KRW, MXN) converts them for display on search and product, and every `*_usd` field on product keeps the supplier's USD price. `language` (en plus es, fr, de, pt, it, ru, ja, ko, ar, tr, vi, th, id, he, nl) translates titles, spec names and units of the same listings. These are display settings, not separate markets.
- **Category, shipping and related are USD only.** `/category`, `/shipping` and `/related` answer in USD and take no `currency` or `language`. `/shipping` is the line a buyer in the United States sees; no other destination is offered.
- **Supplier data is business data.** Company name, location, years, verification, ratings and performance metrics are returned; no contact person, email or phone is.
- **Buying requests carry no buyer identity.** A request returns what the buyer asks for (product, quantity, delivery country, specifications, details) and the site's buyer badges; the buyer's name and profile are never returned, phone numbers and email addresses typed into a request are removed, and attachments are only counted.
- **Credits.** Every call costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Alibaba.com offers partner APIs that need registration and approval. This skill reads the public pages on request instead, with no account.

See also: `aliexpress-product-data` for AliExpress retail listings, `1688-api` for 1688.com (Alibaba's China domestic wholesale marketplace, in CNY).

## When to trigger

Use this skill when the user asks to:
- Find suppliers or manufacturers for a product on Alibaba.com, filtered by country, Trade Assurance, verified status, rating, price or MOQ
- Read a product's quantity price tiers, MOQ, lead time per quantity band, sample price and variants with stock
- Compare unit prices across suppliers for the same product at a given order quantity
- Check a supplier before ordering: years on the platform, verification, rating, response time, on-time dispatch, dispute and reorder rates against the industry average, main markets
- List one supplier's products, or browse an Alibaba.com category and its subcategories
- Get Alibaba.com's search suggestions for a product term
- Find sourcing leads: open buying requests (RFQs) where buyers ask suppliers to quote, by product words, delivery country and how recently they were posted, newest first
- Read one buying request in full: quantity, ship-to country, quotes left and received, the buyer's specifications and full description
- See what shipping a product to the United States looks like: method, fee, free shipping and the delivery window
- Find similar or alternative products to one product (about 100 recommendations with price and MOQ)

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Alibaba.com call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/alibaba/search` | Product search, 48 a page (up to 100 pages): unit price or range, promo price, MOQ, sponsored flag, sold count, certifications and the supplier summary, plus category, supplier-country and delivery-date facets | 1 |
| `POST /api/v1/alibaba/product` | One product in full by id or link: quantity price tiers, MOQ, order multiple, lead times, sample price, variants with stock and ships-from, specs, certifications, rating and the supplier's business metrics | 1 |
| `POST /api/v1/alibaba/suppliers` | Supplier search (manufacturers and trading companies), 20 a page, with years, verification, rating, response time, revenue band, main products and sample products | 1 |
| `POST /api/v1/alibaba/supplier` | One supplier's company profile: location, business type, verification, rating, 12-month performance against the industry average, main markets, capabilities and certifications | 1 |
| `POST /api/v1/alibaba/supplier-products` | One supplier's product list, 16 a page, most recently updated first, with the shop's own product groups | 1 |
| `POST /api/v1/alibaba/category` | One category's products, 40 a page, with its breadcrumb and subcategories (USD only) | 1 |
| `POST /api/v1/alibaba/suggestions` | Up to 10 search suggestions for the start of a query | 1 |
| `POST /api/v1/alibaba/shipping` | One product's shipping line as a US buyer sees it: method, fee, free shipping, delivery window and whether it is a guaranteed date or a transit time (US only) | 1 |
| `POST /api/v1/alibaba/related` | About 100 products Alibaba.com recommends on a product's page: title, image, price, MOQ and badge (no product id or link) | 1 |
| `POST /api/v1/alibaba/buying-requests` | Open buying requests (RFQs), 20 a page (up to 100 pages): title, quantity, delivery country, when posted, quotes left, attachments flag and buyer badges | 1 |
| `POST /api/v1/alibaba/buying-request` | One buying request in full: category path, quantity, ship-to country, posted date, quotes left and received, specifications, the full details text and an attachment count | 1 |

## Workflow

1. **Find products.** `/search` with `query` (and filters). Each item carries `product_id` and a `supplier` summary with its `shop_host`. Use `facets.categories[].id` as `category_id` to narrow, and `facets.supplier_countries[].code` as `supplier_country`.
2. **Read one in full.** `/product` with `product_id` (or a product `url`) for the tiers, MOQ, lead times, sample, variants with stock, specs and supplier metrics.
3. **Check the supplier.** `/supplier` with the item's `supplier.shop_host` (or `supplier.subdomain`) for the company profile; `/supplier-products` for its full product list.
4. **Or start from suppliers.** `/suppliers` with `query` lists companies with a few sample products each.
5. **Browse.** `/category` with a category slug_id (e.g. `Lights-Lighting_39`) or numeric id; walk `subcategories[].category` for the tree.
6. **US shipping and alternatives.** `/shipping` with a `product_id` for the shipping line a US buyer sees; `/related` with the same `product_id` for about 100 similar products. Related cards carry no product id: `/search` a title to open one.
7. **Find sourcing leads.** `/buying-requests` (optional `query`, `country`, `posted_within`, `sort: newest`) lists open requests for quotation. Pass an item's `buying_request_id` (or `url`) to `/buying-request` for the specifications and the buyer's full description. A supplier answers a request by quoting on Alibaba.com at the request's `url`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, suppliers (required) | Search words, 1-120 characters (letters, digits, spaces and - ' & + .), e.g. `led strip lights` |
| `query` | suggestions (required) | The start of a search, 1-100 characters, e.g. `led str` |
| `language` | search, product | Display language: en (default), es, fr, de, pt, it, ru, ja, ko, ar, tr, vi, th, id, he, nl |
| `currency` | search, product | Display currency: USD (default), EUR, GBP, CAD, AUD, BRL, INR, JPY, KRW, MXN |
| `page` | search, suppliers, supplier-products, category, buying-requests | 1-100; `total_pages` says how deep the list goes |
| `sort` | search | `relevance` (default), `orders` (most ordered in the last 180 days) or `response_rate` (the supplier's response rate) |
| `supplier_country` | search, suppliers | Supplier location, a two-letter code (CN, IN, VN, US, ...) |
| `trade_assurance` | search | `true`: suppliers offering Trade Assurance only |
| `verified_supplier` | search | `true`: Verified Suppliers only (credentials inspected by a third-party company) |
| `price_min` / `price_max` | search | Unit price range, in the display currency |
| `moq_max` | search | Highest minimum order quantity |
| `category_id` | search | Limit to a category (`facets.categories[].id` or a category's `category_id`) |
| `min_review_score` | search | Lowest supplier store rating: 4, 4.5 or 5 |
| `sample_available` | search | `true`: products offered as a (paid) sample order |
| `delivery_by` | search | Guaranteed delivery by a date: an id from `facets.delivery_by` |
| `product_id` | product, shipping, related | The numeric product id (`items[].product_id`, e.g. `11000028381310`). Send `product_id` or `url`, not both |
| `url` | product, shipping, related | A product link on alibaba.com (any language host), instead of `product_id` |
| `query` | buying-requests | Optional search words in the requests, 1-120 characters (letters, digits, spaces and - ' & + .), e.g. `led strip`. Leave out for every open request |
| `country` | buying-requests | Only requests shipping to this country, a two-letter code (US, GB, DE, AE, ...) |
| `posted_within` | buying-requests | Only requests posted in the last `1h`, `3h`, `12h`, `24h`, `3d` or `7d` |
| `sort` | buying-requests | `relevance` (default) or `newest` |
| `buying_request_id` | buying-request | `items[].buying_request_id` from buying-requests (starts with `ID1`). Send `buying_request_id` or `url`, not both |
| `url` | buying-request | The request's link (`items[].url`, `sourcing.alibaba.com/rfq_detail.htm?p=ID1...`), instead of `buying_request_id` |
| `supplier` | supplier, supplier-products (required) | The supplier's `shop_host` (e.g. `coxo.en.alibaba.com`), its shop name (`subdomain`, e.g. `coxo`) or a link on the shop |
| `category` | category (required) | A category slug_id (`Lights-Lighting_39`, as `subcategories[].category` gives it), its numeric id (`39`) or a category link |

## Examples

### One product's price tiers

Request `{"product_id": "11000028381310"}` (abridged):

```json
{
  "product_id": "11000028381310",
  "title": "IP67 Waterproof COB Dot Free LED Strip Dimmable 5M Roll White 6500K High Quality 5 Years Warranty Flexible Soft Linear Lighting",
  "currency": "USD",
  "trade_price_type": "FOB",
  "unit": "meter",
  "moq": 5,
  "order_multiple": 5,
  "price": {
    "type": "tiers",
    "tiers": [
      { "min_quantity": 5, "max_quantity": 495, "unit_price": 1.8, "unit_price_usd": 1.8, "text": "$1.80" },
      { "min_quantity": 500, "max_quantity": 995, "unit_price": 1.6, "unit_price_usd": 1.6, "text": "$1.60" },
      { "min_quantity": 1000, "max_quantity": null, "unit_price": 1.45, "unit_price_usd": 1.45, "text": "$1.45" }
    ],
    "range": null
  },
  "lead_times": [{ "min_quantity": 5, "max_quantity": 5000, "days": 25 }],
  "variants": { "sku_count": 3, "skus": [{ "sku_id": "11000942570555", "attributes": { "Lamp Power(W)": "10w 320 led/m", "Length": "1m (5m/roll)", "Emitting Color": "Cold White" }, "stock": [{ "ships_from": "CN", "units": null, "unlimited": true }] }] },
  "sold": { "count": 38319, "text": "38319 sold" },
  "rating": { "scope": "product", "average": 5, "review_count": 32 },
  "supplier": {
    "company_name": "Shenzhen Coxo Technology Co., Limited",
    "country": "CN",
    "years": 15,
    "business_type": "Manufacturer,Trading Company",
    "verified": true,
    "trade_assurance": true,
    "response_time": "≤2h",
    "on_time_delivery_rate": "100.0%",
    "rating": { "average": 4.8, "review_count": 86 },
    "shop_host": "coxo.en.alibaba.com"
  }
}
```

### A supplier against the industry average

`/supplier` with `{"supplier": "coxo"}`: Guangdong, China, Manufacturer and Trading Company, 15 years on the platform, verified by TüVRheinland, rating 4.8 (86 reviews), ranking "#3 top-selling supplier in Smart Strip Lights". `performance` (last 12 months, each `{value, industry_average}`): on-time dispatch 100.0% vs 93.6%, average dispatch 13.4d vs 12.8d, dispute rate 0.3% vs 3.6%, reorder rate 24.5% vs 17.8%, response time ≤2h vs 4h. `main_markets`: North America 25%, Western Europe 19%, Eastern Europe 18%.

### Search and categories

`/search` with `{"query": "led strip lights"}` matched 311,878 products (100 pages of 48); the first item, from a 3-year verified supplier in China, read $0.69-1.99 with a 1 piece MOQ. `/suppliers` with the same query listed 1,172 suppliers. `/category` with `{"category": "Lights-Lighting_39"}` held 1,118,832 products. `/suggestions` with `{"query": "led str"}` returned 10 phrases, from "led strip profile" to "led strip light outdoor".

### Sourcing leads: open buying requests

`/buying-requests` with `{"query": "led strip", "country": "US", "sort": "newest"}` matched 105 open requests (6 pages of 20). The newest (abridged):

```json
{
  "buying_request_id": "ID1VgqCSCuuC9axASlReOqEHKvKNUcFsj4BvVlRL8QKfZNZ6Q1zSzroJ9bgasHe8pcx",
  "rfq_number": "1686463446",
  "title": "5V side-bending LED strip and optional RF lighting kit",
  "description_snippet": "We’re sourcing LED lighting for an 18-inch wooden wall decoration sold in Canada.We want one continuous strip around the back of the round,about 1.22 m per unit,with a single USB-A plug.Customers ...",
  "image": "https://sc04.alicdn.com/kf/Ac56b902e6b4c4790a1622cc0b9c5e10eY.jpg_140x140.jpg",
  "quantity": { "value": 2, "unit": "Meter/Meters" },
  "delivery_country": "US",
  "posted": "6 hours before",
  "quotes_left": 9,
  "has_attachments": true,
  "buyer_badges": ["experienced_buyer", "completed_order_via_rfq", "email_confirmed", "typically_replies"],
  "url": "https://sourcing.alibaba.com/rfq_detail.htm?p=ID1VgqCSCuuC9axASlReOqEHKvKNUcFsj4BvVlRL8QKfZNZ6Q1zSzroJ9bgasHe8pcx"
}
```

`/buying-request` with that `buying_request_id` (abridged; `details` is the buyer's full description, cut here):

```json
{
  "rfq_number": "1686463446",
  "title": "5V side-bending LED strip and optional RF lighting kit",
  "category_path": [
    { "name": "Lights & Lighting", "category_id": "39" },
    { "name": "Landscape Lighting", "category_id": "100010494" },
    { "name": "LED Strips（old）", "category_id": "100010499" }
  ],
  "quantity": { "value": 2, "unit": "Meter/Meters" },
  "ship_to": "United States",
  "posted_date": "2026-12-21",
  "posted_timezone": "U.S. PST",
  "quotes_left": 9,
  "quotes_received": 1,
  "specifications": [
    { "name": "Product Name", "value": "5V side-bending LED strip and optional RF lighting kit" },
    { "name": "Category", "value": "LED Strips（old）" },
    { "name": "Quantity", "value": "2 Meter/Meters" },
    { "name": "Trade Terms", "value": "FOB" }
  ],
  "details": "We’re sourcing LED lighting for an 18-inch wooden wall decoration sold in Canada. ...",
  "attachment_count": 1
}
```

### US shipping and related products

`/shipping` with `{"product_id": "1601691744495"}`:

```json
{
  "product_id": "1601691744495",
  "url": "https://www.alibaba.com/product-detail/_1601691744495.html",
  "currency": "USD",
  "ship_to": "US",
  "method": "Standard",
  "fee": "FREE shipping",
  "free_shipping": true,
  "delivery": "Guaranteed delivery: Dec 30 - Jan 17",
  "delivery_type": "guaranteed",
  "freight_rate_only": false
}
```

`/related` with `{"product_id": "1601603779705"}` (a manual toothbrush) returned 107 recommendations; the first two:

```json
{
  "product_id": "1601603779705",
  "currency": "USD",
  "count": 107,
  "items": [
    { "title": "Manufacturer Supplier Hotel Toothbrush Customized Oem Big Head Manual Adult Manual Toothbrush With Soft Wave Bristles", "image": "https://s.alicdn.com/@sc04/kf/H3ddc974efc944363b384bf6ecf73fc1f6.jpg_220x220.jpg", "price": { "min": 0.06, "max": 0.07, "text": "$0.06-0.07" }, "moq": "20000 pieces", "badge": "Easy Return" },
    { "title": "Custom Logo Available Nanometer Toothbrush Collection Hot Sale Manual Toothbrushes Portable Hotel Plastic Builds Toothbrush", "image": "https://s.alicdn.com/@sc04/kf/H95ce110a2ade420284edfac12a34e87a9.jpg_220x220.jpg", "price": { "min": 0.11, "max": 0.11, "text": "$0.11" }, "moq": "30000 pieces", "badge": "Easy Return" }
  ]
}
```

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def alibaba(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/alibaba/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Verified suppliers in China with Trade Assurance, MOQ at most 100 (1 credit)
res = alibaba("search", {"query": "led strip lights", "supplier_country": "CN",
                         "verified_supplier": True, "trade_assurance": True, "moq_max": 100})["data"]
print(res["total"], [(it["product_id"], it["price_text"], (it["moq"] or {}).get("text")) for it in res["items"][:3]])

# 2. One product's tiers, priced in EUR (1 credit)
p = alibaba("product", {"product_id": res["items"][0]["product_id"], "currency": "EUR"})["data"]
for t in (p["price"]["tiers"] or []):
    print(t["min_quantity"], t["max_quantity"], t["unit_price"], p["currency"], "| USD", t["unit_price_usd"])

# 3. Its supplier's profile (1 credit)
s = alibaba("supplier", {"supplier": p["supplier"]["shop_host"]})["data"]
print(s["company_name"], s["years_on_platform"], (s["performance"] or {}).get("dispute_rate"))

# 4. The product's shipping line for a US buyer (1 credit)
ship = alibaba("shipping", {"product_id": p["product_id"]})["data"]
print(ship["method"], ship["fee"], ship["delivery"], ship["freight_rate_only"])

# 5. Sourcing leads: open buying requests shipping to the US, newest first (1 credit)
rfqs = alibaba("buying-requests", {"query": "led strip", "country": "US", "sort": "newest"})["data"]
for r in rfqs["items"][:3]:
    print(r["rfq_number"], r["title"], r["quantity"], r["posted"], r["quotes_left"])

# 6. One request in full (1 credit)
rfq = alibaba("buying-request", {"buying_request_id": rfqs["items"][0]["buying_request_id"]})["data"]
print(rfq["ship_to"], rfq["quotes_received"], [(x["name"], x["value"]) for x in rfq["specifications"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`.

- **search** - `query`, `language`, `currency`, `sort`, `filters`, `page`, `page_size` (48), `total`, `total_pages`, `has_more`, `count`, `items[]` {`product_id`, `title`, `url`, `image`, `price` {`min`, `max`, `text`}, `price_text`, `promo_price`, `discount`, `moq` {`quantity`, `unit`, `text`}, `sponsored`, `sold` {`count`, `text`}, `delivery_estimate`, `customizable`, `certifications`, `supplier` {`company_name`, `company_id`, `country`, `years`, `verified`, `verified_pro`, `verified_by`, `certifications`, `rating`, `review_count`, `subdomain`, `shop_host`, `url`}}, `facets` {`categories[]` {`id`, `name`, `count`}, `supplier_countries[]` {`code`, `name`, `count`}, `delivery_by[]` {`id`, `label`}}.
- **product** - `language`, `currency`, `url`, `product_id`, `title`, `category_id`, `category_path[]` {`name`, `category_id`}, `trade_price_type`, `unit`, `unit_plural`, `moq`, `order_multiple`, `price` {`type`, `tiers[]` {`min_quantity`, `max_quantity`, `unit_price`, `unit_price_usd`, `promo_unit_price`, `promo_unit_price_usd`, `text`, `promo_text`}, `range` {`min`, `max`, `min_usd`, `max_usd`, `text`}}, `lead_times[]` {`min_quantity`, `max_quantity`, `days`}, `sample` {`price_min`, `price_max`, `text`, `max_quantity`, `unit`, `free`}, `variants` {`attributes[]` {`name`, `values[]` {`name`, `image`}}, `sku_count`, `skus[]` {`sku_id`, `attributes`, `stock[]` {`ships_from`, `units`, `unlimited`}, `sample_price`, `sample_price_usd`}}, `key_specs`, `specs[]` {`name`, `value`}, `media` {`images`, `videos`}, `ships_from[]` {`code`, `name`}, `sold`, `rating` {`scope` (product or store), `average`, `review_count`}, `certifications[]` {`name`, `type`, `valid`, `holder`}, `logistics` {`unit_size`, `unit_weight`}, `supplier` {`company_name`, `company_id`, `country`, `years`, `business_type`, `business_type_verified`, `verified`, `trade_assurance`, `gold_plus`, `employees`, `response_time`, `on_time_delivery_rate`, `online_revenue`, `main_markets`, `orders_6_months`, `order_amount_6_months`, `rating` {`average`, `review_count`, `dimensions[]` {`type`, `average`}}, `subdomain`, `shop_host`, `url`}.
- **suppliers** - `query`, `supplier_country`, `currency`, `page`, `page_size` (20), `total`, `total_pages`, `has_more`, `count`, `suppliers[]` {`company_name`, `company_id`, `subdomain`, `shop_host`, `url`, `years`, `verified`, `verified_pro`, `rating`, `review_count`, `response_time`, `online_revenue`, `main_products`, `floor_area`, `staff`, `capabilities`, `products[]` {`product_id`, `url`, `image`, `price`, `price_text`, `moq`, `unit`}}.
- **supplier** - `subdomain`, `shop_host`, `url`, `company_name`, `company_id`, `country`, `location`, `business_type`, `business_type_verified`, `years_on_platform`, `verified`, `verified_by`, `onsite_checked`, `trade_assurance`, `gold_supplier`, `rating`, `review_count`, `main_products`, `ranking`, `highlights`, `verified_staff`, `performance` {`rating`, `years`, `top_buyers_served`, `online_revenue`, `response_time`, `on_time_dispatch_rate`, `average_dispatch_time`, `dispute_rate`, `reorder_rate`; each {`value`, `industry_average`}}, `main_markets[]` {`name`, `share`}, `trade[]` {`label`, `value`}, `capabilities[]` {`group`, `items[]` {`label`, `value`}}, `facts[]` {`label`, `value`}, `certifications[]` {`name`, `type`, `valid`}, `company` {`established_year`, `employees`, `annual_revenue`, `response_rate`, `response_time`, `orders_6_months`, `rating`}. A shop shows either the `performance` block or the `company` block; the other is empty.
- **supplier-products** - `supplier` {`subdomain`, `shop_host`, `url`, `company_name`, `country`, `verified`, `trade_assurance`}, `currency` (as the shop page shows it; null when its mark is ambiguous), `page`, `page_size` (16), `total`, `total_pages`, `has_more`, `count`, `items[]` {`product_id`, `title`, `url`, `image`, `price`, `price_text`, `unit`, `moq`, `sold_180_days`, `orders`, `ready_to_ship`, `certifications`}, `groups[]` {`id`, `name`, `children`}.
- **category** - `category_id`, `category`, `name`, `url`, `breadcrumb[]` {`name`, `category`, `category_id`, `url`}, `subcategories[]` (same shape), `currency` (USD), `page`, `page_size` (40), `total`, `total_pages`, `has_more`, `count`, `items[]` {`product_id`, `title`, `url`, `image`, `price`, `promo_price`, `discount_percent`, `moq`, `sold`, `supplier` {`company_name`, `country`, `years`, `trade_assurance`, `rating`, `review_count`, `subdomain`, `shop_host`, `url`}}.
- **suggestions** - `query`, `count`, `suggestions` (up to 10 phrases).
- **shipping** - `product_id`, `url`, `currency` (USD), `ship_to` (US), `method` (e.g. Standard, or an ocean-freight line), `fee` (as shown, e.g. FREE shipping), `free_shipping`, `delivery` (as shown, e.g. Guaranteed delivery: Dec 30 - Jan 17, or a transit time), `delivery_type` (`guaranteed` or `transit_time`), `freight_rate_only` (true when the site shows its general sea-freight rate per kg instead of a price for this product, common on made-to-order products).
- **related** - `product_id`, `url`, `currency` (USD), `count`, `items[]` {`title`, `image`, `price` {`min`, `max`, `text`}, `moq` (text, e.g. "20000 pieces"), `badge` (e.g. Easy Return)}. No product id or link per item: the site shows none.
- **buying-requests** - `query`, `country`, `posted_within`, `sort`, `page`, `page_size` (20), `total`, `total_pages` (up to 100), `has_more`, `count`, `items[]` {`buying_request_id`, `rfq_number`, `title`, `description_snippet`, `image`, `quantity` {`value`, `unit`}, `delivery_country` (two-letter code), `posted` (as the site shows it, e.g. "6 hours before"), `quotes_left` (quotes the buyer still accepts), `has_attachments`, `buyer_badges` (the site's labels: `email_confirmed`, `experienced_buyer`, `completed_order_via_rfq`, `typically_replies`, ...), `url`}.
- **buying-request** - `buying_request_id`, `rfq_number`, `url`, `title`, `category_path[]` {`name`, `category_id`}, `quantity` {`value`, `unit`}, `ship_to` (country name), `posted_date` (YYYY-MM-DD), `posted_timezone` (as the site states it, e.g. U.S. PST), `quotes_left`, `quotes_received`, `specifications[]` {`name`, `value`} (the fields as the buyer filled them: product name, category, quantity, trade terms, target price ... as shown), `details` (the buyer's full description), `attachment_count`.

## Guardrails

- Name it "Alibaba.com (the global B2B marketplace where buyers source from manufacturers and wholesale suppliers)" on first mention.
- Prices: quote the unit price with its quantity band, the unit, `trade_price_type` and the currency, and the `fetched_at` time. A tier or range is the supplier's listed quote, not a final order price: shipping, duties and negotiation are outside it. When the display currency is not USD, `*_usd` is the supplier's own figure.
- MOQ and lead time: always state `moq` and `order_multiple` next to a price, and the lead time for the quantity asked about.
- Stock: `variants.skus[].stock` is per ships-from location; `unlimited` true means the page sets no limit, not a count.
- Ratings: `rating.scope` says whether a rating is the product's or the supplier store's; say which.
- Shipping: `fee` and `delivery` are the text a US buyer sees at `fetched_at`, not a booked freight quote; duties and taxes are outside them. When `freight_rate_only` is true, say the site shows only a general sea-freight rate and no price for this product. Say whether `delivery_type` is a guaranteed date or a transit time.
- Related products: quote a card's price and MOQ as the card shows them; to read one in full, `/search` its title and open the match with `/product`.
- Buying requests: present them as sourcing leads to quote on through Alibaba.com, at the request's `url`. Never try to identify, locate or contact a buyer outside Alibaba.com, and never piece together who a buyer is from the details text, images or badges. `posted` is relative to `fetched_at`; `posted_date` is in the timezone the site states. `quotes_left` 0 means the request takes no more quotes.
- Use: keep any use descriptive - comparing suppliers, quotes, MOQs and lead times for a sourcing decision.
- Links and content: refer to products by title and `product_id` and to suppliers by company name; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild its catalogue or supplier directory.
- Not covered: review text, top-ranking and deals pages, image search, messaging or contacting suppliers or buyers, contact persons, buyer names or profiles, posting or quoting on a buying request, attachment files, shipping to destinations other than the United States, ordering and checkout, price history.
- Terms: Scavio does not store Alibaba.com data: each call fetches the public page data at the moment the request asks for it and returns what it shows as JSON, with no response cache. Alibaba.com's terms restrict systematic retrieval of site content to compile a collection or database without written permission; read the current terms and get your own advice. This is not legal advice.
- Never fabricate prices, MOQs, lead times, shipping fees, product ids, request ids or supplier metrics. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: "send one of product_id or url"; a `language`, `currency`, `sort` or `min_review_score` value not listed; a query with unsupported characters; `page` above 100; "send one of buying_request_id or url"; a `posted_within` or buying-requests `sort` value not listed; a `buying_request_id` that does not start with `ID1`; a `url` that is not a `sourcing.alibaba.com/rfq_detail.htm?p=ID1...` link.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product id the site does not have (or no longer lists), an unknown shop name, a category id the site does not have, a buying request that does not exist or is no longer open. A search with no match answers `200` with `total` 0; a buying-requests search with no match answers `200` with `count` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api).
- `502` and `503` mean Alibaba.com data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.139.0
npm install scavio@0.138.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.alibaba.search({ query: "led strip lights", supplier_country: "CN", trade_assurance: true });
const { data: product } = await scavio.alibaba.product({ product_id: "11000028381310", currency: "EUR" });
const { data: supplier } = await scavio.alibaba.supplier({ supplier: "coxo" });
const { data: list } = await scavio.alibaba.supplierProducts({ supplier: "chishuo", page: 2 });
const { data: ship } = await scavio.alibaba.shipping({ product_id: "1601691744495" });
const { data: related } = await scavio.alibaba.related({ product_id: "1601603779705" });
const { data: rfqs } = await scavio.alibaba.buyingRequests({ query: "led strip", country: "US", sort: "newest" });
const { data: rfq } = await scavio.alibaba.buyingRequest({ buying_request_id: "ID1VgqCSCuuC9axASlReOqEHKvKNUcFsj4BvVlRL8QKfZNZ6Q1zSzroJ9bgasHe8pcx" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.alibaba.search(...)`, `product`, `suppliers`, `supplier`, `supplier_products`, `category`, `suggestions`, `shipping`, `related`, `buying_requests` and `buying_request`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 11 endpoints as tools: `search_alibaba`, `get_alibaba_product`, `search_alibaba_suppliers`, `get_alibaba_supplier`, `get_alibaba_supplier_products`, `get_alibaba_category`, `get_alibaba_search_suggestions`, `get_alibaba_shipping`, `get_alibaba_related_products`, `search_alibaba_buying_requests` and `get_alibaba_buying_request`, with the same parameter names as the REST endpoints. Alibaba.com is opt-in: add `alibaba` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.142.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,alibaba"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/alibaba-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [product](https://scavio.dev/docs/alibaba-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [suppliers](https://scavio.dev/docs/alibaba-suppliers?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [supplier](https://scavio.dev/docs/alibaba-supplier?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [supplier-products](https://scavio.dev/docs/alibaba-supplier-products?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [category](https://scavio.dev/docs/alibaba-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [suggestions](https://scavio.dev/docs/alibaba-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [shipping](https://scavio.dev/docs/alibaba-shipping?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [related](https://scavio.dev/docs/alibaba-related?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [buying-requests](https://scavio.dev/docs/alibaba-buying-requests?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api), [buying-request](https://scavio.dev/docs/alibaba-buying-request?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api). Platform page: [scavio.dev/alibaba-api](https://scavio.dev/alibaba-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=alibaba-wholesale-api).
