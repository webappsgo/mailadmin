# mailadmin

mailadmin is a web administration panel for configuring and monitoring an existing mail stack. Server Admins manage the host and service settings; Organizations manage their own mail domains, mailboxes, aliases, and forwarding rules. It configures mail services on its host and does not provide webmail.

[![Build](https://img.shields.io/github/actions/workflow/status/webappsgo/mailadmin/ci.yml?branch=main)](https://github.com/webappsgo/mailadmin/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/webappsgo/mailadmin)](https://github.com/webappsgo/mailadmin/releases)
[![Documentation](https://readthedocs.org/projects/webappsgo-mailadmin/badge/?version=latest)](https://webappsgo-mailadmin.readthedocs.io/en/latest/)
[![License](https://img.shields.io/github/license/webappsgo/mailadmin)](LICENSE.md)

---

## 📦 Install

Download the latest release from [GitHub Releases](https://github.com/webappsgo/mailadmin/releases/latest).

### Linux

| Arch | Binary |
|------|--------|
| amd64 | `mail-linux-amd64` |
| arm64 | `mail-linux-arm64` |

Install the binary matching the host architecture:

```sh
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -LSsf "https://github.com/webappsgo/mailadmin/releases/latest/download/mail-linux-${ARCH}" \
  -o /usr/local/bin/mail && chmod +x /usr/local/bin/mail
```

### FreeBSD

| Arch | Binary |
|------|--------|
| amd64 | `mail-freebsd-amd64` |
| arm64 | `mail-freebsd-arm64` |

Install the binary matching the host architecture:

```sh
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -LSsf "https://github.com/webappsgo/mailadmin/releases/latest/download/mail-freebsd-${ARCH}" \
  -o /usr/local/bin/mail && chmod +x /usr/local/bin/mail
```

For service installation and first-run setup, see the [installation guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/installation/).

---

## 🐳 Docker

The Compose configuration uses `ghcr.io/webappsgo/mail:latest`, binds the panel to `172.17.0.1:64580`, and persists configuration and data under `docker/volumes/`.

```sh
docker compose -f docker/docker-compose.yml up -d
```

The `TZ` environment variable overrides the default timezone. Place a TLS reverse proxy in front of the panel before exposing it outside a trusted network. Docker runs without an interactive terminal; display the pending setup token from an interactive root terminal with `docker exec -it mailadmin-app /usr/local/bin/mailadmin --maintenance setup-token`.

---

## 🖥️ Client CLI

The `mail-cli` client provides API commands, administrative operations, an
interactive TUI, and built-in shell completion support.

```sh
mail-cli --server "$MAILADMIN_URL" status
mail-cli login
```

See the [CLI and TUI guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/cli/) for authentication, commands, shell integration, output formats, and cluster failover.

---

## ⚙️ Configuration

The server reads `server.yml`, ordered `yaml.d/*.yml` and `yaml.d/*.yaml` drop-ins, and `secrets.yml`. YAML values support `${VARIABLE}` environment expansion. See the [configuration reference](https://webappsgo-mailadmin.readthedocs.io/en/latest/configuration/) for defaults, merge order, file permissions, and secret handling.

## 🌐 Browser panel and API

The server-rendered panel manages mail services, mail domains, DKIM records, mailboxes, aliases, forwarding, queue operations, organizations, and Server Admin settings. The versioned API provides corresponding machine-readable operations. OpenAPI and GraphQL explorers are available at `/server/docs/swagger` and `/server/docs/graphql`.

See the [admin guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/admin/), [API reference](https://webappsgo-mailadmin.readthedocs.io/en/latest/api/), and [security guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/security/) for details.

---

## 🛠️ Development

Go builds and checks run through Docker with `CGO_ENABLED=0`. `make build` produces debug binaries for Linux and FreeBSD on amd64 and arm64; `make test` runs vet, staticcheck, golangci-lint, vulnerability scanning, shell checks, unit tests with coverage, and binary checks. Run `./tests/e2e.sh` for the browser suite and `./tests/incus.sh` for systemd and OpenRC service lifecycles. `make release` creates production artifacts without tagging or publishing.

| Target | Purpose |
|--------|---------|
| `make build` | Build debug binaries for supported platforms |
| `make test` | Run lint, vulnerability, test, coverage, and binary checks |
| `make release` | Build production binaries, source archive, and checksums |
| `make docker` | Build the container image locally without pushing |
| `make clean` | Remove generated build artifacts |
| `make help` | List available targets |

See the [development guide](https://webappsgo-mailadmin.readthedocs.io/en/latest/development/) for test suites and contribution guidance.

## 📄 License

MIT — see [LICENSE.md](LICENSE.md).
