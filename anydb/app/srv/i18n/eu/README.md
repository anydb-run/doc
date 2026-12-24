# anydbd

`anydbd` anydb-ren zerbitzari-demonioa da: PostgreSQL entzuleak `N` lan-nukleoetan lotzen ditu, eta Infra nukleo independente batek katalogu CDCa, GCa eta fakturazioa kudeatzen ditu; aldi berean, Prometheus kudeaketa-amaiera eskaintzen du.

Erakunde anitzeko PostgreSQL-kompatibleko zerbitzuak makina bakar batean edo ontzi batean exekutatu behar diren egoeretarako da. Lan-nukleo bakoitzak bere `SO_REUSEPORT` entzulea lotzen du; ez dago erdiko programagailerik, eta saio bakoitza nukleo bakar bati dagokio.

Kluster benetakoaren abiarazpenak `server::run_topology` bidegabideari jarraitzen dio: `anydb::run_topology`-k `N + 1` lotura-topologia sortzen du (Infra nukleoa + lan-nukleoak), nukleo bakoitzak bere entzulea lotuz; lehen lan-nukleoak kudeaketa-eremua ere hartzen du bere gain.

Hainbat motorren ezaugarri aktibatzean, lan-nukleo berak PostgreSQL entzulea lotzeaz gain, `EngineModuleSpi` deskriptorearen arabera gainerako motorrentzako portu lehenetsiak ere lotzen ditu (MariaDB `3306`, Oracle `1521`, Valkey `6379`); protokolo guztiek `hio` gertaera-biraketa bera partekatzen dute. PostgreSQL-ek kanpoko motorren protokoloak hurrengo zerbitzari-crate-ek kudeatuko dituzte; gaur egungo konfigurazioak entzunketa, lan-nukleo kopurua eta itxiera garbia kudeatzen ditu.

`pg` ezaugarriak Wire zerbitzua eta kudeaketa-amaiera aktibatzen ditu aldi berean; `mariadb`, `oracle` edo `valkey` bakarrik aktibatzen direnean, `serve`-k motor horren portu lehenetsia baino ez du lotzen, eta kudeaketa-amaera ez dago eskuragarri. Ezaugarri bakoitza bere kabuz konpilatu daiteke, lotura-stack ezberdinak erabat apartean utziz.

## Erakundeen kudeaketa eta konputazio-taldeak

Despliegue espezializatu batean, `ANYDB_VALKEY_PLANE=sys` ezar daiteke erakundeen direktorioa irekitzeko, edo `usage` gisa, erakunde horren erabilera-kontsultak irekitzeko. Biak bereizita deskargatzen dira, giltza-espazio eta sinesgarritasun-kredentzial independenteak erabiliz. Abiaraztean, `ANYDB_VALKEY_PASSWORD` eman behar da nahitaez. Erabilera-helburua ezarri gabe, entzule arruntek ez dituzte agindu horiek eskaintzen. `SELECT`-ek ezin du erabilera-helburua aldatu. Xehetasunetarako, ikus [kudeaketa-interfazea](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Erakundearen desaktibazio-egoera sistema-giltza-espazioan gordetzen da. PostgreSQL direktorioa eta sistema-direktorioa bereizita daudenean, lan-noduek erakundeen metadatuak ere harpidetzen dituzte, beren aurrerapenaren arabera berreskuratuz. Valkey-k sistema-aldaketen fluxua berrerabiltzen du. Desaktibazioa bidali ondoren, nodoek jakinarazpena jasotzean bakarrik ixten dituzte konexio zaharrak. Despliegue bereizietako kudeaketa-kontua eta erabilera-irakurketa-kontua baimenak bereizita kendu behar dira.

Prototipoak erakunde- eta datu-base-erregistroen formatu berriak erabiltzen ditu. Bertsioa aldatzean, giltza-espazio hutsa erabiltzen da, eta konputazio-taldeak eta kontuen baimenak berriro hasi behar dira. Zerbitzuak ez ditu datu zaharrak automatikoki migratzen.

`ANYDB_POLICY_SOCKET` eta `ANYDB_POLICY_PASSWORD` biak ezarri behar dira, PostgreSQL- eta Valkey-ko lan-nukleoei tokiko soketen bidez kudeaketa-liburutegia irakurtzeko aukera emateko. Lehenik, `anydb_admin::AdminExt::set_policy_password` erabil daiteke zerbitzuaren irakurketa-soilik kontua aktibatzeko. Aldagaietako bat falta bada edo hutsik badago, akatsa itzuliko da. Biak ezarri gabe, tokiko lehenetsitako taldea erabiltzen da, eta eskaera bakoitzeko CPU-tartea 1 segundokoa da.

Lan-nukleo bakoitzak erakundearen eta lotutako erabiltzaileen arabera muga-cachea erabiltzen du. Lotu gabeko erabiltzaileentzat, irakurketa-soilik taldea 1 da. Plataformak talde-zenbaki numerikoekin konfiguratzen du `group` hashea, eta erakundeko kontuek irakurketa-soilik baimena dute. Lehen irakurketan, eskaera konkurrenteak bateratzen dira; cachetik asmatuz gero, ez da kudeaketa-liburutegia itxaron behar. Erabiltzaile aktiboen kasuan, cachea 2,5 segundoz betetzean atzeko planoaren freskatzea abiarazten da, eta 5 segundoz betetzean balio berria lortu behar da nahitaez. Erabiltzaile lasaiak ez du erregularki kontsultarik abiarazten.

Taldearen irakurketak gehienez 2 segundoz ilaran itxaroten du; itxaronaldia ez da zerbitzuko CPU-tartean sartzen. Politika baliogurik ez dagoenean, exekuzioa ukatzen da, eta PostgreSQL-ek irekitako transakzioak atzera egiten ditu. Dagoeneko hasitako eskaerek aurrekontu jatorra mantentzen dute. Taldearen konfigurazioak ez ditu liburutegiaren baimenak edo erabilera historikoa aldatzen.

## Pluggin pertsonalizatuak

`ServerApp`-ek berez aktibatutako ezaugarri guztien barneko hedapenak kargatzen ditu, eta hedapen pertsonalizatuak gehitu ahal zaizkie. Egoerarik gabeko plugginak `with_auto_plugin`-ek automatikoki instalatzen ditu abiaraztean; `with_plugin`-ek, berriz, hedapena erregistratzen du soilik, `CREATE EXTENSION` aginduren zain:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Hedapen pertsonalizatuaren adibidea")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` eta antzeko nukleo-barneko egoerak dituzten plugginek `with_plugin_factory` edo `with_auto_plugin_factory` erabiltzen dute; fabrika-ixapenak nukleo guztien artean transmititzen dira, eta plugginaren instantziek ez dute `Send` bete behar, lan-nukleo bakoitzak berreraikitzen baititu:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Adibide osoa `examples/custom_plugin.rs` fitxategian dago.

Behar ez diren barneko hedapenak `Cargo.toml`-n kendu daitezke, behar diren motorren ezaugarriak gordeaz:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` eta `hstore` artean aktibatzen direnak bakarrik sartzen dira binarian; aktibatutakoak ez diren hedapenak eta haien mendekotasunak ez dira binarian sartzen.

## Konpilazioa eta exekuzioa

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Lehenik, abiarazi PD eta TiKV. PD-ren helbidea `--pd-endpoint-li` bidez edo konfigurazio-fitxategian adierazi. Zerbitzuak PD bidez deskodetzen du giltza-espazioa eta TiKV-rekin konektatzen du; giltza-espazioa lehen aldiz sortzean, `--auto-create-keyspace` aktibatu behar da.

Prozesua gelditzeko, `SIGTERM` edo `SIGINT` erabili: zerbitzariak lotura berriak jasotzeari uzten dio, eta lotura hutsak `FATAL 57P01` mezuaren ondoren ixten dira; aktibo jarraitzen duten saioek gehienez `--shutdown-grace-ms` itxaromendia jasotzen dute; denbora amaituz gero, etena baliatuz atzera egiten dute eta baliabideak askatzen dituzte.

`/metrics`-eko `anydb_conn{state="active"|"idle"}` balioak `ServerStat` bakoitzetik hartzen dira, eta uneko saioen eta itxita dauden loturen kopurua adierazten dute; ez dute eskaerak exekutatze-kopurua islatzen.

### Depurazio-eraikuntzak

Lan-eremuan, `anydb_srv`-ren garapen- eta proba-eraikuntzek optimizazio-maila 1 aktibatzen dute, depurazio-asserzioak eta salbuespenen deskonpilazioa mantenduz. Horrela, protokolo osoaren eraikuntzako stack-unwinding taula txikitzen da, macOS-eko formatu trinkoaren desplazamendu-mugatik harago joatea saihestuz.

`cargo build -p anydb_srv --all-features --bin anydbd` erabil daiteke zerbitzaria eraikitzeko, eta ondoren `size -m target/debug/anydbd` exekutatu `__eh_frame`-ren tamaina ikusteko.

## Komando-lerroa

- `--config <PATH>`: `.nt` konfigurazio-fitxategia irakurtzen du.
- `--keyspace <NAME>`: API v2 keyspace-aren izena; lehenetsiz, `anydb`.
- `--keyspace-id <24-BIT>`: keyspace-aren identifikatzaile esplizitua.
- `--auto-create-keyspace <true|false>`: keyspace-a falta bada, PD API v2 bidez sortzen da; lehenetsiz aktibatuta dago, baina `false` esplizituak balio lehenetsia gainidatzi dezake.
- `--worker-core-cnt <N>`: SQL lan-nukleo kopurua; gainera, Infra nukleo bat dago.
- `--pin-cpu-li <0,2,4>`: CPUren lotura-zerrenda esplizitua.
- `--default-org-timeout <MS>`: `CREATE ORG` sortzean erabiltzen den epearen txantiloi bat; balio lehenetsia `0` da, hau da, mugarik gabe.
- `--tls-mode <disabled|allow|require>`: transferentziako segurtasun-modua; `disabled` esplizitua ez da ziurtagiri-pare batek `allow`-ra aldatzen.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: zerbitzariko ziurtagiria eta giltza pribatua.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: testu arrunteko eta TLS independentearen entzute-helbideak; biak aktibo daude aldi berean.
- `--admin-listen <ADDR>`: kudeaketa-amaieraren helbidea; lehenetsiz, `127.0.0.1:9187`.
- `--pg-port <PORT>`: tokiko socket-aren izeneko portua.
- `--uds-dir <DIR>`: tokiko socketen direktorioa; ezartzean, `.s.PGSQL.<port>` entzuten du gainera.
- `--shutdown-grace-ms <MS>`: itxierarako epe leuna; lehenetsiz, `30000`.
- `--grpc-compression <none|gzip>` eta `--grpc-gzip-level`, `--grpc-compress-min-byte` eta `--grpc-max-decode-byte`: TiKV-ren gRPC konpresioa.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` eta `--autoid-ttl-ms`: AutoID cachea.
- `--pd-endpoint-li <A,B>`: koma bidez bereizitako PD helbideak.

Lehentasuna finkatuta dago: komando-lerroa > `.nt` fitxategiak > integratutako balio lehenetsiak.

## Konfigurazio-fitxategia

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

`autoid.max_entries` eta `autoid.max_entry` biak erabil daitezke; baliokideak dira.

`default_org_timeout`-ek `CREATE ORG` aginduak muga espliziturik eman ez duenean erabiltzen den sortze-epearen txantiloiari baino ez dio eragiten; ez da exekuzio-denborako goren-muga gogorra.

## Erabilera-datuak multzoka idaztea

`usage.flush_interval_ms`-k atzeko planoko TiKV-era erabilera-datuak idazteko tartea kontrolatzen du; balio lehenetsia 60 segundokoa da. Kontsultek konputazio-taldearen arabera CPU-tartea errealitatean egiaztatzen dute. Bi konfigurazioak independenteak dira.

Zerbitzuko datu-baseak erabiltzaile-zenbaki egonkorren arabera biltzen ditu harien CPU-nanosegundoak, eta identifikatu ezin diren erabiltzaileak banako zutabean agertzen dira. Biltegiratzea prozesu bakoitzaren tokiko aldaketa garbiaren arabera kalkulatzen da; minutu bakoitzean egiaztatzen da handitzea edo murriztea 128 MB-ra iritsi den ala ez, eta soberakina UTC-ko ordu osoan bidaltzen da. Erakundeen direktorioaren eta erabilera-kontsultetarako datu-base espezializatuek ez dute ordainketa-ilararekin loturarik. Kudeaketa-eremuko rolen arabera erakusten diren diagnostiko-estatistikak ez dira ordainketa-datu-basean idazten.

Bildutzaile berak erakunde bakoitzaren handitzeak bateratzen ditu, eta lehen datua jasotzean hasi egiten da denbora neurtzen. Kontsulta etengabek ez dute bidalketa atzeratzen. Lasai dagoenean, ez da datu-baseko erabilera idazten; motor bakoitzeko nodo bakoitzak ordu osoan bakarrik eguneratzen eta bidaltzen du aurrerapena. Idazteko elementuak edukiera erdira iristen denean, freskatze esplizitu bat gertatzen denean edo itxiera arrunt batean, aurretiaz saiatzen da bidaltzen. Freskatze bakoitza giltza-espazioaren arabera zatitzen da; huts eginez gero, talde-zenbakia berrerabiltzen da berriro saiatzeko.

Zirkulazio-begizta bakarreko PostgreSQL zerbitzuak handitzeak bihotz-taupada bakoitzean, 10 segundotan, jasotzen ditu eta epea amaitu den egiaztatzen. Lehenetsitako konfigurazioan, bihotz-taupada berriro galdu berri den handitzeak 70 segundora arte itxaron behar izan dezake idazten hasi aurretik. Nukleo anitzeko zerbitzuak, handitzea jasotzean, bildutzailea esnatzen dute.

Nukleo anitzeko PostgreSQL itxi denean, lan-nukleoei amaitzeko eta gainerako handitzeak jasotzeko itxaron egiten zaie. Valkey-k, zerbitzuko entzulea hasi aurretik, idazlearen erregistroa egiteko itxaron egiten du; itxiera arruntean, gehienez 1 segundoz itxaron du ilara husteko. Denbora-muga gaindituz gero, jasotako datuak bidaltzen saiatzen da, eta falta-jarraipenaren egoera gordetzen du. Prozesuaren itxera anormalak bidali gabeko handitzeak gal ditzake. Tarteak laburtzeak eragiketa arrunteko arrisku-leihotxoa murrizten du, baina idazketa-kopurua ere handitzen du.

## Datu-base bakoitzeko erabilera argitaratzea

Atzeko plano fidatuek `server::ledger::publish_database` deitzen dute, zerbitzuko giltza-espazioko erabilera-biltegiratzea, ordainketa-datu-baseko konexioa, direktorioak egiaztatutako datu-basea irekitzeko jasoera eta `end_hour` helaraziz. Datu-base bakoitza argitaratze-zeregin bakar batek prozesatzen du, denboraren arabera. Kontsulta arruntek ez dute ordainketa-datu-basearekin loturarik.

- `end_hour` estatistikan sartzen ez den azken ordua da. Hilabete naturalaren arabera metatzen da, eta hurrengo hilabeteko lehenengo eguneko 00:00etan hilabete aurreko kontuak ixten dira.
- Zerbitzuko motorreko TiKV-ko irudi-izkubatik automatikoki irakurtzen da nodoen aurrerapena. Erregistro-prozesuan dauden, aktiboak eta falta-jarraipeneko nodoak parte hartzen dute egiaztapenean. Eskaeraren azken ordua nodo geldoenen baieztapen-denboratik geroago bada, argitaratzea ukatzen da. `TiKvUsageStore::source_progress` erabiliz arakatzen da arazoa. Atzeko planoko programazio automatikoa eta falta-jarraipenaren konponketa oraindik integratu behar dira.
- Erabiltzaile lehenetsiek, lasai egonda ere, zero-balioa mantentzen dute. Esleipenik gabeko erabilera banako zutabean agertzen da, erabiltzaile-zenbaki zero gisa. Datu-base osoaren laburpena eta xehetasunak irakurketa berekoak dira, eta ezin dira berriz kontabilizatu. Argitaratzeak huts eginez gero, lehenik talde bera berriz saiatzen da.

Biltegiko direktorio nagusian exekutuatu `./app/admin/test.sh --ledger`. Docker-en proba-imajina, `valkey-server` eta `valkey-cli` behar dira. `VALKEY_SERVER` erabil daiteke programaren bidea adierazteko. Eskriptuak behin-behineko TiKV eta Valkey instantzak abiarazten ditu; bi nodoren berrajostea, hilabetetako edukiera, falta diren txostenen uko egitea eta irakurketa soiliko kontsultak egiaztatzen ditu, eta irten ondoren garbitzen du. `ANYDB_TEST_PD` adieraziz gero, kanpoko proba-klusterra berrerabili eta bertako proba-datuak gordeko dira.

## Valkey-ren atzeko planoko birziklatzea egiaztatu

Exekutuatu `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, eta egiaztatu berrabiarazi ondoren atzeratutako zereginak garbitzen diren, ziklo bakoitzean muga lortu ondoren berehala jarraitu ahal den, eta lasaitasunean eskanatzea geldiarazten den. Datu-maleta txikiak giltza bakoitza ezabatuz kentzen dira; datu-maleta handiak, berriz, pilatuta birzikla daitezke. Proban birziklatzeko zain dagoen ilara egiaztatzen da: ezin da atal osoak ezabatzeen aldi kopurutik prozesatutako zereginen kopurua edo biltegiratze-erabilera kalkula.

## Kudeaketa-eremua

- `GET /healthz`: prestutasun-egiaztapena; `ok` itzultzen du.
- `GET /livez`: bizirik dagoen-egiaztapena; `ok` itzultzen du.
- `GET /metrics`: Prometheus formatuko testua; konexio-kopurua, TSO atzerapena, TiKV `slow_score` balioa, CDC atzerapena, fakturazioaren idazketa-akzioak, paging/bucket atzeraegiteak, giltza-desegikuntza, Region berrsaioak eta erreplikazio-atzerapena biltzen ditu. Konexio-kopurua eta eskaera-kontagailuak lan-nukleoetako errealitateko kontagailuetatik datoz, eta kontsultaren ondoren berehala aldatzen dira.

Kudeaketa-eremuko konexio bakoitza bere ataza independente batean prozesatzen da; irakurketa-eskaeren buruek denbora-muga dute, eta aldi bereko konexioen kopuruak goi-muga bat du. Bezero motelak ez ditu `/metrics`, `/healthz` edo `/livez` bideak blokeatzen.

## Sarea eta nukleoa

Entzuleak `SO_REUSEPORT` eta `TCP_DEFER_ACCEPT` aukerak aktibatzen ditu, eta konexioei keep-alive eta, ahal den neurrian, `TCP_USER_TIMEOUT` ezartzen dizkie. `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl parametroen doikuntza automatikoan baino ez da oinarritzen; `SO_RCVBUF` ez du mugatzen, eta jasotze-leihoaren doikuntza automatikoa desaktibatzea saihesten du.
