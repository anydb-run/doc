# anydbd

`anydbd` është demoni i shërbimit anydb: lidh dëgjuesit PostgreSQL në `N` bërthama pune, ndërsa një bërthamë Infra e pavarur mbart CDC-në e katalogut, GC-në dhe faturimin, dhe ofron njëkohësisht skajin e menaxhimit Prometheus.

Është e destinuar për skenarët ku nevojitet ekzekutimi i shërbimeve të përputhshme me PostgreSQL për disa organizata në një makinë të vetme ose në një kontejner. Çdo bërthamë pune lidhet me dëgjuesin e vet `SO_REUSEPORT`, pa ndonjë ndarës qendror; çdo seancë i përket vetëm një bërthame.

Nisja e klasterit real kalon nëpërmjet `server::run_topology`: `anydb::run_topology` krijon topologjinë e lidhjeve `N + 1` (bërthama Infra + bërthamat e punës), çdo bërthamë pune lidhet me dëgjuesin e vet dhe bërthama e parë e punës mbart njëkohësisht skajin e administrimit.

Kur aktivizohen njëkohësisht disa veçori motorësh, e njëjta bërthamë pune, përveç lidhjes me dëgjuesin PostgreSQL, lidh edhe portet e parazgjedhura për motorët e tjerë sipas deskriptorit `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); të gjitha protokollet ndajnë të njëjtin cikël ngjarjesh `hio`. Përpunimi i protokolleve të motorëve jo-PostgreSQL do të integrohet më vonë nga crate-t përkatëse të shërbimit; montimi aktual merret me dëgjimin, numrin e bërthamave të punës dhe mbylljen e butë.

Veçoria `pg` aktivizon njëkohësisht shërbimin Wire dhe skajin e menaxhimit; kur aktivizohet vetëm `mariadb`, `oracle` ose `valkey`, `serve` lidh vetëm portin e parazgjedhur të motorit përkatës dhe skaji i menaxhimit nuk është i disponueshëm. Çdo veçori e vetme mund të kompilohet në mënyrë të pavarur, pa tërhequr grumbuj protokollësh të palidhura.

## Menaxhimi i organizatave dhe grupet e llogaritjes

Në një vendosje të posaçme, mund të vendoset `ANYDB_VALKEY_PLANE=sys` për të hapur katalogun e organizatave, ose `usage` për të hapur kërkimin e përdorimit të kësaj organizate. Të dyja vendosen veçmas, duke përdorur hapësira të pavarura çelësash dhe kredenciale. Gjatë nisjes duhet të jepet `ANYDB_VALKEY_PASSWORD`. Kur nuk caktohet asnjë përdorim, dëgjuesit e zakonshëm nuk ofrojnë këto komanda. `SELECT` nuk mund të ndërrojë përdorimin. Shihni [Ndërfaqen e administrimit](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) për hollësi.

Gjendja e çaktivizimit të organizatës ruhet në hapësirën e sistemit të çelësave. Kur katalogu i PostgreSQL-it ndahet nga katalogu i sistemit, nyjet e punës abonohen shtesë ndaj metadhave të organizatave dhe i rikthejnë abonimet sipas përparimit të tyre. Valkey ripërdor rrjedhën e ndryshimeve të sistemit. Pas dorëzimit të çaktivizimit, çdo nyje i mbyll lidhjet e vjetra vetëm pasi merr njoftimin. Llogaritë e administrimit dhe ato të vetëmleximit të përdorimit të vendosura veçmas duhet t'u hiqen privilegjet më tej.

Prototipi përdor forma të reja për regjistrimet e organizatave dhe të bazave të të dhënave. Gjatë kalimit të versionit përdoret një hapësirë bosh çelësash, dhe grupet e llogaritjes si edhe lejet e llogarive inicializohen nga e para. Shërbimi nuk i migron automatikisht të dhënat e vjetra.

Vendosni njëkohësisht `ANYDB_POLICY_SOCKET` dhe `ANYDB_POLICY_PASSWORD` që bërthamat e punës të PostgreSQL-it dhe Valkey-t të lexojnë bibliotekën e administrimit përmes soketeve vendore. Fillimisht aktivizoni llogarinë e vetëmleximit të shërbimit me `anydb_admin::AdminExt::set_policy_password`. Mungesa ose vlera bosh e ndonjërit prej ndryshoreve shkakton gabim. Kur të dyja nuk janë vendosur, përdoret grupi vendor parazgjedhur dhe kufiri kohor i CPU-së për kërkesën e vetme është 1 sekondë.

Çdo bërthamë pune mban në kosh kufirin kohor të organizatave dhe përdoruesve të lidhur me të. Përdoruesit e palidhur kanë grupin e vetëmleximit 1. Platforma përdor numra grupesh për të konfiguruar hash-in `group`; llogaritë e organizatave janë vetëmlexuese. Gjatë leximit të parë bashkohen kërkesat konkurrente dhe kur koshja trafsë nuk nevojitet pritje nga biblioteka e administrimit. Përdoruesit aktivë shkaktojnë rifreskim në sfond pasi koshja mbushet për 2.5 sekonda, ndërsa pas 5 sekondash duhet patjetër të merret vlera e re. Përdoruesit në qetësi nuk shkaktojnë sondazhe periodike.

Leximi i grupit përfshin pritje në radhë deri në maksimum 2 sekonda; koha e pritjes nuk përfshihet në CPU-në e shërbimit. Kur nuk ka një politikë të vlefshme, ekzekutimi refuzohet dhe PostgreSQL-ja i kthen prapa transaksionet e hapura. Kërkesat e nisura vazhdojnë të përdorin buxhetin fillestar. Konfigurimi i grupit nuk i ndryshon lejet e bibliotekës as përdorimin historik.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Nisni fillimisht PD-në dhe TiKV-në. Caktoni adresën e PD-së përmes `--pd-endpoint-li` ose të skedarit të konfigurimit. Shërbimi përmes PD-së e zgjidh hapësirën e çelësave dhe lidhet me TiKV-në; gjatë krijimit të parë të hapësirës së çelësave duhet të aktivizohet `--auto-create-keyspace`.

Ndalimi i procesit bëhet me `SIGTERM` ose `SIGINT`: shërbimi ndalon pranimin e lidhjeve të reja, lidhjet e papuna mbyllen pasi marrin `FATAL 57P01`; sesionet ende aktive presin më së shumti `--shutdown-grace-ms` dhe, pas skadimit të afatit, anulohen dhe çlirohen përmes një tokeni ndërprerjeje.

`anydb_conn{state="active"|"idle"}` në `/metrics` merret nga secili `ServerStat` dhe pasqyron numrin aktual të sesioneve dhe lidhjeve të parkuara, jo numrin e ekzekutimeve të deklaratave.

### Ndërtimi për debugim

Në zonën e punës, ndërtimet e zhvillimit dhe të testimit të `anydb_srv` aktivizojnë optimizimin e nivelit të parë, duke ruajtur pretendimet e debugimit dhe zgjerimin e përjashtimeve. Kjo zvogëlon tabelën e zgjerimit të stakut për ndërtimin e protokollit të plotë dhe shmang tejkalimin e intervalit të zhvendosjes së formatit kompakt të zgjerimit të macOS.

Mund të ndërtohet shërbimi me `cargo build -p anydb_srv --all-features --bin anydbd`, pastaj të ekzekutohet `size -m target/debug/anydbd` për të parë madhësinë e `__eh_frame`.

## Vija e komandës

- `--config <PATH>`: lexon skedarin e konfigurimit `.nt`.
- `--keyspace <NAME>`: emri i keyspace-it për API v2, parazgjedhurisht `anydb`.
- `--keyspace-id <24-BIT>`: identifikues i qartë i keyspace-it.
- `--auto-create-keyspace <true|false>`: krijon keyspace-in përmes PD API v2 kur mungon, i aktivizuar si parazgjedhje; `false` i qartë zëvendëson vlerën e parazgjedhur.
- `--worker-core-cnt <N>`: numri i bërthamave të punës SQL; ka edhe 1 bërthamë Infra.
- `--pin-cpu-li <0,2,4>`: listë e qartë e lidhjeve me CPU.
- `--default-org-timeout <MS>`: model i periudhës së krijimit për `CREATE ORG`; vlera parazgjedhuse `0` do të thotë pa kufizim.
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

Prioriteti është i fiksuar si vijon: linja e komandave > skedarët `.nt` > vlera e paracaktuar e integruar.

## Skedari i konfigurimit

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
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
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Si `autoid.max_entries` ashtu edhe `autoid.max_entry` mund të përdoren; të dyja janë ekuivalente.

`default_org_timeout` ndikon vetëm te modeli i periudhës së krijimit kur `CREATE ORG` nuk cakton shprehimisht një kufi; nuk është kufi i fortë gjatë ekzekutimit.

## Shkrimi në grupe i përdorimit

`usage.flush_interval_ms` kontrollon intervalin me të cilin sfondi shkruan përdorimin në TiKV; parazgjedhur është 60 sekonda. Kërkimet kontrollojnë në kohë reale kufirin kohor të CPU-së sipas grupit të llogaritjes. Të dyja konfigurimet janë të pavarura.

Baza e të dhënave të shërbimit i mbledh nanosekundat e CPU-së sipas numrit të qëndrueshëm të përdoruesit për çdo thread; përdoruesit e panjohur renditen në një kolonë të veçantë. Ruajtja llogaritet sipas ndryshimit neto vendor të çdo procesi; çdo minutë kontrollohet nëse shtimi ose zvogëlimi ka arritur 128 MB, ndërsa pjesa e mbetur dorëzohet në orën e plotë UTC. Katalogu i organizatave dhe baza e posaçme për kërkimin e përdorimit nuk lidhen me radhën e faturimit. Statistikat diagnostikuese që skaji i administrimit i shfaq sipas rolit nuk shkruhen më në bazën e faturimit.

I njëjti mbledhës bashkon shtesat e organizatave të ndryshme dhe fillon matjen e kohës pasi merr shtesën e parë. Kërkimet e vazhdueshme nuk e shtyjnë dorëzimin. Në qetësi nuk shkruhet përdorimi i bazës së të dhënave; çdo nyje e çdo motori e përditëson përparimin e dorëzimit vetëm në orën e plotë. Kur zërat për t'u shkruar arrijnë gjysmën e kapacitetit, gjatë rifreskimit të shprehur ose gjatë mbylljes normale, përpiqet të dorëzohet paraprakisht. Çdo rifreskim ndahet në blloqe sipas hapësirës së synuar të çelësave; në rast dështimi, ripërdoret numri i grupit për përpjekje të mëtejshme.

Shërbimi i PostgreSQL-it me një cikël të vetëm eventesh merr shtesat bashkë me rrahjet e zemrës çdo 10 sekonda dhe kontrollon nëse ka skaduar koha. Me konfigurimin parazgjedhur, shtesat që sapo kanë humbur një rrahje zemre mund të presin rreth 70 sekonda para se të fillojnë të shkruhen. Shërbimet me shumë bërthama e zgjojnë mbledhësin sapo marrin shtesat.

Kur mbyllet një PostgreSQL me shumë bërthama, pritet që bërthamat e punës të përfundojnë dhe të marrin shtesat e mbetura. Valkey para se dëgjuesi i shërbimit të niset pret që ana e shkrimit të regjistrohet; gjatë mbylljes normale pret deri në 1 sekondë për të zbrazur radhën. Edhe në rast skadence, përpiqet të dorëzojë të dhënat e marra dhe lë gjendjen e mungesës së raportit. Dalja e papritur e procesit mund të humbasë shtesat e padorëzuara. Shkurtimi i intervalit zvogëlon dritaren e rrezikut gjatë funksionimit normal, por rrit edhe numrin e shkrimeve.

## Publikimi i përdorimit për çdo bazë të dhënash

Një sfond i besueshëm thërret `server::ledger::publish_database`, duke i kaluar ruajtjen e përdorimit të hapësirës së çelësave të shërbimit, lidhjen me bazën e faturimit, dëshminë e hapjes së bazës së verifikuar nga katalogu dhe `end_hour`. Çdo bazë përpunohet nga një detyrë publikimi sipas rendit kohor. Kërkimet e zakonshme nuk lidhen me bazën e faturimit.

- `end_hour` është ora përfundimtare që nuk përfshihet në statistika. Përmbledhja bëhet sipas muajit natyror UTC dhe ora zero e ditës së parë të muajit të ardhshëm përdoret për mbylljen e muajit të kaluar.
- Përparimi i nyjesh lexohet automatikisht nga imazhi i TiKV-së së motorit të shërbimit. Nyjet në regjistrim, aktive dhe me mungesë raporti marrin të gjitha pjesë në verifikim. Publikimi refuzohet kur koha përfundimtare e kërkesës tejkalon kohën e konfirmimit të nyjes më të ngadaltë. Përdorni `TiKvUsageStore::source_progress` për të hetuar. Koordinimi automatik në sfond dhe riparimi i mungesave të raporteve ende duhet të integrohen.
- Përdoruesit parazgjedhur ruajnë vlerën zero edhe kur janë në qetësi. Përdorimi i paaftësuar renditet në një kolonë të veçantë me numër përdoruesi zero. Përmbledhja e të gjithë bazës dhe hollësitë vijnë nga i njëjti lexim, prandaj nuk mund të faturohen dy herë. Në rast dështimi të publikimit, ripërpjekja bëhet fillimisht me të njëjtin grup.

Egzekuto `./app/admin/test.sh --ledger` në rrënjën e depos. Duhet imazhi testues i Docker-it, `valkey-server` dhe `valkey-cli`. Mund të përdoret `VALKEY_SERVER` për të specifikuar rrugën e programit. Skripti niset TiKV-në dhe Valkey-në përkohësisht dhe verifikon ribërjen e transaksioneve me dy nyje, kapacitetin ndërmuajsh, refuzimin për shkak të raporteve të munguara dhe kërkimet vetëm-lexim; pas daljes i pastron. Specifikimi i `ANYDB_TEST_PD` ripërdor një klaster testues të jashtëm dhe ruaj të dhënat e testit që ndodhen aty.

## Verifikimi i riciklimit në sfond të Valkey-t

Egzekuto `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` dhe kontrollo nëse detyrat e grumbulluara zbresin pas rinisjes, nëse procesi vazhdon menjëherë pasi secila raund arrin kufirin dhe nëse skanimi ndalon gjatë pushimit. Të dhënat e një sipërfaqeje të vogël fshihen çelës pas çelësi, ndërsa ato të një sipërfaqeje të madhe mund të riciklohen të bashkuara. Testi verifikon radhën e detyrave për riciklim: numri i fshirjeve të segmenteve të tëra nuk mund të përdoret për të nxjerrë përfundime mbi numrin e detyrave të përpunuara ose përdorimin e hapësirës së ruajtjes.

## Interfaca administrative

- `GET /healthz`: kontrolli i gatishmërisë, kthen `ok`.
- `GET /livez`: kontrolli i funksionimit, kthen `ok`.
- `GET /metrics`: formati tekstual i Prometheus-it, që përfshin numrin e lidhjeve, vonesën e TSO-së, `slow_score` të TiKV-së, vonesën e CDC-së, shkrimin e faturimit, kthimin prapa të paging/bucket, analizimin e kyçjeve, ripërpjekjet e Region-it dhe vonesën e replikimit. Numri i lidhjeve dhe i kërkesave vijnë nga numëruesit në kohë reale të bërthamave të punës dhe ndryshojnë menjëherë pas pyetjes.

Çdo lidhje me interfacën administrative përpunohet në një detyrë të pavarur; leximi i kryeve ka një afat kohor, numri i përpunimeve paralele ka një kufi, ndërsa klientët e ngadaltë nuk bllokojnë `/metrics`, `/healthz` apo `/livez`.

## Rrjeti dhe bërthama

Monitoruesi aktivizon `SO_REUSEPORT` dhe `TCP_DEFER_ACCEPT`, ndërsa për lidhjet cakton keep-alive dhe, sa më të jetë e mundur, `TCP_USER_TIMEOUT`. Mbështetet vetëm te rregullimi automatik i sysctl me `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, pa e kufizuar `SO_RCVBUF` dhe duke shmangur çaktivizimin e rregullimit automatik të dritares së marrjes.
