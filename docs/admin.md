# Browser administration

## Audit log

`/server/{admin_path}/logs/audit` provides an authenticated, server-rendered view
of append-only audit events. Filters include category, severity, result, date
range, actor, IP, and text search. JSON and CSV downloads are ordinary GET
links and use the same filtered event set; the full-log export omits the page
filters. Display and export use the logger's existing secret redaction.

## Compliance standards

`/server/{admin_path}/compliance` shows the configured compliance standards.
The no-JavaScript form at `/compliance/standards` changes one supported
standard at a time, persists it atomically in `yaml.d/privacy.yml`, and emits
the corresponding audit event only when the value changes.

## Analytics tracking

`/server/{admin_path}/tracking` configures the selected analytics provider,
site identifier, and provider URL where applicable. Provider IDs and URL rules
are validated before writing `yaml.d/tracking.yml`. The test action checks an
HTTPS endpoint without following redirects and refuses private or local
addresses.

The application uses server-rendered HTML and progressive enhancement. Public pages include `/`, `/server/about`, `/server/help`, `/server/privacy`, `/server/terms`, and `/server/healthz`. The PWA manifest and service worker are served at `/manifest.json` and `/sw.js`; static assets use `/static/`, and locale catalogs use `/locales/{lang}.json`. Public pages eligible for offline use are cached by the service worker only when the response carries `X-Offline-Cache: public`. If no cached public page is available, the worker synthesizes an offline page using translated strings from the visited page; there is no static `/offline.html` route. The configurable `/server/{admin_path}` prefix hosts the Server Admin panel.

## Privacy and web settings

`/server/{admin_path}/privacy` updates the consent banner, cookie categories,
sharing conditions, retention text, third-party disclosures, the CCPA sale
notice, and the optional privacy-page extension. Essential cookies remain
enabled. The matching Bearer API is
`GET/PATCH /api/{api_version}/server/{admin_path}/privacy`; changes are
validated and written to `yaml.d/privacy.yml` without a restart.

`/server/{admin_path}/web` links to the CORS, `robots.txt`, `security.txt`,
and well-known settings pages. The robots and security pages show generated
previews. `/.well-known/security.txt` and `/.well-known/llms.txt` can be
replaced by operator files under `{data_dir}/web/.well-known/`; the namespace
does not expose arbitrary files. The generated AI discovery file is also
served at `/llms.txt`.

The web settings API is under
`/api/{api_version}/server/{admin_path}/web`. CORS applies to all routes and
combines explicit origins, `DOMAIN`, and hostnames observed from trusted
proxies. Wildcard responses do not allow credentials. The optional `/healthz`
alias directly serves the server health response when enabled.

When `server.users.enabled` is true and `server.users.registration.mode` is `open`, `/server/auth/register` provides a server-rendered regular-user registration form. It checks configured email-domain restrictions and applies the registration rate limit. If email verification is required and SMTP delivery succeeds, the new account stays disabled until the one-time link at `/server/auth/verify/{token}` is used; the welcome email is sent after verification. If email delivery is unavailable, the account is activated without verification as specified by the registration configuration, and the welcome email is attempted only when SMTP is enabled.

The authenticated mailbox home at `/users` links to the account security overview at `/users/security`. The overview links to the account-password, authenticator, recovery-key, passkey, and active-session pages. `/users/security/password` changes the user's sign-in password after current-password verification and enforces the shared policy and history. Its bearer API mirror is `POST /api/{api_version}/users/security/password`. `/users/security/sessions` lists only the current user's unexpired sessions and supports CSRF-protected revocation. The bearer API provides `GET /api/{api_version}/users/security/sessions` and `DELETE /api/{api_version}/users/security/sessions/{session_id}` with user ownership and write-scope checks. `/users/security/passkeys` supports password reauthentication before registration, device-bound WebAuthn registration, naming, and revocation. The first passkey stays pending until the user saves and acknowledges its one-time recovery keys; a pending setup expires after 15 minutes. The versioned bearer API exposes list, registration, rename, and revocation under `/api/{api_version}/users/security/passkeys`, scoped to the authenticated user. Organization owners and admins can review paginated member sessions at `/orgs/{slug}/security/sessions` and revoke individual sessions with CSRF-protected forms; the API uses short opaque session IDs, and org admins cannot end an owner's session. User TOTP and recovery keys remain pending until the one-time keys are explicitly acknowledged; the server-rendered and API flows enforce this step.

## User data and consent

When regular-user accounts are enabled, `/users/data/export` lets a signed-in
user request an export or schedule account deletion. Both actions verify the
current password and require a fresh second factor when MFA is enrolled. Export
requests are asynchronous; their status page is `/users/data/requests/{id}` and
ready files are downloaded from `/users/data/export/{id}`. Files are encrypted
at rest, mode `0600`, and removed seven days after readiness. Exported data
excludes password hashes, tokens, other subjects' data, internal security and
abuse reports, and audit-log contents.

Deletion requests require an explicit confirmation and are held for 24 hours.
An account that owns an organization must transfer ownership first. The user
can cancel a queued request after fresh identity verification. A one-time
status capability is shown when the request is created; save it to check the
terminal result at `/users/data/requests/{id}/status` after the account is
removed. The capability is consumed once and never appears in the URL.

`/users/consents` shows append-only consent history and lets the user update
the optional preferences and analytics choices. Essential cookies remain
required. Consent rows record the policy version and whether they came from an
account update or an explicit import of the current browser consent.

## Server Admin pages

Server Admin page routes and the mail, mailbox, organization, and custom-domain
page inventories are defined in `IDEA.md` under `### Page routes` and
`### API routes`. The Server Admin page registry in `AI.md` supplies the shared
panel routes; the product inventory supplies mailadmin-specific pages. All page mutations use CSRF-protected HTML
forms and redirect after a successful change. Their Bearer-token API mirrors
are separate routes and accept JSON.

| Page | Purpose |
|---|---|
| `/server/{admin_path}/domains` | Review organizations' custom panel domains and ownership state. |
| `/server/{admin_path}/domains/audit` | Review domain verification and lifecycle events. |
| `/server/{admin_path}/domains/{domain}` | Inspect a custom domain, verification state, and certificate status. |
| `/server/{admin_path}/mail/domains` | Manage organization mail domains. |
| `/server/{admin_path}/mail/domains/{id}/dkim` | Generate and review DKIM keys and DNS records. |
| `/server/{admin_path}/mail/domains/aliases` | Manage mail-domain aliases. |
| `/server/{admin_path}/mail/transports` | Manage outbound transport routes. |
| `/server/{admin_path}/mail/queue` | Inspect and operate on queued mail without exposing message bodies. |
| `/server/{admin_path}/mail/logs` | Review delivery and service logs. |
| `/server/{admin_path}/mail/stats` | Review delivery and rejection statistics. |
| `/server/{admin_path}/mail/services` | Inspect mail services and their current state. |
| `/server/{admin_path}/users` | Review regular-user account records. |
| `/server/{admin_path}/orgs` | Review organization records. |

The shared administration routes cover settings, branding, network and web
configuration, privacy, security, email, notifications, compliance, backup,
updates, scheduler, moderation, invitations, logs, metrics, and cluster
operations. Use the route and action tables in AI.md for exact paths, form
fields, and paired APIs. Account-level admin profile, preferences, and
notifications pages are self-scoped; the panel does not expose administrator
account listings or individual account details.

Regular-user and organization pages are documented in the IDEA.md page-route
inventory and the feature sections below. User actions are limited to the
authenticated user's account; organization actions are checked against the
member's role and organization ID on every request.

The Server Admin log viewer is `/server/{admin_path}/logs`. It filters the current access, error, audit, security, server, or debug log by text, displays at most 500 recent matching entries, provides previous/next navigation, and downloads the current filtered page as JSON or CSV. Sensitive assignments are masked before display. Non-audit logs can be cleared after CSRF validation and typed confirmation; audit logs are append-only and cannot be cleared. The read-only API endpoint is `/api/{api_version}/server/{admin_path}/logs` and accepts `log`, `limit`, `offset`, and `search` query parameters.

HTTP access logs record response status and byte count. One-time tokens and credential-like query parameters are redacted from request paths and referrers before the log entry is written.

The Server Admin mail queue page is `/server/{admin_path}/mail/queue`. It shows Postfix queue metadata without message contents and supports flush, hold, release, retry, and delete actions. Each form action requires CSRF validation and an explicit `yes` confirmation; actions are recorded in the audit log.

The Server Admin information page is `/server/{admin_path}/info`. It reports the build version, commit and date, Go runtime, OS/architecture, database driver availability, configured FQDN, and admin path without exposing secrets.

The internal metrics settings page is `/server/{admin_path}/metrics`. It controls metrics availability, root aliases, system/runtime collection, and the firewalled unauthenticated exception. The page displays the Prometheus scrape URL and masks the separate Prometheus and Grafana bearer tokens as `xxxxx`; submitting either token blank generates a replacement. Loki status is available at `/server/metrics/loki` and exposes delivery state only. Metrics endpoints require their matching per-service bearer token by default and must remain firewalled from public access.

Rate-limit controls are available at `/server/{admin_path}/security/ratelimit`. The page updates the configured read, write, health, strict-action, authentication-failure, login, password-reset, registration, and global-burst thresholds while keeping rate limiting enabled. Changes are atomically saved to `yaml.d/security.yml` and take effect in the running server. The bearer API provides GET and PATCH at `/api/{api_version}/server/{admin_path}/security/ratelimit`.

Trusted IPs are managed at `/server/{admin_path}/security/allowlist`. YAML entries and administrator-added entries retain their source and description; administrators can add entries, remove either source, and check an IP through the session-authenticated, CSRF-protected form. Administrator additions are stored in the server database, while configured entries are saved to `yaml.d/security.yml`. The bearer API provides GET, POST, DELETE, and check operations under `/api/{api_version}/server/{admin_path}/security/allowlist`. Single IPs are canonicalized to `/32` or `/128`; broad IPv4 `/0`–`/7` and IPv6 `/0`–`/15` ranges are rejected for interactive additions and skipped with a warning during configuration loading. Allowlisted requests bypass IP blocking, rate limiting, GeoIP blocking, automatic IP blocks, and account lockout, while authentication, API token validation, CSRF, path security, and TLS remain enforced.

IP blocks are managed at `/server/{admin_path}/security/blocked-ips`; `/server/{admin_path}/security/locked-accounts` lists active account lockouts. Both are Server Admin session pages with CSRF-protected actions. IP blocks support temporary expiry (one hour by default), 24-hour extended blocks, and permanent manual blocks. Repeated authentication failures escalate automatic blocks to 4 hours on the second offense, 24 hours on the third, and up to 7 days on later offenses; the `ip_block_cleanup` task runs every minute to remove expired records. Allowlisted IPs bypass network blocks and do not accrue account lockout failures. Account lockout applies separately to users and admins: 5 failures in 15 minutes lock for 15 minutes, 10 in an hour lock for an hour, and 15 in 24 hours lock until an admin unlocks the account or a password reset succeeds. The paired bearer API lists, creates, inspects, removes, and purges IP blocks, and lists or unlocks locked accounts.

The Server Admin statistics page is `/server/{admin_path}/stats`. It reports persisted aggregate HTTP request totals, the rolling 24-hour request count, and current in-flight requests.

The Server Admin content editors are `/server/{admin_path}/pages/{page}` for `about`, `privacy`, `contact`, `terms`, and `help`. About, privacy, terms, and help content is Markdown stored in `yaml.d/branding.yml` or `yaml.d/pages.yml` and rendered through the shared sanitizer; the contact editor updates the public form settings and general recipient. Privacy and terms can be reset to their built-in content. The editor's preview action does not save changes. Public pages consume saved values on the next request.

Announcements are managed at `/server/{admin_path}/announcements`. They render in configuration order after the skip links, honor their RFC3339 start and end window, and can be dismissed without JavaScript. A dismissal is stored in the `dismissed_announcements` cookie until the announcement ID changes. Custom HTML above the application footer is edited at `/server/{admin_path}/footer`; the public and admin shells render only sanitized HTML, and the page shows sanitized source and rendered previews.

Regular-user roles are managed at `/server/{admin_path}/users/roles`. Built-in roles are immutable; custom roles can be edited or deleted with their users reassigned to another role. `users.role_id` is the authorization source, and no regular-user role grants Server Admin access.

The Server Admin maintenance page is `/server/{admin_path}/maintenance`. It reports the current critical-component failure and retry state. It requires an admin session except when the users database itself has failed; in that case it shows only read-only maintenance guidance without a session. Database write probes and required log/temp directory read/write probes run with the periodic health check. Maintenance writes receive canonical `503` responses. Read requests continue when a database connection remains usable; when neither database is available, other routes receive `503` apart from the documented health endpoint and users-database dashboard exception. The monitor retries the existing database handles using `server.maintenance.self_healing.retry_interval` (30 seconds by default) and clears the detected failure after a successful database and filesystem check unless the configured retry limit is exhausted. It does not yet reconnect and reinitialize a database that failed during startup. On disk usage above `server.maintenance.cleanup.disk_threshold`, the monitor removes expired non-active log files, app-scoped temporary files older than 24 hours, and applies configured backup retention in the startup-resolved backup directory. It audits freed space and cleanup errors. Entry and recovery notifications honor `notify.on_enter` and `notify.on_exit`; retry exhaustion is recorded in health and audit state and triggers one operator email attempt when SMTP is ready. After exhaustion, the service remains in maintenance mode until an operator removes the cause and restarts it.

The Server Admin mail delivery log page is `/server/{admin_path}/mail/logs`. It supports bounded search and pagination over delivery envelope metadata, never message contents.

The Server Admin mail statistics page is `/server/{admin_path}/mail/stats`. It defaults to the last 24 hours and supports `24h`, `7d`, or `30d`. It shows sent, received, bounced, deferred, spam, and virus counts, total message bytes from hourly statistics, and the current Postfix queue size. Delivery totals come from stored hourly statistics; queue size is read live from Postfix.

Backup management is available at `/server/{admin_path}/backup`; it creates and verifies archives, stores the encryption password outside API responses, and tests a selected archive without restoring it. The test uses a private temporary directory, verifies the manifest and checksums, extracts the contents, verifies the backed-up OpenPGP keypair against the included `installation_secret`, and removes the temporary data afterward. Incremental archives are checked with their full base. Restore is at `/server/{admin_path}/backup/restore`; it verifies the selected archive before applying it, requires the typed confirmation `RESTORE`, enters maintenance mode, and restarts the server when the restore completes. `/server/{admin_path}/backup/retention` configures daily backup enablement and cron schedule, hourly incremental backups, and daily, weekly, monthly, yearly, and total-size retention. Those controls update the built-in `backup_daily` and `backup_hourly` scheduler tasks immediately. The scheduler page remains the general task history and control surface.

The branding editor is `/server/{admin_path}/branding`. It stores branding, SEO, and UI theme settings in `yaml.d/branding.yml`; HTTPS URLs, data URIs, and uploaded images are accepted. Uploads are limited to 2 MiB per image and stored as mode `0600` files under the private `assets/` directory. The editor also provides OpenGraph and Twitter metadata, canonical origin, extra meta tags, and a site-wide noindex setting.

The email settings page is `/server/{admin_path}/email`. SMTP connection settings are saved in `yaml.d/notifications.yml`; the password is saved in `secrets.yml` and is never returned by the API. A server FQDN is required. On startup, the server probes configured SMTP with EHLO or searches local candidates on ports 25, 465, and 587. Email notifications stay disabled until both the FQDN and SMTP probe are valid. The page reports readiness and can send a test email to a specified recipient using the configured TLS mode. The page and API expose all 16 server-wide event preferences listed in AI.md. Per-admin event overrides are saved on each admin's notifications page and apply to notification emails. The admin self-service email page is `/server/{admin_path}/{admin_username}/profile/email`; the user self-service page is `/users/settings/email`. Both distinguish the required account address from the optional notification address, show verification state, and use a verification link when email verification is active. Account changes require the current password and an enrolled MFA factor when present; notification-address changes require the current authenticated session. Security messages use the verified account email, while general notifications use a verified notification email and otherwise fall back to the verified account email. Current notification dispatch covers backup success/failure, SSL renewal failure, generic scheduled-task failure, startup, shutdown, first-login-from-a-new-IP/device, password changes, token changes, and two-factor changes; update, disk, database, and additional account event dispatch remain open work.

Email templates are managed at `/server/{admin_path}/email/templates`. Defaults are available immediately; custom subjects and plain text bodies are saved under `template/email/` in the configuration directory. The editor validates supported `{variable}` placeholders, and reset removes the custom version. The versioned API supports listing, reading, updating, previewing, and resetting templates.

The Server Admin mail services page is `/server/{admin_path}/mail/services`. It lists detected service state, enabled state, version, and uptime; operations require a `yes` confirmation, operating-system privileges, and are written to the audit log.

The panel dashboard is `/server/{admin_path}`; `/settings`, `/branding`, `/email`, `/maintenance`, `/updates`, `/info`, `/users`, `/orgs`, `/domains`, `/mail/domains`, `/mail/domains/aliases`, `/mail/transports`, `/mail/queue`, `/scheduler`, `/pages/help`, `/security`, `/security/settings`, `/security/auth`, `/security/tokens`, `/security/reports`, `/security/policy`, `/security/thanks`, and `/security/keypair` are the current management pages. `/scheduler` reports registered task state and supports CSRF-protected schedule and enabled-state updates plus immediate runs. `/security/auth` provides a CSRF-protected password-policy editor and links to OIDC, LDAP, and SAML provider pages with provider-specific scalar fields and JSON editors for nested mappings and lists. New-provider pages offer reviewable group-mapping presets and a non-persisting mapping preview. Protected bearer CRUD APIs manage named providers; secrets are write-only and stored separately in `secrets.yml`. Enabled OIDC, LDAP, and SAML providers appear on the shared sign-in page. OIDC and SAML support browser login; LDAP supports browser and direct API login. All three apply mapped identities and groups and require first-login username confirmation before creating accounts. SAML publishes SP metadata and provides signed SP-initiated and IdP-initiated single logout; the native API logout route revokes its current token and returns an IdP redirect URL. SAML login and logout emit audit events without logging NameID or session credentials. Native clients can use the OIDC/SAML browser bridges. `/security/settings` edits account lockout thresholds, automatic IP-block behavior, and closed security-report retention; its bearer API reads current controls and validates replacement values before saving them. The shared password policy validator is used by setup, registration, invitations, password changes, recovery, and forced password changes. Password expiry and history are enforced at login and on password changes; temporary passwords enter the forced-change flow. Server Admin TOTP enrollment and passkey management are provided at `/server/{admin_path}/{admin_username}/profile/security`. Passkey setup reauthenticates with the current password; registered credentials can be renamed or revoked. The first passkey stays pending until the admin acknowledges the one-time recovery-key display, and a pending setup expires after 15 minutes. Recovery keys are never retrievable afterward. The shared login accepts a username or email and supports primary passkey sign-in; after password login, a passkey can also complete the browser or API second-factor challenge. `/security/tokens` shows the active token prefix, rotates the token with a one-time display, and revokes the current token; the security-token API also lists paginated token metadata, revokes any token by ID, and rotates a token with a one-time replacement value. Raw token hashes and values are never included in inventory responses. `/security/reports` lists and updates disclosure reports; `/security/policy` edits the public Markdown policy; `/security/thanks` manages acknowledgment visibility, credit labels, and display order. `/security/keypair` generates, rotates, imports, deletes, republishes, and exports the project OpenPGP keypair. Sensitive keypair actions require password confirmation; private-key downloads require a reason and are limited to one per admin per hour. `/domains` is reserved for Org and user custom panel domains; `/mail/domains` manages virtual mail domains; `/mail/transports` manages outbound routing rules and reports whether a credential is saved without displaying its value. Mail-domain forms support create, update, and delete by domain ID. Their DKIM card opens `/mail/domains/{id}/dkim`, where Server Admins can create a 2048-bit signing key and view its public DNS value; the private key is encrypted at rest and never displayed. Deletion requires explicit confirmation and is rejected while mailboxes, aliases, DKIM, SPF, DMARC, or transport records depend on the domain. The settings page saves validated application name, FQDN, listen address, one port or an HTTP,HTTPS pair, runtime mode, timezone, daemonize, and PID file values to the active YAML file. Listener, runtime-mode, daemonize, and PID file changes are flagged as requiring a process restart. Account self-service lives under `/server/{admin_path}/{admin_username}/profile`, `/preferences`, `/notifications`, and `/profile/security`. The root `/healthz` alias is disabled by default and is mounted only when `server.healthz.root.enabled` is true.

The current admin layout groups navigation, remembers expanded sections, supports mobile navigation and global search, and displays the current maintenance health state in its status indicator. The `/network`, `/privacy`, `/logs/audit`, `/compliance`, `/tracking`, `/web`, `/notifications`, and `/admins` pages are mounted and server rendered. Each `/security/auth/{oidc,ldap,saml}` list page links to `/new` and named `/{provider}` detail pages for provider configuration, editing, removal, family enablement, live connection tests, and unsaved group-mapping previews. New-provider pages provide Server Admin, moderator, and user mapping presets; presets only prefill the form and require operator review before saving. Provider forms expose provider-specific scalar fields, with JSON textareas for nested mappings and lists; OIDC client secrets and LDAP bind passwords are write-only, and a blank secret on edit preserves the saved value. Password expiry, forced changes, and password history are enforced. OIDC and LDAP browser authentication and LDAP API authentication are available for enabled providers, including external account mapping and first-login username confirmation. Enabled SAML providers support SP-initiated browser authentication, public SP metadata, signed SP- and IdP-initiated logout, external account mapping, and first-login username confirmation. Generated SAML signing keys are encrypted at rest and rotate before expiry. Native clients can use the OIDC/SAML browser bridges; the SAML API logout route revokes the current token and returns an IdP redirect URL.

The update management page is `/server/{admin_path}/updates`. It configures the stable, beta, or devel channel; scheduled auto-install; defer days; and minimum CLI/agent versions. The server-rendered forms support saving settings, checking the channel, applying an update after typing `UPDATE`, and requesting a supervised restart after typing `RESTART`. The paired bearer API provides GET/PATCH settings and POST check, apply, dismiss, and restart operations. A verified available release is shown only to Server Admins; dismissing it stores that version in the individual admin preferences. Manual checks ignore scheduled deferral. Update application requires an elevated server process and returns a `NOT_ELEVATED` response with the appropriate manual command when that condition is not met.

## First-run setup

Open `/server/{admin_path}/setup` and provide the one-time setup token shown on first start only when the server has an interactive operator terminal. In non-interactive environments, root can rotate and display the pending token with `mail --maintenance setup-token` from an interactive terminal. The plain HTML form submits the token as `setup_token`; the JavaScript enhancement verifies it through the versioned endpoint using `Authorization: Bearer <setup-token>`. The wizard collects the initial Server Admin credentials and server settings, then displays the generated API token once after completion. Store the API token securely before leaving the completion page.

TOTP is not enabled unless the complete enrollment and recovery-code flow can be completed. Do not enable it from a checkbox alone.

Password recovery is available at `/server/auth/password/forgot` when outbound email is ready. Requests use a generic response whether or not an account exists. Reset links are one-time, SHA-256 hashed at rest, expire after `server.auth.password_reset_ttl` (one hour by default), and invalidate the account's existing sessions when consumed. The API uses `POST /api/{api_version}/server/auth/password/forgot` with `identifier` and `POST /api/{api_version}/server/auth/password/reset` with `token` and `new_password`. The login page also links to `/server/auth/username/forgot` when SMTP is enabled; matching enabled admins and enabled, verified users receive one message containing their username or usernames, with the same generic response for unknown addresses.

Passwords marked temporary by an invite or reset, and passwords past the configured maximum age, enter a restricted login state. Only logout and the CSRF-protected `/server/auth/password/change-required` page are available until the account sets a policy-compliant password. The API mirror accepts the restricted bearer token at `/api/{api_version}/server/auth/password/change-required`; success clears its restriction in place. Password history stores only prior Argon2id hashes and rejects recent reuse.

## Accounts and organizations

Server Admins and regular mailbox users are separate account families. Mailbox users access `/users`; organizations are listed at `/orgs` and created at `/orgs/new`. Organization resources are under `/orgs/{slug}`. Mail-domain management is under `/orgs/{slug}/mail/domains`; custom panel-domain management is under `/orgs/{slug}/domains`. User-owned custom panel domains are managed under `/users/domains`. Mutations use CSRF-protected POST forms. The server passes the authenticated principal and organization scope to its store boundary so persistence can enforce tenant ownership.

The custom-domain list links to a dedicated add form at `/users/domains/add` or `/orgs/{slug}/domains/add`. Each domain detail page links to a separate removal confirmation at `/users/domains/{domain}/delete` or `/orgs/{slug}/domains/{domain}/delete`; the confirmation submits a CSRF-protected POST to that same path. Ownership checks apply to both forms and confirmation pages.

Organizations can manage their profile and member defaults at `/orgs/{slug}/settings`. The URL slug is immutable. The members page adds an existing active user by numeric user ID; email invitations use `/orgs/{slug}/members/invite`, store only a SHA-256 token hash, and create membership only after the verified-email account accepts the CSRF-protected confirmation at `/orgs/invite/accept/{token}`. Pending invitations can be revoked from the invitation page. An organization admin may invite or add members but cannot grant admin; only the owner can grant the admin role. The organization settings and invitation APIs are under `/api/{api_version}/orgs/{slug}/settings` and `/api/{api_version}/orgs/{slug}/invites`.

The settings page's owner-only Danger Zone supports ownership transfer and permanent deletion without JavaScript. Both forms require CSRF and the owner's current password; transfer also requires an active organization member and explicit confirmation, and deletion requires the exact organization name. A successful transfer makes the recipient owner and the former owner an admin. Deletion removes the organization's mail resources and organization-scoped credentials in one transaction. The matching API deletion is `DELETE /api/{api_version}/orgs/{slug}` with `{ "confirm": "{slug}", "password": "…" }` and returns `204`.

Organization owners and admins manage API credentials at `/orgs/{slug}/tokens`. Tokens are shown once, stored as SHA-256 hashes, and can be revoked. Their bearer scope is limited to the organization; an organization token is never treated as an owner identity for settings, token management, ownership transfer, or deletion.

Server Admins can review organization status and aggregate member counts at `/server/{admin_path}/moderation/orgs`; detail pages expose organization metadata without member listings. Moderation can disable access or schedule permanent removal after 30 days. Deleted organization audit entries retain their slug snapshot after the scheduled purge removes owned data. The matching API supports cursor listing and detail reads, idempotent `/disable` and `/enable` actions, and a confirmed `DELETE` with a 10–500 character reason.

Organization email and event preferences are managed at `/orgs/{slug}/email`. A new address remains pending until its single-use SHA-256-token verification link is consumed. If SMTP is unavailable, it is not sent and the unverified address is not used; the owner email remains the fallback. Security alerts are always enabled. Member, role, token, billing, and security events use the configured category preferences and verified organization address, falling back to the owner's account email. Weekly activity summaries run on Mondays when SMTP is available; recent events remain visible on the organization dashboard when email delivery is unavailable. Organization email changes and verification are recorded in the retained organization audit table.

Organization owners and admins review events at `/orgs/{slug}/security/audit`; the page filters with ordinary GET parameters and works without JavaScript. Its CSRF-protected export form synchronously downloads JSON, CSV, or PDF and stores a durable org-scoped copy for API retrieval. Exports are limited to 10000 events and 8 MiB. Per-org retention defaults to 730 days, cannot be set below 90 days, and is enforced by the daily security cleanup task. Server Admins can review audit rows by slug snapshot after an organization is deleted; users and organization tokens lose access when the organization no longer exists.

Public organizations have a server-rendered profile at `/orgs/{slug}` and a JSON profile at `/api/{api_version}/orgs/{slug}`. Private profiles return 404 to non-members. The organization API collection at `/api/{api_version}/orgs` lists the caller's organizations; users can create one with `POST`, and owners or organization admins can update its profile with `PATCH`.

Organization creation policy is configured with `server.orgs.creation.mode`: `open`, `invite`, `admin_only`, or `disabled`. In `invite` mode, Server Admins issue or revoke one-time codes at `/server/{admin_path}/orgs`; users enter a code on `/orgs/new` or include `invite_code` in the organization creation API request.

Organizations can manage their mailboxes, mail domains, aliases, and members under `/orgs/{slug}/`. Organization mail-domain forms support create, update, and delete by domain ID, with explicit deletion confirmation and dependency checks. Each domain has a DNS page at `/orgs/{slug}/mail/domains/{id}/dns` that displays MX when the server FQDN is set, SPF and DMARC values, and the active DKIM TXT record when configured. The same page supports CSRF-protected SPF and DMARC policy updates. Server Admins can manage mailboxes and review aliases across organizations under `/server/{admin_path}/users` and `/server/{admin_path}/mail/domains/aliases`. Mailbox passwords are hashed with Argon2id and are not included in API responses. Alias sources must use a domain owned by the organization; destinations may be local or external email addresses. Custom panel-domain creation returns a TXT verification value at `_verify.{domain}` and records successful ownership proof. Verified active hostnames are resolved to an owner binding in request context, including one-label wildcard routing. The custom-host root sends User domains to `/users` and Org domains to their owning `/orgs/{slug}` namespace; both HTML and versioned Org API paths reject requests for other slugs. Inactive domains render a localized status page. Non-wildcard custom domains can obtain certificates through HTTP-01 or TLS-ALPN-01 when the matching challenge listener is publicly reachable. Wildcards require DNS-01. The custom-domain SSL form accepts any lego provider and a JSON object of provider environment variables; the corresponding API POST accepts `dns_provider` and `dns_credentials`. Credentials and ACME cache data are encrypted at rest, and credentials are never included in responses. Server Admins can review all enrolled custom domains, suspend or restore eligible domains, force-delete enrollments, request certificate renewal, and inspect events for active domains at `/server/{admin_path}/domains/{domain}`. The `/server/{admin_path}/domains/audit` page also retains events for deleted domains. The versioned API uses `/api/{api_version}/users/domains` and `/api/{api_version}/orgs/{slug}/domains` for tenant management, and `/api/{api_version}/server/{admin_path}/domains` for Server Admin listing, inspection, suspension, restoration, deletion, and certificate renewal.

The authenticated Server Admin's own account pages are under `/server/{admin_path}/{admin_username}/`: `profile`, `preferences`, `notifications`, and `profile/security`. Profile changes, optional OpenPGP public-key registration, display preferences, per-event WebUI/email notification preferences, and TOTP enrollment use server-side forms and persist to the users database. Registered admin keys receive encrypted security-report notifications; when no admin key is registered, the configured admin contact receives an AES-256-GCM encrypted attachment. Notification preferences are stored as one JSON document per admin; required security events cannot be disabled. Event email preferences override the server-wide defaults. The notifications page includes a persistent center with per-item and bulk read actions; entries expire after 30 days and are capped at 100 per admin. Daily backup completion and failure, backup verification results, SSL renewal failure, and scheduled task failure events are delivered to this center. Backup completion is disabled by default; failure notifications are enabled.

Regular users can review persistent notifications at `/users/notifications` and configure event preferences at `/users/settings/notifications`. The center supports per-item and bulk read actions, expires entries after 30 days, and caps storage at 100 per user. Authenticated same-origin WebSocket connections update the unread badge and deliver new notifications as toast messages for both users and Server Admins. Clients receive an initial unread-count snapshot, then the server signals active connections when a notification is stored or its read state changes. Connections close with a going-away status during graceful shutdown; browsers reconnect with exponential backoff and jitter. Toast position and success/info and warning dismissal durations use `server.notifications.webui`; errors remain until dismissed. Some notification event sources and user email delivery remain incomplete.

Organization mail operations include `/orgs/{slug}/mail/domains`, `/orgs/{slug}/aliases`, `/orgs/{slug}/mailboxes`, and `/orgs/{slug}/forwards`. Forwarding forms list the organization's rules and support create, update, and confirmed delete operations. Destinations are validated email addresses, up to 20 per rule; mailbox deletion removes its forwarding rules in the same database transaction.

Panel TLS and the configured FQDN's Let's Encrypt settings are managed at `/server/{admin_path}/ssl`. The form supports HTTP-01, TLS-ALPN-01, and DNS-01 using the full lego provider list; DNS credentials are encrypted in configuration and masked in views. The versioned admin API supports GET/PATCH on `/api/{api_version}/server/{admin_path}/ssl` and renewal at `/api/{api_version}/server/{admin_path}/ssl/renew`. ACME cache, account state, and issued certificate material are encrypted in the server database. Changes require a server restart.

Admin usernames cannot match a fixed Server Admin section name such as `settings`, `domains`, or `security`. Existing collisions are renamed with a numeric suffix during schema setup and recorded in the audit log.

## Preferences and public pages

`/server/preferences` provides the supported language preference. Theme preference and essential-cookie acknowledgment are stored in same-site cookies. Handwritten CSS is served under `/static/css/`; the runtime stylesheet is generated from notification-toast settings, and the configured accent stylesheet is generated from the validated UI accent color. Stamped static asset URLs use long-lived immutable caching, while unstamped assets are revalidated.

The JSON response from `/server/healthz` includes the latest discovered public IPv4 and IPv6 addresses and their check time. IPv4 uses an external lookup; IPv6 uses the first active interface address that is globally routable. Discovery runs at startup and every 12 hours.

## Public reporting form

`/server/contact` is an unlinked, noindex reporting form for abuse and terms violations, DMCA notices, and privacy requests. Its chooser links only to those form types. The route does not accept support requests, bug reports, feature requests, or general feedback. `/server/security` is the reporting entry point for deployed-instance vulnerabilities. The contact form applies same-origin checks, a one-use signed form token, a self-hosted challenge, a hidden honeypot, a review-and-confirm step, and in-memory rate and duplicate controls. Reports are sent to the configured role recipient with the sender address as `Reply-To`; report contents are never included in logs. `server.pages.contact.enabled: false` disables the HTML and API form routes.


Security disclosure reports that arrive through `/server/contact?security_id=…` are encrypted with the active project OpenPGP key before database storage, or with the configured AES-256-GCM key when no project key exists. The admin report list and detail pages are session protected; report viewing and updates are audited without report content. Status updates are monotonic, notify the researcher by email when SMTP is available, and can publish opted-in acknowledgments at `/server/security/thanks`. Researchers receive a tracking ID in the response and a one-use-per-day status link by email when SMTP delivery succeeds. The daily `security_cleanup` task removes only closed reports after `server.security.reports.retention_days` (default `365`) and retires old private key files after the 30-day grace period; acknowledgments are retained.

The disclosure admin interface includes the report list, detail, update, keypair, policy-editing, and acknowledgment-management routes. The policy editor saves the Markdown rendered on `/server/security/policy`; the acknowledgment manager controls each entry's visibility, credit label, and display order. The public policy and acknowledgments pages are read-only.
