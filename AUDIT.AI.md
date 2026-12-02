# Project Audit

Started: 2026-12-01

Scope: PART 17 server-rendered admin/public pages and directly related route documentation. This is not a completed six-pass or whole-AI.md audit.

## Pass 5: Spec Compliance

- [x] Admin shell: AI.md PART 17 lines 34026–34138 requires grouped navigation, active state, remembered group state, collapse-all behavior, mobile navigation, global search, and a status indicator. The grouped shell behaviors were already present; the status indicator was a static blue “Status” label. It now reflects healthy, maintenance, or exhausted maintenance state with green, yellow, or red styling.
- [x] Admin route validation: the older finding claiming there is no route validator is stale. `src/server/admin_navigation.go` validates registered admin routes at server startup.
- [x] Update page: the older update-page complaint is stale. `/updates` has GET and CSRF-protected POST settings, check, apply, dismiss, and restart handling in `src/server/admin_updates.go`; its form matches the current update settings contract.
- [ ] Required admin pages: AI.md PART 17 lines 34734–34777 requires `/network`, `/privacy`, `/logs/audit`, `/compliance`, `/tracking`, `/web`, `/notifications`, `/admins`, and `/security/auth/oidc` (plus LDAP/SAML provider pages). These page registrations and HTML handlers are absent from `src/server/server.go`; only adjacent related routes exist. Their feature services/routes are also absent, so implementing pages would require implementing additional API/configuration or identity-provider behavior rather than adding a view over existing state.
- [ ] Admin actions/API mirror: AI.md PART 17 lines 34789–34855 requires matching CSRF-protected form actions and API routes for network, privacy, notifications, web settings, tracking, and admin accounts. These route groups and service handlers are absent. Implement only alongside their specified service contracts; do not mount placeholder pages.
- [ ] Audit log page: AI.md PART 17 line 34766 requires searchable audit entries at `/logs/audit`; the existing `/logs` page deliberately refuses direct audit-log viewing (`src/server/admin_logs.go`). There is no page handler or searchable audit-record service for this route.
- [ ] Admin account and provider pages: AI.md PART 17 lines 34771–34773 require administrator management and OIDC/LDAP/SAML provider management. Current server routes have no admin-account inventory/invite management page or identity-provider page/API. Required account/provider persistence and lifecycle behavior is not implemented in the server package.
- [ ] Dashboard resource semantics: AI.md PART 17 lines 34710–34733 requires system CPU and memory. `src/server/admin_dashboard.go` reports process CPU and Go process heap, not host/system CPU and memory. Disk usage is available. Avoid relabeling process metrics as system metrics; a host metrics source is needed.
- [ ] Custom-domain OpenAPI responses: API operation registrations in `src/server/server.go` use operation-specific request values, including `customDomainSSLRequest`; response types use safe JSON-tagged custom-domain DTOs. `src/server/api_docs_test.go` verifies SSL request/response fields. No mismatch with the AI.md custom-domain contract was found in this review.

## Passes 1–4 and 6

Not audited in this scoped page review.
