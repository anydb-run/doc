# Pangkalahatang Arkitektura

Isinasama ng AnyDB ang protocol access, function runtime, relational database, at erasure-coded object storage sa iisang process foundation, at nababahagahin ayon sa kailangan sa mga role node na maaaring kalakasan nang mag-isa.

```mermaid
flowchart TD
  subgraph app["Function Runtime at Extension Services"]
    direction LR
    WEB["DNS / Sertipiko / Email<br>Enable ayon sa kailangan"]
    WK["Function Runtime<br>Embedded workerd"]
    CRON["Scheduled Tasks<br>pg_cron / Trigger"]
  end

  subgraph db["Database at Interface Layer"]
    direction LR
    PG["PostgreSQL Protocol<br>pgvector / Full-text Search"]
    KV["Distributed Key-Value at Transactions<br>LSM / Two-level Hybrid Cache"]
    S3["S3 Object Gateway<br>9000"]
  end

  subgraph obj["Object Storage Layer"]
    direction LR
    OBJ[("Erasure-coded Object Storage<br>Layered Compression / Online Hot Scaling")]
    CON["QuePaxa Consensus<br>MementoHash Routing"]
  end

  subgraph base["Base Engine"]
    direction LR
    HIO["hio Async Runtime<br>io_uring / CPU Pinning / Connection Sleep"]
    DISK["Storage Medium<br>Local Directory / Linux Raw NVMe"]
  end

  WEB --> WK
  CRON -. Gisingin .-> WK
  WK ==>|SQL Read/Write| PG
  WK ==>|Object Read/Write| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topology Member .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Layernadong Navigasyon ng Dokumento

- [Object Storage Layer](./storage.md)：S3 protocol compatible, erasure coding, layered compression, hot scaling, consensus routing, at raw disk direct write.
- [Relational Database Layer](./db.md)：PostgreSQL compatible, object-oriented storage key-value engine, two-level cache, stateless computation, at distributed transactions.
- [Function Runtime at Extension Services](./runtime.md)：Embedded `workerd` function runtime, distributed scheduled tasks, email, certificates, at domain resolution.

## Paano isinasama ang mga layer

Ang paghihiwalay ng layer ay hindi nangangahulugang maraming microservice na nagpapaalip. Gamit ng AnyDB ang dalawang mekanismo upang i-integrate ang lahat ng kakayahan bilang iisang buo.

- Direct same-process connection at transparent cross-node switching：

  Sa single-machine deployment, ang bawat layer ay direktang tinatawag sa iisang process, walang network serialization overhead.

  Pagkahati sa maraming machine, ang iisang set ng interface ay awtomatikong magpapalit na QUIC network call sa pagitan ng mga node (internal network ay default walang encryption + CRC32C checksum para bawasan ang overhead, public network ay may mutual TLS encryption at authentication), ang upper-layer logic ay hindi nagbabago.

- On-demand module trimming at directory-based role orchestration：

  Sinusuportahan ng server ang compile-time on-demand module trimming; sa runtime, sapat na ilagay ang kopyang .nt file sa configuration directory upang i-decide ang local role.

  Ang iisang image ay maaaring mag-start ng full-featured single node, o maaaring hatiin sa pure storage node, consensus witness node, background merge node, o stateless protocol gateway.

## Multi-tenant Governance

Ang unified multi-tenant mechanism ay nakakalat sa lahat ng protocol, upang maaaring ma-secure ang pag-share ng iisang cluster ng maraming organization.

- Lightweight isolation：Data space at permissions ay hiwalay batay sa organization at database; ang idle organization ay halos walang resident thread at memory footprint.
- Timeout at quota：Sinusuportahan ang four-level timeout limits (organization, database, role, session) na nag-uunipika ng resource quota para sa PostgreSQL at S3.
- Real-time metering：Continuous tracking ng computation, read/write, at storage usage per organization, para sa direct billing at cost allocation.

## Susunod na Hakbang

- [Object Storage Layer](./storage.md)：Malalim na pag-unawa sa persistent foundation design.
- [Relational Database Layer](./db.md)：Malalim na pag-unawa sa distributed transactions at cache mechanism.
- [Function Runtime at Extension Services](./runtime.md)：Malalim na pag-unawa sa function runtime at scheduled tasks.
- [Development Environment](../deploy/dev.md)：Mabilisang pag-start ng single-node instance gamit ang Docker sa local machine.
