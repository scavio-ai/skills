---
name: bluesky-api
description: "Bluesky API: profiles with follower, following and post counts, an account's posts with like, repost, reply, quote and bookmark counts, followers and following, account search by keyword, and a post with its replies. Bluesky (bsky.app) is a social network for short posts, built on the open AT Protocol. 6 endpoints, 1 credit each (2 or 3 from January 31, 2027), structured JSON. No account on Bluesky needed."
version: 1.0.0
tags: bluesky, bluesky-api, bluesky-scraper, bsky, at-protocol, social-media, profiles, posts, followers, post-threads, social-listening, brand-monitoring, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/bluesky-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bluesky-api
---

# Bluesky API - Profiles, Posts, Followers, Post Threads, User Search

Bluesky (bsky.app) is a social network for short posts, built on the open AT Protocol. This skill reads profiles with follower, following and post counts, an account's posts with like, repost, reply, quote and bookmark counts, followers and following, account search by keyword, and a post with its replies. All 6 endpoints return structured JSON, with no Bluesky account.

## When to trigger

Use this skill when the user asks to:
- Look up a Bluesky account: bio, follower, following and post counts, join date
- Read an account's posts and reposts with their engagement counts
- List who follows an account or whom it follows
- Find Bluesky accounts by keyword
- Read one post with its reply thread
- Track a brand's or a competitor's Bluesky presence

See also: `mastodon-api`, `threads-net-api`, `twitter-scraper-api` and `truth-social-api` for the same work on other networks.

## Limits to know first

- **No post search.** Search finds accounts, not posts. To follow a topic, read the posts of known accounts.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=bluesky-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=bluesky-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Bluesky call costs 1 credit, so 50 credits cover 50 calls. From January 31, 2027 calls cost 2 to 3 credits; the table below has each price.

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
| `POST /api/v1/bluesky/profile` | 1 (2 from January 31, 2027) | A Bluesky account: name, bio, avatar, banner, follower, following and post counts, and when it joined. |
| `POST /api/v1/bluesky/user/posts` | 1 per page (2 from January 31, 2027) | An account's posts and reposts, newest first, 20 a page, with like, repost, reply, quote and bookmark counts. |
| `POST /api/v1/bluesky/user/followers` | 1 per page (2 from January 31, 2027) | Accounts that follow an account, 30 a page. |
| `POST /api/v1/bluesky/user/following` | 1 per page (2 from January 31, 2027) | Accounts an account follows, 30 a page. |
| `POST /api/v1/bluesky/search/users` | 1 per page (2 from January 31, 2027) | Accounts that match a keyword, 20 a page. |
| `POST /api/v1/bluesky/post/thread` | 1 (3 from January 31, 2027) | A post and its replies. Each reply carries its depth and the post it answers. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search/users` with `keyword` finds an account; its `username` is the input of every account endpoint.
2. `/profile` for the counts, `/user/posts` for the posts, newest first.
3. `/post/thread` with a post's `url` for the post and its replies; each reply carries its depth and the post it answers.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts`, `/user/followers`, `/user/following` | Full Bluesky handle, with or without @, or a profile link. Example: `bsky.app` |
| `keyword` | yes | `/search/users` | What to search for. Example: `nasa` |
| `url` | yes | `/post/thread` | Post link, or the id (at://...) of a post from user/posts. Example: `https://bsky.app/profile/bsky.app/post/3n4xmoj7k2c26` |
| `cursor` | no | `/user/posts`, `/user/followers`, `/user/following`, `/search/users` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/bluesky/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "bsky.app"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/bluesky/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "bsky.app"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Bluesky does not show is `null`.

### `/profile`

Body `{"username": "bsky.app"}`, `data`, abridged, emoji removed:

```json
{
  "user_id": "did:plc:z72i7hdynmk6r22z27h6tvur",
  "username": "bsky.app",
  "display_name": "Bluesky",
  "bio": "official Bluesky account (check username) Bugs, feature requests, feedback: [email]",
  "url": "https://bsky.app/profile/bsky.app",
  "avatar_url": "https://cdn.bsky.app/img/avatar/plain/did:plc:z72i7hdynmk6r22z27h6tvur/bafkreihwihm6kpd6zuwhhlro75p5qks5qtrcu5...",
  "is_verified": true,
  "created_at": "2023-04-12T04:53:57Z",
  "banner_url": "https://cdn.bsky.app/img/banner/plain/did:plc:z72i7hdynmk6r22z27h6tvur/bafkreichzyovokfzmymz36p5jibbjrhsur6n7h...",
  "follower_count": 36304972,
  "following_count": 70,
  "post_count": 980
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `is_verified`, `created_at`, `banner_url`, `follower_count`, `following_count`, `post_count`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `repost_count`, `reply_count`, `quote_count`, `bookmark_count`, `is_reply`, `is_repost`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/user/followers`**: `followers[]` {`user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `is_verified`, `created_at`}, `next_cursor`, `has_more`.
- **`/user/following`**: `following[]` {`user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `is_verified`, `created_at`}, `next_cursor`, `has_more`.
- **`/search/users`**: `users[]` {`user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `is_verified`, `created_at`}, `next_cursor`, `has_more`. Empty in our capture: `users[].is_verified`.
- **`/post/thread`**: `post` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `repost_count`, `reply_count`, `quote_count`, `bookmark_count`, `is_reply`, `is_repost`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `avatar_url`}, `depth`, `parent_id`}, `replies[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `repost_count`, `reply_count`, `quote_count`, `bookmark_count`, `is_reply`, `is_repost`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `avatar_url`}, `depth`, `parent_id`}. Empty in our capture: `post.media_urls`, `post.parent_id`, `replies[].language`, `replies[].quote_count`, `replies[].bookmark_count`, `replies[].is_reply`, `replies[].is_repost`, `replies[].media_urls`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Bluesky has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=bluesky-api).
- `502` / `503`: Bluesky did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
