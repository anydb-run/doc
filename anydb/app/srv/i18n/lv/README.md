# anydbd

`anydbd` ir anydb pakalpojuma dāmons: tas piesaista PostgreSQL klausītājus `N` darba kodoliem, bet neatkarīgs Infra kodols nodrošina kataloga CDC, GC un rēķināmību, vienlaikus piedāvājot arī Prometheus pārvaldības galu.

Tas ir paredzēts scenārijiem, kuros vienā lokālajā mašīnā vai konteinerā nepieciešams palaist vairāku organizāciju PostgreSQL saderīgus pakalpojumus. Katrs darba kodols ir piesaistīts savam `SO_REUSEPORT` klausītājam, un centrālā plānotāja nav; katra sesija pieder tikai vienam kodolam.

Reāls klasteris tiek palaists, izmantojot `server::run_topology`: `anydb::run_topology` izveido `N + 1` piesaistes topoloģiju (Infra kodols + darba kodoli), kurā katrs darba kodols ir piesaistīts savam klausītājam, bet pirmais darba kodols vienlaikus apkalpo arī pārvaldības saskarni.

Vienlaikus aktivizējot vairāku dzinēju funkcijas, tas pats darba kodols papildus PostgreSQL klausītāja piesaistei saskaņā ar `EngineModuleSpi` deskriptoru piesaista arī noklusējuma ostas pārējiem dzinējiem (MariaDB `3306`, Oracle `1521`, Valkey `6379`), un visiem protokoliem tiek izmantots viens un tas pats `hio` notikumu cīkla. Ne-PostgreSQL dzinēju protokolu apstrādi vēlāk nodrošinās attiecīgie pakalpojumu crate moduļi; pašreizējā konfigurācija atbild par klausīšanos, darba kodolu skaitu un gludo izslēgšanu.

Funkcija `pg` vienlaikus aktivizē Wire pakalpojumu un pārvaldības galu; aktivizējot tikai `mariadb`, `oracle` vai `valkey`, `serve` piesaista tikai attiecīgā dzinēja noklusējuma ostu, un pārvaldības gals nav pieejams. Katru atsevišķo funkciju var kompilēt neatkarīgi, neiekļaujot nesaistītas protokolu kaudzes.

## Organizāciju pārvaldība un skaitļošanas grupas

Īpašā izvietošanā var iestatīt `ANYDB_VALKEY_PLANE=sys`, lai atvērtu organizāciju katalogu, vai arī `usage`, lai atvērtu šīs organizācijas resursu patēriņa apskatus. Abi varianti tiek izvietoti atsevišķi, izmantojot neatkarīgu atslēgu telpu un autentifikācijas datus. Palaišanas laikā obligāti jānorāda `ANYDB_VALKEY_PASSWORD`. Ja lietojums nav iestatīts, parastie klausītāji šos komandus nenodrošina. Ar `SELECT` lietojumu pārslēgt nevar. Sīkāku informāciju skatiet sadaļā [Pārvaldības saskarne](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Organizācijas neaktivizētais statuss tiek glabāts sistēmas atslēgu telpā. Ja PostgreSQL katalogs un sistēmas katalogs ir atdalīti, darba mezgli papildus abonē organizācijas metadatus un atjauno abonēšanu atbilstoši savam progresam. Valkey atkārtoti izmanto sistēmas izmaiņu straumi. Pēc neaktivizēšanas apstiprināšanas katrs mezgls aizver veco savienojumu tikai pēc paziņojuma saņemšanas. Atsevišķi izvietotajiem pārvaldības un resursu patēriņa lasīšanas kontiem pilnvaras jāatceļ atsevišķi.

Prototipā tiek izmantots jauns organizāciju un datubāžu ierakstu formāts. Pārslēdzot versiju, tiek izmantota tukša atslēgu telpa, un skaitļošanas grupas un kontu tiesības tiek inicializētas no jauna. Pakalpojums vecos datus automātiski neceļ.

Vienlaikus iestatot `ANYDB_POLICY_SOCKET` un `ANYDB_POLICY_PASSWORD`, PostgreSQL un Valkey darba kodoli var izmantot lokālo ligzdu, lai lasītu pārvaldības bibliotēku. Vispirms ar `anydb_admin::AdminExt::set_policy_password` jāieslēdz pakalpojuma tikai-lasāms konts. Ja kāda no mainīgajām vērtībām trūkst vai ir tukša, tiek ģenerēta kļūda. Ja nav iestatīta neviena no tām, tiek izmantota lokālā noklusējuma grupa, un viena pieprasījuma CPU laika limits ir 1 sekunde.

Katrs darba kodols izmanto kešatmiņu, kuras derīguma termiņš ir atkarīgs no organizācijas un piesaistītajiem lietotājiem. Nepiesaistītiem lietotājiem tiek izmantota tikai-lasāma 1. grupa. Platforma ar skaitliskiem grupas numuriem konfigurē `group` hašu, un organizāciju kontiem ir tikai-lasāmas tiesības. Pirmajā lasījumā vienlaicīgi pieprasījumi tiek apvienoti, un, ja kešatmiņa atrod atbilstošu ierakstu, pārvaldības bibliotēka nav jāgaida. Aktīvi lietotāji pēc 2,5 sekunžu ilgas kešatmiņas pilnības izraisa fona atjaunināšanu, bet pēc 5 sekundēm jaunā vērtība ir obligāti jāiegūst. Neaktīvi lietotāji periodisku pārbaudi neizraisa.

Grupas lasīšana ietver rindas gaidīšanu ne ilgāk par 2 sekundēm, un šis gaidīšanas laiks netiek ieskaitīts lietojuma CPU laikā. Ja nav derīgas politikas, izpilde tiek atteikta, un PostgreSQL atceļ atvērtos darījumus. Jau sāktie pieprasījumi turpina izmantot sākotnējo budžetu. Grupas konfigurēšana nemaina bibliotēkas tiesības vai vēsturisko resursu patēriņu.

## Pielāgoti spraudņi

`ServerApp` pēc noklusējuma ielādē visus pašreizējām funkcijām aktivizētos iekšējos paplašinājumus un ļauj tiem pievienot arī pielāgotus paplašinājumus. Bezstāvokļa spraudņus palaišanas laikā automātiski instalē `with_auto_plugin`, savukārt `with_plugin` tikai reģistrē paplašinājumu un gaida `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Pielāgota paplašinājuma piemērs")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Spraudņi, kas glabā kodola iekšējo stāvokli, izmantojot `Rc`, `Cell` u.c., izmanto `with_plugin_factory` vai `with_auto_plugin_factory`; ražošanas slēgums tiek pārraidīts starp kodoliem, un pašam spraudņa eksemplāram nav nepieciešams īstenot `Send`, jo katrs darba kodols to izveido no jauna:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Pilnīgs piemērs atrodams failā `examples/custom_plugin.rs`.

Nevajadzīgos iekšējos paplašinājumus var izņemt no `Cargo.toml`, vienlaikus saglabājot nepieciešamās dzinēju funkcijas:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Tiek iekļauti tikai tie no `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` un `hstore`, kas ir aktivizēti; neaktivizētie paplašinājumi un to atkarības netiek iekļautas binārajā failā.

## Kompilēšana un palaišana

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Vispirms palaidiet PD un TiKV. Norādiet PD adresi, izmantojot `--pd-endpoint-li` vai konfigurācijas failu. Pakalpojums ar PD palīdzību analizē atslēgu telpu un izveido savienojumu ar TiKV; pirmreizējai atslēgu telpas izveidei jāieslēdz `--auto-create-keyspace`.

Procesu var izslēgt, nosūtot `SIGTERM` vai `SIGINT`: pakalpojums pārtrauc pieņemt jaunus savienojumus, neaktīvi savienojumi pēc `FATAL 57P01` kļūdas tiek aizvērti; joprojām aktīvās sesijas tiek gaidītas ne ilgāk par `--shutdown-grace-ms`, pēc laika izskaitā tās tiek atsauktas ar pārtraukšanas žetonu un atbrīvotas.

`/metrics` rādītājs `anydb_conn{state="active"|"idle"}` tiek ņemts no katras `ServerStat` un atspoguļo pašreizējo sesiju un apturēto savienojumu skaitu, nevis izpildīto teikumu skaitu.

### Atkļūdošanas kompilācija

Darbības direktorijā `anydb_srv` izstrādes un testēšanas kompilācijās tiek ieslēgta pirmā līmeņa optimizācija, vienlaikus saglabājot atkļūdošanas apgalvojumus un izņēmumu izplešanos. Tas samazina pilnā protokola kompilācijas steka izplešanās tabulas apjomu, novēršot pārsniegšanu virs macOS kompaktās izplešanās formāta nobīdes diapazona.

Serveri var kompilēt ar `cargo build -p anydb_srv --all-features --bin anydbd`, pēc tam ar `size -m target/debug/anydbd` pārbaudot `__eh_frame` lielumu.

## Komandrinda

- `--config <PATH>`: nolasīšana no `.nt` konfigurācijas faila.
- `--keyspace <NAME>`: API v2 keyspace nosaukums; pēc noklusējums ir `anydb`.
- `--keyspace-id <24-BIT>`: skaidri norādīts keyspace identifikators.
- `--auto-create-keyspace <true|false>`: ja keyspace nav, tas tiek izveidots, izmantojot PD API v2; pēc noklusējums ir ieslēgts; skaidri norādīta vērtība `false` pārraksta noklusējuma vērtību.
- `--worker-core-cnt <N>`: SQL darba kodolu skaits; papildus tiek izmantots 1 Infra kodols.
- `--pin-cpu-li <0,2,4>`: skaidri norādīts CPU piesaistes saraksts.
- `--default-org-timeout <MS>`: `CREATE ORG` izveides posma veidne; noklusējuma vērtība `0` nozīmē bez ierobežojuma.
- `--tls-mode <disabled|allow|require>`: pārraides drošības režīms; skaidri norādīta vērtība `disabled` netiks pārveidota par `allow` ar sertifikātu pāri.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: servera sertifikāts un privātā atslēga.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: nešifrēta un atsevišķa TLS klausīšanās adrese; abas ir spēkā vienlaikus.
- `--admin-listen <ADDR>`: pārvaldības gala adrese; pēc noklusējums ir `127.0.0.1:9187`.
- `--pg-port <PORT>`: ports lokālā socket faila nosaukumā.
- `--uds-dir <DIR>`: lokālā socket direktorija; ja tā ir norādīta, tiek klausīts arī `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: gludās izslēgšanas lauks; pēc noklusējums ir `30000`.
- `--grpc-compression <none|gzip>` un `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC saspiešana.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID kešatmiņa.
- `--pd-endpoint-li <A,B>`: ar komatiem atdalītas PD adreses.

Prioritāte ir fiksēta: komandrinda > `.nt` fails > iebūvētais noklusējums.

## Konfigurācijas fails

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

Gan `autoid.max_entries`, gan `autoid.max_entry` ir lietojami, abi ir ekvivalenti.

`default_org_timeout` ietekmē tikai `CREATE ORG` izveides posma veidni, ja ierobežojums nav norādīts tieši; tas nav darbības laika stingrais augšējais limits.

## Resursu patēriņa masveida ierakstīšana

`usage.flush_interval_ms` nosaka fona ierakstīšanas intervālu resursu patēriņa datos TiKV, un noklusējuma vērtība ir 60 sekundes. Vaicājumos CPU laika limits tiek pārbaudīts reāllaikā atbilstoši skaitļošanas grupai. Šie divi iestatījumi ir neatkarīgi.

Darījumu datubāzē tiek apkopoti pavedienu CPU nanosekundi pēc stabiliem lietotāju numuriem, bet neidentificēti lietotāji tiek norādīti atsevišķā kolonnā. Uzglabāšana tiek aprēķināta pēc katra procesa lokālās neto izmaiņas, un reizi minūtē tiek pārbaudīts, vai pieaugums vai samazinājums sasniedzis 128 MB; atlikusī daļa tiek iesniegta nākamajā UTC veselās stundas brīdī. Organizāciju kataloga un resursu patēriņa apskates īpašās datubāzes nav pieslēgtas maksājumu rindai. Pārvaldības saskarnes diagnostikas statistika, kas tiek parādīta atbilstoši lomai, vairs netiek ierakstīta maksājumu datubāzē.

Viens un tas pats apkopotājs apvieno dažādu organizāciju pieaugumus un sāk laika skaitīšanu pēc pirmā ieraksta saņemšanas. Nepārtraukti vaicājumi neatliek iesniegšanu. Neaktivitātes laikā datubāzē netiek ierakstīts resursu patēriņš, un katra dzinēja katrs mezgls atjaunina iesniegšanas progresu tikai veselas stundas sākumā. Ja sagaidāmo ierakstu skaits sasniedz pusi no ietilpības, tiek izsaukta manuāla atjaunināšana vai notiek normāla izslēgšana, iesniegšana tiek mēģināta agrāk. Viena atjaunināšana tiek sadalīta blokos atbilstoši mērķa atslēgu telpai; neveiksmes gadījumā tiek atkārtots mēģinājums, izmantojot to pašu partijas numuru.

PostgreSQL pakalpojums ar vienu notikumu cilpu ik pēc 10 sekundēm sirdspukstu laikā savāc pieaugumus un pārbauda, vai nav pienācis termiņš. Ar noklusējuma konfigurāciju pieaugums, kura sirdspuksts tikko tika palaists garām, varbūt tiks ierakstīts tikai pēc aptuveni 70 sekundēm. Daudzkodolu pakalpojums modina apkopotāju, tiklīdz saņem pieaugumu.

Daudzkodolu PostgreSQL izslēgšanas laikā tiek gaidīts, līdz darba kodoli pabeidz darbu un nosūta atlikušos pieaugumus. Valkey pirms darījumu klausītāja palaišanas gaida, līdz ierakstīšanas puse reģistrējas; normālas izslēgšanas laikā tas gaida ne ilgāk par 1 sekundi, lai iztukšotu rindu. Ja laiks beidzas, tas joprojām mēģina iesniegt saņemtos datus un saglabā trūkstošā ziņojuma statusu. Procesa neparasta iziešana var izraisīt neiesniegto pieaugumu zudumu. Intervāla saīsināšana samazina riska logu normālā darbības laikā, taču palielina ierakstīšanas reižu skaitu.

## Katras datubāzes resursu patēriņa publicēšana

Uzticams fona komponents izsauc `server::ledger::publish_database`, norādot darījumu atslēgu telpas resursu patēriņa glabātuvi, maksājumu datubāzes savienojumu, katalogā verificētu datubāzes atvēršanas apliecinājumu un `end_hour`. Katru datubāzi apstrādā viena publicēšanas uzdevuma saskaņā ar laika secību. Parastie vaicājumi ar maksājumu datubāzi nesavienojas.

- `end_hour` ir pēdējā stunda, kas netiek iekļauta statistikā. Dati tiek summēti pēc UTC kalendārā mēneša, un nākamā mēneša pirmās dienas pulksten 00 tiek slēgts iepriekšējais mēnesis.
- Mezglu progress tiek automātiski nolasīts no darījumu dzinēja TiKV momentuzņēmuma. Pārbaudē piedalās gan reģistrētie, gan aktīvie, gan trūkstošā ziņojuma statusā esošie mezgli. Ja pieprasījuma beigu laiks pārsniedz lēnākā mezgla apstiprinājuma laiku, publicēšana tiek atteikta. Problēmas var diagnosticēt, izmantojot `TiKvUsageStore::source_progress`. Fona automātiskā plānošana un trūkstošo ziņojumu labošana vēl nav integrēta.
- Pat neaktīviem noklusējuma lietotājiem tiek saglabāta nulles vērtība. Nepiederošais resursu patēriņš tiek norādīts atsevišķā kolonnā ar lietotāja numuru 0. Datubāzes kopējais apkopojums un sīkākie dati tiek iegūti no viena un tā paša lasījuma, tāpēc tos nedrīkst skaitīt divreiz. Publicēšanas neveiksmes gadījumā vispirms tiek atkārtots tas pats partijas mēģinājums.

Izpildiet `./app/admin/test.sh --ledger` repozitorijas saknes direktorijā. Nepieciešams Docker testa attēls, `valkey-server` un `valkey-cli`. Ar `VALKEY_SERVER` var norādīt programmas ceļu. Skripts palaiž īslaicīgus TiKV un Valkey, pārbaudot divmezgļu atkārtošanu, starpmēneša ietilpību, atteikumu pie trūkstošiem pārskatiem un tikai lasāmos vaicājumus; pēc iziešanas notīra. Norādot `ANYDB_TEST_PD`, tiek izmantots ārējais testa klasteris, un tajā saglabāti testa dati.

## Pārbaudīt Valkey fona atgūšanu

Izpildiet `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, pārbaudot, vai pēc restartēšanas var iztīrīt uzkrātos uzdevumus, vai pēc ierobežojuma sasniegšanas katrā kārā var nekavējoties turpināt un vai neaktivitātes laikā var pārtraukt skenēšanu. Neliela apjoma dati tiek dzēsti pa atslēgām, bet liela apjoma dati var tikt apvienoti atgūšanā. Testā pārbaudiet atgūšanai paredzēto rindu: uzdevumu skaitu vai glabāšanas apjomu nevar noteikt pēc tam, cik reižu tika izdzēsts vesels segments.

## Administrēšanas saskarne

- `GET /healthz`: gatavības pārbaude, atgriež `ok`.
- `GET /livez`: dzīvotspējas pārbaude, atgriež `ok`.
- `GET /metrics`: Prometheus teksts, kas ietver savienojumu skaitu, TSO aizturi, TiKV `slow_score`, CDC aizturi, maksājumu reģistra izrakstīšanu, paging/bucket atkāpšanos, slēdzu izšķiršanu, Region atkārtotos mēģinājumus un replikācijas aizturi. Savienojumu un pieprasījumu skaits nāk no darba kodu reāllaika skaitītājiem un mainās tūlīt pēc vaicājuma izpildes.

Katrs administrēšanas saskarnes savienojums tiek apstrādāts atsevišķā uzdevumā; lasot pieprasījuma galvenes, ir laika pārsniegums, vienlaicīgo savienojumu skaitam ir augšējais slieksnis, un lēni klienti nebloķē `/metrics`, `/healthz` vai `/livez`.

## Tīkls un kodols

Uzklausītājs aktivizē `SO_REUSEPORT` un `TCP_DEFER_ACCEPT`, kā arī savienojumiem iestata keep-alive un pēc iespējas izmanto `TCP_USER_TIMEOUT`. Tiek paļauts tikai uz `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl automātisko pielāgošanu; `SO_RCVBUF` netiek ierobežots, lai izvairītos no saņēmēja loga automātiskās pielāgošanas atspējošanas.
