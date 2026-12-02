---
trigger: always_on
---
# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never run Make targets in CI or grant broad workflow permissions.
- Never use mutable third-party action tags where immutable SHA pins are required.
- Never ignore a failed provider workflow or release integrity check.

## CRITICAL - ALWAYS DO

- Keep every required provider pipeline equivalent and run tools directly in containers.
- Build the SPEC platform matrix with CGO disabled and documented version sources.
- Verify CI after push and fix failures before completion.

## Key rules

- Keep GitHub, GitLab, Gitea, Forgejo, and Jenkins coverage aligned.
- Follow permissions, cache, artifact, release, and dependency update rules.
- CI may stage artifacts in its ephemeral workspace only for upload needs.
- Use direct tool commands in CI; Go projects do not create or rebuild a project toolchain image.

For complete details, see AI.md PART 28.
