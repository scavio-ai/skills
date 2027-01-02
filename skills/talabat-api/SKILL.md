---
name: talabat-api
description: Find the areas Talabat delivers to in the United Arab Emirates, list the restaurants and shops that deliver to one area with rating, delivery fee, minimum order and delivery time as its website shows them, and read one branch with its whole menu and prices in AED, in English or Arabic, as structured JSON. UAE only. 3 endpoints, 1 credit each.
version: 1.0.0
tags: talabat, talabat-api, talabat-uae, talabat-menu, uae, dubai, abu-dhabi, sharjah, restaurant-menu, menu-prices, restaurants, food-delivery, delivery-fee, arabic, aed, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/talabat-areas?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api
---

# Talabat API - UAE Restaurants, Menus, Delivery Fees

Talabat (talabat.com) works by delivery area, and so does this skill: find the area, list who delivers there, then open one branch for its menu. It covers the United Arab Emirates, with prices in AED and names in English or Arabic. Scavio is not affiliated with Talabat.

## When to trigger

Use this skill when the user asks to:
- Find out who delivers to an area of Dubai, Abu Dhabi, Sharjah or another UAE city on Talabat
- Count or compare the restaurants of an area by cuisine, rating, delivery fee, minimum order or delivery time
- Read the menu of a Talabat restaurant with AED prices and discounts
- Compare menu prices between branches of a chain, or between restaurants in the UAE
- Get Talabat restaurant names, cuisines or dishes in Arabic
- Look up a Talabat area id

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. All three usually take 2 to 15 seconds; allow 100 seconds in the client.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/talabat/areas` | 1 | The delivery areas of the UAE, about 700, or those of one city: area id, name, city, coordinates and link. |
| `POST /api/v1/talabat/stores` | 1 | Who delivers to one area, 15 a page, all or one cuisine: name, branch, rating, open now, delivery fee, minimum order, delivery minutes, coordinates. Also the total, the last page and the cuisine values of the area. |
| `POST /api/v1/talabat/store` | 1 | One branch with its whole menu: sections, items, prices, prices before a discount and images, plus rating, cuisines and whether it takes cash and cards. |

Charged: every answer, a page after the last one (it is empty), and a `404` for an area, cuisine or store Talabat does not have or for a supermarket. Free: failed calls, incomplete menus and refused inputs.

## Workflow

1. **Get the area id.** Call `/areas` with a `city` and match the name the user gave. Area ids do not change with the language, so keep the list for the session.
2. **List the area.** Call `/stores` with `area_id`. Read `total` and `max_page` before going further: a busy area has hundreds of pages.
3. **Filter.** Send a value of `cuisines` as `cuisine` to cut the list down.
4. **Open a branch.** Send its `store_id` to `/store`. The menu needs no area.

To find a restaurant by name, list the area with its cuisine and compare names: there is no search by name.

## Parameters

All three take `language`: `en` (default) or `ar`.

### `/areas`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `city` | string | no | One of `abu-dhabi`, `ajman`, `al-ain`, `dubai`, `fujairah`, `ras-al-khaima`, `sharjah`, `umm-al-quwain`. Leave it out for all areas. |

### `/stores`

Send `area_id` or `url`, not both.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `area_id` | integer or string | no | Area from `/areas`, such as `1207` for Al Quoz 1 in Dubai. |
| `url` | string | no | A Talabat UAE area link, such as `https://www.talabat.com/uae/restaurants/1207/al-quoz-1`. |
| `cuisine` | string | no | A value of `cuisines` in the answer, such as `pizza` or `indian`. With `language` `ar`, take the value from an Arabic answer. |
| `page` | integer | no | From 1 (default) to `max_page`. |

### `/store`

Send `store_id` or `url`, not both.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `store_id` | string or integer | no | The branch, from `/stores`, such as `643028`. |
| `url` | string | no | A Talabat UAE menu link that has the store's number, such as `https://www.talabat.com/uae/restaurant/643028/oregano?aid=1207`. A chain's page without a number is refused. |

## Reading the response

The fields below are in `data`; `credits_used` and `credits_remaining` are beside it.

In `/stores`:

- **Fee, minimum, time.** `delivery_fee` and `minimum_order` (AED) and `delivery_minutes` are what Talabat's website shows for the area when no address is given. An order can cost more. A fee of 0 is common.
- **Rating count.** From 100 up, Talabat rounds `rating_count` down to 100, 500 or 1000. Read `1000` as "1,000 or more". Below 100 it is the count shown.
- **Kind.** `kind` is `restaurant`, or `shop` for a supermarket, florist or bakery. Florists and bakeries can have a menu; supermarkets do not.
- **Sponsored.** `sponsored` true marks a paid place in the list, so a top `position` is not a quality sign.
- **Order.** It can change between calls. When you read several pages, drop repeats by `store_id`.
- **Branch and chain.** `store_id` is one branch. `brand_id` is the chain, the same for all its branches.

In `/store`:

- **Discounts.** `regular_price` is the price before a discount and `price` the one now. Without a discount `regular_price` is `null`.
- **Price set by options.** `price` is `null` and `priced_by_options` is `true` when the cost depends on what is chosen.
- **Options.** `has_options` true means the item has choices. They are not listed.
- **Counting items.** A dish can be in "Picks for you" and in its own section. `item_count` at the top counts it once.
- **Live state.** Fee, minimum order and `open_now` are only in `/stores`.

Arabic answers keep English where Talabat has no Arabic text, which happens with some section names and dishes.

## Example

```python
import requests

API_KEY = "sk_your_key_here"  # from https://scavio.dev; use your secret store in real code
session = requests.Session()
session.headers["Authorization"] = f"Bearer {API_KEY}"

def talabat(endpoint, body):
    r = session.post(f"https://api.scavio.dev/api/v1/talabat/{endpoint}", json=body, timeout=100)
    r.raise_for_status()
    return r.json()["data"]

areas = talabat("areas", {"city": "dubai"})["areas"]
area = next(a for a in areas if a["name"] == "Al Quoz 1")

page = talabat("stores", {"area_id": area["area_id"], "cuisine": "pizza"})
print(page["total"], "stores on", page["max_page"], "pages")
for s in page["stores"]:
    print(s["store_id"], s["branch"], s["rating"], s["delivery_fee"], s["minimum_order"], s["delivery_minutes"])

menu = talabat("store", {"store_id": "643028"})
for section in menu["sections"]:
    for item in section["items"]:
        if item["regular_price"]:
            print(item["name"], item["price"], "AED, was", item["regular_price"])
        else:
            print(item["name"], item["price"], "AED")
```

The samples were read on 2027-01-02 and are shortened. Fees, menus and lists change, so call again for current values.

`/areas` for Dubai, 2 of 220 areas:

```json
{
  "platform": "Talabat",
  "country": "ae",
  "language": "en",
  "city": "dubai",
  "count": 220,
  "areas": [
    {
      "area_id": 1184,
      "name": "Al Hudaiba",
      "city": "Dubai",
      "latitude": 25.24252,
      "longitude": 55.2793,
      "url": "https://www.talabat.com/uae/restaurants/1184/al-hudaiba"
    },
    {
      "area_id": 1207,
      "name": "Al Quoz 1",
      "city": "Dubai",
      "latitude": 25.168862,
      "longitude": 55.252862,
      "url": "https://www.talabat.com/uae/restaurants/1207/al-quoz-1"
    }
  ]
}
```

`/stores` for Al Quoz 1 without a cuisine, 3 of the 15 rows of page 1 and 6 of 178 cuisines:

```json
{
  "platform": "Talabat",
  "country": "ae",
  "language": "en",
  "currency": "AED",
  "area_id": 1207,
  "area": "Al Quoz 1",
  "city": "Dubai",
  "cuisine": null,
  "total": 7679,
  "page": 1,
  "max_page": 512,
  "count": 15,
  "stores": [
    {
      "position": 1,
      "store_id": "801631",
      "name": "TOSTCU BEY RESTAURANT",
      "branch": "Tostcu Bey Restaurant, Nad Al Sheba 1",
      "brand_id": "720584",
      "kind": "restaurant",
      "url": "https://www.talabat.com/uae/restaurant/801631/tostcu-bey-restaurant-nad-al-sheba-1?aid=1207",
      "cuisines": [
        "Turkish",
        "International",
        "Arabic"
      ],
      "rating": 4,
      "rating_count": 100,
      "open_now": true,
      "delivery_fee": 0,
      "minimum_order": 20,
      "delivery_minutes": 32,
      "sponsored": true,
      "latitude": 25.1724375,
      "longitude": 55.3076875,
      "image": "https://talabat.dhmedia.io/image/talabat/restaurants/logo639120241908780003.jpg?width=180"
    },
    {
      "position": 11,
      "store_id": "13283",
      "name": "Hardee's, Al Quoz Industrial Area 1",
      "branch": "Hardee's, Al Quoz Industrial Area 1",
      "brand_id": "1991",
      "kind": "restaurant",
      "url": "https://www.talabat.com/uae/restaurant/13283/hardees-al-quoz-industrial-area-1?aid=1207",
      "cuisines": [
        "Burgers",
        "Fast Food",
        "Sandwiches"
      ],
      "rating": 4.8,
      "rating_count": 1000,
      "open_now": true,
      "delivery_fee": 9,
      "minimum_order": 23,
      "delivery_minutes": 50,
      "sponsored": false,
      "latitude": 25.106596,
      "longitude": 55.228164,
      "image": "https://talabat.dhmedia.io/image/talabat/restaurants/Hardees_Logo_V_Black_636723656755848903.jpg?width=180"
    },
    {
      "position": 14,
      "store_id": "1300276",
      "name": "OAX Cafe",
      "branch": "OAX Cafe, Jumeirah Village Circle - JVC",
      "brand_id": "1290527",
      "kind": "restaurant",
      "url": "https://www.talabat.com/uae/restaurant/1300276/oax-cafe-jumeirah-village-circle-jvc?aid=1207",
      "cuisines": [
        "Cafe",
        "Beverages",
        "Coffee"
      ],
      "rating": 5,
      "rating_count": 7,
      "open_now": true,
      "delivery_fee": 0,
      "minimum_order": 20,
      "delivery_minutes": 50,
      "sponsored": false,
      "latitude": 25.0572747,
      "longitude": 55.2090701,
      "image": "https://talabat.dhmedia.io/image/talabat/restaurants/Resized_Logo639312963734103242.jpg?width=180"
    }
  ],
  "cuisines": [
    "acai",
    "accessories",
    "afghani",
    "african",
    "american",
    "arabic"
  ]
}
```

`/store` for one branch, 2 of 17 sections with 2 items each:

```json
{
  "platform": "Talabat",
  "country": "ae",
  "language": "en",
  "store_id": "643028",
  "name": "Oregano",
  "branch": "Oregano, Al Quoz 1",
  "brand_id": "367",
  "kind": "restaurant",
  "url": "https://www.talabat.com/uae/restaurant/643028/oregano?aid=1207",
  "currency": "AED",
  "cuisines": [
    "Italian",
    "Pizza",
    "Pasta",
    "European"
  ],
  "rating": 4.7,
  "rating_count": 1000,
  "latitude": 25.15880832231953,
  "longitude": 55.26954215321869,
  "accepts_cash": true,
  "accepts_card": true,
  "logo": "https://talabat.dhmedia.io/image/talabat/restaurants/revised_20_Years_Display_639258419424016901.jpg?width=180",
  "image": "https://talabat.dhmedia.io/image/talabat/restaurants/Oregano_Cover_Image_Aggre639267861821289756.jpg?width=750",
  "item_count": 153,
  "sections": [
    {
      "name": "Combos",
      "item_count": 6,
      "items": [
        {
          "item_id": "1001002624634",
          "name": "Lunch Deal - Pasta",
          "description": "Any Pasta + 2 Slices Garlic Bread + 1 Drink",
          "price": 49,
          "priced_by_options": false,
          "regular_price": null,
          "has_options": true,
          "image": "https://talabat.dhmedia.io/image/talabat/Menuitems/F90BAD71D86C7CC00335DC3BDEF05811"
        },
        {
          "item_id": "1001002624635",
          "name": "Uno Pasta Deal",
          "description": "Any 1 Salad or Starter + Pasta",
          "price": 74,
          "priced_by_options": false,
          "regular_price": null,
          "has_options": true,
          "image": "https://talabat.dhmedia.io/image/talabat/Menuitems/971A24EE285019239BF4964E7EC0602A"
        }
      ]
    },
    {
      "name": "Starters",
      "item_count": 17,
      "items": [
        {
          "item_id": "1001003230103",
          "name": "Truffle Mushroom Braid",
          "description": "Freshly baked with stuffed mushroom duxelle, truffle cream & parmesan",
          "price": 32,
          "priced_by_options": false,
          "regular_price": null,
          "has_options": true,
          "image": "https://talabat.dhmedia.io/image/talabat/Menuitems/FC767DCB231BCC2A2FF8B0FE5A491E2F"
        },
        {
          "item_id": "1001002624640",
          "name": "Garlic Bread",
          "description": "Crunchy baguette toasted with garlic butter",
          "price": 24,
          "priced_by_options": false,
          "regular_price": null,
          "has_options": true,
          "image": "https://talabat.dhmedia.io/image/talabat/Menuitems/34581CAB057B554107976A3C9653693F"
        }
      ]
    }
  ]
}
```

## Not available

- Other Talabat countries: Kuwait, Qatar, Bahrain, Oman, Egypt, Jordan and Iraq are not covered.
- The exact fee for an address, and the service fee.
- What the options of an item are and cost.
- Products of supermarkets.
- Phone numbers and opening hours. `/stores` says only whether a place is open now.
- Review text and voucher codes.
- Alerts when a menu, fee or price changes.

For restaurants in the US, use `doordash-api` or `uber-eats-api` with the same key.

## Guardrails

- Never fabricate areas, restaurants, dishes, prices or fees. Report only what the API returned.
- Never call `delivery_fee` the final or exact fee. Say it is what Talabat shows for the area without an address.
- Name the currency: every amount is in AED.
- Say "1,000 or more ratings", not "1,000 ratings".
- Reading a whole area can take hundreds of calls at 1 credit each. Tell the user `max_page` and ask first.
- Link the `url` of the branch in the answer.

## Failure handling

| Status | Meaning | Charged |
|---|---|---|
| `400` | A wrong or missing input, such as an unknown city or a link outside the UAE. The message names it. | no |
| `401` | No API key, or an invalid one. | no |
| `404` | No such area, cuisine or store on Talabat UAE, or the store is a supermarket. Correct the input before calling again. For a cuisine the message names some the area has. | yes |
| `429` | Too many requests or a usage limit. Wait; see [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api). | no |
| `502`, `503` | Talabat could not be read, or a menu was incomplete. Try again after a few seconds. | no |

## SDKs

```bash
pip install scavio==0.147.0
npm install scavio@0.146.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: dubai } = await scavio.talabat.areas({ city: "dubai" });
const { data: list } = await scavio.talabat.stores({ area_id: 1207, cuisine: "pizza" });
const { data: menu } = await scavio.talabat.store({ store_id: "643028", language: "ar" });
```

Python has the same three: `client.talabat.areas(city="dubai")`, `client.talabat.stores(area_id=1207, cuisine="pizza")` and `client.talabat.store(store_id="643028", language="ar")`, with `from scavio import ScavioClient` and `client = ScavioClient(timeout=100)`.

## MCP

Three tools of the Scavio MCP server do the same work: `get_talabat_areas`, `search_talabat_restaurants` and `get_talabat_menu`. Turn them on with `talabat` in `SCAVIO_PLATFORMS` and give tool calls 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.152.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,talabat"
      }
    }
  }
}
```

## Docs

- [Talabat Areas](https://scavio.dev/docs/talabat-areas?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api)
- [Talabat Restaurants](https://scavio.dev/docs/talabat-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api)
- [Talabat Menu](https://scavio.dev/docs/talabat-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api)
- [Talabat API overview](https://scavio.dev/talabat-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=talabat-api)
