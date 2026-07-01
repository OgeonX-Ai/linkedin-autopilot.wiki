# OgeonX LinkedIn Autopilot — Wiki

Enterprise LinkedIn automation server connecting Claude, OpenAI Codex, and Google Agentspace to LinkedIn via MCP.

**Repository:** [github.com/OgeonX-Ai/linkedin-autopilot](https://github.com/OgeonX-Ai/linkedin-autopilot)

---

## Quick Links

> **Just getting started?** Go to [Installation](Installation) — you'll be running in 30 minutes.
>
> **Already installed and want to connect your AI tool?** Jump to your platform:
> [Claude Code](Claude-Code-Setup) · [ChatGPT](ChatGPT-Setup) · [Codex](Codex-Setup) · [Agentspace](Agentspace-Setup)
>
> **Need an endpoint?** See the [API Reference](API-Reference).
>
> **Security question?** See [Security](Security) or the [ISO 27001 Index](ISO-27001-Index).

---

## I want to use this

Start here if you are a developer or professional who wants LinkedIn automation running on your machine or a server.

| Step | Page | What you'll do |
|------|------|----------------|
| 1 | [Installation Guide](Installation) | Clone, configure environment, start the server and tunnel, connect LinkedIn |
| 2 | [Product Overview](Product) | Understand what all 8 tools do and which pricing tier fits you |
| 3 | Connect your AI tool | Choose from the platform guides below |

### Platform Setup Guides

| Platform | Protocol | Auth | Guide |
|----------|----------|------|-------|
| **Claude Code** | HTTP `/routine/*` | Bearer JWT | [Claude Code Setup](Claude-Code-Setup) |
| **OpenAI Codex** | MCP Streamable HTTP | OAuth 2.0 / JWT | [Codex Setup](Codex-Setup) |
| **Google Agentspace** | OpenAPI + REST | API Key | [Agentspace Setup](Agentspace-Setup) |
| **ChatGPT Custom GPTs** | MCP Streamable HTTP | OAuth 2.0 | [ChatGPT Setup](ChatGPT-Setup) |

---

## I want to understand this

Start here if you want to audit the system, contribute code, or evaluate it for enterprise use.

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System diagram, OAuth flow, session lifecycle, data flow traces |
| [API Reference](API-Reference) | Full endpoint documentation with request/response examples and error reference |
| [LinkedIn Strategy](LinkedIn-Strategy) | Algorithm 2026, customer acquisition, job search playbook |
| [Contributing](Contributing) | How to add tools, code style, PR checklist, testing conventions |

---

## Security & Compliance (ISO 27001)

| Page | Description |
|------|-------------|
| [Security](Security) | Security model, token handling, self-hosting checklist, vulnerability reporting |
| [ISO 27001 Index](ISO-27001-Index) | Full ISMS document index with status and review dates |
| [ISMS Overview](ISMS-Overview) | Scope, objectives, roles, policy statement |
| [Risk Assessment](Risk-Assessment) | 12-risk register with likelihood × impact scores and treatment decisions |
| [Security Controls](Security-Controls) | ISO 27002:2022 Annex A controls mapping with implementation source file references |
| [Access Control](Access-Control) | Auth methods, token lifecycle, privilege levels, revocation procedures |
| [Incident Response](Incident-Response) | P1–P4 procedures, step-by-step P1 containment, GDPR breach notification |
| [Data Classification](Data-Classification) | Data inventory for all 10 data elements, GDPR rights, cross-border transfer disclosures |
