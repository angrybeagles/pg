# Postgres + pgvector Working Docs

Maintained documentation for local development and benchmarking work on
PostgreSQL (`master`) and pgvector.

These docs live **outside** the cloned git repos (`../postgres`, `../pgvector`)
so they don't get tangled with upstream history. Update them as the work evolves.

## Index

| Doc | Contents |
|---|---|
| [dev-environment.md](dev-environment.md) | Repo layout, build commands, dev cluster, common workflows |
| [benchmarking.md](benchmarking.md) | Industry-standard vector-search / pgvector benchmarks, datasets, metrics |

## Conventions

- Workspace root: `/home/bigt/vscode/`
- Repos are siblings: `postgres/`, `pgvector/`
- Install prefix: `pg-install/`; dev cluster data: `pgdata/`
- Keep each doc's "Last updated" line current when you change it.

_Last updated: 2026-06-21_
