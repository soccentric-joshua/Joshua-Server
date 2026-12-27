# Joshua-Server

## Overview

C++ backend for Joshua test orchestration and data collection, with a gRPC service, a Drogon REST API and PostgreSQL storage. It builds in Docker for x86-64.

## How it fits

![How Joshua-Server fits in](docs/diagrams/system.drawio.svg)

Joshua-Client connects to it over gRPC and Joshua-Dashboard uses its REST API. It generates code from the `protos/` in Joshua-HAL.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
