# meridian-otel

> Part of the [Meridian](https://github.com/alexgriffen/meridian) billing & revenue platform — split out as its own repository.

OpenTelemetry tracer + metric setup. Imported by every service to emit traces/metrics.

**Type:** package · **Owner:** @observability

## Depended on by

- [`meridian-api-gateway`](https://github.com/alexgriffen/meridian-api-gateway)
- [`meridian-billing-engine`](https://github.com/alexgriffen/meridian-billing-engine)
- [`meridian-webhook-dispatcher`](https://github.com/alexgriffen/meridian-webhook-dispatcher)
- [`meridian-canary`](https://github.com/alexgriffen/meridian-canary)

## Development

This repository is consumed as a git submodule of the [`meridian`](https://github.com/alexgriffen/meridian) umbrella repo,
which provides the pnpm workspace, Postgres, migrations, and docker-compose to run it end to end:

```bash
git clone --recurse-submodules https://github.com/alexgriffen/meridian
cd meridian && docker compose up --build
```
