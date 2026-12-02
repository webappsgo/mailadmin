---
trigger: always_on
---
# Testing Rules (PART 29, 30, 31)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never execute Go builds, tests, or binaries on the host.
- Never leave test artifacts, logs, coverage, or runtime data in the checkout.
- Never claim a skipped external or browser check passed.

## CRITICAL - ALWAYS DO

- Run Go gates in casjaysdev/go:latest and binary checks in Docker/Incus.
- Enforce at least 60% unit coverage and complete route/integration coverage.
- Keep documentation builds and translation/accessibility checks green.

## Key rules

- run_tests.sh invokes only the basic Docker tier; other suites are explicit.
- Use the shared project cache and scoped run directories.
- Translation parity and WCAG requirements apply across supported locales/pages.
- Run the standalone `tests/e2e.sh` and `tests/incus.sh` explicitly; `make test` runs only the basic Docker tier.

For complete details, see AI.md PART 29, 30, 31.
