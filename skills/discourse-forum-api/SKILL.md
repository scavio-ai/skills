---
name: discourse-forum-api
description: "Discourse Forum API: the topics with the latest activity, keyword search across posts and replies, and a topic with its first posts in full text. Discourse is forum software; this skill reads four public AI and developer forums that run on it: Hugging Face, PyTorch, OpenAI Community and Cursor. 3 endpoints, 3, 6 or 7 credits each (5, 13 or 14 from January 31, 2027), structured JSON. No account on Discourse needed."
version: 1.0.0
tags: discourse, discourse-api, discourse-forum, hugging-face-forum, pytorch-forum, openai-community, cursor-forum, developer-forum, ai-developers, rag, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/discourse-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=discourse-forum-api
---

# Discourse Forum API - Hugging Face, PyTorch, OpenAI and Cursor Forums

Discourse is forum software; this skill reads four public AI and developer forums that run on it: Hugging Face, PyTorch, OpenAI Community and Cursor. This skill reads the topics with the latest activity, keyword search across posts and replies, and a topic with its first posts in full text. All 3 endpoints return structured JSON, with no Discourse account.

## When to trigger

Use this skill when the user asks to:
- Search the Hugging Face, PyTorch, OpenAI or Cursor forum for a problem or a model
- See what developers are asking on those forums now
- Read a forum topic with its first replies

See also: `stack-overflow-api`, `github-api` and `reddit-search-api` for other developer sources.

## Limits to know first

- **Only these four forums**, not any Discourse site: `huggingface` (default), `pytorch`, `openai`, `cursor`.
- `/topic` returns at most the first 20 posts and has no further pages. Later posts can be found through `/search`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=discourse-forum-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=discourse-forum-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Discourse calls cost 3 to 7 credits (5 to 14 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/discourse/latest` | 7 per page (14 from January 31, 2027) | The topics with the latest activity on the Hugging Face, PyTorch, OpenAI or Cursor forum, 30 a page, with view, reply and like counts. |
| `POST /api/v1/discourse/search` | 6 per page (13 from January 31, 2027) | Posts and replies that match a keyword on one of the four forums, 50 a page, with the matching excerpt and the topic each belongs to. |
| `POST /api/v1/discourse/topic` | 3 (5 from January 31, 2027) | A topic with its view, reply and like counts and its first posts in full text, up to 20. Post 1 is the opening post. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword` and `forum` for posts and replies with the matching excerpt.
2. `/topic` with the topic's `url` for the full text of its first posts.
3. `/latest` with `forum` for the topics with the latest activity.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `forum` | no | `/latest`, `/search`, `/topic` | Forum: huggingface (default), pytorch, openai or cursor. One of `huggingface`, `pytorch`, `openai`, `cursor` |
| `keyword` | yes | `/search` | What to search for. Example: `qwen` |
| `url` | yes | `/topic` | Topic link, or the topic's number together with forum. Example: `https://discuss.huggingface.co/t/some-topic/193250` |
| `cursor` | no | `/latest`, `/search` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/discourse/latest \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"forum": "huggingface"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/discourse/latest",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"forum": "huggingface"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Discourse does not show is `null`.

### `/latest`

Body `{"forum": "huggingface"}`, one row of `topics`, abridged:

```json
{
  "id": "194014",
  "forum": "huggingface",
  "url": "https://discuss.huggingface.co/t/can-you-tell-an-ai-agent-to-think-harder-how-would-you-test-move-checking-aft...",
  "title": "Can you tell an AI agent to think harder? How would you test move checking after 684 legal submissions?",
  "category_id": "7",
  "tags": [],
  "created_at": "2026-12-17T23:10:22Z",
  "last_reply_at": "2026-12-22T08:49:22Z",
  "view_count": 300,
  "reply_count": 19,
  "post_count": 23,
  "like_count": 2,
  "is_pinned": false,
  "is_closed": false
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/latest`**: `topics[]` {`id`, `forum`, `url`, `title`, `category_id`, `tags[]`, `created_at`, `last_reply_at`, `view_count`, `reply_count`, `post_count`, `like_count`, `is_pinned`, `is_closed`}, `next_cursor`, `has_more`. Empty in our capture: `topics[].tags`.
- **`/search`**: `posts[]` {`id`, `forum`, `post_number`, `url`, `excerpt`, `created_at`, `like_count`, `author` {`username`, `display_name`}, `topic` {`id`, `title`}}, `next_cursor`, `has_more`.
- **`/topic`**: `topic` {`id`, `forum`, `title`, `view_count`, `reply_count`, `like_count`}, `posts[]` {`id`, `post_number`, `reply_to_post_number`, `url`, `text`, `created_at`, `updated_at`, `reply_count`, `author` {`username`, `display_name`}}.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Discourse has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=discourse-forum-api).
- `502` / `503`: Discourse did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
