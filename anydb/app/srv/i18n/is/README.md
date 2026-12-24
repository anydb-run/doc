# anydbd

`anydbd` er þjónustudæmonn anydb: tengir PostgreSQL hlustara á `N` vinnukjarna, með óháðum Infra kjarna sem ber katalog CDC, GC og reikninga, og veitir samtímis Prometheus stjórnunarenda.

Þetta er ætlað fyrir aðstæður þar sem þarf að keyra PostgreSQL-samkvæma þjónustu fyrir fleiri samtök á einni vélinni eða í íláti. Hver vinnukjarni er bundinn við eigið `SO_REUSEPORT`-nýtingarstig án miðstýrðrar áætlanagerðar, og hvert samtal tilheyrir aðeins einum kjarna.

Raunveruleg klusterræsing fer í gegnum `server::run_topology`: `anydb::run_topology` býr til `N + 1`-bundna topólogíu (Infra-kjarni + vinnukjarnar), þar sem hver vinnukjarni er bundinn við eigið nýtingarstig og fyrsti vinnukjarninn ber jafnframt stjórnendaviðmótið.

Þegar fleirir eyðnueiginleikar eru virkjaðir samtímis, sá sami vinnukjarni tengir utan PostgreSQL hlustara, og tengir sjálfgefnar gólfur fyrir aðra eyðnur samkvæmt `EngineModuleSpi` lýsingu (MariaDB `3306`, Oracle `1521`, Valkey `6379`), allir protokoll deila sömu `hio` atburðahjóli. Protokollvinnsla fyrir fleirar en PostgreSQL eyðnur keyrir í sínum þjónustupakka síðar, núverandi uppbygging ber á hlustun, fjölda vinnukjarna og snilldar lokun.

`pg` eiginleiki virkjar samtímis Wire þjónustu og stjórnunarenda; ef aðeins `mariadb`, `oracle` eða `valkey` er virkjað, `serve` tengir aðeins sjálfgefna gölfu við áfanga eyðni, stjórnunarenda er ekki aðgengilegur. Hver ein eiginleiki getur kompiert sjálfstætt, án þess að draga óþarfa protokollstökla.

## Stjórnun samtaka og reiknihópa

Sérstök uppsetning getur stillt `ANYDB_VALKEY_PLANE=sys` til að opna samtakaskrár eða `usage` til að opna notkunarskoðun samtakanna. Þessi tvö eru sett upp aðskilin og nota óháð lyklarými og aðgangsskírteini. Við ræsingu verður að gefa upp `ANYDB_VALKEY_PASSWORD`. Ef engin notkun er stillt bjóða venjuleg nýtingarstig ekki þessar skipanir. `SELECT` getur ekki skipt um notkun. Nánar í [stjórnendaviðmóti](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Slökkunarstaða samtaka er vistuð í kerfislýkrými. Þegar PostgreSQL-skrár og kerfisskrár eru aðskildar fylgja vinnutákin jafnframt eftir gagnasafnsupplýsingum samtakanna og endurheimta áskrift eftir eigin framvindu. Valkey endurnýtir streymi breytinga kerfisins. Eftir að slökkun hefur verið samþykkt loka hvert tákn gamlar tengingar aðeins þegar það fær tilkynningu. Stjórnendaaðgangur og notkunarskoðunaraðgangur sem eru settir upp aðskilin þurfa að fá aðganginn afturkallaðan sérstaklega.

Fyrirmyndin notar nýtt form fyrir skrár samtaka og gagnagrunna. Við skiptingu á útgáfum er notað autt lyklarými og reiknihópar og aðgangsréttindi reiknað upp að nýju. Þjónninn flytur ekki gömul gögn sjálfkrafa.

Stillið bæði `ANYDB_POLICY_SOCKET` og `ANYDB_POLICY_PASSWORD` svo vinnukjarnar PostgreSQL og Valkey geti lesið stjórnendabókina í gegnum staðbundna sokköl. Opnið fyrst lesaðgang fyrir þjóninn með `anydb_admin::AdminExt::set_policy_password`. Ef ein breyta vantar eða er tóm verður villu. Ef hvorug er stillt er staðbundinn sjálfgefinn hópur notaður, en CPU-tímaþröskuldur fyrir einstaka beiðni er 1 sekúnda.

Hver vinnukjarni skilar útkomu eftir samtaki og tímamörkum fyrir tengda notendur. Ótengdir notendur tilheyra lesandi hópi 1. Vettvangurinn stillir `group`-hasi með tölulegum hópnúmerum og reikningsnotendur samtakanna hafa aðeins lesaraðgang. Við fyrstu lestur eru samhliða beiðnir sameinaðar og ef búfærskil er fengið þarf ekki að bíða eftir stjórnendabókinni. Virkir notendur kveikja á bakgrunnsendurnýjun eftir að búfærið hefur verið fullt í 2,5 sekúndur og verða að fá nýtt gildi eftir 5 sekúndur. Óvirkir notendur kveikja ekki á reglubundinni athugun.

Lestur hóps getur falið í sér bið í biðröð í allt að 2 sekúndur, en biðin telst ekki inn í viðskipta-CPU. Ef engin gild stefna er fyrir hendi er framkvæmd hafnað og PostgreSQL afturkallar opnaðir viðskipti. Beiðnir sem hafa þegar hafist halda áfram með upphaflega úthlutun. Stilling hóps breytir ekki aðgangsréttindum bókarinnar né fyrri notkun.

## Eiginlegrar viðbætur

`ServerApp` setur sjálfgefinn allir innbyggðar útstækkanir sem virkjuðar eru í núverandi eiginleikum, og getur bætt við eigin útvíkjanir á ofan við. Staðlausrar viðbætur eru sjálfkrafa innsettir af `with_auto_plugin` við ræsingu, `with_plugin` skráir aðeins útstækkun og bíður eftir `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Dæmi um eiginlega útstækkun")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Viðbætur sem halda `Rc`, `Cell` eða öðrum innan kjarna ástandi nota `with_plugin_factory` eða `with_auto_plugin_factory`, verksmiðju loka farast á milli kjarna, viðbót dæmi sjálft krefst ekki `Send`, hver vinnukjarni endurgjörir:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Fullt dæmi séð í `examples/custom_plugin.rs`.

Óþarfar innbyggðar útstækkanir geta verið skorpað í `Cargo.toml`, samtímis varðveita nauðsynlegar eyðnuaðgerðir:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Hvilkar af `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` sem eru virkjaðar, aðeins þær eru kompiertaðar; óvirkjaðar útstækkanir og heimilisþær fara ekki inn í tvíundakerfið.

## Samsetning og keyra

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Ræsið fyrst PD og TiKV. Tilgreinið PD-adressu með `--pd-endpoint-li` eða í stillingarskrá. Þjónninn leysir lyklarýmið í gegnum PD og tengist TiKV. Við fyrstu stofnun lyklarýmis þarf að virkja `--auto-create-keyspace`.

Stöðva ferlið með `SIGTERM` eða `SIGINT`: þjónusta stöðvar að taka við nýjum tengingum, hvíldar tengingar fáa `FATAL 57P01` og loka; enn virkir sessur bíðar að mestu `--shutdown-grace-ms`, eftir tímamót er afturkallað með afbrotstóka og endurheimt.

`anydb_conn{state="active"|"idle"}` í `/metrics` kemur frá hverjum `ServerStat`, endurspeglar núverandi sessa og hvíldar tengingar, ekki setukeyrslutölur.

### Aðgerðar- og prófunarbygging

Innan vinnusvæðisins virkja þróunar- og prófunarbyggingar `anydb_srv` fyrsta stig fínstýringar en halda staðfestingum fyrir aðgerðir og útfærslu undantekninga. Þetta minnkar staflaútfærslutöflu byggingar fyrir allt samskiptakerfið og kemur í veg fyrir að hún fari út fyrir hliðarbil samþjappaðs útfærsluformáts macOS.

Hægt er að byggja þjóninn með `cargo build -p anydb_srv --all-features --bin anydbd` og keyra síðan `size -m target/debug/anydbd` til að sjá stærð `__eh_frame`.

## Skipanalína

- `--config <PATH>`: Les `.nt` stillingaskrá.
- `--keyspace <NAME>`: API v2 keyspace nafn, sjálfgefið `anydb`.
- `--keyspace-id <24-BIT>`: Beint keyspace auðkennið.
- `--auto-create-keyspace <true|false>`: Myndar keyspace með PD API v2 ef vantar, sjálfgefið virkt; beint `false` yfirskrifar sjálfgefið.
- `--worker-core-cnt <N>`: Fjöldi SQL vinnukjarna; auka 1 Infra kjarni.
- `--pin-cpu-li <0,2,4>`: Beint vinnuhjörð skilgreiningarlisti.
- `--default-org-timeout <MS>`: Fyrirmynd fyrir sköpunartíma við `CREATE ORG`, sjálfgefið gildi `0` þýðir engin takmörk.
- `--tls-mode <disabled|allow|require>`: Gagnflutningsöryggislegis; beint `disabled` er ekki yfirskriðin af gögnagagnapari í `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Þjónustugögn og loka.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Gagn og eiginleitt TLS hlustunaröð; báðir virkjaðir samtímis.
- `--admin-listen <ADDR>`: Stjórnunarenda öð, sjálfgefið `127.0.0.1:9187`.
- `--pg-port <PORT>`: Gólfunum í staðbundinni socket skrá.
- `--uds-dir <DIR>`: Staðbundnum möppu; þegar stillt, hlustar auka á `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Lokun náðartímabil, sjálfgefið `30000`.
- `--grpc-compression <none|gzip>` og `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC þjöfnun.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID góma.
- `--pd-endpoint-li <A,B>`: Kommaaðskilin PD öð.

Fyrirbyggð forgangsröð er fastsett: skipanalína > `.nt`-skrá > innbyggð sjálfgefin gildi.

## Stillingarskrá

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

Bæði `autoid.max_entries` og `autoid.max_entry` má nota; þau eru jafngild.

`default_org_timeout` hefur aðeins áhrif á fyrirmynd sköpunartíma þegar `CREATE ORG` gefur ekki upp takmörk skýrt; það er ekki harður hámarkstími á keyrslutíma.

## Hópfærsla notkunar

`usage.flush_interval_ms` stjórnar millibili bakgrunnsfærslu notkunar til TiKV, sjálfgefið 60 sekúndur. Beiðnir athuga CPU-tímaþröskuld reiknihópsins í rauntíma. Þessar tvær stillingar eru óháðar.

Viðskiptabókin safnar saman CPU-nanósekúndum þráða eftir stöðugum notendanúmerum og óþekktir notendur eru settir í sérstakan dálk. Geymslan reiknar út frá staðbundinni hreinni breytingu hvers ferlis og athugar einu sinni á mínútu hvort aukning eða minnkun hafi náð 128 MB; afgangurinn er sendur inn við heila UTC-tíma. Sérstakar bókir fyrir samtakaskrár og notkunarskoðun tengjast ekki gjaldskrárbiðröðinni. Greiningargögn sem stjórnendaviðmót sýnir eftir hlutverki eru ekki lengur send inn í gjaldskrárbókina.

Sama safnari sameinar aukningar frá öllum samtökum og byrjar að telja tíma þegar fyrsta skráning berst. Stöðugar beiðnir fresta ekki innsendingu. Þegar ekkert er í gangi er notkun gagnagrunns ekki send inn; hvert tákn á hverri vélbúnaðareiningu uppfærir aðeins innsendingarframvindu við heila tíma. Ef biðröð nær helmingi af getu sinni, ef endurnýjun er framkvæmd skýrt eða ef þjónninn er lokaður á eðlilegan hátt, er reynt að senda inn gögnin fyrr. Ein endurnýjun er skipt í blokkir eftir marklyklarými; ef það mistekst er sama flokksnúmerið notað aftur.

PostgreSQL-þjónn með einni viðburðarás safnar aukningum með hjartslætti á 10 sekúndna fresti og athugar hvort frestunartími hafi liðið. Með sjálfgefnum stillingum gæti aukning sem missti nýjustu hjartslátt þurft að bíða um 70 sekúndur áður en hún byrjar að sendast inn. Þjónn með fleiri kjörnum vekur safnara þegar hann fær aukningu.

Þegar PostgreSQL-þjónn með fleiri kjörnum er lokað bíður hann eftir að vinnukjarnar ljúki störfum og móti eftirstandandi aukningu. Valkey bíður eftir að skráningaraðilar skrái sig áður en nýtingarviðmót viðskiptanna er opnað og bíður að hámarki 1 sekúndu til að tæma biðröðina við eðlilega lokun. Ef tíminn rennur upp er samt reynt að senda inn gögn sem hafa borist og haldið áfram með skráningu um vantar skýringar. Óvæntur útganga ferlis getur valdið því að óinnsendar aukningar glatist. Styttra millibil dregur úr áhættuviðmiði við eðlilega rekstur en eykur einnig fjölda innsendinga.

## Birting notkunar fyrir hvern gagnagrunn

Traustur bakgrunnur kallar `server::ledger::publish_database` og gefur inn notkunargeymslu viðskiptalyklarýmis, tengingu við gjaldskrárbók, staðfestingu um opnun gagnagrunns sem hefur verið sannreynd í skránni og `end_hour`. Hver gagnagrunnur er afgreiddur í tímaröð af einni birtunaverkefni. Venjulegar beiðnir tengjast ekki gjaldskrárbókinni.

- `end_hour` er lokatími sem er ekki með í tölfræðinni. Gögn eru tekin saman eftir náttúrulegum UTC-mánuði og miðnætti fyrsta dag næsta mánaðar er notað til að loka reikningi síðasta mánaðar.
- Framvinda tákna er lesin sjálfkrafa úr TiKV-skoðunarmynd viðskiptavélunar. Bæði tákn í skráningu, virk tákn og tákn án skráningar taka þátt í staðfestingu. Ef lokatími beiðnarinnar fer fram yfir staðfestingartíma hægfara táknsins er birtun hafnað. Notið `TiKvUsageStore::source_progress` til að leita að ástæðunni. Sjálfvirk áætlanagerð og viðgerð skráningarleysi í bakgrunni þurfa enn að tengjast.
- Sjálfgefnir notendur halda núllgildi jafnvel þegar þeir eru óvirkir. Ótilheyrandi notkun er sett í sérstakan dálk með notendanúmeri 0. Heildun og smáatriði fyrir allan gagnagrunninn koma úr sömu lestur; ekki má telja þau tvisvar. Ef birtun mistekst er fyrst reynt aftur með sama flokki.

Keyrðu `./app/admin/test.sh --ledger` í rót safnsins. Þarf Docker-prófunarmynd, `valkey-server` og `valkey-cli`. Hægt er að nota `VALKEY_SERVER` til að tilgreina slóð að forritinu. Skriftin ræsir tímabundna TiKV og Valkey, sannreynir endurleikun á tveimur hnútum, fjölda yfir mánaðamót, hafnir vantar skýrsla og aðeins-lasaskýrslur, og hreinsar eftir lokun. Ef `ANYDB_TEST_PD` er tilgreint endurnýtist ytri prófunarklasi og prófunargögnin í honum varðveitast.

## Sannreyna bakgrunnshöfnun Valkey

Keyrðu `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` og athugaðu hvort uppsafnað verkefni séu leyst eftir endurræsingu, hvort unnt sé að halda strax áfram þegar hámarki er náð í hverri umferð og hvort skönnun hætti þegar kerfið er óvirkt. Smávægum gögnum er eytt lykil fyrir lykil, en stórmagni má sameina og endurheimta. Prófunin sannreynir röð verkefna sem bíða endurheimtar; ekki má áætla fjölda afgreiddra verkefna eða geymslunotkun út frá fjölda sinnum sem heilt hluta var eytt.

## Stjórnunargrænviður

- `GET /healthz`: tilbúnleikakönnun, skilar `ok`.
- `GET /livez`: lifunarkönnun, skilar `ok`.
- `GET /metrics`: Prometheus-texti, inniheldur fjölda tenginga, TSO-töf, `slow_score` í TiKV, CDC-töf, uppfærslur gjaldskráningar, afturköll paging/bucket, læsingarúrlausn, endurtilraunir Region og afritunartöf. Fjöldi tenginga og beiðnatölur koma frá rauntímateljum vinnukjarna og breytast strax eftir fyrirspurn.

Hver tenging við stjórnunargrænviðinn er afgreidd í sjálfstæðu verkefni; lestur beiðnahausa hefur tímatök og hámarkssamþjögn er sett; hægir viðskiptavinir loka ekki á `/metrics`, `/healthz` eða `/livez`.

## Net og kjarni

Heyrslan virkjar `SO_REUSEPORT` og `TCP_DEFER_ACCEPT` og stillir keep-alive fyrir tengingar ásamt bestu mögulegu `TCP_USER_TIMEOUT`. Hún treystir eingöngu á sjálfvirk stillingu sysctl fyrir `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, takmarkar ekki `SO_RCVBUF`, til að forðast að loka sjálfvirkri stillingu móttökugluggans.
