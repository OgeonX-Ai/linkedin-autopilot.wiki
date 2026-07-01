# API Reference

Base URL: `https://YOUR_TUNNEL_URL` (replace with your Cloudflare tunnel URL or hosted domain)

All endpoints that modify LinkedIn data require authentication. Read-only discovery endpoints (`/health`, `/openapi.json`, `/.well-known/*`) are public.

---

## Authentication

Three authentication methods are supported. Choose the one that matches your integration.

### Method 1: Bearer JWT — Claude Code, scheduled routines

Get a 30-day token by visiting `GET /routine/token` in a browser while your LinkedIn session is active. Use the token as a Bearer header on all subsequent calls.

```bash
curl -X POST https://YOUR_TUNNEL_URL/routine/post-ai-news \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

Token lifetime: 30 days. Renew by visiting `/routine/token` again.

### Method 2: API Key — Google Agentspace, n8n, Zapier, HTTP clients

Set one or more pre-shared keys in your `.env` file:

```env
API_KEYS=my-secret-key-1,my-secret-key-2
```

Send the key in the `X-API-Key` header or as a Bearer token:

```bash
# X-API-Key header (preferred)
curl -X POST https://YOUR_TUNNEL_URL/routine/post-ai-news \
  -H "X-API-Key: my-secret-key-1"

# Bearer fallback (also accepted)
curl -X POST https://YOUR_TUNNEL_URL/routine/post-ai-news \
  -H "Authorization: Bearer my-secret-key-1"
```

API keys do not expire. Rotate them by updating `API_KEYS` in `.env` and restarting the server.

### Method 3: OAuth 2.0 — ChatGPT, OpenAI Codex

Full OAuth 2.0 authorization code flow. ChatGPT's GPT Actions and OpenAI Codex initiate this flow automatically when configured with the server's OAuth endpoints.

See the [OAuth AS Endpoints](#oauth-as-endpoints) section below for the full flow documentation.

---

## Routine Endpoints

All routine endpoints require authentication (Method 1 or Method 2). They return `Content-Type: application/json`.

---

### POST /routine/post-ai-news

Fetches recent AI news from RSS feeds (TechCrunch AI, MIT Technology Review, O'Reilly Radar) and posts a curated summary to LinkedIn.

**Request body:** None required.

**Success response — 200**

```json
{
  "ok": true,
  "postId": "urn:li:share:7234567890123456789",
  "postUrl": "https://www.linkedin.com/feed/update/urn:li:share:7234567890123456789"
}
```

**Error responses**

| Status | Body | Meaning |
|---|---|---|
| 401 | `{"error":"unauthorized"}` | Missing or invalid auth token / API key |
| 502 | `{"ok":false,"error":"LinkedIn API error: ..."}` | LinkedIn rejected the post |
| 500 | `{"ok":false,"error":"..."}` | Internal server error (check server logs) |

**curl example**

```bash
curl -X POST https://YOUR_TUNNEL_URL/routine/post-ai-news \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

### POST /routine/post-thought-leadership

Generates and posts a Wednesday opinion piece on AI and technology, framed as professional insight.

**Request body:** None required.

**Success response — 200**

```json
{
  "ok": true,
  "postId": "urn:li:share:...",
  "postUrl": "https://www.linkedin.com/feed/update/urn:li:share:..."
}
```

**Error responses:** Same as `/routine/post-ai-news`.

**curl example**

```bash
curl -X POST https://YOUR_TUNNEL_URL/routine/post-thought-leadership \
  -H "X-API-Key: your-api-key-here"
```

---

### POST /routine/post-weekly-roundup

Posts a Friday digest summarizing the week's key AI and tech developments.

**Request body:** None required.

**Success response — 200**

```json
{
  "ok": true,
  "postId": "urn:li:share:...",
  "postUrl": "https://www.linkedin.com/feed/update/urn:li:share:..."
}
```

**curl example**

```bash
curl -X POST https://YOUR_TUNNEL_URL/routine/post-weekly-roundup \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

### POST /routine/post-article

Posts a long-form article to LinkedIn. Content is formatted up to LinkedIn's 3000-character limit with auto-generated hashtags based on topic. If `sourceUrl` is provided, LinkedIn renders a URL preview card alongside the post.

**Request body (JSON)**

| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | Article headline — prepended to the post |
| `body` | string | Yes | Article body text — trimmed to fit 3000-char total |
| `topic` | string | No | One of `"ai"`, `"tech"`, `"startup"`, `"future"` — controls hashtag selection. Defaults to `"ai"`. |
| `sourceUrl` | string | No | URL to attach as an article preview card |

**Success response — 200**

```json
{
  "ok": true,
  "postId": "urn:li:share:...",
  "postUrl": "https://www.linkedin.com/feed/update/urn:li:share:..."
}
```

**Error responses**

| Status | Body | Meaning |
|---|---|---|
| 400 | `{"ok":false,"error":"Both title and body are required for an article."}` | Missing required fields |
| 401 | `{"error":"unauthorized"}` | Missing or invalid auth |
| 502 | `{"ok":false,"error":"LinkedIn API error: ..."}` | LinkedIn rejected the post |

**curl example**

```bash
curl -X POST https://YOUR_TUNNEL_URL/routine/post-article \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Why Every Developer Should Understand LLM Context Windows",
    "body": "Context windows determine what an LLM can see and reason about...",
    "topic": "ai",
    "sourceUrl": "https://example.com/my-article"
  }'
```

---

### POST /routine/search-jobs

Searches Remotive.io (for remote roles) and Indeed Finland for open roles matching the provided criteria and returns the results. This endpoint does NOT search LinkedIn's job database — it queries third-party job boards.

**Request body (JSON)**

| Field | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Job title or skill keyword (e.g. `"machine learning engineer"`) |
| `location` | string | No | City or country (e.g. `"Helsinki"`, `"Remote"`) |
| `remote` | boolean | No | Filter for remote-only roles |

**Success response — 200**

```json
{
  "ok": true,
  "results": [
    {
      "title": "Senior ML Engineer",
      "company": "Acme Corp",
      "location": "Helsinki, Finland",
      "url": "https://remotive.io/job/1234567"
    },
    {
      "title": "Backend Developer",
      "company": "Finnish Startup Oy",
      "location": "Helsinki, Finland",
      "url": "https://fi.indeed.com/viewjob?jk=abc123"
    }
  ]
}
```

**curl example**

```bash
curl -X POST https://YOUR_TUNNEL_URL/routine/search-jobs \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "AI engineer", "location": "Finland", "remote": true}'
```

---

### GET /routine/token

Returns a 30-day signed JWT for the currently authenticated browser session. This endpoint requires an active session cookie — visit it in a browser after completing the OAuth login at `/auth/login`.

**Authentication:** Session cookie (browser only — not callable via API key or Bearer token).

**Success response — 200**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in_days": 30,
  "linkedinSub": "urn:li:person:abc123",
  "linkedinName": "Kim Harjamäki",
  "usage": "Add this as Authorization: Bearer <token> when calling /routine/post-ai-news"
}
```

**Error response**

| Status | Body | Meaning |
|---|---|---|
| 401 | `{"error":"not authenticated"}` | No active session — visit `/auth/login` first |

---

## MCP Tools (via /mcp)

The `/mcp` endpoint implements the MCP Streamable HTTP transport (spec version 2025-06-18). It accepts JSON-RPC 2.0 requests.

MCP calls require authentication via Bearer JWT or API key in the `Authorization` header. The endpoint supports both `GET` (for SSE stream initialization) and `POST` (for tool calls).

**Base JSON-RPC request structure**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "TOOL_NAME",
    "arguments": {}
  }
}
```

**MCP initialize handshake**

MCP clients must send an `initialize` request before making tool calls. This negotiates the protocol version and capabilities.

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "clientInfo": {
      "name": "my-client",
      "version": "1.0.0"
    },
    "capabilities": {}
  }
}
```

**Initialize response**

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": "2025-06-18",
    "serverInfo": {
      "name": "linkedin-mcp",
      "version": "1.0.0"
    },
    "capabilities": {
      "tools": {}
    }
  }
}
```

After initialize, send an `initialized` notification (no response expected), then proceed to tool calls:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

> Most MCP client libraries (OpenAI Codex, Claude Desktop, Claude Code) perform this handshake automatically. Manual HTTP callers must include it before any `tools/call` request.

---

### getProfile

Fetches the authenticated user's LinkedIn profile.

**Parameters:** None.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "getProfile",
    "arguments": {}
  }
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Name: Kim Harjamäki\nEmail: kim@example.com\nHeadline: AI Engineer\nLinkedIn ID: abc123"
      }
    ]
  }
}
```

---

### postUpdate

Posts a custom text update to LinkedIn.

**Parameters**

| Name | Type | Required | Constraints |
|---|---|---|---|
| `text` | string | Yes | 1–3000 characters |

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "postUpdate",
    "arguments": {
      "text": "Just shipped a new open-source tool for LinkedIn automation. Check it out!"
    }
  }
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Posted to LinkedIn!\nPost ID: urn:li:share:...\nURL: https://www.linkedin.com/feed/update/urn:li:share:..."
      }
    ]
  }
}
```

---

### postAINews

Posts a curated AI news summary sourced from RSS feeds.

**Parameters:** None.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "postAINews",
    "arguments": {}
  }
}
```

---

### postThoughtLeadership

Posts a Wednesday opinion piece on AI and technology.

**Parameters:** None.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "postThoughtLeadership",
    "arguments": {}
  }
}
```

---

### postWeeklyRoundup

Posts a Friday digest of the week's key developments.

**Parameters:** None.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "tools/call",
  "params": {
    "name": "postWeeklyRoundup",
    "arguments": {}
  }
}
```

---

### postArticle

Posts a long-form article with optional URL preview card.

**Parameters**

| Name | Type | Required | Constraints |
|---|---|---|---|
| `title` | string | Yes | Article headline |
| `body` | string | Yes | Article body — trimmed to fit 3000-char total |
| `topic` | string | No | `"ai"` \| `"tech"` \| `"startup"` \| `"future"` (default: `"ai"`) |
| `sourceUrl` | string | No | URL for article preview card |

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "method": "tools/call",
  "params": {
    "name": "postArticle",
    "arguments": {
      "title": "The Future of AI Agents",
      "body": "AI agents are becoming autonomous workers...",
      "topic": "ai",
      "sourceUrl": "https://myblog.com/ai-agents"
    }
  }
}
```

---

### searchJobs

Searches Remotive.io (for remote roles) and Indeed Finland for matching job listings. Returns up to 8 results with title, company, location, and URL. Does NOT search LinkedIn's job database.

**Parameters**

| Name | Type | Required | Constraints |
|---|---|---|---|
| `keyword` | string | No | Job title or skill |
| `location` | string | No | City or country |
| `remote` | boolean | No | Filter for remote-only roles |

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "searchJobs",
    "arguments": {
      "keyword": "AI product manager",
      "location": "Helsinki",
      "remote": false
    }
  }
}
```

---

### getRecentCommits

Reads git history from a local repository and returns recent commit metadata for use in composing LinkedIn posts about what you have been building.

**Parameters**

| Name | Type | Required | Constraints |
|---|---|---|---|
| `repoPath` | string | No | Absolute path to the git repo. Defaults to the MCP server's working directory. |
| `count` | number | No | Number of commits to return. Integer, 1–20. Default: 5. |

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 8,
  "method": "tools/call",
  "params": {
    "name": "getRecentCommits",
    "arguments": {
      "repoPath": "/home/kim/projects/my-app",
      "count": 10
    }
  }
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 8,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Recent commits in /home/kim/projects/my-app:\n\nabc1234 — feat: add OAuth 2.0 login (Kim, 2026-07-01)\ndef5678 — fix: token expiry handling (Kim, 2026-06-30)\n..."
      }
    ]
  }
}
```

---

## Company Page MCP Tools (via /mcp)

These tools post content to or manage a LinkedIn company/organization page instead of a personal profile. They require the `LINKEDIN_ORG_ID` environment variable to be set to your organization's LinkedIn numeric ID. They require `w_organization_social` and `rw_organization_admin` scopes in addition to `w_member_social`.

---

### updateCompanyPage

Updates the OgeonX AI LinkedIn company page profile — sets the About description (English + Finnish), tagline, specialties, and website URL via the LinkedIn API.

**Parameters:** None.

**Required env var:** `LINKEDIN_ORG_ID` must be set. Requires `rw_organization_admin` scope.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 9,
  "method": "tools/call",
  "params": {
    "name": "updateCompanyPage",
    "arguments": {}
  }
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 9,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Company page updated successfully."
      }
    ]
  }
}
```

---

### postCompanyUpdate

Posts a text update to the OgeonX AI LinkedIn company page. Use this for company brand content, product announcements, or company news — not personal insights.

**Parameters**

| Name | Type | Required | Constraints |
|---|---|---|---|
| `text` | string | Yes | 1–3000 characters |

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 10,
  "method": "tools/call",
  "params": {
    "name": "postCompanyUpdate",
    "arguments": {
      "text": "OgeonX LinkedIn Autopilot v2.0 is out — now supports company page posting and carousel posts."
    }
  }
}
```

---

### postCompanyAINews

Fetches a trending AI news headline from public RSS feeds and posts it to the company LinkedIn page. No parameters needed.

**Parameters:** None.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 11,
  "method": "tools/call",
  "params": {
    "name": "postCompanyAINews",
    "arguments": {}
  }
}
```

---

### postCompanyThoughtLeadership

Posts a thought-leadership insight about AI trends to the company LinkedIn page. Fetches a recent news item for context and composes an opinion-style post with a closing question.

**Parameters:** None.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "method": "tools/call",
  "params": {
    "name": "postCompanyThoughtLeadership",
    "arguments": {}
  }
}
```

---

### postCompanyWeeklyRoundup

Posts a weekly AI news roundup to the company LinkedIn page — curates top 5 stories into a save-worthy summary. Best posted on Fridays.

**Parameters:** None.

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 13,
  "method": "tools/call",
  "params": {
    "name": "postCompanyWeeklyRoundup",
    "arguments": {}
  }
}
```

---

### postCompanyArticle

Posts a long-form article to the company LinkedIn page. Formatted with hashtags and posted as the company, not as the authenticated user.

**Parameters**

| Name | Type | Required | Constraints |
|---|---|---|---|
| `title` | string | Yes | Article headline, max 150 characters |
| `body` | string | Yes | Article body, 50–2800 characters |
| `topic` | string | No | `"ai"` \| `"tech"` \| `"startup"` \| `"future"` (default: `"ai"`) |
| `sourceUrl` | string | No | URL for article preview card |

**Example call**

```json
{
  "jsonrpc": "2.0",
  "id": 14,
  "method": "tools/call",
  "params": {
    "name": "postCompanyArticle",
    "arguments": {
      "title": "How OgeonX Automates LinkedIn for 500+ Professionals",
      "body": "LinkedIn automation is no longer a luxury — it is infrastructure...",
      "topic": "ai",
      "sourceUrl": "https://ogeon.ai/blog/automation-case-study"
    }
  }
}
```

---

## Rate Limits

### LinkedIn API

LinkedIn does not publish exact rate limit numbers for the Marketing Developer Platform. In practice:

- **Posting:** LinkedIn detects and suppresses accounts that post more than a few times per hour. The recommended maximum is 3 posts per day per account.
- **Profile reads:** `/v2/userinfo` calls are lightweight and rate limits are generous; typical usage of 1 call per session is well within limits.
- **429 Too Many Requests:** If LinkedIn returns 429, the server propagates the error as `502 {"ok":false,"error":"LinkedIn API error: ..."}`. Wait at least 1 hour before retrying.

**Recommendation:** Use the Mon / Wed / Fri posting schedule built into the routine endpoints. Do not call posting endpoints in a loop.

### Remotive.io (job search)

Remotive.io is a free public API with no authentication required. Their informal rate limit is approximately 60 requests per minute. The `searchJobs` tool makes one request per call.

### Indeed RSS feed

Indeed's job search RSS feed is public and unauthenticated. No formal rate limit is published. The `searchJobs` tool makes one request per call to the RSS endpoint.

### TechCrunch / MIT Tech Review / O'Reilly RSS feeds

All RSS feeds used by `postAINews`, `postThoughtLeadership`, and `postWeeklyRoundup` are public HTTP endpoints. No authentication or rate limit applies. The server fetches these feeds once per tool call and does not cache them.

---

## OAuth AS Endpoints

These endpoints implement a minimal OAuth 2.0 Authorization Server so that ChatGPT GPT Actions and OpenAI Codex can authenticate users via LinkedIn before making MCP tool calls.

**Full flow:**

1. ChatGPT sends user to `GET /oauth/authorize`
2. Server redirects user to LinkedIn
3. LinkedIn redirects to `GET /oauth/callback` (stored internally as `/auth/callback` equivalent for this flow)
4. Server issues a short-lived code to ChatGPT
5. ChatGPT calls `POST /oauth/token` to exchange the code for a JWT
6. ChatGPT uses the JWT as a Bearer token on all `POST /mcp` calls

---

### GET /oauth/authorize

Entry point for the ChatGPT OAuth flow. Redirects the user to LinkedIn for authorization.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `client_id` | Yes | Your LinkedIn Developer App Client ID |
| `redirect_uri` | Yes | ChatGPT's callback URL (registered in ChatGPT's GPT Action config) |
| `state` | Yes | CSRF state string generated by ChatGPT |
| `response_type` | Yes | Must be `code` |

**Response:** 302 redirect to LinkedIn's authorization page.

**Error responses**

| Status | Body | Meaning |
|---|---|---|
| 400 | `{"error":"invalid_request","error_description":"redirect_uri required"}` | Missing redirect_uri |

---

### POST /oauth/token

Exchanges a short-lived authorization code for a JWT access token. Called by ChatGPT after the user completes LinkedIn authorization.

**Request body** (`application/x-www-form-urlencoded`)

| Field | Required | Description |
|---|---|---|
| `grant_type` | Yes | Must be `authorization_code` |
| `code` | Yes | The code received in the ChatGPT redirect callback |
| `redirect_uri` | Yes | Must match the URI used in `/oauth/authorize` |
| `client_id` | Yes | Your LinkedIn Developer App Client ID |
| `client_secret` | Yes | Your LinkedIn Developer App Client Secret |

**Success response — 200**

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**Error responses**

| Status | Body | Meaning |
|---|---|---|
| 400 | `{"error":"unsupported_grant_type"}` | `grant_type` is not `authorization_code` or `code` is missing |
| 400 | `{"error":"invalid_grant"}` | Code is expired (codes expire after 5 minutes) or already used |
| 400 | `{"error":"invalid_request"}` | Malformed request body |

---

## Discovery Endpoints

These endpoints are public (no authentication required).

---

### GET /.well-known/oauth-authorization-server

Returns OAuth 2.0 Authorization Server metadata per RFC 8414. Used by ChatGPT and OpenAI Codex to auto-discover the OAuth endpoints without manual configuration.

**Response — 200**

```json
{
  "issuer": "https://YOUR_TUNNEL_URL",
  "authorization_endpoint": "https://YOUR_TUNNEL_URL/oauth/authorize",
  "token_endpoint": "https://YOUR_TUNNEL_URL/oauth/token",
  "response_types_supported": ["code"],
  "grant_types_supported": ["authorization_code"],
  "token_endpoint_auth_methods_supported": ["client_secret_post"]
}
```

---

### GET /.well-known/oauth-protected-resource

Returns MCP resource metadata per the MCP 2025-06-18 specification. Used by MCP clients to discover the resource server's capabilities and required authorization server.

---

### GET /openapi.json

Returns the full OpenAPI 3.0 specification for all HTTP endpoints. Use this to register the server as a tool in Google Agentspace or any OpenAPI-compatible platform.

---

### GET /health

Simple liveness check. Returns 200 if the server is running.

**Response — 200**

```json
{
  "status": "ok"
}
```

---

### GET /admin/users

Returns all connected LinkedIn users with their session metadata. Protected by the `ADMIN_SECRET` environment variable.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `secret` | Yes | Must match `ADMIN_SECRET` from `.env` |

**Success response — 200**

```json
{
  "users": [
    {
      "sessionId": "uuid-...",
      "linkedinSub": "abc123",
      "expiresAt": 1751400000000
    }
  ]
}
```

**Error response**

| Status | Body | Meaning |
|---|---|---|
| 401 | `{"error":"unauthorized"}` | Missing or wrong `secret` parameter, or `ADMIN_SECRET` not set |

---

## Error Reference

| HTTP Status | JSON body | Meaning | Fix |
|---|---|---|---|
| 400 | `{"error":"invalid_request"}` | Malformed request body or missing required parameter | Check request body shape and Content-Type header |
| 400 | `{"error":"invalid_grant"}` | OAuth code expired or already used | Restart the OAuth flow — codes expire after 5 minutes |
| 400 | `{"error":"invalid_state"}` | OAuth state mismatch | Tunnel URL likely changed — update `.env` and LinkedIn redirect URIs |
| 400 | `{"error":"unsupported_grant_type"}` | OAuth token request missing `grant_type=authorization_code` | Fix the token request parameters |
| 401 | `{"error":"unauthorized"}` | No auth header, invalid JWT, or wrong API key | Provide a valid Bearer JWT or X-API-Key header |
| 401 | `{"error":"not authenticated"}` | No active LinkedIn session when calling `/routine/token` | Visit `/auth/login` in a browser first |
| 403 | LinkedIn API permission error | LinkedIn app lacks required product permissions | Add "Share on LinkedIn" product in LinkedIn Developer App and wait for approval |
| 502 | `{"ok":false,"error":"LinkedIn API error: ..."}` | LinkedIn's API returned an error | Check the error message; common causes: post too long, access token expired |
| 500 | `{"ok":false,"error":"..."}` | Unhandled server error | Check server process logs for the stack trace |

---

## LinkedIn Auth Endpoints

These endpoints handle the initial LinkedIn browser-based OAuth flow for direct users (not ChatGPT).

| Endpoint | Description |
|---|---|
| `GET /auth/login` | Redirects user to LinkedIn authorization page |
| `GET /auth/callback` | LinkedIn redirects here after user approves; stores session |

After visiting `/auth/callback` successfully, call `GET /routine/token` to get a JWT for API use.
