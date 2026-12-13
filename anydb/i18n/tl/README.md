# AnyDB

Ang AnyDB ay isang distributed multi-protocol database na nakasulat sa purong Rust, na nakabatay sa [TiKV](https://github.com/tikv/tikv) key-value storage at per-core lock-free scheduling, na may native compatibility sa apat na protocol: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL), at Valkey(Redis).

Binubuod nito ang maraming protocol sa iisang distributed storage, multi-tenant, at metering na pundasyon, upang maiwasan ang indibidwal na pag-maintain ng cluster para sa bawat engine; sa parehong panahon, suporta ang smooth horizontal scaling sa ilalim ng 10-milyong scale at pamamahala ng 1-milyong idle connection.

Bukod sa pag-operate bilang independent na primary database, maaaring direktang ma-attach ang AnyDB bilang replica ng mga existing na PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) primary database, para sa off-site backup, read-only analytics offloading, at progressive migration.

## Suporta sa Protocol

Sa server side, aktibo sa default ang lahat ng protocol; maaaring i-trim ayon sa pangangailangan gamit ang Cargo feature flag; ang bawat protocol ay nag-listen sa independent na port, at nag-i-isolate ng sariling Keyspace gamit ang configurable prefix, kaya ang isang TiKV cluster ay kayang mag-carry ng maraming AnyDB instance na walang pagkahalo.

| Protocol | Default Port | Feature Flag | Saklaw ng Compatibility at Replication |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protocol at `pgoutput` bidirectional logical replication |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protocol at Binlog bidirectional replication |
| Oracle(IvorySQL) | `1521` | `oracle` | Batay sa [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantics, TNS protocol, at logical change stream |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protocol (default RESP2, may support sa `HELLO 3` upang um-advance papuntang RESP3), Lua 5.1/Function (default RESP2, may support sa `setresp(3)` upang i-enable ang RESP3) at `PSYNC2`/AOF replication |

Nasa [compat](https://atomgit.com/anydb/compat) ang end-to-end regression test para sa main workflow compatibility at mga open-source application, admin tool.

## Replica at Off-site Backup

Gamit ang native replication stream ng bawat protocol, maaaring mag-sync ang AnyDB bilang replica nang walang pagbabago sa existing na business primary database at application code:

- Off-site disaster recovery backup: mag-subscribe ng mga change sa upstream primary database sa ibang data center, at i-centralize ang pag-persist sa iisang TiKV cluster.
- Read-only at report offloading: tanggapin ang business read-only query, statistics export, at backup pull upang mabawasan ang load sa source primary database.
- Bidirectional anti-loop at gray-scale cutover: gamit ang transaction source identifier upang maiwasan ang loopback replication; suporta sa dual-write comparison at cutover drill noong migration.

## Multi-tenancy at Governance

- Tenant at database isolation: suporta ang `u64`-level tenant at `u64`-level database identifier; ang idle tenant ay nagagamit lamang ng mga 1 KB metadata, walang independent na thread o empty Region na inaalok.
- Connection scheduling at dehydration: base sa [hio](https://crates.io/crates/hio) para sa per-core binding at lock-free network event loop; ang idle connection state ay maaaring i-dehydrate at itapatay upang kontrolin ang memory floor.
- Four-level timeout governance: sa apat na antas—tenant, database, user, at session—ang minimum na non-zero value ang gagamitin bilang timeout upper bound, upang magkaibang constraint sa slow query at long transaction.
- Usage metering: real-time na pagkuwa ng read/write, compute, at storage usage ayon sa tenant, database, at user, upang madaling itakda ang multi-tenant billing system.

## Mass Container at Chinese Word Segmentation

- Hundred-million-level container storage: ang Hash, Set, ZSet, List, Stream, Bitmap sa Valkey(Redis) ay binabahagi sa versioned sub-key at iniimbak sa TiKV; ang pag-delete ng malaking container ay gagawin gamit ang version switch na may kasamang background async cleanup; ang blocked queue ay maaaring gisingin gamit ang change stream at inter-core notification.
- Chinese word segmentation at full-text search: ang SQL full-text search at Valkey search ay magbabahagi ng [mcut](https://crates.io/crates/mcut) Chinese word segmentation at [lexf](https://crates.io/crates/lexf) lemma normalization upang bumuo ng inverted index.

## Estruktura ng Module

| Directory | Responsibilidad |
| --- | --- |
| `core/` | Protocol-agnostic na type, arithmetic encoding, tuple serialization, at vectorized expression evaluation |
| `codec/` | Binary encoding at code generation tool |
| `kv/` | TiKV gRPC transport layer, flow control, Keyspace handle, at transaction coordination |
| `engine/` | Directory metadata, AutoID, index, transactional storage, online DDL, partitioning, at full-text search |
| `pg/` | PostgreSQL wire protocol, network access, SPI, logical replication, at server side |
| `sql/` | SQL parsing, optimizer, execution plan generation, system view, procedural language, at trigger |
| `plugin/` | Built-in extension plugin at PG C ABI compatibility adapter |
| `app/` | Embedded runtime, service daemon, at command-line tool |
| `tests/` | Core compatibility benchmark at end-to-end validation test case |

## Mabilis na pagsimula ng container

I-clone ang hiwalay na [AnyDB container deployment repository](https://github.com/anydb-run/docker) para sa one-click na pagsubok ng demo cluster o ng local development environment na may built-in console:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Pinakamaliit na demo cluster (naka-mount ang data persistence sa ./data/pd at ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# O simulan ang local one-click development environment na may password-free na pgAdmin console
cd dev && ./up.js
```

Sa mga network sa loob ng China, maaaring palitan sa AtomGit address na `https://atomgit.com/anydb/docker.git`; para sa karagdagang configuration at paliwanag ng mga parameter, tingnan ang [docker](https://atomgit.com/anydb/docker).

## Build at Run

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Gumagamit ang configuration file ng [NestedText](https://nestedtext.org/) format (na ini-parse ng [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Pangalan ng API v2 Keyspace.
- `auto_create_keyspace`: Kung aavtomatikong gagawa ng PD ang Keyspace kapag wala ito.
- `worker_core_cnt`: Bilyang worker core; dagdag na awtomatikong 1 infrastructure core na may tungkol sa CDC at GC.
- `plain_listen`: Listen address ng plaintext service.
- `admin_listen`: Listen address ng admin at monitoring metrics.
- `default_tenant_timeout`: Default timeout template para sa bagong tenant (millis, `0` ay walang limit).
- `tls_mode`: Transport security mode, may support sa `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Comma-separated na listahan ng PD node address.

Makikita ang performance stress test at comparison results sa [bench](https://atomgit.com/anydb/bench).
