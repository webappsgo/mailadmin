---
trigger: always_on
---
# Activated Optional Feature Rules (PART 34-36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never partially implement an activated optional PART.
- Never trust client-supplied user, organization, or domain identifiers.
- Never route traffic to an unverified custom domain or issue its certificate.

## CRITICAL - ALWAYS DO

- Treat SPEC.md activation as requiring full compliance with each activated PART.
- Enforce user and OrgID authorization in every query and mutation.
- Verify domain ownership before ACME issuance, routing, and renewal.

## Key rules

- SPEC.md activates multi-user, organizations, and custom domains; every requirement in all three PARTs is mandatory here.
- Preserve exactly-one-owner and invitation lifecycle requirements.
- Keep user, Org, mail-domain, and custom-panel-domain ownership distinct.

For complete details, see AI.md PART 34, 35, 36 and SPEC.md.
