---
trigger: always_on
---
# API Rules (PART 13, 14, 15)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add legacy compatibility routes or undocumented aliases.
- Never return secrets or leak internal errors through API responses.
- Never serve insecure certificate behavior when TLS was configured.

## CRITICAL - ALWAYS DO

- Follow exact versioned API route patterns and status/error contracts.
- Support required JSON/text content negotiation and .txt routes.
- Apply authentication, authorization, CSRF, and request validation per route.

## Key rules

- Keep REST, OpenAPI, GraphQL, and route inventories synchronized.
- Use operation-specific request/response schemas and match mounted routes to their documented conditions.
- Health and version responses match PART 13.
- TLS and ACME follow PART 15 failure handling.

For complete details, see AI.md PART 13, 14, 15.
