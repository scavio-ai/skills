---
name: nextdoor-api
description: "Nextdoor API: city pages with residents, average age and income, homeowner share and FAQs, neighborhood and agency pages with name and description, and the list of a city's neighborhoods. Nextdoor (nextdoor.com) is a neighborhood network; this skill reads its public city, neighborhood and public agency pages only. 2 endpoints, 1 credit each (2 from January 31, 2027), structured JSON. No account on Nextdoor needed."
version: 1.0.0
tags: nextdoor, nextdoor-api, neighborhoods, neighborhood-data, city-data, local-data, real-estate-research, demographics, us-cities, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/nextdoor-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=nextdoor-api
---

# Nextdoor API - City, Neighborhood and Public Agency Pages

Nextdoor (nextdoor.com) is a neighborhood network; this skill reads its public city, neighborhood and public agency pages only. This skill reads city pages with residents, average age and income, homeowner share and FAQs, neighborhood and agency pages with name and description, and the list of a city's neighborhoods. All 2 endpoints return structured JSON, with no Nextdoor account.

## When to trigger

Use this skill when the user asks to:
- Get Nextdoor's public figures for a city: residents, average age and income, homeowner share
- List the neighborhoods of a city
- Read the public Nextdoor page of a neighborhood or a public agency

See also: `zillow-property-data`, `redfin-property-data` and `google-maps-api` for homes and local businesses.

## Limits to know first

- **No neighbor profiles, no posts.** They are private and not offered.
- **Business pages are refused**, and state pages have no list.
- Full figures are on city pages only. Neighborhood and agency pages carry name, description (it can be cut short) and image; the other fields are null.
- Slow: 29 to 51 seconds measured.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=nextdoor-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=nextdoor-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Nextdoor call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/nextdoor/profile` | 1 (2 from January 31, 2027) | A public Nextdoor page of a city, a neighborhood or a public agency such as a police department. City pages carry the most: residents, average age and income, homeowner share, scores, counts of neighborhoods, groups and classifieds, and FAQs. Neighborhood and agency pages carry name, description and image; the other fields are null. |
| `POST /api/v1/nextdoor/city/neighborhoods` | 1 per page (2 from January 31, 2027) | The first 50 neighborhoods of a city on Nextdoor with their page links, in alphabetical order, 25 a page. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/profile` with a city page link for the city's figures.
2. `/city/neighborhoods` with the same link for the neighborhoods and their page links, 25 a page.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `url` | yes | `/profile` | Link of a city, neighborhood or agency-detail page. Example: `https://nextdoor.com/city/austin--tx/` |
| `url` | yes | `/city/neighborhoods` | Link of a city page. Example: `https://nextdoor.com/city/austin--tx/` |
| `cursor` | no | `/city/neighborhoods` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/nextdoor/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://nextdoor.com/city/austin--tx/"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/nextdoor/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"url": "https://nextdoor.com/city/austin--tx/"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Nextdoor does not show is `null`.

### `/profile`

Body `{"url": "https://nextdoor.com/city/austin--tx/"}`, `data`, abridged:

```json
{
  "name": "Austin",
  "type": "city",
  "url": "https://nextdoor.com/city/austin--tx/",
  "description": "Austin, Texas is a vibrant city known for its live music scene and tech industry. Nextdoor Neighbors appreciat...",
  "image_url": "https://us1-photo.nextdoor.com/post_photos/78/00/78009ff8dcc529305ad80999b08d841c.jpg",
  "state": "Texas",
  "country_code": "US",
  "latitude": 30.306861051474662,
  "longitude": -97.75547714199763,
  "resident_count": 958202,
  "average_age": 34,
  "average_income": "$87K",
  "homeowner_share": "44%",
  "affordability_score": 60,
  "friendliness_score": 86,
  "neighborhood_count": 859,
  "local_group_count": 1909,
  "classified_count": 433335,
  "event_count": 0,
  "faqs": [
    {
      "question": "What do people in Austin like to do for fun?",
      "answer": "Nextdoor Neighbors in Austin rate their top interests as dogs, home improvement & diy, walking, gardening & la..."
    },
    {
      "question": "Is Austin a good place to live?",
      "answer": "The top reasons Nextdoor Neighbors love Austin are: community, dog friendly, family friendly, friendly, neighb..."
    }
  ]
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `name`, `type`, `url`, `description`, `image_url`, `state`, `country_code`, `latitude`, `longitude`, `resident_count`, `average_age`, `average_income`, `homeowner_share`, `affordability_score`, `friendliness_score`, `neighborhood_count`, `local_group_count`, `classified_count`, `event_count`, `faqs[]` {`question`, `answer`}.
- **`/city/neighborhoods`**: `neighborhoods[]` {`name`, `url`, `city`}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Nextdoor has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=nextdoor-api).
- `502` / `503`: Nextdoor did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
