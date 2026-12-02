---
trigger: always_on
---
# Service Rules (PART 24, 25)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never perform privileged actions without the specified boundary and validation.
- Never claim service support without a correct native unit or lifecycle.
- Never leave privilege helper processes or service artifacts behind.

## CRITICAL - ALWAYS DO

- Use the approved privilege escalation mechanism and least required scope.
- Install, start, stop, restart, and remove services using platform conventions.
- Verify service behavior under each supported init system.

## Key rules

- Service files and package behavior follow OS-specific PARTS 24 and 25.
- Preserve useful operator diagnostics and safe rollback on failure.
- Native systemd and OpenRC containers use host paths and PID behavior rather than application-container paths.

For complete details, see AI.md PART 24, 25.
