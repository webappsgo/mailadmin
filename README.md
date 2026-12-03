# mailadmin

[![Build](https://img.shields.io/github/actions/workflow/status/webappsgo/mailadmin/ci.yml?branch=main)](https://github.com/webappsgo/mailadmin/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/webappsgo/mailadmin)](https://github.com/webappsgo/mailadmin/releases)
[![Documentation](https://readthedocs.org/projects/webappsgo-mailadmin/badge/?version=latest)](https://webappsgo-mailadmin.readthedocs.io/en/latest/)
[![License](https://img.shields.io/github/license/webappsgo/mailadmin)](LICENSE.md)

## About

mailadmin is a web administration panel for configuring and monitoring an existing mail stack. Server Admins manage host and service settings, while Organizations manage their own mail domains, mailboxes, aliases, and forwarding rules. mailadmin configures mail services on its host and does not provide webmail.

## Features

- Manage Postfix, Dovecot, spam filtering, virus scanning, and related mail services.
- Manage mail domains, DKIM, mailboxes, aliases, forwarding, queues, logs, and delivery statistics.
- Provide Server Admin, regular-user, and Organization workflows with organization-scoped access.
- Configure security, TLS, backups, notifications, and cluster operations through the server-rendered panel.
- Provide a versioned API, OpenAPI documentation, GraphQL queries, and a companion CLI/TUI.

## Production

Download the latest release from [GitHub Releases](https://github.com/webappsgo/mailadmin/releases/latest).

### Binary installation

| Platform | Architecture | Binary |
|----------|--------------|--------|
| Linux | amd64 | `mail-linux-amd64` |
| Linux | arm64 | `mail-linux-arm64` |
| FreeBSD | amd64 | `mail-freebsd-amd64` |
| FreeBSD | arm64 | `mail-freebsd-arm64` |

Download the binary matching the host platform and install it as `mail`:

```sh
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -q -LSsf "https://github.com/webappsgo/mailadmin/releases/latest/download/mail-linux-${ARCH}" \
  -o /usr/local/bin/mail && chmod +x /usr/local/bin/mail
```

For FreeBSD, replace `mail-linux` in the download URL with `mail-freebsd`.
For service installation and first-run setup, see the
[installation guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/installation/).

### Docker Compose

The Compose configuration uses `ghcr.io/webappsgo/mail:latest`, binds the
panel to `172.17.0.1:64580`, and persists configuration and data under
`docker/volumes/`.

```sh
docker compose -f docker/docker-compose.yml up -d
```

The `TZ` environment variable overrides the default timezone. Place a TLS
reverse proxy in front of the panel before exposing it outside a trusted
network. To rotate a pending first-run setup token, run the root-only command
from an interactive container TTY:

```sh
docker exec -it --user root mailadmin-app /usr/local/bin/mailadmin --maintenance setup-token
```

## Client

The `mail-cli` client provides API commands, administrative operations, an
interactive TUI, and built-in shell completion support.

```sh
mail-cli --server https://YOUR_SERVER status
mail-cli login
```

See the [CLI and TUI guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/cli/)
for authentication, commands, shell integration, output formats, and cluster
failover.

## Configuration

The server reads `server.yml`, ordered `yaml.d/*.yml` and `yaml.d/*.yaml`
drop-ins, and `secrets.yml`. YAML values support `${VARIABLE}` environment
expansion. See the
[configuration reference](https://webappsgo-mailadmin.readthedocs.io/en/latest/configuration/)
for defaults, merge order, file permissions, and secret handling.
Server terminal presentation uses `server.output.color` and
`server.output.emoji`; `MAILADMIN_OUTPUT_COLOR` and
`MAILADMIN_OUTPUT_EMOJI` override those preferences. ANSI colors and emojis
are emitted only to a TTY, and `NO_COLOR` disables automatic decoration.

## API

The server-rendered panel manages mail services, mail domains, DKIM records,
mailboxes, aliases, forwarding, queues, organizations, and Server Admin
settings. The versioned API provides machine-readable operations. OpenAPI and
GraphQL explorers are available at `/server/docs/swagger` and
`/server/docs/graphql`.

See the [admin guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/admin/),
[API reference](https://webappsgo-mailadmin.readthedocs.io/en/latest/api/), and
[security guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/security/)
for details.

## Other

See the [installation guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/installation/)
for first-run setup and the [documentation site](https://webappsgo-mailadmin.readthedocs.io/en/latest/)
for operator guidance.

## Development

Go builds and checks run through Docker with `CGO_ENABLED=0`. `make build`
produces debug binaries for Linux and FreeBSD on amd64 and arm64; `make test`
runs vet, staticcheck, golangci-lint, vulnerability scanning, shell checks,
unit tests with coverage, and binary checks. Run `./tests/e2e.sh` for the
browser suite and `./tests/incus.sh` for systemd and OpenRC service lifecycles.
The Docker and Incus suites cover operator-token authentication for debug
routes; Docker and browser E2E also check the authenticated themed
`/debug/error500` page. See the development guide for the full SSR,
no-JavaScript, accessibility, and browser viewport coverage.
`make release` creates production artifacts without tagging or publishing.

| Target | Purpose |
|--------|---------|
| `make build` | Build debug binaries for supported platforms |
| `make dev` / `make local` | Run the Docker-based debug build |
| `make test` | Run lint, vulnerability, test, coverage, and binary checks |
| `make release` | Build production binaries, source archive, and checksums |
| `make docker` | Build the container image locally without pushing |
| `make clean` | Remove generated build artifacts |
| `make help` | List available targets |

See the [development guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/development/)
for test suites and contribution guidance.

## Disclaimer

This software is provided "as is" without warranty of any kind. Use it at
your own risk.

- **No warranty:** The authors are not responsible for damages, data loss, or
  issues arising from use of this software.
- **Third-party services:** Their terms apply when this software connects to
  external APIs or services.
- **Security:** No software can be guaranteed free of vulnerabilities.
- **Production use:** Evaluate the software thoroughly before deploying it.

By using this software, you acknowledge that you have read and understood
this disclaimer.

## License

MIT — see [LICENSE.md](LICENSE.md).
