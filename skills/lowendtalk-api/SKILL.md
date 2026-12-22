---
name: lowendtalk-api
description: "LowEndTalk API: recent discussions, discussions by category such as offers, and the full text of the replies. LowEndTalk (lowendtalk.com) is a forum about low-cost VPS and hosting offers. 3 endpoints, 1 credit each, structured JSON. No account on LowEndTalk needed."
version: 1.0.0
tags: lowendtalk, lowendtalk-api, vps-deals, hosting-offers, web-hosting, vps, server-deals, forum, discussions, hosting-reviews, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/lowendtalk-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lowendtalk-api
---

# LowEndTalk API - VPS and Hosting Offers, Discussions, Replies

LowEndTalk (lowendtalk.com) is a forum about low-cost VPS and hosting offers. This skill reads recent discussions, discussions by category such as offers, and the full text of the replies. All 3 endpoints return structured JSON, with no LowEndTalk account.

## When to trigger

Use this skill when the user asks to:
- Find current VPS and hosting offers posted on LowEndTalk
- Monitor what users say about a hosting provider
- Read the replies of a LowEndTalk discussion

See also: `nodeseek-api` for the Chinese-language hosting forum.

## Limits to know first

- **Opening posts are cut.** Lists carry about the first 300 characters (`excerpt`); no endpoint returns the full opening post.
- A list reaches back 100 discussions, 20 a page.
- The first rows can be older featured threads, so sort by `created_at` when the date matters.
- **No keyword search.**
- An unknown category answers an unbilled `503`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=lowendtalk-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=lowendtalk-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every LowEndTalk call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/lowendtalk/latest` | 1 per page | Recent discussions across LowEndTalk in the site's order, 20 a page and up to 100 in total, with title, category, author, date and the first 300 or so characters of the opening post. |
| `POST /api/v1/lowendtalk/category/posts` | 1 per page | Recent discussions in one LowEndTalk category, 20 a page and up to 100 in total, with the first 300 or so characters of the opening post. |
| `POST /api/v1/lowendtalk/post/comments` | 1 per page | Replies in a LowEndTalk discussion, oldest first, up to 30 a page, with the full text. The opening post is not among them. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/category/posts` with `category` `offers` for the hosting offers, `/latest` for all recent discussions.
2. `/post/comments` with a discussion's `url` for the replies, oldest first, with `cursor` for the next page.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `category` | yes | `/category/posts` | Category slug as in lowendtalk.com/categories/offers, e.g. offers, general, help, providers, requests. Example: `offers` |
| `url` | yes | `/post/comments` | Discussion link, or its number. Example: `https://lowendtalk.com/discussion/223558` |
| `cursor` | no | `/latest`, `/category/posts`, `/post/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/lowendtalk/category/posts \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "offers"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/lowendtalk/category/posts",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"category": "offers"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value LowEndTalk does not show is `null`.

### `/category/posts`

Body `{"category": "offers"}`, one row of `posts`, abridged, emoji removed:

```json
{
  "id": "223558",
  "url": "https://lowendtalk.com/discussion/223558/racknerd-s-black-friday-takeover-new-deals-new-tech-adminbolt-hosting...",
  "title": "RackNerd’s BLACK FRIDAY TAKEOVER! NEW DEALS, NEW TECH, AdminBolt HOSTING + HUNDREDS OF GIVEAWAYS!",
  "excerpt": "Hello LowEndTalk! RackNerd’s 2026 Black Friday event is now here! Another year, another opportunity to bring t...",
  "category": "Offers",
  "created_at": "2026-11-19T17:48:20Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/latest`**: `posts[]` {`id`, `url`, `title`, `excerpt`, `category`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`.
- **`/category/posts`**: `posts[]` {`id`, `url`, `title`, `excerpt`, `category`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`.
- **`/post/comments`**: `comments[]` {`id`, `post_id`, `text`, `text_html`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: LowEndTalk has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=lowendtalk-api).
- `502` / `503`: LowEndTalk did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
