# AnyDB

AnyDB is a distributed, multi-protocol database written entirely in Rust. Built on the [TiKV](https://github.com/tikv/tikv) key-value store and lock-free per-core scheduling, it is natively compatible with four protocols: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL), and Valkey (Redis).

It consolidates multiple protocols onto a single distributed storage, multi-tenancy, and metering foundation, eliminating the need to maintain separate clusters for different engines. It also supports smooth horizontal scaling up to the tens-of-millions scale and can host millions of idle connections.

In addition to running as a standalone primary database, AnyDB can be attached directly as a replica of an existing PostgreSQL (PG), MariaDB (MySQL), Oracle, or Valkey (Redis) primary database for offsite backup, read-only analytics offloading, and incremental migration.

## Protocol Support

All protocols are enabled on the server by default and can be selectively included using Cargo feature flags. Each protocol listens on a separate port and isolates its own Keyspace using a configurable prefix, allowing a single TiKV cluster to host multiple AnyDB instances without interference.

| Protocol | Default Port | Feature Flag | Compatibility and Replication Scope |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protocol and bidirectional logical replication via `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protocol and bidirectional Binlog replication |
| Oracle(IvorySQL) | `1521` | `oracle` | Semantics based on [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protocol, and logical change streams |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protocol (RESP2 by default, with RESP3 upgrade via `HELLO 3`), Lua 5.1/Function (RESP2 by default, with RESP3 enabled via `setresp(3)`), and `PSYNC2`/AOF replication |

End-to-end regression tests covering core workflow compatibility with open-source applications and administration tools are available in [compat](https://atomgit.com/anydb/compat).

## Replicas and Offsite Backup

By ingesting each protocol's native replication stream, AnyDB can synchronize data as a replica without modifying existing primary databases or application code:

- Offsite disaster recovery backup: subscribe to changes from an upstream primary across data centers and persist them centrally in the same TiKV cluster.
- Read-only and reporting offloading: handle read-only business queries, statistical exports, and backup pulls to reduce load on the source primary.
- Bidirectional loop prevention and phased cutover: use transaction origin identifiers to prevent replication loops, with support for dual-write comparisons and cutover drills during migration.

## Multi-Tenancy and Governance

- Tenant and database isolation: supports `u64` tenant identifiers and `u64` database identifiers. An idle tenant consumes only about 1 KB of metadata and is not allocated dedicated threads or empty Regions.
- Connection scheduling and dehydration: implements per-core pinning and lock-free network event loops using [hio](https://crates.io/crates/hio). Idle connection state can be dehydrated and parked to keep the memory floor under control.
- Four-level timeout governance: the smallest nonzero value across the tenant, database, user, and session levels is used as the timeout limit, providing uniform constraints on slow queries and long-running transactions.
- Usage metering and cost allocation: provides real-time statistics on reads and writes, compute, and storage usage by tenant, database, and user, making it easy to build a multi-tenant billing system.

## Massive-Scale Containers and Chinese Word Segmentation

- Storage for hundreds of millions of containers: Hash, Set, ZSet, List, Stream, and Bitmap containers in Valkey (Redis) are split into versioned subkeys and stored in TiKV. Large containers are deleted through version switching combined with asynchronous background cleanup, while wakeups for blocking queues are driven by change streams and inter-core notifications.
- Chinese word segmentation and full-text search: SQL full-text search and Valkey Search both use [mcut](https://crates.io/crates/mcut) for Chinese word segmentation and [lexf](https://crates.io/crates/lexf) for word-form normalization to build inverted indexes.

## Module Structure

| Directory | Responsibilities |
| --- | --- |
| `core/` | Protocol-agnostic types, arithmetic coding, tuple serialization, and vectorized expression evaluation |
| `codec/` | Binary encoding and code generation tools |
| `kv/` | TiKV gRPC transport layer, flow control, Keyspace handles, and transaction coordination |
| `engine/` | Catalog metadata, AutoID, indexes, transactional storage, online DDL, partitioning, and full-text search |
| `pg/` | PostgreSQL wire protocol, network ingress, SPI, logical replication, and server |
| `sql/` | SQL parsing, optimizer, execution plan generation, system views, procedural languages, and triggers |
| `plugin/` | Built-in extension plugins and PG C ABI compatibility adapters |
| `app/` | Embedded runtime, service daemon, and command-line tools |
| `tests/` | Core compatibility evaluations and end-to-end validation test cases |

## Quick Start with Containers

Clone the standalone [AnyDB container deployment repository](https://github.com/anydb-run/docker) to spin up a demo cluster or a local development environment with a built-in console in one click:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal demo cluster (data is persisted at ./data/pd and ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Or start a local development environment in one click, with a passwordless pgAdmin console
cd dev && ./up.js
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
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace name.
- `auto_create_keyspace`: whether to automatically create the Keyspace through PD if it is missing.
- `worker_core_cnt`: number of worker cores. One additional infrastructure core is automatically allocated for CDC and GC.
- `plain_listen`: listening address for plaintext services.
- `admin_listen`: listening address for the administration interface and monitoring metrics.
- `default_tenant_timeout`: default timeout template for newly created tenants, in milliseconds (`0` means no limit).
- `tls_mode`: transport security mode; supports `disabled`, `allow`, and `require`.
- `tikv.pd_endpoint_li`: comma-separated list of PD node addresses.

See [bench](https://atomgit.com/anydb/bench) for performance stress tests and comparative results.
