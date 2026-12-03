# AI.md Alignment Tasks

Implementation order follows the AI.md dependency order: finish the foundation and identity/data boundaries first, then management features and server pages, then deployment and documentation. SPEC.md narrows the release matrix to Linux/FreeBSD on amd64/arm64 and activates PARTS 34-36.

## Critical (P0)

- [ ] Complete required server setup, identity, session, authorization, MFA, CSRF, rate limiting, audit/security logging, and tenant isolation across all routes and persistence methods.
- [ ] Implement the PART 6 operator-token diagnostics suite at root `/debug/*`, including the secrets-backed `server.token` field and generation/loading path required by PART 5/11, constant-time Bearer authentication, sanitized diagnostics, and route-level tests.
- [ ] Complete the Org-owned mail domain, virtual mailbox, alias, forward, and transport lifecycle for Server Admins and Org Owner/Member roles.
- [ ] Implement custom panel domain ownership verification, host routing, certificate issuance/renewal, and failure handling from PART 36.
- [ ] Remove any remaining explicit unimplemented behavior discovered during implementation and complete its required feature rather than masking it.

## High (P1) — Required AI.md baseline and activated features

- [ ] Complete the API inventory, authentication/scope rules, request validation, pagination, OpenAPI, GraphQL, and route integration coverage.
- [ ] Complete PART 13 health conformance beyond the implemented GeoIP and cached-probe fixes: derive `cluster.enabled/status/primary/nodes/role` from live cluster state instead of always returning `enabled:false`, add the required public-safe aggregate visitor/connection statistics, and cover the full JSON/HTML/text field-order and status/overlay invariants.
- [ ] Complete PART 10 database conformance: migrate remaining direct `ServerDB`/`UsersDB` consumers to the store API so raw handles are private; ensure all database calls have the required context timeouts; make schema migration failures enter degraded service rather than exiting; complete libSQL/Turso and SQL Server schema/query dialect behavior; and add the required concurrency/integration coverage. SQLite's separate WAL handles, transactional `Write`/`Read` API, busy retries, slow-wait logging/metrics, shutdown checkpoint, application-secret and public-IP manager migrations, driver registrations, remote pool settings, and SQL Server placeholder adaptation are implemented but not yet validated.
- [ ] Complete all server-rendered setup, Server Admin, mail-user, Organization, security, service, domain, queue, statistics, log, and custom-domain pages and forms.
- [ ] Complete regular-user notifications: implement all required event sources (including shared-login recovery-key use), and add navigation, delivery, and real-time behavior.
- [ ] Complete shared 2FA login and recovery: short-lived single-use partial sessions, web and API verification/recovery routes, user TOTP enrollment and acknowledgment, recovery-key management, passkeys, and user-owned session APIs/pages.
- [ ] Complete AI.md security settings and shared authentication policy: finish remaining OIDC, LDAP, and SAML provider controls, including the remaining tag/table controls, and wire session timeout and MFA policy to all admin and user authentication lifecycles. Signed SP-initiated and IdP-initiated SAML logout, matching session termination, API-token logout, and SAML login/logout audit events are implemented. SAML NameID and SessionIndex persist through browser, API, and MFA session creation. Generated SAML certificates rotate automatically before expiry. OIDC/SAML browser login and API browser bridges, LDAP browser/API login, mapped identity resolution, auto-provisioning with first-login username confirmation, provider subject uniqueness, secret separation, group-mapping presets and preview, password complexity, expiry, history, forced-change, and the `/security/settings` and `/security/auth` password-policy surfaces are implemented.
- [ ] Finish PART 18 email delivery: wire remaining event dispatchers and account flows (including email-change verification and invite/activation delivery), add regular-user email preference overrides and translations, add remaining runtime variables, and verify SMTP UI behavior when delivery is unavailable. Open registration, one-time email verification, post-verification welcome delivery, and username reminders are implemented for enabled multi-user mode. Admin event-specific WebUI/email preference storage, admin password reset, and account alerts for login, password, token, and TOTP changes are implemented.
- [ ] Complete remaining TLS/ACME, metrics, updates, privilege boundaries, backup/restore, Tor/I2P behavior, and all required scheduler tasks.
- [ ] Finish PART 5 maintenance recovery: reconnect and initialize unavailable databases, detect database writes and file read/write failures, remediate disk pressure under configured retention, expose full diagnostics and error-specific guidance, honor retry/max-attempt/cleanup/notification settings, report exhausted self-healing in health/audit state with one operator notification, reset attempts on restart, and notify on recovery.
- [ ] Complete the required client CLI/TUI, shell completions, configuration, server API operations, and cluster discovery/failover.
- [ ] Complete the required project layout and governance files, including test scripts, rule files, project memory, service assets, and source archives. Add `LICENSE.md` attribution for direct dependencies absent from its current table: `github.com/beevik/etree` v1.8.1, `github.com/chromedp/cdproto` v0.0.0-20250403032234-65de8f5d025b, `github.com/chromedp/chromedp` v0.13.7, `github.com/coreos/go-oidc/v3` v3.21.0, `github.com/go-ldap/ldap/v3` v3.4.15, `github.com/russellhaering/goxmldsig` v1.6.1, `github.com/supatype/saml` v0.7.0, and `github.com/tdewolff/parse/v2` v2.8.16. Upstream LICENSE checks confirm BSD-2-Clause for `supatype/saml` and MIT for `tdewolff/parse`; verify the other exact notices before editing the license inventory.
- [ ] Complete production/dev/test/AIO Docker behavior and align all GitHub, GitLab, Gitea, Forgejo, and Jenkins pipelines with identical gates and the SPEC platform matrix.
- [ ] Raise unit coverage to at least 60%; add the required Docker/Incus/browser suites and achieve full route coverage; fix all build, lint, vulnerability, workflow, and documentation build failures.

## Medium (P2) — Structure and generated project configuration

- [ ] Remove prohibited scaffolding, stale files, inaccurate claims, and unsupported behavior after each feature is fully implemented.
- [ ] Bring IDEA.md, README.md, docs, API schemas, configuration reference, and operations guidance into sync with shipped behavior.
- [ ] Keep this checklist limited to open project implementation work; record only verified AI.md-internal contradictions in TODO.SERVER.md.

## Low (P3) — Completion

- [ ] Re-read the relevant AI.md sections and SPEC.md overrides, complete the final compliance checklist, pass the required test/lint/build/workflow/documentation gates, and remove PLAN.AI.md when the work it describes is complete.
