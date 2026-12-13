---
name: razer-store-api
description: "Razer Store API for the Razer Store, Razer's own online store (gaming mice, keyboards, headsets, laptops, chairs and accessories), www.razer.com in the US store and seven English storefronts - what a Razer mouse, keyboard, headset, laptop or chair costs today as shown on razer.com, by its product link: the product code and name, and for the variant the link or SKU names its SKU, name and own link, the price as shown, the store's regular price shown beside a sale price, the store's low and high price for the product, the stock status (in stock, low stock, out of stock or pre-order with the ship date as shown), the store's badge and offer line, option values, category, summary, key features, specifications, delivery options as listed with their cost, a free-shipping flag and the average rating, plus every variant the page lists (colour, edition, layout, size, configuration or bundle) with its own SKU, link, price, regular price, stock status and rating; sku picks another variant, and country picks the storefront: us (USD, the default), ca (CAD), gb (GBP), eu (EUR), au (AUD), sg (SGD), ap (Asia-Pacific, NZD) or hk (HKD), each with its own prices and SKUs (on 2026-12-13 the Razer Viper V3 Pro answered the Black variant, RZ01-05120100-R3U1, at 129.99 USD with a regular price of 159.99 USD, in stock with free standard shipping, rated 4.93, and listed 7 variants from 129.99 to 219.98 USD; the Huntsman V3 Pro keyboard read 189.99 GBP with a regular price of 249.99 GBP in the UK storefront, shown out of stock, across 18 variants, and 272.99 CAD with a regular price of 359.99 CAD in the Canada storefront; the Basilisk V3 Pro 35K read 227.95 AUD in the Australia storefront). One product by its link or path. 1 endpoint, 1 credit; usually 2 to 10 s, allow 45 s. No keyword search, category listings, review counts or texts, stock counts, member prices, non-English storefronts or ordering."
version: 1.0.0
tags: razer, razer-store, razer-store-api, razer-com, razer-api, razer-shop, razer-prices, razer-sale-prices, razer-product, razer-product-data, razer-sku, razer-variants, razer-stock-status, razer-pre-order, razer-mouse, razer-gaming-mice, razer-viper, razer-deathadder, razer-basilisk, razer-keyboard, razer-gaming-keyboards, razer-huntsman, razer-headset, razer-blackshark, razer-laptop, razer-blade, razer-chair, razer-iskur, razer-accessories, razer-uk, razer-canada, razer-europe, razer-australia, gaming-mice, gaming-keyboards, gaming-headsets, gaming-laptops, gaming-chairs, gaming-peripherals, gaming-gear-prices, product-data, variants, stock-status, multi-country, us, ca, gb, eu, au, sg, nz, hk, usd, cad, gbp, eur, aud, sgd, nzd, hkd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 45
    throttle: 1
    homepage: https://scavio.dev/razer-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=razer-store-api

---

# Razer Store API (razer.com) - Gaming Mouse, Keyboard, Headset and Laptop Prices, Sale Prices, Every Variant, Stock Status

Read one product of the Razer Store, Razer's own online store at www.razer.com: gaming mice, keyboards, headsets, laptops, chairs and accessories. Send the product's link and get the product code and name, the variant's SKU, price as shown, the regular price the store shows beside a sale price, stock status, delivery options, rating, key features and specifications, and every variant the page lists (colour, edition, layout, size, configuration or bundle) with its own SKU, link, price and stock status. One endpoint, structured JSON, 1 credit.

**Eight storefronts, all in English.** `country` picks the storefront, and with it the currency, the prices and the SKUs. Each storefront has its own prices (never a conversion):

| `country` | Storefront | Currency | Link prefix |
|---|---|---|---|
| `us` (default) | United States | USD | none (`www.razer.com/...`) |
| `ca` | Canada (English) | CAD | `/ca-en/` |
| `gb` (`uk` is accepted) | United Kingdom | GBP | `/gb-en/` |
| `eu` | Europe (English) | EUR | `/eu-en/` |
| `au` | Australia | AUD | `/au-en/` |
| `sg` | Singapore | SGD | `/sg-en/` |
| `ap` (`nz` is accepted) | Asia-Pacific | NZD | `/ap-en/` |
| `hk` | Hong Kong (English) | HKD | `/hk-en/` |

A link from one of these storefronts (e.g. `https://www.razer.com/gb-en/...`) sets the storefront by itself. Storefronts in other languages are not offered.

Razer is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Razer; Scavio fetches the public page on request.

**The job this skill is for: what a Razer mouse, keyboard, headset, laptop or chair costs on razer.com today, next to the regular price the store shows beside a sale price, whether the store shows it in stock, and what each variant on the same page (another colour, edition, layout or bundle) costs, in the storefront the user shops in.** The answer carries `sku`, `variant_name`, `price`, `was_price`, `price_range`, `stock_status`, `delivery`, `rating`, `key_features`, `specs`, `options` and every variant in `variants`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** `credits_used` in the response is the truth. A not-found (`404`: a link that is no longer a product page, or a `sku` the page does not list) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 10 s; allow 45 s.** Set a client timeout of 45 s, or slower calls will be cut off before they answer.
- **Look up a product by its link.** There is no keyword search and no category listing. Start from a razer.com product link (`https://www.razer.com/gaming-mice/razer-viper-v3-pro`), a variant's own link ending in its SKU, or the path (`gaming-mice/razer-viper-v3-pro`).
- **Prices as shown on razer.com, in the storefront's currency.** `price` is the variant's price now (the sale price when the store shows one); `was_price` is the store's regular price shown beside a sale price, null when there is no sale. `price_range` is the store's own low and high price for the product. Savings are never computed.
- **A stock status, not a count.** `stock_status` is the store's status for each variant: `in_stock`, `low_stock`, `out_of_stock` or `pre_order` (with `preorder_ship_date` as shown). The store shows no unit counts.
- **Member prices are never returned.** When the store offers a product to its members only, `vip_only` is true and no price is returned. `early_access` is the store's own flag, returned as given. `rating` is the average only: review counts and review texts are not returned.

Not available: keyword search, category listings, review counts and texts, stock counts, member prices, storefronts in languages other than English, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `corsair-api` for Corsair, `asus-store-api` for the ASUS Store, `best-buy-product-data` for Best Buy, `newegg-api` for Newegg and `amazon-product-data` for Amazon.

## When to trigger

Use this skill when the user asks to:
- Read a Razer Store product by its link: product code and name, the variant's SKU, price as shown, regular price beside a sale price, stock status, delivery options, rating, key features and specifications
- List every variant a Razer product page offers (colour, edition, keyboard layout, size, configuration or bundle) with each variant's own SKU, link, price, regular price and stock status
- Read another variant on the same page (e.g. White instead of Black, or the mouse with a mouse mat bundle) by its `sku`
- Read the same product in another storefront (Canada, UK, Europe, Australia, Singapore, Asia-Pacific or Hong Kong) in that storefront's own currency
- Find which page an older Razer link opens today

Do not use it for a keyword search, a category listing, review counts or texts, stock counts, member prices, storefronts in other languages, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=razer-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=razer-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Razer Store call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoint

Base URL: `https://api.scavio.dev`. Usually 2 to 10 s; allow 45 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/razer/product` | One product by its razer.com link (or path), optionally another variant the page lists by `sku`, in one of eight storefronts: product code and name; the variant's SKU, name and link, price as shown, regular price beside a sale price, the store's low and high price, stock status with the pre-order ship date as shown, badge, offer line and option values; category, summary, image, key features, specifications, delivery options with their cost, free-shipping flag, average rating, early-access and member-only flags, the option names with their values, and every variant the page lists with its own SKU, link, options, price, regular price, stock status, badge and rating | 1 |

## Workflow

1. **Get the link.** Take the razer.com product link the user has, such as `https://www.razer.com/gaming-mice/razer-viper-v3-pro` or `https://www.razer.com/gb-en/gaming-keyboards/razer-huntsman-v3-pro`. A variant's own link (`.../razer-viper-v3-pro/RZ01-05120200-R3U1`) answers that variant; a link copied with a query or anchor is read as the page itself.
2. **Pick the storefront.** A link with a storefront prefix (`/gb-en/`, `/ca-en/` and so on) sets it. For a US link or a bare path, send `country` to read the same product in another storefront; a `country` that disagrees with the link's own prefix is refused.
3. **Read the variant.** `sku`, `variant_name`, `price`, `was_price`, `stock_status`, `selected_options` and `rating` describe the variant answered; `product_code`, `name`, `price_range`, `category`, `key_features`, `specs` and `delivery` describe the page. Without a `sku` the answer is the variant the store opens the page with.
4. **Pick another variant.** `variants[]` lists every variant the page offers with its own `price`, `was_price` and `stock_status`, so one call often answers "what does the white one cost". For that variant as the main answer, send the same `url` with `sku` set to its `variants[].sku`, or send its `variants[].url`. SKUs differ by storefront: take them from an answer in the same storefront.
5. **Check the notes.** When `redirected` is true, Razer now sends the link to another page: the answer is that page's product, with your link kept in `requested_url`. A page that lists no variant to buy answers with `sku`, `price` and `stock_status` null and a note saying so. Say so to the user.
6. **Answer.** Quote `price` and `was_price` "as shown on razer.com" in the storefront's currency; quote `stock_status` and the delivery text as the store shows them at the `fetched_at` time.

## Parameters

| Parameter | Description |
|---|---|
| `url` | Required. A Razer Store product link (e.g. `https://www.razer.com/gaming-mice/razer-viper-v3-pro` or `https://www.razer.com/gb-en/gaming-laptops/razer-blade-16`), a variant's own link ending in its SKU (e.g. `https://www.razer.com/gaming-mice/razer-viper-v3-pro/RZ01-05120200-R3U1`), or its path (e.g. `gaming-mice/razer-viper-v3-pro`). `variants[].url` gives each variant's own link |
| `sku` | Optional. One of the variants the page lists, as `variants[].sku` gives it (e.g. `RZ01-05120200-R3U1`): another colour, edition, configuration or bundle. Without it the answer is the variant the link names, else the one the store opens the page with. SKUs differ by storefront |
| `country` | Optional. The storefront: `us` (USD, the default), `ca` (CAD), `gb` (GBP; `uk` is accepted), `eu` (EUR), `au` (AUD), `sg` (SGD), `ap` (Asia-Pacific, NZD; `nz` is accepted) or `hk` (HKD), all in English. A link from one of these storefronts sets it by itself |

Send every value as a string.

## Examples

All captured on 2026-12-13 on razer.com. Some rows and some fields are left out.

### A product page

`/product` with `{"url": "https://www.razer.com/gaming-mice/razer-viper-v3-pro"}` (17 of 20 specs, 3 of 6 colour values, 4 of 7 variants, 3 of 6 notes and some fields left out):

```json
{
  "store": "Razer Store",
  "country": "us",
  "storefront": "United States",
  "currency": "USD",
  "site": "www.razer.com",
  "requested_url": "https://www.razer.com/gaming-mice/razer-viper-v3-pro",
  "url": "https://www.razer.com/gaming-mice/razer-viper-v3-pro",
  "redirected": false,
  "product_code": "Viper-V3-Pro-Base",
  "name": "Razer Viper V3 Pro",
  "sku": "RZ01-05120100-R3U1",
  "variant_name": "Razer Viper V3 Pro - Black",
  "variant_url": "https://www.razer.com/gaming-mice/razer-viper-v3-pro/RZ01-05120100-R3U1",
  "price": 129.99,
  "was_price": 159.99,
  "price_range": {"low": 129.99, "high": 219.98},
  "in_stock": true,
  "stock_status": "in_stock",
  "preorder_ship_date": null,
  "badge": null,
  "selected_options": {"Color / Design": "Black", "Model": "Viper V3 Pro"},
  "category": "Mice",
  "summary": "Ultra-lightweight Symmetrical Wireless Esports Gaming Mouse with HyperPolling 8000 Hz",
  "key_features": [
    "54 G Ultra-Lightweight Design",
    "Razer™ Focus Pro 35K Optical Sensor Gen-2",
    "Razer™ HyperPolling 8K Hz Technology"
  ],
  "specs": [
    {"group": "Mice Specification", "name": "Connectivity", "value": "Razer HyperSpeed Wireless; Wired"},
    {"group": "Mice Specification", "name": "Max Sensitivity (DPI)", "value": "35000"},
    {"group": "Mice Specification", "name": "Weight", "value": "54 g (excluding cable and dongle)"}
  ],
  "delivery": [
    {"name": "Standard Shipping", "text": "Delivers in 5-7 Business Days after order ships", "cost": 0}
  ],
  "free_shipping": true,
  "rating": 4.93,
  "early_access": false,
  "vip_only": false,
  "options": [
    {"name": "Color / Design", "values": ["Black", "White", "Counter-Strike 2 Edition"]},
    {"name": "Model", "values": ["Viper V3 Pro", "Viper V3 Pro + Gigantus V2 (Large)"]}
  ],
  "variant_count": 7,
  "variants": [
    {
      "sku": "RZ01-05120200-R3U1",
      "name": "Razer Viper V3 Pro - White",
      "url": "https://www.razer.com/gaming-mice/razer-viper-v3-pro/RZ01-05120200-R3U1",
      "options": {"Color / Design": "White", "Model": "Viper V3 Pro"},
      "price": 129.99,
      "was_price": 159.99,
      "in_stock": true,
      "stock_status": "in_stock",
      "preorder_ship_date": null,
      "badge": null,
      "rating": 4.67
    },
    {
      "sku": "RZ01-05120800-R3M1",
      "name": "Razer Viper V3 Pro - Counter-Strike 2 Edition",
      "url": "https://www.razer.com/gaming-mice/razer-viper-v3-pro/RZ01-05120800-R3M1",
      "options": {"Color / Design": "Counter-Strike 2 Edition", "Model": "Viper V3 Pro"},
      "price": 179.99,
      "was_price": null,
      "in_stock": true,
      "stock_status": "in_stock",
      "preorder_ship_date": null,
      "badge": null,
      "rating": null
    },
    {
      "sku": "RZHB-251028-01",
      "name": "Razer Viper V3 Pro + Gigantus V2 - Large - Counter-Strike 2 Edition Bundle",
      "url": "https://www.razer.com/gaming-mice/razer-viper-v3-pro/RZHB-251028-01",
      "options": {"Color / Design": "Counter-Strike 2 Edition", "Model": "Viper V3 Pro + Gigantus V2 (Large)"},
      "price": 219.98,
      "was_price": null,
      "in_stock": true,
      "stock_status": "in_stock",
      "preorder_ship_date": null,
      "badge": null,
      "rating": null
    }
  ],
  "notes": [
    "No SKU was sent: the answer is the variant the store opens the page with.",
    "Prices are in USD as shown on razer.com (United States storefront). price is the variant's price now; was_price is the store's regular price shown next to a sale price, null when there is no sale. price_range is the store's own low and high price for the product. Savings are never computed.",
    "stock_status is the store's stock status for each variant (in_stock, low_stock, out_of_stock or pre_order, with the store's pre-order ship date as shown); stock units are not returned."
  ]
}
```

Report it as "On razer.com (US storefront) the Razer Viper V3 Pro in Black, SKU RZ01-05120100-R3U1, is shown at 129.99 USD with the store's regular price of 159.99 USD beside it, in stock, with free standard shipping ('Delivers in 5-7 Business Days after order ships'), rated 4.93 on average. The page lists 7 variants (colours, editions and a mouse mat bundle) from 129.99 USD to 219.98 USD, as shown". Six of the seven variants were shown in stock and one out of stock.

### Another variant, another storefront

- The same answer's `variants` already price every variant: the White, `RZ01-05120200-R3U1`, at 129.99 with a regular price of 159.99; the Counter-Strike 2 Edition, `RZ01-05120800-R3M1`, at 179.99 with no sale. Sending the same `url` with `"sku": "RZ01-05120200-R3U1"` answers the White as the main variant (its own options, price, stock status and rating). A `sku` the page does not list is a charged `404` that names the SKUs it does list.
- `/product` with `{"url": "gaming-keyboards/razer-huntsman-v3-pro", "country": "gb"}` read the UK storefront in GBP: `variant_name` "Razer Huntsman V3 Pro - UK - Black", `sku` "RZ03-04970300-R3W1", `price` 189.99, `was_price` 249.99, `price_range` 139.99 to 269.99, `stock_status` "out_of_stock", and 18 variants over the options Color / Design, Size and Keyboard Layout. The same path with `"country": "ca"` read 272.99 CAD with a regular price of 359.99 CAD, in stock, over 5 variants.
- `/product` with `{"url": "gaming-mice/razer-basilisk-v3-pro-35k", "country": "au"}` read "Razer Basilisk V3 Pro 35K - Black", `sku` "RZ01-05240100-R3A1", at 227.95 AUD with a regular price of 279.95 AUD, in stock, over 12 variants; in the UK storefront the same variant is `RZ01-05240100-R3G1` at 129.99 GBP. SKUs differ by storefront.

### A page with no variant to buy

`/product` with `{"url": "https://www.razer.com/gaming-laptops/razer-blade-14"}` answered `product_code` "Blade-P1-Base" with `sku`, `price` and `stock_status` null, `variant_count` 0 and the note "The Razer Store lists no variant to buy for this product now: no SKU, price or stock status is shown." Tell the user the store lists nothing to buy on that page now. Sending a `sku` for such a page is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def razer_product(body):
    r = requests.post(f"{BASE}/api/v1/razer/product", headers=HEADERS, json=body, timeout=45)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. One product by its link (1 credit; usually 2 to 10 s, allow 45 s)
link = "https://www.razer.com/gaming-mice/razer-viper-v3-pro"
p = razer_product({"url": link})
print(p["sku"], p["variant_name"], p["price"], p["was_price"], p["currency"], p["stock_status"])
if p["redirected"]:
    print("Razer now sends this link to", p["url"])

# 2. Every variant the page lists, with its own price and stock status (same answer, no extra call)
for v in p["variants"]:
    print(v["sku"], v["options"], v["price"], v["was_price"], v["stock_status"])

# 3. Another variant on the same page as the main answer (1 credit)
white = next(v for v in p["variants"] if v["options"].get("Color / Design") == "White")
w = razer_product({"url": link, "sku": white["sku"]})
print(w["variant_name"], w["price"], w["stock_status"], w["rating"])

# 4. The same product in the UK storefront, in GBP (1 credit)
uk = razer_product({"url": "gaming-mice/razer-viper-v3-pro", "country": "gb"})
print(uk["storefront"], uk["sku"], uk["price"], uk["currency"])
```

## Response shape

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`.

- **product** - `store` ("Razer Store"), `country`, `storefront`, `currency`, `site`, `requested_url`, `url`, `redirected`, `product_code`, `name`, `sku`, `variant_name`, `variant_url`, `price`, `was_price`, `price_range` {`low`, `high`}, `in_stock`, `stock_status`, `preorder_ship_date`, `badge`, `offer_text`, `selected_options`, `category`, `summary`, `image`, `key_features`, `specs` [{`group`, `name`, `value`}], `delivery` [{`name`, `text`, `cost`}], `free_shipping`, `rating`, `early_access`, `vip_only`, `options` [{`name`, `values`}], `variant_count`, `variants` [{`sku`, `name`, `url`, `options`, `price`, `was_price`, `in_stock`, `stock_status`, `preorder_ship_date`, `badge`, `rating`}], `notes`.

`requested_url` is the storefront link of what you sent; `url` is the page read (another one when `redirected` is true); `variant_url` is the answered variant's own link. Prices are numbers in the storefront's `currency`; `price` is null where the store shows no price, for a member-only product (`vip_only` true) and on a page with no variant to buy, each with a note. `was_price` is null when there is no sale. `price_range` can be null. `stock_status` is `in_stock`, `low_stock`, `out_of_stock` or `pre_order`; `in_stock` is the matching flag; `preorder_ship_date` is the store's pre-order ship date as shown. `badge` is the store's label on the variant, else null. `offer_text` is the store's own offer line for the variant, as written, else null. `delivery` lists the delivery options as the store lists them, `cost` in the storefront's currency (0 for free) or null where none is shown. `rating` is the variant's average rating, null where the page shows none. `options` are the store's option names in page order, each with its values; `selected_options` are the answered variant's values. Review counts, review texts, stock counts and member prices are not returned.

## Guardrails

- Name the store "Razer Store" (razer.com) with the storefront on first mention, e.g. "the Razer Store's UK storefront", and give every price in that storefront's currency. Never call this an official Razer API, and never suggest that Razer is involved: Scavio is not affiliated with, endorsed by or sponsored by Razer.
- Prices: quote `price` and `was_price` "as shown on razer.com" at the `fetched_at` time. Never compute a saving, a difference or a total, and never convert one storefront's price into another currency: each storefront has its own prices.
- Offer line: `offer_text` is the store's own text. Quote it, if at all, verbatim and attributed to the store. Leave out any offer line that quotes a third party (an award or a ranking) - do not repeat it as a claim.
- Stock: quote `stock_status` and the delivery text as the store shows them at the `fetched_at` time ("shown in stock", "shown as a pre-order, ships ... as shown"). Never give a unit count, and never predict when a variant will be in stock again.
- Use: keep every use descriptive - answering the user's own question about a product, its variants and their prices at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a variant to come back or a price to change. Scavio does not store Razer data: each call fetches the public page at the moment the request asks for it, with no response cache. Razer's own site terms and policies apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and SKU; do not republish feature lists or specification tables at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, SKUs, options, stock statuses, delivery text or ratings. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The Razer Store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The Razer Store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a link that no longer leads to a product page (`The Razer Store has no product page at ... now.`), or a `sku` the page does not list (the error names up to 8 of the SKUs it does list). Take SKUs from `variants[].sku` in the same storefront rather than guessing them.
- `400` means a missing or invalid parameter, and it is not charged: a `url` that is not a razer.com product link or path (a store page that is not a product page is refused); a link from a storefront in another language (e.g. `/de-de/`, `/fr-fr/`, `/jp-jp/`); a `country` outside the eight; a `country` that disagrees with the link's storefront prefix; a `sku` that is not a Razer SKU, or one that disagrees with the SKU in the link.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=razer-store-api).
- Allow a client timeout of 45 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; this call allows 45 s
const { data: mouse } = await scavio.razer.product({ url: "https://www.razer.com/gaming-mice/razer-viper-v3-pro" });
const { data: white } = await scavio.razer.product({ url: "https://www.razer.com/gaming-mice/razer-viper-v3-pro", sku: "RZ01-05120200-R3U1" });
const { data: ukKeyboard } = await scavio.razer.product({ url: "gaming-keyboards/razer-huntsman-v3-pro", country: "gb" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same method is `client.razer.product(...)`, with the link first and the other parameters as keyword arguments: `client.razer.product("https://www.razer.com/gaming-mice/razer-viper-v3-pro")`, `client.razer.product("gaming-mice/razer-viper-v3-pro", sku="RZ01-05120200-R3U1")` or `client.razer.product("gaming-keyboards/razer-huntsman-v3-pro", country="gb")`. Both SDKs allow 45 s on this call.

## MCP

The Scavio MCP server exposes the endpoint as the tool `get_razer_product`. The Razer Store is opt-in: add `razer` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 45 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,razer"
      }
    }
  }
}
```

## Docs

Full reference: [product](https://scavio.dev/docs/razer-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=razer-store-api). Platform page: [scavio.dev/razer-api](https://scavio.dev/razer-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=razer-store-api).
