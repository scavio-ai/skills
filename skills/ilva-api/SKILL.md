---
name: ilva-api
description: ILVA API for ILVA, the Danish furniture and interior retailer (ilva.dk in Denmark, DKK; ilva.se in Sweden, SEK). One product by its product link or by ILVA's article number (Varenummer on ilva.dk, Artikelnummer on ilva.se, full like 1080583-5642948877 or the base number 1080583), with the delivery boxes of the chosen variant - how many packages it ships in and each box's label (A, B, C), width, height and length in cm and weight in kg - for van and trailer planning, freight quotes, carrying and assembly planning; plus price, ILVA's own previous price, online availability, every variant with its article number, price and link, the assembled dimensions and weight, images and description, in the store's language (on 2026-12-12 the Eiklund Vitrineskab, article 1080583-5642948877, read 7,799 DKK on ilva.dk in 3 boxes of 17.4, 24.5 and 23.9 kg, the longest 179 cm; the Eiklund Vitrinskåp on ilva.se read 9,999 SEK in 2 boxes). 1 endpoint, 1 credit, a not-found included; usually 2 to 10 s, article-number lookups up to about 18 s, allow 180 s. ILVA Iceland (ilva.is), search, categories, store stock, delivery dates and price history are not offered.
version: 1.0.0
tags: ilva, ilva-api, ilva-dk, ilva-se, ilva-denmark, ilva-sweden, ilva-furniture, ilva-mobler, ilva-product-data, ilva-prices, ilva-article-number, ilva-varenummer, ilva-artikelnummer, ilva-packaging, ilva-package-dimensions, ilva-box-dimensions, ilva-delivery-boxes, furniture, furniture-api, danish-furniture, scandinavian-furniture, furniture-dimensions, package-dimensions, box-dimensions, parcel-dimensions, shipping-dimensions, flat-pack, delivery-packages, package-weight, van-planning, trailer-planning, freight-quote, logistics, assembly-planning, home-furnishing, interior, denmark, sweden, dkk, sek, product-data, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/ilva-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ilva-api

---

# ILVA API (ilva.dk, ilva.se) - Furniture Delivery Box Dimensions and Weights, Prices, Article Number Lookup

Read one product of ILVA, the Danish furniture and interior retailer, on its Danish store (ilva.dk, DKK) or its Swedish store (ilva.se, SEK), by product link or by ILVA's article number. The answer carries the delivery boxes of the chosen variant: how many packages it ships in, and each box's width, height, length and weight. One endpoint, structured JSON, 1 credit.

`country` picks the store. Each is that store's own products, prices and text:

| `country` | Store | Currency | Language |
|---|---|---|---|
| `dk` (default) | ilva.dk, Denmark | DKK | Danish |
| `se` | ilva.se, Sweden | SEK | Swedish |

ILVA Iceland (ilva.is) is a different site and is not offered: a link to it is an uncharged `400`. Scavio is not affiliated with or endorsed by ILVA; this skill reads ILVA's public product pages on request.

**The job this skill is for: what boxes an ILVA product arrives in, and what it costs.** Before a buyer picks up a sideboard in a van or a trailer, books a freight quote or plans who carries what up the stairs, they need the size and weight of every box, not only the assembled size. `packaging.packages` lists them one entry per box, as ILVA shows them on the product page, next to the price, availability, variants and assembled `dimensions`.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** `credits_used` in the response is the truth. Failed calls (`502`, `503`) and refused inputs (`400`) are not charged; a not-found (`404`) is charged.
- **Speed.** Usually 2 to 10 s; an article-number lookup can take up to about 18 s. Allow a client timeout of 180 s.
- **Boxes belong to one variant.** The variant is the link's `?variant=`, the article number's variant, else the product's first variant. Another color or finish can ship in other boxes or list them in another order: for its boxes, send that variant's `article_number` or `url` from `variants[]`.
- **A box's `length` is its long side.** It is ILVA's Dybde (ilva.dk) or Djup (ilva.se). `width` is Bredde / Bredd and `height` is Højde / Höjd.
- **No totals.** The API returns each box, not a total load. Any total weight or volume is your own arithmetic over `packages`, and the boxes together can weigh more than the assembled product.
- **`packaging` can be `null`.** Small items such as a cushion show no package section on ILVA's page; `warnings` then says so. `dimensions` is `null` the same way when the page shows no Mål / Mått section.
- **Online availability only.** `available` is ILVA's online flag. There is no store stock, no delivery date and no delivery price.

Not available: ILVA Iceland, keyword search, categories, store stock, delivery dates and costs, reviews, price history, carts and checkout.

Why not the official API: ILVA publishes no public product API. This skill reads ILVA's public product pages on request instead, with no account.

See also: `ikea-api` for IKEA packages and weights by article number on 55 markets, and `maisons-du-monde-api`, `wayfair-api` and `ashley-furniture-api` for other furniture retailers.

## When to trigger

Use this skill when the user asks to:
- Find out how many boxes an ILVA sofa, sideboard, cabinet, table or bed is delivered in, and each box's size and weight
- Check whether an ILVA order fits in a car, van or trailer, or gather box sizes and weights for a freight quote
- Read an ILVA product by its link or its Varenummer / Artikelnummer: price, previous price, availability, variants, assembled size
- Read the same product's other variant (color, finish, size) with its own boxes
- Read an ILVA product on the Swedish store, in SEK

Do not use it for ILVA Iceland, or to search ILVA by keyword: the user needs a product link or an article number first.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ilva-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ilva-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An ILVA call costs 1 credit, so 50 credits cover up to 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoint

Base URL: `https://api.scavio.dev`. Allow 180 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/ilva/product` | One product by link or article number: price, previous price, availability, every variant with its article number, images, description, the assembled dimensions, and the delivery boxes of the chosen variant with each box's size and weight | 1 |

## Workflow

1. **Get the product.** Take the product link the user has (`https://ilva.dk/products/...` or `https://ilva.se/products/...`), or the article number on the product page (Varenummer on ilva.dk, Artikelnummer on ilva.se). With an article number for the Swedish store, send `country` `se`.
2. **Read the boxes.** `packaging.number_of_packages` and `packaging.packages[]`: `label`, `dimensions.width`, `dimensions.height`, `dimensions.length` (the long side) and `weight`. Quote the `text` values as ILVA writes them; compute with `value`.
3. **Check the variant.** `variant_title` and `article_number` say which variant the boxes belong to. If the user means another color or finish, send that entry of `variants[]` (its `article_number` or `url`) and read its boxes.
4. **Plan the load.** Any total weight, the longest box or a fit check against a vehicle's load space is your arithmetic over `packages`; say so, and keep a margin.

## Parameters

| Parameter | Description |
|---|---|
| `url` | An ILVA product link on ilva.dk or ilva.se, `/products/<handle>`, optionally with `?variant=<id>` for one variant, e.g. `https://ilva.dk/products/eiklund-vitrineskab-1`. The link's store picks the country. Send `url` or `article_number`, not both |
| `article_number` | Or ILVA's article number as the product page shows it: full, e.g. `1080583-5642948877` (that variant), or the base number `1080583` (the product's first variant) |
| `country` | `dk` (default) or `se`. Needed with `article_number` for the Swedish store. With `url` it must match the link's store, or be left out |

Send the article number as a string.

## Examples

Both captured on 2026-12-12, abridged (images, description and notes left out), as shown by ILVA.

### By link, on ilva.dk

`/product` with `{"url": "https://ilva.dk/products/eiklund-vitrineskab-1"}`:

```json
{
  "country": "dk",
  "currency": "DKK",
  "handle": "eiklund-vitrineskab-1",
  "product_id": "10729629942099",
  "url": "https://ilva.dk/products/eiklund-vitrineskab-1?variant=54377531539795",
  "name": "Eiklund Vitrineskab",
  "vendor": "ILVA DK",
  "type": "Vitrine",
  "price": 7799,
  "previous_price": null,
  "available": true,
  "article_number": "1080583-5642948877",
  "variant_id": "54377531539795",
  "variant_title": "Mat natur Eg finér",
  "variants": [
    { "variant_id": "54377531539795", "article_number": "1080583-5642948877", "title": "Mat natur Eg finér", "price": 7799, "previous_price": null, "available": true, "url": "https://ilva.dk/products/eiklund-vitrineskab-1?variant=54377531539795" },
    { "variant_id": "54377531572563", "article_number": "1080583-5643324623", "title": "Mat røgfarvet Eg finér", "price": 7799, "previous_price": null, "available": true, "url": "https://ilva.dk/products/eiklund-vitrineskab-1?variant=54377531572563" }
  ],
  "dimensions": {
    "width": null,
    "depth": { "text": "40 cm", "value": 40 },
    "height": { "text": "190 cm", "value": 190 },
    "length": { "text": "90 cm", "value": 90 },
    "diameter": null,
    "weight": { "text": "57.1 kg", "value": 57.1 }
  },
  "packaging": {
    "number_of_packages": 3,
    "packages": [
      { "label": "A", "box_number": 1, "boxes_per_unit": 3, "dimensions": { "width": { "text": "47 cm", "value": 47 }, "height": { "text": "8 cm", "value": 8 }, "length": { "text": "179 cm", "value": 179 }, "diameter": null }, "weight": { "text": "17.4 kg", "value": 17.4 }, "quantity": 1 },
      { "label": "B", "box_number": 2, "boxes_per_unit": 3, "dimensions": { "width": { "text": "54 cm", "value": 54 }, "height": { "text": "8.8 cm", "value": 8.8 }, "length": { "text": "178 cm", "value": 178 }, "diameter": null }, "weight": { "text": "24.5 kg", "value": 24.5 }, "quantity": 1 },
      { "label": "C", "box_number": 3, "boxes_per_unit": 3, "dimensions": { "width": { "text": "46.5 cm", "value": 46.5 }, "height": { "text": "17 cm", "value": 17 }, "length": { "text": "94.5 cm", "value": 94.5 }, "diameter": null }, "weight": { "text": "23.9 kg", "value": 23.9 }, "quantity": 1 }
    ]
  }
}
```

The link had no `?variant=`, so the first variant is shown and `notes` says the product has 2 variants. Report it as "Eiklund Vitrineskab in Mat natur Eg finér, 7,799 DKK on ilva.dk, available online, delivered in 3 boxes: A 179 x 47 x 8 cm, 17.4 kg; B 178 x 54 x 8.8 cm, 24.5 kg; C 94.5 x 46.5 x 17 cm, 23.9 kg". The two long boxes need a load space of at least 179 cm, and the three weigh 65.8 kg together by your own sum, more than the 57.1 kg the assembled cabinet weighs.

### By article number, on ilva.se

`/product` with `{"article_number": "1080587-5642948881", "country": "se"}`: `name` "Eiklund Vitrinskåp", `currency` "SEK", `price` 9999, `variant_title` "Matt natur Ekfanér", assembled `height` 140 cm and `weight` 46.4 kg. Its packaging, as shown by ILVA:

```json
{
  "number_of_packages": 2,
  "packages": [
    { "label": "A", "box_number": 1, "boxes_per_unit": 2, "dimensions": { "width": { "text": "75.5 cm", "value": 75.5 }, "height": { "text": "12.3 cm", "value": 12.3 }, "length": { "text": "128.5 cm", "value": 128.5 }, "diameter": null }, "weight": { "text": "29.7 kg", "value": 29.7 }, "quantity": 1 },
    { "label": "B", "box_number": 2, "boxes_per_unit": 2, "dimensions": { "width": { "text": "45.5 cm", "value": 45.5 }, "height": { "text": "15.5 cm", "value": 15.5 }, "length": { "text": "104 cm", "value": 104 }, "diameter": null }, "weight": { "text": "23.1 kg", "value": 23.1 }, "quantity": 1 }
  ]
}
```

The Swedish store sells its own model under its own article number (1080587 here, 1080583 on ilva.dk) and its own boxes. Never carry a price, an article number or a box from one store to the other.

A link or an article number that ILVA does not have is a charged `404` (1 credit).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ilva_product(body):
    # Usually 2 to 10 s, an article-number lookup up to about 18 s
    r = requests.post(f"{BASE}/api/v1/ilva/product", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. By link on ilva.dk (1 credit)
p = ilva_product({"url": "https://ilva.dk/products/eiklund-vitrineskab-1"})["data"]
print(p["name"], p["variant_title"], p["price"], p["currency"], "available" if p["available"] else "not available")
for box in (p["packaging"] or {}).get("packages", []):
    d = box["dimensions"]
    print(box["label"], d["length"]["text"], d["width"]["text"], d["height"]["text"], box["weight"]["text"])

# 2. The other variant's boxes (1 credit)
other = next(v for v in p["variants"] if v["article_number"] != p["article_number"])
q = ilva_product({"article_number": other["article_number"]})["data"]
print(q["variant_title"], q["packaging"]["number_of_packages"] if q["packaging"] else "no package section")

# 3. By article number on ilva.se (1 credit)
s = ilva_product({"article_number": "1080587-5642948881", "country": "se"})["data"]
print(s["name"], s["price"], s["currency"], s["packaging"]["number_of_packages"])
```

## Response shape

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`.

- **product** - `country`, `currency`, `handle`, `product_id`, `url`, `name`, `vendor`, `type`, `description`, `images`, `price`, `previous_price`, `available`, `article_number`, `variant_id`, `variant_title`, `variants` [{`variant_id`, `article_number`, `title`, `price`, `previous_price`, `available`, `url`}], `dimensions` {`width`, `depth`, `height`, `length`, `diameter`, `weight`}, `packaging` {`number_of_packages`, `packages` [box]}, `warnings` (only when something is missing), `notes`.
- **box** - `label` (A, B, C ... as ILVA names the package), `box_number` (1, 2, 3 ... in ILVA's order), `boxes_per_unit` (the number of boxes listed for the variant), `dimensions` {`width`, `height`, `length`, `diameter`}, `weight`, `quantity`.
- **measure** - every size and weight is {`text`, `value`}: `text` as ILVA writes it, `value` a number in cm or kg; a measure ILVA does not give is `null`.

Prices are numbers in the store's currency (7799 is 7,799 DKK). `previous_price` is ILVA's own struck-through price, `null` when ILVA shows none; it is not a discount Scavio computed. `dimensions` is the assembled size from the page's Mål / Mått section, `null` when the page has none. `packaging` is `null` when the page shows no package section for the variant. `name`, `type`, `variant_title` and `description` are in the store's language. `notes` restates the limits.

## Guardrails

- Name the store on first mention, e.g. "ILVA Denmark (ilva.dk)", and give every price in the answer's `currency`. Never call this an official ILVA API, and never suggest that ILVA is involved: Scavio is not affiliated with or endorsed by ILVA.
- Boxes: name the variant they belong to. Never apply one variant's boxes to another, and never carry boxes or article numbers between ilva.dk and ilva.se.
- Sizes: quote `text`; a box's `length` is its long side. A load plan, a total weight or a fit check is your own calculation from the returned boxes: say so, and do not promise that an order fits a vehicle.
- Prices: every price is "as shown by ILVA" at the `fetched_at` time. State a reduction only when `previous_price` is there, and quote both figures. Never convert between DKK and SEK.
- Availability: `available` is ILVA's online flag at the `fetched_at` time, not store stock, a hold or a delivery date.
- Use: keep every use descriptive - answering the user's own question about a product, its price or its boxes at the moment they ask. Scavio does not store ILVA data: each call fetches the public page at the moment the request asks for it, with no response cache. ILVA's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name, variant and article number; do not republish images or product text at length.
- Read-only: this skill never signs in, adds to a cart or buys anything.
- Never fabricate prices, article numbers, box sizes or weights. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: neither or both of `url` and `article_number`; a link that is not an ilva.dk or ilva.se product link (ilva.is included); a `?variant=` that is not a number; an article number not shaped like `1080583-5642948877` or `1080583`; a `country` other than `dk` or `se`, or one that does not match the link's store.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged (1 credit): no product at that link, a `?variant=` the product does not have, or an article number the store does not carry. Check the store: an ilva.dk article number is not found on ilva.se.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ilva-api).
- `502` and `503` mean ILVA could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait before trying again.
- A `200` with `packaging` or `dimensions` `null` is an answer, not a failure: `warnings` says the page shows no such section. Do not retry it.
- Allow a client timeout of 180 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.125.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: dk } = await scavio.ilva.product({ url: "https://ilva.dk/products/eiklund-vitrineskab-1" });
const { data: se } = await scavio.ilva.product({ article_number: "1080587-5642948881", country: "se" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same method is `client.ilva.product(...)`, with the same parameter names as keyword arguments: `client.ilva.product(url="https://ilva.dk/products/eiklund-vitrineskab-1")`, `client.ilva.product(article_number="1080587-5642948881", country="se")`. Allow 180 s.

## MCP

The Scavio MCP server exposes the endpoint as the tool `get_ilva_product`. ILVA is opt-in: add `ilva` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.126.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ilva"
      }
    }
  }
}
```

## Docs

Full reference: [product](https://scavio.dev/docs/ilva-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=ilva-api). Platform page: [scavio.dev/ilva-api](https://scavio.dev/ilva-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ilva-api).
