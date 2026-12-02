---
trigger: always_on
---
# Binary Rules (PART 7, 8, 33)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never run a compiled binary directly on the development host.
- Never hardcode binary identity where runtime rename detection is required.
- Never omit required CLI flags, completions, or translations.

## CRITICAL - ALWAYS DO

- Build static binaries with CGO_ENABLED=0 through Docker.
- Implement the documented server CLI, color, language, and display behavior.
- Build the required client CLI and support its documented server operations.

## Key rules

- Binary names follow IDEA.md/SPEC.md identity and the Makefile matrix.
- This project ships Linux and FreeBSD server and client binaries for amd64 and arm64 only.
- Help and version output must work in containers and honor NO_COLOR.
- The optional agent follows PART 33 requirements when activated.

For complete details, see AI.md PART 7, 8, 33.
