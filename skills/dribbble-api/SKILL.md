---
name: dribbble-api
description: "Dribbble API: shot search by keyword, designers and studios for hire filtered by specialty, location, rating and budget, and designer profiles. Dribbble (dribbble.com) is a network where designers show their work (shots) and get hired. 3 endpoints, 1 or 3 credits each (2 or 6 from January 31, 2027), structured JSON. No account on Dribbble needed."
version: 1.0.0
tags: dribbble, dribbble-api, design-inspiration, ui-design, designers, design-agencies, freelancers, shots, talent-sourcing, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/dribbble-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=dribbble-api
---

# Dribbble API - Shot Search, Designers for Hire, Profiles

Dribbble (dribbble.com) is a network where designers show their work (shots) and get hired. This skill reads shot search by keyword, designers and studios for hire filtered by specialty, location, rating and budget, and designer profiles. All 3 endpoints return structured JSON, with no Dribbble account.

## When to trigger

Use this skill when the user asks to:
- Search Dribbble shots for design inspiration
- Find designers or studios for hire by specialty, location, rating or budget
- Look up a designer's or a studio's profile

See also: `behance-api` for more creatives by keyword.

## Limits to know first

- `/search/users` filters by specialty, not by name or keyword.
- **`/profile` can take close to a minute.**
- A profile can lack avatar, rating, name or bio; those fields are null then.
- View and like counts from about 1,000 up are rounded, as Dribbble shows them (85.5k).

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=dribbble-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=dribbble-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Dribbble calls cost 1 to 3 credits (2 to 6 from January 31, 2027); the table below has each price.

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

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/dribbble/search` | 1 per page (2 from January 31, 2027) | Shots (design works) that match a keyword, 24 a page and up to 72, with image, tags, views, likes and the designer. |
| `POST /api/v1/dribbble/search/users` | 1 per page (2 from January 31, 2027) | Designers and studios for hire, up to 30 a page, by specialty, location, rating and budget, with rating, review count, starting price and response time. |
| `POST /api/v1/dribbble/profile` | 3 (6 from January 31, 2027) | A designer or studio: name, bio, avatar, location, follower count and rating, where the profile shows them. Takes up to a minute. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword` for shots, up to 72. Sort them yourself by `view_count` or `like_count`.
2. `/search/users` with `category`, `location`, `min_rating` or `min_budget` for designers with rating, review count, starting price and response time.
3. `/profile` for one designer or studio (3 credits, 6 from January 31, 2027).

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search` | What to search for. Example: `dashboard` |
| `category` | no | `/search/users` | Specialty of the designer. One of `animation`, `branding`, `illustration`, `mobile`, `print`, `product-design`, `typography`, `web-design` |
| `location` | no | `/search/users` | City, region or country of the designer. Example: `London` |
| `min_rating` | no | `/search/users` | Lowest rating, 1 to 4 stars. 1 to 4 |
| `min_budget` | no | `/search/users` | Lowest project budget in US dollars. 0 to 10000 |
| `pro_only` | no | `/search/users` | Only accounts with Dribbble Pro |
| `username` | yes | `/profile` | Dribbble username, with or without @, or a profile link. Example: `halolab` |
| `cursor` | no | `/search`, `/search/users` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/dribbble/search/users \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/dribbble/search/users",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Dribbble does not show is `null`.

### `/search/users`

Body `{}`, one row of `users`, abridged:

```json
{
  "user_id": "466659",
  "username": "halolab",
  "display_name": "HALO LAB",
  "url": "https://dribbble.com/halolab",
  "avatar_url": "https://cdn.dribbble.com/users/466659/avatars/normal/4e6b9d4db149e0da0376ead046699a2d?1796040717",
  "location": "Warsaw, Poland",
  "is_pro": true,
  "rating": 4.9,
  "review_count": 158,
  "projects_completed": 161,
  "services_count": 15,
  "starting_price": "From $3,000/project",
  "response_time": "Responds in about 1 hour"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `posts[]` {`id`, `url`, `title`, `image_url`, `is_animated`, `tags[]`, `view_count`, `like_count`, `comment_count`, `author` {`username`, `display_name`, `url`, `is_pro`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].comment_count`.
- **`/search/users`**: `users[]` {`user_id`, `username`, `display_name`, `url`, `avatar_url`, `location`, `is_pro`, `rating`, `review_count`, `projects_completed`, `services_count`, `starting_price`, `response_time`}, `next_cursor`, `has_more`.
- **`/profile`**: `user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `location`, `follower_count`, `rating`. Empty in our capture: `avatar_url`, `rating`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Dribbble has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=dribbble-api).
- `502` / `503`: Dribbble did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
