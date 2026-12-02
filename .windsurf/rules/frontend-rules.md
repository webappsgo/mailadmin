---
trigger: always_on
---
# Frontend Rules (PART 16, 17)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never implement a client-rendered application where server rendering is required.
- Never expose admin pages to unauthenticated or lower-privilege users.
- Never allow stale docs, missing responsive behavior, or inaccessible controls.

## CRITICAL - ALWAYS DO

- Render pages server-side and escape all untrusted content.
- Implement every required admin and public page from PARTS 16 and 17.
- Provide responsive, accessible navigation and documented content negotiation.

## Key rules

- Keep branding, SEO, sitemap, static assets, and public routes in sync.
- Admin navigation, dashboard, forms, and settings follow the exact spec.
- Test HTML, plain text, and JSON where the route contract requires them.
- Each settings form must work without JavaScript and use the exact documented fields and API service operation.

For complete details, see AI.md PART 16, 17.
