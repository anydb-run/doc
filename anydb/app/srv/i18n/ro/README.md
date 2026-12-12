# anydbd

`anydbd` este demonul de serviciu al anydb: leagă ascultătorul PostgreSQL pe `N` nuclee de lucru, în timp ce un nucleu Infra dedicat gestionează catalog CDC, GC și facturare, oferind simultan și un endpoint de administrare Prometheus.

Este destinat scenariilor în care este necesar să se ruleze servicii compatibile cu PostgreSQL multi-tenant pe o singură mașină sau într-un container. Fiecare nucleu de lucru leagă propriul ascultător `SO_REUSEPORT`, fără un planificator central; fiecare sesiune aparține unui singur nucleu.

Pornirea unui cluster real se face prin `server::run_topology`: `anydb::run_topology` stabilește o topologie de legare de tip `N + 1` (nucleu Infra + nuclee de lucru), fiecare nucleu de lucru legându-și propriul ascultător, iar primul nucleu de lucru găzduiește simultan și endpointul de administrare. Configurația `--mock` continuă să folosească `serve` pe un singur fir, pentru a permite testarea deterministă directă.

Când se activează simultan mai multe caracteristici de motor, același nucleu de lucru, pe lângă legarea ascultătorului PostgreSQL, va lega și porturile implicite pentru celelalte motoare, conform descriptorului `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); toate protocoalele partajează aceeași buclă de evenimente `hio`. Gestionarea protocoalelor motoarelor non-PostgreSQL va fi implementată ulterior de crate-urile de serviciu corespunzătoare; asamblarea curentă se ocupă de ascultare, de numărul de nuclee de lucru și de oprirea elegantă.

Caracteristica `pg` activează simultan serviciul Wire și endpointul de administrare; când se activează doar `mariadb`, `oracle` sau `valkey`, `serve` leagă doar portul implicit al motorului respectiv, iar endpointul de administrare nu este disponibil. Fiecare caracteristică poate fi compilată independent, fără a atrage stive de protocoale neesențiale.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` utilizează un cluster determinist în interiorul procesului, fiind potrivit pentru dezvoltare și teste de integrare. Fără acest parametru, se citește `--pd-endpoint-li`, iar PD analizează keyspace-ul, descoperă store-urile și stabilește un client TiKV real.

Pentru a opri procesul, se folosește `SIGTERM` sau `SIGINT`: serviciul încetează să mai accepte conexiuni noi, iar conexiunile inactive sunt închise după ce primesc `FATAL 57P01`; sesiunile încă active așteaptă cel mult `--shutdown-grace-ms`, după care sunt anulate prin token-uri de întrerupere și resursele sunt eliberate.

`anydb_conn{state="active"|"idle"}` de la `/metrics` provine din fiecare `ServerStat` și reflectă numărul curent de sesiuni și conexiuni inactive, nu numărul de instrucțiuni executate.

## Linia de comandă

- `--config <PATH>`: citește fișierul de configurare `.nt`.
- `--keyspace <NAME>`: numele keyspace-ului pentru API v2, implicit `anydb`.
- `--keyspace-id <24-BIT>`: identificator explicit al keyspace-ului.
- `--auto-create-keyspace <true|false>`: creează keyspace-ul prin API v2 al PD dacă acesta lipsește, implicit activat; `false` explicit suprascrie valoarea implicită.
- `--worker-core-cnt <N>`: numărul de nuclee de lucru SQL; există, de asemenea, 1 nucleu Infra.
- `--pin-cpu-li <0,2,4>`: listă explicită de CPU-uri pentru legare.
- `--default-tenant-timeout <MS>`: șablon pentru perioada de creare a `CREATE TENANT`, implicit `0` înseamnă nelimitat.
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
- `--mock`: utilizează un cluster determinist în interiorul procesului.

Prioritatea este fixă: linia de comandă > fișierul `.nt` > valorile implicite încorporate.

## Fișier de configurare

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

`autoid.max_entries` și `autoid.max_entry` sunt ambele disponibile și echivalente.

`default_tenant_timeout` afectează doar șablonul de creare pentru `CREATE TENANT` atunci când nu este specificată explicit o limită; nu reprezintă o limită rigidă la rulare.

## Interfața de administrare

- `GET /healthz`: verificare de pregătire, returnează `ok`.
- `GET /livez`: verificare de funcționare, returnează `ok`.
- `GET /metrics`: text Prometheus, incluzând numărul de conexiuni, latența TSO, `slow_score` din TiKV, latența CDC, scrierile de facturare, rollback-ul paging/bucket, rezolvarea blocărilor, reîncercările de Region și latența de replicare. Numărul de conexiuni și contorul de cereri provin din contoarele în timp real ale nucleelor de lucru și se modifică imediat după interogare.

Fiecare conexiune la interfața de administrare este procesată într-o sarcină independentă; citirea antetelor de cerere are un timeout, iar concurența este limitată. Clienții lenți nu vor bloca `/metrics`, `/healthz` sau `/livez`.

## Rețea și nucleu

Listenerul activează `SO_REUSEPORT` și `TCP_DEFER_ACCEPT` și configurează keep-alive pentru conexiuni, precum și `TCP_USER_TIMEOUT` în modul „best-effort". Se bazează exclusiv pe ajustarea automată a sysctl-urilor `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, fără a forța `SO_RCVBUF`, pentru a nu dezactiva ajustarea automată a ferestrei de recepție.
