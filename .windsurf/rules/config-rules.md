---
trigger: always_on
---
# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never parse booleans with strconv.ParseBool; use config.ParseBool().
- Never expose secrets in defaults, logs, API responses, or generated docs.
- Never write configuration values without validation and safe serialization.

## CRITICAL - ALWAYS DO

- Use exact server.* configuration keys and documented defaults.
- Validate configuration at load and update time; explain invalid values.
- Respect application mode and runtime detection requirements.

## Key rules

- Generate configuration files on first run in the OS config path.
- Support documented CLI and environment overrides.
- Keep allowlist, blocklist, and GeoIP settings aligned with their feature PARTs.
- Merge named provider entries by `name`; secrets belong in `secrets.yml` and area files own their documented sections.

For complete details, see AI.md PART 5, 6, 12.
