# anydbd

`anydbd` este demonul de serviciu al anydb: leagă ascultătorul PostgreSQL pe `N` nuclee de lucru, în timp ce un nucleu Infra dedicat gestionează catalog CDC, GC și facturare, oferind simultan și un endpoint de administrare Prometheus.

Acesta se adresează scenariilor în care este necesar rularea unui serviciu compatibil PostgreSQL pentru mai multe organizații pe o singură mașină sau într-un container. Fiecare nucleu de lucru este legat de propriul ascultător `SO_REUSEPORT`, fără un planificator central; fiecare sesiune aparține unui singur nucleu.

Pornirea unui cluster real urmează `server::run_topology`: `anydb::run_topology` stabilește o topologie de legare `N + 1` (nucleu Infra + nuclee de lucru), fiecare nucleu de lucru fiind legat de propriul ascultător, iar primul nucleu de lucru preia simultan și interfața de administrare.

Când se activează simultan mai multe caracteristici de motor, același nucleu de lucru, pe lângă legarea ascultătorului PostgreSQL, va lega și porturile implicite pentru celelalte motoare, conform descriptorului `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); toate protocoalele partajează aceeași buclă de evenimente `hio`. Gestionarea protocoalelor motoarelor non-PostgreSQL va fi implementată ulterior de crate-urile de serviciu corespunzătoare; asamblarea curentă se ocupă de ascultare, de numărul de nuclee de lucru și de oprirea elegantă.

Caracteristica `pg` activează simultan serviciul Wire și endpointul de administrare; când se activează doar `mariadb`, `oracle` sau `valkey`, `serve` leagă doar portul implicit al motorului respectiv, iar endpointul de administrare nu este disponibil. Fiecare caracteristică poate fi compilată independent, fără a atrage stive de protocoale neesențiale.

## Administrarea organizațiilor și grupurile de calcul

Într-o implementare dedicată, se poate seta `ANYDB_VALKEY_PLANE=sys` pentru a deschide directorul organizațional sau `usage` pentru a permite interogarea consumului propriei organizații. Cele două sunt implementate separat, folosind spații de chei și acreditări independente. La pornire, trebuie furnizat `ANYDB_VALKEY_PASSWORD`. Dacă nu este setat un scop, ascultătoarele obișnuite nu oferă aceste comenzi. `SELECT` nu poate schimba scopul. Consultați [interfața de administrare](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) pentru detalii.

Starea de dezactivare a organizației este stocată în spațiul de chei al sistemului. Când directoarele PostgreSQL și cele ale sistemului sunt separate, nodurile de lucru se abonează suplimentar la metadatele organizaționale și își reiau abonamentele în ritmul propriu. Valkey reutilizează fluxul de modificări ale sistemului. După trimiterea dezactivării, fiecare nod închide conexiunile vechi doar după ce primește notificarea. Conturile de administrare și cele de citire a consumului implementate separat trebuie revocate individual.

Prototipul folosește un nou format pentru înregistrările de organizații și baze de date. La comutarea versiunilor, se utilizează un spațiu de chei gol pentru a reinițializa grupurile de calcul și permisiunile conturilor. Serviciul nu migrează automat datele vechi.

Setează simultan `ANYDB_POLICY_SOCKET` și `ANYDB_POLICY_PASSWORD` pentru a permite nucleelor de lucru PostgreSQL și Valkey să citească baza de date de administrare prin socket-uri locale. Mai întâi, activează contul de citire-only al serviciului cu `anydb_admin::AdminExt::set_policy_password`. Lipsa sau golirea oricăreia dintre variabile va genera o eroare. Dacă ambele nu sunt setate, se utilizează grupul implicit local, iar limita de timp CPU pentru o singură cerere este de 1 secundă.

Fiecare nucleu de lucru stochează în cache durata de expirare pe organizație și pe utilizatorii legați. Grupul de citire-only pentru utilizatorii nelegați este 1. Platforma configurează hash-ul `group` cu numere de grup; conturile organizaționale sunt de citire-only. Prima citire combină cererile concurente; la o lovitură de cache, nu este necesar să se aștepte baza de date de administrare. Utilizatorii activi declanșează o reîmprospătare în fundal după 2,5 secunde de la expirarea cache-ului, iar după 5 secunde trebuie să obțină o valoare nouă. Utilizatorii inactivi nu declanșează interogări periodice.

Citirea grupului include o așteptare în coadă de maximum 2 secunde, timp care nu este inclus în consumul CPU de business. Dacă nu există o politică validă, execuția este respinsă, iar PostgreSQL anulează tranzacțiile deschise. Cererile deja începute continuă cu bugetul inițial. Configurarea grupului nu modifică permisiunile bazei de date sau consumul istoric.

## Pluginuri personalizate

`ServerApp` încarcă implicit toate extensiile interne activate de caracteristicile curente și poate adăuga deasupra lor extensii personalizate. Pluginurile fără stare sunt instalate automat la pornire prin `with_auto_plugin`, în timp ce `with_plugin` doar înregistrează extensia și așteaptă `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exemplu de extensie personalizată")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Pluginurile care dețin stare internă nucleului, cum ar fi `Rc` sau `Cell`, folosesc `with_plugin_factory` sau `with_auto_plugin_factory`; închiderea fabricii este transmisă între nuclee, iar instanța pluginului în sine nu trebuie să implementeze `Send`, fiind recreată de fiecare nucleu de lucru:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Un exemplu complet se găsește în `examples/custom_plugin.rs`.

Extensiile interne care nu sunt necesare pot fi eliminate în `Cargo.toml`, păstrând în același timp caracteristicile de motor dorite:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Se vor compila doar acele extensii din `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` și `hstore` care sunt activate; extensiile neactivate și dependențele lor nu vor fi incluse în binar.

## Construire și rulare

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Pornește mai întâi PD și TiKV. Specifică adresa PD prin `--pd-endpoint-li` sau în fișierul de configurare. Serviciul analizează spațiul de chei prin PD și se conectează la TiKV; la prima creare a spațiului de chei, trebuie activat `--auto-create-keyspace`.

Pentru a opri procesul, se folosește `SIGTERM` sau `SIGINT`: serviciul încetează să mai accepte conexiuni noi, iar conexiunile inactive sunt închise după ce primesc `FATAL 57P01`; sesiunile încă active așteaptă cel mult `--shutdown-grace-ms`, după care sunt anulate prin token-uri de întrerupere și resursele sunt eliberate.

`anydb_conn{state="active"|"idle"}` de la `/metrics` provine din fiecare `ServerStat` și reflectă numărul curent de sesiuni și conexiuni inactive, nu numărul de instrucțiuni executate.

### Compilare pentru depanare

În directorul de lucru, compilările de dezvoltare și testare ale `anydb_srv` activează optimizarea de nivel 1, păstrând aserțiunile de depanare și desfășurarea excepțiilor. Acest lucru reduce tabelul de desfășurare a stivei pentru compilarea completă a protocolului, evitând depășirea intervalului de decalaje al formatului compact de desfășurare al macOS.

Se poate compila serverul cu `cargo build -p anydb_srv --all-features --bin anydbd`, apoi se rulează `size -m target/debug/anydbd` pentru a verifica dimensiunea `__eh_frame`.

## Linia de comandă

- `--config <PATH>`: citește fișierul de configurare `.nt`.
- `--keyspace <NAME>`: numele keyspace-ului pentru API v2, implicit `anydb`.
- `--keyspace-id <24-BIT>`: identificator explicit al keyspace-ului.
- `--auto-create-keyspace <true|false>`: creează keyspace-ul prin API v2 al PD dacă acesta lipsește, implicit activat; `false` explicit suprascrie valoarea implicită.
- `--worker-core-cnt <N>`: numărul de nuclee de lucru SQL; există, de asemenea, 1 nucleu Infra.
- `--pin-cpu-li <0,2,4>`: listă explicită de CPU-uri pentru legare.
- `--default-org-timeout <MS>`: șablon pentru perioada de creare a `CREATE ORG`; valoarea implicită `0` înseamnă fără limită.
- `--tls-mode <disabled|allow|require>`: modul de securitate a transmisiei; `disabled` explicit nu va fi rescris în `allow` de perechea de certificate.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificat și cheie privată pentru server.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adrese de ascultare pentru conexiuni necriptate și, respectiv, TLS; ambele pot fi active simultan.
- `--admin-listen <ADDR>`: adresa endpointului de administrare, implicit `127.0.0.1:9187`.
- `--pg-port <PORT>`: portul din numele fișierului socket local.
- `--uds-dir <DIR>`: directorul pentru socket-urile locale; dacă este setat, se ascultă suplimentar `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: perioada de grație la oprire, implicit `30000`.
- `--grpc-compression <none|gzip>` și `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: compresia gRPC pentru TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: cache AutoID.
- `--pd-endpoint-li <A,B>`: adrese PD separate prin virgulă.

Prioritatea este fixă: linia de comandă > fișierul `.nt` > valorile implicite încorporate.

## Fișier de configurare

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

`autoid.max_entries` și `autoid.max_entry` sunt ambele disponibile și echivalente.

`default_org_timeout` afectează doar șablonul perioadei de creare atunci când `CREATE ORG` nu specifică explicit o limită; nu este o limită strictă la rulare.

## Scriere în lot a consumului

`usage.flush_interval_ms` controlează intervalul la care procesul în fundal scrie consumul în TiKV, implicit 60 de secunde. Interogările verifică în timp real limitele de timp CPU pe grup de calcul. Cele două configurații sunt independente.

Baza de date de business agregă nanosecundele CPU ale firelor de execuție pe număr stabil de utilizator; utilizatorii nerecunoscuți sunt grupați într-o coloană separată. Stocarea este calculată pe baza modificării nete locale a fiecărui proces; se verifică o dată pe minut dacă creșterea sau scăderea atinge 128 MB, iar restul este trimis la începutul următoarei ore UTC. Directorul organizațional și baza de date dedicată interogărilor de consum nu sunt conectate la coada de facturare. Statisticile de diagnostic afișate de interfața de administrare în funcție de rol nu se mai scriu în baza de date de facturare.

Același colector combină creșterile din diferite organizații și începe cronometrarea după primirea primei intrări. Interogările continue nu amână trimiterea. În perioadele de inactivitate, consumul bazei de date nu este scris; fiecare nod al fiecărui motor actualizează și trimite progresul doar la începutul fiecărei ore. Când numărul de intrări de scris atinge jumătate din capacitate, la o reîmprospătare explicită sau la oprirea normală, se încearcă trimiterea anticipată. O reîmprospătare este împărțită în blocuri pe spațiul de chei țintă; în caz de eșec, se reîncearcă folosind același număr de lot.

Serviciul PostgreSQL cu o singură buclă de evenimente colectează creșterile o dată la 10 secunde, odată cu mesajul de tip „heartbeat", și verifică dacă a expirat termenul. În configurația implicită, o creștere care tocmai a ratat un „heartbeat" poate trebui să aștepte aproximativ 70 de secunde înainte de a începe scrierea. Serviciul multi-nucleu trezește colectorul la primirea unei creșteri.

La oprirea unui serviciu PostgreSQL multi-nucleu, se așteaptă finalizarea nucleelor de lucru și primirea creșterilor rămase. Valkey așteaptă ca partea de scriere să se înregistreze înainte de ascultătorul de business; la oprirea normală, așteaptă maximum 1 secundă pentru a goli coada. În caz de depășire a termenului, se încearcă totuși trimiterea datelor primite și se păstrează starea de lipsă a raportului. Ieșirea anormală a procesului poate duce la pierderea creșterilor netrimise. Reducerea intervalului poate micșora fereastra de risc în timpul funcționării normale, dar crește și numărul de scrieri.

## Publicarea consumului per bază de date

Un proces de fundal de încredere apelează `server::ledger::publish_database`, transmițând stocarea consumului din spațiul de chei de business, conexiunea la baza de date de facturare, dovada de deschidere a bazei de date verificată prin director și `end_hour`. Fiecare bază de date este procesată secvențial de o singură sarcină de publicare, în ordine cronologică. Interogările obișnuite nu se conectează la baza de date de facturare.

- `end_hour` este ora limită care nu este inclusă în statistică. Acumularea se face pe lună calendaristică UTC; data de 1 a lunii următoare, la ora 00:00, este folosită pentru închiderea conturilor lunii precedente.
- Progresul nodurilor este citit automat dintr-o instantanee TiKV a motorului de business. Nodurile în curs de înregistrare, active și cele fără raport participă toate la verificare. Publicarea este respinsă dacă ora limită a cererii depășește ora de confirmare a celui mai lent nod. Utilizează `TiKvUsageStore::source_progress` pentru depanare. Planificarea automată în fundal și remedierea lipselor de raport urmează încă să fie integrate.
- Utilizatorul implicit păstrează o valoare zero chiar și în inactivitate. Consumul neatribuit este grupat separat, cu numărul de utilizator zero. Agregarea și detaliile pentru întreaga bază de date provin din aceeași citire și nu pot fi facturate dublu. În caz de eșec al publicării, se reîncearcă mai întâi același lot.

În directorul rădăcină al depozitului, rulați `./app/admin/test.sh --ledger`. Sunt necesare imaginea de test Docker, `valkey-server` și `valkey-cli`. Puteți specifica calea către program folosind `VALKEY_SERVER`. Scriptul pornește TiKV și Valkey temporar pentru a verifica retransmiterea pe două noduri, capacitatea peste limita lunară, respingerea rapoartelor lipsă și interogările în modul de citire unică; la ieșire, curăță resursele. Specificarea `ANYDB_TEST_PD` va reutiliza un cluster de test extern și va păstra datele de test din acesta.

## Verificarea recuperării în fundal a Valkey

Rulați `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` și verificați dacă sarcinile acumulate pot fi eliminate după repornire, dacă procesarea poate continua imediat după atingerea limitei în fiecare rundă și dacă scanarea se poate opri în perioadele de inactivitate. Ștergerea datelor se face cheie cu cheie pentru seturi mici; pentru seturi mari, datele pot fi recuperate în masă. Testul trebuie să verifice coada de recuperat: numărul de operații care nu pot fi șterse dintr-un interval întreg nu poate fi folosit pentru a deduce numărul de sarcini procesate sau spațiul de stocare utilizat.

## Interfața de administrare

- `GET /healthz`: verificare de pregătire, returnează `ok`.
- `GET /livez`: verificare de funcționare, returnează `ok`.
- `GET /metrics`: text Prometheus, incluzând numărul de conexiuni, latența TSO, `slow_score` din TiKV, latența CDC, scrierile de facturare, rollback-ul paging/bucket, rezolvarea blocărilor, reîncercările de Region și latența de replicare. Numărul de conexiuni și contorul de cereri provin din contoarele în timp real ale nucleelor de lucru și se modifică imediat după interogare.

Fiecare conexiune la interfața de administrare este procesată într-o sarcină independentă; citirea antetelor de cerere are un timeout, iar concurența este limitată. Clienții lenți nu vor bloca `/metrics`, `/healthz` sau `/livez`.

## Rețea și nucleu

Listenerul activează `SO_REUSEPORT` și `TCP_DEFER_ACCEPT` și configurează keep-alive pentru conexiuni, precum și `TCP_USER_TIMEOUT` în modul „best-effort". Se bazează exclusiv pe ajustarea automată a sysctl-urilor `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, fără a forța `SO_RCVBUF`, pentru a nu dezactiva ajustarea automată a ferestrei de recepție.
