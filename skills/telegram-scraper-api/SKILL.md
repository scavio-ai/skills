---
name: telegram-scraper-api
description: "Telegram Scraper API: channel details, the newest channel posts, search inside a channel's whole history, search across public channels with date filters, one post, its comments, public groups, and public accounts and bots. Telegram is a messaging app whose public channels, groups and bots can be read without an account. 8 endpoints, 1 credit each, structured JSON. No account on Telegram needed."
version: 1.0.0
tags: telegram, telegram-api, telegram-scraper, telegram-channels, telegram-groups, channel-posts, telegram-search, osint, social-listening, crypto-news, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/telegram-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=telegram-scraper-api
---

# Telegram Scraper API - Public Channels, Posts, Search, Comments, Groups

Telegram is a messaging app whose public channels, groups and bots can be read without an account. This skill reads channel details, the newest channel posts, search inside a channel's whole history, search across public channels with date filters, one post, its comments, public groups, and public accounts and bots. All 8 endpoints return structured JSON, with no Telegram account.

## When to trigger

Use this skill when the user asks to:
- Read the latest posts of a public Telegram channel
- Search one channel or all public channels for a keyword
- Get a channel's subscriber count or a group's member count
- Read the comments under a channel post
- Check a bot's description and monthly users

See also: `discord-server-api` and `vk-api` for other community platforms.

## Limits to know first

- **Public channels, groups and bots only.** Private invite links (`t.me/+...`) are refused, and members are never listed.
- `/channel/posts` has no further pages.
- **A search with `since` or `until` is slow:** 32 to 94 seconds measured, against 18 without dates. It can fail with an unbilled `503`: try again or drop the dates.
- `/post/comments` is empty and free when a channel has comments turned off, as most large channels do.
- View and subscriber counts on most post answers are rounded (3350000 stands for 3.35M).
- A renamed channel answers under its new name. Media links expire.
- `/user` is for bots and accounts; a channel name there is a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=telegram-scraper-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=telegram-scraper-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Telegram call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/telegram/channel` | 1 | A public Telegram channel: name, description, avatar, subscriber count, how many photos, videos and links it has posted, and whether it is verified. |
| `POST /api/v1/telegram/channel/posts` | 1 | The 20 newest posts of a public Telegram channel, newest first, with text, view count, media and link preview. There are no further pages: use channel/search to reach older posts. |
| `POST /api/v1/telegram/channel/search` | 1 per page | Posts of one public Telegram channel that contain a keyword, across its whole history, newest first, 20 a page. |
| `POST /api/v1/telegram/search` | 1 per page | Posts of public Telegram channels that match a keyword, 20 a page, with view count and reactions. Filter by post date: a dated search is slower and can take over a minute. |
| `POST /api/v1/telegram/post` | 1 | One post of a public Telegram channel: text, view count, date, media, link preview, reactions, author signature and where it was forwarded from. |
| `POST /api/v1/telegram/post/comments` | 1 per page | Comments under a post of a public Telegram channel, newest first, up to 50 a page, with reactions, and the total number of comments. Empty when the channel has comments turned off. |
| `POST /api/v1/telegram/group` | 1 | A public Telegram group or channel: numeric id, type, title, description, member count, members online, creation date, and the verified, scam and fake marks. It does not list members. |
| `POST /api/v1/telegram/user` | 1 | The public profile of a Telegram bot or account: name, bio, avatar, links in the bio, and the verified, scam and fake marks. Bots also carry their monthly user count. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/channel/posts` with `username` for the 20 newest posts; `/channel/search` with a `keyword` reaches the whole history.
2. `/search` with `keyword` across public channels, with `since` and `until` when dates matter.
3. `/post/comments` with a post's `url` for the discussion.
4. `/group` for a group or channel's exact member count and creation date.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/channel`, `/channel/posts`, `/channel/search`, `/group`, `/user` | Public username, with or without @, or a t.me link. Private invite links do not work. Example: `telegram` |
| `keyword` | yes | `/channel/search`, `/search` | What to search for. Example: `stories` |
| `since` | no | `/search` | Only posts from this date on. Example: `2026-12-01` |
| `until` | no | `/search` | Only posts up to this date. Example: `2026-12-01` |
| `url` | yes | `/post`, `/post/comments` | Link of a post in a public channel: https://t.me/<channel>/<post number>. Example: `https://t.me/telegram/400` |
| `cursor` | no | `/channel/search`, `/search`, `/post/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/telegram/channel \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "telegram"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/telegram/channel",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "telegram"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Telegram does not show is `null`.

### `/channel`

Body `{"username": "telegram"}`, `data`, abridged:

```json
{
  "username": "telegram",
  "display_name": "Telegram News",
  "bio": "The official Telegram on Telegram. Much recursion. Very Telegram. Wow.",
  "url": "https://t.me/telegram",
  "avatar_url": "https://cdn1.telesco.pe/file/aOQ9GnJkNEKA87JAAEqbJdbsjtNKmMrYogCoLh52xUIWtymvTgsRVrNTIwVmY8eJ4IONc_r_H_kQp4kph...",
  "is_verified": true,
  "subscriber_count": 8913611,
  "photo_count": 16,
  "video_count": 228,
  "link_count": 378
}
```

### `/channel/posts`

Body `{"username": "telegram"}`, one row of `posts`, abridged:

```json
{
  "id": "460",
  "url": "https://t.me/telegram/460",
  "text": "For all the info from today's update and a look back at 13 years of Telegram features — check out our blog: ht...",
  "created_at": "2026-08-26T19:12:34Z",
  "view_count": 3350000,
  "media_type": null,
  "media_urls": [],
  "link_preview_url": "https://telegram.org/blog/welcome-messages-buttons-TG-13",
  "reactions": [],
  "is_forwarded": null,
  "forwarded_from": null,
  "reply_to_url": null,
  "signature": null,
  "author": {
    "username": "telegram",
    "display_name": "Telegram News",
    "url": "https://t.me/telegram"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/channel`**: `username`, `display_name`, `bio`, `url`, `avatar_url`, `is_verified`, `subscriber_count`, `photo_count`, `video_count`, `link_count`.
- **`/channel/posts`**: `posts[]` {`id`, `url`, `text`, `created_at`, `view_count`, `media_type`, `media_urls[]`, `link_preview_url`, `reactions[]`, `is_forwarded`, `forwarded_from`, `reply_to_url`, `signature`, `author` {`username`, `display_name`, `url`}}. Empty in our capture: `posts[].reactions`, `posts[].is_forwarded`, `posts[].forwarded_from`, `posts[].reply_to_url`, `posts[].signature`.
- **`/channel/search`**: `posts[]` {`id`, `url`, `text`, `created_at`, `view_count`, `media_type`, `media_urls[]`, `link_preview_url`, `reactions[]`, `is_forwarded`, `forwarded_from`, `reply_to_url`, `signature`, `author` {`username`, `display_name`, `url`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].reactions`, `posts[].is_forwarded`, `posts[].forwarded_from`, `posts[].reply_to_url`, `posts[].signature`.
- **`/search`**: `posts[]` {`id`, `url`, `text`, `created_at`, `view_count`, `media_type`, `media_urls[]`, `link_preview_url`, `reactions[]` {`emoji`, `custom_emoji_id`, `count`, `is_paid`}, `is_forwarded`, `forwarded_from`, `reply_to_url`, `signature`, `author` {`username`, `display_name`, `url`, `bio`, `subscriber_count`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].media_type`, `posts[].link_preview_url`, `posts[].reactions[].custom_emoji_id`, `posts[].reactions[].is_paid`, `posts[].is_forwarded`, `posts[].forwarded_from`, `posts[].reply_to_url`, `posts[].signature`.
- **`/post`**: `id`, `url`, `text`, `created_at`, `view_count`, `media_type`, `media_urls[]`, `link_preview_url`, `reactions[]`, `is_forwarded`, `forwarded_from`, `reply_to_url`, `signature`, `author` {`username`, `display_name`, `url`}. Empty in our capture: `link_preview_url`, `reactions`, `is_forwarded`, `forwarded_from`, `reply_to_url`, `signature`.
- **`/post/comments`**: `comment_count`, `comments[]` {`id`, `url`, `text`, `created_at`, `media_type`, `media_urls[]`, `reactions[]` {`emoji`, `custom_emoji_id`, `count`, `is_paid`}, `reaction_count`, `reply_to_id`, `reply_to_name`, `reply_to_text`, `author` {`username`, `display_name`, `url`, `avatar_url`}}, `next_cursor`, `has_more`. Empty in our capture: `comments[].media_type`, `comments[].media_urls`, `comments[].reactions[].custom_emoji_id`, `comments[].reply_to_id`.
- **`/group`**: `id`, `type`, `username`, `display_name`, `bio`, `url`, `member_count`, `online_count`, `created_at`, `is_verified`, `is_scam`, `is_fake`, `is_forum`, `is_restricted`. Empty in our capture: `online_count`, `is_scam`, `is_fake`, `is_forum`, `is_restricted`.
- **`/user`**: `type`, `username`, `display_name`, `bio`, `bio_links[]`, `url`, `avatar_url`, `is_verified`, `is_scam`, `is_fake`, `monthly_user_count`. Empty in our capture: `bio_links`, `is_scam`, `is_fake`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Telegram has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=telegram-scraper-api).
- `502` / `503`: Telegram did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
