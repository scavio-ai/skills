---
name: lobsters-api
description: "Lobsters API: the front page, the newest stories, stories under a tag, the full tag list, one story, all of its comments with nesting depth, and user profiles. Lobsters (lobste.rs) is an invite-only link-sharing and discussion site about computing. 7 endpoints, 1 or 2 credits each (1 or 5 from January 31, 2027), structured JSON. No account on Lobsters needed."
version: 1.0.0
tags: lobsters, lobsters-api, lobste-rs, tech-news, developer-community, programming, stories, comments, tags, link-aggregator, research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/lobsters-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lobsters-api
---

# Lobsters API - Front Page, Stories by Tag, Comments

Lobsters (lobste.rs) is an invite-only link-sharing and discussion site about computing. This skill reads the front page, the newest stories, stories under a tag, the full tag list, one story, all of its comments with nesting depth, and user profiles. All 7 endpoints return structured JSON, with no Lobsters account.

## When to trigger

Use this skill when the user asks to:
- Read what is on the Lobsters front page or the newest stories
- Follow one topic by tag (rust, security, databases)
- Read a Lobsters story and its whole comment thread
- Find what developers say about a tool or an article

See also: `hacker-news-api`, `lemmy-api` and `reddit-search-api` for other link and discussion sites.

## Limits to know first

- **No keyword search.** Browse by tag or by list.
- `score` is upvotes minus downvotes; Lobsters does not show them apart.
- `text` is null on stories that only submit a link; `link` has the submitted page.
- A story, user or tag that does not exist answers an unbilled `503`, not a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=lobsters-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=lobsters-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Lobsters calls cost 1 to 2 credits (1 to 5 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/lobsters/trending` | 1 per page | The hottest stories on Lobsters in the site's order, 25 a page, with the submitted link, tags, score and comment count. text is filled only on stories that have a text of their own. |
| `POST /api/v1/lobsters/latest` | 1 per page | The newest stories on Lobsters, 25 a page, with the submitted link, tags, score and comment count. |
| `POST /api/v1/lobsters/tag/posts` | 1 per page | Stories under one Lobsters tag, 25 a page. The tags endpoint lists every tag. |
| `POST /api/v1/lobsters/tags` | 2 (5 from January 31, 2027) | Every tag on Lobsters in one answer: name, description, category, and whether it is active, for media, or limited to privileged users. |
| `POST /api/v1/lobsters/post` | 1 | One Lobsters story: title, text, submitted link, tags, score (upvotes minus downvotes), comment count, author and date. |
| `POST /api/v1/lobsters/post/comments` | 1 | Every comment on a Lobsters story in one answer, in page order. parent_id names the comment a reply answers, and depth is its nesting level, 0 for a direct comment on the story. |
| `POST /api/v1/lobsters/profile` | 1 | A Lobsters user: name, avatar and profile link. The bio, join date and story count are filled only when the profile shows them. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/tags` once for the tag names, then `/tag/posts` with `tag`.
2. `/trending` for the front page in the site's order, `/latest` for the newest stories.
3. `/post/comments` with a story's `url` returns every comment in one answer; `parent_id` and `depth` give the nesting.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `tag` | yes | `/tag/posts` | Tag name from the tags endpoint. Example: `rust` |
| `url` | yes | `/post`, `/post/comments` | Story link, or its short id. Example: `https://lobste.rs/s/ptiq4n` |
| `username` | yes | `/profile` | Lobsters username or profile link. Example: `jcs` |
| `cursor` | no | `/trending`, `/latest`, `/tag/posts` | next_cursor from the previous response, sent with the same parameters within 24 hours |

`/tags` takes no parameters: send `{}`.

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/lobsters/trending \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/lobsters/trending",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Lobsters does not show is `null`.

### `/trending`

Body `{}`, one row of `posts`, abridged:

```json
{
  "id": "e5wpnr",
  "url": "https://lobste.rs/s/e5wpnr/death_flash",
  "title": "The Death of Flash",
  "text": null,
  "link": "https://www.selfawaresoup.com/notes/2026/12/21/the-death-of-flash/",
  "tags": [
    "web"
  ],
  "score": 27,
  "comment_count": 8,
  "created_at": "2026-12-21T23:11:01Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/trending`**: `posts[]` {`id`, `url`, `title`, `text`, `link`, `tags[]`, `score`, `comment_count`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`.
- **`/latest`**: `posts[]` {`id`, `url`, `title`, `text`, `link`, `tags[]`, `score`, `comment_count`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].text`.
- **`/tag/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `link`, `tags[]`, `score`, `comment_count`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].text`.
- **`/tags`**: `tags[]` {`name`, `url`, `description`, `category`, `is_active`, `is_media`, `is_privileged`}.
- **`/post`**: `id`, `url`, `title`, `text`, `link`, `tags[]`, `score`, `comment_count`, `created_at`, `author` {`username`}. Empty in our capture: `link`.
- **`/post/comments`**: `comments[]` {`id`, `post_id`, `parent_id`, `depth`, `text`, `text_html`, `score`, `created_at`, `author` {`username`}}.
- **`/profile`**: `username`, `display_name`, `bio`, `url`, `avatar_url`, `post_count`, `created_at`. Empty in our capture: `bio`, `post_count`, `created_at`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Lobsters has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=lobsters-api).
- `502` / `503`: Lobsters did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
