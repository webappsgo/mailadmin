---
trigger: always_on
---
# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add targets beyond build, test, release, docker, clean, and help.
- Never build Go on the host or publish from a local Make target.
- Never write local binaries, release outputs, caches, or coverage into the checkout.

## CRITICAL - ALWAYS DO

- Use Docker casjaysdev/go:latest with CGO_ENABLED=0.
- Use the stable project temp root and shared Go module/build caches.
- Make test run all quality gates, coverage, and basic binary checks.

## Key rules

- Build debug and production binaries into go/bin and go/release.
- SPEC.md narrows this project's build matrix to Linux and FreeBSD on amd64/arm64.
- clean removes only those two generated output directories.
- Browser E2E and Incus suites remain standalone scripts under `tests/`.

For complete details, see AI.md PART 26.
