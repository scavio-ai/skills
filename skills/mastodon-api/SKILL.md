---
name: mastodon-api
description: "Mastodon API: account lookup, an account's posts with like, reblog and reply counts, the posts trending on a server, and a server's public timeline. Mastodon is an open source social network made of many independent servers. 4 endpoints, 1 credit each (2 from January 31, 2027), structured JSON. No account on Mastodon needed."
version: 1.0.0
tags: mastodon, mastodon-api, mastodon-scraper, fediverse, mastodon-social, fosstodon, decentralized-social, trending, timeline, social-listening, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/mastodon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=mastodon-api
---

# Mastodon API - User Posts, Trending, Public Timelines

Mastodon is an open source social network made of many independent servers. This skill reads account lookup, an account's posts with like, reblog and reply counts, the posts trending on a server, and a server's public timeline. All 4 endpoints return structured JSON, with no Mastodon account.

## When to trigger

Use this skill when the user asks to:
- Read the posts of a Mastodon account
- See what is trending on a Mastodon server
- Sample the newest public posts a server sees

See also: `bluesky-api`, `lemmy-api` and `threads-net-api` for related networks.

## Limits to know first

- **`/profile` returns name, handle, server and link only:** no bio and no follower counts.
- Reblogs are marked `is_reblog` and carry no text or counts.
- **Some servers keep their public timeline closed**, mastodon.social among them, and return nothing; the default is fosstodon.org.
- Posts from other servers can lack an `id`; use `url`.
- No keyword or hashtag search.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=mastodon-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=mastodon-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Mastodon call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/mastodon/profile` | 1 (2 from January 31, 2027) | Looks up a Mastodon account: display name, full handle, server and profile link. Follower counts and the bio are not included. |
| `POST /api/v1/mastodon/user/posts` | 1 per page (2 from January 31, 2027) | An account's newest posts, up to 20 a page, with like, reblog and reply counts. Replies and reblogs can be missing, and the list can end early for accounts that post many of them. A reblog is marked is_reblog and carries no text or counts. |
| `POST /api/v1/mastodon/trending` | 1 per page (2 from January 31, 2027) | Posts trending on a Mastodon server now, up to 20 a page, with like, reblog and reply counts. |
| `POST /api/v1/mastodon/timeline` | 1 per page (2 from January 31, 2027) | The newest public posts a server sees, its own and those of other servers, 20 a page. Some servers, mastodon.social among them, keep this timeline closed and return nothing. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/user/posts` with `user@server` for an account's posts, newest first.
2. `/trending` with `instance` for a server's trending posts.
3. `/timeline` with `instance` for the newest public posts.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts` | Account with its server (user@server), or a profile link. A name without a server is looked up on mastodon.social. Example: `Mastodon@mastodon.social` |
| `instance` | no | `/trending` | Server domain. mastodon.social when left out. Example: `fosstodon.org` |
| `instance` | no | `/timeline` | Server domain. fosstodon.org when left out. Example: `fosstodon.org` |
| `cursor` | no | `/user/posts`, `/trending`, `/timeline` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/mastodon/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "Mastodon@mastodon.social"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/mastodon/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "Mastodon@mastodon.social"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Mastodon does not show is `null`.

### `/profile`

Body `{"username": "Mastodon@mastodon.social"}`, `data`, abridged:

```json
{
  "username": "Mastodon",
  "display_name": "Mastodon",
  "handle": "@Mastodon@mastodon.social",
  "instance": "mastodon.social",
  "url": "https://mastodon.social/@Mastodon"
}
```

### `/user/posts`

Body `{"username": "Mastodon@mastodon.social"}`, one row of `posts`, abridged:

```json
{
  "id": "117824890129817707",
  "url": "https://mastodon.social/@Mastodon/117824890129817707",
  "text": "How do you ensure that residents of your city are able to access up-to-date news from the city government, eve...",
  "language": "en",
  "created_at": "2026-12-21T14:59:04Z",
  "like_count": 682,
  "reblog_count": 553,
  "reply_count": 16,
  "is_reblog": false,
  "hashtags": [],
  "media_urls": [],
  "author": {
    "username": "Mastodon",
    "display_name": "Mastodon",
    "instance": "mastodon.social"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `username`, `display_name`, `handle`, `instance`, `url`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `reblog_count`, `reply_count`, `is_reblog`, `hashtags[]`, `media_urls[]`, `author` {`username`, `display_name`, `instance`}}, `next_cursor`, `has_more`.
- **`/trending`**: `posts[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `reblog_count`, `reply_count`, `is_reblog`, `hashtags[]`, `media_urls[]`, `author` {`username`, `display_name`, `instance`}}, `next_cursor`, `has_more`.
- **`/timeline`**: `posts[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `reblog_count`, `reply_count`, `is_reblog`, `hashtags[]`, `media_urls[]`, `author` {`username`, `display_name`, `instance`}}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Mastodon has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=mastodon-api).
- `502` / `503`: Mastodon did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
