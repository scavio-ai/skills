---
name: behance-api
description: "Behance API: search for designers, studios and other creatives by name or field of work, with location, company, social links, and follower, appreciation and view counts. Behance (behance.net) is Adobe's portfolio network for designers and other creatives. 1 endpoint at 1 credit (2 from January 31, 2027), structured JSON. No account on Behance needed."
version: 1.0.0
tags: behance, behance-api, designers, design-studios, creative-talent, freelancers, portfolio, talent-sourcing, design, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/behance-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=behance-api
---

# Behance API - Find Designers, Studios and Creatives by Keyword

Behance (behance.net) is Adobe's portfolio network for designers and other creatives. This skill reads search for designers, studios and other creatives by name or field of work, with location, company, social links, and follower, appreciation and view counts. The endpoint returns structured JSON, with no Behance account.

## When to trigger

Use this skill when the user asks to:
- Find designers or studios on Behance for a field such as branding or packaging
- Compare creatives by followers, appreciations and views

See also: `dribbble-api` for designers with rates and ratings, `deviantart-api` for artists.

## Limits to know first

- **Finds people and studios, not projects.** There is no project search and no profile call.
- `avatar_url` was empty in every row we captured.
- LinkedIn entries in `social_links` are Behance redirect links.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=behance-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=behance-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Behance call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/behance/search/users` | 1 per page (2 from January 31, 2027) | Designers, studios and other creatives that match a keyword (a name or a field of work), 20 a page and up to 100, with location, company, social links, and follower, appreciation and view counts. Finds people, not projects. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search/users` with `keyword`, a name or a field of work; `cursor` for the next 20.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search/users` | What to search for. Example: `branding` |
| `cursor` | no | `/search/users` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/behance/search/users \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "branding"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/behance/search/users",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"keyword": "branding"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Behance does not show is `null`.

### `/search/users`

Body `{"keyword": "branding"}`, one row of `users`, abridged:

```json
{
  "user_id": "10314151",
  "username": "brandnw",
  "display_name": "BRAND ᴺᵂ",
  "url": "https://www.behance.net/brandnw",
  "avatar_url": null,
  "company": "BRANDᴺᵂ",
  "location": "Berlin, Germany",
  "country": "Germany",
  "follower_count": 4846,
  "appreciation_count": 12812,
  "view_count": 175773,
  "social_links": [
    "http://instagram.com/brandnwbrand",
    "https://www.linkedin.com/profile-thirdparty-redirect/AgFHrSHDsrD2uwAAAZdd4f83wg8OW5gE5eeoqmuAzfD3qwerxWXEbPq7R..."
  ]
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search/users`**: `users[]` {`user_id`, `username`, `display_name`, `url`, `avatar_url`, `company`, `location`, `country`, `follower_count`, `appreciation_count`, `view_count`, `social_links[]`}, `next_cursor`, `has_more`. Empty in our capture: `users[].avatar_url`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Behance has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=behance-api).
- `502` / `503`: Behance did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
