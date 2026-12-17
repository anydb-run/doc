# AnyDB

AnyDB is a distributed, multi-protocol database written entirely in Rust. Built on the [TiKV](https://github.com/tikv/tikv) key-value store and lock-free per-core scheduling, it currently delivers PostgreSQL (PG) and Valkey (Redis) as the main line, while continuously hardening the shared org, catalog, transaction, index, and garbage-collection foundation. MariaDB (MySQL) and Oracle (IvorySQL) keep their implementations and tests but are disabled by default and moved to the roadmap.

It consolidates multiple protocols onto a single distributed storage, multi-tenancy, and metering foundation, eliminating the need to maintain separate clusters for different engines. It also supports smooth horizontal scaling up to the tens-of-millions scale and can host millions of idle connections.

In addition to running as a standalone primary database, AnyDB can be attached directly as a replica of an existing PostgreSQL (PG) or Valkey (Redis) primary database for offsite backup, read-only analytics offloading, and incremental migration. The same capabilities for MariaDB and Oracle remain on the roadmap.

## Protocol Support

PostgreSQL and Valkey are enabled on the server by default and can be selectively trimmed using Cargo feature flags. MariaDB and Oracle are not part of the default feature set and require an explicit opt-in. Each protocol listens on a separate port and isolates its own Keyspace using a configurable prefix, allowing a single TiKV cluster to host multiple AnyDB instances without interference.

| Protocol | Default Port | Feature Flag | Default State | Compatibility and Replication Scope |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Enabled | PostgreSQL 19 protocol and bidirectional logical replication via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Enabled | Valkey 9.2 protocol (RESP2 by default, with RESP3 upgrade via `HELLO 3`), Lua 5.1/Function (RESP2 by default, with RESP3 enabled via `setresp(3)`), and `PSYNC2`/AOF replication |
| MariaDB(MySQL) | `3306` | `mariadb` | Disabled, roadmap | MariaDB 13.2 protocol and bidirectional Binlog replication |
| Oracle(IvorySQL) | `1521` | `oracle` | Disabled, roadmap | Semantics based on [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protocol, and logical change streams |

End-to-end regression tests covering core workflow compatibility with open-source applications and administration tools are available in [compat](https://atomgit.com/anydb/compat).

## Replicas and Offsite Backup

By ingesting each protocol's native replication stream, AnyDB can synchronize data as a replica without modifying existing primary databases or application code:

- Offsite disaster recovery backup: subscribe to changes from an upstream primary across data centers and persist them centrally in the same TiKV cluster.
- Read-only and reporting offloading: handle read-only business queries, statistical exports, and backup pulls to reduce load on the source primary.
- Bidirectional loop prevention and phased cutover: use transaction origin identifiers to prevent replication loops, with support for dual-write comparisons and cutover drills during migration.

## Multi-Tenancy and Governance

- Org and database isolation: supports `u64` org identifiers and `u64` database identifiers. An idle org consumes only about 1 KB of metadata and is not allocated dedicated threads or empty Regions.
- Connection scheduling and dehydration: implements per-core pinning and lock-free network event loops using [hio](https://crates.io/crates/hio). Idle connection state can be dehydrated and parked to keep the memory floor under control.
- Four-level timeout governance: the smallest nonzero value across the org, database, user, and session levels is used as the timeout limit, providing uniform constraints on slow queries and long-running transactions.
- Usage metering and cost allocation: provides real-time statistics on reads and writes, compute, and storage usage by org, database, and user, making it easy to build a multi-org billing system.

## Massive-Scale Containers and Chinese Word Segmentation

- Storage for hundreds of millions of containers: Hash, Set, ZSet, List, Stream, and Bitmap containers in Valkey (Redis) are split into versioned subkeys and stored in TiKV. Large containers are deleted through version switching combined with asynchronous background cleanup, while wakeups for blocking queues are driven by change streams and inter-core notifications.
- Chinese word segmentation and full-text search: SQL full-text search and Valkey Search both use [mcut](https://crates.io/crates/mcut) for Chinese word segmentation and [lexf](https://crates.io/crates/lexf) for word-form normalization to build inverted indexes.

## Roadmap: MariaDB and Oracle

The user-visible delivery scope for this phase is PostgreSQL, Valkey, and the shared foundation. The MariaDB and Oracle protocol, dialect, system-view, replication, and compatibility suites stay in the repository and the regression gate, but they are not part of the default distribution:

- The default Cargo features of `app/srv` and `app/embed` contain only `pg`, `valkey`, `builtin_all`, and `pg_abi`; building MariaDB or Oracle requires an explicit `mariadb` or `oracle` feature.
- Container and local development configurations default `mariadb.enabled` and `oracle.enabled` to `false`; dedicated integration configurations can turn them back on.
- Their task cards live under `issue/next/`, grouped by compatibility suite, administration, replication, ecosystem applications, and performance. The current main line does not dispatch concurrent lanes for them.
- `./test.sh` and `./sh/clippy.sh` keep using `--all-features`, so existing tests for both engines remain a no-regression gate rather than a current acceptance target.

Re-enabling them requires draining the P0/P1 backlog of PostgreSQL, Valkey, and the shared foundation, providing at least one reproducible real-application acceptance path, and confirming that they do not take over shared executor or protocol paths again.

## Module Structure

| Directory | Responsibilities |
| --- | --- |
| `core/` | Protocol-agnostic types, frame encoding, arithmetic coding, tuple serialization, full-text primitives, and vectorized expression evaluation |
| `net/` | Shared network primitives and listener assembly |
| `kv/` | TiKV gRPC transport, coprocessors, flow control, Keyspace handles, and transaction coordination |
| `engine/` | Catalog metadata, AutoID, indexes, transactional storage, online DDL, partitioning, full-text search, org directory, usage metering, and change capture |
| `sql/` | SQL dialect, intermediate representation, plan optimization, executor, virtual machine, and triggers |
| `db/pg/` | PostgreSQL protocol, parser, binder, network ingress, engine, system views, and logical replication |
| `db/valkey/` | Valkey protocol, storage, server, replication, queue, Lua, JSON, and search |
| `db/mariadb/`, `db/oracle/` | MariaDB and Oracle protocols and implementations on the roadmap |
| `plugin/` | Built-in extension plugins and PG C ABI compatibility adapters |
| `app/` | Embedded runtime, service daemon, administration interface, and command-line tools |
| `dev/` | Test doubles and development helper runtimes |
| `tests/` | Core compatibility evaluations and end-to-end validation test cases |

## Quick Start with Containers

Clone the standalone [AnyDB container deployment repository](https://github.com/anydb-run/docker) to spin up a demo cluster or a local development environment with a built-in console in one click:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal core cluster (data persistence mounted at ./data/pd and ./data/tikv)
./up.js

# Or launch the one-click local dev environment with passwordless pgAdmin 4 and phpMyAdmin console
./dev.js
```

For networks in mainland China, you can use the AtomGit URL `https://atomgit.com/anydb/docker.git` instead; see [docker](https://atomgit.com/anydb/docker) for more information on configuration options and parameters.

## Building and Running

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Configuration files use the [NestedText](https://nestedtext.org/) format and are parsed by [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: shared API v2 Keyspace prefix for every engine.
- `node_id`: globally unique compute-node identifier.
- `auto_create_keyspace`: whether to automatically create the Keyspace through PD if it is missing.
- `worker_core_cnt`: number of worker cores. One additional infrastructure core is automatically allocated for CDC and GC.
- `admin_listen`: listening address for the administration interface and monitoring metrics.
- `default_org_timeout`: default timeout template for newly created orgs, in milliseconds (`0` means no limit).
- `tls_mode`: transport security mode; supports `disabled`, `allow`, and `require`; the latter two require both `tls_cert` and `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: per-engine sections; `enabled` controls the listener and `plain_listen` sets its plaintext address.
- `valkey.inline_value_max_byte`: inline value threshold before the chunk path.
- `tikv.pd_endpoint_li`: comma-separated list of PD node addresses.

See [bench](https://atomgit.com/anydb/bench) for performance stress tests and comparative results.
