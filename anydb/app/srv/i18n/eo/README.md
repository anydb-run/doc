# anydbd

`anydbd` estas la serva demono de anydb: ĝi ligas PostgreSQL-aŭskultilojn al `N` laboraj kernoj, kaj sendependa Infra-kerno portas catalog CDC, GC kaj fakturadon, samtempe provante la administran interfacon de Prometheus.

Ĝi celas scenarojn, en kiuj necesas ruli plurorganizajn PostgreSQL-kongruajn servojn sur unu maŝino aŭ en ujo. Ĉiu labora kerno estas ligita al sia propra `SO_REUSEPORT`-aŭskultilo, sen centra ordigilo; ĉiu sesio apartenas al nur unu kerno.

Dum reala klustro startas, oni uzas `server::run_topology`: `anydb::run_topology` starigas `N + 1`-ligan topologion (Infra-kerno + laboraj kernoj), kie ĉiu labora kerno estas ligita al sia propra aŭskultilo, kaj la unua labora kerno ankaŭ portas la administran flankon.

Kiam pluraj motoraj funkcioj estas samtempe aktivigitaj, krom la PostgreSQL-aŭskultilo la sama labora kerno ankaŭ ligas defaŭltajn havenojn por la ceteraj motoroj laŭ la `EngineModuleSpi`-priskribo (MariaDB `3306`, Oracle `1521`, Valkey `6379`); ĉiuj protokoloj dividas la saman `hio`-eventociklon. Protokollaborado por nem-PostgreSQL-aj motoroj estos poste konektita de iliaj propraj servaj crate-oj; la nuna aranĝo respondecas pri aŭskultado, la nombro de laboraj kernoj kaj glata malŝalto.

La funkcio `pg` samtempe aktivigas la Wire-servon kaj la administran interfacon; kiam nur `mariadb`, `oracle` aŭ `valkey` estas aktivigitaj, `serve` ligas nur la defaŭltan havenon de la koncerna motoro kaj la administra interfaço ne disponeblas. Ĉiu sola funkcio povas esti sendepende kompilata, sen tirado de nekoncernaj protokolfararoj.

## Organiza administrado kaj komputaj grupoj

En dediĉita deplojo oni povas agordi `ANYDB_VALKEY_PLANE=sys` por malfermi la organizan katalogon, aŭ agordi ĝin kiel `usage` por malfermi la demandadon pri la uzokvanto de ĉi tiu organizaĵo. La du funkcioj estas deplojitaj aparte kaj uzas sendependajn ŝlosilspacojn kaj identigilojn. Startante, nepre provizu `ANYDB_VALKEY_PASSWORD`. Se uzo ne estas agordita, ordinaraj aŭskultiloj ne disponigas tiujn komandojn. `SELECT` ne povas ŝanĝi la uzon. Vidu [Administra interfaco](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) por detaloj.

La senaktivigita stato de organizaĵo estas konservata en la sistema ŝlosilspaco. Kiam la PostgreSQL-katalogo estas aparta de la sistema katalogo, laboraj nodoj krome abonas organizajn metadatojn kaj restarigas la abonojn laŭ sia propra progreso. Valkey reprenas la fluon de sistemaj ŝanĝoj. Post kiam senaktivigo estas konfirmita, ĉiu nodo fermas la malnovajn konektojn nur post ricevo de la sciigo. Administraj kontoj kaj kontoj por legado de uzokvantoj deplojitaj aparte devas esti aparte senrajtigataj.

La prototipo uzas novajn formatojn por organizaj kaj datumbazaj registroj. Dum versioŝanĝo oni uzas malplenan ŝlosilspacon kaj reinitialigas la komputajn grupojn kaj kontajn rajtojn. La servo ne aŭtomate migras malnovajn datumojn.

Agordu samtempe `ANYDB_POLICY_SOCKET` kaj `ANYDB_POLICY_PASSWORD`, por ke la PostgreSQL- kaj Valkey-laboraj kernoj legu la administran bibliotekon per lokaj soketoj. Unue aktivigu la nur-legan servan konton per `anydb_admin::AdminExt::set_policy_password`. Manko aŭ malplena valoro de iu el la variabloj kaŭzos eraron. Se ambaŭ ne estas agorditaj, oni uzas la lokan defaŭltan grupon, kaj la CPU-tempolimo por unu peto estas 1 sekundo.

Ĉiu labora kerno kachas la limtempojn laŭ organizaĵo kaj laŭ la jam ligitaj uzantoj. Por neligitaj uzantoj la nur-lega grupo estas 1. La platformo agordas la `group`-hason per ciferecaj grupnumeroj, kaj organizaj kontoj estas nur-legaj. La unua legado kunigas samtempajn petojn; se la kacho trafas, ne necesas atendi la administran bibliotekon. Aktivaj uzantoj post 2,5 sekundoj da plenigita kacho aktivigas fonan refreŝigon, kaj post 5 sekundoj nepre devas ricevi novan valoron. Senaktivaj uzantoj ne aktivigas sondadon.

Gruplegado inkluzivas atendovicon kun maksimuma atendotempo de 2 sekundoj; la atendotempo ne estas kalkulata kiel komerca CPU-tempo. Se nenia valida politiko ekzistas, la plenumo estas rifuzata, kaj PostgreSQL revokas malfermitajn transakciojn. Jam komencitaj petoj daŭre uzas sian originan buĝeton. Agordado de grupo ne ŝanĝas la rajtojn de la datumbazo nek la historian uzokvanton.

## Propra kromprogramo

`ServerApp` defaŭlte ŝargas ĉiujn enkonstruitajn kromprogramojn aktivigitajn de la nuna funkcio kaj povas aldoni al ili proprajn kromprogramojn. Senstatan kromprogramon `with_auto_plugin` aŭtomate instalas dum ekfunkciigo, dum `with_plugin` nur registras la kromprogramon kaj atendas `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Ekzemplo de propra kromprogramo")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Por kromprogramoj tenantaj kerninternan staton kiel `Rc` aŭ `Cell`, uzu `with_plugin_factory` aŭ `with_auto_plugin_factory`; la fabrika fermitaĵo estas transdonata inter kernoj, kaj la kromprograma ekzemplero mem ne postulas `Send` — ĝi estas rekonstruita de ĉiu labora kerno:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Plenan ekzemplon vidu en `examples/custom_plugin.rs`.

Nebezonaĵojn de la enkonstruitaj kromprogramoj oni povas forigi en `Cargo.toml`, samtempe konservante la bezonatajn motorajn funkciojn:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kiel ajn el `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` vi aktivigas, nur tiujn oni kompilas; neaktivigitaj kromprogramoj kaj iliaj dependaĵoj ne eniras la binaraĵon.

## Konstruado kaj funkciigo

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Unue startigu PD kaj TiKV. Specifu la adreson de PD per `--pd-endpoint-li` aŭ per agorddosiero. La servo per PD analizas la ŝlosilspacon kaj konektiĝas al TiKV; dum la unua kreado de ŝlosilspaco necesas aktivigi `--auto-create-keyspace`.

Por haltigi la procezon, uzu `SIGTERM` aŭ `SIGINT`: la servo ĉesas akcepti novajn konektojn; senaktivaj konektoj estas fermitaj post ricevo de `FATAL 57P01`; ankoraŭ aktivaj sesioj atendas maksimume `--shutdown-grace-ms`, kaj post la tempolimo ili estas nuligitaj kaj liberigitaj per nuliga markilo.

En `/metrics`, `anydb_conn{state="active"|"idle"}` estas prenitaj el ĉiu `ServerStat`, montrante la nunajn nombrojn de sesioj kaj parkigitaj konektoj, ne la nombron de plenumitaj instrukcioj.

### Debuga konstruado

En la laborejo, la disvolvaj kaj testaj konstruoj de `anydb_srv` aktivigas ununivelan optimumigon, konservante debugajn asertojn kaj esceptan malvolviĝon. Tio povas malgrandigi la stakmalvolviĝan tabulon de la plena-protokola konstruo kaj eviti superpason de la ofseta intervalo de la kompakta malvolviĝa formato de macOS.

Oni povas konstrui la servilon per `cargo build -p anydb_srv --all-features --bin anydbd`, kaj poste plenumi `size -m target/debug/anydbd` por vidi la grandecon de `__eh_frame`.

## Komandlinio

- `--config <PATH>`: legas la agorddosieron `.nt`.
- `--keyspace <NAME>`: nomo de la keyspace por API v2, defaŭlte `anydb`.
- `--keyspace-id <24-BIT>`: eksplicita identigilo de la keyspace.
- `--auto-create-keyspace <true|false>`: kiam la keyspace mankas, ĝi estas kreita per PD API v2; tio estas aktiva defaŭlte, kaj eksplicita `false` superregas la defaŭltan valoron.
- `--worker-core-cnt <N>`: nombro de SQL-laboraj kernoj; krome estas 1 Infra-kerno.
- `--pin-cpu-li <0,2,4>`: eksplicita listo de CPU-ligoj.
- `--default-org-timeout <MS>`: ŝablono por la kreada periodo de `CREATE ORG`; la defaŭlta valoro `0` signifas senliman periodon.
- `--tls-mode <disabled|allow|require>`: transporta sekureca reĝimo; eksplicita `disabled` ne estos ŝanĝita al `allow` de atestilparoj.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serveraj atestilo kaj privata ŝlosilo.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresoj por neĉifrita kaj aparta TLS-aŭskultado; ambaŭ povas esti aktivigitaj samtempe.
- `--admin-listen <ADDR>`: adreso de la administra interfaço, defaŭlte `127.0.0.1:9187`.
- `--pg-port <PORT>`: haveno en la nomo de la loka soketa dosiero.
- `--uds-dir <DIR>`: katalogo por lokaj soketoj; post ĝia agordo, ankaŭ `.s.PGSQL.<port>` estas aŭskultata.
- `--shutdown-grace-ms <MS>`: glata malŝalta gracio-periodo, defaŭlte `30000`.
- `--grpc-compression <none|gzip>` kaj `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: gRPC-kunpremado por TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID-bufero.
- `--pd-endpoint-li <A,B>`: per komoj apartigitaj adresoj de PD.

Prioritato estas fiksita je: komandlinio > `.nt`-dosiero > enkonstruita defaŭlto.

## Agorddosiero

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

Kaj `autoid.max_entries` kaj `autoid.max_entry` estas uzeblaj; ambaŭ estas ekvivalentaj.

`default_org_timeout` influas nur la kreadan periodan ŝablonon, kiam `CREATE ORG` ne eksplicite donas limon; ĝi ne estas rigida tempolimo dum funkciado.

## Grupa skribo de uzokvantoj

`usage.flush_interval_ms` regas la intervalon, post kiu la fono skribas la uzokvanton al TiKV; la defaŭlto estas 60 sekundoj. Demandado kontrolas la CPU-limtempojn laŭ komputaj grupoj en reala tempo. La du agordoj estas sendependaj.

La komerca datumbazo sumigas la CPU-nanosekundojn de fadenaj laboroj laŭ stabilaj uzantnumeroj, kaj aparte listigas neidentigeblajn uzantojn. La konservado estas kalkulata laŭ la loka netoŝanĝo de ĉiu procezo; ĉiuminute oni kontrolas, ĉu la pliiĝo aŭ malpliiĝo atingis 128 MB, kaj la reston konfirmas je la komenco de UTC-horo. La organiza katalogo kaj la speciala datumbazo por demandado de uzokvantoj ne estas konektataj al la faktura vico. La diagnozaj statistikoj montrataj de la administra flanko laŭ roloj ne plu estas skribataj al la faktura datumbazo.

La sama kolektanto kunigas la kreskojn de ĉiuj organizaĵoj kaj komencas tempokalkuladon post ricevo de la unua parto. Daŭraj demandoj ne prokrastas la konfirmadon. Kiam nenio okazas, la uzokvanto ne estas skribata al la datumbazo; ĉiu nodo de ĉiu motoro ĝisdatigas sian konfirmadan progreson nur je la komenco de horo. Kiam la nombro de atendantaj eniroj atingas duonon de la kapacito, aŭ dum eksplicita refreŝigo aŭ normala malŝalto, oni anticipe provas konfirmi ilin. Unu refreŝigo estas dividita en blokojn laŭ la celaj ŝlosilspacoj; post malsukceso oni repensas per la sama lotnumero.

PostgreSQL-servo kun unu eventa ciklo kolektas la kreskojn laŭ pulso ĉiujn 10 sekundojn kaj kontrolas, ĉu la limtempo pasis. Sub la defaŭlta agordo, kresko ĵus maltrafinta pulson eble devos atendi ĝis proksimume 70 sekundojn antaŭ ol komenci skribi. Multkerna servo vekiĝas por veki la kolektanton tuj kiam ĝi ricevas kreskon.

Dum malŝalto de multkerna PostgreSQL, oni atendas, ke la laboraj kernoj finu sian laboron kaj ricevu la restantajn kreskojn. Valkey atendas, ke la skribanto registriĝu antaŭ ol aŭskulti komercajn petojn; dum normala malŝalto ĝi atendas maksimume 1 sekundo por malplenigi la vicon. Se la tempo elĉerpiĝas, ĝi tamen provas konfirmi la jam ricevitajn datumojn kaj konservas la staton de mankanta raporto. Eksterorda fino de procezo povas perdi ankoraŭ ne konfirmitajn kreskojn. Mallongigo de la intervalo povas malgrandigi la riskan fenestron dum normala funkciado, sed ankaŭ pliigas la nombron de skribadoj.

## Publikigo de uzokvanto por ĉiu datumbazo

Fiduinda fono vokas `server::ledger::publish_database`, transdonante la uzokvantan konservadon de la komerca ŝlosilspaco, la konekton al la faktura datumbazo, la per katalogo kontrolitan konfirmilon pri malfermo de la datumbazo kaj `end_hour`. Ĉiu datumbazo estas traktata de unu publikiga tasko laŭ tempa sinsekvo. Ordinaraj demandoj ne konektiĝas al la faktura datumbazo.

- `end_hour` estas la limiga horo, kiu ne estas inkluzivata en la statistiko. La valoroj estas sumigitaj laŭ UTC-natura monato, kaj la unua tago de la sekva monato je noktomezo estas uzata por fermi la antaŭan monaton.
- La progreso de nodoj estas aŭtomate legata el la TiKV-bildkopiaĵo de la komerca motoro. Registritaj, aktivaj kaj raportmankantaj nodoj ĉiuj partoprenas en la kontrolado. Se la limtempo de la peto superas la konfirmadan tempon de la plej malrapida nodo, la publikigo estas rifuzata. Uzadu `TiKvUsageStore::source_progress` por esplori la problemon. Aŭtomata fona programado kaj riparado de mankantaj raportoj ankoraŭ devas esti integritaj.
- Eĉ senaktivaj defaŭltaj uzantoj konservas nulan valoron. Neatribuita uzokvanto estas listigita aparte kun uzantnumero nulo. La sumigo de la tuta datumbazo kaj la detaloj devenas de la sama legado, do ili ne povas esti fakturataj dufoje. Se publikigo malsukcesas, oni unue repensas la saman loton.

Rulu `./app/admin/test.sh --ledger` en la radika katalogo de la deponejo. Necesas Doca-testbildo, `valkey-server` kaj `valkey-cli`. Per `VALKEY_SERVER` oni povas specifi la vojon al la programo. La skripto lanĉas provizorajn TiKV kaj Valkey, kontrolas du-nodan repeladon, transmonatan kapaciton, rifuzon pro mankantaj raportoj kaj nur-legajn demandojn, kaj post eliro forigas la kreitan. Specifado de `ANYDB_TEST_PD` reuzos eksteran testan klusteron kaj konservos en ĝi la testajn datumojn.

## Kontroli la fonan forpurigon de Valkey

Rulu `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` kaj kontrolu, ĉu post restartigo la amasigitaj taskoj povas esti tute malplenigitaj, ĉu post atingado de la supro en ĉiu rondo oni povas tuj daŭrigi, kaj ĉu dum senaktiveco la skanado povas ĉesi. Malgrandkvantaj datumoj estas forigitaj po ŝlosilo; grandkvantaj datumoj povas esti kunigitaj por forpurigo. La testo kontrolu la vicon da datumoj atendantaj forpurigon: oni ne povas el la nombro de fojoj, kiam ne eblis forigi tutan segmenton, dedukti la nombron de jam pritraktitaj taskoj nek la uzitan stokadon.

## Administrado

- `GET /healthz`: preteco-kontrolo, respondas per `ok`.
- `GET /livez`: vivokontrolo, respondas per `ok`.
- `GET /metrics`: Prometheus-teksto, kiu enhavas konektnombron, TSO-malfruiĝon, TiKV `slow_score`, CDC-malfruiĝon, fakturad-fluŝadon, paging/bucket-retrirojn, ŝlosil-rezolvojn, Region-reprovadon kaj replikomalfruiĝon. La konektnombro kaj la petokvanto venas de realtempaj nombriloj de laboraj kernoj kaj ŝanĝiĝas tuj post demandado.

Ĉiu konekto al la administra flanko estas traktata en aparta tasko. La legado de la petkapo havas tempolimon, la samtempa nombro havas supran limon; malrapidaj klientoj ne blokas `/metrics`, `/healthz` aŭ `/livez`.

## Reto kaj kerno

La aŭskultilo aktivigas `SO_REUSEPORT` kaj `TCP_DEFER_ACCEPT`, kaj agordas keep-alive kaj la plej bonfartan `TCP_USER_TIMEOUT` por konektoj. Ĝi dependas nur de la aŭtomata agordo de sysctl por `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sen klampi `SO_RCVBUF`, por ne malŝalti la aŭtomatan agordon de la ricevfenestro.
