---
name: medium-api
description: "Medium API: author profiles, an author's or a publication's stories with text, claps and responses, the latest stories under a tag, tag search, and one story in full. Medium (medium.com) is a publishing platform for articles by authors and publications. 7 endpoints, 1, 2 or 4 credits each (2, 5 or 9 from January 31, 2027), structured JSON. No account on Medium needed."
version: 1.0.0
tags: medium, medium-api, medium-scraper, medium-articles, stories, publications, authors, blog-content, tags, content-research, rag, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/medium-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=medium-api
---

# Medium API - Stories, Authors, Publications, Tags

Medium (medium.com) is a publishing platform for articles by authors and publications. This skill reads author profiles, an author's or a publication's stories with text, claps and responses, the latest stories under a tag, tag search, and one story in full. All 7 endpoints return structured JSON, with no Medium account.

## When to trigger

Use this skill when the user asks to:
- Read an author's or a publication's Medium stories
- Follow the latest stories under a tag
- Get the text, claps and tags of one story
- Find Medium tags and their follower and story counts
- Feed public articles to a RAG index

See also: `substack-api` for newsletters, `url-to-markdown-api` for any other article page.

## Limits to know first

- **No keyword search of stories, and no responses text.** Start from a tag, an author or a publication.
- **Member-only stories come with their public preview only.**
- List answers are large: stories carried 9,000 to 24,000 characters each.
- Lists give the day of publication; `/post` gives the time.
- Tag stories come in every language.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=medium-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=medium-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Medium calls cost 1 to 4 credits (2 to 9 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/medium/profile` | 2 | A Medium author: name, bio, follower and following counts, avatar, and whether they are in the Partner Program. |
| `POST /api/v1/medium/user/posts` | 1 per page (2 from January 31, 2027) | An author's stories, newest first, 10 a page, with text, tags, clap and response counts and reading time. A list ends at the newest 25; past the first page the text is an opening line, so send the url to post for the full text. Member-only stories can be cut to the public preview. |
| `POST /api/v1/medium/publication` | 4 (9 from January 31, 2027) | A Medium publication: name, tagline, description, subscriber count, its own domain and who created it. |
| `POST /api/v1/medium/publication/posts` | 1 per page (2 from January 31, 2027) | Stories of a Medium publication, newest first, 10 a page, with text, tags, clap and response counts and reading time. A list ends at the newest 25; past the first page the text is an opening line, so send the url to post for the full text. Member-only stories can be cut to the public preview. |
| `POST /api/v1/medium/tag/posts` | 1 per page (2 from January 31, 2027) | The latest stories under a Medium tag, 10 a page, with text, tags, clap and response counts and reading time. Stories come in every language. |
| `POST /api/v1/medium/search/tags` | 2 per page (5 from January 31, 2027) | Medium tags that match a keyword, 10 a page, with follower and story counts. |
| `POST /api/v1/medium/post` | 2 | One Medium story by link: full text and paragraphs, tags, clap, clapper and response counts, word count, author and publication. A member-only story comes with its public preview only. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search/tags` with `keyword` for the tag, then `/tag/posts` for its latest stories.
2. `/user/posts` or `/publication/posts` for stories newest first; the first page carries the full text, later pages an opening line. A list ends at 25 stories.
3. `/post` with a story's `url` (2 credits) for the paragraphs, the exact time and the clapper count.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts` | Medium username, with or without @, or a profile link. Example: `netflixtechblog` |
| `publication` | yes | `/publication`, `/publication/posts` | The publication's name in its Medium link, or the link itself. Example: `netflix-techblog` |
| `tag` | yes | `/tag/posts` | Tag as in its Medium link. Spaces become hyphens. Find tags with search/tags. Example: `machine-learning` |
| `keyword` | yes | `/search/tags` | What to search for. Example: `machine learning` |
| `url` | yes | `/post` | Story link, or its id. Example: `https://netflixtechblog.com/building-a-real-time-ads-entity-graph-68e747e53371` |
| `cursor` | no | `/user/posts`, `/publication/posts`, `/tag/posts`, `/search/tags` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/medium/publication \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"publication": "netflix-techblog"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/medium/publication",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"publication": "netflix-techblog"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Medium does not show is `null`.

### `/publication`

Body `{"publication": "netflix-techblog"}`, `data`, abridged:

```json
{
  "id": "2615bd06b42e",
  "slug": "netflix-techblog",
  "name": "Netflix TechBlog",
  "tagline": "Learn about Netflix’s world class engineering efforts…",
  "description": "Learn about Netflix’s world class engineering efforts, company culture, product developments and more.",
  "url": "https://netflixtechblog.com",
  "domain": "netflixtechblog.com",
  "avatar_url": "https://miro.medium.com/v2/resize:fit:1200/1*ty4NvNrGg4ReETxqU2N3Og.png",
  "subscriber_count": 220314,
  "creator": {
    "user_id": "c3aeaf49d8a4",
    "username": "netflixtechblog",
    "display_name": "Netflix Technology Blog"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `twitter_username`, `is_partner`, `follower_count`, `following_count`. Empty in our capture: `twitter_username`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `tags[]`, `created_at`, `like_count`, `comment_count`, `reading_time_minutes`, `is_members_only`, `image_url`, `publication` {`id`, `slug`, `name`}, `author` {`username`, `display_name`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].publication.id`, `posts[].publication.slug`.
- **`/publication`**: `id`, `slug`, `name`, `tagline`, `description`, `url`, `domain`, `avatar_url`, `subscriber_count`, `creator` {`user_id`, `username`, `display_name`}.
- **`/publication/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `tags[]`, `created_at`, `like_count`, `comment_count`, `reading_time_minutes`, `is_members_only`, `image_url`, `publication` {`id`, `slug`, `name`}, `author` {`username`, `display_name`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].publication.id`, `posts[].publication.slug`.
- **`/tag/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `tags[]`, `created_at`, `like_count`, `comment_count`, `reading_time_minutes`, `is_members_only`, `image_url`, `publication` {`id`, `slug`, `name`}, `author` {`username`, `display_name`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].publication.id`, `posts[].publication.slug`.
- **`/search/tags`**: `tags[]` {`slug`, `name`, `url`, `follower_count`, `post_count`}, `next_cursor`, `has_more`.
- **`/post`**: `id`, `url`, `title`, `text`, `tags[]`, `created_at`, `like_count`, `comment_count`, `reading_time_minutes`, `is_members_only`, `image_url`, `publication` {`id`, `slug`, `name`}, `author` {`username`, `display_name`, `user_id`, `bio`, `avatar_url`, `follower_count`}, `excerpt`, `paragraphs[]` {`type`, `text`}, `canonical_url`, `language`, `word_count`, `clapper_count`, `updated_at`. Empty in our capture: `tags`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Medium has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=medium-api).
- `502` / `503`: Medium did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
