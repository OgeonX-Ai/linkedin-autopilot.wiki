# OpenAI Codex Setup Guide

Connect OpenAI Codex CLI to OgeonX LinkedIn Autopilot via MCP for LinkedIn automation inside your coding workflow.

---

## What Codex can do

- Call all LinkedIn tools via natural language from your terminal
- Post about commits as you make them — "look at my git log and post about what I built today"
- Full MCP protocol support — tools are auto-discovered, no manual endpoint configuration
- Integrated into your coding workflow so LinkedIn content happens alongside your dev work

---

## Prerequisites

- OpenAI Codex CLI installed:
  ```bash
  npm install -g @openai/codex
  ```
- Server running with a public tunnel URL
- LinkedIn connected — visited `/auth/login` at least once

---

## Step 1: Get your JWT token

1. Visit `https://YOUR_TUNNEL_URL/routine/token`
2. Copy the `token` value from the JSON response

This token is valid for 30 days.

---

## Step 2: Configure Codex

Edit `~/.codex/config.yaml` (create the file if it does not exist).

### Option A: JWT Bearer token (recommended — simpler)

```yaml
mcpServers:
  linkedin-autopilot:
    type: sse
    url: https://YOUR_TUNNEL_URL/mcp
    headers:
      Authorization: Bearer YOUR_JWT_TOKEN
```

### Option B: OAuth 2.0 full flow

Use this if you want Codex to handle token refresh automatically via the OAuth flow:

```yaml
mcpServers:
  linkedin-autopilot:
    type: sse
    url: https://YOUR_TUNNEL_URL/mcp
    oauth:
      authorizationUrl: https://YOUR_TUNNEL_URL/oauth/authorize
      tokenUrl: https://YOUR_TUNNEL_URL/oauth/token
      clientId: YOUR_LINKEDIN_CLIENT_ID
      clientSecret: YOUR_LINKEDIN_CLIENT_SECRET
      scopes:
        - openid
        - profile
        - email
        - w_member_social
```

Replace `YOUR_LINKEDIN_CLIENT_ID` and `YOUR_LINKEDIN_CLIENT_SECRET` with the values from your LinkedIn Developer application.

---

## Step 3: Verify connection

```bash
codex "What is my LinkedIn profile?"
```

Expected response: your name, headline, and LinkedIn ID. If you see this, the connection is working.

---

## Step 4: Example commands

```bash
# Post about today's commits
codex "Look at my recent git commits and post about what I've been building to LinkedIn"

# Post AI news
codex "Post today's most important AI news to my LinkedIn"

# Search for jobs
codex "Search for senior DevOps engineer jobs in Helsinki and show me the results"

# Write and post a thought leadership article
codex "Write a thought leadership post about AI adoption in Finnish companies and post it"

# Post weekly roundup
codex "Post this week's AI roundup to LinkedIn"

# Share an article
codex "Post this article to my LinkedIn: https://example.com/article"
```

---

## Token renewal

Tokens last **30 days**. When expired:

1. Visit `https://YOUR_TUNNEL_URL/routine/token`
2. Copy the new token
3. Update `~/.codex/config.yaml` with the new value under `Authorization: Bearer`

If you used OAuth Option B, Codex handles refresh automatically.

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `MCP server not found` | config.yaml path or syntax wrong | Check `~/.codex/config.yaml` exists and YAML indentation is correct |
| `401 Unauthorized` | JWT expired | Get new token from `/routine/token`, update config.yaml |
| `Tool not available` | Server not running | Check `https://YOUR_TUNNEL_URL/health` — restart server and tunnel if needed |
| `Connection refused` | Tunnel down | Restart Cloudflare Tunnel: `cloudflared tunnel run` |
