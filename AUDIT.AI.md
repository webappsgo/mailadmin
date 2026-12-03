# Project Audit

Started: 2026-12-01

Scope: PART 17 server-rendered admin/public pages and directly related route documentation. This is not a completed six-pass or whole-AI.md audit.

## Pass 5: Spec Compliance

- [x] Admin shell: AI.md PART 17 lines 34026–34138 requires grouped navigation, active state, remembered group state, collapse-all behavior, mobile navigation, global search, and a status indicator. The grouped shell behaviors were already present; the status indicator was a static blue “Status” label. It now reflects healthy, maintenance, or exhausted maintenance state with green, yellow, or red styling.
- [x] Admin route validation: the older finding claiming there is no route validator is stale. `src/server/admin_navigation.go` validates registered admin routes at server startup.
- [x] Update page: the older update-page complaint is stale. `/updates` has GET and CSRF-protected POST settings, check, apply, dismiss, and restart handling in `src/server/admin_updates.go`; its form matches the current update settings contract.
- [x] Required admin pages: the earlier finding was stale. Current `src/server/server.go` registers the network, privacy, audit log, compliance, tracking, web, notifications, and provider pages; `registerServerAdminRoutes` in `src/server/admin_admins.go` registers the administrator page and invitation routes.
- [x] Admin actions/API mirror: the earlier missing-route finding was stale. Current route registration includes the corresponding page actions and Bearer API operations; route/action coverage remains subject to the project route tests.
- [x] Audit log page: the earlier finding was stale. `src/server/server.go` registers `/logs/audit` to `handleAdminAuditLogs`, and `src/server/admin_audit_page.go` implements the searchable page and exports.
- [x] Admin account and provider pages: the earlier finding was stale. `src/server/admin_admins.go` registers the administrator page/actions, and `src/server/admin_external_providers.go` plus `src/server/server.go` register OIDC, LDAP, and SAML provider pages and APIs.
- [x] Dashboard resource semantics: the earlier finding was stale because the dashboard now consumes `metrics.ReadSystemSnapshot` for host CPU, memory, and disk. This pass also makes unavailable readings visible instead of silently rendering zero values when the snapshot reports an error.
- [x] Custom-domain OpenAPI responses: no mismatch was found; `src/server/api_docs_test.go` covers the SSL request/response fields.
- [ ] Maintenance database recovery: AI.md PART 5 lines 7963–8035 requires database reconnection/retry as part of self-healing. `src/server/maintenance_state.go` only probes the already-open `ServerDB` and `UsersDB` handles; it has no reconnect or schema-initialization path after startup failure. The unfinished behavior is already tracked in `TODO.AI.md`.

## Passes 1–4 and 6

Not audited in this scoped page review.
