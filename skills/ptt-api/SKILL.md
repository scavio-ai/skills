---
name: ptt-api
description: "PTT API: posts of a board, title search inside a board, one post with every comment, comments filtered by push, boo or neutral, the busiest boards right now, and the board directory. PTT (ptt.cc) is Taiwan's largest bulletin board, in Traditional Chinese. 6 endpoints, 1, 2 or 9 credits each (1, 5 or 19 from January 31, 2027), structured JSON. No account on PTT needed."
version: 1.0.0
tags: ptt, ptt-api, ptt-cc, taiwan, taiwan-social-media, bulletin-board, traditional-chinese, forum, comments, sentiment-analysis, social-listening, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/ptt-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ptt-api
---

# PTT API - Taiwan Bulletin Board Posts, Comments, Hot Boards

PTT (ptt.cc) is Taiwan's largest bulletin board, in Traditional Chinese. This skill reads posts of a board, title search inside a board, one post with every comment, comments filtered by push, boo or neutral, the busiest boards right now, and the board directory. All 6 endpoints return structured JSON, with no PTT account.

## When to trigger

Use this skill when the user asks to:
- Research what people in Taiwan say about a brand, a stock or a topic
- Read the newest posts of a PTT board such as Stock or Gossiping
- Search a PTT board by title
- Measure sentiment from pushes and boos
- See which PTT boards are busiest now

See also: `zhihu-api`, `v2ex-api` and `douban-api` for discussion in mainland China.

## Limits to know first

- **Search works inside one board and matches titles only.** There is no search across boards.
- List `score` stops at 100 and moves in tens below zero, as the board shows it. `/post` has the exact push, boo and arrow counts.
- `posted_at_local` of a comment is Taiwan time without a year, because PTT shows none.
- Lists and search cost 9 credits a page (19 from January 31, 2027); reading a post costs 1.
- A board that does not exist is an empty, free answer; a missing post is a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ptt-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ptt-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. PTT calls cost 1 to 9 credits (1 to 19 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/ptt/board/posts` | 9 per page (19 from January 31, 2027) | Posts on one board of PTT, Taiwan's largest bulletin board, newest first, about 20 a page. The first page also carries the pinned posts. score is pushes minus boos as the board shows it, so it stops at 100. |
| `POST /api/v1/ptt/search` | 9 per page (19 from January 31, 2027) | Posts on one PTT board whose title matches a keyword, newest first, 20 a page. PTT has no search across boards. score is pushes minus boos as the board shows it, so it stops at 100. |
| `POST /api/v1/ptt/post` | 1 | One PTT post with its full text, links, images and every comment in one answer, plus its push, boo and neutral (arrow) counts. posted_at_local of a comment is month, day and time in Taiwan: PTT shows no year. |
| `POST /api/v1/ptt/post/comments` | 1 per page | Comments on a PTT post in floor order, 50 a page, optionally only pushes, boos or arrows, or only one user's. total_count is the number that match. The post endpoint returns all comments at once. |
| `POST /api/v1/ptt/boards/trending` | 2 (5 from January 31, 2027) | PTT's busiest boards right now, up to 128 in one answer, by the number of people online. A board's name is what the other endpoints take as board. |
| `POST /api/v1/ptt/boards/directory` | 2 (5 from January 31, 2027) | One level of PTT's board directory. Without folder_id it is the top level. Send the id of a folder as folder_id to open it; a row of type board is a board whose name the other endpoints take. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/boards/trending` or `/boards/directory` for the board names; a board's `name` is the `board` of the other endpoints.
2. `/search` with `board` and `keyword`, or `/board/posts` for the newest posts.
3. `/post` with the post's `url` returns the text and every comment for 1 credit. Use `/post/comments` only to filter by `sentiment` or `username`, or to page.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `board` | yes | `/board/posts`, `/search` | English board name (any case) or a board link. Example: `Stock` |
| `keyword` | yes | `/search` | Words in the title. PTT's own operators work too: author:<username>, recommend:50 (at least 50 pushes), thread:<title>. Example: `NVIDIA` |
| `url` | yes | `/post`, `/post/comments` | Post link, as in the url of a listed post. Example: `https://www.ptt.cc/bbs/Stock/M.1797928322.A.714.html` |
| `sentiment` | no | `/post/comments` | push = upvote, boo = downvote, arrow = neutral. Default all. One of `all`, `push`, `boo`, `arrow` |
| `username` | no | `/post/comments` | Only this user's comments |
| `keyword` | no | `/boards/trending` | Only hot boards whose name or title contains this. Example: `baseball` |
| `folder_id` | no | `/boards/directory` | id of a row of type folder. Example: `2870` |
| `cursor` | no | `/board/posts`, `/search`, `/post/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/ptt/post/comments \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.ptt.cc/bbs/Stock/M.1797928322.A.714.html", "sentiment": "push"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/ptt/post/comments",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"url": "https://www.ptt.cc/bbs/Stock/M.1797928322.A.714.html", "sentiment": "push"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value PTT does not show is `null`.

### `/post/comments`

Body `{"url": "https://www.ptt.cc/bbs/Stock/M.1797928322.A.714.html", "sentiment": "push"}`, one row of `comments`, abridged:

```json
{
  "floor": 1,
  "sentiment": "push",
  "text": "不漲價是利空吧",
  "image_urls": [],
  "posted_at_local": "12/22 16:32",
  "is_post_author": false
}
```

### `/boards/trending`

Body `{}`, one row of `boards`, abridged:

```json
{
  "id": "Gossiping",
  "name": "Gossiping",
  "title": "[八翻] 冬至 ＆ 世界矮子日",
  "category": "綜合",
  "url": "https://www.ptt.cc/bbs/Gossiping/index.html",
  "online_count": 4103
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/board/posts`**: `posts[]` {`id`, `url`, `board`, `title`, `category`, `score`, `is_pinned`, `is_reply`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`.
- **`/search`**: `posts[]` {`id`, `url`, `board`, `title`, `category`, `score`, `is_pinned`, `is_reply`, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`.
- **`/post`**: `id`, `url`, `board`, `title`, `category`, `text`, `score`, `push_count`, `boo_count`, `arrow_count`, `comment_count`, `image_urls[]`, `links[]`, `is_reply`, `is_edited`, `created_at`, `author` {`username`, `display_name`}, `comments[]` {`floor`, `sentiment`, `text`, `image_urls[]`, `posted_at_local`, `is_post_author`, `author` {`username`}}. Empty in our capture: `image_urls`, `comments[].image_urls`.
- **`/post/comments`**: `comments[]` {`floor`, `sentiment`, `text`, `image_urls[]`, `posted_at_local`, `is_post_author`, `author` {`username`}}, `total_count`, `next_cursor`, `has_more`. Empty in our capture: `comments[].image_urls`.
- **`/boards/trending`**: `boards[]` {`id`, `name`, `title`, `category`, `url`, `online_count`}.
- **`/boards/directory`**: `entries[]` {`type`, `id`, `name`, `title`, `category`, `url`, `online_count`, `parent_id`}.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: PTT has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ptt-api).
- `502` / `503`: PTT did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
