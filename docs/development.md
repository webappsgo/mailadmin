# Development

Read `AI.md`, `IDEA.md`, and `SPEC.md` before changing behavior. `SPEC.md` narrows the supported build matrix to Linux and FreeBSD on amd64 and arm64; activated multi-user, organization, and custom-domain requirements remain in scope.

## Build environment

Go build and test commands run inside the project Docker workflows, with `CGO_ENABLED=0`. Use `make build` for debug binaries across the Linux and FreeBSD amd64 and arm64 matrix, and `make test` for vet, static analysis, golangci-lint, vulnerability scanning, shell checks, unit coverage, and binary checks. The standalone `tests/e2e.sh` and `tests/incus.sh` scripts run the browser and full OS integration suites. Keep generated binaries and test artifacts out of source directories.

The stable project temp root is `${TMPDIR:-$HOME/.local/tmp}/webappsgo/mail`. Go module and build caches are shared at `go/mod` and `go/build`; debug and release outputs are written to `go/bin` and `go/release`. Test logs, runtime files, coverage data, and temporary source copies belong under `runs/{run-id}`. Set `PROJECT_TMP_DIR` to override the root. Test scripts use the same Go caches as Make and do not write generated files into the checkout.

`make release` produces stripped production binaries, a source archive, and checksums without tagging or publishing. `make docker` builds the host-platform image locally without pushing it. CI owns release tagging and publishing.

## Integration suites

`./tests/run_tests.sh` runs the Docker binary-validation and first-run setup checks. `./tests/docker.sh` verifies the OpenAPI and GraphQL snapshots against registered routes, builds the debug server and client with the Go toolchain container, then checks them and starts the server in an Alpine container. Its `--keep-build-dir` option or `MAILADMIN_KEEP_TEST_ARTIFACTS=1` environment variable preserves its temporary source and runtime files. `./tests/e2e.sh` verifies the same API snapshots before building and running the browser suite in Docker: raw SSR checks, setup with JavaScript disabled, and JavaScript-enabled login, theme, and mobile viewport checks. It requires Docker image access for the Go build image and the `chromedp/headless-shell:stable` browser image. Failed E2E runs preserve their logs and runtime files automatically; `--keep-artifacts` also preserves files after successful runs under the project-scoped temporary directory.

`./tests/incus.sh` exercises service installation, restart, stop/start, reboot persistence, disable, reinstall, and uninstall under Debian/systemd and Alpine/OpenRC. Pass `systemd` or `openrc` to the script to select one mode. It runs the Docker binary suite first, and requires Docker, Incus, and access to the configured Incus images. The script deletes only the uniquely named Incus containers and its own run directory; the shared debug binaries stay under `go/bin`.

## Contribution expectations

Keep tenant authorization in persistence operations, escape all server-rendered user data through `html/template`, protect every state-changing form with CSRF, and avoid logging credentials. Update documentation whenever routes, config, or operator-visible behavior changes. CI definitions live alongside the supported provider workflows.
