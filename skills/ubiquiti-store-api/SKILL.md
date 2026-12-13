---
name: ubiquiti-store-api
description: Ubiquiti Store API for the Ubiquiti Store, Ubiquiti's own online store (UniFi Wi-Fi access points, switches, cloud gateways, cameras, door access and accessories) in ten regional stores, each in its own currency (us USD, ca CAD, uk GBP, eu EUR, jp JPY, br BRL, mx MXN, sg SGD, tw TWD, me AED) - what a UniFi access point, switch, gateway or camera costs today as shown by the Ubiquiti Store, the price, the price the store shows with its surcharges included and the surcharge types it names (e.g. Memory, Tariff), the struck regular price where it shows one, the store's own status (available, sold out, coming soon), every variant with its SKU, options, prices and status, the sold-out time and back-in-stock date as shown, the store's quantity offers, headline specs, and for one product the full spec sheet, documents, UI Care add-on prices, accessories, linked products and the other regional stores that list it (on 2026-12-13 the US search u7 pro in all-wifi matched 7 of 41 products searched, the Access Point U7 Pro first at 189 USD and 208 USD with surcharges, Memory named, single unit and 5-pack; the US all-cloud-gateways category listed 14 products in 5 sections, the Cloud Gateway Max NS sold out with a back-in-stock date of 2026-12-30 shown; the U7 Pro product page carried 59 spec lines, UI Care at 30 USD for the single unit and 150 USD for the 5-pack, 3 accessories and 9 other regional stores). Word search over the whole store or one category or section, every product of a category or section with its sections and counts, and one product by slug or link. 3 endpoints; search 2 credits for the whole store, 1 with a category; category and product 1 credit each; usually 3 to 15 s, allow 60 s. No reviews (the store has none), unit counts or store stock, required products, bundle discounts or ordering.
version: 1.0.0
tags: ubiquiti, ubiquiti-store, ubiquiti-store-api, ubiquiti-api, store-ui-com, ui-com, unifi, unifi-store, unifi-prices, unifi-access-points, unifi-switches, unifi-cloud-gateways, unifi-dream-machine, unifi-protect-cameras, unifi-access, ubiquiti-prices, ubiquiti-search, ubiquiti-category, ubiquiti-product-data, ubiquiti-specs, ubiquiti-sku, ui-care, wifi-7, access-points, network-switches, poe-switches, routers, gateways, security-cameras, door-access, networking, networking-gear, computer-hardware, electronics, product-search, product-data, category-listing, tech-specs, stock-status, multi-country, multi-currency, usd, cad, gbp, eur, jpy, brl, mxn, sgd, twd, aed, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/ubiquiti-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api

---

# Ubiquiti Store API (store.ui.com) - UniFi Access Point, Switch and Cloud Gateway Prices, Stock Status, Specs

Read the Ubiquiti Store, Ubiquiti's own online store: UniFi Wi-Fi access points, switches, cloud gateways, cameras, door access and accessories. Word search over the whole store or one category, every product of a category or section, and one product in full with its variants, spec sheet and UI Care add-on prices. All three endpoints return structured JSON; search costs 2 credits over the whole store and 1 with a category, category and product 1 credit each.

**Ten regional stores, each in its own currency.** `country` picks the store, and with it the currency and the languages on offer; each store has its own prices:

| `country` | Store | Currency | `language` |
|---|---|---|---|
| `us` (default) | United States | USD | `en` |
| `ca` | Canada | CAD | `en` |
| `uk` (`gb` is accepted) | United Kingdom | GBP | `en` |
| `eu` | Europe | EUR | `en` |
| `jp` | Japan | JPY | `ja` (default) or `en` |
| `br` | Brazil | BRL | `pt` (default) or `en` |
| `mx` | Mexico | MXN | `es` (default) or `en` |
| `sg` | Singapore | SGD | `en` |
| `tw` | Taiwan | TWD | `zh` (default) or `en` |
| `me` (`ae` is accepted) | Middle East | AED | `en` |

Product names stay as the store writes them; descriptions follow the language.

Ubiquiti and UniFi are trademarks of their owner. Scavio is not affiliated with, endorsed by or sponsored by Ubiquiti; Scavio fetches the public page on request.

**The job this skill is for: what a UniFi access point, switch, cloud gateway, camera or accessory costs today in one of the ten Ubiquiti Stores, the price with the store's surcharges as it shows it, whether each variant is available, sold out or coming soon, and for one product its full spec sheet, documents and UI Care add-on prices.** Search and category rows carry `slug`, `url`, `title`, `short_title`, `name`, `sku`, `summary`, `collection`, `category`, `subcategory`, `status`, `price`, `price_with_surcharges`, `regular_price`, `surcharge_types`, `tax_included`, `tax_rate`, `image`, `features`, `overview`, `variant_count` and `variants`. `/product` adds `description`, `key_features`, `line`, `type`, `options`, `specs`, `documents`, `datasheet`, `ui_care`, `accessories`, `linked_products`, `other_stores` and `images`.

Six limits shape every answer, so say them plainly:
- **Search 2 credits for the whole store, 1 with a category; category and product 1 credit.** A search without `category` reads every product the store lists in its seven top-level categories; with `category` it reads that category or section only. `credits_used` in the response is the truth. A not-found (`404`, such as an unknown category or product slug) and a search that matches nothing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 3 to 15 s; allow 60 s.** Set a client timeout of 60 s on every endpoint.
- **Prices as shown to a visitor who is not signed in.** `price` is the price the store shows, in the store's currency; `price_with_surcharges` the price the store shows with its surcharges included, and `surcharge_types` the surcharge types it names (e.g. `Memory`, `Tariff`); `regular_price` the struck price it shows next to a lower price (null when it shows none). A product's `price` is the lowest of its variants' prices. Savings and surcharge amounts are never computed. Coming-soon items carry null prices.
- **A status, not units.** `status` is the store's own state (`available`, `sold_out`, `coming_soon` and the like). On each variant, `sold_out_at` is the time the store marks it sold out and `back_in_stock_eta` the date the store shows for its return (null when none is shown). The store shows no unit counts, so none are returned.
- **Search is a word match.** The words are matched against the product name, model, SKUs, short description, collection and the store's feature tags; each word must match a whole word or its start. A model or SKU written exactly comes first. `limit` items are returned (default 50, at most 100); `total` is the number of matching products and `products_searched` the number of products read.
- **Category answers every product at once.** No paging: a category answers every product it lists, grouped by section, with each section and its product count.

Not available: reviews (the store has none), unit counts or store stock (a status, not units), the products a page lists as required, bundle discounts, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `asus-store-api` for the ASUS Store, `dell-api` for Dell, `corsair-api` for Corsair, `canada-computers-api` for Canada Computers, `best-buy-product-data` for Best Buy and `newegg-api` for Newegg.

## When to trigger

Use this skill when the user asks to:
- Find a UniFi model or SKU in the Ubiquiti Store (e.g. U7-Pro, USW-Flex-Mini, UDM-Pro-Max) or products for some words (e.g. wifi 7 outdoor, poe switch 24, doorbell), with each item's price, price with surcharges, surcharge types, status and variants
- List every product of a Ubiquiti Store category (Wi-Fi, switching, cloud gateways, physical security, door access, integrations, accessories) or of one of its sections, with the sections and their product counts
- Read one Ubiquiti Store product by its slug or link: every variant with its SKU, options, prices, status and the dates the store shows, the full spec sheet, documents, UI Care add-on prices, accessories, linked products and the other regional stores that list it
- Compare what one product costs in two of the ten regional stores, each in its own currency (one call per store)
- Read the Japanese, Brazilian, Mexican or Taiwanese store in its own language (`language` `ja`, `pt`, `es`, `zh`)

Do not use it for reviews, unit counts, store stock, bundle discounts, or to sign in, add to a cart or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A category, product or one-category search costs 1 credit and a whole-store search 2, so 50 credits cover 25 to 50 calls.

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
| `POST /api/v1/ubiquiti/search` | The products that match some words (a model, a SKU or product words), across every product the store lists in its seven top-level categories or in one category or section, a model or SKU written exactly first, up to `limit` items (default 50, at most 100): each item's slug, link, title, SKU, collection, category, section, status, price, price with surcharges and regular price as shown, surcharge types, tax flags, headline specs and every variant, with `products_searched`, `total`, `no_match` and the matches per top-level category | 2 for the whole store; 1 with `category` |
| `POST /api/v1/ubiquiti/category` | Every product of a category (a slug such as `all-wifi`, `all-switching` or `all-cloud-gateways`, a section such as `wifi-flagship`, or a category link) in the store's order, with the same item fields as search, plus the page's sections with their product counts | 1 |
| `POST /api/v1/ubiquiti/product` | One product by its slug or link: title, model, SKU, line, type, category, status, prices and surcharge types as shown, tax flags, options and every variant with its prices, status, sold-out time, back-in-stock date and quantity offers as shown, description, key features, the full spec sheet, documents and datasheet, UI Care add-on prices, accessories, linked products, the other regional stores that list it, and images | 1 |

## Workflow

1. **Pick the store.** `country` `us` is the default; send another of the ten (`ca`, `uk`, `eu`, `jp`, `br`, `mx`, `sg`, `tw`, `me`) for that store's prices and currency, and `language` where the store offers two. A category or product link carries its own store and language, so such a call needs neither.
2. **Search.** `/search` with `query` set to a model or SKU (e.g. `U7-Pro`, `usw-flex-mini`) or product words (e.g. `access point wifi 7`, `poe switch 24`). Without `category` the whole store is searched (2 credits); add a `category` (e.g. `all-wifi`, `all-switching`) to search one category or section for 1 credit. `categories` in the answer gives the matches per top-level category.
3. **List a category.** `/category` with a top-level slug (`all-wifi`, `all-switching`, `all-cloud-gateways`, `all-physical-security`, `all-door-access`, `all-integrations`, `accessories-cables-dacs`) or a section from `subcategories[].id` (e.g. `wifi-flagship`, `switching-utility`). `section` is true when the slug is a section of a larger page.
4. **Read a product.** `/product` with `slug` set to an item's `slug`, or `url` set to its `url`. `other_stores` lists the other regional stores that carry it, each with its slug there; send that slug with that `country` to read the product in that store.
5. **Answer.** Quote `price` and `price_with_surcharges` as the store shows them, with the `surcharge_types` it names, in the store's currency; give `status` in the store's own terms and `sold_out_at` / `back_in_stock_eta` as the dates the store shows; add the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. Words to match: a model or SKU (e.g. `U7-Pro`, `usw-flex-mini`, `UDM-Pro-Max`) or product words (e.g. `access point wifi 7`, `poe switch 24`, `doorbell`); up to 100 characters and 10 words |
| `category` | Search one category or section only (1 credit): a slug as `categories[].id` or `subcategories[].id` gives it (e.g. `all-wifi`, `all-switching`, `all-cloud-gateways`, `wifi-outdoor`) or a category link. Without it the whole store is searched (2 credits) |
| `limit` | How many matching items to return, 1 to 100 (default 50); `total` is always the full number of matches |
| `country` | The store to read: `us` (default), `ca`, `uk`, `eu`, `jp`, `br`, `mx`, `sg`, `tw` or `me` |
| `language` | `en` in every store; also `ja` (jp, its default), `pt` (br, default), `es` (mx, default), `zh` (tw, default) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category slug: one of the seven top-level categories (`all-wifi`, `all-switching`, `all-cloud-gateways`, `all-physical-security`, `all-door-access`, `all-integrations`, `accessories-cables-dacs`), a section as `subcategories[].id` gives it (e.g. `wifi-flagship`, `switching-utility`, `physical-security-nvr`) or a category link such as `https://store.ui.com/us/en/category/all-wifi` (the store is read from the link) |
| `country`, `language` | As for search. With a category link, leave them out or send the link's own store and language; another is refused |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `slug` | A product slug as `items[].slug` gives it (the last part of its store link, e.g. `e7`, `u7-pro`, `udm-pro-max`). Send `slug` or `url` |
| `url` | A Ubiquiti Store product link as `items[].url` gives it, e.g. `https://store.ui.com/us/en/products/u7-pro` (the store and language are read from the link) |
| `country`, `language` | As for search. With a link, leave them out or send the link's own store and language; another is refused |

Send words, slugs and links as strings; `limit` can also be a number.

## Examples

All three captured on 2026-12-13 in the US store (USD). Summaries, images and some fields are left out.

### Search

`/search` with `{"query": "u7 pro", "category": "all-wifi"}` (1 credit): `products_searched` 41, `total` 7, `count` 7, `no_match` false, `categories` [{"id": "all-wifi", "count": 7}]. The first row, as shown by the Ubiquiti Store:

```json
{
  "slug": "u7-pro",
  "url": "https://store.ui.com/us/en/products/u7-pro",
  "title": "Access Point U7 Pro",
  "short_title": "U7 Pro",
  "name": "U7-Pro",
  "sku": "U7-Pro",
  "collection": "unifi-wifi-flagship",
  "category": "all-wifi",
  "subcategory": "wifi-flagship",
  "status": "available",
  "price": 189,
  "price_with_surcharges": 208,
  "regular_price": null,
  "surcharge_types": ["Memory"],
  "tax_included": false,
  "tax_rate": null,
  "features": ["wifi-7", "wifi-6-ghz", "25-gbe", "6-stream", "1-25gbe"],
  "overview": [
    {"name": "Uplink", "value": "2.5 GbE"},
    {"name": "GHz", "value": "6 GHz"},
    {"name": "WiFi7", "value": "WiFi 7"},
    {"name": "Mounting", "value": "Ceiling, Wall Mount"}
  ],
  "variant_count": 2,
  "variants": [
    {"sku": "U7-Pro-US", "title": null, "options": {"Pack Type": "Single Unit"}, "status": "available", "price": 189, "price_with_surcharges": 208, "regular_price": null, "sold_out_at": null, "back_in_stock_eta": null, "pre_order_launch_date": null, "early_access": false, "quantity_offers": []},
    {"sku": "U7-Pro-5-US", "title": null, "options": {"Pack Type": "5-Pack"}, "status": "available", "price": 899, "price_with_surcharges": 990, "regular_price": null, "sold_out_at": null, "back_in_stock_eta": null, "pre_order_launch_date": null, "early_access": false, "quantity_offers": []}
  ]
}
```

Report it as "The US Ubiquiti Store matches 7 Wi-Fi products for u7 pro (41 searched); the Access Point U7 Pro (U7-Pro) at 189 USD as shown and 208 USD with the store's surcharges included (surcharge type Memory), available as a single unit or a 5-pack at 899 USD (990 USD with surcharges)". The other six were the U7 Pro XGS, U7 Pro XG, U7 Pro Max, U7 Pro XG Wall, U7 Pro Wall and U7 Pro Outdoor.

### Category

`/category` with `{"category": "all-cloud-gateways"}`: `section` false, `total` 14, `count` 14, `subcategories` [{"id": "cloud-gateways-enterprise-scale", "count": 2}, {"id": "cloud-gateways-large-scale", "count": 4}, {"id": "cloud-gateways-compact", "count": 4}, {"id": "cloud-gateways-wifi-integrated", "count": 4}, {"id": "cloud-gateways-whole-home-wifi", "count": 1}], rows with the same fields as search. One sold-out row:

```json
{
  "slug": "ucg-max-ns",
  "title": "Cloud Gateway Max NS",
  "sku": "UCG-Max-NS",
  "collection": "cloud-gateway-compact",
  "subcategory": "cloud-gateways-compact",
  "status": "sold_out",
  "price": 199,
  "price_with_surcharges": 219,
  "regular_price": null,
  "surcharge_types": ["Memory"],
  "overview": [
    {"name": "IDS/IPS", "value": "2.3 Gbps IPS"},
    {"name": "Storage", "value": "Selectable NVR Storage"}
  ],
  "variant_count": 1,
  "variants": [
    {"sku": "UCG-Max-NS", "title": null, "options": {"Variant": "US Version"}, "status": "sold_out", "price": 199, "price_with_surcharges": 219, "regular_price": null, "sold_out_at": "2026-12-07T23:07:40.507Z", "back_in_stock_eta": "2026-12-30", "pre_order_launch_date": null, "early_access": false, "quantity_offers": []}
  ]
}
```

Report it as "Cloud Gateway Max NS at 199 USD as shown (219 USD with surcharges included, surcharge type Memory), sold out; the store shows a back-in-stock date of 2026-12-30". The same answer listed the UniFi Express 7 (`ux7`) as available from 199 USD with three variants, the 3-pack `UX7-3-US` sold out with a back-in-stock date of 2026-12-22 shown, and the Enterprise Firewall Core at 3,499 USD.

### Product

`/product` with `{"slug": "u7-pro"}` (key features, specs, accessories and stores shortened; variants, description, links, images and notes left out):

```json
{
  "store": "Ubiquiti Store",
  "country": "us",
  "language": "en",
  "currency": "USD",
  "slug": "u7-pro",
  "title": "Access Point U7 Pro",
  "name": "U7-Pro",
  "sku": "U7-Pro",
  "line": "Unifi",
  "type": "Wireless",
  "category": {"id": "wifi-flagship", "name": "Flagship"},
  "status": "available",
  "price": 189,
  "price_with_surcharges": 208,
  "regular_price": null,
  "surcharge_types": ["Memory"],
  "tax_included": false,
  "tax_rate": null,
  "options": [{"name": "Pack Type", "values": ["Single Unit", "5-Pack"]}],
  "variant_count": 2,
  "key_features": ["WiFi 7 with 6 GHz support", "6 spatial streams", "140 m² (1,500 ft²) coverage", "300+ connected devices", "Powered using PoE+", "2.5 GbE uplink"],
  "specs": [
    {"section": "Overview", "group": null, "name": "WiFi Standard", "value": "WiFi 7", "note": "With 6 GHz support"},
    {"section": "Overview", "group": null, "name": "Spatial Streams", "value": "6", "note": null},
    {"section": "Overview", "group": null, "name": "Coverage Area", "value": "140 m² (1,500 ft²)", "note": null},
    {"section": "Overview", "group": null, "name": "Max. Client Count", "value": "300+", "note": null}
  ],
  "ui_care": [
    {"title": "UI Care (U7-Pro-5-Pack)", "sku": "UICARE-U7-Pro-5-US", "price": 150, "status": "available", "applies_to_skus": ["U7-Pro-5-US"]},
    {"title": "UI Care (U7-Pro-Single-Unit)", "sku": "UICARE-U7-Pro-US", "price": 30, "status": "available", "applies_to_skus": ["U7-Pro-US"]}
  ],
  "accessories": [
    {"slug": "uacc-ap-am", "title": "AP Arm Mount", "sku": "UACC-AP-AM", "status": "available", "price": 29, "price_with_surcharges": 29},
    {"slug": "u-poe-plus", "title": "UniFi PoE+ Adapter (30W)", "sku": "U-PoE+", "status": "available", "price": 15, "price_with_surcharges": 15}
  ],
  "linked_products": [],
  "other_stores": [{"country": "ca", "slug": "u7-pro"}, {"country": "eu", "slug": "u7-pro"}, {"country": "uk", "slug": "u7-pro"}]
}
```

Report it as "Access Point U7 Pro (U7-Pro) at the US Ubiquiti Store: 189 USD as shown, 208 USD with surcharges included (Memory), available as a single unit or a 5-pack (899 USD, 990 USD with surcharges); UI Care 30 USD for the single unit and 150 USD for the 5-pack; WiFi 7 with 6 GHz support, 6 spatial streams, 140 m² coverage". The captured page carried 59 spec lines in five sections (Overview, Hardware, Software, Performance, Features), the two variants, 3 accessories, 7 images and 9 other regional stores (br, ca, eu, jp, me, mx, sg, tw, uk).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ubiquiti(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/ubiquiti/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search one category (1 credit; usually 3 to 15 s, allow 60 s)
s = ubiquiti("search", {"query": "u7 pro", "category": "all-wifi"})["data"]
print(s["products_searched"], s["total"], s["no_match"])
for i in s["items"][:5]:
    print(i["slug"], i["sku"], i["title"], i["status"], i["price"], i["price_with_surcharges"], i["surcharge_types"])

# 2. Search the whole store for a model (2 credits)
w = ubiquiti("search", {"query": "UDM-Pro-Max"})["data"]
print(w["total"], w["categories"], [i["sku"] for i in w["items"][:3]])

# 3. Every product of a category, with its sections (1 credit)
c = ubiquiti("category", {"category": "all-cloud-gateways"})["data"]
print(c["total"], c["subcategories"])
for i in c["items"]:
    for v in i["variants"]:
        print(i["subcategory"], v["sku"], v["status"], v["price"], v["sold_out_at"], v["back_in_stock_eta"])

# 4. One product: variants, spec sheet, UI Care (1 credit)
p = ubiquiti("product", {"slug": s["items"][0]["slug"]})["data"]
print(p["title"], p["price"], p["price_with_surcharges"], p["surcharge_types"], p["options"])
print([(u["sku"], u["price"]) for u in p["ui_care"]], len(p["specs"]), p["other_stores"])

# 5. The same product in the UK store, in GBP (1 credit)
uk = ubiquiti("product", {"slug": "u7-pro", "country": "uk"})["data"]
print(uk["currency"], uk["price"], uk["price_with_surcharges"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Ubiquiti Store"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `query`, `category`, `no_match`, `products_searched`, `total`, `count`, `limit`, `items` [{`slug`, `url`, `title`, `short_title`, `name`, `sku`, `summary`, `collection`, `category`, `subcategory`, `status`, `price`, `price_with_surcharges`, `regular_price`, `surcharge_types`, `tax_included`, `tax_rate`, `image`, `features`, `overview` [{`name`, `value`}], `variant_count`, `variants` [{`sku`, `title`, `options`, `status`, `price`, `price_with_surcharges`, `regular_price`, `sold_out_at`, `back_in_stock_eta`, `pre_order_launch_date`, `early_access`, `quantity_offers` [{`percent`, `min_quantity`, `max_quantity`}]}]}], `categories` [{`id`, `count`}], `notes`.
- **category** - `store`, `country`, `language`, `currency`, `category`, `section`, `total`, `count`, `items` (the same item fields as search), `subcategories` [{`id`, `count`}], `notes`.
- **product** - `store`, `country`, `language`, `currency`, `slug`, `url`, `title`, `short_title`, `name`, `sku`, `summary`, `description`, `key_features`, `line`, `type`, `collection`, `category` {`id`, `name`}, `subcategory`, `status`, `price`, `price_with_surcharges`, `regular_price`, `surcharge_types`, `tax_included`, `tax_rate`, `image`, `features`, `options` [{`name`, `values`}], `variant_count`, `variants` (as in search), `specs` [{`section`, `group`, `name`, `value`, `note`}], `documents` [{`type`, `url`}], `datasheet`, `ui_care` [{`title`, `sku`, `price`, `status`, `applies_to_skus`}], `accessories` [{`slug`, `url`, `title`, `sku`, `status`, `price`, `price_with_surcharges`}], `linked_products` [{`slug`, `url`, `name`, `status`, `variants`}], `other_stores` [{`country`, `slug`}], `images`, `notes`.

Prices are numbers in the store's currency. `status` is the store's own state in snake case (`available`, `sold_out`, `coming_soon`, and others such as `pre_order` or `backorder` where the store states them). `sold_out_at` is a UTC time, `back_in_stock_eta` and `pre_order_launch_date` dates, each as the store shows it. `quantity_offers` are the store's own percent off from a quantity (e.g. 20 percent from 3 units), empty when it shows none. `tax_included` and `tax_rate` are the store's own tax flags for the product (the Brazil, Mexico, Singapore and Taiwan stores carry them). `features` are the store's own feature tags; `overview` its headline spec grid. In `specs` a tick in the store's sheet is `true`. `ui_care` lists the UI Care add-on the store offers for the product, with its price as shown and the variant SKUs it applies to. `other_stores` lists the other regional stores that carry the product, each with its slug there. In a category answer, a product listed in two sections appears once. A slug the store has renamed answers the product under its current slug, and `notes` says so (`The store lists <old> as <new> now.`). `no_match` true means no product matched the words.

## Guardrails

- Name the store "the Ubiquiti Store" on first mention, say which regional store, and give every price in that store's currency. Never call this an official Ubiquiti API, and never suggest that Ubiquiti is involved: Scavio is not affiliated with, endorsed by or sponsored by Ubiquiti.
- Prices: every price is "as shown by the Ubiquiti Store" at the `fetched_at` time, to a visitor who is not signed in. Quote `price_with_surcharges` and `surcharge_types` only as the store shows them; never compute a surcharge amount or a saving, and add no comment on surcharges. Never call a price the lowest or a bargain.
- Status and dates: quote `status`, `sold_out_at` and `back_in_stock_eta` as the store shows them at that moment ("the store shows a back-in-stock date of ..."). Never predict when an item will be available, and never present a shown date as a promise.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its specs or its status at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to become available or a price to change. Scavio does not store Ubiquiti Store data: each call fetches the public page at the moment the request asks for it, with no response cache. The Ubiquiti Store's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name, SKU and slug; do not republish images, descriptions or spec sheets at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, SKUs, statuses, dates, specs or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The Ubiquiti Store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The Ubiquiti Store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the store does not have (`The Ubiquiti Store has no category ... in the ... store now.`) or a product slug it does not list (`The Ubiquiti Store has no product ... in the ... store now.`). Take slugs and links from a previous answer rather than guessing them; a product's slug can differ between regional stores (`other_stores` gives it).
- A search that matches nothing is charged too: `no_match` true and no items.
- `400` means a missing or invalid parameter, and it is not charged: a `country` outside the ten stores; a `language` the store does not offer; a `query` without letters or digits or with more than 10 words; a `limit` outside 1 to 100; a `category` that is not a slug or a Ubiquiti Store category link; a missing `slug` and `url`, or a `url` that is not a Ubiquiti Store product link; a `country` or `language` that differs from a link's own store.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api).
- Allow a client timeout of 60 s on every endpoint before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 60 s
const { data: results } = await scavio.ubiquiti.search({ query: "u7 pro", category: "all-wifi" });
const { data: whole } = await scavio.ubiquiti.search({ query: "UDM-Pro-Max" });
const { data: gateways } = await scavio.ubiquiti.category({ category: "all-cloud-gateways" });
const { data: product } = await scavio.ubiquiti.product({ slug: "u7-pro", country: "uk" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.ubiquiti.search(...)`, `client.ubiquiti.category(...)` and `client.ubiquiti.product(...)`, with the same parameter names as keyword arguments: `client.ubiquiti.search(query="poe switch 24", category="all-switching")`, `client.ubiquiti.category(category="wifi-flagship", country="eu")`, `client.ubiquiti.product(slug="u7-pro")` or `client.ubiquiti.product(url="https://store.ui.com/us/en/products/u7-pro")`. Both SDKs allow 60 s on these calls.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_ubiquiti`, `get_ubiquiti_category` and `get_ubiquiti_product`. The Ubiquiti Store is opt-in: add `ubiquiti` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ubiquiti"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/ubiquiti-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api), [category](https://scavio.dev/docs/ubiquiti-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api), [product](https://scavio.dev/docs/ubiquiti-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api). Platform page: [scavio.dev/ubiquiti-api](https://scavio.dev/ubiquiti-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ubiquiti-store-api).
