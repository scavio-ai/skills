---
name: wechat-channels-api
description: "WeChat Channels API: an account's profile with its video count, one video with its like, favorite, share and comment counts, and the comments on a video. WeChat Channels is the short video feed inside WeChat. 3 endpoints, 5 or 6 credits each (10 or 12 from January 31, 2027), structured JSON. No account on WeChat Channels needed."
version: 1.0.0
tags: wechat-channels, wechat-channels-api, wechat-video, weixin-channels, china-short-video, china-social-media, video-data, china-market, kol-data, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/wechat-channels-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-channels-api
---

# WeChat Channels API - Account Profiles, Video Counts, Comments

WeChat Channels is the short video feed inside WeChat. This skill reads an account's profile with its video count, one video with its like, favorite, share and comment counts, and the comments on a video. All 3 endpoints return structured JSON, with no WeChat Channels account.

## When to trigger

Use this skill when the user asks to:
- Get the likes, shares and comments of a WeChat Channels video
- Look up a WeChat Channels account
- Read the comments on a WeChat Channels video

See also: `wechat-official-accounts-api` for articles; `douyin-scraper-api` and `kuaishou-scraper-api` for other Chinese short-video platforms.

## Limits to know first

- **No search and no list of an account's videos.** The user must bring a channel id (`sph...`) or a video id.
- Like and favorite counts above 10,000 are rounded to the hundreds; from 100,000 up every count reads 100002, as WeChat shows it.
- `follower_count` is null for most accounts.
- The video file is not offered.
- A wrong channel id answers an unbilled `503`; a wrong video id is a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-channels-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-channels-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. WeChat Channels calls cost 5 to 6 credits (10 to 12 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/wechat-channels/profile` | 6 (12 from January 31, 2027) | A WeChat Channels account: name, bio, avatar, region, verification, video and collection counts, live hours and linked WeChat accounts. The follower count is filled only for accounts that show it. |
| `POST /api/v1/wechat-channels/video` | 5 (10 from January 31, 2027) | One WeChat Channels video: title, description, cover, length, size, author, and like, favorite, share and comment counts. WeChat rounds like and favorite counts above 10,000 to the hundreds, and shows every count from 100,000 up as 100002. |
| `POST /api/v1/wechat-channels/video/comments` | 6 per page (12 from January 31, 2027) | Top-level comments on a WeChat Channels video, up to 25 a page, with like count, date and the commenter's region. The author's username is filled only for commenters who have a Channels account. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/video` with a numeric `video` id for the counts and the author.
2. `/profile` with the channel id (`sph...`) or the `author.username` of a video.
3. `/video/comments` for the top-level comments.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile` | Channel id shown on the account's page (sph...), or the account id (v2_...@finder) from a video's author.username. Example: `sphi9BjV8GK0Zsl` |
| `video` | yes | `/video`, `/video/comments` | Numeric video id. Example: `15082111255489153148` |
| `cursor` | no | `/video/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/wechat-channels/video \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"video": "15082111255489153148"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/wechat-channels/video",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"video": "15082111255489153148"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value WeChat Channels does not show is `null`.

### `/video`

Body `{"video": "15082111255489153148"}`, `data`, abridged:

```json
{
  "id": "15082111255489153148",
  "title": "惊叹大自然的鬼斧神工！受低温影响，钱塘江畔出现冰雪“潮汐树”。（素材来源：Dong视界）",
  "description": "惊叹大自然的鬼斧神工！受低温影响，钱塘江畔出现冰雪“潮汐树”。（素材来源：Dong视界）",
  "created_at": "2026-12-22T08:22:47Z",
  "like_count": 1514,
  "favorite_count": 2704,
  "share_count": 1035,
  "comment_count": 31,
  "duration_seconds": 13,
  "width": 1080,
  "height": 1920,
  "cover_url": "https://wxapp.tc.qq.com/251/20304/stodownload?encfilekey=KGDRibp2wkicKjQvWMw2P4zPS3uZU8jYsxu1zY6rjZdPSJnvs0hbu...",
  "author": {
    "username": "v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder",
    "display_name": "人民日报"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `username`, `display_name`, `bio`, `avatar_url`, `region`, `verification_text`, `follower_count`, `video_count`, `collection_count`, `live_hours`, `linked_accounts[]` {`name`, `type`}. Empty in our capture: `verification_text`, `follower_count`.
- **`/video`**: `id`, `title`, `description`, `created_at`, `like_count`, `favorite_count`, `share_count`, `comment_count`, `duration_seconds`, `width`, `height`, `cover_url`, `author` {`username`, `display_name`}.
- **`/video/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `region`, `author` {`username`, `display_name`, `avatar_url`}}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: WeChat Channels has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-channels-api).
- `502` / `503`: WeChat Channels did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
