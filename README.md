# Joshua-Dashboard

Web front end for Joshua-Server.

Operators use it in a browser to choose validation modules, start and stop runs, and read results and logs. It is a Next.js application in `webui/`, written in TypeScript with React, TanStack Query, Recharts and Tailwind CSS.

## Features

- Four run modes: one-shot, monitoring, event and long-run
- Module catalogue with the tests and settings of each module
- Run history with filters, run details and a live run page
- Logs with filters and a live tail
- Module heatmap, and comparison of a run with a baseline
- Chat about a run with a local Ollama model
- Settings for theme, density, charts, notifications and log retention
- Upload page for OTA bundles
- Module list shown even when the server is offline

## Status

- `make test` runs Vitest unit tests. They cover a few helper functions and the live run state, not the pages.
- The current Joshua-Server does not send CORS headers. A browser therefore blocks its replies when the dashboard has a different address or port, which is the case in the setups below. Live data needs both behind one address, for example with a reverse proxy. No such setup is recorded.
- The live run page opens `/api/v1/runs/{id}/stream`, which Joshua-Server does not have. The module page uses `/events`, which exists.
- The contract tests in `contract-tests/` cannot run at present: their Makefile and `pyproject.toml` are damaged.
- The dashboard has no login. Use it only on a trusted network.
- The Reporting page is a placeholder.
- The OTA pages only upload a bundle. They do not start an update.
- No check against a real board is recorded.

## Quick start

You need Git, Make, Node.js 22 with npm, and a running Joshua-Server for live data. Builds need internet access for packages and fonts.

```sh
git clone https://github.com/soccentric-joshua/Joshua-Dashboard.git
cd Joshua-Dashboard
make install
make dev
```

Open http://localhost:3000. `make run` does the same as `make dev`.

To use Docker instead, which needs no Node.js:

```sh
make setup
make build
make docker-run
```

The container is at http://localhost:3010. Use `make docker-run PORT=3020` for another port, and `make docker-stop` to stop it.

## Configuration

| Variable | Purpose (default) |
| --- | --- |
| `NEXT_PUBLIC_PLATFORM_SERVER` | Address of Joshua-Server as the browser sees it (`http://localhost:8080`) |
| `NEXT_PUBLIC_PLATFORM_NAME` | Name shown in the interface (`Joshua`) |
| `NEXT_PUBLIC_PLATFORM_SLUG` | Short name used for stored data (`joshua`) |

These values are fixed when the application is built. Put them in `webui/.env.local`, which Git ignores, before `make dev` or `make build`:

```sh
NEXT_PUBLIC_PLATFORM_SERVER=http://192.168.1.20:8080
```

Display preferences and the module selection are kept in the browser.

The AI page calls Ollama at `http://localhost:11434` from the browser, with the models `nemotron3:33b` and `nomic-embed-text`. These are fixed in the code. The rest of the dashboard works without Ollama.

## Pages

| Route | Contents |
| --- | --- |
| `/dashboard` | Overview |
| `/modules`, `/modules/[moduleId]` | Module list, and the tests and results of one module |
| `/runs`, `/runs/[runId]` | Run history and details, with baseline comparison |
| `/runs/[runId]/live` | Live results of a run |
| `/logs` | Logs |
| `/ai-llm` | Chat about a run |
| `/reporting` | Placeholder |
| `/settings`, `/settings/general` | Preferences and retention |
| `/settings/ota-host`, `/settings/ota-device` | OTA bundle upload |

Keyboard: Space starts or stops a run, 1 to 4 choose the mode, Ctrl+K searches modules, `[` and `]` fold the sidebar, and `?` shows help.

## Commands

| Command | What it does |
| --- | --- |
| `make setup` | Check Docker and install buildx for your user |
| `make install` | Install npm packages |
| `make dev` | Start the development server on port 3000 |
| `make build` | Build the `joshua-dashboard` image |
| `make docker-run`, `make docker-stop` | Start or remove the container |
| `make docker-logs`, `make docker-shell` | Follow its log, or open a shell in it |
| `make test`, `make lint` | Run Vitest or ESLint (needs `make install`) |
| `make docker-test`, `make docker-lint` | The same in a Node.js 22 container |
| `make ci` | Run the pipeline stages from `.basecamp.yml` |
| `make clean`, `make docker-clean` | Remove build output, or the image |
| `make help` | List all targets |

## Testing

```sh
make install
make test
make lint
cd webui && npm run type-check
```

## Repository layout

| Path | Contents |
| --- | --- |
| `webui/app/` | Pages |
| `webui/components/` | Interface components |
| `webui/lib/` | API client, module catalogue and helpers |
| `webui/state/` | Shared state |
| `contract-tests/` | Python tests of the server API (damaged, see Status) |
| `docker/` | Dockerfile and container targets |
| `docs/` | Overview, getting started and diagram |

## How it fits

![How Joshua-Dashboard fits in](docs/diagrams/system.drawio.svg)

It is written for the REST API and server-sent events of Joshua-Server.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
