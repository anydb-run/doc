# Architecture Overview

AnyDB integrates protocol access, function runtime, relational database, and erasure-coded object storage into a single-process foundation, and splits them on demand into independently scalable role nodes.

```mermaid
flowchart TD
  subgraph app["Function Runtime and Extension Services"]
    direction LR
    WEB["DNS / Certificates / Email<br>Enable on demand"]
    WK["Function Runtime<br>Embedded workerd"]
    CRON["Scheduled Jobs<br>pg_cron / Triggers"]
  end

  subgraph db["Database and Interface Layer"]
    direction LR
    PG["PostgreSQL Protocol<br>pgvector / Full-Text Search"]
    KV["Distributed Key-Value and Transactions<br>LSM / Two-Tier Hybrid Cache"]
    S3["S3 Object Gateway<br>9000"]
  end

  subgraph obj["Object Storage Layer"]
    direction LR
    OBJ[("Erasure-Coded Object Storage<br>Tiered Compression / Online Hot Expansion")]
    CON["QuePaxa Consensus<br>MementoHash Routing"]
  end

  subgraph base["Underlying Engine"]
    direction LR
    HIO["hio Async Runtime<br>io_uring / Core Pinning / Connection Hibernation"]
    DISK["Storage Medium<br>Local Directory / Raw Linux NVMe"]
  end

  WEB --> WK
  CRON -. Wake .-> WK
  WK ==>|SQL Read/Write| PG
  WK ==>|Object Read/Write| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topology Member .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Layered Documentation Navigation

- [Object Storage Layer](./storage.md): S3 protocol compatibility, erasure coding, tiered compression, hot expansion, consensus routing, and raw-disk direct writes.
- [Relational Database Layer](./db.md): PostgreSQL compatibility, object-storage-oriented key-value engine, two-tier cache, stateless compute, and distributed transactions.
- [Function Runtime and Extension Services](./runtime.md): Embedded `workerd` function runtime, distributed scheduled jobs, email, certificates, and DNS resolution.

## How the Layers Integrate

Layering does not mean multiple sets of microservices shuffling requests back and forth. AnyDB unifies all capabilities into a coherent whole through two mechanisms.

- In-process direct calls with transparent cross-node switching:

  In a single-node deployment, layers call each other directly within the same process with no network serialization overhead.

  Once split across multiple machines, the same set of interfaces automatically switches to inter-node QUIC calls (internal networks default to no encryption + CRC32C checksum to lower overhead; cross-public-network traffic enables mutual TLS for encrypted authentication). Upper-layer logic remains unchanged.

- On-demand module trimming and directory-based role orchestration:

  The server supports compile-time module trimming; at runtime, simply place the corresponding `.nt` file in the configuration directory to determine the local node's role.

  The same image can launch an all-in-one node or be split into a pure storage node, a consensus witness node, a background compaction node, or a stateless protocol gateway.

## Multi-Tenant Governance

A unified multi-tenant mechanism spans all protocols, enabling large numbers of organizations to securely share a single cluster.

- Lightweight isolation: data spaces and permissions are isolated per organization and database; idle organizations consume virtually no resident threads or memory.
- Timeouts and quotas: four-level timeout limits (organization, database, role, session) uniformly enforce resource quotas across PostgreSQL and S3.
- Real-time metering: continuously tracks compute, read/write, and storage usage per organization, ready to feed into billing and cost allocation.

## Next Steps

- [Object Storage Layer](./storage.md): Dive deeper into the persistence foundation design.
- [Relational Database Layer](./db.md): Dive deeper into distributed transactions and caching mechanisms.
- [Function Runtime and Extension Services](./runtime.md): Dive deeper into the function runtime and scheduled jobs.
- [Development Environment](../deploy/dev.md): Quickly spin up a single-node instance locally with Docker.
