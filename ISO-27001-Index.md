# ISO 27001 ISMS Documentation Index

**System:** OgeonX LinkedIn Autopilot
**Standard:** ISO/IEC 27001:2022 / ISO/IEC 27002:2022
**Maintained by:** Kim Harjamäki (kim.harjamaki@prosimo.fi)
**Last updated:** 2026-07-02

---

## Documents

| Document | Wiki Page | Description |
|---|---|---|
| **ISMS Overview** | [ISMS-Overview](ISMS-Overview) | ISMS scope, objectives (CIA), applicability of ISO 27001:2022 clauses 4–10, roles and responsibilities, information security policy, and annual review schedule |
| **Risk Assessment** | [Risk-Assessment](Risk-Assessment) | ISO 27001 Annex A-aligned risk register covering 12 identified risks (OAuth token theft, secret exposure, shell injection, session fixation, admin endpoint exposure, and more) with likelihood/impact scoring, current controls, residual risk, and treatment decisions |
| **Security Controls** | [Security-Controls](Security-Controls) | Mapping of all implemented security controls to ISO/IEC 27002:2022 Annex A control numbers (A.5–A.8), with implementation details, source file references, and identified gaps |
| **Access Control Policy** | [Access-Control](Access-Control) | Authentication model (JWT Bearer, API key, signed session cookie), privilege levels (anonymous/authenticated/admin), token lifecycle and revocation procedures, LinkedIn API scope rationale, and API key management guide |
| **Incident Response** | [Incident-Response](Incident-Response) | P1–P4 incident classification with examples, step-by-step P1 response procedure (contain, eradicate, recover, post-mortem), GDPR breach notification guidance, LinkedIn Trust & Safety reporting, and incident log template |
| **Data Classification** | [Data-Classification](Data-Classification) | Data inventory for all 10 data elements (tokens, secrets, PII, post content), GDPR applicability and data subject rights, retention schedule, and cross-border transfer disclosures |

---

## Quick Reference: Key Security Properties

| Property | Implementation | Source File |
|---|---|---|
| Secrets never leave server | LinkedIn tokens stored in `sessionStore`; never in MCP responses | `src/auth/session.ts`, `src/mcp/server.ts` |
| Authentication | HMAC-SHA256 signed cookies, HS256 JWT, API key — all using `timingSafeEqual` | `src/auth/cookie.ts`, `src/auth/jwt.ts`, `src/middleware/require-auth.ts` |
| Startup validation | `config.ts` enforces presence and minimum length of all secrets; server exits on failure | `src/config.ts` |
| CSRF protection | `crypto.randomBytes(16)` OAuth state; single-use pending request maps | `src/auth/linkedin.ts`, `src/routes/oauth.ts` |
| Shell injection prevention | `spawnSync` with `shell: false`; validated `repoPath` | `src/tools/get-recent-commits.ts` |
| Error sanitization | `LINKEDIN_CLIENT_SECRET` redacted from all error outputs | `src/middleware/sanitize-errors.ts` |
| PKCE | Not currently enabled — LinkedIn does not enable it by default for this app tier | `src/auth/linkedin.ts` (documented comment) |
| Data at rest encryption | Not implemented — planned for `.sessions.json` | RISK-001 treatment actions |
| Rate limiting | Not implemented — identified in RISK-009 and RISK-012 as treatment actions | `src/routes/routine.ts` |

---

## Document Status

| Document | Status | Last Reviewed | Next Review |
|---|---|---|---|
| ISMS-Overview | Current | 2026-07-02 | 2027-07-02 |
| Risk-Assessment | Current | 2026-07-02 | 2027-07-02 |
| Security-Controls | Current | 2026-07-02 | 2027-07-02 |
| Access-Control | Current | 2026-07-02 | 2027-07-02 |
| Incident-Response | Current | 2026-07-02 | 2027-07-02 |
| Data-Classification | Current | 2026-07-02 | 2027-07-02 |
