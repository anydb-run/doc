# anydbd

`anydbd` parzûvaneke xizmeta anydb ye: li ser `N` navikên kareyî guhêrkerê PostgreSQLê girêdide; navikeke serbixwe ya Infra barê catalog CDC, GC û hesabê berpirsiyar e, û di heman demê de rûmeta rêveberiya Prometheusê peyda dike.

Ew ji bo rewşên ku di heman makîneyekê an jî di konteynerê de xizmetên lihevhatî bi PostgreSQL ji bo gelek rêxistanan hewce ne hatiye sêwirandin. Her navenda kar guhdarê xwe yê `SO_REUSEPORT` pê ve girêdide, bêyî koordînatoreke navendî; her rûniştin tenê bi yek navendê re têkildar e.

Di destpêkirina komeke rastîn de, `server::run_topology` tê bikaranîn: `anydb::run_topology` topolojiya girêdanê ya `N + 1` ava dike (navenda Infra + navendên kar), her navenda kar guhdarê xwe pê ve girêdide, û navenda yekem a kar herwiha beşa rêveberiyê digire ser xwe.

Dema ku çend taybetmendiyên motoran bi hev re tên çalak kirin, heman navika kareyî, ji bilî girêdana guhêrkerê PostgreSQLê, li gorî nîşandera `EngineModuleSpi` portên standard ên motorên mayî jî girêdide (MariaDB `3306`, Oracle `1521`, Valkey `6379`); hemû protokol di heman çerxa bûyeran a `hio` de parve dikin. Dermankirina protokolên motorên ne-PostgreSQLê paşê ji aliyê crate-ên xizmetê yên têkildar ve tê pêkanîn; sazkirina niha ji bo guhêrkirinê, hejmara navikên kareyî û rawestandina bi rêkûpêk berpirsiyar e.

Taybetmendiya `pg` di heman demê de xizmeta Wire û rûmeta rêveberiyê çalak dike; tenê dema ku `mariadb`, `oracle` an `valkey` bê çalak kirin, `serve` tenê porta standard a motora têkildar girêdide û rûmeta rêveberiyê neberdest e. Her taybetmendiya yekane bi serbixwe dikare were derbaskirin, bêyî ku komên protokolên ne-têkildar bikişîne.

## Rêveberiya rêxistanan û komên hesabkirinê

Di bicihkirina taybet de, `ANYDB_VALKEY_PLANE=sys` dikare were danîn da ku kataloga rêxistanan were vekirin, an jî `usage` were danîn da ku lêpirsîna bikaranîna vê rêxistanê were vekirin. Ev her du bi awayekî cuda tên bicihkirin û qadên mifteyê û nasnameyên serbixwe bi kar tînin. Dema destpêkirinê divê `ANYDB_VALKEY_PASSWORD` bê dayîn. Heke armanc nehatibe danîn, guhdarên asayî van fermanan pêşkêş nakin. `SELECT` nikare armanc biguhezîne. Ji bo hûrguliyan binêre [Rûyê rêveberiyê](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Rewşa rawestandina rêxistanê di qada mifteyê ya pergalê de tê hilanîn. Dema ku kataloga PostgreSQL û kataloga pergalê ji hev cuda ne, girêkên kar metadayên rêxistanan jî dişopînin û li gorî pêşveçûna xwe guhdarî ji nû ve didomînin. Valkey herikîna guhertinên pergalê ji nû ve bi kar tîne. Piştî ku rawestandina rêxistanê tê pejirandin, her girêk tenê piştî wergirtina agahiyê girêdanên kevn digire. Hesabên rêveberiyê û hesabên xwendina bikaranînê yên bi awayekî cuda hatine bicihkirin divê bi awayekî cuda ji destûran bên valakirin.

Modela destpêkê formata nû ya tomarên rêxistanan û daneyan bi kar tîne. Dema guhertin tê kirin, qadeke mifteyê ya vala tê bikaranîn û komên hesabkirinê û destûrên hesaban ji nû ve tên destpêkirin. Xizmet daneyên kevn bi awayekî xweber nakole.

`ANYDB_POLICY_SOCKET` û `ANYDB_POLICY_PASSWORD` herdu jî bi hev re bên danîn, da ku navendên kar ên PostgreSQL û Valkey bi rêya soketên cihî pirtûkxaneya rêveberiyê bixwînin. Pêşî `anydb_admin::AdminExt::set_policy_password` bi kar bînin da ku hesabê tenê-xwendinê yê xizmetê çalak bikin. Heke yek ji van guhêrbaran tune be an vala be, xeletî tê dayîn. Heke herdu jî nehatibin danîn, koma standard a cihî tê bikaranîn û sînorê dema CPU-yê ji bo her daxwazê 1 saniye ye.

Her navenda kar li gorî rêxistanan û dema maweya depokirina bikarhênerên pê ve girêdayî tevdigere. Koma tenê-xwendinê ya bikarhênerên negirêdayî 1 e. Platform bi hejmarên komên heşkirî `group` saz dike û hesabên rêxistanan tenê-xwendin in. Di xwendina yekem de daxwazên hevdem tên yekxistin; dema depokirin tê dîtin, hewce nake li pirtûkxaneya rêveberiyê bêhneke bê. Piştî 2.5 saniyeyan depokirina bikarhênerên çalak, nûkirineke paşxaneyê tê destpêkirin; piştî 5 saniyeyan divê nirxa nû bê bidestxistin. Bikarhênerên bêkar pêvajoya vekolînê ya bi dem destpê nakin.

Xwendina komê heta 2 saniyeyan li rêzê dimîne; dema bendê di CPUya karê bazirganî de nayê hesabkirin. Heke polîtîkayeke derbasdar tune be, pêkanîn tê redkirin û PostgreSQL tranzaksiyonên vekirî paşve dixe. Daxwazên ku dest pê kirine heman budçeya berê bi kar tînin. Sazkirina komê destûrên pirtûkxaneyê an bikaranîna berê naguhezîne.

## Plagînên xwerû

`ServerApp` bi awayê standard hemû berfirehkirinên hundirîn ên ji bo taybetmendiyên çalak kirî bar dike û dikare berfirehkirinên xwerû li ser wan zêde bike. Plagînên bê-dewlemendî bi `with_auto_plugin` di dema destpêkirinê de bixweber tên sazkirin; `with_plugin` tenê berfirehkirinê qeyd dike û li benda `CREATE EXTENSION` dimîne:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Mînaka berfirehkirina xwerû")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plagînên ku rewşên hundirê navikê wekî `Rc` an `Cell` dihewînin, `with_plugin_factory` an `with_auto_plugin_factory` bi kar tînin; closure-a kargehê di navbera navikan de tê veguhastin, mînakê xwe-plagînê ne hewce ye `Send` pêk bîne, û ji aliyê her navika kareyî ve ji nû ve tê avakirin:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Mînaka temam li `examples/custom_plugin.rs` heye.

Berfirehkirinên hundirîn ên ne-pêwîst dikarin di `Cargo.toml` de bên kêm kirin, di heman demê de taybetmendiyên motorê yên pêwîst tên parastin:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Tenê yên ku ji `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` tên çalak kirin tên derbaskirin; berfirehkirinên neçalak û girêdayiyên wan nekevin binêrî.

## Avakirin û xebitandin

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Pêşî PD û TiKV dest pê bikin. Adresa PD-yê bi `--pd-endpoint-li` an jî di pelê sazkirinê de diyar bikin. Xizmet bi alîkariya PD qada mifteyê analîz dike û bi TiKV re têkiliyê datîne; dema qada mifteyê cara yekem tê afirandin, divê `--auto-create-keyspace` bê çalak kirin.

Ji bo rawestandina pêvajoyê `SIGTERM` an `SIGINT` bi kar bînin: xizmet êdî girêdanên nû qebûl nake, girêdanên vala piştî wergirtina `FATAL 57P01` tên girtin; rûniştinên ku hîn jî çalak in herî zêde heta `--shutdown-grace-ms` tên çewrkirin, û piştî dema dawî bi tomarkirina rawestandinê tên vegerandin û paqijkirin.

Di `/metrics` de, `anydb_conn{state="active"|"idle"}` ji her `ServerStat` tê wergirtin û hejmara rûniştinên niha û girêdanên rawestiyayî nîşan dide, ne hejmara pêkanînên daxwazan.

### Avakirina ji bo debugkirinê

Di nav qada kar de, di avakirina pêşxistin û ceribandina `anydb_srv` de başkirina asta yekem tê çalak kirin, lê daxuyaniyên debugê û berfirehkirina îstîsnaan tên parastin. Bi vî awayî tabloya berfirehkirina stackê ya avakirina hemû protokolan biçûktir dibe û ji sînorê ofsetê yê formata berfirehkirina kompakt a macOS derbas nabe.

Bi `cargo build -p anydb_srv --all-features --bin anydbd` dikarî serverê bipêkî, paşê `size -m target/debug/anydbd` bi kar bînî da ku mezinahiya `__eh_frame` bibînî.

## Rêza fermanan

- `--config <PATH>`: pelê konfigurasyonê yê `.nt` dixwîne.
- `--keyspace <NAME>`: navê keyspace yê API v2, bi awayê standard `anydb`.
- `--keyspace-id <24-BIT>`: nîşankera keyspace ya eşkere.
- `--auto-create-keyspace <true|false>`: dema keyspace tune be, bi API v2 ya PD tê afirandin; bi awayê standard çalak e, `false` ya eşkere nirxa standard guher dike.
- `--worker-core-cnt <N>`: hejmara navikên kareyî yên SQLê; herwiha 1 navika Infra heye.
- `--pin-cpu-li <0,2,4>`: lîsteya eşkere ya girêdana CPUyê.
- `--default-org-timeout <MS>`：Şablonê dema afirandinê ji bo `CREATE ORG`; nirxa standard `0` e, ku tê wateya bê sînor.
- `--tls-mode <disabled|allow|require>`: moda ewlehiya veguhastinê; `disabled` ya eşkere bi cotê sertîfîkayan nayê guhertin bo `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: sertîfîka û mifteya taybet a aliyê xizmetê.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: navnîşanên guhêrkerê plain-text û TLS-ê yên serbixwe; her du jî di heman demê de bandor dikin.
- `--admin-listen <ADDR>`: navnîşana rûmeta rêveberiyê, bi awayê standard `127.0.0.1:9187`.
- `--pg-port <PORT>`: porta di navê pelê soketa herêmî de.
- `--uds-dir <DIR>`: peldanka soketên herêmî; piştî sazkirinê, wekî zêde guhêr li `.s.PGSQL.<port>` tê kirin.
- `--shutdown-grace-ms <MS>`: dema toleransê ya rawestandinê, bi awayê standard `30000`.
- `--grpc-compression <none|gzip>` û `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: kompresyona gRPC ya TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: depoya AutoID.
- `--pd-endpoint-li <A,B>`: navnîşanên PD yên bi komayî veqetandî.

Pêşengî sabît e: xeta fermanan > pelên `.nt` > mîhengên standard ên hundirîn.

## Pelê mîhengê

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

Her du `autoid.max_entries` û `autoid.max_entry` tên bikaranîn û bi hev re wekhev in.

`default_org_timeout` tenê bandorê li şablonê dema afirandinê dike dema ku di `CREATE ORG` de sînorek bi eşkereyî nehatibe dayîn; ew sînoreke hişk a dema pêkanînê nîne.

## Nivîsandina komî ya bikaranînê

`usage.flush_interval_ms` navbera nivîsandina bikaranînê ji aliyê paşxaneyê ve bo TiKV kontrol dike; nirxa standard 60 saniye ye. Lêpirsîn sînorê dema CPU-yê li gorî komên hesabkirinê bi rast-demî kontrol dike. Ev her du sazkarî ji hev serbixwe ne.

Pirtûkxaneya karê bazirganî nanosekundên CPU-yê yên têlên xizmetê li gorî hejmarên bikarhênerên bi îstîqrar kom dike û bikarhênerên ku nayên naskirin di stûneke cuda de nîşan dide. Depokirin li gorî guhertina paqij a cihî ya her pêvajoyê tê hesabkirin; her deqîqe carekê tê kontrolkirin ka zêdebûn an kêmbûn gihîştiye 128 MB an na, û mayî heta serê saetê ya UTC tê şandin. Kataloga rêxistanan û pirtûkxaneya taybet a lêpirsîna bikaranînê bi rêza hesabkirinê ve nayên girêdan. Statîstîkên teşxîsê yên ku beşa rêveberiyê li gorî rolan nîşan dide êdî neyên şandin pirtûkxaneya hesabkirinê.

Heman berhevkar zêdebûnên rêxistanan yek dike û piştî wergirtina tomarê yekem demjimêrê dest pê dike. Lêpirsînên berdewam şandina tomaran dereng naxin. Dema bêkarî, bikaranîna pirtûkxaneyê nayê nivîsandin; her girêka her motorê tenê di serê saetê de pêşveçûna şandinê nû dike. Dema tomarên li bendê gihîjin nîvê kapasîteyê, an bi awayekî eşkere were nûkirin, an jî xizmet bi awayekî asayî were rawestandin, hewlên şandinê yên pêşwext tên kirin. Her nûkirin li gorî qada mifteyê ya hedefê tê parçekirin; heke têk biçe, hejmara batchê ji nû ve tê bikaranîn.

Xizmeta PostgreSQL ya bi yek çerxa bûyeran her 10 saniyeyan bi pêlên dilê xwe zêdebûnan berhev dike û kontrol dike ka dema wan derbas bûye an na. Di sazkirina standard de, zêdebûneke ku nû ji pêla dilê xwe mayî dibe ku heta nêzî 70 saniyeyan li bendê bimîne berî ku dest bi nivîsandinê bike. Xizmeta pir-navendî dema zêdebûnê werdigire berhevkar hişyar dike.

Dema PostgreSQL-a pir-navendî tê rawestandin, li bendê dimîne heta navendên kar xebata xwe biqedînin û zêdebûnên mayî werbigirin. Valkey berî guhdarîkirina karê bazirganî li bendê dimîne heta aliyê nivîsandinê xwe tomar bike; di rawestandina asayî de heta 1 saniyeyê li bendê dimîne da ku rêzê vala bike. Heke dem derbas bibe, dîsa hewl dide daneyên wergirtî bişîne û rewşa kêmbûna raporê diparêze. Derketina neasayî ya pêvajoyê dibe ku zêdebûnên nehatine şandin winda bike. Kurtkirina navberê pencereya rîskê di dema xebata asayî de kêm dike, lê hejmara nivîsandinan zêde dike.

## Weşandina bikaranîna her pirtûkxaneyê

Paşxaneyeke pêbawer `server::ledger::publish_database` bang dike û depoya bikaranînê ya qada mifteyê ya karê bazirganî, girêdana pirtûkxaneya hesabkirinê, belgeya pejirandina vekirina pirtûkxaneyê ku ji aliyê katalogê ve hatiye piştrastkirin û `end_hour` dişîne. Her pirtûkxane ji aliyê peywireke weşandinê ve li gorî rêza demê tê rêvebirin. Lêpirsînên asayî bi pirtûkxaneya hesabkirinê re têkiliyê nadin.

- `end_hour` saeta dawiyê ye ku di statîstîkan de nayê hesibandin. Agahî li gorî meha xwezayî ya UTC tê komkirin û di 00:00ê roja yekem a meha pişt re de ji bo xilas kirina hesabên meha berê tê bikaranîn.
- Pêşveçûna girêkan bi awayekî xweber ji wêneya TiKV ya motora karê bazirganî tê xwendin. Girêkên di pêvajoya tomarkirinê de, çalak û yên bêrapor hemû di kontrolkirinê de beşdar dibin. Heke dema dawiyê ya daxwazê ji dema pejirandina girêka herî hêdî derbas bibe, weşandin tê redkirin. Bi `TiKvUsageStore::source_progress` pirsgirêkê vekolîne. Rêkxistina xweber a paşxaneyê û sererastkirina kêmbûna raporê hîn nayên girêdan.
- Bikarhênerên standard, heta dema bêkar jî, nirxên sifir diparêzin. Bikaranîna bêserûber di stûneke cuda de bi hejmara bikarhênerê sifir tê nîşandan. Komkirina giştî û hûrguliyên pirtûkxaneyê ji heman xwendinê tên; ji ber vê yekê nikarin careke din bên hesabkirin. Heke weşandin têk biçe, pêşî heman batchê ji nû ve tê ceribandin.

Di peldana kokê repoyê de `./app/admin/test.sh --ledger` bimeşînin. Wêneya ceribandinê ya Docker, `valkey-server` û `valkey-cli` pêwîst in. Hûn dikarin bi `VALKEY_SERVER` rêya bernameyê diyar bikin. Skript TiKV û Valkeyê demkî dest pê dike, dubarekirina du-girêdanî, kapasîteya navbera mehan, redkirina rapora kêm û lêpirsînên tenê-xwendinê piştrast dike; piştî derketinê paqij dike. Heke `ANYDB_TEST_PD` were diyarkirin, komeke testê ya derveyî ji nû ve tê bikaranîn û daneyên testê yên di nav de tên parastin.

## Piştrastkirina paqijkirina paşxaneyê ya Valkeyê

`cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` bimeşînin û kontrol bikin ka piştî ji nû ve destpêkirinê karên komkirî dikarin bên valakirin, piştî ku her dor digihîje sînorê herî bilind dikare yekser bidomîne, û di dema valahiyê de dikare skanê rawestîne. Daneyên bi qada biçûk mifte bi mifte tên jêbirin, daneyên bi qada mezin dikarin bi hev re bên paqijkirin. Ceribandin rêza karên ku divê bên paqijkirin kontrol dike; ji hejmarê carên jêbirina beşekî tevahî, nikare hejmarê karên hatine pêkanîn an jî cihê depokirinê were texmîn kirin.

## Beşa rêveberiyê

- `GET /healthz`: Kontrola amadebûnê, `ok` vedigere.
- `GET /livez`: Kontrola saxbûnê, `ok` vedigere.
- `GET /metrics`: Nivîsa Prometheus, dihewîne hejmara girêdanan, derengiya TSO, `slow_score` ya TiKV, derengiya CDC, nivîsandina hesabkirinê, vegerandina paging/bucket, analîza qeflan, dubarekirina Region û derengiya kopîkirinê. Hejmara girêdanan û hejmartina daxwazan ji hejmêrerên dem-rast ên navika kar tê û piştî pirsînê yekser diguhere.

Her girêdana beşa rêveberiyê di peywirek serbixwe de tê pêvajoykirin; xwendina sernavên daxwazê xwedî dema bendê ye û hejmara pêvajoyên hevdem sînordar e; xerîdarên hêdî `/metrics`, `/healthz` an `livez`/ asteng nakin.

## Tor û navik

Bihîzer `SO_REUSEPORT` û `TCP_DEFER_ACCEPT` çalak dike û ji bo girêdanan keep-alive û `TCP_USER_TIMEOUT`-a bi hewla herî baş saz dike. Tenê xweberahiya sysctl a ku bi `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` ve girêdayî ye tê bikaranîn; `SO_RCVBUF` nayê sînordarkirin da ku xweberahiya pencereya wergirtinê neyê girtin.
