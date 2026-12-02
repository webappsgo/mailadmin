---
trigger: always_on
---
# Backend Rules (PART 9, 10, 11, 32)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never concatenate untrusted values into SQL or shell commands.
- Never store raw API tokens or passwords; hash credentials using the specified algorithms.
- Never weaken cluster consistency, authorization, or logging requirements.

## CRITICAL - ALWAYS DO

- Use parameterized database queries and explicit transaction boundaries.
- Enforce tenant and identity scopes at every storage access.
- Implement required cache, replication, audit, security, and overlay behavior.

## Key rules

- SQLite supports single-node operation; clustered database behavior follows PART 10.
- Log security events without recording credentials or sensitive payloads.
- Tor and I2P behavior follows container and host detection rules.
- Database startup and maintenance recovery must follow PART 5 retry, cleanup, alert, and recovery-state behavior.

For complete details, see AI.md PART 9, 10, 11, 32.
