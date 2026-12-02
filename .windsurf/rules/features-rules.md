---
trigger: always_on
---
# Feature Rules (PART 18-23)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add external schedulers or unsupported feature gates.
- Never lose backups, send unverified email, or trust unvalidated GeoIP data.
- Never publish update artifacts without integrity checks.

## CRITICAL - ALWAYS DO

- Follow each feature's exact configuration, schedule, data, and API contracts.
- Keep notification preferences, templates, and event dispatch in sync.
- Encrypt and validate backup/restore data as specified.

## Key rules

- Scheduler work is internal and persistent where the spec requires it.
- Metrics are internal-only and expose only documented measurements.
- Updates, privileges, backups, and notifications follow their dedicated PARTs.
- Do not expose secret-bearing settings in admin pages, audit events, backups, or diagnostic output.

For complete details, see AI.md PART 18, 19, 20, 21, 22, 23.
