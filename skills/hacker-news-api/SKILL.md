---
name: hacker-news-api
description: "Hacker News API: story search by relevance or date, the current front page, Ask HN, Show HN, the comments of a story in thread order, and user profiles. Hacker News (news.ycombinator.com) is Y Combinator's link and discussion site for technology and startups. 6 endpoints, 1, 3, 4 or 10 credits each (1, 6, 8 or 21 from January 31, 2027), structured JSON. No account on Hacker News needed."
version: 1.0.0
tags: hacker-news, hacker-news-api, hackernews, hn-api, ycombinator, tech-news, startups, ask-hn, show-hn, comments, developer-sentiment, brand-monitoring, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/hackernews-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hacker-news-api
---

# Hacker News API - Story Search, Front Page, Ask HN, Show HN, Comments

Hacker News (news.ycombinator.com) is Y Combinator's link and discussion site for technology and startups. This skill reads story search by relevance or date, the current front page, Ask HN, Show HN, the comments of a story in thread order, and user profiles. All 6 endpoints return structured JSON, with no Hacker News account.

## When to trigger

Use this skill when the user asks to:
- Search Hacker News for stories about a product, a company or a technology
- See what is on the front page now
- Read the newest Ask HN or Show HN posts
- Read or summarise the discussion under a story
- Monitor mentions of a brand among developers

See also: `lobsters-api`, `product-hunt-api`, `reddit-search-api` and `github-api` for other developer sources.

## Limits to know first

- **Search finds stories, not comments**, and reaches at most 50 pages.
- `/post/comments` costs 10 credits a page (21 from January 31, 2027): check `comment_count` first.
- It answers an empty, free list both for a story without comments and for one that does not exist.
- `text` is filled only when the author wrote one, `external_url` only when a link was submitted.
- Usernames are case-sensitive. A profile has karma and bio, no join date.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=hacker-news-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=hacker-news-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Hacker News calls cost 1 to 10 credits (1 to 21 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/hackernews/search` | 3 per page (6 from January 31, 2027) | Stories that match a keyword, 20 a page, by relevance or newest first, with points and comment count. Up to 50 pages. |
| `POST /api/v1/hackernews/front-page` | 4 (8 from January 31, 2027) | The stories on the Hacker News front page now, up to 30, most points first. |
| `POST /api/v1/hackernews/ask` | 3 per page (6 from January 31, 2027) | Ask HN posts, newest first, 20 a page, with the text of the question. |
| `POST /api/v1/hackernews/show` | 3 per page (6 from January 31, 2027) | Show HN posts, newest first, 20 a page, with the link that was submitted. |
| `POST /api/v1/hackernews/post/comments` | 10 per page (21 from January 31, 2027) | The comments of a story in thread order, 100 a page. Each comment carries its depth and the item it answers. A story without comments answers an empty list. |
| `POST /api/v1/hackernews/profile` | 1 | A Hacker News user: karma and the text of the profile. Usernames are case-sensitive. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword`; `sort: latest` for the newest first.
2. `/post/comments` with a story's `url` for the discussion, 100 comments a page; `depth` and `parent_id` give the nesting.
3. `/front-page`, `/ask` and `/show` need no parameters.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search` | What to search for. Example: `postgres` |
| `sort` | no | `/search` | Default relevance. One of `relevance`, `latest` |
| `url` | yes | `/post/comments` | Link of the story, or its number. Example: `https://news.ycombinator.com/item?id=8863` |
| `username` | yes | `/profile` | Username, or a profile link. Example: `pg` |
| `cursor` | no | `/search`, `/ask`, `/show`, `/post/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

`/front-page` takes no parameters: send `{}`.

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/hackernews/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "postgres"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/hackernews/search",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"keyword": "postgres"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Hacker News does not show is `null`.

### `/search`

Body `{"keyword": "postgres"}`, one row of `posts`, abridged:

```json
{
  "id": "18717168",
  "url": "https://news.ycombinator.com/item?id=18717168",
  "title": "Bye Bye Mongo, Hello Postgres",
  "text": null,
  "external_url": "https://www.theguardian.com/info/2018/nov/30/bye-bye-mongo-hello-postgres",
  "created_at": "2018-12-19T17:08:53Z",
  "points": 1562,
  "comment_count": 417,
  "tags": [
    "story"
  ]
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `posts[]` {`id`, `url`, `title`, `text`, `external_url`, `created_at`, `points`, `comment_count`, `tags[]`, `author` {`username`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].text`.
- **`/front-page`**: `posts[]` {`id`, `url`, `title`, `text`, `external_url`, `created_at`, `points`, `comment_count`, `tags[]`, `author` {`username`}}.
- **`/ask`**: `posts[]` {`id`, `url`, `title`, `text`, `external_url`, `created_at`, `points`, `comment_count`, `tags[]`, `author` {`username`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].external_url`.
- **`/show`**: `posts[]` {`id`, `url`, `title`, `text`, `external_url`, `created_at`, `points`, `comment_count`, `tags[]`, `author` {`username`}}, `next_cursor`, `has_more`.
- **`/post/comments`**: `post` {`id`, `title`, `comment_count`}, `comments[]` {`id`, `parent_id`, `depth`, `url`, `text`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`.
- **`/profile`**: `username`, `url`, `bio`, `karma`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Hacker News has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=hacker-news-api).
- `502` / `503`: Hacker News did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
