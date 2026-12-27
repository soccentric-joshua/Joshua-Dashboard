# Getting started with Joshua-Dashboard

## Prerequisites

- Node.js and npm, or Docker.
- A reachable Joshua-Server for live data.
- Python and pytest for the contract tests.

## Build

```bash
make install
make build     # Docker image
```

## Run

```bash
make dev         # Next.js development server
make docker-run  # container
```

## Test

```bash
make test
make lint
cd contract-tests && pytest
```

## Troubleshooting

- [overview.md](overview.md) links `docs/req.md`, `docs/WEB_FINDINGS.md`, `docs/AUDIT.md` and a `.claude` skill file that are not in this checkout.
