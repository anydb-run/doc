# anydbd

`anydbd` yra anydb paslaugos demonas: jis susieja PostgreSQL klausytojus su `N` darbo branduolių, atskiras Infra branduolys atlieka katalogo CDC, GC ir apskaitos funkcijas, taip pat teikia Prometheus valdymo sąsają.

Jis skirtas scenarijams, kai reikia paleisti kelių nuomininkų PostgreSQL suderinamas paslaugas vienoje mašinoje arba konteineryje. Kiekvienas darbo branduolys susieja savo `SO_REUSEPORT` klausytoją, centrinio planuotojo nėra; kiekviena sesija priklauso tik vienam branduoliui.

Tikro klasterio paleidimas vyksta per `server::run_topology`: `anydb::run_topology` sukuria `N + 1` susiejimo topologiją (Infra branduolys + darbo branduoliai), kiekvienas darbo branduolys susieja savo klausytoją, pirmasis darbo branduolys taip pat priima valdymo sąsają. `--mock` konfigūracija vis dar naudoja vienos gijos `serve`, kad deterministiniai testai galėtų ją valdyti tiesiogiai.

Kai vienu metu įjungiamos kelių variklių funkcijos, tas pats darbo branduolys, be PostgreSQL klausytojo susiejimo, pagal `EngineModuleSpi` deskriptorių taip pat susieja numatytuosius uostus kitiems varikliams (MariaDB `3306`, Oracle `1521`, Valkey `6379`), o visi protokolai naudoja tą patį `hio` įvykių ciklą. Ne PostgreSQL variklių protokolų apdorojimą vėliau prijungia atitinkami paslaugų crate; dabartinė sąranka atsako už klausymąsi, darbo branduolių skaičių ir sklandų išjungimą.

`pg` funkcija vienu metu įjungia Wire paslaugą ir valdymo sąsają; įjungus tik `mariadb`, `oracle` arba `valkey`, `serve` susieja tik atitinkamo variklio numatytąjį uostą, o valdymo sąsaja neprieinama. Kiekvieną atskirą funkciją galima kompiliuoti savarankiškai, nepritraukiant nesusijusių protokolų krūvų.

## Pasirinktiniai papildiniai

`ServerApp` pagal nutylėjimą įkelia visus įtaisytus plėtinius, įjungtus dabartinės funkcijos, ir ant jų gali pridėti pasirinktinių plėtinių. Būsenos neturintys papildiniai paleidimo metu automatiškai įdiegiami naudojant `with_auto_plugin`, o `with_plugin` tik registruoja plėtinį ir laukia `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Pasirinktinio plėtinio pavyzdys")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plėtiniams, kurie naudoja branduolio vidinę būseną, pavyzdžiui, `Rc` arba `Cell`, naudojamas `with_plugin_factory` arba `with_auto_plugin_factory`; gamyklos uždarinys perduodamas tarp branduolių, o patys plėtinių egzemplioriai neprivalo būti `Send`, todėl kiekvienas darbo branduolys juos atkuria iš naujo:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Pilną pavyzdį žr. `examples/custom_plugin.rs`.

Nereikalingus įtaisytus plėtinius galima pašalinti `Cargo.toml`, kartu išlaikant reikiamas variklio funkcijas:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Į kompiliaciją įtraukiami tik tie iš `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, kurie yra įjungti; neįjungti plėtiniai ir jų priklausomybės į binarinį failą neįtraukiami.

## Kompiliavimas ir paleidimas

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` naudoja procese vykdomą deterministinį klasterį, tinka kūrimui ir integraciniams testams. Nenaudojant šio parametro, skaitomas `--pd-endpoint-li`, per PD išsprendžiamas keyspace, aptinkamas store ir sukuriamas tikras TiKV klientas.

Procesui sustabdyti naudojamas `SIGTERM` arba `SIGINT`: paslauga nustoja priimti naujus ryšius, neaktyvūs ryšiai po `FATAL 57P01` uždaromi; vis dar aktyvios sesijos laukia ne ilgiau nei `--shutdown-grace-ms`, o pasibaigus terminui atšaukiamos naudojant nutraukimo žetoną ir išlaisvinamos.

`/metrics` rodiklis `anydb_conn{state="active"|"idle"}` imamas iš kiekvieno `ServerStat` ir atspindi dabartines sesijas bei sustabdytus ryšius, o ne vykdomų teiginių skaičių.

## Komandinė eilutė

- `--config <PATH>`: nuskaito `.nt` konfigūracijos failą.
- `--keyspace <NAME>`: API v2 keyspace pavadinimas, pagal nutylėjimą `anydb`.
- `--keyspace-id <24-BIT>`: aiškus keyspace identifikatorius.
- `--auto-create-keyspace <true|false>`: jei keyspace nėra, jis sukuriamas per PD API v2, pagal nutylėjimą įjungta; aiškus `false` pakeičia numatytąją reikšmę.
- `--worker-core-cnt <N>`: SQL darbo branduolių skaičius; taip pat yra 1 Infra branduolys.
- `--pin-cpu-li <0,2,4>`: aiškus CPU susiejimo sąrašas.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` kūrimo šablonas, pagal nutylėjimą `0` reiškia neribotą.
- `--tls-mode <disabled|allow|require>`: perdavimo saugumo režimas; aiškus `disabled` nebus sertifikatų poros perrašytas į `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serverio sertifikatas ir privatusis raktas.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: nešifruoto ir atskiro TLS klausymosi adresai; abu veikia vienu metu.
- `--admin-listen <ADDR>`: valdymo sąsajos adresas, pagal nutylėjimą `127.0.0.1:9187`.
- `--pg-port <PORT>`: uostas vietinio socket failo pavadinime.
- `--uds-dir <DIR>`: vietinių socket katalogas; nustačius papildomai klausomasi `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: išjungimo laukimo laikotarpis, pagal nutylėjimą `30000`.
- `--grpc-compression <none|gzip>` ir `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC suspaudimas.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID talpykla.
- `--pd-endpoint-li <A,B>`: kableliais atskirti PD adresai.
- `--mock`: naudoja procese vykdomą deterministinį klasterį.

Prioritetas fiksuotas: komandų eilutė > `.nt` failas > įdiegtasis numatytasis.

## Konfigūracijos failas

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

Galima naudoti ir `autoid.max_entries`, ir `autoid.max_entry` – abu parametrai lygiaverčiai.

`default_tenant_timeout` įtakoja tik kūrimo etapo šabloną, kai `CREATE TENANT` aiškiai nenurodo ribos; tai nėra veikimo metu taikoma absoliuti viršutinė riba.

## Valdymo sąsaja

- `GET /healthz`: paruoštumo patikra, grąžinama `ok`.
- `GET /livez`: veikimo patikra, grąžinama `ok`.
- `GET /metrics`: Prometheus tekstinis formatas, apimantis jungčių skaičių, TSO delsą, TiKV `slow_score`, CDC delsą, apskaitos duomenų rašymą, paging/bucket atkūrimą, spynų analizę, Region bandymus iš naujo ir kopijavimo delsą. Jungčių ir užklausų skaičiai gaunami iš darbinio branduolio realaus laiko skaitiklių ir pasikeičia iškart atlikus užklausą.

Kiekviena valdymo sąsajos jungtis apdorojama atskirame užduotyje; užklausų galvutės skaitymui taikomas laukimo laikas, o lygalaikių jungčių skaičius yra apribotas. Lėti klientai neužblokuoja `/metrics`, `/healthz` ar `/livez`.

## Tinklas ir branduolys

Klausytojas įjungia `SO_REUSEPORT` ir `TCP_DEFER_ACCEPT`, o jungtims nustato keep-alive bei geriausiai įmanomu `TCP_USER_TIMEOUT`. Pasitelkiamas tik `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl automatinis derinimas, nenaudojant `SO_RCVBUF` apribojimo, kad nebūtų išjungtas automatinis priėmimo lango derinimas.
