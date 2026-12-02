---
name: Runtime detection
description: Application containers and native system containers use different filesystem and PID path policies.
type: project
---

# Runtime Detection

A systemd or OpenRC system container can expose OCI markers and a `container`
environment value while running a real service manager. Path selection must
classify that runtime as a native system first; only application containers
use `/config`, `/data`, and container PID paths. The Incus integration test
covers both Debian/systemd and Alpine/OpenRC behavior.
