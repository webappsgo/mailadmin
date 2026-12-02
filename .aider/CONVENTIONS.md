# Project Conventions (from AI.md)

## AI behavior (PART 0, 1)

- `AI.md` is authoritative and read-only; read the relevant sections before implementation.
- `SPEC.md` overrides `AI.md` only where it explicitly differs.
- Complete required behavior and verification; do not leave placeholders.

## Project structure (PART 2, 3, 4)

- Keep source, docs, configs, runtime files, and generated artifacts in their prescribed locations.
- Use IDEA.md for project identity and WHAT; keep OS-specific paths correct.
- Include current third-party license attribution.

## Configuration (PART 5, 6, 12)

- Use documented keys and defaults; validate loaded and updated settings.
- Parse booleans through `config.ParseBool()`.
- Never expose secrets in logs, API responses, or generated documentation.

## Binary requirements (PART 7, 8, 33)

- Set `CGO_ENABLED=0`; build Go only with project Make targets in Docker.
- Maintain server CLI and required client CLI behavior; add the agent only if activated.

## Backend and overlays (PART 9, 10, 11, 32)

- Parameterize SQL and enforce identity and tenant scope in persistence operations.
- Hash passwords with Argon2id and tokens with SHA-256.
- Follow cluster, audit, security logging, Tor, and I2P requirements.

## API and TLS (PART 13, 14, 15)

- Preserve versioned routes, response envelopes, status codes, validation, and auth scopes.
- Keep route inventories, OpenAPI, GraphQL, and implementation aligned.
- Apply TLS/ACME failure and renewal rules.

## Frontend and admin (PART 16, 17)

- Render every required page server-side with progressive enhancement.
- Keep forms CSRF-protected, navigation role-scoped, responsive, and accessible.
- Do not ship placeholder pages or 501 routes.

## Product features (PART 18-23)

- Keep email, notifications, scheduler, GeoIP, metrics, backup, and update flows complete.
- Encrypt sensitive backup data and validate restoration before applying it.

## Services (PART 24, 25)

- Use the specified privilege boundary and native service lifecycle for supported systems.
- Verify install, restart, disable, and uninstall behavior.

## Makefile (PART 26)

- Keep exactly six targets: build, test, release, docker, clean, help.
- Write artifacts and shared caches under the project temp root.

## Docker (PART 27)

- Keep Dockerfiles under `docker/`; build from source and preserve runtime labels, health checks, and overlays.

## CI/CD (PART 28)

- Keep GitHub, GitLab, Gitea, Forgejo, and Jenkins gates equivalent.
- Pin actions and images; run tests, security checks, and release validation directly in CI.

## Testing and docs (PART 29, 30, 31)

- Run Go checks in the toolchain container and keep generated artifacts outside the checkout.
- Keep docs, locale parity, accessibility, and browser behavior current.

## Activated multi-user, organizations, custom domains (PART 34-36)

- These PARTs are active under `SPEC.md` and mandatory in full.
- Enforce ownership, tenant isolation, verification, renewal, and lifecycle rules.
