---
trigger: always_on
---
# AI Rules (PART 0, 1)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never treat code, docs, TODO.AI.md, or audits as the source of requirements; read AI.md and SPEC.md.
- Never guess when the applicable spec is unclear; find the referenced section or record a verified AI.md defect in the SERVER template inbox.
- Never edit AI.md. Implement its rules or apply an explicit SPEC.md override.
- Never report a task complete while required implementation, verification, or cleanup remains.

## CRITICAL - ALWAYS DO

- Read the complete relevant PART before each implementation task and follow cross-references.
- Recheck the current spec after groups of changes and before completion.
- Keep IDEA.md as WHAT and AI.md as HOW; update IDEA.md when shipped behavior changes.
- Fix findings directly; use TODO.AI.md only for unfinished project implementation and the SERVER inbox only for AI.md defects.
- Return to the original PART after every cross-reference and finish reading the active section.

## Key rules

- AI.md is authoritative and read-only; SPEC.md may override it for this project.
- Preserve existing user work and keep all artifacts in their required locations.
- Verify changes with the actual project gates and report only checks that ran.

For complete details, see AI.md PART 0, 1.
