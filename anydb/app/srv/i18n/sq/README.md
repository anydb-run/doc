# anydbd

`anydbd` është demoni i shërbimit anydb: lidh dëgjuesit PostgreSQL në `N` bërthama pune, ndërsa një bërthamë Infra e pavarur mbart CDC-në e katalogut, GC-në dhe faturimin, dhe ofron njëkohësisht skajin e menaxhimit Prometheus.

Është i synuar për skenarë ku duhet ekzekutuar një shërbim i pajtueshëm me PostgreSQL me shumë qiraorë në një makinë të vetme ose në kontejner. Çdo bërthamë pune lidh dëgjuesin e vet `SO_REUSEPORT`, pa orkestrim qendror; çdo sesion i përket vetëm një bërthame.

Nisja e një klasteri real kalon përmes `server::run_topology`: `anydb::run_topology` ndërton një topologji lidhjesh `N + 1` (bërthama Infra + bërthamat e punës), çdo bërthamë pune lidh dëgjuesin e vet dhe bërthama e parë e punës mbart edhe skajin e menaxhimit. Konfigurimi `--mock` vazhdon të përdorë `serve` me një fije të vetme, për t'u drejtuar drejtpërdrejt nga testet deterministe.

Kur aktivizohen njëkohësisht disa veçori motorësh, e njëjta bërthamë pune, përveç lidhjes me dëgjuesin PostgreSQL, lidh edhe portet e parazgjedhura për motorët e tjerë sipas deskriptorit `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); të gjitha protokollet ndajnë të njëjtin cikël ngjarjesh `hio`. Përpunimi i protokolleve të motorëve jo-PostgreSQL do të integrohet më vonë nga crate-t përkatëse të shërbimit; montimi aktual merret me dëgjimin, numrin e bërthamave të punës dhe mbylljen e butë.

Veçoria `pg` aktivizon njëkohësisht shërbimin Wire dhe skajin e menaxhimit; kur aktivizohet vetëm `mariadb`, `oracle` ose `valkey`, `serve` lidh vetëm portin e parazgjedhur të motorit përkatës dhe skaji i menaxhimit nuk është i disponueshëm. Çdo veçori e vetme mund të kompilohet në mënyrë të pavarur, pa tërhequr grumbuj protokollësh të palidhura.

## Plugje të personalizuara

`ServerApp` ngarkon si parazgjedhje të gjitha zgjerimet e integruara të aktivizuara nga veçoritë aktuale dhe mund të shtojë mbi to zgjerime të personalizuara. Plugjet pa gjendje instalohen automatikisht gjatë nisjes nga `with_auto_plugin`, ndërsa `with_plugin` vetëm regjistron zgjerimin dhe pret `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Shembull i zgjerimit të personalizuar")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugjet që mbajnë gjendje brenda bërthamës, si `Rc` dhe `Cell`, përdorin `with_plugin_factory` ose `with_auto_plugin_factory`; mbyllja e fabrikës transmetohet ndërmjet bërthamave, vetë instancat e plugut nuk kërkohet të jenë `Send` dhe rindërtohen nga çdo bërthamë pune:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Shembullin e plotë shihni në `examples/custom_plugin.rs`.

Zgjerimet e integruara që nuk nevojiten mund të hiqen në `Cargo.toml`, duke ruajtur veçoritë e kërkuara të motorit:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Nga `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` dhe `hstore` kompilohen vetëm ato që aktivizohen; zgjerimet e paaktivizuara dhe varësitë e tyre nuk përfshihen në binar.

## Ndërtimi dhe ekzekutimi

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` përdor një klaster determinist brenda procesit, i përshtatshëm për zhvillim dhe teste integrimi. Kur ky parametër mungon, lexohet `--pd-endpoint-li`, keyspace-i zgjidhet përmes PD-së, store-t zbulohen dhe krijohet një klient real TiKV.

Ndalimi i procesit bëhet me `SIGTERM` ose `SIGINT`: shërbimi ndalon pranimin e lidhjeve të reja, lidhjet e papuna mbyllen pasi marrin `FATAL 57P01`; sesionet ende aktive presin më së shumti `--shutdown-grace-ms` dhe, pas skadimit të afatit, anulohen dhe çlirohen përmes një tokeni ndërprerjeje.

`anydb_conn{state="active"|"idle"}` në `/metrics` merret nga secili `ServerStat` dhe pasqyron numrin aktual të sesioneve dhe lidhjeve të parkuara, jo numrin e ekzekutimeve të deklaratave.

## Vija e komandës

- `--config <PATH>`: lexon skedarin e konfigurimit `.nt`.
- `--keyspace <NAME>`: emri i keyspace-it për API v2, parazgjedhurisht `anydb`.
- `--keyspace-id <24-BIT>`: identifikues i qartë i keyspace-it.
- `--auto-create-keyspace <true|false>`: krijon keyspace-in përmes PD API v2 kur mungon, i aktivizuar si parazgjedhje; `false` i qartë zëvendëson vlerën e parazgjedhur.
- `--worker-core-cnt <N>`: numri i bërthamave të punës SQL; ka edhe 1 bërthamë Infra.
- `--pin-cpu-li <0,2,4>`: listë e qartë e lidhjeve me CPU.
- `--default-tenant-timeout <MS>`: model për kohëzgjatjen gjatë krijimit me `CREATE TENANT`, `0` si parazgjedhje nënkupton pa kufi.
- `--tls-mode <disabled|allow|require>`: mënyra e sigurisë së transmetimit; `disabled` i qartë nuk do të ndryshohet nga çifti i certifikatave në `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certifikata dhe çelësi privat i serverit.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresat e dëgjimit për tekst të thjeshtë dhe TLS të veçantë; të dyja janë aktive njëkohësisht.
- `--admin-listen <ADDR>`: adresa e skajit të menaxhimit, parazgjedhurisht `127.0.0.1:9187`.
- `--pg-port <PORT>`: porti në emrin e skedarit socket lokal.
- `--uds-dir <DIR>`: drejtoria e socket-ëve lokalë; pas caktimit dëgjohet shtesë `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: afati i mbylljes, parazgjedhurisht `30000`.
- `--grpc-compression <none|gzip>` dhe `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: kompresimi gRPC i TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: cache-i i AutoID.
- `--pd-endpoint-li <A,B>`: adresat PD të ndara me presje.
- `--mock`: përdor një klaster determinist brenda procesit.

Prioriteti është i fiksuar si vijon: linja e komandave > skedarët `.nt` > vlera e paracaktuar e integruar.

## Skedari i konfigurimit

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Si `autoid.max_entries` ashtu edhe `autoid.max_entry` mund të përdoren; të dyja janë ekuivalente.

`default_tenant_timeout` ndikon vetëm te shablloni i krijimit kur `CREATE TENANT` nuk specifikon shprehimisht një kufi; nuk është kufi i fortë gjatë ekzekutimit.

## Interfaca administrative

- `GET /healthz`: kontrolli i gatishmërisë, kthen `ok`.
- `GET /livez`: kontrolli i funksionimit, kthen `ok`.
- `GET /metrics`: formati tekstual i Prometheus-it, që përfshin numrin e lidhjeve, vonesën e TSO-së, `slow_score` të TiKV-së, vonesën e CDC-së, shkrimin e faturimit, kthimin prapa të paging/bucket, analizimin e kyçjeve, ripërpjekjet e Region-it dhe vonesën e replikimit. Numri i lidhjeve dhe i kërkesave vijnë nga numëruesit në kohë reale të bërthamave të punës dhe ndryshojnë menjëherë pas pyetjes.

Çdo lidhje me interfacën administrative përpunohet në një detyrë të pavarur; leximi i kryeve ka një afat kohor, numri i përpunimeve paralele ka një kufi, ndërsa klientët e ngadaltë nuk bllokojnë `/metrics`, `/healthz` apo `/livez`.

## Rrjeti dhe bërthama

Monitoruesi aktivizon `SO_REUSEPORT` dhe `TCP_DEFER_ACCEPT`, ndërsa për lidhjet cakton keep-alive dhe, sa më të jetë e mundur, `TCP_USER_TIMEOUT`. Mbështetet vetëm te rregullimi automatik i sysctl me `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, pa e kufizuar `SO_RCVBUF` dhe duke shmangur çaktivizimin e rregullimit automatik të dritares së marrjes.
