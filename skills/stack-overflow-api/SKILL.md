---
name: stack-overflow-api
description: "Stack Overflow API: question search with tag and sort filters, trending questions, one question in full, its answers with full text, and user profiles. Stack Overflow is the question and answer site for programmers; the same calls read the other Stack Exchange sites (Server Fault, Super User, Ask Ubuntu, Mathematics). 5 endpoints, 1, 3, 4 or 9 credits each (1, 6, 9 or 19 from January 31, 2027), structured JSON. No account on Stack Overflow needed."
version: 1.0.0
tags: stack-overflow, stack-overflow-api, stackoverflow, stack-exchange, programming-questions, developer-qa, answers, server-fault, super-user, rag, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/stackoverflow-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=stack-overflow-api
---

# Stack Overflow API - Question Search, Answers, Trending, Profiles

Stack Overflow is the question and answer site for programmers; the same calls read the other Stack Exchange sites (Server Fault, Super User, Ask Ubuntu, Mathematics). This skill reads question search with tag and sort filters, trending questions, one question in full, its answers with full text, and user profiles. All 5 endpoints return structured JSON, with no Stack Overflow account.

## When to trigger

Use this skill when the user asks to:
- Search Stack Overflow for an error message or a how-to question
- Read a question with its answers, best score or accepted first
- See which questions are hot for a tag
- Find the top answer to an error message, with its link
- Look up a user's reputation and badges

See also: `github-api`, `hacker-news-api` and `reddit-search-api` for other developer sources.

## Limits to know first

- **Lists carry no question text.** `/post` has it.
- Code in the text loses its indentation. Open the link for the original.
- Links to a single answer (`/a/123`) are refused: send the question link.
- A bare number needs `site` when the question is not on Stack Overflow.
- A question or user that does not exist answers an unbilled `503`, not a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=stack-overflow-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=stack-overflow-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Stack Overflow calls cost 1 to 9 credits (1 to 19 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/stackoverflow/search` | 3 per page (6 from January 31, 2027) | Questions that match a keyword, 20 a page, with score, answer count, views and tags. Works on the other Stack Exchange sites too. The full question text is in the post endpoint. |
| `POST /api/v1/stackoverflow/trending` | 3 per page (6 from January 31, 2027) | Questions that are hot now, or the top voted, newest, recently active, or hot this week or month, 20 a page. Can be limited to tags. |
| `POST /api/v1/stackoverflow/post` | 1 | One question with its full text, score, views, tags and the id of the accepted answer. |
| `POST /api/v1/stackoverflow/post/answers` | 9 per page (19 from January 31, 2027) | The answers to a question with their full text, 20 a page, highest score first unless sort says otherwise. |
| `POST /api/v1/stackoverflow/profile` | 4 (9 from January 31, 2027) | A user: reputation, gold, silver and bronze badges, location, website and when the account was created. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword`, optionally `tag` and `sort`; rows carry the score, the answer count and `accepted_answer_id`.
2. `/post` with the question's `url` for the full text (1 credit).
3. `/post/answers` for the answers, highest score first (9 credits for 20, 19 from January 31, 2027).

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search` | What to search for. Example: `python asyncio` |
| `site` | no | `/search`, `/trending`, `/post`, `/post/answers`, `/profile` | Stack Exchange site: stackoverflow (default), serverfault, superuser, askubuntu, math, . Example: `stackoverflow` |
| `tag` | no | `/search`, `/trending` | Only questions with this tag. Several, up to 5, separated by semicolons: python;asyncio. Example: `python` |
| `sort` | no | `/search` | Default relevance. One of `relevance`, `votes`, `newest`, `active` |
| `sort` | no | `/trending` | Default hot. week and month are the hot questions of that period. One of `hot`, `week`, `month`, `votes`, `newest`, `active` |
| `url` | yes | `/post`, `/post/answers` | Question link, or the question's number together with site. Example: `https://stackoverflow.com/questions/11227809` |
| `sort` | no | `/post/answers` | Default votes. One of `votes`, `newest`, `active` |
| `user_id` | yes | `/profile` | User number, or a profile link. Example: `22656` |
| `cursor` | no | `/search`, `/trending`, `/post/answers` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/stackoverflow/post \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://stackoverflow.com/questions/11227809"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/stackoverflow/post",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"url": "https://stackoverflow.com/questions/11227809"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Stack Overflow does not show is `null`.

### `/post`

Body `{"url": "https://stackoverflow.com/questions/11227809"}`, `data`, abridged:

```json
{
  "id": "11227809",
  "url": "https://stackoverflow.com/questions/11227809/why-is-conditional-processing-of-a-sorted-array-faster-than-of-an...",
  "title": "Why is conditional processing of a sorted array faster than of an unsorted array?",
  "score": 27550,
  "answer_count": 25,
  "view_count": 2084206,
  "is_answered": true,
  "accepted_answer_id": "11227902",
  "tags": [
    "java",
    "c++"
  ],
  "created_at": "2012-06-27T13:51:36Z",
  "edited_at": "2026-04-08T05:35:32Z",
  "last_activity_at": "2026-09-04T02:36:50Z",
  "text": "In this C++ code, sorting the data (before the timed region) makes the primary loop ~6x faster: #include <algo..."
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `posts[]` {`id`, `url`, `title`, `score`, `answer_count`, `view_count`, `is_answered`, `accepted_answer_id`, `tags[]`, `created_at`, `edited_at`, `last_activity_at`, `author` {`user_id`, `display_name`, `reputation`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/trending`**: `posts[]` {`id`, `url`, `title`, `score`, `answer_count`, `view_count`, `is_answered`, `accepted_answer_id`, `tags[]`, `created_at`, `edited_at`, `last_activity_at`, `author` {`user_id`, `display_name`, `reputation`, `avatar_url`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].accepted_answer_id`.
- **`/post`**: `id`, `url`, `title`, `score`, `answer_count`, `view_count`, `is_answered`, `accepted_answer_id`, `tags[]`, `created_at`, `edited_at`, `last_activity_at`, `author` {`user_id`, `display_name`, `reputation`, `avatar_url`}, `text`.
- **`/post/answers`**: `answers[]` {`id`, `question_id`, `text`, `score`, `is_accepted`, `created_at`, `edited_at`, `last_activity_at`, `author` {`user_id`, `display_name`, `reputation`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/profile`**: `user_id`, `display_name`, `url`, `avatar_url`, `location`, `external_url`, `reputation`, `gold_badge_count`, `silver_badge_count`, `bronze_badge_count`, `accept_rate`, `created_at`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Stack Overflow has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=stack-overflow-api).
- `502` / `503`: Stack Overflow did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
