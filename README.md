# Joshua-Dashboard

## Overview

Operator web console for Joshua devices, runs, logs and reports. It is a Next.js application in `webui/` that runs under Node or in a Docker container.

## How it fits

![How Joshua-Dashboard fits in](docs/diagrams/system.drawio.svg)

It calls the Joshua-Server REST API and server-sent event streams, at `NEXT_PUBLIC_PLATFORM_SERVER` (default `http://localhost:8080`).

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
