<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Click to try AnyDB distributed database" />
    </picture>
  </a>
</p>

# AnyDB

In the age of artificial intelligence, the primary users of databases are shifting from humans to intelligent agents.

A single conversation, task, or app generation creates a database anytime, anywhere—and they keep growing.

This new model of infinite databases directly breaks through traditional database architectures:

- An overwhelming volume of micro-databases:

  Traditional databases allocate processes, shared memory, and connection pools per instance, consuming significant memory even when idle.

  Staring down an unbounded sea of micro-databases—spun up on a whim, then left dormant for months—conventional hardware simply cannot keep up.

- High operational complexity:

  As development costs continue to drop, "building a website with a single sentence" has become the norm.

  Setting up environments and configuring secrets for agents is becoming a new operational cost.

  Databases, object storage, domain names, certificates, email services, scheduled tasks, and so on, and so on.

  Multiple services each operating independently drive up maintenance costs.

- Limited scalability:

  Solutions like [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), built on SQLite and object storage, are lightweight to start with but cap each database at 10 GB, with writes constrained by single-point serialization.

  Once an app created on a whim sees a traffic spike and data surge, it quickly hits the architectural ceiling on capacity and throughput.

A new era demands a new architecture.

AnyDB was built for exactly this. From the ground up in Rust, it is a full-stack foundation engineered to support infinite databases in the age of artificial intelligence.

AnyDB = Object Storage + Database + Serverless Function Runtime + Scheduled Tasks + Email Server + Automated Certificate Management + Domain Name Resolution + …

## Architectural Advantages

### Infinite Databases, Infinite Tables

In a traditional database, every new database or table requires a fresh directory and several physical files on the filesystem, copies of system catalogs, and consumes several megabytes of disk along with a non-trivial share of memory and file descriptors. Push past ten thousand and the node starts to buckle.

In AnyDB, every organization, database, and table is nothing more than a lightweight numeric prefix in a unified key space—no physical files are created, and no dedicated process or fixed memory pool is allocated.

Creating a new empty organization or database adds roughly 1 KB of metadata on disk; a new empty table adds just a few hundred bytes.

Data and metadata are loaded on demand and automatically evicted when idle: even if the cluster is sitting on millions of databases and tables created by AI agents and left dormant for long stretches, memory overhead is near zero when there are no requests, and responses are instant the moment one arrives.

### A Single Foundation Covers the Full Stack, Reducing Operational Costs

One image has built-in full-stack web backend components, enabled on demand:

- Distributed relational database (PostgreSQL-compatible, with built-in vector and full-text search)
- Valkey key-value read/write, Lua scripts, and read-only replicas
- S3-compatible object storage
- Serverless function runtime
- Distributed scheduled tasks
- Mail server
- Automated certificate provisioning
- Authoritative DNS resolution

Manage permissions, quotas, and reclamation for all services in a unified way around a single organization.

Collapsing the serverless function runtime, database engine, and object storage into a single process eliminates cross-service communication overhead entirely, yielding a significant performance boost:

- Eliminating multi-hop network and gateway overhead:

  In a traditional cloud architecture, a function querying the database must traverse the network, perform a TLS handshake, and go through a connection-pool proxy (typically 1–5 ms within the same data center, often 10–30 ms across regions or through an HTTP gateway); reading from or writing to cloud object storage adds HTTPS, signature authentication, and gateway forwarding on top (10–50 ms per call, with tail latencies regularly reaching 50–150 ms).

  A single business request that involves a few database queries and one or two file reads or writes can burn tens to hundreds of milliseconds on cross-service network round trips alone.

- In-process direct connection greatly reduces latency:

  AnyDB integrates its embedded `workerd` function runtime, database engine, and object storage within a single process, all sharing the same `hio` event loop. Functions accessing the local node's database, object storage, and event triggers go directly over in-process channels—zero HTTP, zero additional TLS handshake, zero external gateway forwarding.

  Single database queries and object reads/writes on the local node drop to the 0.1–0.5 ms range (cross-node within the cluster over private-network QUIC direct connection stays at 0.5–2 ms).

  Compared with traditional multi-service assembled architectures, per-operation storage and database-query communication latency can be reduced by 10 to 50 times; for typical APIs and agent tasks that sequentially query databases, read/write files, and trigger callbacks within a single request, overall response speed can usually improve by 5 to 20 times, and long-tail latency under high concurrency is also greatly reduced.

### Significant Reduction in Storage Costs

- Object Storage: Erasure Coding plus Layered Transparent Compression

  Where a traditional three-replica scheme consumes 3× disk space, erasure coding requires only 1.5× (small clusters: `2+1`, `4+2`) or even 1.25× (large clusters: `8+2`, `16+4`)—saving 50% to 58%+ of space on redundancy alone.

  Stacking on layered transparent compression via pure-Rust `mzstd` and LZ4 typically shaves another 50% to 75% off log, JSON, and text objects (already-compressed audio, video, and images are automatically skipped to avoid wasted CPU).

- Relational Database: Massive Cost Reduction vs. Traditional PostgreSQL Three-Replica Setups

  A conventional highly available PostgreSQL deployment typically runs one primary and two replicas—table data, indexes, and WAL logs all stored in three full copies.

  Meanwhile, PostgreSQL by default only triggers single-value compression (TOAST, using `pglz` or `lz4`) on fields exceeding 2 KB; most small rows, short text, and index pages in typical business tables go uncompressed.

  AnyDB compresses table and index data blocks as a whole in layers (LZ4 for the hot tier, `mzstd` with shared-dictionary support for the warm/cold tiers offering higher compression ratios), then writes them to disk using erasure coding (1.5× or 1.25× redundancy). Background compaction is reduced to a single pass.

  Combining compression and erasure coding: even when the workload is dominated by large text (where PostgreSQL has already triggered TOAST compression), total disk usage is typically only one-third to one-fifth of a traditional three-replica setup; for workloads dominated by small rows and multiple indexes, disk usage can be cut to one-fifth or even one-tenth.

### Breaking Single-Database Limits with Smooth Horizontal Scaling

- Extremely lightweight start; no database migration during traffic spikes:

  AnyDB's storage layer is natively built on distributed sharding.

  Micro-databases created on the fly automatically scale across shards and nodes when traffic spikes, completed online without downtime.

- Stateless compute tier:

  All persistent data lives in the object storage layer; compute nodes keep only disposable local acceleration caches.

  Compute nodes can be added or removed at any time based on traffic. After a node goes down, once its lease expires (default 15 seconds, configurable), another node automatically takes over, with zero loss of committed transactions.

- Hot scaling supported:

  Storage nodes and storage pools support online expansion; reads and writes continue as usual during expansion, and old data remains in place.

  For example, you might start with 3 machines in a `2+1` storage pool. As data grows and you add new machines, you can directly mount a new pool at a more space-efficient `8+2` ratio; simply raise the new pool's weight and new data will automatically flow to it.

  When an old pool needs to be deactivated, lower its weight to 0 to enter the `Draining` state and stop accepting new writes; existing data remains readable as usual as long as at least `K` shard copies are alive. Cross-pool automatic data migration has not yet been integrated into the server.

- Decoupling background merging from online queries:

  Disk-intensive data compaction and garbage collection can be offloaded to dedicated low-cost machines running asynchronously, so they do not compete with online queries for CPU or disk I/O bandwidth—keeping tail latency stable under high concurrency.

### Custom Runtime and Connection Dormancy

- Custom-built asynchronous runtime and network library:

  The foundation is built on [hio](https://atomgit.com/anydb/hio), a custom library covering the full stack of asynchronous scheduling, file I/O, and TCP, UDP, TLS, HTTP, and QUIC networking. On Linux, `io_uring` is enabled by default with automatic `epoll` fallback.

  A per-core single-threaded architecture is used: worker threads are pinned one-to-one to CPU cores, each core owns a dedicated event loop and memory pool, eliminating cross-core lock contention and context switches on hot paths.

  In a comparison across 11 real machines on different platforms and 103 benchmark scenarios, it achieved an average ×1.4 speedup over mainstream Rust async runtimes.

- Massive idle connections consume almost no memory:

  In Linux benchmarks, 20,000 idle TCP connections consume only 311.2 KiB of heap memory—roughly 15 bytes per connection.

  When connections are idle, the system releases read/write caches and execution contexts, retaining only a minimal marker to continue listening on the port.

  For connections that have been silent for an extended period, session state is further consolidated and packed; freed physical memory is periodically reclaimed and returned to the OS.

  The instant a client sends a new request, the system wakes and restores the session in a blink—completely transparent to the application.

## Quick Start

Spin up a single-node instance with a persistent volume using a single Docker command (replace the password with your own):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

The mapped local ports are used as follows:

- `127.0.0.1:5432`: PostgreSQL protocol entry point, compatible with `psql` and standard drivers; default user and database are both `anydb`.
- `127.0.0.1:6379`: Valkey protocol entry point (compatible with Redis clients), authenticated by tenant resource ID and token.
- `127.0.0.1:9000`: S3-compatible object storage HTTP gateway, with SigV4 signature verification enabled by default.
- `127.0.0.1:9187`: operations management and monitoring entry point, providing `/livez`, `/healthz` probes, `/metrics` metrics, and management APIs.

For local development, health checks, and Compose-based orchestration, see [Development Environment](./deploy/dev.md); for bare-metal binary installation and high-availability cluster deployment, see [Production Cluster](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` is only used to set the default PostgreSQL password; S3 access keys must be obtained via [Initialization and Credential Management](./deploy/init.md), and Valkey resources and tokens must be provisioned in PostgreSQL according to [Valkey Provisioning and Authorization](./valkey/provision.md).

## Documentation Navigation

- [Architecture Overview](./arch/overview.md): Full-stack layering, multi-tenant governance, and cross-layer in-process integration mechanisms.
- [Object Storage Layer](./arch/storage.md): S3 protocol compatibility, erasure coding, tiered compression, hot scaling, consensus routing, and direct-to-disk writes.
- [Relational Database Layer](./arch/db.md): PostgreSQL compatibility, a key-value engine for object-oriented storage, two-level caching, stateless computation, and distributed transactions.
- [Function Runtime and Extension Services](./arch/runtime.md): Embedded `workerd` function runtime, distributed scheduled tasks, email, certificates, and domain name resolution.
- [Development Environment](./deploy/dev.md): Quick single-node startup with Docker, persistence verification, multi-organization management, and Compose orchestration.
- [Production Clusters](./deploy/cluster.md): Linux binary installation packages and systemd deployment, three-node high availability, and compute-storage-separated clusters.
- [Initialization and Credential Management](./deploy/init.md): Single-node passwords, full engine initialization (PostgreSQL and S3 keys), and root administrator recovery.
- [Control Plane Division of Labor and Tokens](./deploy/control.md): Division of responsibilities between the database and HTTP APIs, native role-based authorization, and a unified token model.
- [PostgreSQL Provisioning and Permissions](./pg/provision.md): Multi-organization and multi-database management, role-based authorization, and built-in extensions.
- [Valkey Provisioning and Authorization](./valkey/provision.md), including [Connection and Read/Write](./valkey/usage.md), [Execute Lua Scripts](./valkey/lua.md), [Read-Only Replicas](./valkey/replica.md), and [Usage Query](./valkey/metering.md).
- [Object Storage Provisioning and Deployment](./storage/provision.md): storage pools, access keys, client integration, online expansion, and [Failure Recovery](./storage/recovery.md).
- [Function Runtime Provisioning and Deployment](./fn/provision.md): Publishing functions, trigger invocations, and in-process binding.
- [Configuration File Reference](./deploy/config.md): Complete descriptions of `node.nt` and optional role-specific `.nt` files, as well as environment variables.
- [Domain Name Resolution](./dns/provision.md): Authoritative zones and records, and dynamic email record generation.
- [Certificate Automation](./cert/provision.md): Automatic ACME issuance and renewal, hot reloading, and multi-endpoint distribution.
- [Email Service](./mail/provision.md): Enabling email domains, DKIM, routing and forwarding, and sending accounts.

## Building from Source

If you need to reduce the binary size by including only specific roles or participate in kernel development, you can directly clone the open-source `anydb` repository to build it (install the Rust toolchain and [Bun](https://bun.sh) in advance):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Pull a locked version of the standalone workerd (required to resolve application workspace dependencies)
./sync.js

# Build the server (anydbd) and command-line tool (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

The default build includes PostgreSQL, Valkey, S3, object storage, distributed key-value, consensus, scheduled tasks, DNS resolution, and email capabilities, and depends only on the Rust toolchain. If you want to compile the serverless function runtime (`workerd`) in as well, install Bazel and enable the `worker_workerd` feature.

Examples of building individual role combinations:

```sh
# Build only the storage foundation (object, key-value, consensus, and compaction)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Build only the PostgreSQL and S3 gateway
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

If you want to contribute to development and run the test suite, execute `./init.sh` to install the shared development scripts, then run `./test.sh`. Before building, you can also use `./sync.js --dry-run` to prevalidate the workspace directory. For more information on workspace validation, module-specific testing, and offline builds, see [Single-Repository Build and Test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Related Repositories and Further Reading

- [Docker Hub official images](https://hub.docker.com/r/anydb/anydb): Prebuilt images for both Linux AMD64 and ARM64.
- [Container orchestration and one-click dev environment](https://github.com/anydb-run/docker): Single-node and dual-database development orchestration, a native PostgreSQL reference environment, and a web console.
- [Compatibility Test Suite](https://atomgit.com/anydb/compat): compatibility verification against real drivers and open-source applications.
- [Performance benchmarking workspace](https://atomgit.com/anydb/bench): YCSB, TPC-H, and object-storage mixed-workload benchmarks.
