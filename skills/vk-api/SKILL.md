---
name: vk-api
description: "VK API: posts on the public wall of a community or user with like, comment, repost and view counts, and community details with the subscriber count. VK (VKontakte, vk.com) is the largest Russian-language social network. 2 endpoints, 1 or 4 credits each, structured JSON. No account on VK needed."
version: 1.0.0
tags: vk, vk-api, vkontakte, vk-scraper, russian-social-media, russia, wall-posts, communities, social-listening, market-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/vk-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=vk-api
---

# VK API - Community Wall Posts, Subscriber Counts

VK (VKontakte, vk.com) is the largest Russian-language social network. This skill reads posts on the public wall of a community or user with like, comment, repost and view counts, and community details with the subscriber count. All 2 endpoints return structured JSON, with no VK account.

## When to trigger

Use this skill when the user asks to:
- Read the wall posts of a VK community
- Get a VK community's subscriber count
- Research a brand or a topic in the Russian-language audience

See also: `telegram-scraper-api` for public channels.

## Limits to know first

- **Use the short name for walls.** `/user/posts` took 54 seconds with a short name and 88 with a club number, and can fail with an unbilled `503`.
- `/community` needs the number, not the short name.
- A pinned post comes first, then the newest.
- No search and no comments text.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=vk-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=vk-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. VK calls cost 1 to 4 credits; the table below has each price.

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
| `POST /api/v1/vk/user/posts` | 4 per page | Posts on the public wall of a VK community or user, up to 20 a page, with like, comment, repost and view counts. A pinned post comes first, then the newest. |
| `POST /api/v1/vk/community` | 1 | A public VK community: name, description, subscriber count, avatar and cover image. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/user/posts` with the short name (such as `vk`) for the wall, 20 posts a page.
2. `/community` with the community number for name, description and subscriber count; a post's `author.user_id` carries that number.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/user/posts` | Short name of a community or user (fastest), club number, or vk.com link. Example: `vk` |
| `community_id` | yes | `/community` | Community number, with or without club or public in front, or such a vk.com link. Example: `22822305` |
| `cursor` | no | `/user/posts` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/vk/community \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"community_id": "22822305"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/vk/community",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"community_id": "22822305"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value VK does not show is `null`.

### `/community`

Body `{"community_id": "22822305"}`, `data`, abridged:

```json
{
  "community_id": "22822305",
  "name": "ВКонтакте",
  "description": "Социальная сеть",
  "url": "https://vk.com/club22822305",
  "subscriber_count": 14182877,
  "avatar_url": "https://sun1-89.vkuserphoto.ru/s/v1/ig2/Dk9tQsSZqsasorJVrYsoLMOU3kX1wJQcK2xgJN3AHczKN9ZrmehWiyLdKkMBFRvZZCMIAS...",
  "cover_url": "https://sun1-57.vkuserphoto.ru/impf/ITpC0NGRJQfrO2LP_dFtVMfDvhT37w_jxv6oTQ/sv99SUQmQvg.jpg?size=911x364&qualit..."
}
```

### `/user/posts`

Body `{"username": "vk"}`, one row of `posts`, abridged:

```json
{
  "id": "-22822305_1743994",
  "url": "https://vk.com/wall-22822305_1743994",
  "text": "Встречайте совершенно новый ВКонтакте — это наше самое масштабное обновление. Пробуйте смело — на первом этапе...",
  "created_at": "2026-12-01T05:05:00Z",
  "like_count": 3249,
  "comment_count": 10151,
  "repost_count": 13526,
  "view_count": 1854346,
  "media_urls": [
    "https://vk.com/video-22822305_456243578"
  ],
  "author": {
    "user_id": "22822305",
    "display_name": "ВКонтакте",
    "type": "community",
    "url": "https://vk.com/vk",
    "avatar_url": "https://sun1-89.userapi.com/s/v1/ig2/Dk9tQsSZqsasorJVrYsoLMOU3kX1wJQcK2xgJN3AHczKN9ZrmehWiyLdKkMBFRvZZCMIASm9j..."
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/user/posts`**: `posts[]` {`id`, `url`, `text`, `created_at`, `like_count`, `comment_count`, `repost_count`, `view_count`, `media_urls[]`, `author` {`user_id`, `display_name`, `type`, `url`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/community`**: `community_id`, `name`, `description`, `url`, `subscriber_count`, `avatar_url`, `cover_url`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: VK has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=vk-api).
- `502` / `503`: VK did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
