# Dev Environment — Postgres + pgvector

How the local development environment is laid out and how to rebuild, run, and
test it. Established 2026-06-21.

## Layout

| Path | What |
|---|---|
| `/home/bigt/vscode/postgres` | PostgreSQL source, `master` branch (builds as **19beta1**) |
| `/home/bigt/vscode/pgvector` | pgvector source, **v0.8.3** |
| `/home/bigt/vscode/pg-install` | Install prefix (binaries, libs, extensions) |
| `/home/bigt/vscode/pgdata` | Dev cluster data directory |
| `/home/bigt/vscode/docs` | These docs |

> Note: installed libraries live under `pg-install/lib/x86_64-linux-gnu/`, not a
> plain `lib/`, because of the multiarch build.

## Toolchain

Present on the system: `git`, `gcc 15`, `make`, `ninja`, `bison`, `perl`,
`pkg-config`, `libssl-dev`, `zlib1g-dev`.

Installed additionally for this work (via apt — `sudo` requires a password, so
these are installed manually, not by the agent):

```
sudo apt-get install -y meson flex libreadline-dev libicu-dev
```

Confirmed versions: meson 1.10.1, flex 2.6.4, bison 3.8.2, ninja 1.13.2.

## Building Postgres (Meson)

Configured once with a dev/debug profile (asserts on, debug symbols, `-O0`):

```bash
cd /home/bigt/vscode/postgres
meson setup build \
  --prefix=$HOME/vscode/pg-install \
  -Dcassert=true -Ddebug=true -Dbuildtype=debug \
  -Dssl=openssl -Dicu=enabled -Dreadline=enabled -Dzlib=enabled
```

Build + install:

```bash
ninja -C build && ninja -C build install
```

Incremental rebuild after editing Postgres source (fast):

```bash
ninja -C ~/vscode/postgres/build install
```

Enabled external libs in this config: gss, icu, ldap, libcurl, libxml, openssl,
readline, zlib, zstd. (Not enabled: llvm, lz4, liburing, plperl/plpython/pltcl,
systemd, uuid — add via `meson configure build -D<opt>=...` if needed.)

## Building pgvector (PGXS)

pgvector builds against the installed Postgres by pointing `PG_CONFIG` at it:

```bash
cd /home/bigt/vscode/pgvector
export PG_CONFIG=$HOME/vscode/pg-install/bin/pg_config
make clean && make -j$(nproc) && make install
```

## Dev cluster

| Setting | Value |
|---|---|
| `PGDATA` | `/home/bigt/vscode/pgdata` |
| Port | `5433` |
| Superuser | `postgres` |
| Auth | `trust` (local dev only) |

Init (once):

```bash
$HOME/vscode/pg-install/bin/initdb -D ~/vscode/pgdata -U postgres --auth=trust
```

Start / connect / stop:

```bash
PG=$HOME/vscode/pg-install/bin
$PG/pg_ctl -D ~/vscode/pgdata -o "-p 5433" -l ~/vscode/pgdata/server.log start
$PG/psql -p 5433 -U postgres
$PG/pg_ctl -D ~/vscode/pgdata stop
```

## Smoke test (verified working)

```sql
CREATE EXTENSION IF NOT EXISTS vector;          -- installs vector 0.8.3
CREATE TEMP TABLE items (id int, embedding vector(3));
INSERT INTO items VALUES (1,'[1,2,3]'), (2,'[4,5,6]'), (3,'[1,1,1]');
SELECT id, embedding, embedding <-> '[3,1,2]' AS l2_dist
FROM items ORDER BY l2_dist LIMIT 3;            -- returns nearest first
```

_Last updated: 2026-06-21_
