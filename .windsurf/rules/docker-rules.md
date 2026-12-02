---
trigger: always_on
---
# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never place the Dockerfile at the repository root.
- Never copy or symlink locally built binaries into runtime images.
- Never run production or development compose files during automated AI tests.

## CRITICAL - ALWAYS DO

- Build from source in a multi-stage Dockerfile and use the required runtime base.
- Include required OCI labels, tini, health checks, permissions, and overlays.
- Keep runtime volumes and test compose data outside the checkout.

## Key rules

- Dockerfile is `docker/Dockerfile`; variants follow PART 27.
- Compose network and published port conventions are exact.
- Test with the automated test compose/script only.
- The standard image includes required Tor and I2P runtimes; AIO behavior and defaults follow PART 27.

For complete details, see AI.md PART 27.
