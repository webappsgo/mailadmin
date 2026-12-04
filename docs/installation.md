# Installation

## Docker Compose

The repository's `docker/docker-compose.yml` publishes the panel at `172.17.0.1:64580` and mounts `docker/volumes/config` and `docker/volumes/data` into the container. Review those host paths and the bind address before starting it.

```sh
cd docker
docker compose up -d
```

The container health check invokes `mailadmin --status`. Place a TLS reverse proxy in front of the panel before exposing it outside a trusted network.

## Binary releases

Download the archive matching one of these supported targets from [GitHub Releases](https://github.com/webappsgo/mailadmin/releases):

| Operating system | Architectures |
|---|---|
| Linux | amd64, arm64 |
| FreeBSD | amd64, arm64 |

Keep the configuration and database directories persistent and accessible only to the service account. A root-started system service creates a dedicated account in the safe UID/GID range, transfers the application directories to it, binds configured listeners, and then drops privileges before serving requests. A user-mode start stays under the invoking account. If the stable internal account name already belongs to an incompatible system identity, the installer uses the project-name account when that name is available and leaves the existing identity untouched.

Native Linux installs, including Incus/LXC system containers running systemd or OpenRC, use the host paths under `/etc`, `/var/lib`, `/var/log`, and `/var/run`. OCI application containers such as Docker use the configured container paths and do not create a server PID file. OpenRC keeps its supervisor PID at `/var/run/webappsgo-mail.pid`, separate from the server PID at `/var/run/webappsgo/mail/mail.pid` on native installs.

For manual updates, `--update check` and `--update branch` run as the service
account when started as root. `--update yes` and the binary-install step of
`--maintenance update` remain root-owned so they can replace the installed
executable; that step writes only the executable and its temporary sibling.

## First start

The application starts with generated defaults. It displays the one-time setup token only when standard output is an interactive operator terminal. For a Docker Compose deployment, rotate and display the pending token from an interactive root terminal with `docker exec -it mailadmin-app /usr/local/bin/mailadmin --maintenance setup-token`. For a native install, use the installed binary with `--maintenance setup-token`. Use the setup URL shown by the server to create the initial Server Admin. The token is single-use and cannot be recovered after setup completes.
