---
name: doordash-api
description: List the DoorDash restaurants of a US city, all cuisines or one, with rating, review count, price range and address, and read one restaurant with its whole current menu, every item with its price in USD, regular price and offer, as structured JSON. US restaurants. 2 endpoints, 2 credits each.
version: 1.0.0
tags: doordash, doordash-api, doordash-menu, restaurant-menu, menu-prices, restaurants, restaurant-data, food-delivery, menu-data, restaurant-ratings, opening-hours, local-data, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/doordash-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=doordash-api
---

# DoorDash API - Restaurants, Menus, Prices

Read public restaurant and menu data from DoorDash (doordash.com) in the US as JSON. List the restaurants of a city, all cuisines or one, then open a restaurant to read its whole current menu with prices, rating, address and hours. Prices are in USD. Scavio is not affiliated with DoorDash.

## When to trigger

Use this skill when the user asks to:
- List DoorDash restaurants in a US city, or only the ones of a cuisine such as Mexican or Thai
- Compare DoorDash restaurants of a city by rating, review count or price range
- Read a DoorDash restaurant's menu with item names, descriptions and prices
- Find what an item costs on DoorDash at one restaurant or several
- See which menu items have a struck price or an offer such as 2 for $19.95
- Read a DoorDash restaurant's address, phone, hours, or whether it offers delivery and pickup

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=doordash-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=doordash-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls, incomplete menus and refused inputs are free. A city, cuisine or restaurant DoorDash does not have, and a shop without a menu, is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/doordash/stores` | 2 | Up to 50 restaurants DoorDash lists for a US city, all cuisines or one: store id, name, link, cuisine, rating, review count, price range, address and image. Also the cuisine values the city's page links to. |
| `POST /api/v1/doordash/store` | 2 | One restaurant by link or id: its whole current menu by section, with item names, descriptions, prices, offers and images, plus rating, address, phone, hours, delivery, pickup and DashPass. |

A call usually takes 2 to 25 seconds. Set a client timeout of 100 seconds on both.

## Workflow

1. **List restaurants** with `/stores` and a `city` such as `Phoenix, AZ`.
2. **Get others.** There is no second page. Send a `cuisine` from `cuisines` in the answer, such as `mexican`, to get that cuisine's restaurants.
3. **Open a restaurant** with its `store_id` or `url` on `/store`. Rows of `/stores` have no menu items.

## Parameters

### `/stores`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `city` | string | yes | US city with its two-letter state, such as `Phoenix, AZ` or `phoenix-az`, or a DoorDash city link. |
| `cuisine` | string | no | A DoorDash cuisine, such as `mexican`, `thai` or `bakery`. `cuisines` in the answer lists some. Leave it out for the city's main list. |

### `/store`

Send `url` or `store_id`, not both.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A DoorDash restaurant link, such as `https://www.doordash.com/store/rainbow-donuts-phoenix-2160069/`. |
| `store_id` | string or integer | no | Instead of `url`: `store_id` from `/stores`, such as `2160069`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`.

- **The list changes.** DoorDash can answer the same city with a different list on the next call. A restaurant missing from one answer can still be on DoorDash.
- **Who is in the list.** It can include nearby cities, so check `city` of each row. It can also include a few grocery or convenience shops, which have no menu to read.
- **Price.** `price` is DoorDash's menu price before fees. It can differ from the restaurant's own price.
- **Starting price.** `price_from` true means DoorDash shows a starting price, such as $18.29+.
- **Regular price.** `regular_price` is the struck price, `null` without one.
- **Offers.** `offer` is an offer on several at once, such as `2 for $19.95`. `price` is then what one costs.
- **No price.** `price` is `null` for the few items DoorDash shows without one, such as chopsticks or sauces. It does not mean free.
- **Sections.** An item can be in two sections, such as Most Ordered and its own. `item_count` at the top counts it once; `item_count` of a section counts that section. Use `item_id` to drop repeats.
- **Current menu only.** `menu` names the menu shown now, with its hours. `other_menus` names the menus DoorDash shows at other hours, such as Breakfast or Late Night, without their items. Call again during those hours to read them.
- **Open now.** `open_now` is `null` when DoorDash does not say.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/doordash"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def call(endpoint, body):
    r = requests.post(f"{BASE}/{endpoint}", headers=HEADERS, json=body, timeout=100)
    r.raise_for_status()
    return r.json()["data"]

found = call("stores", {"city": "Phoenix, AZ", "cuisine": "mexican"})
for s in found["stores"]:
    print(s["store_id"], s["name"], s["city"], s["rating"], s["review_count"])

place = call("store", {"store_id": "2160069"})
print(place["name"], place["item_count"], "items")
seen = set()
for section in place["sections"]:
    for item in section["items"]:
        if item["item_id"] not in seen:
            seen.add(item["item_id"])
            print(section["name"], item["name"], item["price"], item["offer"])
```

`data` of `/stores` for Mexican restaurants in Phoenix, read on 2027-01-02. `stores` had 45 rows and `cuisines` 36 values; both are cut here. Lists and ratings change, so call again for current values.

```json
{
  "platform": "DoorDash",
  "country": "us",
  "currency": "USD",
  "city": "phoenix-az",
  "cuisine": "mexican",
  "count": 45,
  "stores": [
    {
      "position": 1,
      "store_id": "21709",
      "name": "Filiberto's Mexican Food",
      "url": "https://www.doordash.com/store/21709/",
      "cuisine": "Mexican",
      "rating": 4.4,
      "review_count": 12204,
      "price_range": "$",
      "address": "3033 East Indian School Road",
      "city": "Phoenix",
      "state": "AZ",
      "image": "https://doordash-static.s3.amazonaws.com/media/store/header/0b1c6152-79c3-4ccd-b5fc-728d8a9db802.jpg"
    },
    {
      "position": 2,
      "store_id": "25041120",
      "name": "Filiberto's Mexican Food",
      "url": "https://www.doordash.com/store/25041120/",
      "cuisine": "Mexican",
      "rating": 4.6,
      "review_count": 459,
      "price_range": "$$",
      "address": "2700 West Van Buren Street",
      "city": "Phoenix",
      "state": "AZ",
      "image": "https://doordash-static.s3.amazonaws.com/media/store/header/6f343bc0-1760-4ab5-a661-7b2c853e2009.jpg"
    },
    {
      "position": 3,
      "store_id": "593642",
      "name": "Filiberto's Mexican Food",
      "url": "https://www.doordash.com/store/593642/",
      "cuisine": "Breakfast Burrito",
      "rating": 4.5,
      "review_count": 14143,
      "price_range": "$$",
      "address": "8825 South Jewel Street",
      "city": "Tempe",
      "state": "AZ",
      "image": "https://doordash-static.s3.amazonaws.com/media/photos/e89b61fc-9726-4c31-8e23-c1f7d93c1964-retina-large-jpeg"
    }
  ],
  "cuisines": [
    "african",
    "american",
    "asian",
    "bakery",
    "barbecue",
    "brazilian"
  ]
}
```

Part of `data` of `/store` for one restaurant, read the same day. The menu had 11 sections and 78 items; sections, items, days and some fields are cut here.

```json
{
  "platform": "DoorDash",
  "country": "us",
  "store_id": "2160069",
  "name": "Rainbow Donuts",
  "url": "https://www.doordash.com/store/2160069/",
  "currency": "USD",
  "cuisines": [
    "Donuts",
    "Sandwiches",
    "Breakfast",
    "Burritos"
  ],
  "rating": 4.6,
  "review_count": 654,
  "price_range": "$$",
  "city": "Phoenix",
  "state": "AZ",
  "open_now": true,
  "hours": [
    {
      "day": "monday",
      "hours": [
        "4 AM - 9:45 PM"
      ]
    }
  ],
  "offers_delivery": true,
  "offers_pickup": true,
  "dashpass": true,
  "menu": {
    "menu_id": "2364543",
    "name": "Full Menu",
    "hours": "4:00 AM - 9:25 PM"
  },
  "other_menus": [],
  "item_count": 78,
  "sections": [
    {
      "name": "Most Ordered",
      "item_count": 12,
      "items": [
        {
          "item_id": "859836331",
          "name": "Dozen Donut Holes",
          "description": "Soft, bite-sized donut holes with a light glaze, offering a dozen delightful treats.",
          "price": 4.99,
          "price_from": false,
          "regular_price": null,
          "offer": null,
          "badge": null,
          "image": "https://doordash-static.s3.amazonaws.com/media/photosV2/52231161-c840-4b85-a7ce-a1a9d59ba4fc-retina-large.JPG"
        },
        {
          "item_id": "859836326",
          "name": "Dozen Donut mixed",
          "description": "A mixed dozen of raised, cake, devil's food, filled, buttermilk, and old-fashioned donuts.",
          "price": 21.99,
          "price_from": false,
          "regular_price": null,
          "offer": null,
          "badge": null,
          "image": "https://doordash-static.s3.amazonaws.com/media/photosV2/69c027e3-8b88-47d5-b090-b5217f69f34c-retina-large.JPG"
        }
      ]
    },
    {
      "name": "Donuts",
      "item_count": 12,
      "items": [
        {
          "item_id": "859836326",
          "name": "Dozen Donut mixed",
          "description": "A mixed dozen of raised, cake, devil's food, filled, buttermilk, and old-fashioned donuts.",
          "price": 21.99,
          "price_from": false,
          "regular_price": null,
          "offer": null,
          "badge": null,
          "image": "https://doordash-static.s3.amazonaws.com/media/photosV2/69c027e3-8b88-47d5-b090-b5217f69f34c-retina-large.JPG"
        },
        {
          "item_id": "859836325",
          "name": "1/2 Dozen Donuts",
          "description": "A mix of six donuts featuring glazed, chocolate with sprinkles, vanilla with sprinkles, and a cruller.",
          "price": 11.99,
          "price_from": false,
          "regular_price": null,
          "offer": null,
          "badge": null,
          "image": "https://doordash-static.s3.amazonaws.com/media/ugc/7e8f548b-a993-4b4b-8401-b26660cb538c.jpeg"
        }
      ]
    }
  ]
}
```

## Not available

- Delivery fee, service fee and delivery time.
- Item options and extras.
- Review text and promo codes.
- Items of the menus shown at other hours.
- Grocery and convenience shops: only restaurants have a menu here.
- Search by address, or a second page of a city's list.
- Other countries and currencies: US restaurants only, in USD.
- Alerts when a menu or price changes.

For Uber Eats, use the `uber-eats-api` skill with the same key. It returns every menu of a restaurant, also those of other hours. For restaurants in the United Arab Emirates, use `talabat-api`.

## Guardrails

- Never fabricate restaurants, menu items, prices, ratings or hours. Only return data the API returned.
- `null` means DoorDash did not show the value there. It is not zero.
- Say that prices are DoorDash's menu prices before fees, not the total of an order.
- Do not present the list of a city as every restaurant on DoorDash there.
- Every call costs 2 credits. Ask before opening many restaurants.
- Include the restaurant link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means DoorDash does not have this city, cuisine or restaurant, or the link is a shop without a menu. For a cuisine the message names some it has. It is charged like a normal call, so do not retry it unchanged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=doordash-api).
- `502` / `503` mean DoorDash could not be read right now. Not charged; retry after a few seconds. A few listed restaurants have no menu on DoorDash's website and answer `502` every time, so stop after two or three tries.

## SDKs

```bash
pip install scavio==0.147.0
npm install scavio@0.146.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.doordash.stores({ city: "Phoenix, AZ", cuisine: "mexican" });
const { data: place } = await scavio.doordash.store({ store_id: "2160069" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.doordash.stores(city="Phoenix, AZ", cuisine="mexican")` and `client.doordash.store(store_id="2160069")`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_doordash_restaurants` and `get_doordash_menu`. DoorDash is opt-in: add `doordash` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.152.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,doordash"
      }
    }
  }
}
```

## Docs

- [DoorDash Restaurants](https://scavio.dev/docs/doordash-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=doordash-api)
- [DoorDash Menu](https://scavio.dev/docs/doordash-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=doordash-api)
- [DoorDash API overview](https://scavio.dev/doordash-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=doordash-api)
