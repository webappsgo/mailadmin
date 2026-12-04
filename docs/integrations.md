# Integrations

mailadmin administers mail software installed on its host, including Postfix, Dovecot, spam filtering, virus scanning, and supporting services. The Server Admin panel can inspect and control detected services through the host's available service manager, subject to operating-system privileges. OIDC and SAML browser sign-in and LDAP browser/API sign-in are available for enabled providers, including mapped user and Server Admin access and first-login username confirmation. SAML supports SP-initiated browser sign-in, public SP metadata, opt-in unsolicited IdP sign-in, and signed SP-initiated and IdP-initiated single logout. Native clients can use the OIDC/SAML browser bridges; API-mode SAML logout ends the local token immediately and returns an IdP logout URL. External webhook delivery is not available.

## API documentation and protocols

- Interactive OpenAPI explorer: `/server/docs/swagger`
- OpenAPI JSON: `/api/{api_version}/server/swagger`; `/api/swagger` is the direct current-version alias.
- GraphQL explorer: `/server/docs/graphql`
- Query-only GraphQL endpoint: `/api/{api_version}/server/graphql` (GET and POST); `/api/graphql` is its direct alias.
- Public discovery and PWA files: `/robots.txt`, `/sitemap.xml`, `/manifest.json`, and `/sw.js`.

GraphQL exposes `serverAbout` and `serverVersion`, plus generated typed query fields for eligible, versioned REST `GET` routes. Object and list results follow the OpenAPI response schemas; dynamic-key maps become ordered `{ key, value }` lists. Fields use the same route handlers, including their Bearer and tenant-ownership checks. The schema contains no JSON scalar and has no mutation root; write operations stay on REST.

OIDC and SAML provider metadata is configured by Server Admins. Enabled SAML providers publish SP metadata at `/server/auth/saml/{provider}/metadata`. OIDC and SAML API clients can use the browser bridges. SAML browser logout uses `/server/auth/saml/{provider}/slo` and returns through `/server/auth/saml/{provider}/slo/callback`; the API route `/api/{api_version}/server/auth/saml/{provider}/slo` returns a redirect URL for the system browser. Signed IdP logout requests terminate matching sessions at the callback. External webhook delivery is not available.

Mail-domain DNS guidance and external DNS updates require operator review. mailadmin must not assume authority to modify a third-party DNS zone.
