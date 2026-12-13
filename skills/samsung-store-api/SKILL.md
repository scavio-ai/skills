---
name: samsung-store-api
description: "Samsung US Store API for the Samsung US Store, Samsung's own US online store (Galaxy phones, tablets and watches, TVs, monitors, home appliances such as refrigerators and washers, portable SSDs and memory, mobile accessories), www.samsung.com/us in USD - what a Samsung phone, tablet, watch, TV, monitor or appliance costs today as listed on samsung.com/us, by its product link: the model code, name, price and the store's MSRP as listed, the store's stock flag, availability and price-valid-until date, the store's delivery text, badge, key features, rating value and review count, the store's public sales banners as its own offer text with their dates, breadcrumb, the option names with their values, and every model the page lists (colour, storage, carrier, screen size and other options) with its own model code, link, price, MSRP, stock flag and delivery text; model_code picks another model on the same page, and an older link Samsung now sends to a newer model answers that model with redirected true (on 2026-12-13 the Galaxy S26 Ultra buy page answered the 512GB Unlocked in Cobalt Violet, SM-S948UZVEXAA, at 1299.99 USD with an MSRP of 1599.99 USD, shown in stock, rated 4.8 from 20,034 reviews, and listed 45 models over 6 colours, 4 carriers and 3 storage sizes from 1199.99 to 1699.99 USD; the 75-inch Neo QLED QN90H TV page read 1499.99 USD with 17 models across 4 model options and 7 sizes; the Galaxy S25 Ultra buy link opened the S26 Ultra page). One product by its link or the path after /us/. 1 endpoint, 1 credit; usually 2 to 10 s, allow 45 s. No keyword search, category listings, review texts, trade-in values, financing figures, stock counts, other countries, the business store or ordering."
version: 1.0.0
tags: samsung, samsung-store, samsung-store-api, samsung-us-store, samsung-com, samsung-api, samsung-shop, samsung-prices, samsung-msrp, samsung-product, samsung-product-data, samsung-model-code, samsung-galaxy, galaxy-phones, galaxy-s26, galaxy-s26-ultra, galaxy-tab, galaxy-watch, samsung-tv, samsung-tv-prices, samsung-neo-qled, samsung-oled-tv, samsung-monitors, samsung-odyssey, samsung-appliances, samsung-refrigerators, samsung-washers, samsung-ssd, samsung-portable-ssd, samsung-accessories, samsung-variants, samsung-banners, smartphones, tablets, smartwatches, tvs, monitors, home-appliances, electronics, electronics-prices, msrp, product-data, variants, stock-flag, us, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 45
    throttle: 1
    homepage: https://scavio.dev/samsung-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=samsung-store-api

---

# Samsung US Store API (samsung.com/us) - Galaxy Phone, TV and Appliance Prices, MSRP, Every Model, Stock Flag

Read one product of the Samsung US Store, Samsung's own US online store at www.samsung.com/us: phones, tablets, watches, TVs, monitors, appliances and storage. Send the product's link and get the model's code, name, price and MSRP as listed, the store's stock flag, delivery text, rating, key features, the store's own sales banners, and every model the page lists (colour, storage, carrier, size and other options) with its own code, link, price, MSRP and stock flag. One endpoint, structured JSON, 1 credit.

**One US store, USD.** `country` is `us` (the default) and no other market is offered. There is no language parameter.

Samsung and Galaxy are trademarks of their owner. Scavio is not affiliated with, endorsed by or sponsored by Samsung; Scavio fetches the public page on request.

**The job this skill is for: what a Samsung phone, tablet, watch, TV, monitor or appliance costs on samsung.com/us today, next to the MSRP the store lists, whether the store shows it in stock, and what each model on the same page (another colour, storage size, carrier or screen size) costs.** The answer carries `model_code`, `name`, `price`, `msrp`, `in_stock`, `delivery_estimate`, `rating`, `key_features`, `banners`, `options` and every model in `variants`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** `credits_used` in the response is the truth. A not-found (`404`: a link that is no longer a product page, or a `model_code` the page does not list) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 10 s; allow 45 s.** Set a client timeout of 45 s, or slower calls will be cut off before they answer.
- **Look up a product by its link.** There is no keyword search and no category listing. Start from a samsung.com/us product link: a buy page (`.../galaxy-s26-ultra/buy/`) or a model page whose link holds `-sku-` (`.../65-inch-neo-qled-4k-qn90h-sku-qn65qn90hafxza/`), or the path after `/us/`.
- **Prices as shown on samsung.com/us, before tax and trade-in.** `price` is the model's current price and `msrp` the store's MSRP for it (the store shows it struck through when it is above `price`; the two can be equal). Savings are never computed. Targeted and member offers are not in the price.
- **Banners are the store's own offer text, never the device price.** `banners` are the public sales banners the store shows for the product that day, text verbatim with their start and end dates (offers such as an amount off, trade-in credit or financing). Trade-in values and financing figures are not returned as numbers.
- **A stock flag, not a count.** `in_stock` is the store's own flag for each model; the store shows no unit counts. Review texts are not returned, only the rating value and review count.

Not available: keyword search, category listings, review texts, trade-in values, financing figures, stock counts, store pickup, countries other than the US, the Samsung business store, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `best-buy-product-data` for Best Buy, `verizon-api` for Verizon's device shop, `hp-store-api` for the HP Store, `canon-store-api` for the Canon USA Store and `amazon-product-data` for Amazon.

## When to trigger

Use this skill when the user asks to:
- Read a Samsung US Store product by its link: model code, name, price and MSRP as listed, the store's stock flag, delivery text, rating and review count, key features
- List every model a Samsung product page offers (colour, storage, carrier, screen size, band and other options) with each model's own code, link, price, MSRP and stock flag
- Read another model on the same page (e.g. 1TB instead of 512GB, or a 65-inch instead of a 75-inch TV) by its `model_code`
- Read the store's public sales banners for a product, as the store's own offer text with their dates
- Find which model an older Samsung product link opens today

Do not use it for a keyword search, a category listing, review texts, trade-in or financing figures, stock counts, other countries, the business store, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=samsung-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=samsung-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Samsung US Store call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/samsung/product` | One product by its samsung.com/us link (or the path after `/us/`), optionally another model the page lists by `model_code`: model code, name, family, price and MSRP as listed, the store's stock flag, availability and price-valid-until date, delivery text, the store's badge, the selected options, image, key features, rating value and review count, the store's public sales banners with their dates, breadcrumb, the option names with their values, and every model the page lists with its own code, link, options, price, MSRP, stock flag, badge and delivery text. USD | 1 |

## Workflow

1. **Get the link.** Take the samsung.com/us product link the user has: a buy page such as `https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/` or a model page such as `https://www.samsung.com/us/tvs/qled-tv/75-inch-neo-qled-4k-qn90h-sku-qn75qn90hafxza/`. A link copied with a query or anchor is read as the page itself. A buy page answers the model the page itself selects; a `-sku-` link answers that model.
2. **Read the model.** `model_code`, `name`, `price`, `msrp`, `in_stock`, `delivery_estimate` and `selected_options` describe the model answered; `rating`, `key_features`, `banners` and `breadcrumb` describe the page.
3. **Pick another model.** `variants[]` lists every model the page offers with its own `price`, `msrp` and `in_stock`, so one call often answers "what does the 1TB cost". For that model's own availability, delivery text and features, send the same `url` with `model_code` set to its `variants[].model_code`, or send its `variants[].url`.
4. **Check the redirect.** When `redirected` is true, Samsung now sends the link to another page (often a newer model): the answer is that page's product, with your link kept in `requested_url` and the page read in `page_url`. Say so to the user.
5. **Answer.** Quote `price` and `msrp` "as shown on samsung.com/us", in USD and before tax and trade-in; quote `in_stock` and `delivery_estimate` as the store shows them at the `fetched_at` time; quote a banner as the store's own offer text.

## Parameters

| Parameter | Description |
|---|---|
| `url` | Required. A Samsung US product link: a buy page (e.g. `https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/` or `https://www.samsung.com/us/watches/galaxy-watch8/buy/`) or a model page whose link holds `-sku-` (e.g. `https://www.samsung.com/us/tvs/qled-tv/65-inch-neo-qled-4k-qn90h-sku-qn65qn90hafxza/`), or its path after `/us/` (e.g. `smartphones/galaxy-s26-ultra/buy`). `variants[].url` gives each model's own link |
| `model_code` | Optional. One of the models the page lists, as `variants[].model_code` gives it (e.g. `SM-S948UZKFXAA` or `QN65QN90HAFXZA`): another colour, storage, carrier or size. Without it the answer is the model the link names |
| `country` | `us` only (the default): prices are in USD. Can be left out |

Send every value as a string.

## Examples

All captured on 2026-12-13 on samsung.com/us. Some rows and some fields are left out.

### A buy page

`/product` with `{"url": "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/"}` (2 of 3 banners, 2 of 45 variants and 3 of 5 notes left out):

```json
{
  "store": "Samsung US Store",
  "country": "us",
  "currency": "USD",
  "site": "www.samsung.com/us",
  "requested_url": "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/",
  "url": "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/galaxy-s26-ultra-512gb-unlocked-sku-sm-s948uzvexaa/",
  "page_url": "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/",
  "redirected": false,
  "model_code": "SM-S948UZVEXAA",
  "name": "Galaxy S26 Ultra 512GB (Unlocked)",
  "family": "Galaxy S26 Ultra",
  "price": 1299.99,
  "msrp": 1599.99,
  "in_stock": true,
  "availability": "InStock",
  "price_valid_until": "2026-12-14",
  "badge": null,
  "delivery_estimate": "Get it by Dec. 16",
  "selected_options": {"Color": "Cobalt Violet", "Carrier": "Unlocked", "Storage": "512GB"},
  "image": "https://images.samsung.com/is/image/samsung/p6pim/us/s2602/gallery/us-galaxy-s26-ultra-s948-sm-s948uzvexaa-550994083",
  "key_features": ["Privacy Display", "AI-ready Processor", "Advanced Nightography"],
  "rating": {"value": 4.8, "count": 20034},
  "banners": [
    {"text": "Up to $300 off without trade-in", "starts": "2026-11-27", "ends": "2026-12-31"}
  ],
  "breadcrumb": [
    {"name": "Home", "url": "https://www.samsung.com/us/"},
    {"name": "Mobile", "url": "https://www.samsung.com/us/mobile/"},
    {"name": "Phones", "url": "https://www.samsung.com/us/mobile/phones/"},
    {"name": "All Phones", "url": "https://www.samsung.com/us/mobile/phones/all-phones/"},
    {"name": "Galaxy S", "url": "https://www.samsung.com/us/mobile/phones/galaxy-s/"}
  ],
  "options": [
    {"name": "Color", "values": ["Sky Blue", "Pink Gold", "Black", "Silver Shadow", "Cobalt Violet", "White"]},
    {"name": "Carrier", "values": ["AT&T", "Verizon", "Unlocked", "T-Mobile"]},
    {"name": "Storage", "values": ["256GB", "512GB", "1TB"]}
  ],
  "variant_count": 45,
  "variants": [
    {
      "model_code": "SM-S948ULBAATT",
      "name": "Galaxy S26 Ultra 256GB (AT&T)",
      "url": "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/galaxy-s26-ultra-256gb-at-t-sku-sm-s948ulbaatt/",
      "options": {"Color": "Sky Blue", "Carrier": "AT&T", "Storage": "256GB"},
      "price": 1199.99,
      "msrp": 1399.99,
      "in_stock": true,
      "badge": null,
      "delivery_estimate": "Get it by Dec. 16"
    },
    {
      "model_code": "SM-S948UZVEXAA",
      "name": "Galaxy S26 Ultra 512GB (Unlocked)",
      "url": "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/galaxy-s26-ultra-512gb-unlocked-sku-sm-s948uzvexaa/",
      "options": {"Color": "Cobalt Violet", "Carrier": "Unlocked", "Storage": "512GB"},
      "price": 1299.99,
      "msrp": 1599.99,
      "in_stock": true,
      "badge": null,
      "delivery_estimate": "Get it by Dec. 16"
    }
  ],
  "notes": [
    "Prices are in USD as shown on samsung.com/us, before tax, trade-in and any targeted or member offer. price is the model's current price; msrp is the store's MSRP for it (the store shows it struck through when it is above price). Savings are never computed.",
    "in_stock is the store's own stock flag for each model; stock units are not shown by the store. availability and price_valid_until are given for the model the page's product data names. delivery_estimate is the store's delivery text as shown."
  ]
}
```

Report it as "On samsung.com/us the Galaxy S26 Ultra 512GB (Unlocked), Cobalt Violet, model SM-S948UZVEXAA, is listed at 1,299.99 USD with an MSRP of 1,599.99 USD, shown in stock with the delivery text 'Get it by Dec. 16', rated 4.8 from 20,034 reviews. The page lists 45 models (6 colours, 4 carriers, 3 storage sizes) from 1,199.99 USD to 1,699.99 USD, as shown before tax and trade-in". Quote the banner, if at all, as "the store's banner reads 'Up to $300 off without trade-in' (Nov 27 to Dec 31)".

### Another model on the same page

The same answer's `variants` already price every model: the Galaxy S26 Ultra 1TB (Unlocked) in Black, `SM-S948UZKFXAA`, is listed at 1699.99 with an MSRP of 1999.99, `in_stock` true, "Get it by Dec. 16"; the same 1TB in Sky Blue, `SM-S948ULBFXAA`, at the same price with `in_stock` false and no delivery text. Sending the same `url` with `"model_code": "SM-S948UZKFXAA"` answers that model as the main product (its own `selected_options`, price, MSRP, stock flag and delivery text) instead of the page's default. A `model_code` the page does not list is a charged `404` that names the models it does list.

### A model page and an older link

- `/product` with `{"url": "https://www.samsung.com/us/tvs/qled-tv/75-inch-neo-qled-4k-qn90h-sku-qn75qn90hafxza/"}` read `model_code` "QN75QN90HAFXZA", `name` "75 Inch Class Neo QLED QN90H 4K Samsung Vision AI Smart TV (2026)", `price` 1499.99, `msrp` 1499.99, `in_stock` true, `delivery_estimate` "Get it by Dec. 18", `rating` 4.8 from 39 reviews, and 17 `variants` across the options Model (4 values) and Size (7 values).
- `/product` with `{"url": "https://www.samsung.com/us/smartphones/galaxy-s25-ultra/buy/"}` read `redirected` true and `page_url` "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/": Samsung now sends that link to the Galaxy S26 Ultra page, so the answer is the S26 Ultra product, with the S25 Ultra link kept in `requested_url`. Tell the user the link now opens a newer model.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def samsung_product(body):
    r = requests.post(f"{BASE}/api/v1/samsung/product", headers=HEADERS, json=body, timeout=45)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. One product by its link (1 credit; usually 2 to 10 s, allow 45 s)
link = "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/"
p = samsung_product({"url": link})
print(p["model_code"], p["name"], p["price"], p["msrp"], p["in_stock"], p["delivery_estimate"])
if p["redirected"]:
    print("Samsung now sends this link to", p["page_url"])

# 2. Every model the page lists, with its own price, MSRP and stock flag (same answer, no extra call)
for v in p["variants"]:
    print(v["model_code"], v["options"], v["price"], v["msrp"], v["in_stock"])

# 3. Another model on the same page, for its own delivery text and features (1 credit)
one_tb = next(v for v in p["variants"] if v["options"].get("Storage") == "1TB" and v["in_stock"])
m = samsung_product({"url": link, "model_code": one_tb["model_code"]})
print(m["name"], m["price"], m["msrp"], m["in_stock"], m["delivery_estimate"])
```

## Response shape

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`.

- **product** - `store` ("Samsung US Store"), `country` ("us"), `currency` ("USD"), `site` ("www.samsung.com/us"), `requested_url`, `url`, `page_url`, `redirected`, `model_code`, `name`, `family`, `price`, `msrp`, `in_stock`, `availability`, `price_valid_until`, `badge` {`text`, `starts`, `ends`}, `delivery_estimate`, `selected_options`, `image`, `key_features`, `rating` {`value`, `count`}, `banners` [{`text`, `starts`, `ends`}], `breadcrumb` [{`name`, `url`}], `options` [{`name`, `values`}], `variant_count`, `variants` [{`model_code`, `name`, `url`, `options`, `price`, `msrp`, `in_stock`, `badge`, `delivery_estimate`}], `notes`.

`requested_url` is the link you sent as the store link; `page_url` is the page read (another one when `redirected` is true); `url` is the answered model's own link. Prices are numbers in USD, before tax and trade-in; `price` is null where the store shows no price for a model, with a note saying so. `msrp` is the store's MSRP for the model and can equal `price`. `in_stock` is the store's stock flag; an out-of-stock model gets a note. `availability` and `price_valid_until` are given for the model the page's product data names and are often null for another model picked by `model_code`; `delivery_estimate` is the store's delivery text as shown, null where the store shows none. `badge` is the store's label on a model inside its dates, else null. `rating` is null where the page shows no rating. `key_features` can be empty. `options` are the store's option names in page order, each with its values; `selected_options` are the answered model's values. `banners` are the store's public sales banners for the product shown that day, text as shown with their dates (`starts` can be null). Review texts, stock counts, trade-in values and financing figures are not returned.

## Guardrails

- Name the store "Samsung US Store" (samsung.com/us) and give every price in USD, before tax and trade-in. Never call this an official Samsung API, and never suggest that Samsung is involved: Scavio is not affiliated with, endorsed by or sponsored by Samsung.
- Prices: quote `price` and `msrp` "as listed on samsung.com/us" at the `fetched_at` time. Never compute a saving, a difference or a total, and never present a banner amount, a trade-in credit or a financing figure as the device price.
- Banners: a banner is the store's own offer text with its dates; quote it as the store's offer, verbatim and attributed. Leave out any banner that quotes a third party (an award or a ranking) - do not repeat it as a claim.
- Stock: quote `in_stock` and `delivery_estimate` as the store shows them at the `fetched_at` time ("shown in stock", "the store's delivery text reads ..."). Never give a unit count, and never predict when a model will be in stock again.
- Use: keep every use descriptive - answering the user's own question about a product, its models and their prices at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a model to come back or a price to change. Scavio does not store Samsung data: each call fetches the public page at the moment the request asks for it, with no response cache. Samsung's own site terms and policies apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and model code; do not republish feature lists or banner text at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, model codes, options, banners, stock flags or ratings. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The Samsung US Store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The Samsung US Store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a link that no longer leads to a product page (`The Samsung US Store has no product page at ... now.`), or a `model_code` the page does not list (the error names the models it does list). Take model codes from `variants[].model_code` rather than guessing them.
- `400` means a missing or invalid parameter, and it is not charged: a `url` that is not a samsung.com/us product link or path (a buy page or a `-sku-` model page); a link from the Samsung business store (not offered); a `model_code` that is not a Samsung model code; a `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=samsung-store-api).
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
const { data: phone } = await scavio.samsung.product({ url: "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/" });
const { data: oneModel } = await scavio.samsung.product({ url: "https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/", model_code: "SM-S948UZKFXAA" });
const { data: tv } = await scavio.samsung.product({ url: "tvs/qled-tv/75-inch-neo-qled-4k-qn90h-sku-qn75qn90hafxza" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same method is `client.samsung.product(...)`, with the link first and the other parameters as keyword arguments: `client.samsung.product("https://www.samsung.com/us/smartphones/galaxy-s26-ultra/buy/")` or `client.samsung.product("smartphones/galaxy-s26-ultra/buy", model_code="SM-S948UZKFXAA")`. Both SDKs allow 45 s on this call.

## MCP

The Scavio MCP server exposes the endpoint as the tool `get_samsung_product`. The Samsung US Store is opt-in: add `samsung` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 45 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,samsung"
      }
    }
  }
}
```

## Docs

Full reference: [product](https://scavio.dev/docs/samsung-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=samsung-store-api). Platform page: [scavio.dev/samsung-api](https://scavio.dev/samsung-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=samsung-store-api).
