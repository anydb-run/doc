# anydbd

`anydbd` je servisný démon služby anydb: na `N` pracovných jadrách viaže PostgreSQL listenery, samostatné infraštruktúrne jadro zabezpečuje catalog CDC, GC a fakturáciu a zároveň poskytuje spravovací endpoint Prometheus.

Je určený pre scenáre, v ktorých je potrebné na jednom stroji alebo v kontajneri spúšťať viaczákaznícku službu kompatibilnú s PostgreSQL. Každé pracovné jadro viaže vlastný listener `SO_REUSEPORT`, nie je prítomná centrálna dispečingová vrstva; každá relácia patrí iba jednému jadru.

Skutočné spustenie klastra prebieha cez `server::run_topology`: `anydb::run_topology` vytvorí topológiu s `N + 1` väzbami (infraštruktúrne jadro + pracovné jadrá), každé pracovné jadro viaže vlastný listener a prvé pracovné jadro zároveň hostí spravovací endpoint. Konfigurácia `--mock` naďalej používa jednovláknový `serve`, aby bolo možné priamo ovládať deterministické testy.

Pri súčasnom zapnutí viacerých funkcií enginu si rovnaké pracovné jadro okrem väzby PostgreSQL listenery podľa deskriptora `EngineModuleSpi` viaže aj predvolené porty pre ostatné enginy (MariaDB `3306`, Oracle `1521`, Valkey `6379`); všetky protokoly zdieľajú rovnaký eventový cyklus `hio`. Spracovanie protokolov nepostgreSQL-enginov neskôr zabezpečia príslušné servisné crate; aktuálna zostava zodpovedá za listenovanie, počet pracovných jadier a elegantné vypnutie.

Funkcia `pg` súčasne zapína Wire službu aj spravovací endpoint; pri zapnutí iba `mariadb`, `oracle` alebo `valkey` `serve` viaže iba predvolený port príslušného enginu a spravovací endpoint nie je k dispozícii. Každá samostatná funkcia sa dá kompilovať nezávisle, bez importu nepatriacich protokolových stekov.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` používa deterministický klastor v rámci procesu, čo je vhodné pre vývoj a integračné testy. Bez tohto parametra sa načíta `--pd-endpoint-li`, cez PD sa rozobere keyspace, objaví sa store a vytvorí sa skutočný TiKV klient.

Proces sa zastaví pomocou `SIGTERM` alebo `SIGINT`: služba prestane prijímať nové pripojenia, nečinné pripojenia sa po prijatí chyby `FATAL 57P01` zatvoria; stále aktívne relácie čakajú najviac `--shutdown-grace-ms`, po uplynutí časového limitu sa pomocou ukončovacieho tokenu vrátia a uvoľnia.

Metrika `anydb_conn{state="active"|"idle"}` v `/metrics` sa získava z jednotlivých `ServerStat` a odráža aktuálny počet relácií a pozastavených pripojení, nie počet vykonaných vyjadrení.

## Príkazový riadok

- `--config <PATH>`: načíta konfiguračný súbor `.nt`.
- `--keyspace <NAME>`: názov keyspace pre API v2, predvolene `anydb`.
- `--keyspace-id <24-BIT>`: explicitný identifikátor keyspace.
- `--auto-create-keyspace <true|false>`: pri chýbajúcom keyspace sa vytvorí cez PD API v2; predvolene je zapnuté, explicitná hodnota `false` predvolenú hodnotu prepíše.
- `--worker-core-cnt <N>`: počet pracovných jadier pre SQL; navyše je k dispozícii 1 infraštruktúrne jadro.
- `--pin-cpu-li <0,2,4>`: explicitný zoznam väzieb na CPU.
- `--default-tenant-timeout <MS>`: časový limit pre vytvorenie v `CREATE TENANT`; predvolená hodnota `0` znamená neobmedzený čas.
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
- `--mock`: používa deterministický klastor v rámci procesu.

Priorita je pevne stanovená takto: príkazový riadok > súbor `.nt` > predvolené nastavenie.

## Konfiguračný súbor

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

`autoid.max_entries` aj `autoid.max_entry` sú použiteľné a oba majú rovnaký význam.

`default_tenant_timeout` ovplyvňuje iba šablónu obdobia vytvárania v prípade, keď `CREATE TENANT` výslovne neurčí limit; nejde o pevnú hornú hranicu počas prevádzky.

## Správne rozhranie

- `GET /healthz`: kontrola pripravenosti, vracia `ok`.
- `GET /livez`: kontrola dostupnosti, vracia `ok`.
- `GET /metrics`: text vo formáte Prometheus vrátane počtu pripojení, oneskorenia TSO, hodnoty `slow_score` v TiKV, oneskorenia CDC, zapisovania údajov o účtovaní, návratov pagingu/bucketu, analýzy zámkov, opätovných pokusov o Region a oneskorenia replikácie. Počet pripojení a počet požiadaviek pochádzajú zo sčítačov v reálnom čase jednotlivých pracovných jadier a po vykonaní dopytu sa okamžite zmenia.

Každé pripojenie k správnemu rozhraniu sa spracúva v samostatnej úlohe. Čítanie hlavičky požiadavky má stanovený časový limit a počet súbežných pripojení je obmedzený. Pomalí klienti nebudú blokovať `/metrics`, `/healthz` ani `/livez`.

## Sieť a jadro

Počúvač má povolené `SO_REUSEPORT` a `TCP_DEFER_ACCEPT` a pre pripojenia nastavuje keep-alive aj `TCP_USER_TIMEOUT` podľa možností. Spolieha sa iba na automatické ladenie sysctl pomocou `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, neobmedzuje `SO_RCVBUF` a zabraňuje vypnutiu automatického ladenia prijímacieho okna.
