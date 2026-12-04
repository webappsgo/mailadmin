# mailadmin

mailadmin is a server-rendered administration panel for configuring and monitoring an existing mail stack. Server Admins manage host and service settings, while Organizations manage their own mail domains, mailboxes, aliases, and forwarding rules. mailadmin configures mail services on its host and does not provide webmail.

[![Build](https://img.shields.io/github/actions/workflow/status/webappsgo/mailadmin/ci.yml?branch=main)](https://github.com/webappsgo/mailadmin/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/webappsgo/mailadmin)](https://github.com/webappsgo/mailadmin/releases)
[![Documentation](https://readthedocs.org/projects/webappsgo-mailadmin/badge/?version=latest)](https://webappsgo-mailadmin.readthedocs.io/en/latest/)
[![License](https://img.shields.io/github/license/webappsgo/mailadmin)](LICENSE.md)

## Install

Download the release for the host platform from
[GitHub Releases](https://github.com/webappsgo/mailadmin/releases/latest).

| Platform | Architecture | Binary |
|----------|--------------|--------|
| Linux | amd64 | `mail-linux-amd64` |
| Linux | arm64 | `mail-linux-arm64` |
| FreeBSD | amd64 | `mail-freebsd-amd64` |
| FreeBSD | arm64 | `mail-freebsd-arm64` |

For Linux, install the matching binary as `mail`:

```sh
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -q -LSsf "https://github.com/webappsgo/mailadmin/releases/latest/download/mail-linux-${ARCH}" \
  -o /usr/local/bin/mail && chmod +x /usr/local/bin/mail
```

For FreeBSD, replace `mail-linux` in the download URL with `mail-freebsd`.
The [installation guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/installation/)
covers service setup, first-run configuration, and the one-time setup token.

## Docker

The Compose configuration uses `ghcr.io/webappsgo/mail:latest`, binds the
panel to `172.17.0.1:64580`, and persists configuration and data under
`docker/volumes/`.

```sh
docker compose -f docker/docker-compose.yml up -d
```

`TZ` sets the server timezone. Place a TLS reverse proxy in front of the panel
before exposing it outside a trusted network. To rotate a pending first-run
setup token, run the root-only command from an interactive container TTY:

```sh
docker exec -it --user root mailadmin-app /usr/local/bin/mailadmin --maintenance setup-token
```

## Client CLI

The `mail-cli` client provides API commands, administrative operations, an
interactive TUI, and built-in shell completion support.

```sh
mail-cli --server https://YOUR_SERVER status
mail-cli login
```

See the [CLI and TUI guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/cli/)
for authentication, commands, shell integration, output formats, and cluster
failover. Screen-reader users should use CLI commands; the full-screen TUI
redraws the screen and is not the screen-reader path.

## Server

The server provides Server Admin, regular-user, and Organization workflows.
It manages Postfix, Dovecot, spam filtering, virus scanning, mail domains,
DKIM, mailboxes, aliases, forwarding, queues, logs, delivery statistics,
security, TLS, backups, notifications, and cluster operations. The panel is
server-rendered and supports no-JavaScript form workflows. The public
homepage links to sign-in, the about page, and service health; product
features and benefits are described on the about page.

## Configuration

The server reads `server.yml`, ordered `server.d/*.yml` and `server.d/*.yaml`
drop-ins, and `secrets.yml`. YAML values support `${VARIABLE}` environment
expansion. See the
[configuration reference](https://webappsgo-mailadmin.readthedocs.io/en/latest/configuration/)
for defaults, merge order, file permissions, and secret handling.

Server terminal presentation uses `server.output.color` and
`server.output.emoji`; `MAILADMIN_OUTPUT_COLOR` and
`MAILADMIN_OUTPUT_EMOJI` override those preferences. ANSI colors and emojis
are emitted only to a TTY, and `NO_COLOR` disables automatic decoration.

## API and integrations

The versioned API provides machine-readable operations. OpenAPI and GraphQL
explorers are available at `/server/docs/swagger` and
`/server/docs/graphql`.

See the [admin guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/admin/),
[API reference](https://webappsgo-mailadmin.readthedocs.io/en/latest/api/),
[security guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/security/),
and [documentation site](https://webappsgo-mailadmin.readthedocs.io/en/latest/)
for operator guidance.

### Disclaimer

This software is provided "as is" without warranty. Evaluate it thoroughly
before production use. Third-party service terms apply when mailadmin connects
to external APIs or services.

## Development

Go builds and checks run through Docker with `CGO_ENABLED=0`. `make build`
produces binaries for Linux and FreeBSD on amd64 and arm64; `make test` runs
lint, vulnerability, test, coverage, and binary checks. Run `./tests/e2e.sh`
for the browser suite and `./tests/incus.sh` for systemd and OpenRC service
lifecycles. `make release` creates production artifacts without tagging or
publishing.

| Target | Purpose |
|--------|---------|
| `make build` | Build debug binaries for supported platforms |
| `make dev` / `make local` | Run the Docker-based debug build |
| `make test` | Run lint, vulnerability, test, coverage, and binary checks |
| `make release` | Build production binaries, source archive, and checksums |
| `make docker` | Build the container image locally without pushing |
| `make clean` | Remove generated build artifacts |
| `make help` | List available targets |

### Docker build

Build the image for the current host architecture without pushing it:

```sh
docker buildx build --load -t ghcr.io/webappsgo/mail:local -f docker/Dockerfile .
```

The `make docker` target builds with the project version and `latest` tags.

The [development guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/development/)
covers Docker, SSR, no-JavaScript, accessibility, browser, and service tests.

## License

MIT — see [LICENSE.md](LICENSE.md).
