# Security

## Identity and sessions

Server Admin and regular user identities are separate. Password verification and session lifecycle belong to the authentication service. Panel passwords use Argon2id; setup and API tokens are stored as SHA-256 hashes. Session cookies are HTTP-only, SameSite-protected, and Secure when HTTPS is active. State-changing browser forms include CSRF validation. Native API routes accept Bearer tokens only.

Protected routes fail closed if authentication is not configured. Mailbox, organization, and domain persistence operations receive the authenticated principal and scope; resource access must be checked in the persistence layer as well as the route layer.

## Login throttling

Rate limiting is always enabled. Read, write, health, and global-burst requests are counted per source IP or valid Bearer credential hash. Token and restore operations use the strict policy, keyed per owner for authenticated requests and per IP otherwise. Login requests are limited per IP and account identifier, and failed password attempts or invalid Bearer credentials lock the source IP for the configured authentication-failure window. The lockout applies to subsequent requests from that IP until the sliding-window count falls below the limit. Limited requests return HTTP 429 with a `Retry-After` value. Persistent rate-limit keys retain the resolved client IP address; the server does not hash, truncate, or anonymize source IPs in its own records. Counters use the server database and switch to process-local counters with one warning if that counter store is unavailable; the fallback resets when the process restarts. Authentication failures do not reveal whether an account exists.

Access logs, security and audit events, rate-limit state, and abuse-blocking
records retain the resolved IPv4 or IPv6 address so operators can investigate
and block the source. Protect this personal data through access controls and
retention settings. When analytics is enabled and consented, the server sends
the derived country to the provider, never the IP address itself. Consent
audit events also record the resolved client IP.

## Network location and blocklists

Country restrictions apply only when a public address has a successful country
lookup. An address with no country record follows the configured unknown-country
policy. If the GeoIP database cannot be loaded or queried, the request fails
open for GeoIP, emits a throttled `geoip_unavailable` warning, and remains
subject to every other security check. Blocklist source IDs are immutable and
are used in configuration, API paths, health checks, and stored filenames.

## Password lifecycle

The shared policy at `server.security.password` applies to Server Admin and regular-user passwords. Password changes validate composition, reject the current or retained historical passwords, and record the previous Argon2id hash when history is enabled. Passwords issued by an invite or reset are marked temporary. When a password is temporary or past `max_age_days`, login creates a restricted session that can only log out or complete the required password change. Successful direct changes revoke the account's other browser sessions while preserving the session that made the change. Compliance modes enforce their documented minimums. Server Admins manage the policy at `/server/{admin_path}/security/auth`; lockout, IP-blocking, and closed-report retention controls are managed at `/server/{admin_path}/security/settings`.

## External identity provider configuration

Server Admins can manage named OIDC, LDAP, and SAML provider configuration from `/server/{admin_path}/security/auth/{oidc,ldap,saml}` or the matching protected provider CRUD APIs. Provider definitions and family enablement are written to `server.d/accounts.yml`; OIDC client secrets and LDAP bind passwords are stored separately in `secrets.yml` and omitted from responses. Admin test actions validate OIDC discovery, LDAP service bind and sample lookup, and SAML metadata. Enabled OIDC providers support browser sign-in with state, nonce, PKCE, signed ID-token validation, exact external-identity linking, mapped group roles, and first-login username confirmation. Enabled LDAP providers support browser and direct API authentication, mapped roles and groups, and first-login username confirmation. Enabled SAML providers support SP-initiated browser sign-in, signed assertion validation, assertion replay protection, attribute and group mapping, and first-login username confirmation. SAML SP metadata is published publicly at `/server/auth/saml/{provider}/metadata`; generated RSA signing keys are encrypted in the server database and rotate before their configured expiry, and the provider detail page shows the current certificate fingerprint and expiry. Signed SP-initiated and IdP-initiated SAML logout terminate matching local sessions; API-mode logout revokes the current token before returning the IdP redirect URL. SAML login and logout emit audit events containing the account ID, provider, and initiator without logging NameID or session credentials. Failed SAML assertions log the provider, source IP, and bounded failure reason. When an external admin loses its configured admin-group match, matching provider sessions and tokens are revoked and the removal is audited; local credentials remain available. Auto-registration must be enabled to create a new account; Server Admin creation requires a configured admin-group match. Native clients can use the OIDC/SAML browser bridges. LDAP group mapping uses configured direct membership attributes by default; `attributes.group_filter` supports alternate membership searches and `nested_groups` enables Active Directory transitive membership lookup.

## Public endpoints and transport

Health, version, about, static assets, and public information pages are unauthenticated. Use TLS at the application listener or a trusted reverse proxy. The server emits a content security policy and standard browser security headers; HSTS is sent only for TLS requests.

## Sensitive data

Never log passwords, session credentials, setup tokens, API tokens, private keys, or database credentials. Setup tokens are single-use. API tokens are shown only when first issued or regenerated. Backup encryption passwords are stored as AES-GCM ciphertext in the owner-only `secrets.yml` file and decrypted in memory only for scheduled backups.

## Reporting

Report repository vulnerabilities through the private vulnerability reporting URL in `web.security.report_url`. Deployed-instance reports use `/server/security` and the one-time contact link in `/.well-known/security.txt`. The report body is encrypted with the project OpenPGP key when one is active; otherwise it uses AES-256-GCM with `server.security.encryption_key`. Each Server Admin can register a personal OpenPGP public key on their profile to receive encrypted report notices. When no admin key is registered, the configured admin contact receives an AES-256-GCM encrypted attachment. Researcher acknowledgments contain only the tracking ID and status URL and are encrypted when a researcher public key is supplied. The public policy and acknowledgment pages are `/server/security/policy` and `/server/security/thanks`; Server Admins edit the policy and manage acknowledgment visibility, credit labels, and display order under `/server/{admin_path}/security/`. Public key material is served at `/.well-known/pgp-key.asc` only while an active project key exists. The Server Admin keypair page is `/server/{admin_path}/security/keypair`; sensitive actions require password re-entry, private-key export requires a reason and is limited to one download per admin per hour, and keyserver submissions retry on the scheduler. Include affected version, impact, and a safe reproduction without sharing real credentials or customer data.
