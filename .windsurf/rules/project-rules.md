---
trigger: always_on
---
# Project Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add dependencies or runtime files outside the allowed project layout.
- Never invent an official site, project identity, or license attribution.
- Never place runtime config, data, or logs in the repository.

## CRITICAL - ALWAYS DO

- Use the project identity and structure defined by IDEA.md and SPEC.md.
- Keep OS-specific paths platform-aware and rooted in the prescribed config/data directories.
- Include required third-party license attributions.

## Key rules

- Root files and directories follow AI.md's project file tables.
- Source directories use the prescribed singular package names.
- Config and runtime data are generated at runtime, not committed.
- Root files must be on the exhaustive allowlist; `AGENTS.md` is an exact regular-file copy of `CLAUDE.md`.

For complete details, see AI.md PART 2, 3, 4.
