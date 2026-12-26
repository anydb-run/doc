<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tl/mobile.24.svg" width="100%" alt="Pindutin upang subukan ang AnyDB multi-protocol distributed database" />
    </picture>
  </a>
</p>

# AnyDB

Ang AnyDB ay isang distributed multi-protocol na database na ganap na nakasulat sa Rust. Ito ay nakabatay sa [TiKV](https://github.com/tikv/tikv) key

Pinag-iisa nito ang maraming protocol sa isang unified distributed storage, multi-tenancy, at usage metering na pundasyon, nang walang kailangang panatilihin ang independent na cluster para sa bawat engine. Maaari itong mag-smooth horizontal scaling, tumibay hanggang sa mga tensiyon na milyon, at maghawak ng ilang milyong idle connection.

Bilang karagdagihan sa pag-operate bilang independent na primary database, maaaring ipatag ang AnyDB direktang bilang replica ng kasalukuyang PostgreSQL (PG) o Valkey (Redis) primary database, para sa offsite backup, read-only analytics offloading, at incremental migration. Ang katulad na kakayahan para sa MariaDB at Oracle ay nasa roadmap pa rin.

## Suporta sa Protocol

Naka-enabled by default sa server side ang PostgreSQL at Valkey, na maaaring i-trim ayon sa pangangailalan gamit ang Cargo feature flags. Hindi kasama sa default feature set ang MariaDB at Oracle; kailangan ng explicit na pag-enable. Bawat protocol ay naglisten sa sariling port, at iniisolate ang kanyang exclusive keyspace gamit ang configurable prefix, na nagpapagana ng isang TiKV cluster na maghagib ng maraming AnyDB instance nang walang salungatan.

| Protokol | Default Port | Feature Flag | Default Status | Kompatibilidad at Saklaw ng Replication |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Enabled | Protokol ng PostgreSQL 19 at bidirectional logical replication na batay sa `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Enabled | Protokol ng Valkey 9.2 (default RESP2, na ii-upgrade sa RESP3 gamit ang `HELLO 3`), Lua 5.1/functions (default RESP2, na mag-activate ng RESP3 gamit ang `setresp(3)`), at `PSYNC2`/AOF replication |
| MariaDB(MySQL) | `3306` | `mariadb` | Disabled, nasa roadmap | Protokol ng MariaDB 13.2 at bidirectional Binlog replication |
| Oracle(IvorySQL) | `1521` | `oracle` | Disabled, nasa roadmap | Semantics, TNS protocol, at logical change stream na batay sa [IvorySQL](https://github.com/IvorySQL/IvorySQL) |

End-to-end regression tests na sumasaklaw sa kompatibilidad ng core workflows ng open-source applications at management tools; tingnan ang [compat](https://atomgit.com/anydb/compat) para sa detalye.

## Replicas at Offsite Backup

Sa pamamagitan ng pag-ingest ng native replication stream ng bawat protocol, kaya ng AnyDB na i-sync ang data bilang replica, nang walang pagbabago sa kasalukuyang primary database o application code:

- Offsite disaster recovery backup: mag-subscribe sa mga changes sa upstream primary sa iba't ibang data center, at i-persist lahat sa iisang TiKV cluster.
- Pag-ihiwalay ng read-only at reporting load: pagproseso ng read-only business queries, statistics export, at backup fetch upang mapagaan ang load sa source primary.
- Bidirectional loop prevention at phased cutover: paggamit ng transaction source identifier upang maiwasan ang replication loops, at pagpapatupad ng dual-write comparison at cutover drills sa panahon ng migration.

## Multi-tenancy at Governance

- Organizational at database isolation: suportado ang `u64` organization identifier at `u64` database identifier. Ang idle organization ay nag-a-assume lamang ng humigit-kumulang 1 KB metadata, at hindi nag-a-allocate ng dedicated thread o empty Region.
- Connection scheduling at state dehydration: sa pamagitan ng [hio](https://crates.io/crates/hio), pinagkakaganapan ang per-core binding at lock-free network event loop. Ang idle connection state ay maaaring idehydrate at ipa-hang, upang panatilihing makatwir ang memory baseline.
- Apat na antas na timeout governance: ang pinakamaliit na non-zero value mula sa organizational, database, user, at session level ang magiging timeout ceiling, na nagpapatupad ng isang unified constraint sa slow queries at mahahabang transactions.
- Usage metering at cost allocation: real-time na pagtuklas ng read/write, compute, at storage usage ayon sa organization, database, at user, upang madaling ma-build ang multi-organization billing system.

## Ultra-large Scale Containers at Chinese Word Segmentation

- Container storage sa antas ng hundreds of millions: ang Hash, Set, ZSet, List, Stream, at Bitmap containers sa Valkey (Redis) ay isinasaklop bilang versioned sub-keys at dinidiretso sa TiKV. Ang pagtanggal ng malalaking containers ay gamit ang version switching na pinagsama sa asynchronous background cleanup, at ang pagwaket ng blocking queues ay pinapatakbo ng change stream at inter-core notifications.
- Chinese word segmentation at full-text search: ang SQL full-text search at Valkey Search ay parehong gumagamit ng [mcut](https://crates.io/crates/mcut) para sa Chinese word segmentation, at [lexf](https://crates.io/crates/lexf) para sa word normalization upang ma-build ang inverted index.

## Roadmap: MariaDB at Oracle

Ang scope ng user-facing na delivery sa kasalukuyang phase ay kasama ang PostgreSQL, Valkey, at shared base components. Ang protocols, dialects, system views, replication, at compatibility suite ng MariaDB at Oracle ay nanatiling nasa codebase at regression test gate, ngunit hindi kasama sa default release:

- Ang default na Cargo features ng `app/srv` at `app/embed` ay lamang `pg`, `valkey`, `builtin_all`, at `pg_abi`; kailangan ng explicit na pag-enable ng `mariadb` o `oracle` feature para ma-build ang MariaDB o Oracle.
- Ang container at local development configs ay naka-set sa `false` by default ang `mariadb.enabled` at `oracle.enabled`; maaaring i-re-enable ang mga ito gamit ang dedicated integration configs.
- Ang mga related task card ay nasa `issue/next/` directory, na naka-group ayon sa compatibility suite, management, replication, ecosystem applications, at performance. Hanggang ngayon, hindi pa may dedicated parallel development track ang main branch para sa mga ito.
- Ang `./test.sh` at `./sh/clippy.sh` ay gumagamit pa rin ng `--all-features`, kaya ang existing tests para sa parehong engine ay nagsisilbi pa rin bilang regression test gate, hindi bilang current acceptance criteria.

Kung gusto nilang i-re-enable, kailangan munang tapusin ang P0/P1 backlog ng PostgreSQL, Valkey, at shared base components, magbigay ng kahit isang reproducible na real application acceptance path, at tiyaking hindi nila muling ginagamit ang shared executor o protocol path.

## Estruktura ng Module

| Directory | Responsibilidad |
| --- | --- |
| `core/` | Protocol-agnostic types, frame encoding/decoding, arithmetic coding, tuple serialization, full-text base structures at vectorized expression evaluation |
| `net/` | Cross-protocol shared network primitives at listener assembly |
| `kv/` | TiKV gRPC transport layer, coprocessors, flow control, Keyspace handles at transaction coordination |
| `engine/` | Catalog metadata, AutoID, indexes, transactional storage, online DDL, partitioning, full-text search, organization directory, usage metering at change capture |
| `sql/` | Mga dialect ng SQL, intermediate representation, plan optimization, executor, virtual machine, at trigger |
| `db/pg/` | Protocol ng PostgreSQL, parsing, binding, network access, engine, system view, at logical replication |
| `db/valkey/` | Protocol ng Valkey, storage, server, replication, queue, Lua, JSON, at search |
| `db/mariadb/`、`db/oracle/` | Mga protocol at implementasyon ng MariaDB at Oracle sa roadmap |
| `plugin/` | Mga built-in na extension plugin at adapter na compatible sa PG C ABI |
| `app/` | Embedded runtime, service daemon, management interface, at command-line tool |
| `dev/` | Test stubs at development helper runtime |
| `tests/` | Mga test case para sa pangunahing compatibility assessment at end-to-end validation |

## Mabilis na pagsisimula gamit ang container

I-clone ang hiwalay na [AnyDB container deployment repository](https://github.com/anydb-run/docker) upang ma-start sa isang click ang isang demo cluster o lokal na development environment na may built-in console:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Pinakamaliit na core cluster (i-mount ang data persistence sa ./data/pd at ./data/tikv)
./up.js

# O simulan ang one-click na lokal na development environment, na may kasamang pgAdmin 4 at phpMyAdmin console na walang password
./dev.js
```

Para sa network sa mainland China, maaaring gamitin ang AtomGit address na `https://atomgit.com/anydb/docker.git` bilang kapalit; para sa karagdagang impormasyon tungkol sa mga configuration option at parameter, tingnan ang [docker](https://atomgit.com/anydb/docker).

## Build at Run

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Patakbuhin ang mga test

Patakbuhin ang `./test.sh` sa root directory ng repository upang i-enable ang lahat ng feature, isagawa ang mga regular na test, at ibuod ang mga nabigo. Sa development, gamitin ang `-p` para pumili ng package at `--test` para pumili ng test group upang maiwasan ang pag-compile ng mga hindi kaugnay na test. Sa dulo, maaaring magdagdag ng fragment na pangalan ng test case.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Ang mga test case para sa permission, command, network, pipeline, at storage ng Valkey ay nasa ilalim ng `access`, `command`, `network`, `pipeline`, at `storage` ayon sa pagkakasunod-sunod. Ilagay ang mga bagong test case sa kaukulang directory at irehistro ang module sa `main.rs`. Ang mga test na nangangailangan ng hiwalay na global allocator ay kailangang i-compile nang mag-isa.

Ang management interface ay may sariling workspace; patakbuhin ang `./app/admin/test.sh` para suriin ang lokal na permission at read/write usage. Idagdag ang `--all` para sabay na i-verify ang aktwal na pagbubukas ng database, compute group, at billing flow; kailangan munang i-build ang `anydbd`.

### Configuration

Ang configuration file ay gumagamit ng format na [NestedText](https://nestedtext.org/) at pino-parse ng [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Ang key space prefix para sa API v2 na pinagsasaluhan ng lahat ng engine.
- `node_id`: Ang globally unique na numero ng compute node.
- `auto_create_keyspace`: Kung awtomatikong gagawin ng PD ang key space kung wala pa ito.
- `worker_core_cnt`: Bilang ng worker core. Awtomatikong maglalaan ang system ng isang karagdagang infrastructure core para sa CDC at GC.
- `admin_listen`: Ang listen address para sa management interface at monitoring metrics.
- `default_org_timeout`: Ang default timeout template para sa mga bagong gawang organization, na nasa millisecond (`0` ay nangangahulugang walang limitasyon).
- `tls_mode`: Ang transport security mode; sinusuportahan ang `disabled`, `allow`, at `require`. Ang huling dalawa ay nangangailangan ng sabay na configuration ng `tls_cert` at `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Mga hiwalay na configuration section para sa bawat engine; kinokontrol ng `enabled` ang pag-enable o pag-disable ng listen, at kinokonfigurang plaintext listen address ay `plain_listen`.
- `valkey.inline_value_max_byte`: Ang maximum na sukat para sa inline value storage; kung lumampas dito, ililipat ito sa chunked path.
- `tikv.pd_endpoint_li`: Isang listahan ng mga address ng PD node na pinaghihiwalay ng kuwit.

## Paunang Pag-compile para sa Release at Cross-Platform na Build

Sa bawat pag-push ng `pg-v*` na tag, sabay-sabay na ibubuo ng workflow sa isang Linux container ang anim na target na release package (`anydb.pg-<os>-<arch>.tar.zst` at `SHA256SUMS.txt`) para sa Linux, macOS, at Windows (MSVC), at ilalathala ang mga ito sa GitHub Releases.

Proseso ng lokal na dry-run build, pag-verify, at one-click na pag-release:

```bash
# Lokal na Docker cross-compilation at pag-verify ng lahat ng target (default: image source mula sa ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Tingnan o isagawa ang one-click na pag-release (i-update ang VERSION, i-commit, mag-tag, at i-push sa GitHub gamit ang SSH)
./dist.js --dry-run
./dist.js
```

Para sa mga layered na environment variable (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), periodic na pag-update ng image, at paliwanag sa workflow script, tingnan ang [Cross-Platform na Pag-release at Continuous Integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Para sa performance stress test at mga resulta ng paghahambing, tingnan ang [bench](https://atomgit.com/anydb/bench).
