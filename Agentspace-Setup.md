# Google Agentspace Setup Guide

Connect Google Agentspace to OgeonX LinkedIn Autopilot using the OpenAPI spec for automatic tool discovery.

---

## What Google Agentspace can do

- Call all 5 routine endpoints via natural language inside Agentspace agents
- Integrated into Google Workspace workflows — trigger LinkedIn posts from Sheets, Forms, or scheduled automations
- Uses the OpenAPI spec at `/openapi.json` for tool discovery — no manual configuration of each endpoint

---

## Prerequisites

- Google Agentspace account ([cloud.google.com/agentspace](https://cloud.google.com/agentspace))
- Server running with a public tunnel URL (Cloudflare Tunnel or equivalent)
- API key generated — see Step 1

---

## Step 1: Generate an API key

On your server machine, run:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Copy the output (64-character hex string). Add it to your server's `.env` file:

```env
API_KEYS=your-generated-key-here
```

If you want multiple API keys (e.g., one per integration), separate them with commas:

```env
API_KEYS=key-one-here,key-two-here
```

Restart the server:

```bash
npm run dev
```

---

## Step 2: Verify the OpenAPI spec

Open this URL in your browser:

```
https://YOUR_TUNNEL_URL/openapi.json
```

You should see the full API specification in JSON format listing all available operations (`postAINews`, `postThoughtLeadership`, `postWeeklyRoundup`, `postArticle`, `searchJobs`). If you see the JSON, the server is ready for Agentspace.

---

## Step 3: Add connector in Google Agentspace

1. Open **Google Agentspace** → **Connectors** → **Add connector**
2. Select **OpenAPI** or **REST API** as the connector type
3. Set the OpenAPI spec URL: `https://YOUR_TUNNEL_URL/openapi.json`
4. Set authentication type: **API Key**
5. Header name: `X-API-Key`
6. API Key value: paste the key you generated in Step 1
7. Click **Save and test connection**

Agentspace will read the spec and register all available operations automatically.

---

## Step 4: Test in Agentspace

In your Agentspace agent chat, try:

- "Post today's AI news to LinkedIn"
- "Search for machine learning jobs in Finland"
- "Post a weekly roundup to LinkedIn"
- "Post this article: https://example.com/article"
- "Post a thought leadership piece about cloud infrastructure"

---

## Step 5: Create automated workflows (optional)

In Google Agentspace, you can create a scheduled workflow:

1. Go to **Workflows** → **New workflow**
2. Set trigger: **Schedule** → every Monday at 10:00 (your timezone)
3. Add step: **Call connector operation** → select `linkedin-autopilot` → `postAINews`
4. Add step: **Log result** (optional — writes output to a Google Sheet or sends a notification)
5. Save and enable the workflow

Repeat for other routines (thought leadership on Wednesday, weekly roundup on Friday).

---

## Token and key renewal

API keys do not expire automatically. If you rotate keys:

1. Generate a new key (Step 1)
2. Update `.env` on the server, restart
3. Update the API Key value in the Agentspace connector settings

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | API key not set in `.env` or server not restarted | Check `.env` has `API_KEYS=...`, then `npm run dev` |
| `404` on `/openapi.json` | Server not running or tunnel inactive | Verify tunnel is active; check `https://YOUR_TUNNEL_URL/health` |
| `Operation not found` | Agentspace cached an old spec | Clear connector cache in Agentspace connector settings and re-fetch |
| Agentspace cannot reach URL | Tunnel URL changed or is down | Update connector with the new tunnel URL; restart Cloudflare Tunnel |
| `500 Internal Server Error` | Server-side issue | Check server logs: `npm run dev` output or your process manager logs |
