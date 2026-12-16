# AnyDB

Ang AnyDB ay isang distributed, multi-protocol na database na ganap na isinulat sa Rust. Nakabatay ito sa [TiKV](https://github.com/tikv/tikv) key-value store at sa lock-free per-core scheduling, at sa kasalukuyan ay nag-aalok ng PostgreSQL (PG) at Valkey (Redis) bilang mga pangunahing linya, habang patuloy na pinapalakas ang shared org, catalog, transaction, index, at pundasyon para sa garbage collection. Ang MariaDB (MySQL) at Oracle (IvorySQL) ay mayroon pa ring mga implementasyon at pagsusukat, ngunit naka-disable ang mga ito sa default at inilipat sa roadmap.

Pinagsasama nito ang maraming protocol sa isang distributed storage, multi-tenancy, at metering na pundasyon, na nag-aalipin sa pangangailangan na mag-maintain ng magkakahiwalay na cluster para sa mga magkakaibang engine. Sinusuportahan din nito ang maayos na horizontal scaling hanggang sa tens-of-millions scale at kayang mag-host ng milyun-milyong idle connection.

Bukod sa pagpapatakbo bilang isang standalone na pangunahing database, maaaring direktang ikabit ang AnyDB bilang replica ng isang umiiral na PostgreSQL (PG) o Valkey (Redis) na pangunahing database para sa offsite backup, read-only analytics offloading, at incremental migration. Ang parehong mga kakayahan para sa MariaDB at Oracle ay nananatili sa roadmap.

## Suporta sa Protocol

Ang PostgreSQL at Valkey ay naka-enable sa server sa default at maaaring piliing alisin gamit ang mga Cargo feature flag. Ang MariaDB at Oracle ay hindi bahagi ng default feature set at nangangailangan ng tahasang opt-in. Bawat protocol ay nakikinig sa magkahiwalay na port at naghihiwalay ng sarili nitong Keyspace gamit ang isang configurable na prefix, na nagpapahintulot sa isang TiKV cluster na mag-host ng maraming AnyDB instance nang walang pagkagalit.

| Protocol | Default Port | Feature Flag | Default State | Saklaw ng Compatibility at Replication |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Enabled | PostgreSQL 19 protocol at bidirectional logical replication sa pamamagitan ng `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Enabled | Valkey 9.2 protocol (RESP2 sa default, na may RESP3 upgrade sa pamamagitan ng `HELLO 3`), Lua 5.1/Function (RESP2 sa default, na may RESP3 na naka-enable sa pamamagitan ng `setresp(3)`), at `PSYNC2`/AOF replication |
| MariaDB(MySQL) | `3306` | `mariadb` | Disabled, roadmap | MariaDB 11.8 protocol at bidirectional Binlog replication |
| Oracle(IvorySQL) | `1521` | `oracle` | Disabled, roadmap | Semantika batay sa [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protocol, at logical change streams |

Mayroong end-to-end regression test na sumasaklaw sa core workflow compatibility sa mga open-source application at administration tool, na nasa [compat](https://atomgit.com/anydb/compat).

## Mga Replica at Offsite Backup

Sa pamamagitan ng pagkuha sa native replication stream ng bawat protocol, kayang i-synchronize ng AnyDB ang data bilang isang replica nang hindi binabago ang mga umiiral na primary database o application code:

- Offsite disaster recovery backup: mag-subscribe sa mga pagbabago mula sa isang upstream primary sa mga magkaibang data center at itago nang sentral na pagkakasunod-sunod sa iisang TiKV cluster.
- Read-only at reporting offloading: asikasuhin ang mga read-only business query, statistical export, at backup pull upang mabawasan ang load sa source primary.
- Bidirectional loop prevention at phased cutover: gamitin ang mga transaction origin identifier upang maiwasan ang replication loop, na may suporta para sa dual-write comparison at cutover drill habang nagmi-migrate.

## Multi-Tenancy at Governance

- Org at database isolation: sumusuporta sa `u64` org identifier at `u64` database identifier. Ang isang idle na org ay kumokonsumo lamang ng humigit-kumulang 1 KB ng metadata at hindi binibigyan ng nakalaang thread o walang laman na Region.
- Connection scheduling at dehydration: ipinapatupad ang per-core pinning at lock-free network event loop gamit ang [hio](https://crates.io/crates/hio). Ang idle na connection state ay maaaring i-dehydrate at i-park upang mapanatiling nasa kontrol ang memory floor.
- Apat-na-antasing timeout governance: ang pinakamaliit na nonzero na value sa mga antas ng org, database, user, at session ang gagamitin bilang timeout limit, na nagbibigay ng pare-parehong limitasyon sa mga mabagal na query at matagal na transaction.
- Usage metering at cost allocation: nagbibigay ng real-time na statistics sa mga reads at writes, compute, at storage usage ayon sa org, database, at user, na nagpapadali sa pagbuo ng multi-org billing system.

## Malakihang Scale na Container at Chinese Word Segmentation

- Storage para sa daan-daang milyong container: ang mga Hash, Set, ZSet, List, Stream, at Bitmap container sa Valkey (Redis) ay hinahati sa mga versioned subkey at iniimbak sa TiKV. Ang malalaking container ay binubura sa pamamagitan ng version switching na pinagsasama ng asynchronous background cleanup, habang ang mga wakeup para sa blocking queue ay pinapatakbo ng change stream at inter-core notification.
- Chinese word segmentation at full-text search: parehong ginagamit ng SQL full-text search at Valkey Search ang [mcut](https://crates.io/crates/mcut) para sa Chinese word segmentation at ang [lexf](https://crates.io/crates/lexf) para sa word-form normalization upang bumuo ng inverted index.

## Roadmap: MariaDB at Oracle

Ang saklaw ng paghahatid na nakikita ng user para sa yugtong ito ay PostgreSQL, Valkey, at ang shared foundation. Ang MariaDB at Oracle protocol, dialect, system-view, replication, at compatibility suites ay mananatili sa repository at sa regression gate, ngunit hindi sila bahagi ng default na distribusyon:

- Ang mga default na Cargo features ng `app/srv` at `app/embed` ay naglalaman lamang ng `pg`, `valkey`, `builtin_all`, at `pg_abi`; ang pagbuo ng MariaDB o Oracle ay nangangailangan ng malinaw na `mariadb` o `oracle` feature.
- Ang mga configuration para sa container at lokal na development ay naka-default sa `mariadb.enabled` at `oracle.enabled` bilang `false`; maaaring i-on muli ang mga ito sa mga dedikadong integration configuration.
- Ang kanilang mga task card ay matatagpuan sa ilalim ng `issue/next/`, na naka-grupo ayon sa compatibility suite, administrasyon, replication, mga aplikasyon sa ecosystem, at performance. Ang kasalukuyang main line ay hindi nagpapadala ng sabay-sabay na lane para sa mga ito.
- Patuloy na ginagamit ng `./test.sh` at `./sh/clippy.sh` ang `--all-features`, kaya ang mga umiiral na test para sa parehong engine ay nananatiling isang no-regression gate sa halip na isang kasalukuyang acceptance target.

Ang muling pag-enable sa mga ito ay nangangailangan ng pagubos sa P0/P1 backlog ng PostgreSQL, Valkey, at shared foundation, pagbibigay ng kahit isang reproducible na acceptance path mula sa totoong aplikasyon, at pagkumpirma na hindi na nila muling sasakupin ang mga shared executor o protocol path.

## Estruktura ng Module

| Direktoryo | Mga Responsibilidad |
| --- | --- |
| `core/` | Mga uri na hindi nakadepende sa protocol, arithmetic coding, tuple serialization, at vectorized expression evaluation |
| `codec/` | Mga tool para sa binary encoding at code generation |
| `kv/` | TiKV gRPC transport layer, flow control, Keyspace handles, at transaction coordination |
| `engine/` | Catalog metadata, AutoID, mga index, transactional storage, online DDL, partitioning, at full-text search |
| `pg/` | PostgreSQL wire protocol, network ingress, SPI, logical replication, at server |
| `sql/` | SQL parsing, optimizer, pagbuo ng execution plan, system views, procedural languages, at triggers |
| `plugin/` | Mga built-in na extension plugin at mga PG C ABI compatibility adapter |
| `app/` | Embedded runtime, service daemon, at mga command-line tool |
| `tests/` | Mga core compatibility evaluation at end-to-end validation test case |

## Mabilis na Pagsisimula gamit ang mga Container

I-clone ang standalone na [AnyDB container deployment repository](https://github.com/anydb-run/docker) para magpatakbo ng isang demo cluster o isang lokal na development environment na may built-in na console sa isang click:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal na core cluster (ang data persistence ay naka-mount sa ./data/pd at ./data/tikv)
./up.js

# O ilunsad ang one-click na lokal na dev environment na may passwordless na pgAdmin 4 at phpMyAdmin console
./dev.js
```

Para sa mga network sa mainland China, maaari mong gamitin ang AtomGit URL na `https://atomgit.com/anydb/docker.git` bilang kapalit; tingnan ang [docker](https://atomgit.com/anydb/docker) para sa karagdagang impormasyon tungkol sa mga opsyon at parameter sa configuration.

## Pagbuo at Pagpapatakbo

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Ang mga configuration file ay gumagamit ng format na [NestedText](https://nestedtext.org/) at sinusuri ng [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Pangalan ng Keyspace para sa API v2.
- `auto_create_keyspace`: kung awtomatikong gagawin ang Keyspace sa pamamagitan ng PD kung wala ito.
- `worker_core_cnt`: bilang ng mga worker core. Isang karagdagang infrastructure core ang awtomatikong ilalaan para sa CDC at GC.
- `plain_listen`: address para sa pakikinig ng mga plaintext service.
- `admin_listen`: address para sa pakikinig ng administration interface at mga monitoring metric.
- `default_org_timeout`: default na timeout template para sa mga bagong gawang org, sa millisecond (`0` ay nangangahulugang walang limitasyon).
- `tls_mode`: mode ng transport security; sinusuportahan ang `disabled`, `allow`, at `require`.
- `tikv.pd_endpoint_li`: listahan ng mga address ng PD node na pinaghihiwalay ng kuwit.

Tingnan ang [bench](https://atomgit.com/anydb/bench) para sa mga performance stress test at comparative result.
