# Dev Environment — Postgres + pgvector

How the local development environment is laid out and how to rebuild, run, and
test it. Established 2026-06-21.

## Single-repo layout

Everything lives under one git repo at `/home/bigt/vscode/pg`, pushed to
**`origin` = https://github.com/angrybeagles/pg.git** (branch `main`).

| Path | Tracked? | What |
|---|---|---|
| `pg/` (repo root) | — | The one repo; `README.md`, `dev-environment.md`, `benchmarking.md` at top |
| `pg/postgres/` | ✅ vendored (subtree) | PostgreSQL source, from `master` (builds as **19beta1**) |
| `pg/pgvector/` | ✅ vendored (subtree) | pgvector source, from `master` (**v0.8.3**) |
| `pg/pg-install/` | ❌ gitignored | Install prefix (binaries, libs, extensions) |
| `pg/pgdata/` | ❌ gitignored | Dev cluster data directory |
| `pg/postgres/build/` | ❌ gitignored | Meson out-of-tree build dir |
| `pg/pgvector/.deps/` | ❌ gitignored | pgvector compiled-dependency dir |

> Installed libraries live under `pg-install/lib/x86_64-linux-gnu/` (multiarch).
> The binaries bake a `RUNPATH` to that absolute path — **if you move
> `pg-install`, rebuild + reinstall** so the rpath is corrected (a plain `mv`
> breaks library loading).

## Git model — vendored subtrees, one remote

`postgres/` and `pgvector/` are vendored into this repo with `git subtree`
(`--squash`), so **all local source edits are tracked here and pushed to your own
remote** — nothing goes back to the upstream projects. Upstream commits are
recorded so they can be merged later.

Remotes:
- `origin` → `https://github.com/angrybeagles/pg.git` (yours; push here)
- `postgres-upstream` → `https://github.com/postgres/postgres.git` (pull only)
- `pgvector-upstream` → `https://github.com/pgvector/pgvector.git` (pull only)

**Pull upstream changes** (merges into the vendored tree; resolve conflicts if
your edits overlap):

```bash
cd /home/bigt/vscode/pg
git subtree pull --prefix=postgres postgres-upstream master --squash
git subtree pull --prefix=pgvector pgvector-upstream master --squash
```

**Save your work:** ordinary `git add/commit/push` to `origin main`.

## Toolchain

Present on the system: `git`, `gcc 15`, `make`, `ninja`, `bison`, `perl`,
`pkg-config`, `libssl-dev`, `zlib1g-dev`.

Installed additionally (via apt — `sudo` requires a password, so installed
manually, not by the agent):

```
sudo apt-get install -y meson flex libreadline-dev libicu-dev
```

Confirmed versions: meson 1.10.1, flex 2.6.4, bison 3.8.2, ninja 1.13.2.

## Building Postgres (Meson)

Configured once with a dev/debug profile (asserts on, debug symbols, `-O0`):

```bash
cd /home/bigt/vscode/pg
meson setup postgres/build postgres \
  --prefix=$HOME/vscode/pg/pg-install \
  -Dcassert=true -Ddebug=true -Dbuildtype=debug \
  -Dssl=openssl -Dicu=enabled -Dreadline=enabled -Dzlib=enabled
```

Build + install (also the incremental rebuild after editing source):

```bash
ninja -C postgres/build install
```

Enabled external libs: gss, icu, ldap, libcurl, libxml, openssl, readline, zlib,
zstd. (Not enabled: llvm, lz4, liburing, plperl/plpython/pltcl, systemd, uuid —
add via `meson configure postgres/build -D<opt>=...`.)

## Building pgvector (PGXS)

Builds against the installed Postgres via `PG_CONFIG`:

```bash
cd /home/bigt/vscode/pg/pgvector
export PG_CONFIG=$HOME/vscode/pg/pg-install/bin/pg_config
make clean && make -j$(nproc) && make install
```

## Dev cluster

| Setting | Value |
|---|---|
| `PGDATA` | `/home/bigt/vscode/pg/pgdata` |
| Port | `5433` |
| Superuser | `postgres` |
| Auth | `trust` (local dev only) |

Init (once — already done):

```bash
$HOME/vscode/pg/pg-install/bin/initdb -D ~/vscode/pg/pgdata -U postgres --auth=trust
```

Start / connect / stop:

```bash
PG=$HOME/vscode/pg/pg-install/bin
$PG/pg_ctl -D ~/vscode/pg/pgdata -o "-p 5433" -l ~/vscode/pg/pgdata/server.log start
$PG/psql -p 5433 -U postgres
$PG/pg_ctl -D ~/vscode/pg/pgdata stop
```

## Smoke test (verified working from new layout)

```sql
CREATE EXTENSION IF NOT EXISTS vector;          -- installs vector 0.8.3
CREATE TEMP TABLE items (id int, embedding vector(3));
INSERT INTO items VALUES (1,'[1,2,3]'), (2,'[4,5,6]'), (3,'[1,1,1]');
SELECT id, embedding, embedding <-> '[3,1,2]' AS l2_dist
FROM items ORDER BY l2_dist LIMIT 3;            -- returns nearest first
```

_Last updated: 2026-06-21_
