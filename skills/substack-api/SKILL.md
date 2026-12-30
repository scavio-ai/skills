---
name: substack-api
description: "Substack API: search for publications and writers, search across posts, a publication's details, its posts with a date range, one post with its counts, comments, and a writer's Notes. Substack (substack.com) is a newsletter platform with publications, posts, comments and short Notes. 7 endpoints, 1 or 2 credits each (2 from January 31, 2027), structured JSON. No account on Substack needed."
version: 1.0.0
tags: substack, substack-api, substack-scraper, newsletters, newsletter-search, publications, writers, creator-economy, media-research, notes, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/substack-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=substack-api
---

# Substack API - Newsletter Search, Publications, Posts, Comments, Notes

Substack (substack.com) is a newsletter platform with publications, posts, comments and short Notes. This skill reads search for publications and writers, search across posts, a publication's details, its posts with a date range, one post with its counts, comments, and a writer's Notes. All 7 endpoints return structured JSON, with no Substack account.

## When to trigger

Use this skill when the user asks to:
- Find newsletters or writers on a topic
- Search Substack posts for a keyword
- List a publication's posts in a date range with like, comment and restack counts
- Read the comments on a post
- Read a writer's Notes feed

See also: `medium-api` for stories with full text, `patreon-api` for creators with patrons.

## Limits to know first

- **No full text.** `text` is a preview, also for free posts, and can be as short as a heading.
- Subscriber counts are rounded by Substack above about 1,000 and are often not shown (null).
- Comments are empty when a publication keeps them to subscribers.
- In `/user/notes`, a row of type `restack` has null `text`; `restacked_post` names the post.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=substack-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=substack-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Substack calls cost 1 to 2 credits (2 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/substack/search` | 1 per page (2 from January 31, 2027) | Substack publications and writers that match a keyword, 10 a page, with description, author and subscriber count where Substack shows it. Large subscriber counts are rounded by Substack. |
| `POST /api/v1/substack/search/posts` | 2 per page | Posts across all of Substack that match a keyword, up to 12 a page, with an excerpt, like, comment and restack counts, word count and the publication's subscriber count. |
| `POST /api/v1/substack/publication` | 1 (2 from January 31, 2027) | One Substack publication by link: name, description, language, own domain, author, images and whether it sells paid subscriptions. The subscriber count is often not shown. |
| `POST /api/v1/substack/publication/posts` | 1 per page (2 from January 31, 2027) | Posts of a publication, newest first, 10 a page, with preview text, audience, like, comment and restack counts and word count. Limit them to a date range with since and until. |
| `POST /api/v1/substack/post` | 1 (2 from January 31, 2027) | One Substack post by link: title, subtitle, preview text, audience, tags, like, comment and restack counts, word count, author and publication. The full body is not included. |
| `POST /api/v1/substack/post/comments` | 1 per page (2 from January 31, 2027) | Comments and replies on a post, 20 a page. A reply carries the id of the comment it answers. Empty when a publication keeps its comments to subscribers. |
| `POST /api/v1/substack/user/notes` | 1 per page (2 from January 31, 2027) | A writer's Notes feed, newest first, 25 a page: their short notes and the posts they restacked. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword` for publications and writers (`type` tells them apart), `/search/posts` for posts.
2. `/publication/posts` with the publication's `url`, and `since` / `until` for a period. Own domains work.
3. `/post` for one post's counts and tags, `/post/comments` for the discussion.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search`, `/search/posts` | What to search for. Example: `technology` |
| `url` | yes | `/publication`, `/publication/posts` | The publication's link, on substack.com or its own domain, or the name before .substack.com. Example: `https://lenny.substack.com` |
| `since` | no | `/publication/posts` | Only posts published on or after this date (YYYY-MM-DD). Example: `2026-10-01` |
| `until` | no | `/publication/posts` | Only posts published on or before this date (YYYY-MM-DD). Example: `2026-12-01` |
| `url` | yes | `/post`, `/post/comments` | Post link, as returned in url by publication/posts. Example: `https://www.generativevalue.com/p/an-overview-of-the-semiconductor` |
| `username` | yes | `/user/notes` | Substack username, with or without @, or a profile link. Example: `lenny` |
| `cursor` | no | `/search`, `/search/posts`, `/publication/posts`, `/post/comments`, `/user/notes` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/substack/publication \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "lenny"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/substack/publication",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"url": "lenny"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Substack does not show is `null`.

### `/publication`

Body `{"url": "lenny"}`, `data`, abridged:

```json
{
  "id": null,
  "handle": "lenny",
  "name": "Lenny's Newsletter",
  "url": "https://lenny.substack.com",
  "custom_domain": "lennysnewsletter.com",
  "description": "Deeply researched product, growth, and career advice for product leaders, founders, and ambitious builders.",
  "language": "en",
  "subscriber_count": null,
  "avatar_url": "https://substackcdn.com/image/fetch/$s_!8MSN!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-p...",
  "cover_url": "https://substack-post-media.s3.amazonaws.com/public/images/4a25905e-c484-4885-80fa-9c2e683e362b_592x592.png",
  "author": {
    "username": "lenny",
    "display_name": "Lenny Rachitsky"
  },
  "has_paid_subscriptions": true
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `results[]` {`type`, `id`, `handle`, `name`, `url`, `custom_domain`, `description`, `language`, `subscriber_count`, `avatar_url`, `cover_url`, `author` {`username`, `display_name`}}, `next_cursor`, `has_more`.
- **`/search/posts`**: `posts[]` {`id`, `url`, `title`, `subtitle`, `text`, `type`, `audience`, `tags[]`, `created_at`, `updated_at`, `like_count`, `comment_count`, `restack_count`, `word_count`, `image_url`, `publication` {`name`, `url`}, `author` {`username`, `display_name`}, `publication_subscriber_count`}, `next_cursor`, `has_more`. Empty in our capture: `posts[].updated_at`.
- **`/publication`**: `id`, `handle`, `name`, `url`, `custom_domain`, `description`, `language`, `subscriber_count`, `avatar_url`, `cover_url`, `author` {`username`, `display_name`}, `has_paid_subscriptions`. Empty in our capture: `id`, `subscriber_count`.
- **`/publication/posts`**: `posts[]` {`id`, `url`, `title`, `subtitle`, `text`, `type`, `audience`, `tags[]`, `created_at`, `updated_at`, `like_count`, `comment_count`, `restack_count`, `word_count`, `image_url`, `publication` {`name`, `url`}, `author` {`username`, `display_name`}}, `next_cursor`, `has_more`.
- **`/post`**: `id`, `url`, `title`, `subtitle`, `text`, `type`, `audience`, `tags[]`, `created_at`, `updated_at`, `like_count`, `comment_count`, `restack_count`, `word_count`, `image_url`, `publication` {`name`, `url`}, `author` {`username`, `display_name`}.
- **`/post/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `reply_count`, `is_reply`, `reply_to_id`, `is_pinned`, `is_post_author`, `author` {`username`, `display_name`}}, `next_cursor`, `has_more`. Empty in our capture: `comments[].reply_count`.
- **`/user/notes`**: `notes[]` {`id`, `type`, `text`, `created_at`, `like_count`, `restacked_post` {`title`, `url`}, `media_urls[]`, `author` {`username`, `display_name`}}, `next_cursor`, `has_more`. Empty in our capture: `notes[].text`, `notes[].like_count`, `notes[].media_urls`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Substack has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=substack-api).
- `502` / `503`: Substack did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
