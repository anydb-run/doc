<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="I-click para subukan ang AnyDB multi-protocol distributed database" />
    </picture>
  </a>
</p>

# AnyDB

Ang AnyDB ay isang multi-protocol na database na isinulat nang buo sa Rust, na binuo sa isang pinag-isang key-value storage interface, isang single-core shared lock-free runtime, at isang lokal na high-density storage engine.

Pinagsasama nito ang maraming protocol sa isang pinag-isang storage engine, multi-tenancy, at pundasyon para sa pagsukat ng paggamit, kaya hindi na kailangang magpanatili ng magkakahiwalay na instance para sa iba't ibang engine. Sinusuportahan nito ang maayos na pag-scale at pansamantalang paghinto (dehydration) ng milyun-milyong idle na koneksyon.

Bukod sa pagpapatakbo bilang isang standalone na pangunahing database, maaari ring direktang i-mount ang AnyDB bilang replica ng isang umiiral na PostgreSQL (PG) o Valkey (Redis) primary para sa off-site backup, read-only analytics offloading, at incremental migration. Ang katumbas na mga kakayahan para sa MariaDB at Oracle ay kasalukuyan pang nasa roadmap.

## Suporta sa Protocol

Ang PostgreSQL at Valkey ay naka-enable na sa server sa default at maaaring bawasan ayon sa pangangailangan sa pamamagitan ng mga Cargo feature flag. Ang MariaDB at Oracle ay hindi bahagi ng default feature set at dapat na hayagang i-enable. Bawat protocol ay nakikinig sa sarili nitong port at inihihiwalay ang nakalaang data range nito sa pamamagitan ng mga keyspace prefix, na nagpapahintulot sa isang instance na mag-host ng maraming workspace nang walang interference.

- PostgreSQL (`pg`, naka-enable sa default, default port `5432`): PostgreSQL 19 protocol at bidirectional logical replication na nakabase sa `pgoutput`.
- Valkey (`valkey`, naka-enable sa default, default port `6379`): Valkey 9.2 protocol (RESP2 sa default, ina-upgrade sa RESP3 sa pamamagitan ng `HELLO 3`), Lua 5.1/functions (RESP2 sa default, naka-enable ang RESP3 sa pamamagitan ng `setresp(3)`), at `PSYNC2`/AOF replication.
- MariaDB (`mariadb`, hindi naka-enable sa default, nasa roadmap, default port `3306`): MariaDB 13.2 protocol at bidirectional Binlog replication.
- Oracle (`oracle`, hindi naka-enable sa default, nasa roadmap, default port `1521`): Semantika na nakabase sa [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protocol, at logical change streams.

End-to-end na mga regression test na sumasaklaw sa compatibility sa mga pangunahing workflow ng mga open-source na application at management tool; tingnan ang [compat](https://atomgit.com/anydb/compat) para sa mga detalye.

## Replication & Off-Site Backup

Sa pamamagitan ng pag-absorb sa mga native na replication stream ng bawat protocol, kayang i-synchronize ng AnyDB ang data bilang isang replica nang hindi binabago ang kasalukuyang mga primary database o application code:

- Cross-datacenter disaster recovery backup: Mag-subscribe sa mga pagbabago sa mga upstream na primary database sa iba't ibang data center at i-persist ang mga ito sa pinag-isang key-value store.
- Read-only at reporting offload: Asikasuhin ang mga read-only na business query, pag-export ng statistics, at pagkuha ng backup para mabawasan ang load sa source primary.
- Pag-iwas sa bidirectional loop at phased cutover: Gamitin ang mga transaction origin identifier para maiwasan ang mga replication loop, na sumusuporta sa dual-write comparison at mga cutover drill habang nagmi-migrate.

## Multi-Tenancy at Governance

- Organisasyon at database isolation: Sinusuportahan ang `u64` na organization identifier at `u64` na database identifier. Ang isang idle na organisasyon ay kumukonsumo ng humigit-kumulang 1 KB ng metadata at hindi naglalaan ng nakalaang mga thread o arena.
- Connection scheduling at state dehydration: Ang per-core binding at lock-free network event loop ay ipinatupad sa pamamagitan ng [hio](https://crates.io/crates/hio). Ang idle na state ng koneksyon ay maaaring i-dehydrate at isuspinde upang mapanatili ang memory baseline sa loob ng makatwirang limitasyon.
- Apat na antas na timeout governance: Ang pinakamaliit na non-zero na value sa mga antas ng organisasyon, database, user, at session ang nagsisilbing timeout ceiling, na nagpapataw ng pare-parehong limitasyon sa mga mabagal na query at matagal na tumatakbong transaction.
- Usage metering at cost allocation: Ang paggamit sa read/write, compute, at storage ay sinusubaybayan nang real-time bawat organisasyon, database, at user, na nagpapadali sa mga multi-organization billing system.

## Ultra-Large Containers & Chinese Word Segmentation

- Container storage sa sukat na daan-daang milyon: Ang mga container na Hash, Set, ZSet, List, Stream, at Bitmap sa Valkey (Redis) ay hinihiwalay sa mga versioned sub-key at iniimbak sa key-value store. Ang malalaking container ay binubura sa pamamagitan ng version switching kasama ng asynchronous background cleanup, habang ang paggising ng blocking queue ay pinapatakbo ng mga change stream at inter-core notification.
- Chinese word segmentation at full-text search: Parehong ginagamit ng SQL full-text search at Valkey Search ang [mcut](https://crates.io/crates/mcut) para sa Chinese word segmentation at ang [lexf](https://crates.io/crates/lexf) para sa lemmatization upang bumuo ng mga inverted index.

## Roadmap: MariaDB & Oracle

Kasama sa saklaw ng paghahatid na nakikita ng user para sa yugtong ito ang PostgreSQL, Valkey, at shared infrastructure. Ang mga protocol, diyalekto, system view, replication, at compatibility suite para sa MariaDB at Oracle ay nananatili sa codebase at sa mga regression test gate, ngunit hindi kasama sa default na distribusyon:

- Ang mga default na Cargo feature para sa `app/srv` at `app/embed` ay kinabibilangan lamang ng `pg`, `valkey`, `builtin_all`, at `pg_abi`; ang pag-build ng MariaDB o Oracle ay nangangailangan ng hayagang pag-enable sa `mariadb` o `oracle` feature.
- Ang mga configuration para sa container at lokal na development ay naka-default sa `false` para sa `mariadb.enabled` at `oracle.enabled`; maaaring i-enable muli ang mga ito sa pamamagitan ng mga dedikadong integration profile.
- Ang mga kaugnay na task card ay matatagpuan sa ilalim ng `issue/next/`, na naka-grupo ayon sa mga kategorya tulad ng compatibility suite, administrasyon, replication, mga aplikasyon sa ecosystem, at performance. Wala pang nakatalagang parallel development track para sa mga ito sa kasalukuyang mainline.
- Gumagamit pa rin ang `./test.sh` at `./sh/clippy.sh` ng `--all-features`, kaya ang mga umiiral na test para sa parehong engine ay nananatiling regression test gate sa halip na kasalukuyang acceptance criterion.

Upang muling i-enable ang mga ito, kailangan munang makumpleto ang mga P0/P1 backlog item para sa PostgreSQL, Valkey, at shared infrastructure; kailangan ding magbigay ng kahit isang reproducible na acceptance path para sa isang tunay na aplikasyon, at kailangang makumpirma na hindi na sila muling mag-aagawan sa shared executor o protocol path.

## Estruktura ng Module

- `core/`: Mga protocol-agnostic na primitive type, arithmetic encoding, tuple serialization, full-text infrastructure, at vectorized expression evaluation.
- `net/`: Mga shared na network primitive at pagbuo ng listener sa iba't ibang protocol.
- `kv/`: Pinag-isang storage interface (`spi`), mga compact format, lokal na LSM engine, MVCC transaction, shard routing, RPC, at asynchronous compression.
- `engine/`: Catalog metadata, AutoID, mga index, transactional storage, online DDL, partitioning, full-text search, organization directory, usage metering, at change data capture.
- `sql/`: Mga SQL dialect, intermediate representation, plan optimization, executor, virtual machine, at mga trigger.
- `db/pg/`: PostgreSQL protocol, parsing, binding, network access, engine, system view, at logical replication.
- `db/valkey/`: Valkey protocol, storage, server, replication, queue, Lua, JSON, at search.
- `db/mariadb/`, `db/oracle/`: Ang protocol at implementasyon ng MariaDB at Oracle na nasa roadmap.
- `plugin/`: Mga built-in na extension plugin at mga adapter na tugma sa PG C ABI.
- `app/`: Embedded runtime, mga service daemon, management interface, at mga command-line tool.
- `dev/`: Mga test stub at mga runtime na pantulong sa development.
- `tests/`: Mga test case para sa pangunahing pagsusuri ng compatibility at end-to-end na pagpapatunay.

## Mabilis na pagsisimula gamit ang mga container

I-clone ang standalone na [AnyDB container deployment repository](https://github.com/anydb-run/docker) para magpatakbo ng lokal na single-node o built-in na console development environment sa pamamagitan ng isang command:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal na single-node service (ang data ay nape-persist sa ./data/anydb)
./up.js

# O simulan ang isang one-click na lokal na development environment na may kasamang mga password-less na pgAdmin 4, phpMyAdmin, at DbGate consoles
./dev.js
```

Para sa mga network sa mainland China, maaari mong gamitin ang AtomGit address na `https://atomgit.com/anydb/docker.git` bilang kapalit; para sa karagdagang impormasyon tungkol sa mga opsyon at parameter sa configuration, tingnan ang [docker](https://atomgit.com/anydb/docker).

## Pagbuo at Pagpapatakbo

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Patakbuhin ang mga test

Patakbuhin ang `./test.sh` sa root ng repository upang i-enable ang lahat ng feature, patakbuhin ang mga regular na test, at ibuod ang mga failure. Habang nagde-develop, gamitin ang `-p` upang pumili ng mga package at `--test` upang pumili ng mga grupo ng test, upang maiwasan ang pag-compile ng mga hindi kaugnay na test. Maaari mong magdagdag ng isang bahagi ng pangalan ng test case sa dulo.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Ang mga test case para sa permission, command, network, pipeline, at storage ng Valkey ay nasa ilalim ng `access`, `command`, `network`, `pipeline`, at `storage`, ayon sa pagkakasunod-sunod. Ilagay ang mga bagong test case sa kaukulang directory at irehistro ang module sa `main.rs`. Ang mga test na nangangailangan ng isang independiyenteng global allocator ay dapat i-compile nang hiwalay.

Ang management interface ay may sariling workspace; patakbuhin ang `./app/admin/test.sh` upang i-verify ang lokal na mga permission at usage read/write. Ang pagdaragdag ng `--all` ay magve-verify din ng aktwal na paglikha ng database, mga compute group, at mga metering workflow, ngunit kailangan mong munang i-build ang `anydbd`.

### Configuration

Ang mga configuration file ay gumagamit ng format na [NestedText](https://nestedtext.org/) at sinusuri ng [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Ang prefix ng keyspace na ibinabahagi sa mga engine.
- `node_id`: Ang globally unique na identifier ng node.
- `auto_create_keyspace`: Kung awtomatikong lilikha ng keyspace kung wala pa ito.
- `worker_core_cnt`: Ang bilang ng mga worker core. Awtomatikong maglalaan ang system ng isang karagdagang infrastructure core para sa CDC at GC.
- `admin_listen`: Ang listen address para sa management interface at mga monitoring metric.
- `default_org_timeout`: Ang default na template ng timeout para sa mga bagong gawang organisasyon, sa millisecond (`0` ay nangangahulugang walang hanggan).
- `tls_mode`: Ang mode ng transport security; sinusuportahan ang `disabled`, `allow`, at `require`, at ang huling dalawa ay nangangailangan na parehong naka-configure ang `tls_cert` at `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Mga independiyenteng seksyon ng configuration para sa bawat engine; kinokontrol ng `enabled` kung naka-enable ang listener, at kinokonfigure ng `plain_listen` ang plaintext listen address.
- `valkey.inline_value_max_byte`: Ang maximum na laki para sa pag-inline ng mga value; ang mga value na lumampa sa limitasyong ito ay pipunta sa chunked path.

## Mga Precompiled na Release at Cross-Platform na Build

Sa bawat pag-push ng `pg-v*` tag, sabay-sabay na ginagawa ng workflow ang mga release package para sa anim na target sa Linux, macOS, at Windows (MSVC) sa loob ng isang Linux container (`anydb.pg-<os>-<arch>.tar.zst` at `SHA256SUMS.txt`) at ina-publish ang mga ito sa GitHub Releases.

Proseso ng lokal na dry-run build, pagsusuri, at one-click na release:

```bash
# Cross-compile at i-verify ang lahat ng target nang lokal gamit ang Docker (gagamit ito ng mirror source ng ci/env/local.env bilang default)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# I-preview o isagawa ang one-click na release (i-update ang VERSION, i-commit, i-tag, at i-push sa GitHub gamit ang SSH)
./dist.js --dry-run
./dist.js
```

Para sa mga layered environment variable (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), nakasedyudong pag-update ng image, at dokumentasyon ng workflow script, tingnan ang [Cross-Platform Release and Continuous Integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Para sa mga resulta ng performance stress test at paghahambing, tingnan ang [bench](https://atomgit.com/anydb/bench).
