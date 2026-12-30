---
name: douban-api
description: "Douban API: search across movies, series, books and albums, one title with its rating out of 10 and credits, short comments with stars, charts such as the Top 250, actors and directors, user profiles, groups and group topics. Douban (douban.com) is a Chinese site where people rate and discuss movies, series, books and music, and meet in groups. 8 endpoints, 1, 3, 4 or 6 credits each (1 to 12 from January 31, 2027), structured JSON. No account on Douban needed."
version: 1.0.0
tags: douban, douban-api, douban-movie, movie-ratings, book-ratings, music-ratings, china-entertainment, top-250, film-data, reviews, chinese-reviews, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/douban-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=douban-api
---

# Douban API - Movie, Series, Book and Music Ratings, Comments, Charts

Douban (douban.com) is a Chinese site where people rate and discuss movies, series, books and music, and meet in groups. This skill reads search across movies, series, books and albums, one title with its rating out of 10 and credits, short comments with stars, charts such as the Top 250, actors and directors, user profiles, groups and group topics. All 8 endpoints return structured JSON, with no Douban account.

## When to trigger

Use this skill when the user asks to:
- Get the Douban rating of a movie, series, book or album
- Read what Chinese audiences say about a title
- Read the Douban Top 250 or what is in theaters in China
- Look up an actor or director on Douban
- Read a Douban group topic

See also: `goodreads-api` for books in English; `zhihu-api` and `xiaohongshu-api` for other Chinese platforms.

## Limits to know first

- **Ratings are out of 10; the stars of a comment are out of 5.** Do not mix them.
- Comments come most popular first only. Long reviews are not offered.
- `/person` takes celebrity links and numbers; personage links do not work.
- `/group/topic` returns up to 100 replies; a group's topics cannot be listed.
- Fields that do not apply to a title are null or empty. Texts come back in Chinese, as on the site.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=douban-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=douban-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Douban calls cost 1 to 6 credits (1 to 12 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/douban/search` | 1 per page (2 from January 31, 2027) | Movies, series, books and albums on Douban that match a title or keyword, up to 20 a page, with rating out of 10, rating count, year and makers. English titles work. |
| `POST /api/v1/douban/subject` | 1 (3 from January 31, 2027) | One Douban entry in full: titles, rating out of 10 and rating count, synopsis, genres, countries, release dates, comment and review counts and honors. Movies and series add directors, cast and running time, books add authors, translators, publisher, pages, price and table of contents, albums add artists and tracks. Fields that do not apply are null or empty. |
| `POST /api/v1/douban/subject/comments` | 3 per page (7 from January 31, 2027) | Short comments on a movie, series, book or album, most popular first, 20 a page, with the commenter's rating of 1 to 5 stars, like count and location. |
| `POST /api/v1/douban/chart` | 6 per page (12 from January 31, 2027) | An official Douban chart or list in order, 20 a page: the Top 250 movies, movies in theaters, popular movies and series, bestselling and nonfiction books, popular albums. |
| `POST /api/v1/douban/person` | 3 (6 from January 31, 2027) | An actor, director or other film person on Douban: names, photo, short bio, gender, birth date and place, and follower count, as Douban writes them. |
| `POST /api/v1/douban/profile` | 4 (9 from January 31, 2027) | A Douban user's public profile: name, bio, location, follower and following counts, how many books, movies and albums they have marked, post and review counts, and when they joined. |
| `POST /api/v1/douban/group` | 1 | A Douban group: name, description, tags, member and post counts, and when it was created. |
| `POST /api/v1/douban/group/topic` | 1 (2 from January 31, 2027) | A topic in a Douban group with its full text, group, author and up to 100 replies. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword` (English titles work) for the `url` and rating.
2. `/subject` for the full entry (1 credit, 3 from January 31, 2027), `/subject/comments` for the short comments (3 credits a page, 7 from January 31, 2027).
3. `/chart` with a `chart` name for a list in order (6 credits a page, 12 from January 31, 2027).

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search` | What to search for. Example: `Harry Potter` |
| `type` | no | `/search` | What to search. movie includes series. all when left out. One of `all`, `movie`, `book`, `music` |
| `url` | yes | `/subject`, `/subject/comments` | Link of a movie, series, book or album, or its number. Example: `https://movie.douban.com/subject/1292052/` |
| `type` | no | `/subject`, `/subject/comments` | Only needed when url is a bare number: what the number is. movie when left out. One of `movie`, `tv`, `book`, `music` |
| `chart` | yes | `/chart` | movie_top250 (Top 250 movies), movie_showing (in theaters), movie_hot_gaia (popular movies), tv_hot (popular series), book_bestseller (bestselling books), book_nonfiction (popular nonfiction), music_single (popular music). One of `movie_top250`, `movie_showing`, `movie_hot_gaia`, `tv_hot`, `book_bestseller`, `book_nonfiction`, `music_single` |
| `url` | yes | `/person` | Celebrity link, or its number. Personage links do not work. Example: `https://movie.douban.com/celebrity/1054521/` |
| `username` | yes | `/profile` | Username or user number, or a profile link. Example: `ahbei` |
| `group_id` | yes | `/group` | Group number, or its link. Example: `39338` |
| `url` | yes | `/group/topic` | Topic link, or its number. Example: `https://www.douban.com/group/topic/509125930/` |
| `cursor` | no | `/search`, `/subject/comments`, `/chart` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/douban/subject \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://movie.douban.com/subject/1292052/"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/douban/subject",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"url": "https://movie.douban.com/subject/1292052/"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Douban does not show is `null`.

### `/subject`

Body `{"url": "https://movie.douban.com/subject/1292052/"}`, `data`, abridged:

```json
{
  "id": "1292052",
  "type": "movie",
  "title": "肖申克的救赎",
  "url": "https://movie.douban.com/subject/1292052/",
  "rating": 9.7,
  "rating_count": 3375001,
  "cover_url": "https://img3.doubanio.com/view/photo/m_ratio_poster/public/p2936346968.jpg",
  "info": "1994 / 美国 / 剧情 犯罪 / 弗兰克·德拉邦特 / 蒂姆·罗宾斯 摩根·弗里曼",
  "has_online_watch": true,
  "has_ebook": null,
  "original_title": "The Shawshank Redemption",
  "other_titles": [
    "月黑高飞(港)",
    "刺激1995(台)"
  ],
  "year": 1994,
  "synopsis": "一场谋杀案使银行家安迪（蒂姆·罗宾斯 Tim Robbins 饰）蒙冤入狱，谋杀妻子及其情人的指控将囚禁他终生。在肖申克监狱的首次现身就让监狱“大哥”瑞德（摩根·弗里曼 Morgan Freeman 饰）对他另眼相看。瑞...",
  "genres": [
    "剧情",
    "犯罪"
  ],
  "countries": [
    "美国"
  ],
  "languages": [
    "英语"
  ],
  "release_dates": [
    "2026-08-28(中国大陆)"
  ],
  "durations": [
    "142分钟"
  ],
  "episode_count": null,
  "directors": [
    "弗兰克·德拉邦特"
  ],
  "cast": [
    "蒂姆·罗宾斯",
    "摩根·弗里曼"
  ],
  "authors": [],
  "translators": [],
  "publishers": [],
  "isbn": null,
  "page_count": null,
  "price": null,
  "author_bio": null,
  "table_of_contents": null,
  "artists": [],
  "tracks": [],
  "comment_count": 673971,
  "review_count": 15101,
  "honors": [
    "豆瓣电影Top250"
  ]
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `results[]` {`id`, `type`, `title`, `url`, `rating`, `rating_count`, `cover_url`, `info`, `has_online_watch`, `has_ebook`, `subtitle`, `year`, `director`, `cast[]`, `author`, `artist`, `publisher`}, `next_cursor`, `has_more`. Empty in our capture: `results[].has_ebook`, `results[].subtitle`, `results[].author`, `results[].artist`, `results[].publisher`.
- **`/subject`**: `id`, `type`, `title`, `url`, `rating`, `rating_count`, `cover_url`, `info`, `has_online_watch`, `has_ebook`, `original_title`, `other_titles[]`, `year`, `synopsis`, `genres[]`, `countries[]`, `languages[]`, `release_dates[]`, `durations[]`, `episode_count`, `directors[]`, `cast[]`, `authors[]`, `translators[]`, `publishers[]`, `isbn`, `page_count`, `price`, `author_bio`, `table_of_contents`, `artists[]`, `tracks[]`, `comment_count`, `review_count`, `honors[]`. Empty in our capture: `has_ebook`, `episode_count`, `authors`, `translators`, `publishers`, `isbn`, `page_count`, `price`, `author_bio`, `table_of_contents`, `artists`, `tracks`.
- **`/subject/comments`**: `comments[]` {`id`, `text`, `stars`, `like_count`, `status`, `location`, `created_at`, `author` {`user_id`, `username`, `display_name`, `avatar_url`}}, `next_cursor`, `has_more`. Empty in our capture: `comments[].location`.
- **`/chart`**: `results[]` {`id`, `type`, `title`, `url`, `rating`, `rating_count`, `cover_url`, `info`, `has_online_watch`, `has_ebook`, `rank`, `excerpt`, `chart_title`}, `next_cursor`, `has_more`. Empty in our capture: `results[].has_ebook`.
- **`/person`**: `id`, `name`, `latin_name`, `url`, `avatar_url`, `bio`, `gender`, `birth_date`, `birth_place`, `follower_count`.
- **`/profile`**: `user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `location`, `follower_count`, `following_count`, `book_count`, `movie_count`, `music_count`, `post_count`, `review_count`, `created_at`. Empty in our capture: `bio`.
- **`/group`**: `group_id`, `name`, `url`, `description`, `slogan`, `avatar_url`, `tags[]`, `member_count`, `member_name`, `post_count`, `created_at`. Empty in our capture: `slogan`, `tags`.
- **`/group/topic`**: `id`, `url`, `title`, `text`, `created_at`, `reply_count`, `group` {`group_id`, `name`, `url`}, `author` {`username`, `display_name`, `url`}, `replies[]` {`id`, `text`, `like_count`, `created_at`, `author` {`username`, `display_name`, `url`}}.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Douban has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=douban-api).
- `502` / `503`: Douban did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
