# anydbd

`anydbd` yw gwasanaeth gwyliadwr anydb: mae'n rhwymo gwrando PostgreSQL ar `N` craidd gweithio, gyda chraidd Infra annibynnol yn dal catalog CDC, GC a chynhyrchion, ac yn cyflwyno diweddwr Prometheus ar yr un pryd.

Mae'n anelu at senarios lle mae angen rhedeg gwasanaethau cydnaws â PostgreSQL ar gyfer sawl sefydliad ar un peiriant neu o fewn cynhwysydd. Mae pob craidd gweithio wedi'i gysylltu â'i wrandawr `SO_REUSEPORT` ei hun, heb gyfaddawr canolog; mae pob sesiwn yn perthyn i un craidd yn unig.

Wrth gychwyn clwstwr go iawn, defnyddir `server::run_topology`: mae `anydb::run_topology` yn sefydlu topoleg rhwymo `N + 1` (craidd Infra + cregyddau gweithio), mae pob craidd gweithio wedi'i gysylltu â'i wrandawr ei hun, ac mae'r craidd gweithio cyntaf hefyd yn gweithredu'r pen rheoli.

Pan fydd nifer o nodweddion injan yn cael eu galluogi ar yr un pryd, ychwanegir at y rhwymo gwrando PostgreSQL gan y craidd gweithio, gan rwymo porthladdoedd rhagosodedig ar gyfer yr injan eraill yn ôl disgrifiad `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), ac mae'r holl protocolau'n rhannu'r un cylch digwyddiadau `hio`. Mae prosesu protocolau'r injan nad ydynt yn PostgreSQL yn cael ei ychwanegu'n ddiweddarach gan y crate gwasanaeth perthnasol; ar hyn o bryd, mae'r gosodiad yn gyfrifol am wrando, nifer y craydd gweithio a chau'n benderfynol.

Mae nodwedd `pg` yn galluogi gwasanaeth Wire a'r diweddwr ar yr un pryd; pan fydd dim ond `mariadb`, `oracle` neu `valkey` yn cael eu galluogi, mae `serve` yn rhwymo'r porthladd rhagosodedig ar gyfer yr injan perthnasol yn unig, ac nid yw'r diweddwr ar gael. Gellir cyfieithu pob nodwedd ar wahân, heb dynnu stackiau protocol nad ydynt yn berthnasol.

## Rheoli sefydliadau a grwpiau cyfrifiadu

Gellir gosod `ANYDB_VALKEY_PLANE=sys` mewn gosodiad arbenigol i agor y catalog sefydliadau, neu ei osod yn `usage` i agor ymholiadau defnydd y sefydliad hwn. Rhaid gosodi'r ddau ar wahân, gan ddefnyddio gofod allweddi a chredydau annibynnol. Rhaid darparu `ANYDB_VALKEY_PASSWORD` wrth gychwyn. Os na osodir unrhyw bwrpas, ni fydd y gwrandawr arferol yn darparu'r gorchmynion hyn. Ni ellir newid y bwrpas gyda `SELECT`. Gweler [rhyngwyneb rheoli](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) am fanylion.

Caiff statws anghweithredol sefydliad ei gadw yn ofod allweddi'r system. Pan fydd catalog PostgreSQL a chatalog y system ar wahân, mae nodau gweithio'n tanysgrifio ychwanegol i fetaddata sefydliadau ac yn adfer y tanysgrifiadau yn ôl eu cynnydd eu hunain. Mae Valkey yn ail-ddefnyddio llif newidiadau'r system. Ar ôl i anghweithredu gael ei gyflwyno, dim ond pan fydd nodau'n derbyn hysbysiad y byddant yn cau'r hen gysylltiadau. Rhaid tynnu gweddïau ar wahân ar gyfer cyfrifon rheoli a chyfrifon darllen defnydd a osodwyd ar wahân.

Mae'r prototeip yn defnyddio fformatiau newydd ar gyfer cofnodion sefydliadau a gronfeydd data. Wrth newid fersiwn, defnyddir gofod allweddi gwag i ail-gychwyn grwpiau cyfrifiadu a gweddïau cyfrifon. Ni fydd y gwasanaeth yn symud data henn yn awtomatig.

Os gosodir `ANYDB_POLICY_SOCKET` a `ANYDB_POLICY_PASSWORD` ar yr un pryd, gall cregyddau gweithio PostgreSQL a Valkey ddarllen y llyfrgell reoli trwy socedau lleol. Defnyddiwch `anydb_admin::AdminExt::set_policy_password` yn gyntaf i actifadu cyfrif darllen-unig y gwasanaeth. Bydd gwall os nad oes un o'r newidynnau neu os maent yn wag. Os na osodir y naill na'r llall, defnyddir y grŵp rhagosol lleol, gyda throsedd amser CPU o 1 eiliad fesul cais unigol.

Mae pob craidd gweithio'n storio troseddau amser yng nghach, yn ôl sefydliad a defnyddwyr a rwymwyd. Mae defnyddwyr heb eu rhwymo'n perthyn i grŵp darllen-unig 1. Mae'r platfform yn defnyddio rhifau grŵp rhifol i gonfiguro hash `group`, ac mae cyfrifon sefydliadau'n darllen-unig. Wrth ddarllen am y tro cyntaf, cyfunir ceisiadau cyfoes; os yw'r cach yn daro, nid oes angen aros am y llyfrgell reoli. Ar ôl i ddefnyddwyr gweithgar fod yn y cach am 2.5 eiliad, mae'n sbarduno adnewyddiad cefndiriol; ar ôl 5 eiliad, rhaid cael gwerth newydd. Nid yw defnyddwyr diweithgar yn sbarduno cylchoedd ymholi.

Mae darllen grŵp yn cynnwys aros o hyd at 2 eiliad yn y pecyn; nid yw'r amser aros yn cael ei gyfrif yn CPU busnes. Os nad oes polisi dilys, gwrthodir gweithredu, a bydd PostgreSQL yn adtroi'r trawsad agored. Mae ceisiadau sydd eisoes wedi'u dechrau'n parhau i ddefnyddio'r gyllideb wreiddiol. Nid yw gosod grŵp yn newid gweddïau'r llyfrgell na'r defnydd hanesyddol.

## Plwginiau addasol

Mae `ServerApp` yn llwytho'r holl estyniadau mewnol a yw'r nodwedd presennol wedi'u galluogi yn ddiofyn, ac yn gallu ychwanegu estyniadau addasol ar eu pen. Mae plwginiau heb statws yn cael eu gosod yn awtomatig gan `with_auto_plugin` wrth gychwyn, tra bod `with_plugin` yn cofrestru'r estyniad yn unig ac yn aros am `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Enghraifft o estyniad addasol")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Mae plwginiau sy'n dal cyflwr mewnol fel `Rc` neu `Cell` yn defnyddio `with_plugin_factory` neu `with_auto_plugin_factory`; caiff y cloi ffatri ei drosglwyddo ar draws craigiau, ac nid oes angen `Send` ar enghraifft y plwgin ei hun, gan ei bod yn cael ei ail-greu gan bob craig gweithio:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Gweler `examples/custom_plugin.rs` am enghraifft gyflawn.

Gellir tynnu estyniadau mewnol nad oes angen nhw yn `Cargo.toml`, gan gadw nodweddion yr injan sydd eu hangen:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Dim ond y rhai o `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` a `hstore` sydd wedi'u galluogi a gellir eu hymgorffori; ni fydd estyniadau heb eu galluogi na'u dibyniaethau yn y ffeil binedig.

## Adeiladu a rhedeg

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Cychwynwch PD a TiKV yn gyntaf. Diffiniwch gyfeiriad PD drwy `--pd-endpoint-li` neu'r ffeil gosodiad. Mae'r gwasanaeth yn dadansoddi'r gofod allweddi drwy PD ac yn cysylltu â TiKV; wrth greu gofod allweddi am y tro cyntaf, rhaid actifadu `--auto-create-keyspace`.

I roi'r gorau i'r broses, defnyddiwch `SIGTERM` neu `SIGINT`: mae'r gwasanaeth yn rhoi'r gorau i dderbyn cysylltiadau newydd, ac mae cysylltiadau gwag yn cael eu cau ar ôl derbyn `FATAL 57P01`; mae sesiynau sy'n dal yn weithredol yn aros hyd at `--shutdown-grace-ms` ar y mwyaf, ac ar ôl yr amser terfyn maent yn cael eu dychwelyd a'u hailgylchu drwy ddyfynnod cau.

Mae `anydb_conn{state="active"|"idle"}` ar `/metrics` yn dod o bob `ServerStat`, gan adlewyrchu nifer y sesiynau a'r cysylltiadau aros ar hyn o bryd, yn hytrach na nifer y gorchmynion a weithredwyd.

### Adeiladu ar gyfer dadybio

Yn yr ardal gweithio, mae adeiladau datblygu a phrofi `anydb_srv` yn actifadu optimeiddio lefel un, gan gadw atebion dadybio a datblygu eithriadau. Mae hyn yn lleihau tabl datblygu'r stack ar gyfer adeilad protocol llawn, gan osgor ystod offset fformat datblygu cydwasgedig macOS.

Gellir defnyddio `cargo build -p anydb_srv --all-features --bin anydbd` i adeiladu'r gwasanaeth ar y weinydd, ac yna rhedeg `size -m target/debug/anydbd` i weld maint `__eh_frame`.

## Llinell gynnwys

- `--config <PATH>`: Darllen ffeil gosodiadau `.nt`.
- `--keyspace <NAME>`: Enw'r keyspace ar gyfer API v2, yn ddiofyn `anydb`.
- `--keyspace-id <24-BIT>`: Unigryw keyspace penodol.
- `--auto-create-keyspace <true|false>`: Pan fydd y keyspace ar goll, crëir ef drwy API v2 PD, ac mae hyn yn cael ei alluogi yn ddiofyn; mae `false` penodol yn drosi'r gwerth diofyn.
- `--worker-core-cnt <N>`: Nifer y craigiau gweithio SQL; mae 1 craig Infra ar wahân.
- `--pin-cpu-li <0,2,4>`: Rhestr benodol o gysylltiadau CPU.
- `--default-org-timeout <MS>`: templant cyfnod creu ar gyfer `CREATE ORG`; mae `0` yn y rhagosol yn golygu dim terfyn.
- `--tls-mode <disabled|allow|require>`: Modd diogelwch drosglwyddo; ni chaiff `disabled` penodol ei newid i `allow` gan y tystiolaethau.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Tystiolaeth a allwedd breifat y gweinydd.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Cyfeiriadau gwrando plain-text a TLS ar wahân; mae'r ddau yn weithredu ar yr un pryd.
- `--admin-listen <ADDR>`: Cyfeiriad y rhanbarth rheoli, yn ddiofyn `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port yn enw'r ffeil soced leol.
- `--uds-dir <DIR>`: Cyfeiriad y soced leol; ar ôl ei osod, gwranda hefyd ar `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Cyfnod ymddiheuriad cau, yn ddiofyn `30000`.
- `--grpc-compression <none|gzip>` a `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: Cywasgu gRPC TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: Caching AutoID.
- `--pd-endpoint-li <A,B>`: Cyfeiriadau PD wedi'u gwahanu gan koma.

Mae'r rhagoriaeth wedi'i sefydlogi fel: llinell orchymyn > ffeil `.nt` > rhagosodedd mewnol.

## Ffeil gosodiadau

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

Gellir defnyddio `autoid.max_entries` a `autoid.max_entry` y ddau, ac maent yn gyfwerth.

Nid yw `default_org_timeout` ond yn effeithio ar y templant cyfnod creu pan nad yw `CREATE ORG` yn rhoi terfyn yn benodol; nid yw'n derfyn caled ar adeg gweithredu.

## Ysgrifennu defnydd ar y cyd

Mae `usage.flush_interval_ms` yn rheoli'r cyfnod rhwng ysgythiadau cefndir o ddefnydd i TiKV, gyda 60 eiliad yn y rhagosol. Mae ymholiadau'n gwirio troseddau amser CPU mewn amser real yn ôl y grŵp cyfrifiadu. Mae'r ddau osodiad yn annibynnol.

Mae'r llyfrgell fusnes yn crynhoi nanosecondau CPU y troriau yn ôl rhifau defnyddwyr sefydlog, ac yn rhestru defnyddwyr annadnabyddus ar wahân. Cyfrifir storio yn ôl y newid net lleol ym mhob broses, gan wirio bob munud a yw'r newid wedi cyrraedd 128 MB; caiff y gweddill ei gyflwyno ar ddechrau awr UTC. Nid yw catalog sefydliadau na'r llyfrgell arbenigol ar gyfer ymholiadau defnydd yn cysylltu â'r ciw talu. Nid yw'r ystadegau diagnostig a ddangosir gan y pen rheoli yn ôl rôl yn cael eu hysgrifennu i'r llyfrgell talu mwyach.

Mae'r un casglwr yn cyfuno cynnydd pob sefydliad, ac yn dechrau amseru ar ôl derbyn y cofnod cyntaf. Nid yw ymholiadau parhaus yn oedi'r cyflwyniad. Pan fydd yn diweithgar, nid yw'n ysgrifennu defnydd y gronfa ddata; mae pob nod o bob peiriant yn diweddaru a chyflwyno'r cynnydd ar ddechrau awr yn unig. Pan fydd nifer yr eitemau i'w hysgrifennu yn cyrraedd hanner y capasiti, wrth adnewyddiad penodol, neu wrth i'r gwasanaeth gau'n normal, ceir cyflwyniad cynnar. Mae pob adnewyddiad yn cael ei rhannu'n flociau yn ôl y gofod allweddi targed; os fethir, mae'n ailgeisio gan ddefnyddio'r un rhif grŵp.

Mae gwasanaeth PostgreSQL sy'n defnyddio un cylch digwyddiad yn casglu cynnydd bob 10 eiliad ynghyd â'r curiad calon ac yn gwirio a yw wedi dod i ben. O dan y gosodiad rhagosol, gallai cynnydd a fethodd y curiad Calon yn ddiweddar orfod aros tua 70 eiliad cyn dechrau cael ei ysgrifennu. Mae gwasanaethau aml-graidd yn ysgogi'r casglwr pan fyddant yn derbyn cynnydd.

Wrth i wasanaeth PostgreSQL aml-graidd edrych, mae'n aros i'r cregyddau gweithio orffen a derbyn y cynnydd sy'n weddill. Mae Valkey yn aros i'r pen ysgrifennu gofrestru cyn dechrau gwrando ar y busnes; wrth edrych normal, mae'n aros hyd at 1 eiliad i wagáu'r ciw. Os bydd yr amser yn dod i ben, bydd yn dal i geisio cyflwyno'r data a dderbyniwyd a chadw statws diffyg adrodd. Gall allanfywiad anarferol broses golli cynnydd heb ei gyflwyno. Gall lleihau'r cyfnod leihau'r ffenestr risg yn ystod gweithredu normal, ond bydd hefyd yn cynyddu nifer yr ysgrifennu.

## Cyhoeddi defnydd pob llyfrgell

Mae cefndir dibynadwy yn galw `server::ledger::publish_database`, gan ddarparu storio defnydd y gofod allweddi busnes, cysylltiad â'r llyfrgell talu, tystiolaeth agor llyfrgell wedi'i dilennu gan y catalog, a `end_hour`. Mae pob llyfrgell yn cael ei phrosesu gan dasg cyhoeddi unigol mewn drefn amserol. Nid yw ymholiadau arferol yn cysylltu â'r llyfrgell talu.

- Mae `end_hour` yn awr derfyn nad yw'n cael ei chynnwys yn yr ystadegau. Caiff ei gyfrif yn ôl mis naturiol UTC, ac mae hanner nos dydd 1 mis nesaf yn cael ei ddefnyddio i gau cyfrifion y mis blaenorol.
- Caiff cynnydd nodau eu darllen yn awtomatig o ffrwstlun TiKV y peiriant busnes. Mae nodau sy'n gofrestru, yn weithredol ac yn diffyg adrodd i gyd yn cymryd rhan yn y gwirio. Os yw amser derfyn y cais yn fwy na phryd cadarnhau'r nod arafaf, gwrthodir y cyhoeddiad. Defnyddiwch `TiKvUsageStore::source_progress` i ddiagnosisio'r broblem. Mae trefnu cefndir ac atgyweirio diffyg adrodd yn dal i fod ar fin eu cysylltu.
- Mae defnyddwyr rhagosol yn cadw gwerth sero hyd yn oed pan fyddant yn diweithgar. Caiff defnydd heb ei neilltuo ei rhestru ar wahân fel defnyddiwr sero. Mae crynodeb a manylion y llyfrgell gyfan yn dod o'r un darlleniad, felly ni ellir eu cyfrif ddwywaith. Os fethir y cyhoeddiad, ceir yr un grŵp eto yn gyntaf.

Rhedwch `./app/admin/test.sh --ledger` yn gwreiddiau'r stôl. Mae angen delwedd prawf Docker, `valkey-server` ac `valkey-cli`. Gellir defnyddio `VALKEY_SERVER` i bennu llwybr y rhaglen. Lansiada'r sgript TiKV a Valkey dros dro, yn gwirio ailgyrchu dau nod, cynhwysedd trwy fisoedd, gwrthod adroddiadau coll a cheisiadau darlliw yn unig, ac yn glanhau ar ôl ymyrra. Os pennir `ANYDB_TEST_PD`, bydd aildefnyddio clymbor prawf allanol a chadw data prawf ynddo.

## Gwirio casglu atynfod cefndir Valkey

Rhedwch `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, yn gwirio a all glirio tasgau yn aros ar ôl ailgychwyn, a all barhau ar unwaith ar ôl i bob cylch gyrraedd y terfyn, a all atal y chwilio pan fo'n llonydd. Dileu data bellter byr allwedd wrth allwedd; gellir casglu data bellter eang mewn cyfuno. Mae'r prawf yn gwirio'r ciw ailddalenu sydd ar ymlaen; ni ellir amcangyfrif nifer y tasgau a weithredwyd neu ddefnydd storio o nifer y dileiadau llwybr cyfan.

## Pont reoli

- `GET /healthz`: prawf parodder, yn dychwelyd `ok`.
- `GET /livez`: prawf byw, yn dychwelyd `ok`.
- `GET /metrics`: testun Prometheus, gan gynnwys nifer y cysylltiadau, oedi TSO, `slow_score` TiKV, oedi CDC, golchi billio, cefnfyndiad paging/bucket, datrys clo, ailgeisio Region ac oedi duplwgio. Daw nifer y cysylltiadau a'r cyfrifon gofyniad o gyfrifwyr amser real y craiddau gweithio, ac maent yn newid ar unwaed ar ôl y gofyniad.

Caiff pob cysylltiad pont reoli ei brosesu mewn tasg annibynnol; mae amser-fudd ar ddarllen penodau gofyniad, mae terfyn ar gyfochrodd, a ni fydd cleientiaid araf yn rhwystro `/metrics`, `/healthz` na `/livez`.

## Rhwydwaith a chraidd

Mae'r gwrando yn galluogi `SO_REUSEPORT` a `TCP_DEFER_ACCEPT`, ac yn gosod keep-alive a `TCP_USER_TIMEOUT` ymdrech gorau ar gyfer cysylltiadau. Dim ond ar ddiwygio awtomatig sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` y mae'n dibynnu, heb rwystro `SO_RCVBUF`, er mwyn osgoi cau diwygio awtomatig y ffenestr derbyn.
