---
name: patreon-api
description: "Patreon API: the creators with the most patrons per category with their patron counts, creator pages, and creators' posts with like and comment counts. Patreon (patreon.com) is a membership platform where fans pay creators. 3 endpoints, 1 credit each (2 from January 31, 2027), structured JSON. No account on Patreon needed."
version: 1.0.0
tags: patreon, patreon-api, patreon-scraper, creators, creator-economy, patron-count, membership, podcasts, top-creators, creator-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/patreon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=patreon-api
---

# Patreon API - Top Creators by Category, Creator Pages, Posts

Patreon (patreon.com) is a membership platform where fans pay creators. This skill reads the creators with the most patrons per category with their patron counts, creator pages, and creators' posts with like and comment counts. All 3 endpoints return structured JSON, with no Patreon account.

## When to trigger

Use this skill when the user asks to:
- Rank the top Patreon creators in a category by patrons
- Look up a creator's page: what they make, currency, post count, launch date
- List a creator's posts with like and comment counts
- Find podcasts, games or video creators with paying fans

See also: `substack-api` for newsletters, `youtube-data-api` and `twitch-api` for the same creators' channels.

## Limits to know first

- **Read patron counts from `/creators`.** On `/profile`, patron counts, tiers and social links are often not available and come back empty.
- The body of paid posts is never included.
- **No keyword search:** find creators by category or by a known name.
- `/creators` took 11 to 66 seconds in our measurements, and `video` came back empty. Categories with the prefix `adult-` hold adult content.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=patreon-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=patreon-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Patreon call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/patreon/profile` | 1 (2 from January 31, 2027) | A creator's page: what they make, about text, post count, currency, images and launch date. Patron counts, tiers and social links are often not available and then come back empty. |
| `POST /api/v1/patreon/user/posts` | 1 per page (2 from January 31, 2027) | A creator's posts, newest first, 20 a page: title, type, like and comment counts, date and link. The list ends at the newest 50 posts. The body of a post is not included, open or paid. |
| `POST /api/v1/patreon/creators` | 1 per page (2 from January 31, 2027) | The creators with the most patrons in a category, or across Patreon with top-1000, 20 a page: rank, patron count, tagline and launch date. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/creators` with a `category` (`top-1000` is the overall ranking) for rank and `patron_count`.
2. `/profile` and `/user/posts` with a creator's `username`.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts` | The creator's name in the page link, with or without @, or the page link itself. Example: `kurzgesagt` |
| `category` | yes | `/creators` | Creator category. top-1000 is the overall ranking. One of `top-1000`, `3d-printing`, `animals`, `animation`, `comics`, `cosplay`, `crafts-diy`, `dance-theater`, `drawing-painting`, `finance`, `games`, `magazine`, `music`, `other`, `photography`, `podcasts`, `video`, `writing`, `adult-3d-printing`, `adult-animation`, `adult-comics`, `adult-cosplay`, `adult-crafts-diy`, `adult-dance-theater`, `adult-drawing-painting`, `adult-games`, `adult-magazine`, `adult-music`, `adult-other`, `adult-photography`, `adult-podcasts`, `adult-video`, `adult-writing` |
| `cursor` | no | `/user/posts`, `/creators` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/patreon/creators \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "podcasts"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/patreon/creators",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"category": "podcasts"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Patreon does not show is `null`.

### `/creators`

Body `{"category": "podcasts"}`, one row of `creators`, abridged:

```json
{
  "rank": 1,
  "username": "MSsecretpod",
  "display_name": "Matt and Shane's Secret Podcast",
  "url": "https://www.patreon.com/MSsecretpod",
  "tagline": "Creating Hot Casts (MSsecretpod)",
  "category": "podcasts",
  "patron_count": 143610,
  "post_count": null,
  "avatar_url": null,
  "created_at": "2019-09-21T17:12:46Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `id`, `username`, `display_name`, `url`, `tagline`, `one_liner`, `about`, `currency`, `patron_count`, `paid_member_count`, `post_count`, `pay_per`, `is_monthly`, `is_nsfw`, `offers_free_membership`, `offers_paid_membership`, `avatar_url`, `cover_url`, `main_video_url`, `created_at`, `tiers[]`, `socials`. Empty in our capture: `one_liner`, `patron_count`, `paid_member_count`, `pay_per`, `offers_free_membership`, `offers_paid_membership`, `main_video_url`, `tiers`, `socials`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `type`, `is_public`, `like_count`, `comment_count`, `thumbnail_url`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].text`, `posts[].is_public`, `posts[].thumbnail_url`.
- **`/creators`**: `creators[]` {`rank`, `username`, `display_name`, `url`, `tagline`, `category`, `patron_count`, `post_count`, `avatar_url`, `created_at`}, `next_cursor`, `has_more`. Empty in our capture: `creators[].post_count`, `creators[].avatar_url`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Patreon has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=patreon-api).
- `502` / `503`: Patreon did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
