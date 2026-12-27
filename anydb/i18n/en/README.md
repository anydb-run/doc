<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Click to try the AnyDB multi-protocol distributed database" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB is a multi-protocol database written entirely in Rust, built on a unified key-value storage interface, a single-core shared lock-free runtime, and a local high-density storage engine.

It integrates multiple protocols on a unified storage engine, multi-tenancy, and usage metering foundation, eliminating the need to maintain separate instances for different engines. It supports smooth scaling and dehydration suspension of millions of idle connections.

Beyond running as a standalone primary database, AnyDB can also be mounted directly as a replica of an existing PostgreSQL (PG) or Valkey (Redis) primary for off-site backup, read-only analytics offloading, and incremental migration. Equivalent capabilities for MariaDB and Oracle remain on the roadmap.

## Protocol Support

PostgreSQL and Valkey are enabled on the server by default and can be trimmed on demand via Cargo feature flags. MariaDB and Oracle are not part of the default feature set and must be explicitly enabled. Each protocol listens on its own port and isolates its dedicated data range through keyspace prefixes, allowing a single instance to host multiple workspaces without interference.

- PostgreSQL (`pg`, enabled by default, default port `5432`): PostgreSQL 19 protocol and bidirectional logical replication based on `pgoutput`.
- Valkey (`valkey`, enabled by default, default port `6379`): Valkey 9.2 protocol (RESP2 by default, upgraded to RESP3 via `HELLO 3`), Lua 5.1/functions (RESP2 by default, RESP3 enabled via `setresp(3)`), and `PSYNC2`/AOF replication.
- MariaDB (`mariadb`, disabled by default, roadmap, default port `3306`): MariaDB 13.2 protocol and bidirectional Binlog replication.
- Oracle (`oracle`, disabled by default, roadmap, default port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL)-based semantics, TNS protocol, and logical change streams.

End-to-end regression tests covering compatibility with core workflows of open-source applications and management tools; see [compat](https://atomgit.com/anydb/compat) for details.

## Replication & Off-Site Backup

By ingesting the native replication streams of each protocol, AnyDB can synchronize data as a replica without modifying existing primary databases or application code:

- Cross-datacenter disaster recovery backup: Subscribe to changes on upstream primary databases across data centers and persist them to the unified key-value store.
- Read-only and reporting offload: Handle read-only business queries, statistics exports, and backup pulls to reduce load on the source primary.
- Bidirectional loop prevention and phased cutover: Use transaction origin identifiers to prevent replication loops, supporting dual-write comparison and cutover drills during migration.

## Multi-Tenancy and Governance

- Organization and database isolation: Supports `u64` organization identifiers and `u64` database identifiers. An idle organization consumes approximately 1 KB of metadata and does not allocate dedicated threads or arenas.
- Connection scheduling and state dehydration: Per-core binding and lock-free network event loops are implemented via [hio](https://crates.io/crates/hio). Idle connection state can be dehydrated and suspended to keep the memory baseline within reasonable bounds.
- Four-level timeout governance: The smallest non-zero value across organization, database, user, and session levels serves as the timeout ceiling, imposing a uniform constraint on slow queries and long-running transactions.
- Usage metering and cost allocation: Read/write, compute, and storage usage are tracked in real time per organization, database, and user, facilitating multi-organization billing systems.

## Ultra-Large Containers & Chinese Word Segmentation

- Container storage at the scale of hundreds of millions: Hash, Set, ZSet, List, Stream, and Bitmap containers in Valkey (Redis) are decomposed into versioned sub-keys and stored in the key-value store. Large containers are deleted through version switching combined with asynchronous background cleanup, while blocking queue wakeups are driven by change streams and inter-core notifications.
- Chinese word segmentation and full-text search: Both SQL full-text search and Valkey Search use [mcut](https://crates.io/crates/mcut) for Chinese word segmentation and [lexf](https://crates.io/crates/lexf) for lemmatization to build inverted indexes.

## Roadmap: MariaDB & Oracle

The user-facing delivery scope for this phase includes PostgreSQL, Valkey, and shared infrastructure. The protocols, dialects, system views, replication, and compatibility suites for MariaDB and Oracle remain in the codebase and regression test gates but are not included in the default distribution:

- The default Cargo features for `app/srv` and `app/embed` include only `pg`, `valkey`, `builtin_all`, and `pg_abi`; building MariaDB or Oracle requires explicitly enabling the `mariadb` or `oracle` feature.
- Container and local development configurations default `mariadb.enabled` and `oracle.enabled` to `false`; dedicated integration profiles can re-enable them.
- Related task cards are located under `issue/next/`, grouped by categories such as compatibility suites, administration, replication, ecosystem applications, and performance. No parallel development tracks have been assigned to them on the current mainline.
- `./test.sh` and `./sh/clippy.sh` still use `--all-features`, so existing tests for both engines remain as regression test gates rather than current acceptance criteria.

To re-enable them, P0/P1 backlog items for PostgreSQL, Valkey, and shared infrastructure must first be completed, at least one reproducible real-application acceptance path must be provided, and it must be confirmed that they will not again contend for shared executors or protocol paths.

## Module Structure

- `core/`: Protocol-agnostic primitive types, arithmetic encoding, tuple serialization, full-text infrastructure, and vectorized expression evaluation.
- `net/`: Shared network primitives and listener assembly across protocols.
- `kv/`: Unified storage interface (`spi`), compact formats, local LSM engine, MVCC transactions, shard routing, RPC, and asynchronous compression.
- `engine/`: Catalog metadata, AutoID, indexes, transactional storage, online DDL, partitioning, full-text search, organization directory, usage metering, and change data capture.
- `sql/`: SQL dialects, intermediate representation, plan optimization, executor, virtual machine, and triggers.
- `db/pg/`: PostgreSQL protocol, parsing, binding, network access, engine, system views, and logical replication.
- `db/valkey/`: Valkey protocol, storage, server, replication, queues, Lua, JSON, and search.
- `db/mariadb/`, `db/oracle/`: MariaDB and Oracle protocol and implementations on the roadmap.
- `plugin/`: Built-in extension plugins and PG C ABI-compatible adapters.
- `app/`: Embedded runtime, service daemons, management interfaces, and command-line tools.
- `dev/`: Test stubs and development helper runtimes.
- `tests/`: Core compatibility evaluation and end-to-end verification test cases.

## Quick start with containers

Clone the standalone [AnyDB container deployment repository](https://github.com/anydb-run/docker) to spin up a local single-node or built-in console development environment with one command:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal single-node service (data persisted to ./data/anydb)
./up.js

# Or start a one-click local development environment that includes password-less pgAdmin 4, phpMyAdmin, and DbGate consoles
./dev.js
```

For networks in mainland China, you can use the AtomGit address `https://atomgit.com/anydb/docker.git` instead; for more information about configuration options and parameters, see [docker](https://atomgit.com/anydb/docker).

## Building and Running

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Run tests

Run `./test.sh` in the repository root to enable all features, run regular tests, and summarize failures. During development, use `-p` to select packages and `--test` to select test groups, avoiding compiling unrelated tests. You can append a test case name fragment at the end.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey's permission, command, network, pipeline, and storage test cases are under `access`, `command`, `network`, `pipeline`, and `storage`, respectively. Put new test cases in the corresponding directory and register the module in `main.rs`. Tests that require an independent global allocator must be compiled separately.

The management interface has its own workspace; run `./app/admin/test.sh` to verify local permissions and usage read/write. Adding `--all` also verifies actual database creation, compute groups, and metering workflows, but you must first build `anydbd`.

### Configuration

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
```

- `keyspace_prefix`: Keyspace prefix shared across engines.
- `node_id`: Globally unique node identifier.
- `auto_create_keyspace`: Whether to automatically create the keyspace if it does not exist.
- `worker_core_cnt`: The number of worker cores. The system automatically allocates an additional infrastructure core for CDC and GC.
- `admin_listen`: The listen address for the management interface and monitoring metrics.
- `default_org_timeout`: The default timeout template for newly created organizations, in milliseconds (`0` means unlimited).
- `tls_mode`: The transport security mode; supports `disabled`, `allow`, and `require`, and the latter two require both `tls_cert` and `tls_key` to be configured.
- `pg`, `mariadb`, `oracle`, `valkey`: Independent configuration sections for each engine; `enabled` controls whether the listener is enabled, and `plain_listen` configures the plaintext listen address.
- `valkey.inline_value_max_byte`: The maximum size for inlining values; values exceeding this limit go to the chunked path.

## Precompiled Releases and Cross-Platform Builds

Whenever a `pg-v*` tag is pushed, the workflow concurrently builds release packages for six targets across Linux, macOS, and Windows (MSVC) in a Linux container (`anydb.pg-<os>-<arch>.tar.zst` and `SHA256SUMS.txt`) and publishes them to GitHub Releases.

Local dry-run build, verification, and one-click release process:

```bash
# Cross-compile and verify all targets locally with Docker (uses the ci/env/local.env mirror source by default)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Preview or execute one-click release (update VERSION, commit, tag, and push to GitHub via SSH)
./dist.js --dry-run
./dist.js
```

For layered environment variables (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), scheduled image updates, and workflow script documentation, see [Cross-Platform Release and Continuous Integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

For performance stress test and comparison results, see [bench](https://atomgit.com/anydb/bench).
