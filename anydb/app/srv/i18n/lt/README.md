# anydbd

`anydbd` yra anydb paslaugos demonas: jis susieja PostgreSQL klausytojus su `N` darbo branduolių, atskiras Infra branduolys atlieka katalogo CDC, GC ir apskaitos funkcijas, taip pat teikia Prometheus valdymo sąsają.

Ji skirta scenarijams, kai viename kompiuteryje arba konteineryje reikia paleisti kelių organizacijų PostgreSQL suderinamas paslaugas. Kiekvienas darbinis branduolys prisiriša prie savo `SO_REUSEPORT` klausytojo, centrinio paskirstymo nėra; kiekviena sesija priklauso tik vienam branduoliui.

Paleidžiant tikrąjį klasterį, vykdomas `server::run_topology`: `anydb::run_topology` sukuria `N + 1` prisirišimo topologiją (Infra branduolys + darbiniai branduoliai), kiekvienas darbinis branduolys prisiriša prie savo klausytojo, o pirmasis darbinis branduolys taip pat priima administracinę sąsają.

Kai vienu metu įjungiamos kelių variklių funkcijos, tas pats darbo branduolys, be PostgreSQL klausytojo susiejimo, pagal `EngineModuleSpi` deskriptorių taip pat susieja numatytuosius uostus kitiems varikliams (MariaDB `3306`, Oracle `1521`, Valkey `6379`), o visi protokolai naudoja tą patį `hio` įvykių ciklą. Ne PostgreSQL variklių protokolų apdorojimą vėliau prijungia atitinkami paslaugų crate; dabartinė sąranka atsako už klausymąsi, darbo branduolių skaičių ir sklandų išjungimą.

`pg` funkcija vienu metu įjungia Wire paslaugą ir valdymo sąsają; įjungus tik `mariadb`, `oracle` arba `valkey`, `serve` susieja tik atitinkamo variklio numatytąjį uostą, o valdymo sąsaja neprieinama. Kiekvieną atskirą funkciją galima kompiliuoti savarankiškai, nepritraukiant nesusijusių protokolų krūvų.

## Organizacijų valdymas ir skaičiavimo grupės

Specializuotame diegime galima nustatyti `ANYDB_VALKEY_PLANE=sys`, kad būtų atvertas organizacijų katalogas, arba `usage`, kad būtų atverta šios organizacijos naudojimo duomenų užklausa. Šie du režimai diegiami atskirai, naudojant nepriklausomas raktų erdves ir prisijungimo duomenis. Paleidžiant būtina pateikti `ANYDB_VALKEY_PASSWORD`. Nenurodžius paskirties, paprasti klausytojai šių komandų nepasiekiami. `SELECT` negali pakeisti paskirties. Išsamiau žr. [valdymo sąsają](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Organizacijų neaktyvios būsenos saugomos sistemos raktų erdvėje. Kai PostgreSQL katalogas atskirtas nuo sistemos katalogo, darbiniai mazgai papildomai prenumeruoja organizacijų metaduomenis ir atkuria prenumeratą pagal savo progresą. Valkey naudoja tą patį sistemos pakeitimų srautą. Pateikus neaktyvavimo užklausą, mazgai uždarys senąsias jungtis tik gavę pranešimą. Atskirai diegiamų administracinės paskyros ir naudojimo duomenų skaitymo paskyros teisės turi būti atšauktos atskirai.

Prototipe naudojami nauji organizacijų ir duomenų bazių įrašų formatai. Keičiant versiją naudojama tuščia raktų erdvė, o skaičiavimo grupės ir paskyrų teisės inicijuojamos iš naujo. Paslauga automatiškai nemigruoja senų duomenų.

Nustatant kartu `ANYDB_POLICY_SOCKET` ir `ANYDB_POLICY_PASSWORD`, PostgreSQL ir Valkey darbiniai branduoliai per vietinį soketą skaityti administracinę biblioteką. Pirmiausia reikia naudoti `anydb_admin::AdminExt::set_policy_password`, kad būtų aktyvuota paslaugos tik skaitymo paskyra. Trūkstamas arba tuščias kintamasis sukelia klaidą. Nenurodžius nė vieno, naudojama vietinė numatytoji grupė, o vienos užklausos CPU riba yra 1 sekundė.

Kiekvienas darbinis branduolys laikosi organizacijos ir prisijungusių naudotojų talpyklos galiojimo laiko. Nesusietiems naudotojams taikoma tik skaitymo grupė 1. Platforma skaitmeniniu grupės numeriu konfigūruoja `group` maišą, o organizacijų paskyros yra tik skaitymo. Pirmojo skaitymo metu sujungiamos lygiagrečios užklausos; talpyklos pataikymo atveju administracinės bibliotekos laukti nereikia. Aktyviems naudotojams, talpyklai užsipildžius 2,5 sekundės, paleidžiamas foninis atnaujinimas, o po 5 sekundžių būtina gauti naują vertę. Neaktyvūs naudotojai apklausos nekelia.

Grupės skaitymas apima eilės laukimą iki 2 sekundžių, o laukimo laikas neįskaičiuojamas į verslo CPU. Neturint galiojančios politikos, vykdymas atmetamas, o PostgreSQL atšaukia atidarytas transakcijas. Jau pradėtos užklausos toliau naudoja pradinį biudžetą. Grupės konfigūravimas nekeičia bibliotekos teisių ar ankstesnio naudojimo duomenų.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Pirmiausia paleiskite PD ir TiKV. PD adresą nurodykite per `--pd-endpoint-li` arba konfigūracijos faile. Paslauga per PD išsklaido raktų erdves ir prisijungia prie TiKV; kuriant raktų erdvę pirmą kartą būtina įjungti `--auto-create-keyspace`.

Procesui sustabdyti naudojamas `SIGTERM` arba `SIGINT`: paslauga nustoja priimti naujus ryšius, neaktyvūs ryšiai po `FATAL 57P01` uždaromi; vis dar aktyvios sesijos laukia ne ilgiau nei `--shutdown-grace-ms`, o pasibaigus terminui atšaukiamos naudojant nutraukimo žetoną ir išlaisvinamos.

`/metrics` rodiklis `anydb_conn{state="active"|"idle"}` imamas iš kiekvieno `ServerStat` ir atspindi dabartines sesijas bei sustabdytus ryšius, o ne vykdomų teiginių skaičių.

### Derinimo kompiliacija

Darbo aplinkoje `anydb_srv` kūrimo ir testavimo kompiliacijoje įjungiamas pirmojo lygio optimizavimas, išlaikant derinimo teiginius ir išskleidžiant išimtis. Taip sumažinama visos protokolų kompiliacijos krūvos išskleidimo lentelė ir išvengiama perkopimo virš macOS kompaktiško išskleidimo formato poslinkio ribos.

Serverį galima sukompiliuoti komanda `cargo build -p anydb_srv --all-features --bin anydbd`, o tada `size -m target/debug/anydbd` peržiūrėti `__eh_frame` dydį.

## Komandinė eilutė

- `--config <PATH>`: nuskaito `.nt` konfigūracijos failą.
- `--keyspace <NAME>`: API v2 keyspace pavadinimas, pagal nutylėjimą `anydb`.
- `--keyspace-id <24-BIT>`: aiškus keyspace identifikatorius.
- `--auto-create-keyspace <true|false>`: jei keyspace nėra, jis sukuriamas per PD API v2, pagal nutylėjimą įjungta; aiškus `false` pakeičia numatytąją reikšmę.
- `--worker-core-cnt <N>`: SQL darbo branduolių skaičius; taip pat yra 1 Infra branduolys.
- `--pin-cpu-li <0,2,4>`: aiškus CPU susiejimo sąrašas.
- `--default-org-timeout <MS>`: `CREATE ORG` kūrimo etapo šablonas; numatytoji vertė `0` reiškia neribotą laiką.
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

Prioritetas fiksuotas: komandų eilutė > `.nt` failas > įdiegtasis numatytasis.

## Konfigūracijos failas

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

Galima naudoti ir `autoid.max_entries`, ir `autoid.max_entry` – abu parametrai lygiaverčiai.

`default_org_timeout` veikia tik `CREATE ORG` kūrimo etapo šabloną, kai riba nenurodoma aiškiai; tai nėra vykdomojo laiko absoliuti viršutinė riba.

## Masinis naudojimo duomenų įrašymas

`usage.flush_interval_ms` nustato foninio naudojimo duomenų įrašymo į TiKV intervalą; numatytoji vertė – 60 sekundžių. Užklausos pagal skaičiavimo grupę realiuoju laiku tikrina CPU ribą. Šios dvi konfigūracijos yra nepriklausomos.

Verslo bibliotekoje gijų CPU nanosekundės apibendrinamos pagal stabilų naudotojo numerį, o neatpažinti naudotojai pateikiami atskirame stulpelyje. Saugykla apskaičiuojama pagal kiekvieno proceso vietinį grynąjį pokytį; kas minutę tikrinama, ar padidėjimas ar sumažėjimas pasiekė 128 MB, o likutys pateikiami UTC valandos pradžioje. Organizacijų katalogo ir naudojimo duomenų užklausų specialiosios bibliotekos prie apskaitos eilės nebus prijungtos. Administracinės sąsajos pagal vaidmenis rodomos diagnostinės statistikos duomenys nebeįrašomi į apskaitos biblioteką.

Tas pats rinkiklas sujungia įvairių organizacijų prieaugius ir pradeda skaičiuoti laiką gavęs pirmąjį įrašą. Nuolatinės užklausos neatidėlioja pateikimo. Neveikimo metu naudojimo duomenys į duomenų bazę neįrašomi; kiekvieno variklio kiekvienas mazgas atnaujina ir pateikia progresą tik valandos pradžioje. Jei įrašytinų įrašų skaičius pasiekia pusę talpos, vykstant aiškiam atnaujinimui arba normaliai paslaugos nutraukimui, pateikimas bandomas anksčiau. Vienas atnaujinimas suskaidomas pagal tikslines raktų erdves; nepavykus, bandymas kartojamas naudojant tą patį partijos numerį.

Vieno įvykių ciklo PostgreSQL paslauga kas 10 sekundžių širdies plakimo metu surenka prieaugį ir patikrina, ar pasibaigė terminas. Pagal numatytąją konfigūraciją ką tik praleistas prieaugis gali būti įrašomas tik maždaug po 70 sekundžių. Kelių branduolių paslauga, gavusi prieaugį, pažadina rinkiklą.

Nutraukiant kelių branduolių PostgreSQL paslaugą, laukiama, kol darbiniai branduoliai užbaigs veiksmus ir priims likusį prieaugį. Valkey, prieš pradėdamas verslo klausymąsi, laukia, kol įrašymo pusė užsiregistruos; normaliai nutraukiant laukiama ne ilgiau kaip 1 sekundę, kol eilė bus ištuštinta. Pasibaigus laikui, vis tiek bandoma pateikti gautus duomenis ir išlaikyti pranešimo trūkumo būseną. Netikėtai nutraukus procesą gali būti prarastas nepateiktas prieaugis. Trumpesnis intervalas sumažina rizikos langą normalaus veikimo metu, tačiau padidina įrašymų skaičių.

## Kiekvienos duomenų bazės naudojimo duomenų skelbimas

Patikimas foninis komponentas iškviečia `server::ledger::publish_database`, perduodamas verslo raktų erdvės naudojimo saugyklą, apskaitos bibliotekos jungtį, katalogo patikrintą duomenų bazės atidarymo patvirtinimą ir `end_hour`. Kiekvieną duomenų bazę apdoroja viena skelbimo užduotis laikine tvarka. Paprastos užklausos su apskaitos biblioteka nesijungia.

- `end_hour` – tai ribinė valanda, neįtraukiama į statistiką. Duomenys kaupiami pagal UTC kalendorinį mėnesį, o kitą mėnesį pirmą dieną 0 val. uždaramas ankstesnio mėnesio sąskaita.
- Mazgų progresas automatiškai nuskaitomas iš verslo variklio TiKV momentinių nuotraukų. Tikrinimui dalyvauja užsiregistravę, aktyvūs ir pranešimo neturintys mazgai. Jei užklausos galiojimo laikas viršija lėčiausio mazgo patvirtinimo laiką, skelbimas atmetamas. Problemas tirkite naudodami `TiKvUsageStore::source_progress`. Foninis automatinis planavimas ir pranešimo trūkumo taisymas dar turi būti prijungti.
- Net neveikiantys naudotojai išlaiko nulinę vertę. Nepriskirti naudojimo duomenys pateikiami atskirame stulpelyje su naudotojo numeriu 0. Visos duomenų bazės apibendrinti ir išsamūs duomenys gaunami iš vieno skaitymo, todėl jų negalima apskaityti dvigubai. Skelbimui nepavykus, pirmiausia kartojama ta pati partija.

Sandėlio šakniniame kataloge vykdykite `./app/admin/test.sh --ledger`. Reikalingas Docker testinis atvaizdas, `valkey-server` ir `valkey-cli`. Programos kelią galima nurodyti per `VALKEY_SERVER`. Skriptas paleidžia laikiną TiKV ir Valkey, patikrina dviejų mazgų pakartotinį apdorojimą, pajėgumą, kertantį mėnesio ribą, atsisakymą dėl pranešimo trūkumo ir tik skaitymo užklausas, o paleidus viską išvalo. Nurodžius `ANYDB_TEST_PD`, bus panaudotas išorinis testinis klasteris, o jame esantys testiniai duomenys išsaugomi.

## Patikrinti Valkey foninį atstatymą

Vykdykite `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, patikrinkite, ar po pakartotinio paleidimo galima išvalyti susikaupusias užduotis, ar kiekvieną kartą pasiekus ribą galima iškart tęsti ir ar tuščiąja eise galima sustabdyti skenavimą. Nedidelio duomenų kieko raktai šalinami po vieną, o didelio kiekio duomenis galima surinkti sujungiant. Testas patikrina eilę, skirtą atstatymui, todėl negalima apskaičiuoti apdorotų užduočių skaičiaus ar naudojamos saugyklos apimties pagal tai, kiek kartų buvo pašalintas visas duomenų segmentas.

## Valdymo sąsaja

- `GET /healthz`: paruoštumo patikra, grąžinama `ok`.
- `GET /livez`: veikimo patikra, grąžinama `ok`.
- `GET /metrics`: Prometheus tekstinis formatas, apimantis jungčių skaičių, TSO delsą, TiKV `slow_score`, CDC delsą, apskaitos duomenų rašymą, paging/bucket atkūrimą, spynų analizę, Region bandymus iš naujo ir kopijavimo delsą. Jungčių ir užklausų skaičiai gaunami iš darbinio branduolio realaus laiko skaitiklių ir pasikeičia iškart atlikus užklausą.

Kiekviena valdymo sąsajos jungtis apdorojama atskirame užduotyje; užklausų galvutės skaitymui taikomas laukimo laikas, o lygalaikių jungčių skaičius yra apribotas. Lėti klientai neužblokuoja `/metrics`, `/healthz` ar `/livez`.

## Tinklas ir branduolys

Klausytojas įjungia `SO_REUSEPORT` ir `TCP_DEFER_ACCEPT`, o jungtims nustato keep-alive bei geriausiai įmanomu `TCP_USER_TIMEOUT`. Pasitelkiamas tik `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl automatinis derinimas, nenaudojant `SO_RCVBUF` apribojimo, kad nebūtų išjungtas automatinis priėmimo lango derinimas.
