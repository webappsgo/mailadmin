# Contributing

## Local setup

Use Docker for Go builds and checks; the project requires `CGO_ENABLED=0`.

```sh
make build
make test
./tests/e2e.sh
./tests/incus.sh
```

Build the documentation with the requirements in `docs/requirements.txt` and
`mkdocs build --strict`.

## Changes

Work from `main` and submit a pull request with a focused change. Add or update
tests and documentation with behavior changes. Keep changes compatible with
Linux and FreeBSD on amd64 and arm64. Do not add secrets, generated build
artifacts, or `.env` files.

## Vulnerabilities

Do not report vulnerabilities in public issues. Use the private reporting
instructions in [SECURITY.md](SECURITY.md).
