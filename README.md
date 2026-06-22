# pg — Postgres + pgvector Development Project

Single git repository for local development and benchmarking work on
PostgreSQL (`master`) and pgvector, pushed to
[`angrybeagles/pg`](https://github.com/angrybeagles/pg).

Both source trees are **vendored as `git subtree`s** so all edits live in this
one repo / remote, while upstream changes can still be pulled in. See
[dev-environment.md](dev-environment.md) for the full git model and commands.

## Layout

```
pg/
├── README.md, dev-environment.md, benchmarking.md   # docs (tracked)
├── postgres/     # vendored subtree — PostgreSQL master (19beta1)
├── pgvector/     # vendored subtree — pgvector master (0.8.3)
├── pg-install/   # gitignored — install prefix (binaries/libs/extensions)
└── pgdata/       # gitignored — live dev cluster data
```

## Docs

| Doc | Contents |
|---|---|
| [dev-environment.md](dev-environment.md) | Layout, git/subtree model, build commands, dev cluster, smoke test |
| [benchmarking.md](benchmarking.md) | Industry-standard vector-search / pgvector benchmarks, datasets, metrics |

## Conventions

- Repo root: `/home/bigt/vscode/pg/`
- Save your work with normal `git` commits/pushes to `origin main`.
- Pull upstream with `git subtree pull` (see dev-environment.md).
- Keep each doc's "Last updated" line current when you change it.

_Last updated: 2026-06-21_
