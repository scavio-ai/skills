---
name: uber-eats-api
description: List the restaurants Uber Eats has in a US city, by page or by cuisine, and read one restaurant with every menu it has, such as Breakfast and Lunch/Dinner, each item with its price in USD, offer and sold-out flag, plus rating, address, phone and hours, as structured JSON. US restaurants. 2 endpoints, 1 credit each.
version: 1.0.0
tags: uber-eats, ubereats, uber-eats-api, ubereats-api, uber-eats-menu, restaurant-menu, menu-prices, breakfast-menu, restaurants, restaurant-data, food-delivery, opening-hours, local-data, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/ubereats-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=uber-eats-api
---

# Uber Eats API - Restaurants, Full Menus, Prices

Two calls cover US restaurants on Uber Eats (ubereats.com). One lists the places Uber Eats shows for a city. The other opens a single restaurant and returns all of its menus at once, including the ones served at another time of day. Answers are JSON and prices are in USD. Scavio is not affiliated with Uber Eats.

## When to trigger

Use this skill when the user asks to:
- See which restaurants Uber Eats has in a US city, or which ones serve a cuisine there
- Get every menu of an Uber Eats restaurant, for example breakfast and dinner together
- Look up the Uber Eats price of a dish, or compare it between branches of a chain
- Spot sold-out items, free items or offers such as "Buy 1, get 1 free" on a menu
- Get the rating, address, phone or opening hours of a restaurant on Uber Eats

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=uber-eats-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=uber-eats-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/ubereats/stores` | 1 | Places listed for a US city, 20 a page for up to 5 pages, or one page of about 20 for a cuisine: store id, name, link, and where shown the cuisines, address, offer and image. Also the cuisine values the city has. |
| `POST /api/v1/ubereats/store` | 1 | One restaurant by link or id with all its menus, their sections and items, and its rating, price range, address, coordinates, phone, chain and hours. |

Most answers take 2 to 20 seconds. Set the client timeout to 100 seconds.

You pay for an answer, and also for a `404`: a city, cuisine or restaurant that Uber Eats does not have, or a shop without a menu. You do not pay for a failed call, an incomplete menu or a refused input.

## Workflow

1. **Start with the city.** Call `/stores` with `city`. Raise `page` up to 5 to reach as many as 100 places.
2. **Narrow by cuisine.** Pick a value from `cuisines` in that answer and send it as `cuisine`, without `page`.
3. **Read the restaurant.** Send its `store_id` or `url` to `/store`. Ratings and menus are only there.

## Parameters

### `/stores`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `city` | string | yes | US city and two-letter state (`Phoenix, AZ` or `phoenix-az`), or an Uber Eats US city link. |
| `cuisine` | string | no | One of the `cuisines` values of the city, such as `mexican`, `pizza` or `thai`. |
| `page` | integer | no | Page of the city's main list, 1 to 5. Defaults to 1. A `page` above 1 together with `cuisine` is refused. |

### `/store`

One of the two is needed. Sending both is refused.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | Uber Eats US restaurant link, such as `https://www.ubereats.com/store/taco-bell-7153-e-thomas-rd/GE3Aei6BSX-3sz4ryggrrg`. |
| `store_id` | string | no | The `store_id` of a `/stores` row, such as `GE3Aei6BSX-3sz4ryggrrg`. Upper and lower case matter. |

## Reading the response

Everything below is inside `data`. `credits_used` and `credits_remaining` stand next to it.

City list:

- **No ratings.** Uber Eats shows none in its lists, so there is no rating field here. Open the restaurant for `rating` and `review_count`.
- **Uneven rows.** `cuisines` and `address` come with the first page of a city only. `image` and `offer` are not on every page.
- **Not only restaurants.** Grocery, convenience and liquor shops can be listed, and so can places in nearby cities. The shops have no menu to read.
- **Not fixed.** The same request can list other places the next time.

Restaurant:

- **Menus.** `menus` holds each menu with its `name`, `sections` and `items`. A breakfast menu is there even when it is not breakfast time. `hours[].menu` says when each one is served, in 24-hour times; a `close` such as `02:30` is after midnight.
- **Repeats.** The same item can stand in Featured items, in its own section and in a second menu. The top `item_count` counts it once. Use `item_id` to drop repeats.
- **Price.** `price` is the Uber Eats menu price before fees, which can differ from the price in the restaurant.
- **Priced by add-ons.** With `priced_by_options` true, `price` is `null`: the item costs what the chosen options cost.
- **Free items.** `price` 0 is a real value, for things like straws or ketchup.
- **Options.** `has_options` says that an item can be customized. The options themselves are not in the answer.
- **Offers.** `offer` is the text Uber Eats shows. There is no struck price or sale price.
- **Text fields.** `review_count` is text such as `7000+`, and `calories` is text such as `410` or `920 - 1160`. Do not parse them as plain numbers. When `calories` is `null`, the `description` can still name them.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/ubereats"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"

def ubereats(endpoint, **body):
    r = requests.post(
        f"{BASE}/{endpoint}",
        headers={"Authorization": f"Bearer {API_KEY}"},
        json=body,
        timeout=100,
    )
    r.raise_for_status()
    return r.json()["data"]

city = ubereats("stores", city="Phoenix, AZ", page=1)
print("Cuisines:", ", ".join(city["cuisines"]))
for row in city["stores"]:
    print(row["store_id"], row["name"], row["address"])

r = ubereats("store", store_id="GE3Aei6BSX-3sz4ryggrrg")
print(r["name"], r["rating"], r["review_count"])
for menu in r["menus"]:
    print("==", menu["name"], menu["item_count"])
    for section in menu["sections"]:
        for item in section["items"]:
            price = "priced by add-ons" if item["priced_by_options"] else item["price"]
            print(section["name"], "|", item["name"], "|", price)
```

What the first call returned on 2027-01-02, shortened to 4 of 20 `stores` and 6 of 25 `cuisines`. The fourth row is a liquor shop, so it has no menu to open.

```json
{
  "platform": "Uber Eats",
  "country": "us",
  "currency": "USD",
  "city": "phoenix-az",
  "cuisine": null,
  "title": "Phoenix Food Delivery Near Me",
  "page": 1,
  "max_page": 5,
  "count": 20,
  "stores": [
    {
      "position": 1,
      "store_id": "-0vCGpcGRR-3z1YKJ-pafQ",
      "name": "Oscar's Taco Shop (Scottsdale)",
      "url": "https://www.ubereats.com/store/oscars-taco-shop-scottsdale/-0vCGpcGRR-3z1YKJ-pafQ",
      "cuisines": [
        "Mexican",
        "Latin American",
        "New Mexican",
        "Group Friendly"
      ],
      "address": "7150 E Thomas Rd, Scottsdale, AZ 85251",
      "offer": null,
      "image": "https://tb-static.uber.com/prod/image-proc/processed_images/6a3dc9f740c5cbe34c4379b5506667cd/08829600257ed8168dd856cafb7446c8.jpeg"
    },
    {
      "position": 2,
      "store_id": "GE3Aei6BSX-3sz4ryggrrg",
      "name": "Taco Bell (7153 E Thomas Rd)",
      "url": "https://www.ubereats.com/store/taco-bell-7153-e-thomas-rd/GE3Aei6BSX-3sz4ryggrrg",
      "cuisines": [
        "Mexican",
        "Burritos",
        "Fast Food",
        "Tacos",
        "Breakfast and Brunch"
      ],
      "address": "7153 E Thomas Rd, Scottsdale, AZ 85257",
      "offer": "Buy 1, get a free item",
      "image": "https://tb-static.uber.com/prod/image-proc/processed_images/7c2f62607f9dd76e14c89c7932663965/7d9011fd8e36c5a7ce512c5a2f2d7fe5.jpeg"
    },
    {
      "position": 3,
      "store_id": "BF40J-srQ9yXJvd4c1hUYw",
      "name": "Chick-fil-A (4105 N 44th St)",
      "url": "https://www.ubereats.com/store/chick-fil-a-4105-n-44th-st/BF40J-srQ9yXJvd4c1hUYw",
      "cuisines": [
        "Fast Food",
        "American",
        "Breakfast and Brunch",
        "Chicken"
      ],
      "address": "4105 N 44th St, Phoenix, AZ 85018",
      "offer": null,
      "image": "https://tb-static.uber.com/prod/image-proc/processed_images/7e2fa1b4e5c614cd327e1c7922b9922e/7d9011fd8e36c5a7ce512c5a2f2d7fe5.jpeg"
    },
    {
      "position": 4,
      "store_id": "GNLo8kU6UNKBKFm5vlPpHw",
      "name": "Village Liquors",
      "url": "https://www.ubereats.com/store/village-liquors/GNLo8kU6UNKBKFm5vlPpHw",
      "cuisines": [
        "Alcohol"
      ],
      "address": "3143 East Greenway Road, Phoenix, AZ 85032",
      "offer": "$20 off $100+",
      "image": "https://tb-static.uber.com/prod/image-proc/processed_images/a78a5f95de00da9ba34a5212c1b292bd/7d9011fd8e36c5a7ce512c5a2f2d7fe5.jpeg"
    }
  ],
  "cuisines": [
    "alcohol",
    "american",
    "asian",
    "bakery",
    "brazilian",
    "breakfast-and-brunch"
  ]
}
```

What `/store` returned that day, shortened: the Lunch/Dinner menu had 17 sections and the Breakfast menu 3, and most sections and items are left out. Menus and prices change, so call again for current values.

```json
{
  "platform": "Uber Eats",
  "country": "us",
  "store_id": "GE3Aei6BSX-3sz4ryggrrg",
  "name": "Taco Bell (7153 E Thomas Rd)",
  "url": "https://www.ubereats.com/store/taco-bell-7153-e-thomas-rd/GE3Aei6BSX-3sz4ryggrrg",
  "currency": "USD",
  "cuisines": [
    "Mexican",
    "Burritos",
    "Fast Food",
    "Tacos",
    "Breakfast and Brunch"
  ],
  "rating": 4.5,
  "review_count": "7000+",
  "price_range": "$",
  "address": "7153 E Thomas Rd, Scottsdale, AZ 85257",
  "city": "Scottsdale",
  "state": "AZ",
  "zip": "85257",
  "latitude": 33.4801152,
  "longitude": -111.9272989,
  "phone": "+14809474463",
  "chain": "Taco Bell",
  "open_now": true,
  "hours": [
    {
      "days": "Sunday - Thursday",
      "open": "08:00",
      "close": "02:30",
      "menu": "Lunch/Dinner"
    },
    {
      "days": "Sunday - Thursday",
      "open": "08:00",
      "close": "10:30",
      "menu": "Breakfast"
    },
    {
      "days": "Friday",
      "open": "11:00",
      "close": "03:30",
      "menu": "Lunch/Dinner"
    },
    {
      "days": "Saturday",
      "open": "08:00",
      "close": "03:30",
      "menu": "Lunch/Dinner"
    },
    {
      "days": "Saturday",
      "open": "08:00",
      "close": "10:30",
      "menu": "Breakfast"
    }
  ],
  "offers_delivery": true,
  "offers_pickup": true,
  "image": "https://tb-static.uber.com/prod/image-proc/processed_images/7c2f62607f9dd76e14c89c7932663965/5e48b5818af0117f322d7c4ae77977a8.jpeg",
  "item_count": 151,
  "menus": [
    {
      "name": "Lunch/Dinner",
      "item_count": 134,
      "sections": [
        {
          "name": "Featured items",
          "item_count": 18,
          "items": [
            {
              "item_id": "2c2d1676-a438-55e9-ab32-811df405748d",
              "name": "Chicken Quesadilla",
              "description": "A large flour tortilla filled with a blend of mozzarella, pepperjack, and cheddar cheeses, grilled, marinated all-white-meat chicken, Creamy Jalapeño sauce, and grilled to perfection. (490 cal.)",
              "price": 9.02,
              "priced_by_options": false,
              "calories": null,
              "offer": null,
              "badge": "#1 most liked",
              "sold_out": false,
              "has_options": true,
              "image": "https://tb-static.uber.com/prod/image-proc/processed_images/2414cea1935c5811e4ccde28a17d7b99/d03e52b3c8af19d8fa8222e23efd9cfa.jpeg"
            },
            {
              "item_id": "f97f6706-983f-5930-b9c2-f85bf52d6248",
              "name": "Crunchwrap Supreme®",
              "description": "A warm flour tortilla filled with seasoned beef, warm Nacho Cheese sauce, a crispy tostada shell, lettuce, diced tomatoes, and reduced-fat sour cream folded into our signature Crunchwrap form and grilled to go (530 cal.)",
              "price": 9.02,
              "priced_by_options": false,
              "calories": null,
              "offer": null,
              "badge": "#2 most liked",
              "sold_out": false,
              "has_options": true,
              "image": "https://tb-static.uber.com/prod/image-proc/processed_images/198d946cb23b6df8ff296b3f9a1a2623/d03e52b3c8af19d8fa8222e23efd9cfa.jpeg"
            }
          ]
        }
      ]
    },
    {
      "name": "Breakfast",
      "item_count": 62,
      "sections": [
        {
          "name": "Breakfast",
          "item_count": 18,
          "items": [
            {
              "item_id": "2e84e0e2-010f-5634-837f-7107700083b3",
              "name": "Cheesy Toasted Breakfast Burrito Sausage",
              "description": "A grilled flour tortilla filled with delicious sausage, fluffy cage-free eggs, and warm Nacho Cheese sauce. Eggs are American Humane Society™ Certified cage-free. (350 cal.)",
              "price": 2.67,
              "priced_by_options": false,
              "calories": null,
              "offer": null,
              "badge": null,
              "sold_out": false,
              "has_options": true,
              "image": "https://tb-static.uber.com/prod/image-proc/processed_images/3865f1742887fabfca2728ded8f9e063/d03e52b3c8af19d8fa8222e23efd9cfa.jpeg"
            }
          ]
        },
        {
          "name": "Sauce Packets",
          "item_count": 5,
          "items": [
            {
              "item_id": "5c0897c0-a54e-5f9b-a812-d6fa41b8f3ae",
              "name": "Avocado Verde Salsa Sauce Packet",
              "description": "A smooth, mildly spicy salsa crafted with real avocado and tomatillos, delivering a perfect balance of tangy brightness made to complement our slow-roasted chicken. The Avocado Verde Salsa Packet is available while supplies last. (50 cal.)",
              "price": 0.24,
              "priced_by_options": false,
              "calories": null,
              "offer": null,
              "badge": null,
              "sold_out": false,
              "has_options": false,
              "image": "https://tb-static.uber.com/prod/image-proc/processed_images/ed7c7a01f493f8c4dae2cd29ff1be4bc/d03e52b3c8af19d8fa8222e23efd9cfa.jpeg"
            },
            {
              "item_id": "fb8f0c27-f85d-572e-aa77-82e35c568d7d",
              "name": "Fire Sauce Packet",
              "description": "Limit of 15 (0 cal.)",
              "price": 0,
              "priced_by_options": false,
              "calories": null,
              "offer": null,
              "badge": null,
              "sold_out": false,
              "has_options": false,
              "image": "https://tb-static.uber.com/prod/image-proc/processed_images/bf1d6d8be5d49f54ebd647eea346b86b/d03e52b3c8af19d8fa8222e23efd9cfa.jpeg"
            }
          ]
        }
      ]
    }
  ]
}
```

## Uber Eats or DoorDash

The `doordash-api` skill reads DoorDash with the same key. The two answer differently:

| | Uber Eats | DoorDash |
|---|---|---|
| Menus | Every menu of the restaurant | The menu on now; the others by name and hours |
| City list | 20 a page, 5 pages | Up to 50 in one call, no second page |
| Rating in the city list | No | Yes |
| Credits per call | 1 | 2 |

The same restaurant has a different id on each. For restaurants in the United Arab Emirates, use `talabat-api`.

## Not available

- What an order costs in the end: no delivery fee, service fee or delivery time.
- The choices behind `has_options`, and their prices.
- Review text, and promo codes.
- Shelves of grocery, convenience and liquor shops.
- Restaurants near a street address, or outside the US.
- Alerts on menu or price changes.

## Guardrails

- Never fabricate restaurants, dishes, prices, ratings or hours. Use only what the API returned.
- Call a price "the Uber Eats menu price, before fees". It is not the order total.
- Do not call an item free when `price` is `null`. Only `price` 0 is free.
- Ratings need one `/store` call per restaurant, 1 credit each. Ask before rating a whole city.
- Give the restaurant's `url` with the answer so the user can check it.

## Failure handling

- `400`: a parameter is missing or wrong, or the restaurant is outside the US. The message says which. Free.
- `401`: the API key is missing or invalid.
- `404`: Uber Eats does not have this city, cuisine or restaurant, or the link is a shop without a menu. Charged, so change the input before another try. For a cuisine, call `/stores` without it to see the values the city has.
- `429`: a rate or usage limit. Wait first. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=uber-eats-api).
- `502` / `503`: Uber Eats could not be read, or the menu came back incomplete. Free; try again after a few seconds.

## SDKs

```bash
pip install scavio==0.147.0
npm install scavio@0.146.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: city } = await scavio.ubereats.stores({ city: "Phoenix, AZ", page: 2 });
const { data: restaurant } = await scavio.ubereats.store({ store_id: "GE3Aei6BSX-3sz4ryggrrg" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) call `client.ubereats.stores(city="Phoenix, AZ", cuisine="mexican")` and `client.ubereats.store(store_id="GE3Aei6BSX-3sz4ryggrrg")`.

## MCP

In the Scavio MCP server the tools are `search_ubereats_restaurants` and `get_ubereats_menu`. They are opt-in: add `ubereats` to `SCAVIO_PLATFORMS`, and allow 100 s per tool call.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.152.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ubereats"
      }
    }
  }
}
```

## Docs

- [Uber Eats Restaurants](https://scavio.dev/docs/ubereats-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=uber-eats-api)
- [Uber Eats Menu](https://scavio.dev/docs/ubereats-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=uber-eats-api)
- [Uber Eats API overview](https://scavio.dev/ubereats-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=uber-eats-api)
