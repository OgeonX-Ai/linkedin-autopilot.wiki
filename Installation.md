# Installation Guide — Zero to Automated LinkedIn in 30 Minutes

This guide takes you from a blank machine to a fully operational LinkedIn autopilot that posts on a schedule every week. Follow every step in order. The whole process takes about 30 minutes on a first run.

---

## What you'll have at the end

By the time you finish this guide you will have:

- A running OgeonX MCP server on your local machine (port 3000)
- A Cloudflare tunnel giving the server a public HTTPS URL
- Your LinkedIn account connected via OAuth
- A 30-day JWT token you can embed in Claude Code routines or any HTTP client
- Automated posts firing on a Mon / Wed / Fri schedule (optional, Step 7)

You will NOT need to keep a browser tab open. The server runs in a terminal window or process manager and posts automatically.

---

## Prerequisites

Before you start, make sure you have the following installed and available.

| Requirement | Why | Get it |
|---|---|---|
| Node.js 20 or later | Runs the server | https://nodejs.org |
| Git | Clone the repository | https://git-scm.com |
| cloudflared CLI | Creates a public HTTPS tunnel to your local server | See Step 4 |
| A LinkedIn account | The account that will post content | https://linkedin.com |
| A LinkedIn Developer App | Provides the OAuth credentials | https://www.linkedin.com/developers/apps |

Before you start, make sure you have the following installed and available.

| Requirement | Why | Get it |
|---|---|---|
| Node.js 20 or later | Runs the server | https://nodejs.org |
| Git | Clone the repository | https://git-scm.com |
| cloudflared CLI | Creates a public HTTPS tunnel to your local server | See Step 4 |
| A LinkedIn account | The account that will post content | https://linkedin.com |
| A LinkedIn Developer App | Provides the OAuth credentials | https://www.linkedin.com/developers/apps |

---

## Step 1: Clone and Install

```bash
git clone https://github.com/OgeonX-Ai/linkedin-autopilot.git
cd linkedin-autopilot
npm install
```

After `npm install` completes you should see no errors. If you see peer-dependency warnings, ignore them — they are informational only.

---

## Step 2: Create a LinkedIn Developer App

You need OAuth credentials from LinkedIn. This is free and takes about 5 minutes.

1. Go to **https://www.linkedin.com/developers/apps** and click **Create app**.
2. **App name:** "LinkedIn Autopilot" (or any name you prefer).
3. **LinkedIn Page:** Select your company page. If you do not have one, create a free LinkedIn Page first — LinkedIn requires an associated page for developer apps.
4. **App Logo:** Upload any square image (PNG or JPG, at least 100x100 px). LinkedIn requires a logo.
5. Click **Create app**.
6. Open the **Auth** tab of your new app.
   - Copy the **Client ID** — you will need this in Step 3.
   - Copy the **Client Secret** — treat this like a password.
7. Still on the Auth tab, find **OAuth 2.0 settings → Authorized redirect URLs for your app**.
   - You will not have your tunnel URL yet (that is Step 4), but come back here once you do and add both:
     - `https://YOUR_TUNNEL_URL/auth/callback`
     - `https://YOUR_TUNNEL_URL/oauth/callback`
   - LinkedIn rejects OAuth flows that use unregistered redirect URLs, so this step is mandatory.
8. Open the **Products** tab and request access to:
   - **Share on LinkedIn** — required for posting content.
   - **Sign In with LinkedIn using OpenID Connect** — required for the auth flow.
   - Approval for "Share on LinkedIn" is usually automatic. OpenID Connect may require a short review.

---

## Step 3: Configure Environment Variables

```bash
cp .env.example .env
```

Open `.env` in any text editor and fill in each value:

```env
# --- LinkedIn OAuth credentials (from Step 2, Auth tab) ---
LINKEDIN_CLIENT_ID=           # e.g. 86abc123xyz
LINKEDIN_CLIENT_SECRET=       # e.g. WPL_AP0...

# --- Session security (generate a random secret) ---
# Run this command to generate one:
#   node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
SESSION_SECRET=               # Must be at least 32 characters

# --- Server ---
PORT=3000
SERVER_URL=                   # Your Cloudflare tunnel URL — set this after Step 4
                              # e.g. https://abc-def-123.trycloudflare.com

# --- LinkedIn redirect URI ---
LINKEDIN_REDIRECT_URI=        # YOUR_TUNNEL_URL/auth/callback
                              # e.g. https://abc-def-123.trycloudflare.com/auth/callback

# --- CORS (allow ChatGPT to call /mcp) ---
ALLOWED_ORIGINS=https://chatgpt.com

# --- Admin dashboard (optional) ---
ADMIN_SECRET=                 # Any string — protects GET /admin/users?secret=X

# --- API keys for Google Agentspace, n8n, Zapier (optional) ---
# Comma-separated list of keys you generate yourself, e.g.:
#   API_KEYS=key-abc123,key-xyz456
API_KEYS=
```

**Important:** `SESSION_SECRET` must be at least 32 characters. The server refuses to start without it. Generate one using the commands below.

**Generating SESSION_SECRET — pick your shell:**

```bash
# Bash / macOS / Linux / Git Bash on Windows
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

```powershell
# Windows PowerShell
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
# Or using PowerShell's own crypto (also valid):
[System.Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

Both commands produce a 44-character base64 string that exceeds the 32-character minimum. Paste the output as the value of `SESSION_SECRET`.

---

## Step 4: Start the Cloudflare Tunnel

Your server runs locally on port 3000. LinkedIn's OAuth flow requires a public HTTPS URL, so you need a tunnel. Cloudflare provides free ephemeral tunnels via `cloudflared`.

### Windows

```powershell
winget install Cloudflare.cloudflared
cloudflared tunnel --url http://localhost:3000
```

### macOS

```bash
brew install cloudflared
cloudflared tunnel --url http://localhost:3000
```

### Linux

```bash
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 \
  -o /usr/local/bin/cloudflared
chmod +x /usr/local/bin/cloudflared
cloudflared tunnel --url http://localhost:3000
```

After a few seconds, `cloudflared` prints a line like:

```
Your quick Tunnel has been created! Visit it at (it may take some time to be reachable):
https://abc-def-random.trycloudflare.com
```

Copy that `https://...trycloudflare.com` URL. Now:

1. Paste it into `.env` as `SERVER_URL` and also as the base of `LINKEDIN_REDIRECT_URI`:
   ```env
   SERVER_URL=https://abc-def-random.trycloudflare.com
   LINKEDIN_REDIRECT_URI=https://abc-def-random.trycloudflare.com/auth/callback
   ```
2. Go back to your LinkedIn Developer App (Step 2, item 7) and add both redirect URLs now that you have the tunnel address.

> **Note:** The free ephemeral tunnel URL changes every time you restart `cloudflared`. When that happens you need to update `.env` and the LinkedIn app redirect URLs. If this is inconvenient, use a named Cloudflare tunnel (persistent URL): https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/

---

## Step 5: Start the Server

Keep the `cloudflared` terminal open and start the server in a second terminal:

```bash
npm run dev
```

You should see output similar to:

```
Security checks passed — all required env vars present and valid
Server running on http://localhost:3000
```

Visit `http://localhost:3000` in your browser. You should see the OgeonX LinkedIn Autopilot landing page.

---

## Step 6: Connect Your LinkedIn Account

This creates a browser session that stores your LinkedIn access token on the server.

1. Visit `https://YOUR_TUNNEL_URL/auth/login` (use the tunnel URL, not localhost — LinkedIn redirects back to the tunnel URL).
2. LinkedIn shows an authorization dialog. Click **Allow**.
3. You are redirected back to the server and see `{"ok":true}` — your LinkedIn account is now connected.
4. Visit `https://YOUR_TUNNEL_URL/routine/token` — you will receive a 30-day JWT token. Copy it. You will use this token to authenticate automated calls.

---

## Step 7: Set Up Claude Code Routines (Optional)

If you use Claude Code, you can create scheduled routines that call the server on your behalf.

In Claude Code: open **Routines** and create three new routines.

**Routine 1 — AI News (Monday, Tuesday, Thursday at 10:00)**

```
POST https://YOUR_TUNNEL_URL/routine/post-ai-news
Authorization: Bearer YOUR_JWT_TOKEN
```

**Routine 2 — Thought Leadership (Wednesday at 11:00)**

```
POST https://YOUR_TUNNEL_URL/routine/post-thought-leadership
Authorization: Bearer YOUR_JWT_TOKEN
```

**Routine 3 — Weekly Roundup (Friday at 10:00)**

```
POST https://YOUR_TUNNEL_URL/routine/post-weekly-roundup
Authorization: Bearer YOUR_JWT_TOKEN
```

Replace `YOUR_JWT_TOKEN` with the token you copied in Step 6.

---

## Step 8: Verify Everything Works

```bash
# Health check — should return {"status":"ok"}
curl https://YOUR_TUNNEL_URL/health

# Test a post (replace TOKEN with your JWT)
curl -X POST https://YOUR_TUNNEL_URL/routine/post-ai-news \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

A successful post returns:

```json
{
  "ok": true,
  "postId": "urn:li:share:...",
  "postUrl": "https://www.linkedin.com/feed/update/urn:li:share:..."
}
```

---

## Troubleshooting

### `SESSION_SECRET is required`

You did not copy `.env.example` before editing, or the file is empty. Run `cp .env.example .env` and fill in the values.

### `SESSION_SECRET must be at least 32 characters`

Your `SESSION_SECRET` value is too short. Generate a proper one:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

### `invalid_state` error during LinkedIn OAuth

Your tunnel URL changed since you last set up the redirect URIs. Update `SERVER_URL` and `LINKEDIN_REDIRECT_URI` in `.env`, restart the server, and update the redirect URLs in your LinkedIn Developer App Auth tab.

### `403 Permission denied` when posting

Your LinkedIn Developer App does not yet have the **Share on LinkedIn** product approved. Go to the Products tab of your app and check the status. If it shows "Pending", wait for the email confirmation (usually under an hour).

### `EADDRINUSE: port 3000`

Another process is using port 3000. Kill it:

```bash
npx kill-port 3000
```

Or change `PORT=3001` in `.env` and restart both the server and cloudflared with the new port.

### Tunnel URL keeps changing every restart

Use a named Cloudflare tunnel for a stable permanent URL: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/

### Posts are not appearing on LinkedIn

1. Confirm `{"ok":true}` appeared after Step 6 (you are authenticated).
2. Run `curl https://YOUR_TUNNEL_URL/health` — server must return `{"status":"ok"}`.
3. Try posting manually: `curl -X POST https://YOUR_TUNNEL_URL/routine/post-ai-news -H "Authorization: Bearer TOKEN"` and read the error message in the response body.
4. If the error says "Not authenticated", your JWT has expired. Visit `/routine/token` again to get a fresh one.

---

You are now fully set up. The server will post to LinkedIn automatically on your schedule.

---

## Next steps

Now that the server is running, choose the guide for your AI tool:

| I use... | Go to... |
|----------|----------|
| Claude Code | [Claude Code Setup](Claude-Code-Setup) — create scheduled routines with copy-paste prompts |
| OpenAI Codex CLI | [Codex Setup](Codex-Setup) — configure `~/.codex/config.yaml` for MCP |
| ChatGPT Custom GPTs | [ChatGPT Setup](ChatGPT-Setup) — create a GPT Action with OAuth |
| Google Agentspace | [Agentspace Setup](Agentspace-Setup) — register the OpenAPI connector |
| n8n, Zapier, or HTTP | [API Reference](API-Reference) — use Bearer JWT or X-API-Key with any HTTP client |

For a deep dive into how the server works internally, see [Architecture](Architecture).
