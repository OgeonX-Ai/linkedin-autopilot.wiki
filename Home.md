# OgeonX LinkedIn Autopilot — Wiki

Enterprise LinkedIn automation server connecting Claude, OpenAI Codex, and Google Agentspace to LinkedIn via MCP.

**Repository:** [github.com/OgeonX-Ai/linkedin-autopilot](https://github.com/OgeonX-Ai/linkedin-autopilot)

---

## Getting Started

| Page | Description |
|------|-------------|
| [Installation Guide](Installation) | Server setup, environment variables, tunnel configuration |
| [Product Overview](Product) | Feature overview, use cases, positioning |
| [Architecture](Architecture) | System diagram, OAuth flow, session lifecycle |

## Platform Setup Guides

| Platform | Protocol | Auth | Guide |
|----------|----------|------|-------|
| **Claude Code** | HTTP `/routine/*` | Bearer JWT | [Claude Code Setup](Claude-Code-Setup) |
| **OpenAI Codex** | MCP Streamable HTTP | OAuth 2.0 / JWT | [Codex Setup](Codex-Setup) |
| **Google Agentspace** | OpenAPI + REST | API Key | [Agentspace Setup](Agentspace-Setup) |
| **ChatGPT Custom GPTs** | MCP Streamable HTTP | OAuth 2.0 | [ChatGPT Setup](ChatGPT-Setup) |

## Reference

| Page | Description |
|------|-------------|
| [API Reference](API-Reference) | Full endpoint documentation with request/response examples |
| [LinkedIn Strategy](LinkedIn-Strategy) | Algorithm 2026, customer acquisition, job search playbook |
| [Contributing](Contributing) | How to add tools, code style, PR checklist |

## Security & Compliance (ISO 27001)

| Page | Description |
|------|-------------|
| [Security](Security) | Security model, token handling, vulnerability reporting |
| [ISO 27001 Index](ISO-27001-Index) | Full ISMS document index |
| [ISMS Overview](ISMS-Overview) | Scope, objectives, roles, policy statement |
| [Risk Assessment](Risk-Assessment) | 12-risk register with likelihood × impact scores |
| [Security Controls](Security-Controls) | ISO 27002:2022 Annex A controls mapping |
| [Access Control](Access-Control) | Auth methods, token lifecycle, privilege levels |
| [Incident Response](Incident-Response) | P1–P4 procedures, GDPR breach notification |
| [Data Classification](Data-Classification) | Data inventory, GDPR rights, cross-border transfers |
