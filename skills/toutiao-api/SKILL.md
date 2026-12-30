---
name: toutiao-api
description: "Toutiao API: account profiles, an account's articles, videos and posts, search inside one account, one article in full, one video, comments, and the hot list. Toutiao (toutiao.com) is a Chinese news and content app by ByteDance with articles, short posts and videos. 7 endpoints, 1 or 5 credits each (1 or 10 from January 31, 2027), structured JSON. No account on Toutiao needed."
version: 1.0.0
tags: toutiao, toutiao-api, jinri-toutiao, bytedance, china-news, china-media, china-social-media, news-monitoring, hot-list, trending, china-market, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/toutiao-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=toutiao-api
---

# Toutiao API - Articles, Videos, Account Posts, Hot List

Toutiao (toutiao.com) is a Chinese news and content app by ByteDance with articles, short posts and videos. This skill reads account profiles, an account's articles, videos and posts, search inside one account, one article in full, one video, comments, and the hot list. All 7 endpoints return structured JSON, with no Toutiao account.

## When to trigger

Use this skill when the user asks to:
- Monitor what a Chinese news account publishes on Toutiao
- Read a Toutiao article in full with its read and like counts
- Read the comments on an article or a video
- See the Toutiao hot list

See also: `douyin-scraper-api`, `weibo-scraper-api` and `wechat-official-accounts-api` for other Chinese platforms.

## Limits to know first

- **No site-wide search.** `/user/search` searches inside one account.
- `/user/search` needs the profile token (a link with `/c/user/token/`, or a video's `author.user_id`), not the account number.
- Links to covers and video files expire.
- Texts come back in Chinese, as on the site. Chinese keywords find the most.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=toutiao-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=toutiao-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Toutiao calls cost 1 to 5 credits (1 to 10 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/toutiao/profile` | 1 | A Toutiao account: name, bio, avatar, verification, location, and follower, following and like counts. |
| `POST /api/v1/toutiao/user/posts` | 1 per page | An account's articles, videos and short posts, newest first, 20 a page, with read, play, like, comment and share counts. |
| `POST /api/v1/toutiao/user/search` | 1 per page | Posts of one account that match a keyword, 20 a page. Toutiao content is in Chinese, so Chinese keywords find the most. |
| `POST /api/v1/toutiao/article` | 1 | One Toutiao article with its full text, author, region, and read, like, comment, share and impression counts. |
| `POST /api/v1/toutiao/video` | 1 | One Toutiao video: title, duration, cover, a temporary video file link, author with follower count, and play, like, comment, share, save and impression counts. |
| `POST /api/v1/toutiao/post/comments` | 1 per page | Comments on a Toutiao article or video, 20 a page, with like and reply counts, author and location. |
| `POST /api/v1/toutiao/trending` | 5 (10 from January 31, 2027) | The Toutiao hot list now, about 50 topics in one call: title, link, rank, heat score, label and categories. A pinned topic comes first and has no rank or score. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/trending` for the hot list (5 credits, 10 from January 31, 2027).
2. `/user/posts` with a profile link, account number or `user_id` for an account's posts, newest first.
3. `/article`, `/video` and `/post/comments` with a link from those lists.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `user_id` | yes | `/profile`, `/user/posts` | Profile link, account number, or the user_id of an author in another response. Example: `https://www.toutiao.com/c/user/4377795668/` |
| `user_id` | yes | `/user/search` | Profile link with a token (https://www.toutiao.com/c/user/token/...), or the user_id of a video's author. An account number does not work here. Example: `MS4wLjABAAAAP09LrX61xFpIWrgGdBDqkp-5om9Lans_kuIZ_ipAGRE` |
| `keyword` | yes | `/user/search` | What to search for. Example: `中国` |
| `url` | yes | `/article` | Article link, or its number. Example: `https://www.toutiao.com/article/7722001522942362155/` |
| `url` | yes | `/video` | Video link, or its number. Example: `https://www.toutiao.com/video/7688643131876589618/` |
| `url` | yes | `/post/comments` | Article or video link. Example: `https://www.toutiao.com/video/7688643131876589618/` |
| `cursor` | no | `/user/posts`, `/user/search`, `/post/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

`/trending` takes no parameters: send `{}`.

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/toutiao/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "4377795668"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/toutiao/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"user_id": "4377795668"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Toutiao does not show is `null`.

### `/profile`

Body `{"user_id": "4377795668"}`, `data`, abridged:

```json
{
  "user_id": "CibpFMX5zAyGLkys4JFyIlnx8qIPH2zjc6ji1Svvop989FeOZrktQhpJCjwAAAAAAAAAAAAAUUn_T7GyRT4OIdVb7OTGDya5N2cdfNra5jLBMq...",
  "display_name": "新华网",
  "bio": "引领品质阅读，让新闻离你更近！ 新华网股份有限公司",
  "url": "https://www.toutiao.com/c/user/token/CibpFMX5zAyGLkys4JFyIlnx8qIPH2zjc6ji1Svvop989FeOZrktQhpJCjwAAAAAAAAAAAAAU...",
  "avatar_url": "https://sf3-cdn-tos.toutiaostatic.com/img/user-avatar/b43b6f30fc84ab0f4d183b5e9a326048~300x300.image",
  "is_verified": true,
  "verified_as": "新华网官方账号",
  "location": "北京",
  "follower_count": 29401000,
  "following_count": 11,
  "like_count": 260000000
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `user_id`, `display_name`, `bio`, `url`, `avatar_url`, `is_verified`, `verified_as`, `location`, `follower_count`, `following_count`, `like_count`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `type`, `title`, `text`, `created_at`, `read_count`, `play_count`, `like_count`, `comment_count`, `share_count`, `impression_count`, `duration_seconds`, `cover_url`, `media_urls[]`, `region`, `author` {`user_id`, `display_name`, `is_verified`, `verified_as`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].impression_count`, `posts[].region`, `posts[].author.user_id`, `posts[].author.is_verified`, `posts[].author.verified_as`.
- **`/user/search`**: `posts[]` {`id`, `url`, `type`, `title`, `text`, `created_at`, `read_count`, `play_count`, `like_count`, `comment_count`, `share_count`, `impression_count`, `duration_seconds`, `cover_url`, `media_urls[]`, `region`, `author` {`user_id`, `display_name`, `is_verified`, `verified_as`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].text`, `posts[].media_urls`, `posts[].region`.
- **`/article`**: `id`, `url`, `type`, `title`, `text`, `created_at`, `read_count`, `play_count`, `like_count`, `comment_count`, `share_count`, `impression_count`, `duration_seconds`, `cover_url`, `media_urls[]`, `region`, `author` {`user_id`, `display_name`, `is_verified`, `verified_as`}. Empty in our capture: `play_count`, `duration_seconds`, `cover_url`, `media_urls`, `author.user_id`.
- **`/video`**: `id`, `url`, `type`, `title`, `text`, `created_at`, `read_count`, `play_count`, `like_count`, `comment_count`, `share_count`, `impression_count`, `duration_seconds`, `cover_url`, `media_urls[]`, `region`, `author` {`user_id`, `display_name`, `is_verified`, `verified_as`, `avatar_url`, `follower_count`}, `save_count`, `video_url`. Empty in our capture: `text`, `read_count`, `media_urls`.
- **`/post/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `reply_count`, `is_liked_by_author`, `location`, `author` {`user_id`, `display_name`, `is_verified`, `verified_as`, `avatar_url`}}, `next_cursor`, `has_more`. Empty in our capture: `comments[].author.verified_as`.
- **`/trending`**: `topics[]` {`id`, `rank`, `title`, `url`, `hot_value`, `label`, `categories[]`, `image_url`, `is_pinned`}.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Toutiao has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=toutiao-api).
- `502` / `503`: Toutiao did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
