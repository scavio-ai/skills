---
name: truth-social-api
description: "Truth Social API: account profiles, an account's posts with like, repost and reply counts, the replies it wrote, one post, and the posts trending now. Truth Social (truthsocial.com) is a social network of Trump Media with short posts. 5 endpoints, 1 credit each (2 from January 31, 2027), structured JSON. No account on Truth Social needed."
version: 1.0.0
tags: truth-social, truth-social-api, truthsocial, truth-social-scraper, us-politics, political-monitoring, posts, trending, social-listening, news-monitoring, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/truthsocial-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=truth-social-api
---

# Truth Social API - Profiles, Posts, Replies, Trending

Truth Social (truthsocial.com) is a social network of Trump Media with short posts. This skill reads account profiles, an account's posts with like, repost and reply counts, the replies it wrote, one post, and the posts trending now. All 5 endpoints return structured JSON, with no Truth Social account.

## When to trigger

Use this skill when the user asks to:
- Read or monitor the posts of a public figure or an organisation on Truth Social
- Look up a Truth Social account's follower and post counts
- See which posts are trending
- Get the engagement counts of one post

See also: `twitter-scraper-api`, `gab-social-api` and `bluesky-api` for the same work on other networks.

## Limits to know first

- **Some calls are slow:** a profile took 50 seconds and trending 68 in our measurement. Allow 120 seconds.
- `/user/replies` returns replies the account wrote, not the replies under its posts. Those are not available.
- `/post` needs the full link with the author.
- `text` can be empty when a post is only media or a link. `bio` can hold HTML.
- **No keyword search.**

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=truth-social-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=truth-social-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Truth Social call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/truthsocial/profile` | 1 (2 from January 31, 2027) | A Truth Social account: name, bio, website, location, verification, follower, following and post counts, and when it joined. |
| `POST /api/v1/truthsocial/user/posts` | 1 per page (2 from January 31, 2027) | An account's posts, newest first, 20 a page, with like, repost and reply counts, hashtags and media links. |
| `POST /api/v1/truthsocial/user/replies` | 1 per page (2 from January 31, 2027) | Replies an account wrote, up to 20 a page, each with the id of the post it answers. These are not the replies other people left on its posts. |
| `POST /api/v1/truthsocial/post` | 1 (2 from January 31, 2027) | One post by link: text, author, like, repost and reply counts, hashtags and media links. |
| `POST /api/v1/truthsocial/trending` | 1 per page (2 from January 31, 2027) | Posts trending on Truth Social now, 20 a page, with their authors and like, repost and reply counts. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/user/posts` with `username` for the posts, newest first, 20 a page.
2. `/post` with a post's `url`, as returned by `/user/posts`, for fresh counts.
3. `/trending` without parameters for the trending posts.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts`, `/user/replies` | Truth Social username, with or without @, or a profile link. Example: `truthsocial` |
| `url` | yes | `/post` | Post link, as returned in url by user/posts |
| `cursor` | no | `/user/posts`, `/user/replies`, `/trending` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/truthsocial/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "truthsocial"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/truthsocial/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "truthsocial"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Truth Social does not show is `null`.

### `/profile`

Body `{"username": "truthsocial"}`, `data`, abridged:

```json
{
  "user_id": "107759501782461327",
  "username": "truthsocial",
  "display_name": "Truth Social — $DJT",
  "bio": "<p>Official page of TRUTH Social.</p>",
  "url": "https://truthsocial.com/@truthsocial",
  "external_url": "https://truthsocial.com",
  "location": null,
  "avatar_url": "https://static-assets-1.truthsocial.com/tmtg:prime-ts-assets/accounts/avatars/107/759/501/782/461/327/original...",
  "banner_url": "https://static-assets-1.truthsocial.com/tmtg:prime-ts-assets/accounts/headers/107/759/501/782/461/327/original...",
  "is_verified": true,
  "is_private": false,
  "follower_count": 6850415,
  "following_count": 6,
  "post_count": 1409,
  "created_at": "2022-02-08T00:18:27Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `user_id`, `username`, `display_name`, `bio`, `url`, `external_url`, `location`, `avatar_url`, `banner_url`, `is_verified`, `is_private`, `follower_count`, `following_count`, `post_count`, `created_at`. Empty in our capture: `location`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `repost_count`, `reply_count`, `is_reply`, `reply_to_id`, `reply_to_user_id`, `hashtags[]`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `follower_count`, `is_verified`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].reply_to_id`, `posts[].reply_to_user_id`, `posts[].hashtags`.
- **`/user/replies`**: `replies[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `repost_count`, `reply_count`, `is_reply`, `reply_to_id`, `reply_to_user_id`, `hashtags[]`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `follower_count`, `is_verified`}}, `next_cursor`, `has_more`.
- **`/post`**: `id`, `url`, `text`, `language`, `created_at`, `like_count`, `repost_count`, `reply_count`, `is_reply`, `reply_to_id`, `reply_to_user_id`, `hashtags[]`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `follower_count`, `is_verified`}. Empty in our capture: `reply_to_id`, `reply_to_user_id`, `hashtags`.
- **`/trending`**: `posts[]` {`id`, `url`, `text`, `language`, `created_at`, `like_count`, `repost_count`, `reply_count`, `is_reply`, `reply_to_id`, `reply_to_user_id`, `hashtags[]`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `follower_count`, `is_verified`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].reply_to_id`, `posts[].reply_to_user_id`, `posts[].hashtags`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Truth Social has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=truth-social-api).
- `502` / `503`: Truth Social did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
