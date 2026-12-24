# anydbd

`anydbd` je servisný démon služby anydb: na `N` pracovných jadrách viaže PostgreSQL listenery, samostatné infraštruktúrne jadro zabezpečuje catalog CDC, GC a fakturáciu a zároveň poskytuje spravovací endpoint Prometheus.

Je určený pre scenáre, v ktorých je potrebné na jednom stroji alebo v kontajneri spúšťať služby kompatibilné s PostgreSQL pre viacero organizácií. Každé pracovné jadro viaže vlastný listener `SO_REUSEPORT`; centrálna dispečink neexistuje a každá relácia patrí iba k jednému jadru.

Spustenie skutočného klastra prebieha cez `server::run_topology`: `anydb::run_topology` vytvorí väzbovú topológiu s `N + 1` (jadro Infra + pracovné jadrá), každé pracovné jadro viaže vlastný listener a prvé pracovné jadro zároveň hostí administračné rozhranie.

Pri súčasnom zapnutí viacerých funkcií enginu si rovnaké pracovné jadro okrem väzby PostgreSQL listenery podľa deskriptora `EngineModuleSpi` viaže aj predvolené porty pre ostatné enginy (MariaDB `3306`, Oracle `1521`, Valkey `6379`); všetky protokoly zdieľajú rovnaký eventový cyklus `hio`. Spracovanie protokolov nepostgreSQL-enginov neskôr zabezpečia príslušné servisné crate; aktuálna zostava zodpovedá za listenovanie, počet pracovných jadier a elegantné vypnutie.

Funkcia `pg` súčasne zapína Wire službu aj spravovací endpoint; pri zapnutí iba `mariadb`, `oracle` alebo `valkey` `serve` viaže iba predvolený port príslušného enginu a spravovací endpoint nie je k dispozícii. Každá samostatná funkcia sa dá kompilovať nezávisle, bez importu nepatriacich protokolových stekov.

## Správa organizácií a výpočtové skupiny

V špecializovanom nasadení možno nastavením `ANYDB_VALKEY_PLANE=sys` sprístupniť adresár organizácií alebo nastavením `usage` sprístupniť dopyty o spotrebe danej organizácie. Obe sa nasadzujú samostatne a používajú nezávislé priestory kľúčov a poverenia. Pri spustení je povinné zadať `ANYDB_VALKEY_PASSWORD`. Ak nie je určený účel, bežné listenery tieto príkazy neposkytujú. `SELECT` nedokáže prepínať účel. Podrobnosti pozri v [administračnom rozhraní](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Stav deaktivácie organizácie sa ukladá do systémového priestoru kľúčov. Ak je adresár PostgreSQL oddelený od systémového adresára, pracovné uzly navyše odoberajú metadáta organizácií a obnovujú odber podľa vlastného postupu. Valkey opätovne využíva tok systémových zmien. Po odoslaní deaktivácie jednotlivé uzly zatvoria staré spojenia až po prijatí oznámenia. Samostatne nasadené administratívne účty a účty na čítanie spotreby je potrebné odvolať samostatne.

Prototyp používa nové formáty záznamov organizácií a databáz. Pri prechode na novú verziu sa používa prázdny priestor kľúčov a výpočtové skupiny aj oprávnenia účtov sa inicializujú nanovo. Služba staré údaje automaticky nemigruje.

Ak sa súčasne nastaví `ANYDB_POLICY_SOCKET` aj `ANYDB_POLICY_PASSWORD`, pracovné jadrá PostgreSQL a Valkey môžu cez lokálne sockety čítať administratívnu databázu. Najprv pomocou `anydb_admin::AdminExt::set_policy_password` aktivujte service účet s právom iba na čítanie. Ak chýba niektorá premenná alebo je prázdna, nastane chyba. Ak nie sú nastavené ani jedna, použije sa lokálna predvolená skupina a limit CPU na jednu požiadavku je 1 sekunda.

Každé pracovné jadro si ukladá do vyrovnávacej pamäte limit podľa organizácie a priradených používateľov. Nepripradení používatelia dostanú len čítaciu skupinu 1. Platforma konfiguruje hash `group` číselnými identifikátormi skupín; účty organizácií majú práva iba na čítanie. Pri prvom načítaní sa slučia súbežné požiadavky a pri zásahu do vyrovnávacej pamäte nie je potrebné čakať na administratívnu databázu. Aktívni používatelia po 2,5 s vo vyrovnávacej pamäti spustia fónové obnovenie a po 5 s musia získať novú hodnotu. Nečinní používatelia opätovné dopyty nespúšťajú.

Čítanie zo skupiny zahŕňa čakanie v rade najviac 2 s; toto čakanie sa nezapočítava do CPU využitého službou. Ak neexistuje platná politika, vykonanie sa odmietne a PostgreSQL vráti otvorené transakcie. Už spustené požiadavky pokračujú s pôvodným rozpočtom. Konfigurácia skupiny nemení oprávnenia databázy ani historickú spotrebu.

## Vlastné zásuvné moduly

`ServerApp` predvolne načíta všetky vstavané rozšírenia zapnuté v aktuálnej funkcii a umožňuje na ne naviazať vlastné rozšírenia. Bezstavové zásuvné moduly sa pri spustení automaticky nainštalujú pomocou `with_auto_plugin`, zatiaľ čo `with_plugin` iba zaregistruje rozšírenie a čaká na `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Ukážka vlastného rozšírenia")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Zásuvné moduly, ktoré uchovávajú stav vnútri jadra pomocou `Rc`, `Cell` a podobne, sa používajú s `with_plugin_factory` alebo `with_auto_plugin_factory`. Továrenská uzávera sa prenáša medzi jadrami a samotná inštancia zásuvného modulu nemusí implementovať `Send`; každé pracovné jadro ju vytvorí nanovo:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Úplný príklad nájdete v `examples/custom_plugin.rs`.

Nepotrebné vstavané rozšírenia možno odstrániť v `Cargo.toml` a zároveň ponechať požadované funkcie enginu:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Do binárneho súboru sa kompilujú iba tie rozšírenia zo zoznamu `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, ktoré sú zapnuté; nezapnuté rozšírenia ani ich závislosti sa nezahrnú.

## Tvorba a spustenie

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Najprv spustite PD a TiKV. adresu PD určte pomocou `--pd-endpoint-li` alebo konfiguračného súboru. Služba cez PD rozoberie priestor kľúčov a pripojí sa k TiKV; pri prvom vytvorení priestoru kľúčov je nutné aktivovať `--auto-create-keyspace`.

Proces sa zastaví pomocou `SIGTERM` alebo `SIGINT`: služba prestane prijímať nové pripojenia, nečinné pripojenia sa po prijatí chyby `FATAL 57P01` zatvoria; stále aktívne relácie čakajú najviac `--shutdown-grace-ms`, po uplynutí časového limitu sa pomocou ukončovacieho tokenu vrátia a uvoľnia.

Metrika `anydb_conn{state="active"|"idle"}` v `/metrics` sa získava z jednotlivých `ServerStat` a odráža aktuálny počet relácií a pozastavených pripojení, nie počet vykonaných vyjadrení.

### Laditeľná kompilácia

Vo vývojovom pracovnom priestore používa vývojová aj testovacia kompilácia `anydb_srv` optimalizáciu prvého stupňa a zachováva laditeľné asercie aj rozbaľovanie výnimiek. Tým sa zmenší tabuľka rozbaľovania zásobníka pri kompilácii celého protokolu a nedôjde k prekročeniu rozsahu posunov v kompaktnom formáte rozbaľovania systému macOS.

Serverovú časť možno skompilovať príkazom `cargo build -p anydb_srv --all-features --bin anydbd` a následne príkazom `size -m target/debug/anydbd` zobraziť veľkosť `__eh_frame`.

## Príkazový riadok

- `--config <PATH>`: načíta konfiguračný súbor `.nt`.
- `--keyspace <NAME>`: názov keyspace pre API v2, predvolene `anydb`.
- `--keyspace-id <24-BIT>`: explicitný identifikátor keyspace.
- `--auto-create-keyspace <true|false>`: pri chýbajúcom keyspace sa vytvorí cez PD API v2; predvolene je zapnuté, explicitná hodnota `false` predvolenú hodnotu prepíše.
- `--worker-core-cnt <N>`: počet pracovných jadier pre SQL; navyše je k dispozícii 1 infraštruktúrne jadro.
- `--pin-cpu-li <0,2,4>`: explicitný zoznam väzieb na CPU.
- `--default-org-timeout <MS>`: šablóna obdobia vytvárania pre `CREATE ORG`; predvolená hodnota `0` znamená neobmedzené obdobie.
- `--tls-mode <disabled|allow|require>`: režim zabezpečenia prenosu; explicitná hodnota `disabled` nebude certifikátovým párom zmenená na `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serverový certifikát a súkromný kľúč.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresy listenovania pre nešifrovanú a samostatnú TLS komunikáciu; oboje platia súčasne.
- `--admin-listen <ADDR>`: adresa spravovacieho endpointu, predvolene `127.0.0.1:9187`.
- `--pg-port <PORT>`: port v názve lokálneho súboru socketu.
- `--uds-dir <DIR>`: adresár lokálnych socketov; po nastavení sa navyše začne počúvať `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: časový limit na elegantné vypnutie, predvolene `30000`.
- `--grpc-compression <none|gzip>` a `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: kompresia TiKV gRPC.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: vyrovnávacia pamäť AutoID.
- `--pd-endpoint-li <A,B>`: čiarkou oddelené adresy PD.

Priorita je pevne stanovená takto: príkazový riadok > súbor `.nt` > predvolené nastavenie.

## Konfiguračný súbor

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

`autoid.max_entries` aj `autoid.max_entry` sú použiteľné a oba majú rovnaký význam.

`default_org_timeout` ovplyvňuje iba šablónu obdobia vytvárania, keď `CREATE ORG` výslovne neuvádza limit; nejde o pevný limit počas prevádzky.

## Hromadný zápis spotreby

`usage.flush_interval_ms` určuje interval, v ktorom fónový proces zapisuje spotrebu do TiKV; predvolene 60 s. Dopyty v reálnom čase kontrolujú limit CPU podľa výpočtovej skupiny. Tieto dve konfigurácie sú nezávislé.

Služobná databáza súhrnne zaznamenáva nanosekundy CPU vlákien podľa stabilných identifikátorov používateľov; používateľov, ktorých nemožno identifikovať, zaradí do samostatného riadku. Úložisko vypočíta hodnoty podľa lokálnej čistej zmeny v jednotlivých procesoch; raz za minútu skontroluje, či nárast alebo pokles dosiahol 128 MB, zvyšok sa odosla o presnej UTC hodine. Adresár organizácií a špecializovaná databáza dopytov o spotrebe nie sú pripojené k frontu účtovania. Diagnostické štatistiky, ktoré administratívne rozhranie zobrazuje podľa rolí, sa už do účtovnej databázy nezapisujú.

Ten istý zberač slučia prírastky jednotlivých organizácií a začne merať čas po prijatí prvej položky. Pokračujúce dopyty odoslanie neskôr. Pri nečinnosti sa spotreba databázy nezapisuje; každý uzol každého enginu aktualizuje a odosiela postup iba o presnej hodine. Ak počet čakajúcich položiek dosiahne polovicu kapacity, pri explicitnom obnovení alebo pri bežnom vypnutí sa pokúsi o predčasné odoslanie. Jedno obnovenie sa rozdelí do blokov podľa cieľového priestoru kľúčov; po neúspechu sa pri opätovnom pokuse použije rovnaké číslo dávky.

Služba PostgreSQL s jedným cyklom udalostí raz za 10 s pri srdcovom signále zhromažďuje prírastky a skontroluje, či už uplynul limit. Pri predvolenej konfigurácii môže prírastok, ktorý práve zmeškal srdcový signál, čakať na zápis približne 70 s. Viacjadrová služba pri prijatí prírastku prebudí zberača.

Pri vypnutí viacjadrového PostgreSQL sa čaká, kým pracovné jadrá dokončia činnosť a prijmú zostávajúce prírastky. Valkey pred spustením služobného listenera čaká, kým sa zapisovateľ zaregistruje; pri bežnom vypnutí čaká najviac 1 s na vyprázdnenie frontu. Po uplynutí limitu sa aj tak pokúsi odoslať prijaté údaje a zachová stav chýbajúceho hlásenia. Nečakané ukončenie procesu môže viesť k strate neodoslaných prírastkov. Skrátenie intervalu znižuje rizikové okno počas bežnej prevádzky, no zároveň zvyšuje počet zápisov.

## Zverejnenie spotreby jednotlivých databáz

Dôveryhodný fónový proces zavolá `server::ledger::publish_database` a predošle úložisko spotreby služobného priestoru kľúčov, pripojenie k účtovnej databáze, potvrdenie otvorenia databázy overené v adresári aj `end_hour`. Každú databázu spracováva jedna zverejňovacia úloha v časovom poradí. Bežné dopyty sa k účtovnej databáze nepripájajú.

- `end_hour` je koncová hodina, ktorá sa do štatistiky nezahŕňa. Údaje sa sčítavajú podľa kalendárneho mesiaca UTC a o polnoci prvého dňa nasledujúceho mesiaca sa uzavrie účet za predchádzajúci mesiac.
- Postup uzlov sa automaticky načíta zo snímky TiKV služobného enginu. Do overovania sa zapájajú uzly v stave registrácie, aktívne aj uzly s chýbajúcim hlásením. Ak koncový čas požiadavky prekročí čas potvrdenia najpomalšieho uzla, zverejnenie sa odmietne. Problém možno vyšetriť pomocou `TiKvUsageStore::source_progress`. Automatické fónové plánovanie a oprava chýbajúcich hlásení sa ešte musia integrovať.
- Aj nečinní používatelia s predvoleným účtom si zachovávajú nulovú hodnotu. Nepriradená spotreba sa uvádza v samostatnom riadku s identifikátorom používateľa nula. Súhrn celej databázy aj podrobnosti pochádzajú z rovnakého načítania, takže ich nemožno účtovať opakovane. Po neúspechu zverejnenia sa najprv opakuje rovnaká dávka.

V koreňovom adresári úložiska spustite `./app/admin/test.sh --ledger`. Na testovanie potrebujete testovací Docker obraz, `valkey-server` a `valkey-cli`. Cestu k programu môžete určiť pomocou `VALKEY_SERVER`. Skript spustí dočasné inštancie TiKV a Valkey a overí dvojuzlové opätovné prehrávanie, kapacitu naprieč mesiacmi, odmietnutie chýbajúcich hlásení a dotazy v režime iba na čítanie. Po ukončení vykoná čistenie. Ak nastavíte `ANYDB_TEST_PD`, skript použije externý testovací cluster a ponechá v ňom testovacie údaje.

## Overenie pozadia uvoľňovania miesta v Valkey

Spustite `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` a skontrolujte, či sa po reštartovaní podarí vyprázdniť nahromadené úlohy, či sa v každom kole po dosiahnutí horného limitu dá okamžite pokračovať a či sa skenovanie pri nečinnosti zastaví. Malé rozsahy údajov sa odstraňujú po jednotlivých kľúčoch, veľké rozsahy údajov sa dajú uvoľňovať hromadne. Test overuje frontu na uvoľňovanie; z počtu odstranení celých úsekov nemožno odvodiť počet spracovaných úloh ani využitie úložiska.

## Správne rozhranie

- `GET /healthz`: kontrola pripravenosti, vracia `ok`.
- `GET /livez`: kontrola dostupnosti, vracia `ok`.
- `GET /metrics`: text vo formáte Prometheus vrátane počtu pripojení, oneskorenia TSO, hodnoty `slow_score` v TiKV, oneskorenia CDC, zapisovania údajov o účtovaní, návratov pagingu/bucketu, analýzy zámkov, opätovných pokusov o Region a oneskorenia replikácie. Počet pripojení a počet požiadaviek pochádzajú zo sčítačov v reálnom čase jednotlivých pracovných jadier a po vykonaní dopytu sa okamžite zmenia.

Každé pripojenie k správnemu rozhraniu sa spracúva v samostatnej úlohe. Čítanie hlavičky požiadavky má stanovený časový limit a počet súbežných pripojení je obmedzený. Pomalí klienti nebudú blokovať `/metrics`, `/healthz` ani `/livez`.

## Sieť a jadro

Počúvač má povolené `SO_REUSEPORT` a `TCP_DEFER_ACCEPT` a pre pripojenia nastavuje keep-alive aj `TCP_USER_TIMEOUT` podľa možností. Spolieha sa iba na automatické ladenie sysctl pomocou `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, neobmedzuje `SO_RCVBUF` a zabraňuje vypnutiu automatického ladenia prijímacieho okna.
