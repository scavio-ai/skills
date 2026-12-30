---
name: product-hunt-api
description: "Product Hunt API: the products launching today, one product with rating, review and follower counts, its reviews, and the votes of one launch. Product Hunt (producthunt.com) is a site where new software and tech products are launched, voted on and reviewed. 4 endpoints, 1 or 2 credits each (1, 2 or 4 from January 31, 2027), structured JSON. No account on Product Hunt needed."
version: 1.0.0
tags: product-hunt, product-hunt-api, producthunt, product-launches, startups, saas, new-products, product-reviews, upvotes, competitor-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/producthunt-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=product-hunt-api
---

# Product Hunt API - Today's Launches, Products, Reviews, Votes

Product Hunt (producthunt.com) is a site where new software and tech products are launched, voted on and reviewed. This skill reads the products launching today, one product with rating, review and follower counts, its reviews, and the votes of one launch. All 4 endpoints return structured JSON, with no Product Hunt account.

## When to trigger

Use this skill when the user asks to:
- See what launches on Product Hunt today
- Look up a product's rating, review count, followers and topics
- Read what reviewers like and dislike about a product
- Get the vote count and rank of the day of a launch

See also: `hacker-news-api` for Show HN launches, `g2-software-reviews-api` and `capterra-reviews-api` for software reviews.

## Limits to know first

- **`/trending` carries no votes, rank or topics.** Votes come from `/launch`.
- **`/launch` needs the launch number**, the `post_id` in a site's Product Hunt badge. It is not the `id` that `/product` returns.
- `/product/reviews` returns up to 20 reviews as shown on the page, with no further pages, however many a product has.
- `/product` took 14 to 66 seconds in our measurements. No keyword search.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=product-hunt-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=product-hunt-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Product Hunt calls cost 1 to 2 credits (1 to 4 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/producthunt/trending` | 1 per page (2 from January 31, 2027) | Products launching on Product Hunt today, 20 a page: name, tagline and link. Votes are not included, and the order is not the ranking. |
| `POST /api/v1/producthunt/product` | 2 (4 from January 31, 2027) | A Product Hunt product: name, tagline, description, website, topics, rating, review and follower counts, and its latest launch. |
| `POST /api/v1/producthunt/product/reviews` | 1 (2 from January 31, 2027) | Up to 20 reviews of a product as shown on its page: star ratings out of 5, what the reviewer likes and dislikes, tagged pros and cons, votes and author. Not every review of a much-reviewed product is included. |
| `POST /api/v1/producthunt/launch` | 1 | One Product Hunt launch by its number: name, tagline, current vote count, whether it was featured, and its rank of the day when it placed. A site's Product Hunt badge carries the number as post_id. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/trending` for today's launches. The order is not the ranking.
2. `/product` with the product's link or short name (`notion`) for rating, topics and followers.
3. `/product/reviews` for pros, cons and star ratings.
4. `/launch` with a launch number for the votes.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `url` | yes | `/product`, `/product/reviews` | Product link, or its short name (notion). Example: `https://www.producthunt.com/products/notion` |
| `launch_id` | yes | `/launch` | Launch number, or a badge link that carries post_id. Example: `106091` |
| `cursor` | no | `/trending` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/producthunt/product \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "notion"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/producthunt/product",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"url": "notion"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Product Hunt does not show is `null`.

### `/product`

Body `{"url": "notion"}`, `data`, abridged:

```json
{
  "id": "106091",
  "slug": "notion",
  "name": "Notion",
  "tagline": "The all-in-one workspace",
  "description": "Notion is an all-in-one workspace that combines note-taking, project management, and task organization. It all...",
  "url": "https://www.producthunt.com/products/notion",
  "website": "https://www.notion.so",
  "topics": [
    "Note and writing apps",
    "Project management software"
  ],
  "rating": 4.83,
  "review_count": 1428,
  "follower_count": 19223,
  "is_top_product": true,
  "latest_launch": {
    "name": "Notion Notetaker",
    "launched_at": "2026-12-05T08:01:00Z"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/trending`**: `products[]` {`name`, `tagline`, `url`, `created_at`}, `next_cursor`, `has_more`.
- **`/product`**: `id`, `slug`, `name`, `tagline`, `description`, `url`, `website`, `topics[]`, `rating`, `review_count`, `follower_count`, `is_top_product`, `latest_launch` {`name`, `launched_at`}.
- **`/product/reviews`**: `reviews[]` {`id`, `rating`, `ease_of_use_rating`, `value_rating`, `positive`, `negative`, `pros[]`, `cons[]`, `vote_count`, `created_at`, `author` {`username`, `display_name`, `headline`}}.
- **`/launch`**: `id`, `name`, `tagline`, `url`, `vote_count`, `is_featured`, `daily_rank`. Empty in our capture: `daily_rank`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Product Hunt has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=product-hunt-api).
- `502` / `503`: Product Hunt did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
