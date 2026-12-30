---
name: discord-server-api
description: "Discord Server API: Discord's public server directory by category, one server by invite with member and online counts, and a server's public widget. Discord is a chat platform organised in servers; this skill reads public server data only, never messages or members. 3 endpoints, 1 or 3 credits each (1, 2 or 5 from January 31, 2027), structured JSON. No account on Discord needed."
version: 1.0.0
tags: discord, discord-api, discord-servers, discord-server-data, member-count, invite-lookup, community-research, gaming-communities, community-growth, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/discord-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=discord-server-api
---

# Discord Server API - Server Directory, Member Counts, Invite Lookup, Widget

Discord is a chat platform organised in servers; this skill reads public server data only, never messages or members. This skill reads Discord's public server directory by category, one server by invite with member and online counts, and a server's public widget. All 3 endpoints return structured JSON, with no Discord account.

## When to trigger

Use this skill when the user asks to:
- Get the member and online count of a Discord server from its invite
- Browse the largest public servers in a category
- Track the growth of a community on Discord
- See the public voice channels of a server with a widget

See also: `telegram-scraper-api` for public channels with their posts.

## Limits to know first

- **No messages, no member lists.** They are private and not offered.
- `/server/widget`, and `/server` with a server id instead of an invite, work only for servers that turned their public widget on.
- An expired invite is a `404`.
- No keyword search of servers: filter the directory by category.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=discord-server-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=discord-server-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Discord calls cost 1 to 3 credits (1 to 5 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/discord/servers` | 1 per page (2 from January 31, 2027) | Servers in Discord's public directory, 20 a page, with member and online counts. Filter by one category. |
| `POST /api/v1/discord/server` | 1 | One public server by invite code or invite link: member and online counts, description, boosts, feature flags, images and the channel the invite opens. A server id works only when the server has its public widget on. |
| `POST /api/v1/discord/server/widget` | 3 (5 from January 31, 2027) | The public widget of a server by its id: how many members are online, the public voice channels and an instant invite link. Works only for servers that have turned the widget on. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/server` with an `invite` code or link for one server.
2. `/servers` with a `category` for the public directory, 20 a page.
3. `/server/widget` with a `server_id` (3 credits, 5 from January 31, 2027) for the online count, voice channels and instant invite.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `category` | no | `/servers` | Directory category. Leave out for all of them. One of `gaming`, `entertainment`, `education`, `music`, `science-and-tech` |
| `invite` | yes | `/server` | Invite code, invite link (https://discord.gg/midjourney), or server id. Example: `midjourney` |
| `server_id` | yes | `/server/widget` | Discord server id, 17 to 20 digits. The server must have its public widget turned on. Example: `267624335836053506` |
| `cursor` | no | `/servers` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/discord/server \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"invite": "midjourney"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/discord/server",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"invite": "midjourney"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Discord does not show is `null`.

### `/server`

Body `{"invite": "midjourney"}`, `data`, abridged:

```json
{
  "id": "662267976984297473",
  "name": "Midjourney",
  "url": "https://discord.gg/midjourney",
  "description": "The official server for Midjourney, a text-to-image AI where your imagination is the only limit.",
  "member_count": 18031422,
  "online_count": 524972,
  "vanity_code": "midjourney",
  "icon_url": "https://cdn.discordapp.com/icons/662267976984297473/39128f6c9fc33f4c95a27d4c601ad7db.png",
  "banner_url": "https://cdn.discordapp.com/banners/662267976984297473/63249e6867f276efc07d32793b7b3b5a.png",
  "features": [
    "DEVELOPER_SUPPORT_SERVER",
    "NEWS"
  ],
  "invite_code": "midjourney",
  "invite_expires_at": null,
  "invite_channel": {
    "id": "999550150705954856",
    "name": "getting-started"
  },
  "splash_url": "https://cdn.discordapp.com/splashes/662267976984297473/4798759e115d2500fef16347d578729a.png",
  "is_verified": true,
  "is_partnered": false,
  "is_discoverable": true,
  "boost_count": 222,
  "boost_tier": 3,
  "verification_level": "low",
  "nsfw_level": "safe"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/servers`**: `servers[]` {`id`, `name`, `url`, `description`, `language`, `member_count`, `online_count`, `vanity_code`, `icon_url`, `banner_url`, `features[]`}, `next_cursor`, `has_more`. Empty in our capture: `servers[].vanity_code`.
- **`/server`**: `id`, `name`, `url`, `description`, `member_count`, `online_count`, `vanity_code`, `icon_url`, `banner_url`, `features[]`, `invite_code`, `invite_expires_at`, `invite_channel` {`id`, `name`}, `splash_url`, `is_verified`, `is_partnered`, `is_discoverable`, `boost_count`, `boost_tier`, `verification_level`, `nsfw_level`. Empty in our capture: `invite_expires_at`.
- **`/server/widget`**: `id`, `name`, `invite_url`, `online_count`, `voice_channel_count`, `voice_channels[]`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Discord has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=discord-server-api).
- `502` / `503`: Discord did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
