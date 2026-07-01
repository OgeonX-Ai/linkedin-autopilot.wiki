# OgeonX LinkedIn Autopilot — Wiki

Enterprise LinkedIn automation server connecting Claude, OpenAI Codex, and Google Agentspace to LinkedIn via MCP.

**Repository:** [github.com/OgeonX-Ai/linkedin-autopilot](https://github.com/OgeonX-Ai/linkedin-autopilot)

---

## Setup & Usage

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System diagram, OAuth flow, session lifecycle |
| [ChatGPT Setup](ChatGPT-Setup) | Connect ChatGPT Custom GPTs step-by-step |
| [LinkedIn Strategy](LinkedIn-Strategy) | Algorithm 2026, customer acquisition, job search playbook |
| [Contributing](Contributing) | How to add tools, code style, PR checklist |

## AI Platform Compatibility

| Platform | Protocol | Auth | Guide |
|----------|----------|------|-------|
| **Claude Code** | HTTP `/routine/*` | Bearer JWT | [Architecture](Architecture) |
| **OpenAI Codex** | MCP Streamable HTTP | OAuth 2.0 | [Architecture](Architecture) |
| **Google Agentspace** | MCP + OpenAPI | API Key | [Architecture](Architecture) |
| **ChatGPT Custom GPTs** | MCP Streamable HTTP | OAuth 2.0 | [ChatGPT Setup](ChatGPT-Setup) |
| **n8n / Zapier / Make** | REST `/routine/*` | API Key | [Architecture](Architecture) |

## Security & Compliance (ISO 27001)

| Page | Description |
|------|-------------|
| [Security](Security) | Security model, token handling, vulnerability reporting |
| [ISO 27001 Overview](ISO-27001-Overview) | Full ISMS document index |
| [ISMS Overview](ISMS-Overview) | Scope, objectives, roles, policy statement |
| [Risk Assessment](Risk-Assessment) | 12-risk register with likelihood × impact scores |
| [Security Controls](Security-Controls) | ISO 27002:2022 Annex A controls mapping |
| [Access Control](Access-Control) | Auth methods, token lifecycle, privilege levels |
| [Incident Response](Incident-Response) | P1–P4 procedures, GDPR breach notification |
| [Data Classification](Data-Classification) | Data inventory, GDPR rights, cross-border transfers |
