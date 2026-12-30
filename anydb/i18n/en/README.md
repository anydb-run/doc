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

  Faced with an endless stream of micro-databases that are created on the fly and sit dormant for long periods, neither hardware nor billing math works out.

- High operational complexity:

  As development costs continue to drop, "building a website with a single sentence" has become the norm.

  Setting up environments and configuring secrets for agents is becoming a new operational cost.

  Databases, object storage, domain names, certificates, email services, scheduled tasks, and so on, and so on.

  Multiple services each operating independently drive up maintenance costs.

- Limited scalability:

  Solutions like [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), built on SQLite and object storage, are lightweight to start with but cap each database at 10 GB, with writes constrained by single-point serialization.

  Once an app created on a whim sees a traffic spike and data surge, it quickly hits the architectural ceiling on capacity and throughput.

A new era demands a new architecture.

AnyDB was built for this, constructed from scratch in Rust.

## Technical Architecture

AnyDB = Object Storage + Database + Serverless Function Runtime + Scheduled Tasks + Email Server + Automated Certificate Management + Domain Name Resolution + …

### Object Storage Layer

The object storage layer is the persistent foundation of the entire system. It uses a peer-to-peer node design that reaches consensus without external services, stores data via erasure coding and hierarchical transparent compression, and supports online hot expansion without service interruption.

#### S3 Protocol Compatibility

- Standard interfaces, ready out of the box:

  Natively compatible with the S3 protocol, supporting signature-based authentication, multipart uploads, versioning, server-side encryption, access policies, CORS configuration, and automatic lifecycle-based expiration and cleanup.

  Existing S3 clients and tools in various languages can connect directly without modification.

- Unified optimization for objects of all sizes:

  Small objects are automatically batched and merged before writing to prevent the index from being overwhelmed by a flood of small files. Large objects use streaming reads and writes, avoiding caching entire files in memory.

  Bucket and object metadata are shared with the distributed key-value layer, while actual data blocks are written directly to the object storage layer.

#### Erasure Code Storage

- Flexible configuration based on cluster size:

  Erasure codes split a piece of data into `K` data blocks and compute `M` parity blocks, yielding `K+M` shards in total, distributed across different nodes or disks.

  Whether the damaged shards are data blocks or parity blocks, as long as no more than `M` are lost simultaneously, the original data can be fully reconstructed from any remaining `K` shards.

  For example, `2+1` (3 shards total): losing any 1 shard allows recovery from the remaining 2. `4+2` (6 shards total): losing any 2 simultaneously still allows full recovery.

  Single-node defaults to direct write (`1+0`) with zero additional redundancy.

  The more nodes in a cluster, the more data blocks can share parity overhead, reducing the cost per unit of effective storage.

  A small 3-node cluster can use `2+1`, requiring only 1.5× the space and saving 50% of disk compared to three replicas. Clusters with 6 or more disks can use `4+2`, tolerating two simultaneous disk failures within the same 1.5× space. Large clusters with 10 or more disks can use `8+2` or `16+4`, requiring just 1.25× the space and saving over 58% of disk compared to three replicas.

- Slow-disk skipping and concurrent reads:

  The system continuously monitors the health of each disk and automatically skips slow or faulty ones.

  During reads, multiple disks are accessed concurrently. As soon as `K` shards are gathered, the complete data is reconstructed immediately, so a single slow disk does not delay overall response.

- Background self-healing and automatic yielding:

  Background processes periodically inspect and repair damaged or missing data shards.

  When high online read/write activity is detected, self-healing tasks automatically slow down to yield priority, without competing for business bandwidth.

#### Hierarchical Transparent Compression

- Hot/cold tier compression:

  The underlying layer integrates `mzstd` (Zstandard) and LZ4, both implemented in pure Rust.

  Hot data uses fast compression to minimize latency, while warm and cold data use high-compression-ratio `mzstd` with shared dictionaries. For common data types such as database records, JSON, logs, and text, this typically saves an additional 50% to 75% of space.

- Automatic skipping of incompressible data:

  It automatically identifies already compressed formats such as JPEG, PNG, WebP, MP4, and GZIP, as well as encrypted high-entropy data, and writes them directly to disk without compression to avoid wasting CPU cycles. Data with minimal compression gains is also stored in its original form.

- Stacked cost reduction:

  Combining erasure coding with transparent compression, disk usage for common text and structured data is typically reduced to one-fourth to one-eighth of what traditional uncompressed three-replica solutions require.

#### Online Hot Expansion and Graceful Decommissioning

- Online upgrades for new pools (e.g., `2+1` to `8+2`):

  The on-disk `K+M` layout of existing storage pools is locked in place, so expansion does not require tearing down old disks and recalculating data.

  After expanding from a smaller scale, simply configure the new machines into a new pool using a more space-efficient wide ratio (such as `8+2`). Once the system pre-checks confirm that all new nodes are online, the disk count matches, and there are no address conflicts, the pool is brought online atomically—no service interruption required.

  Each node continuously monitors cluster topology changes in the background. When nodes are added, removed, or have their addresses changed, connections are automatically hot-refreshed without requiring service restarts.

- Directing new data by weight:

  Each pool can independently adjust its write weight. After a new pool comes online, increasing its weight automatically directs new data to the more space-efficient pool, while old data remains in the original pool for normal reads.

- Rate-limited draining and safe retirement of old pools:

  To retire an old `2+1` pool or decommission old machines, set the old pool's weight to 0 to enter a draining state.

  The background process rate-limits migration of old data to the new pool, supporting resumable transfers and content verification. After switching the index, the old data is deleted. Concurrent writes are automatically avoided, and once migration is complete, the old pool can be safely retired or the old machines reclaimed.

#### Consensus Protocol and Consistent Routing

- QuePaxa Witness Consensus:

  Based on the in-house [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), it manages cluster membership, shard ownership, and primary-replica failover without relying on a separate metadata cluster.

  Under normal conditions, a single network round trip is sufficient to confirm a commit. In the event of network jitter or node failures, it automatically converges to avoid split-brain scenarios.

- MementoHash Consistent Routing:

  Based on [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), it evenly maps shards to nodes without maintaining a cumbersome virtual node ring.

  When nodes are added or taken offline, only a small affected portion of data is migrated, preventing a cluster-wide data reshuffle during expansion.

#### Local Directories and Raw Disk Direct Writes on Linux

For development and lightweight deployments, it reads from and writes to local directories directly, ready to use out of the box.

Linux production clusters can directly take over raw disks, bypassing the file system to reduce overhead.

### Relational Database Layer

Built on top of the object storage layer, a distributed relational database with native PostgreSQL compatibility, balancing lightweight single-node operation with horizontal scalability.

#### PostgreSQL Compatibility

- Native protocol and ecosystem compatibility:

  Natively compatible with the PostgreSQL wire protocol; connect seamlessly using `psql` and existing drivers for various languages, with no need to rewrite business code.

  Supports full transactions, query optimization, online schema changes, and logical replication. Besides running as a standalone primary, it can also subscribe to existing PostgreSQL logical replication streams for backups, read-only offloading, or smooth migrations.

- Ready-to-use built-in plugins:

  We have rewritten the following commonly used PostgreSQL plugins in Rust, embedding them directly into the engine. No external shared libraries are required; simply run `CREATE EXTENSION` to enable them:

  - [pgvector](https://github.com/pgvector/pgvector): Vector storage and similarity search for agent memory and semantic search.
  - [pg_cron](https://github.com/citusdata/pg_cron): Built-in database scheduler that executes SQL on a schedule using standard Cron syntax.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigram-based text fuzzy matching and similarity search.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Common cryptographic functions, including hashing, encryption, and password digests.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generates universally unique identifiers (UUIDs) in multiple standard formats.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Case-insensitive string type, commonly used for email addresses and usernames.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Strips diacritics from multilingual characters to facilitate unified search.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Computes string edit distance and phonetic similarity.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Stores lightweight key-value pair collections within a single column.

  In addition, the engine natively supports Chinese and multilingual full-text search, while also providing a native C extension compatibility layer for loading external PostgreSQL plugins on demand.

#### Key-Value Engine Built on Object Storage

- A distributed engine designed for object storage (see [SlateDB](https://github.com/slatedb/slatedb)):

  Traditional databases write tables and indexes as a collection of local files, constrained by single-node capacity and file handle limits.

  Drawing on the approach of [SlateDB](https://github.com/slatedb/slatedb), AnyDB builds a distributed LSM engine directly on top of the object storage layer: writes first go to the write-ahead log, and after data is flushed, they form immutable, sorted data files and version manifests, all residing in object storage.

  Compared to traditional three-replica distributed databases (where data is stored in three copies, each performing redundant merging), placing data directly on object storage inherently benefits from erasure coding and transparent compression, reducing disk usage by more than half, and eliminating the extra write and compute waste caused by redundant multi-replica merging.

  Background data file compaction and garbage collection need to run only once and can be offloaded to a separate `anydb-compactd` process deployed on inexpensive machines for asynchronous completion, without competing for CPU or disk bandwidth with online queries.

- Fusion of object storage and the database engine eliminates remote call overhead:

  Common "database plus cloud object storage" solutions in the market route every log flush or cold data retrieval through HTTPS calls to an external S3 service, involving DNS resolution, TLS handshake, signature authentication, and gateway forwarding. A single request typically takes 10 to 50 ms, with tail latencies often exceeding 50 to 150 ms. High-frequency writes also generate substantial API call charges.

  AnyDB integrates object storage and the database engine into a single system, completely bypassing the external S3 gateway:

  On a single node or a compute-storage hybrid node, the database engine calls the object storage layer directly within the same process, incurring zero network serialization overhead and using local NVMe reads and writes. A single round trip is in the 0.1 to 0.5 ms range.

  In a multi-node cluster, even for cross-machine reads and writes, nodes communicate directly over lightweight QUIC binary long-lived connections (default unencrypted direct transfer with CRC32C checksums on the internal network; optional mutual TLS encryption and authentication for public-network traffic). Round-trip times within a LAN are typically 0.5 to 2 ms.

  Overall, compared to architectures relying on external cloud object storage, AnyDB typically reduces latency by 10 to 50 times on the two core paths—synchronous transaction log flushing and cold query retrieval—dropping from tens of milliseconds to sub-millisecond or 1 to 2 ms, while completely eliminating per-request charges for external object storage.

  In 8-core YCSB benchmarks, the median end-to-end SQL point-query latency was approximately 0.13 ms, and the median latency under mixed read-write workloads was about 0.86 ms, with overall response times approaching those of a local database.

#### Two-Tier Hybrid Cache and On-Demand Cold Reads

- Two-tier hybrid cache combining memory and local disk (see [foyer](https://github.com/foyer-rs/foyer)):

  To combine the low cost and virtually unlimited capacity of object storage with the low latency of a local database, the engine implements a per-core, lock-free two-tier hybrid cache inspired by [foyer](https://github.com/foyer-rs/foyer).

  The first tier uses an in-memory `S3-FIFO` cache, and the second tier uses a local NVMe SSD cache. A frequency filter ensures that only frequently accessed hot data blocks are persisted to disk, preventing occasional large table scans from flushing the hot cache.

  Concurrent miss requests for the same data block are automatically coalesced and deduplicated, preventing cache stampedes triggered by hot key expiration.

- Fine-grained on-demand cold reads:

  When a cold query misses the cache, there is no need to download the entire data file.

  Point queries fetch data in precise 16 KB chunks by default (adjustable from 4 KB to 64 KB). When reading the tail of a cold file for the first time, the index and bloom filter are fetched together in a single 64 KB merge.

  Range scans automatically merge adjacent blocks into contiguous reads of up to 1 MB, balancing cold-start latency with sequential throughput.

#### Stateless Computation and Durability Guarantees

- The compute layer is stateless, allowing scaling up or down at any time with no burden from node failures:

  The SQL gateway, responsible for connections and query execution, is completely stateless and stores no persistent data locally, enabling nodes to be added or removed at any time based on traffic.

  The key-value compute nodes handling shard reads and writes likewise do not rely on local disks to store authoritative data: in-memory write buffers and two-level caches are merely accelerator layers that can be discarded at any time; nodes serve shards solely through lease-based exclusive ownership.

  If any compute node loses power unexpectedly, is killed, or is taken offline, no manual rescue or local-disk copying is needed.

  After the old node's lease expires (default: 15 seconds, configurable as needed) or it voluntarily hands over, other nodes in the cluster automatically take over the shard: they first atomically increment the epoch at the object storage layer to erect a barrier, rejecting any delayed writes that may linger from the old node and preventing split-brain; they then read the latest manifest from object storage and replay unflushed logs to quickly restore service.

- Durability Guarantees (zero loss of committed transactions):

  All transaction commits in the relational database—whether single-shard or cross-shard—are forced through the synchronous group-commit path: the pre-write logs of multiple concurrent transactions are batched together, and the client is not returned a commit success until the data has been persisted to the object storage layer and an acknowledgment is received.

  In a multi-node cluster, logs are redundantly persisted across multiple machines at the underlying layer; as long as the client receives a successful `COMMIT`, even if the compute node loses power the very next millisecond, committed data will never be lost (zero data loss), while uncommitted transactions are automatically rolled back after recovery.

  The underlying key-value engine also retains an optional asynchronous batch-persistence mode, available on demand for cache-like scenarios that can tolerate data loss within extremely short windows and prioritize maximum throughput, while standard SQL transactions strictly guarantee synchronous persistence by default.

#### Distributed Transaction Implementation

- Decentralized Timekeeping and Multi-Version Snapshots:

  AnyDB does not depend on a standalone centralized timekeeping server, avoiding both a central single point of failure and the extra round-trip of fetching timestamps across nodes.

  Each node uses a hybrid logical clock (HLC) to generate globally monotonically increasing version timestamps. All data is stored in multiple versions by key plus timestamp; read requests directly access the corresponding snapshot version, and reads and writes do not block each other.

- Local Write Buffers and Lightweight Savepoints:

  Modifications made during transaction execution are first buffered in a local overlay layer, keeping the underlying storage uncontaminated before commit.

  Nested `SAVEPOINT`s and partial rollbacks undo only the keys modified by the subtransaction itself; the overhead is proportional to the subtransaction's change volume, making this well suited to complex business logic and exception handling.

- Zero-Coordination Fast Path for Single-Shard Transactions:

  The vast majority of single-database or single-shard transactions do not need to invoke the complex two-phase commit protocol.

  At commit time, if all modifications fall within the same shard, the engine serially verifies write conflicts and preconditions within that shard; a single synchronous group commit writes to the log and takes effect atomically, with no extra transaction-state records and no cross-node coordination overhead.

- Two-Phase Commit on Demand for Cross-Shard Transactions:

  When a transaction modifies multiple shards simultaneously, it automatically escalates to two-phase commit with the primary key as the single atomic commit point:

  Phase 1 (Prepare): Intent locks (recording the primary key's location and expiration time) and pending records are concurrently written and synchronously persisted across all participating shards. If any shard detects a conflict, the operation is immediately aborted and intent locks are cleaned up.

  Phase 2 (Primary-Key Atomic Commit): The committed status and commit timestamp are written to the shard containing the primary key and synchronously persisted. Once this step succeeds, the entire distributed transaction is declared atomically effective. Even if the coordinator node crashes at this point, subsequent requests that encounter lingering intent locks will automatically query the primary key's status to advance the commit or clean up expired locks.

  Phase 3 (Non-Primary Shard Effectuation): Intent locks in the remaining participating shards are concurrently converted into formal data versions, and lock records are cleaned up.

- Full Isolation Levels and Pessimistic Row Locks:

  It natively supports the PostgreSQL-standard `READ COMMITTED` (default—each statement reads the latest committed snapshot), `REPEATABLE READ` (transaction-level snapshot isolation), and distributed `SERIALIZABLE` (validating the read set and predicate epoch at commit to prevent write skew).

  It also supports `SELECT ... FOR UPDATE` and `FOR SHARE` pessimistic row locks. Updates to hot rows under high contention are queued directly for locking, avoiding busy-waiting from optimistic retries.

#### Infinite Databases and Infinite Tables

In native PostgreSQL, creating each database or table requires a new directory, multiple physical files, and copies of system catalogs on the filesystem, consuming several megabytes of disk space as well as significant resident memory and file descriptors. Tens of thousands of such creations can overwhelm a node.

In AnyDB, each organization, database, and table is merely a lightweight numbered prefix within a unified, ordered key space. All row data, indexes, and system catalogs are stored using a unified key-value encoding.

Creating databases and tables does not create physical files or allocate dedicated processes or fixed memory pools: creating an empty organization or database adds only about 1 KB of metadata to disk; creating an empty table adds just a few hundred bytes of table-structure metadata.

Runtime metadata and data blocks are loaded on demand and automatically evicted when idle. Even if millions of databases and tables created by agents sit dormant in the cluster for long periods, memory overhead is near zero when no requests arrive, responses are immediate when they do, and during traffic surges the same underlying sharding mechanism scales horizontally automatically.

#### Future Plans

Subsequent enhancements will extend the same foundation to support Valkey, MariaDB, and Oracle protocols.

This is not simply about cramming multiple databases into a single process; it stems from the decoupled design at the core:

- Protocol Decoupled from Storage and Execution:

  Object storage, distributed-transaction key-value services, indexes, full-text search, and the generic SQL query planner and executor are all decoupled from any specific database wire protocol.

  To add a new database protocol, you only need to implement the corresponding network protocol and syntax-dialect adaptation, directly reusing the proven storage and execution engine.

- Unified Multi-Tenancy and Key-Space Isolation:

  Network listening, organization isolation, permission validation, and real-time usage metering were abstracted by engine type from the design outset; different protocols store data under independent key-space prefixes without interfering with one another.

  When multiple database protocols are enabled in the future, only a single storage cluster and operations system will need to be maintained, with no need to deploy and back up separately for each database.

### Serverless Function Runtime Layer

It integrates Cloudflare's open-source engine [workerd](https://github.com/cloudflare/workerd) as a serverless function runtime, supporting direct execution of JavaScript and WebAssembly code so that agents and developers can deploy business logic right next to the data.

- In-Process Direct Access to Databases, Object Storage, and Email:

  Functions run within AnyDB's unified service framework and can directly access their organization's database (read-only or read-write), object storage buckets, and email-sending capabilities through built-in bindings.

  Business code no longer needs to assemble external connection strings or juggle a host of third-party API keys, and the extra latency of crossing external network gateways is eliminated.

  It also provides cryptographic key management, standard `fetch` requests, and outbound network policy controls.

- Atomic Deployment and Transaction-Driven Event Triggers:

  Code packages are atomically published and switched via version manifests, with associated scheduled-task configurations synchronized automatically at deployment time.

  A built-in event-triggering mechanism based on a database transaction outbox: while business code writes to the database, trigger events are registered within the same transaction, ensuring strict consistency between data commits and function invocations. Delivery failures are retried automatically with exponential backoff.

- Multi-Tenant Isolation and Resource Guardrails:

  Runs in an isolated V8 sandbox, limits the number of concurrent instances per core, and enforces per-instance memory (default 64 MB) and per-execution timeout (default 30 seconds) to prevent misbehaving scripts from bringing down a node.

### Scheduled Tasks Layer

A unified scheduling layer built on top of a distributed key-value foundation. A single engine covers both periodic database tasks and timed wake-ups of serverless functions, eliminating the need to deploy a separate external scheduler.

- Compatible with `pg_cron` and cross-service scheduling:

  Natively compatible with `pg_cron` 1.6 inside the database; periodic and one-time scheduled tasks can be managed with standard SQL, and execution history is queryable.

  The same scheduling engine can also trigger serverless functions or event streams on a schedule, making it suitable for periodic data cleanup, scheduled report aggregation, and timed agent wake-ups.

- Distributed duplicate-prevention and self-healing:

  Scheduling state is persisted across distributed key-value shards; execution is claimed using shard epoch barriers and task leases (default 30 seconds).

  Each due task is claimed exactly once at a given moment only by the legitimate primary node. If the executing node crashes mid-flight, other nodes automatically take over after the lease expires, ensuring no missed runs and no duplicates.

- Event-driven wake-up and concurrency control:

  The scheduling loop sleeps and wakes precisely at the earliest due time, responding instantly to new task writes or shard switches to avoid CPU waste from high-frequency empty polling. It also caps the maximum concurrency per machine to prevent a burst of triggers from overwhelming downstream services.

### Email, Certificates, and Domain Name Resolution

Designed for the "launch a complete website in one sentence" scenario; enable on demand to complete the networking and communication infrastructure commonly needed by website back ends, all sharing the same storage and multi-tenant permission system:

- Email service: enable inbound mail reception and outbound mail sending on demand, with support for coordinating with serverless functions to process email.
- Automated certificate provisioning: centrally validate, store, and distribute TLS certificates for domain names, simplifying multi-domain HTTPS operations.
- Authoritative DNS: built-in UDP/TCP authoritative name resolution service, completing site hosting in one platform when combined with the database and object storage.

### Multi-Tenant Governance Layer

A unified multi-tenant mechanism spans all protocols, enabling a large number of organizations to securely share the same cluster.

- Lightweight isolation:

  Data spaces and permissions are isolated by organization and database; idle organizations consume virtually no resident threads or memory.

- Timeouts and quotas:

  Supports four-level timeout limits across organizations, databases, roles, and sessions, with unified enforcement of resource quotas for both PostgreSQL and S3.

- Real-time metering:

  Continuously tracks compute, read/write, and storage usage by organization, making it easy to plug directly into billing and cost allocation.

### How the Layers Integrate

Layering does not mean multiple micro-services forwarding requests back and forth. AnyDB integrates all capabilities into a single whole through two mechanisms.

- In-process direct calls and transparent cross-node switching:

  In a single-machine deployment, all layers call each other directly within the same process, with no network serialization overhead.

  Once scaled across multiple machines, the same interface automatically switches to inter-node QUIC calls (intranet traffic defaults to unencrypted + CRC32C checksum to reduce overhead; cross-public-network traffic enables mutual TLS encryption and authentication), with upper-layer logic remaining unchanged.

- On-demand module trimming and directory-based role orchestration:

  The server supports compile-time module trimming; at runtime, simply place the corresponding `.nt` file in the configuration directory to determine the local node's role.

  The same image can launch a full-featured single node or be split into a pure storage node, a consensus witness node, a background merge node, or a stateless protocol gateway.

## Architectural Advantages

### High-Density Micro-Databases with Extremely Low Idle Overhead

- Extremely low per-core baseline noise:

  The foundation is built on a self-developed per-core single-threaded runtime [hio](https://atomgit.com/anydb/hio), with per-core resident memory under 64 KB and lock-free scheduling within each core.

  In a comparison across 11 real machines on different platforms and 103 benchmark scenarios, it achieved an average ×1.4 speedup over mainstream Rust async runtimes.

- Massive idle connections consume almost no memory:

  On Linux, 20,000 idle TCP connections were measured to use only 311.2 KiB of heap memory, roughly 15 bytes per connection (see [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Long-idle sessions are automatically dehydrated and put to sleep, returning idle physical memory to the operating system.

- Idle micro-databases have zero resident processes:

  Organizations and databases are lightly isolated within a unified key space; no separate process or fixed memory pool is allocated for an idle database, so a single machine can host a massive number of dormant databases.

### Significant Reduction in Storage Costs

- Erasure coding stacked with transparent compression:

  Erasure coding alone saves 50% to over 58% of disk space compared with traditional three-way replication. Layered transparent compression with `mzstd` and LZ4 on top can reduce the actual disk usage of structured and text-based data to one-fourth to one-eighth of traditional uncompressed three-way replication.

- Eliminates external object storage bills:

  Data is stored directly on your own disks, avoiding request fees and egress traffic charges from purchasing external cloud object storage.

### Breaking Single-Database Limits with Smooth Horizontal Scaling

- Extremely lightweight start; no database migration during traffic spikes:

  Unlike solutions where a single database is capped at 10 GB and limited to a single write point, AnyDB is natively built on distributed sharded storage.

  Micro-databases created on the fly automatically scale across shards and nodes when traffic surges, with no downtime for splitting or cross-engine migration required.

- Decoupling background merging from online queries:

  Disk-intensive data merging and reclamation can be offloaded to separate low-cost machines, keeping query latency stable under high concurrency.

### A Single Foundation Covers the Full Stack, Reducing Operational Costs

- No more piecing together multiple external services:

  A single image uniformly provides the database (including vector and full-text search), S3 object storage, and on-demand domain name resolution, automated certificate provisioning, email, scheduled tasks, and a serverless function runtime.

  No more repeatedly configuring keys across a dozen external cloud services; authorization, quotas, and one-click revocation can all be managed uniformly around a single organization.

- Native protection and pay-as-you-go metering:

  Four-level timeout controls, resource quotas, and real-time usage metering span all protocols, both capping runaway tasks and enabling direct billing based on actual consumption.

## Single-Machine Development Tutorial

The official image is published on [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), available in both Linux AMD64 and ARM64 architectures, built on a non-privileged `distroless` base.

The image ships with the server `anydbd`, the client `anydb`, and a default single-node configuration. On startup, object storage, PostgreSQL, the S3 gateway, and management/monitoring interfaces are all enabled.

### Launch with a Single Command

Pull the image and launch a single-node instance with a persistent volume; replace the password placeholder with your own:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

The default locally exposed ports are as follows:

- `127.0.0.1:5432`: PostgreSQL protocol entry point; the default username and database name are both `anydb`.
- `127.0.0.1:9000`: S3 object storage entry point; SigV4 signature verification is enabled by default.
- `127.0.0.1:9187`: Operations and management entry point, providing `/livez` for liveness probes, `/healthz` for readiness probes, and `/metrics` for monitoring metrics.

If you want to mount data directly to a host directory, pass a `--user` that matches the current user to avoid insufficient write permissions for the non-privileged container (default UID `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Check Node Health Status

Confirm node readiness and review the metrics output:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

You can also run the built-in diagnostic command in the image to probe the PostgreSQL protocol stack:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Connect to the database and verify persistence

The image ships with a built-in client `anydb`, so you can create tables and run queries directly even if `psql` is not installed on the host:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

If your host has `psql` or a PostgreSQL driver in any language installed, simply connect using the standard method:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Restart the container and confirm that data has been persisted to the underlying object-segment storage:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Explore multi-organization management and the S3 gateway

Use the built-in client to create an organization and view the organization list:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Probe the S3 gateway port on the same node. An anonymous request to the root path returns `403 AccessDenied` per the S3 specification, confirming that the authentication chain is in effect:

```sh
curl -i http://127.0.0.1:9000/
```

After issuing access credentials for an organization, you can point any S3-compatible SDK or CLI tool to `http://127.0.0.1:9000` to read and write objects within the same instance.

### Orchestrate a local development environment with Compose

For long-term local development, `compose.yaml` is recommended to manage credentials, data volumes, and health checks:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Start the stack and wait for the health check to pass:

```sh
docker compose up -d --wait
docker compose ps
```

For one-click orchestration with a password-free web console (pgAdmin 4, DbGate, etc.) or a native PostgreSQL reference environment, use the standalone [container deployment repository](https://github.com/anydb-run/docker) (China mirror: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Cluster Deployment Guide

Moving from a single node to a cluster requires no image swap or external coordination component.

Simply prepare a [NestedText](https://nestedtext.org/) configuration directory on each host and mount it to `/etc/anydb` to bring up a three-node high-availability cluster, or further decompose it into a storage-compute separation architecture.

### Port and Network Planning

In addition to the externally facing ports (`5432`, `9000`, `9187`), inter-node QUIC traffic occupies three consecutive UDP ports starting from `peer_listen` (default: `9200` through `9202`).

Before deployment, allow this set of UDP ports through the cluster's internal firewall.

### Scenario 1: Three-Node Symmetric High-Availability Cluster

Assume three internal hosts at `10.0.0.1` (node 1), `10.0.0.2` (node 2), and `10.0.0.3` (node 3) that together form a three-replica witness consensus and a `2+1` erasure-coded object pool, tolerating a single-node failure without data loss or service interruption.

On node 1, create the configuration directory `./conf` and write the following four files:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

On nodes 2 and 3, use the same directory structure, changing only the `node_id` and `peer_listen` values in `node.nt` to `2` / `10.0.0.2:9200` and `3` / `10.0.0.3:9200` respectively.

On each host, mount the local configuration and data directories, then start the container in host network mode:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

After all three nodes are up, verify node readiness status and witness consensus membership:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Writing data to port `5432` or `9000` on any node is automatically persisted across nodes via sharded routing and the object layer; on the application side, simply front with a standard Layer-4 load balancer to expose a unified entry point.

### Scenario 2: Role-Based Storage-Compute Separation Cluster

As business throughput continues to grow, you can deploy stateful storage and stateless compute entry points separately, scaling each layer independently.

- Standalone stateless protocol gateway (e.g., node 4 at `10.0.0.4`):

  In `node.nt`, disable local storage and consensus, keeping only the routing list pointing to the backend cluster, and place only `pg.nt` or `s3.nt` in the configuration directory.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Standalone asynchronous compaction node:

  On a low-cost machine, configure `compact.nt` and run `anydbd --roles compact` or the standalone daemon `anydb-compactd`.

  Move LSM compaction and garbage collection off the online query nodes.

- Mutual TLS hardening across data centers:

  When nodes communicate over the public internet, you must configure the complete `peer_ca_cert`, `peer_cert`, and `peer_key` in the `tls` section of `node.nt` to enable mutual authentication and encryption for inter-node QUIC.

- Bare NVMe direct-write on Linux:

  Production storage nodes can declare the raw block device path in `nvme_li` within `obj.nt`.

  When initializing a blank raw disk for the first time, you must explicitly authenticate the device identity via `--roles obj --init-raw-cluster <32-char hex cluster ID> --init-raw-device <major:minor:byte_count>` to prevent accidentally writing to a system disk.

### Configuration Reference

Common `node.nt` fields:

- `node_id`: Unique node number within the cluster.
- `worker_core_cnt`: Number of worker cores. The system binds a dedicated event loop to each worker core and reserves additional infrastructure cores for background reclamation and the change stream.
- `pin_cpu_li`: Optional list of CPU cores to pin (e.g., `1,2,3,4`), used for per-core isolation in production.
- `keyspace_prefix`: Logical key-space prefix shared across all engines.
- `data_dir`: On-disk path for local object segments and directory metadata.
- `admin_listen`: Listen address for health checks, monitoring metrics, and management APIs.
- `peer_listen`: Listen address for the internal QUIC channel between nodes.
- `consensus`: Cluster identifier `cluster_id`, consensus members `consensus_peer_li`, seed addresses `seed_li`, witness list `witness_li`, and initial shard count `shard_count`.
- `tls`: Transport security configuration between clients and nodes, including `mode` (`disabled`, `allow`, `require`), `cert`, `key`, and mutual authentication fields for inter-node communication: `peer_ca_cert`, `peer_cert`, `peer_key`.
- Optional role files: Within the same directory, add or remove `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt`, and `mail.nt` as needed.

## Building from Source

To trim the binary size per role or contribute to kernel development, initialize and build in the root of the main repository:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Examples of building individual role combinations:

```sh
# Build only the storage foundation (object, key-value, consensus, and compaction)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Build only the PostgreSQL and S3 gateway
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

For single-repo workspace validation, module-level test runs, and offline build instructions, see [Single-Repo Build and Test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Related Repositories and Further Reading

- [Docker Hub official images](https://hub.docker.com/r/anydb/anydb): Prebuilt images for both Linux AMD64 and ARM64.
- [Container orchestration and one-click dev environment](https://github.com/anydb-run/docker): Single-node and dual-database development orchestration, a native PostgreSQL reference environment, and a web console.
- [Compatibility test suite](https://atomgit.com/anydb/compat): End-to-end compatibility verification against real-world drivers and open-source applications.
- [Performance benchmarking workspace](https://atomgit.com/anydb/bench): YCSB, TPC-H, and object-storage mixed-workload benchmarks.
