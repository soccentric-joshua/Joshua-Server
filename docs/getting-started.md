# Getting started with Joshua-Server

## Prerequisites

- Docker usable without sudo, and GNU Make.
- Joshua-HAL as a sibling (`make setup` fetches it if missing).

## Build

```bash
make setup
make build
```

## Run

No working run command was confirmed: the Compose files and `scripts/run_dev.sh` are broken (see Troubleshooting). `make docker-shell-server` opens a shell in the build container.

## Test

```bash
make test      # unit tests in Docker
```

## Troubleshooting

- `docker/docker-compose.yml` and `docker/docker-compose.dev.yml` are not valid YAML (collapsed line breaks).
- `docker/setup.sh`, `docker/build.sh`, `docker/check-prereqs.sh`, `scripts/run_dev.sh` and `scripts/generate_protos.sh` fail `bash -n`.
