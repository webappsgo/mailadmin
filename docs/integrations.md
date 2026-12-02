# Integrations

mailadmin administers mail software installed on its host, including Postfix, Dovecot, spam filtering, virus scanning, and supporting services. The Server Admin panel can inspect and control detected services through the host's available service manager, subject to operating-system privileges. OIDC browser sign-in and LDAP browser/API sign-in are available for enabled providers, including mapped user and Server Admin access and first-login username confirmation. SAML sign-in and external webhook delivery are not yet available.

## API documentation and protocols

- Interactive OpenAPI explorer: `/server/docs/swagger`
- OpenAPI JSON: `/api/{api_version}/server/swagger`; `/api/swagger` is the direct current-version alias.
- GraphQL explorer: `/server/docs/graphql`
- Query-only GraphQL endpoint: `/api/{api_version}/server/graphql` (GET and POST); `/api/graphql` is its direct alias.
- Public discovery and PWA files: `/robots.txt`, `/sitemap.xml`, `/manifest.json`, and `/sw.js`.

GraphQL exposes `serverAbout` and `serverVersion`, plus generated query fields for listed, versioned REST `GET` routes. Those fields return JSON scalar data through the same route handlers, including their Bearer and tenant-ownership checks. It has no mutation root; write operations stay on REST.

OIDC provider metadata is configured by Server Admins. Native-client browser bridges, SAML sign-in, and webhook delivery are not currently available.

Mail-domain DNS guidance and external DNS updates require operator review. mailadmin must not assume authority to modify a third-party DNS zone.
