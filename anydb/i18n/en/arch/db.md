# Relational Database Layer

On top of the object storage layer, a distributed relational database is built that is natively PostgreSQL-compatible, balancing single-node lightness with horizontal scalability.

## PostgreSQL Compatibility

- Native Protocol and Ecosystem Compatibility:

  Natively compatible with the PostgreSQL wire protocol; connect seamlessly via `psql` and existing drivers in any language without rewriting business code.

  Supports full transactions, query optimization, online schema changes, and logical replication. Beyond running as a standalone primary, it can also subscribe to existing PostgreSQL logical replication streams for backup, read-only offloading, or smooth migration.

- Built-in Extensions Ready Out of the Box:

  We rewrote the following commonly used PostgreSQL extensions in Rust and embedded them directly into the engine. No external shared libraries are required; simply run `CREATE EXTENSION` to enable:

  - [pgvector](https://github.com/pgvector/pgvector): Vector storage and similarity search for agent memory and semantic search.
  - [pg_cron](https://github.com/citusdata/pg_cron): Built-in database scheduling; execute SQL periodically using standard Cron syntax.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigram-based text fuzzy matching and similarity search.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Common cryptographic functions including hashing, encryption, and message digests.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generate globally unique identifiers (UUIDs) in multiple standard formats.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Case-insensitive string type, commonly used for email addresses and usernames.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Strip diacritical marks from multilingual characters for unified searching.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Compute string edit distance and phonetic similarity.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Store lightweight key-value pair sets within a single column.

  Additionally, the engine natively supports Chinese and multilingual full-text search, and provides a C extension compatibility layer for loading external PostgreSQL plugins on demand.

## A Key-Value Engine Built on Object Storage

- A distributed engine designed for object storage (see [SlateDB](https://github.com/slatedb/slatedb)):

  Traditional databases write tables and indexes as a collection of local files, constrained by single-node capacity and file-descriptor limits.

  Drawing on the approach of [SlateDB](https://github.com/slatedb/slatedb), AnyDB builds a distributed LSM engine directly on top of the object storage layer: writes are first journaled to a write-ahead log, and after data is flushed it becomes immutable ordered data files with version manifests, all residing in object storage.

  Compared to traditional three-replica distributed databases (where data is stored in three copies that each perform redundant compaction), writing directly to object storage naturally inherits the benefits of erasure coding and transparent compression, cutting disk usage by more than half and eliminating the extra write amplification and compute waste caused by multi-replica redundant compaction.

  Background data-file compaction and garbage collection need to run only once and can be offloaded to a dedicated `anydb-compactd` process deployed on inexpensive machines for asynchronous completion, without competing for CPU or disk bandwidth with online queries.

- Fusing object storage with the database engine eliminates remote-call overhead:

  The common "database plus cloud object storage" approach on the market requires every log flush or cold-data retrieval to make an HTTPS call to an external S3 service, going through DNS resolution, TLS handshake, signature authentication, and gateway forwarding. A single request typically takes 10–50 ms, with tail latencies often exceeding 50–150 ms, and high-frequency writes generate significant API-call charges.

  AnyDB integrates object storage and the database engine into a single system, completely bypassing the external S3 gateway path:

  On a single node or a compute-storage hybrid node, the database engine calls the object storage layer in-process with zero network serialization overhead, reading and writing directly from local NVMe. A single round trip is in the 0.1–0.5 ms range.

  In a multi-node cluster, even for cross-machine reads and writes, nodes communicate over lightweight QUIC binary persistent connections (unencrypted direct transfer with CRC32C checksums by default on the internal network, with optional mutual TLS for cross-public-network traffic). LAN round trips are typically 0.5–2 ms.

  In aggregate, compared to architectures that rely on an external cloud object storage service, AnyDB typically reduces latency by 10× to 50× on two critical paths—synchronous WAL flush and cold-query data retrieval (from tens of milliseconds down to sub-millisecond or 1–2 ms)—while completely eliminating per-request charges for external object storage.

  In an 8-core YCSB benchmark, end-to-end SQL point-query median latency was approximately 0.13 ms and mixed read-write median latency was approximately 0.86 ms, with overall response approaching that of a local database.

## Two-Level Hybrid Cache and On-Demand Cold Reads

- A two-level memory-plus-local-disk hybrid cache (see [foyer](https://github.com/foyer-rs/foyer)):

  To enjoy both the low cost and virtually unlimited capacity of object storage and the low latency of a local database, the engine implements a per-core, lock-free two-level hybrid cache inspired by [foyer](https://github.com/foyer-rs/foyer).

  The first level uses an in-memory `S3-FIFO` cache; the second level uses a local NVMe SSD cache. A frequency filter ensures that only repeatedly accessed hot data blocks are written to disk, preventing occasional full-table scans from evicting the hot cache.

  Concurrent fetch requests for the same data block are automatically merged and deduplicated to prevent cache stampedes caused by hot-key invalidation.

- Fine-Grained On-Demand Cold Reads:

  When a cold query misses the cache, there is no need to download the entire data file.

  Point queries fetch precise ranges in the default 16 KB data block (configurable from 4 KB to 64 KB); when reading the tail of a cold file for the first time, the index and filters are fetched together in a single 64 KB batch.

  Range scans automatically merge adjacent blocks into contiguous reads of up to 1 MB, balancing cold-start latency against sequential throughput.

## Stateless Compute and Durability Guarantees

- The compute layer is stateless, allowing for on-demand scaling and failure without any burden:

  The SQL gateway, responsible for connections and query execution, is completely stateless. It stores no persistent data locally, so nodes can be added or removed at any time based on traffic.

  The key-value compute nodes that handle shard reads and writes also do not rely on local disks to store authoritative data: in-memory write buffers and two-level caches are merely acceleration layers that can be discarded at any time. Nodes manage shards solely through exclusive lease-based services.

  If any compute node unexpectedly loses power, is terminated, or is taken offline, no manual recovery or local disk copying is required.

  After an old node's lease expires (default: 15 seconds, configurable as needed) or it voluntarily hands over control, other nodes in the cluster automatically take over the shard: first, they atomically increment the epoch number in the object storage layer to establish a barrier, directly rejecting any delayed writes that might remain from the old node and preventing split-brain scenarios; then, they read the latest manifest from object storage and replay any unflushed logs to quickly restore service.

- Durability guarantees (zero loss of committed transactions):

  All committed transactions in the relational database—whether within a single shard or across multiple shards—are forced to follow a synchronous group commit path: the pre-write logs of multiple concurrent transactions are batched together and must be persisted to the object storage layer and acknowledged before the client receives a success response.

  In a multi-node cluster, logs are redundantly written across multiple machines at the underlying layer. As long as the client receives a successful `COMMIT` response, committed data will never be lost—even if the compute node loses power the very next millisecond (zero data loss). Uncommitted transactions are automatically rolled back during recovery.

  The underlying key-value engine also provides an optional asynchronous batch-persistence mode for cache-like scenarios that can tolerate brief data-loss windows in exchange for maximum throughput. By contrast, standard SQL transactions strictly enforce synchronous persistence by default.

## Distributed transaction implementation

- Decentralized timekeeping and multi-version snapshots:

  AnyDB does not depend on a centralized timekeeping server, avoiding a central bottleneck and eliminating the extra round-trip latency of fetching timestamps across nodes.

  Each node uses a hybrid logical clock (HLC) to generate globally monotonic version timestamps. All data is stored in multiple versions using a key-plus-timestamp combination, and read requests directly access the corresponding snapshot version, allowing reads and writes to proceed without blocking each other.

- Local write buffers and lightweight savepoints:

  Modifications made during transaction execution are first buffered in a local overlay layer and do not contaminate the underlying storage until commit.

  Nested `SAVEPOINT` operations and partial rollbacks undo only the key modifications made by the subtransaction itself. The cost is proportional to the subtransaction's changes, making this approach suitable for complex business logic and exception handling.

- Fast path with no coordination for single-shard transactions:

  The vast majority of single-database or single-shard transactions do not need to invoke the complex two-phase commit protocol.

  If all modifications in a transaction fall within the same shard at commit time, the engine simply serializes and verifies write conflicts and preconditions within that shard. A single synchronous group commit writes the changes to the log, making them take effect atomically—with no additional transaction state records or cross-node coordination overhead.

- On-demand two-phase commit for cross-shard transactions:

  When a transaction modifies multiple shards simultaneously, it automatically escalates to a two-phase commit that uses the primary key as the single atomic commit point:

  Phase 1 (Prepare): Intent locks (recording the primary key location and expiration time) and pending records are concurrently written to all participating shards and persisted synchronously. If any shard detects a conflict, the operation is immediately aborted and the intent locks are cleaned up.

  Phase 2 (Primary-key atomic commit): The committed status and commit timestamp are written to the shard containing the primary key and persisted synchronously. Once this step succeeds, the entire distributed transaction is considered to have taken effect atomically. Even if the coordinator node crashes at this point, subsequent requests that encounter leftover intent locks will automatically check the primary key status to either complete the commit or clean up expired locks.

  Phase 3 (Secondary-shard commit): Intent locks in the other participating shards are concurrently converted into official data versions, and the lock records are cleaned up.

- Full isolation levels and pessimistic row locks:

  Native support for PostgreSQL standards, including `READ COMMITTED` (default, reading the latest committed snapshot for each statement), `REPEATABLE READ` (transaction-level snapshot isolation), and distributed `SERIALIZABLE` (validating the read set and predicate epoch at commit to prevent write skew).

  Also supports pessimistic row locks via `SELECT ... FOR UPDATE` and `FOR SHARE`. Hot-row updates under high contention are directly queued for locking, avoiding wasted effort from optimistic retry loops.

## Infinite databases and infinite tables

In standard PostgreSQL, creating a new database or table requires creating new directories and multiple physical files in the file system, as well as copying system catalogs. This consumes several megabytes of disk space, a noticeable amount of resident memory, and file descriptors. Creating tens of thousands of them can overwhelm a node.

In AnyDB, each organization, database, and table is merely a lightweight numbered prefix within a unified, ordered key space. All row data, indexes, and system catalogs are stored using a unified key-value encoding.

Creating a database or table does not generate physical files, nor does it allocate separate processes or fixed memory pools. Creating an empty organization or database adds only about 1 KB of metadata to disk; creating an empty table adds just a few hundred bytes of table-structure metadata.

Runtime metadata and data blocks are loaded on demand and automatically evicted when idle. Even if millions of databases and tables created by agents remain dormant for long periods, memory consumption is nearly zero when there are no requests. When requests arrive, they are served immediately, and the same underlying sharding mechanism automatically scales horizontally during traffic spikes.

## Future plans

Subsequent development will extend the same foundation to support Valkey, MariaDB, and Oracle protocols.

This is not simply a matter of packing multiple databases into a single process; it stems from the decoupled design at the core:

- Decoupling of protocols and storage execution:

  Object storage, distributed transaction key-value services, indexes, full-text search, and the generic SQL query planner and executor are all decoupled from the specific database wire protocols.

  To add a new database protocol, you only need to implement the corresponding network protocol and syntax dialect, then directly reuse the proven storage and execution core.

- Unified multi-tenancy and key-space isolation:

  Network listening, organization isolation, permission validation, and real-time usage metering were abstracted by engine type from the outset. Different protocols store data under separate key-space prefixes and do not interfere with one another.

  When multiple database protocols are supported in the future, you will still need to maintain only a single storage cluster and operations system, without having to deploy and back up a separate instance for each database type.

## Next steps

- [Function runtime and extension services](./runtime.md): Learn about in-process serverless functions, scheduled tasks, and web backend infrastructure.
- [PostgreSQL provisioning and permissions](../pg/provision.md): Create organizations, databases, roles, and enable built-in extensions.
- [Connecting and daily use](../pg/usage.md): Use `psql`, language drivers, vector search, scheduled tasks, and billing queries.
- [Online clusters](../deploy/cluster.md): Deploy a three-node high-availability cluster or a compute-storage separation cluster.
