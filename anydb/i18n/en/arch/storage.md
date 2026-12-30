# Object Storage Layer

The object storage layer is the persistence foundation of the entire system. It uses a peer-to-peer node design, builds consensus without relying on external services, stores data with erasure coding and tiered transparent compression, and supports online hot expansion with zero downtime.

## S3 Protocol Compatible

- Standard interfaces work out of the box:

  Natively S3-compatible on the wire, with support for signed authentication, multipart upload, versioning, server-side encryption, access policies, CORS configuration, and automatic lifecycle expiration.

  Existing S3 clients and tools in any language can connect without modification.

- Unified optimization for objects of all sizes:

  Small objects are automatically packed and merged before write, preventing millions of tiny files from bloating the index; large objects use streaming I/O so the entire file is never held in memory.

  Buckets and object metadata reuse the distributed key-value layer; actual data blocks are written directly to the object storage layer.

## Erasure-coded storage

- Flexibly configured based on cluster size:

  Erasure coding splits a data unit into `K` data blocks and computes `M` parity blocks, yielding `K+M` shards in total, distributed across different nodes or disks.

  Whether the lost shards are data blocks or parity blocks, as long as no more than `M` shards are lost simultaneously, the original data can be fully reconstructed from any remaining `K` shards.

  For example, with `2+1` (3 shards total), any 1 shard can fail and the remaining 2 suffice for recovery; with `4+2` (6 shards total), any 2 shards can fail simultaneously and full recovery is still possible.

  A single-node deployment defaults to direct write (`1+0`) with zero extra redundancy.

  The more nodes in the cluster, the more data blocks each parity block can cover, reducing the per-unit effective storage cost.

  A 3-node small cluster can use `2+1`, requiring only 1.5× space and saving 50% disk compared to triple replication; with 6 or more disks, `4+2` can be configured, tolerating two simultaneous disk failures at the same 1.5× space overhead; large clusters with 10 or more disks can use `8+2` or `16+4`, requiring only 1.25× space and saving over 58% disk compared to triple replication.

- Slow-disk skipping and concurrent reads:

  The system tracks the health of every disk in real time and automatically skips slow or failed disks.

  Reads fetch from multiple disks concurrently; as soon as `K` shards are assembled, the complete data is reconstructed immediately, so a single slow disk does not drag down overall response time.

- Background self-healing and automatic yielding:

  A background process periodically scans and repairs corrupted or missing data shards.

  When high-traffic I/O is detected, self-healing tasks automatically throttle to yield bandwidth, never competing with business workloads.

## Layered transparent compression

- Hot/cold tiered compression:

  The underlying layer integrates `mzstd` (Zstandard), a pure-Rust implementation, and LZ4.

  Hot data uses speed-first compression to minimize latency; warm and cold data use the high-ratio `mzstd` codec with shared-dictionary support. For common payloads such as database records, JSON, logs, and plain text, an additional 50–75 % space saving is typical.

- Automatically skip incompressible data:

  Already-compressed formats (JPEG, PNG, WebP, MP4, GZIP, etc.) and encrypted high-entropy data are auto-detected and written to disk as-is without wasting CPU; when compression savings are negligible the original is also stored verbatim.

- Stacked cost reduction:

  Erasure coding combined with transparent compression typically reduces disk usage for common text and structured data to one-quarter or one-eighth of what a traditional uncompressed three-replica scheme would require.

## Online Hot Scaling and Graceful Decommissioning

- Online upgrade of new pools (e.g. `2+1` to `8+2`):

  The on-disk `K+M` layout of existing storage pools is locked in, so scaling up never requires wiping old disks and recomputing data.

  When the cluster grows beyond its initial footprint, simply provision the new machines into a new pool at a wider, more space-efficient ratio (e.g. `8+2`). After the system pre-checks confirm that all new nodes are online, disk counts match, and there are no address conflicts, the pool goes live atomically with zero downtime.

  Each node continuously monitors cluster topology changes in the background; when nodes are added, removed, or reassigned addresses, connections are hot-refreshed automatically without restarting services.

- Weight-based traffic steering for new data:

  Each pool's write weight can be adjusted independently. After a new pool is online, raising its weight automatically routes new writes to the more space-efficient pool, while existing data stays in the original pool and is read as usual.

- Rate-limited drain and safe decommissioning of legacy pools:

  To decommission an old `2+1` pool or retire legacy hardware, set the pool's weight to 0 to enter drain mode.

  The background migrator rate-limits the move of old data to the new pool, with resumable transfer and content verification; after the index is switched over, stale data is purged. Concurrent writes are automatically bypassed, and once the pool is fully drained it can be safely decommissioned or the hardware reclaimed.

## Consensus Protocol and Consistent Routing

- QuePaxa witness-based consensus:

  The proprietary [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) manages cluster membership, shard ownership, and primary-standby failover without relying on a separate metadata cluster.

  Under normal conditions a commit is confirmed in a single round-trip; during network jitter or node failure the protocol converges automatically, preventing split-brain.

- MementoHash consistent routing:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) maps shards uniformly across nodes, eliminating the need to maintain a heavy virtual-node ring.

  Adding or removing a node migrates only the small slice of data it owns, so scaling never triggers a full-cluster data shuffle.

## Local Directories and Raw-Disk Writes on Linux

For development and lightweight deployments, data is read from and written to local directories out of the box.

On Linux production clusters, raw hard disks can be attached directly, bypassing the filesystem layer to eliminate overhead.

## Next Steps

- [Relational database layer](./db.md): Explore the distributed key-value engine built on object storage, the two-tier cache, and the PostgreSQL-compatible implementation.
- [Provisioning and deploying object storage](../storage/provision.md): Configure storage pools and access keys.
- [Read/write and client integration](../storage/usage.md): Read and write objects using the AWS CLI and SDK.
- [Online scaling and operations](../storage/ops.md): Pre-checks, mounting new pools, weight-based traffic steering, and draining legacy pools.
- [Configuration file reference](../deploy/config.md): Full reference for `obj.nt` and `s3.nt` configuration keys.
