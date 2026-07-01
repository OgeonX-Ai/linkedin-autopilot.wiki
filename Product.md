# OgeonX LinkedIn Autopilot — Product Overview

LinkedIn automation built for AI-first professionals. Connect once, post forever.

---

## Who is this for?

OgeonX LinkedIn Autopilot is built for people who need a professional LinkedIn presence but do not have time to maintain it manually.

| Audience | How they use it |
|----------|----------------|
| **Freelancers and consultants** | Maintain visibility between client projects without spending 2+ hours per week on LinkedIn content. The Monday / Wednesday / Friday post cadence keeps you top-of-mind for inbound leads. |
| **Job seekers (developers)** | Use `getRecentCommits` to post about what you're building every week. Recruiters who check your profile see 8 weeks of consistent shipping — not silence. |
| **Marketing agencies** | Manage up to 10 client LinkedIn profiles from one dashboard (Team plan). AI generates tailored content for each account. |
| **Technical founders** | Turn your building-in-public activity into a consistent content stream without hiring a content writer or community manager. |
| **Enterprise employer branding teams** | Company page automation via `updateCompanyPage` and `postCompanyUpdate` tools. Custom AI prompts match your brand voice. |

---

## The Problem

LinkedIn now requires 3–5 posts per week for meaningful organic reach. A single quality post — researching a topic, drafting it, editing the tone, adding hashtags — takes 30 to 60 minutes. At three posts a week, that is roughly 2.5 hours of your time every week, just on LinkedIn.

Most professionals either skip posting entirely (invisible on the platform) or post inconsistently (no algorithm momentum). Both outcomes mean lost opportunities: less visibility, fewer inbound leads, a smaller professional network.

---

## The Solution

OgeonX LinkedIn Autopilot is an MCP (Model Context Protocol) server that connects your AI assistant — Claude, ChatGPT, Google Gemini — directly to your LinkedIn account via the official LinkedIn API. Set it up once, and it posts automatically every week based on real news sources and your professional context. You do not need to write anything.

The server runs locally or on managed hosting. You own your credentials. No third-party platform stores your LinkedIn session.

---

## What It Does

Eight tools cover the full range of professional LinkedIn activity.

| Tool | What it does for you |
|---|---|
| **Post AI News** | Fetches trending AI stories from TechCrunch, MIT Tech Review, and O'Reilly, then posts a curated summary. Stay visible as an AI-aware professional without reading the news yourself. |
| **Post Thought Leadership** | Generates and posts a Wednesday opinion piece on AI, tech, or your industry. Positions you as someone with a point of view — the highest-engagement post format on LinkedIn. |
| **Post Weekly Roundup** | Posts a Friday digest of the week's most important developments. This format gets saved and reshared — consistently produces the highest reach of any weekly post type. |
| **Post Article** | Publishes a long-form post (up to 3000 characters) with optional URL preview. Long-form content is indexed by Google and lives permanently on your profile, building findability beyond LinkedIn. |
| **Search Jobs** | Searches Remotive.io (remote roles) and Indeed Finland for open roles matching your keywords and location. Returns structured results — useful for signaling availability or helping your network find opportunities. |
| **Get Recent Commits** | Reads your local git history and drafts a post about what you have been building. Shows technical momentum without revealing company secrets. |
| **Get Profile** | Retrieves your LinkedIn name, headline, email, and ID. AI assistants like ChatGPT use this to personalize posts to match your actual background and seniority. |
| **Post Update** | Full manual control. Tell your AI assistant exactly what to post and it posts it immediately. No friction, no copy-paste, no tab-switching. |

---

## Pricing

### Self-Hosted — Free

- Full source code on GitHub (MIT license)
- Unlimited posts, no rate limiting
- 1 LinkedIn account
- Runs on your own computer or server
- You handle updates and uptime
- Best for: developers who want complete control and do not mind managing infrastructure

### Managed Hosting — €49 / month

- We host and operate the server for you — always online, no laptop required
- Stable permanent URL (no tunnel restarts, no redirect URI updates)
- 1 LinkedIn account
- Email support with 48-hour response time
- Best for: professionals who want the automation without any DevOps work

### Team / Agency — €149 / month

- Up to 10 LinkedIn accounts under one dashboard
- Admin view showing all connected accounts and post history
- Priority support with 24-hour response time
- White-label option available (your brand, your domain)
- Best for: marketing agencies managing multiple client LinkedIn profiles, or teams where each member wants their own automated posting

### Enterprise — Custom pricing

- Unlimited LinkedIn accounts
- Custom AI prompts and content strategy tailored to your brand voice
- LinkedIn Partner API access (for native article publishing, when approved)
- SLA guarantee with dedicated support contact
- Custom integrations: Slack, CRM, internal content approval workflows
- Best for: companies with a dedicated social media or employer branding function

---

## ROI Calculator

| Factor | Value |
|---|---|
| Average time to write one LinkedIn post | 30 minutes |
| Posts per week (Mon / Wed / Fri schedule) | 3 |
| Time spent per week without autopilot | 90 minutes |
| Time spent per month without autopilot | ~6 hours |
| If your hourly rate is €100 | €600 / month in writing time |
| Cost of Managed Hosting plan | €49 / month |
| **Net saving** | **€551 / month** |

Even at an hourly rate of €20, the managed plan pays for itself in under three hours of reclaimed time.

---

## Compared to Alternatives

| | Manual posting | Buffer / Hootsuite | ChatGPT manual copy-paste | OgeonX Autopilot |
|---|---|---|---|---|
| Time per week | 90–150 min | 60–90 min (still need to write) | 45–60 min | ~0 min |
| AI-generated content | No | No | Yes (manual) | Yes (automated) |
| Posts via official LinkedIn API | Yes | Yes | No (browser UI) | Yes |
| Native MCP tool integration | No | No | No | Yes |
| Supports Claude, ChatGPT, Gemini | No | No | ChatGPT only | All three |
| Cost | Free | €15–€99/mo | ~€20/mo | Free or €49/mo |
| Requires DevOps | No | No | No | Self-hosted: yes / Managed: no |

---

## Frequently Asked Questions

**Do I need a paid LinkedIn subscription?**
No. The automation works with any free LinkedIn account. Premium features like InMail are not used.

**Is this against LinkedIn's Terms of Service?**
No. OgeonX Autopilot uses the official LinkedIn Marketing Developer Platform API with OAuth 2.0. All posts are made through your authorized account using credentials you control. This is the same API used by Buffer, Hootsuite, and other major scheduling tools.

**What if the AI posts something wrong?**
Any post can be deleted from LinkedIn at any time. The automated routines source content from established tech publications (TechCrunch AI section, MIT Technology Review, O'Reilly Radar) — not random internet content. You can also review posts before publishing by running the tools interactively through your AI assistant rather than on a schedule.

**Can I customize the post format and tone?**
Yes. The post-generation logic lives in `src/tools/` — one file per tool. Edit the prompts, hashtags, and formatting in those files to match your voice, language, and content preferences. No rebuild step is required with `npm run dev` (hot reload).

**Does it support languages other than English?**
The default templates are in English. To change the language, edit the relevant handler files in `src/tools/`. The LinkedIn API itself is language-agnostic — you can post in Finnish, German, or any other language by adjusting the text in those files.

**How long does setup take?**
About 30 minutes for a first-time setup, including creating the LinkedIn Developer App and configuring the tunnel. See the [Installation Guide](Installation) for step-by-step instructions.

**What happens if my computer restarts?**
The server stops when your computer shuts down. Your LinkedIn session is persisted to disk and will be loaded when you restart the server. The Claude Code routines will fail while the server is offline and succeed again once you restart it. For always-on operation, use the Managed Hosting plan.

**Can it post on behalf of a company page, not just a personal profile?**
Yes. Set `LINKEDIN_ORG_ID` in your `.env` file to your organization's LinkedIn numeric ID. Posts will then be attributed to the company page instead of your personal account.

---

## Roadmap

These features are planned and in various stages of development. They are not yet available.

| Feature | Status | Details |
|---------|--------|---------|
| **LinkedIn Partner API integration** | Planned | Enables native article publishing (full long-form articles, not posts), analytics read access, and higher rate limits. Requires LinkedIn Partner Program approval. |
| **Comment auto-reply** | Planned | Automatically detect comments on your posts and draft reply suggestions for your approval. Reduces the time cost of managing post engagement. |
| **Carousel post support** | Planned | LinkedIn carousel posts (document posts with multiple slides) significantly outperform text posts for reach. Will add a `postCarousel` tool that generates a multi-slide PDF. |
| **Webhook / n8n native node** | Planned | A dedicated n8n node for OgeonX that replaces the generic HTTP node for easier visual workflow setup. |
| **Multi-language templates** | Planned | Out-of-the-box Finnish, German, and French post templates — no manual prompt editing required. |
| **Post performance analytics** | Planned | Fetch impression, reaction, and comment counts for recent posts via LinkedIn API and surface them in a weekly summary. |

To follow development or request features: [GitHub Issues](https://github.com/OgeonX-Ai/linkedin-autopilot/issues)

---

## Get Started

- **Source code and self-hosted setup:** https://github.com/OgeonX-Ai/linkedin-autopilot
- **Step-by-step installation:** [Installation Guide](Installation)
- **Full API reference:** [API Reference](API-Reference)
- **Feature requests and questions:** [GitHub Issues](https://github.com/OgeonX-Ai/linkedin-autopilot/issues)
- **Managed hosting and enterprise inquiries:** kim.harjamaki@prosimo.fi
