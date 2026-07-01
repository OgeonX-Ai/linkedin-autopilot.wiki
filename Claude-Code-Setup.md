# Claude Code Setup Guide

Connect Claude Code to OgeonX LinkedIn Autopilot for automated and on-demand LinkedIn posting.

---

## What Claude Code can do with this integration

- **Scheduled LinkedIn posts (3x/week automated)** — set up routines that fire without you lifting a finger
- **On-demand posting** — "Post about what I've been building" turns your work into LinkedIn content instantly
- **Job search** — "Find DevOps jobs in Helsinki" queries LinkedIn and returns structured results
- **Article creation** — "Write and post a thought leadership piece about AI in Finland" handles research, writing, and publishing in one shot

---

## Prerequisites

- Claude Code installed ([claude.ai/code](https://claude.ai/code))
- Server running with a public tunnel URL (Cloudflare Tunnel or equivalent)
- LinkedIn connected — you must have visited `/auth/login` on your server at least once

---

## Step 1: Get your JWT token

1. Visit `https://YOUR_TUNNEL_URL/auth/login` — authorize LinkedIn when prompted
2. Visit `https://YOUR_TUNNEL_URL/routine/token`
3. Copy the `token` value from the JSON response
4. This token is valid for **30 days**

---

## Step 2: Create scheduled routines

In the Claude Code sidebar: **Routines → New routine**

### Routine 1: AI News (Mon / Tue / Thu at 10:00 EET)

- **Schedule:** `0 10 * * 1,2,4` (cron) — or select Monday, Tuesday, Thursday at 10:00
- **Prompt:**

```
Call POST https://YOUR_TUNNEL_URL/routine/post-ai-news with header:
Authorization: Bearer YOUR_TOKEN_HERE
Report the result back to me.
```

### Routine 2: Thought Leadership (Wednesday at 11:00 EET)

- **Schedule:** `0 11 * * 3`
- **Prompt:**

```
Call POST https://YOUR_TUNNEL_URL/routine/post-thought-leadership with header:
Authorization: Bearer YOUR_TOKEN_HERE
Report the result back to me.
```

### Routine 3: Weekly Roundup (Friday at 10:00 EET)

- **Schedule:** `0 10 * * 5`
- **Prompt:**

```
Call POST https://YOUR_TUNNEL_URL/routine/post-weekly-roundup with header:
Authorization: Bearer YOUR_TOKEN_HERE
Report the result back to me.
```

---

## Step 3: Test it works

In Claude Code chat, type:

```
Call POST https://YOUR_TUNNEL_URL/routine/post-ai-news
with Authorization: Bearer YOUR_TOKEN
```

You should see a success response with the post URL or post ID from LinkedIn.

---

## Step 4: On-demand commands

You can ask Claude Code directly in chat at any time:

- "Post today's AI news to my LinkedIn" → calls `/routine/post-ai-news`
- "Search for senior developer jobs in Helsinki" → calls `/routine/search-jobs`
- "Post a thought leadership piece about AI" → calls `/routine/post-thought-leadership`
- "What jobs are available remotely?" → calls `/routine/search-jobs` with `remote: true`
- "Post my weekly roundup" → calls `/routine/post-weekly-roundup`
- "Share this article: https://example.com/article" → calls `/routine/post-article`

---

## Token renewal

Tokens last **30 days**. When expired:

1. Visit `https://YOUR_TUNNEL_URL/routine/token`
2. Copy the new token value
3. Update each of your routines with the new token

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | Token expired or missing | Get new token from `/routine/token`, update routines |
| Routine not firing | Computer was asleep at schedule time | Claude Code routines run locally — ensure machine is on |
| Post not appearing on LinkedIn | LinkedIn app not approved | Ensure "Share on LinkedIn" product is approved in your LinkedIn Developer app |
| `500 Internal Server Error` | Server-side issue | Check server logs; verify tunnel is active |
