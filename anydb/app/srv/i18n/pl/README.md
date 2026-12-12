# anydbd

`anydbd` to demon usługowy anydb: wiąże nasłuchiwacz PostgreSQL na `N` rdzeniach roboczych; niezależny rdzeń Infra obsługuje catalog CDC, GC i rozliczenia, a jednocześnie udostępnia punkt końcowy Prometheus.

Przeznaczony do scenariuszy wymagania uruchamiania usługi kompatybilnej z PostgreSQL dla wielu dzierżawców na jednej maszynie lub w kontenerze. Każdy rdzeń roboczy wiąże własny nasłuchiwacz `SO_REUSEPORT`; nie ma centralnego harmonogramu – każda sesja należy wyłącznie do jednego rdzenia.

Uruchomienie rzeczywistego klastra przebiega przez `server::run_topology`: `anydb::run_topology` tworzy topologię z `N + 1` powiązaniami (rdzeń Infra + rdzenie robocze), przy czym każdy rdzeń roboczy wiąże własny nasłuchiwacz, a pierwszy rdzeń roboczy jednocześnie obsługuje punkt końcowy administracyjny. Konfiguracja `--mock` nadal używa jednowątkowego `serve`, umożliwiającego bezpośrednie sterowanie w testach deterministycznych.

Przy jednoczesnym włączeniu wielu funkcji silników ten sam rdzeń roboczy, oprócz wiązania nasłuchiwacza PostgreSQL, wiąże również domyślne porty pozostałych silników zgodnie z deskryptorem `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); wszystkie protokoły współdzielą tę samą pętlę zdarzeń `hio`. Obsługa protokołów silników innych niż PostgreSQL zostanie w późniejszym etapie podłączona przez odpowiednie crate'y usługowe; obecna konfiguracja odpowiada za nasłuchiwanie, liczbę rdzeni roboczych i eleganckie wyłączenie.

Funkcja `pg` włącza jednocześnie usługę Wire i punkt końcowy administracyjny; gdy włączone jest tylko `mariadb`, `oracle` lub `valkey`, `serve` wiąże wyłącznie domyślny port odpowiedniego silnika, a punkt końcowy administracyjny jest niedostępny. Każda pojedyncza funkcja może być kompilowana niezależnie, bez wciągania niepowiązanych stosów protokołów.

## Wtyczki niestandardowe

`ServerApp` domyślnie ładuje wszystkie wbudowane rozszerzenia włączone w bieżącej funkcji i umożliwia na nich nałożenie rozszerzeń niestandardowych. Wtyczki bezstanowe są automatycznie instalowane podczas uruchamiania przez `with_auto_plugin`, natomiast `with_plugin` jedynie rejestruje rozszerzenie i czeka na `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Przykład niestandardowego rozszerzenia")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Wtyczki przechowujące stan wewnętrzny rdzenia, np. za pomocą `Rc` lub `Cell`, używają `with_plugin_factory` lub `with_auto_plugin_factory`; domknięcie fabryki jest przekazywane między rdzeniami, a sama instancja wtyczki nie musi implementować `Send` – jest odtwarzana na każdym rdzeniu roboczym:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Pełny przykład znajduje się w `examples/custom_plugin.rs`.

Niepotrzebne wbudowane rozszerzenia można usunąć w `Cargo.toml`, zachowując jednocześnie wymagane funkcje silników:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kompilowane są wyłącznie te z `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` i `hstore`, które zostały włączone; niewłączone rozszerzenia i ich zależności nie trafiają do pliku binarnego.

## Budowanie i uruchamianie

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` używa deterministycznego klastra wewnątrz procesu, co nadaje się do rozwoju i testów integracyjnych. Bez tego parametru odczytywany jest `--pd-endpoint-li`, a za pośrednictwem PD analizowany jest keyspace, wykrywany store i tworzony rzeczywisty klient TiKV.

Zatrzymanie procesu odbywa się za pomocą `SIGTERM` lub `SIGINT`: usługa przestaje przyjmować nowe połączenia, a nieaktywne połączenia po otrzymaniu `FATAL 57P01` są zamykane; nadal aktywne sesje czekają maksymalnie `--shutdown-grace-ms`, a po przekroczeniu tego czasu są wycofywane za pomocą tokenów anulujących i odzyskiwane.

Wartości `anydb_conn{state="active"|"idle"}` z `/metrics` pochodzą z poszczególnych `ServerStat` i odzwierciedlają bieżącą liczbę sesji oraz oczekujących połączeń, a nie liczbę wykonanych instrukcji.

## Wiersz poleceń

- `--config <PATH>`: odczytuje plik konfiguracyjny `.nt`.
- `--keyspace <NAME>`: nazwa keyspace dla API v2, domyślnie `anydb`.
- `--keyspace-id <24-BIT>`: jawny identyfikator keyspace.
- `--auto-create-keyspace <true|false>`: tworzy keyspace za pomocą PD API v2, jeśli go brakuje; domyślnie włączone; jawne `false` nadpisuje wartość domyślną.
- `--worker-core-cnt <N>`: liczba rdzeni roboczych SQL; dodatkowo 1 rdzeń Infra.
- `--pin-cpu-li <0,2,4>`: jawna lista przypisań do procesorów.
- `--default-tenant-timeout <MS>`: szablon czasu tworzenia dla `CREATE TENANT`, domyślnie `0` oznacza brak limitu.
- `--tls-mode <disabled|allow|require>`: tryb bezpieczeństwa transmisji; jawne `disabled` nie zostanie zmienione przez parę certyfikatów na `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certyfikat i klucz prywatny serwera.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresy nasłuchiwania dla połączeń w tekście jawnym i niezależnego TLS; oba mogą być aktywne jednocześnie.
- `--admin-listen <ADDR>`: adres punktu końcowego administracyjnego, domyślnie `127.0.0.1:9187`.
- `--pg-port <PORT>`: port w nazwie pliku lokalnego gniazda.
- `--uds-dir <DIR>`: katalog lokalnych gniazd; po ustawieniu dodatkowo nasłuchiwane jest `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: okres karencji przy wyłączaniu, domyślnie `30000`.
- `--grpc-compression <none|gzip>` oraz `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: kompresja gRPC w TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: pamięć podręczna AutoID.
- `--pd-endpoint-li <A,B>`: adresy PD oddzielone przecinkami.
- `--mock`: używa deterministycznego klastra wewnątrz procesu.

Priorytet jest ustalony następująco: wiersz poleceń > plik `.nt` > domyślne ustawienia wbudowane.

## Plik konfiguracyjny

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

Dostępne są zarówno `autoid.max_entries`, jak i `autoid.max_entry` — oba parametry są równoważne.

`default_tenant_timeout` wpływa wyłącznie na szablon okresu tworzenia w poleceniu `CREATE TENANT`, gdy limit nie został jawnie określony; nie stanowi sztywnego limitu w czasie działania.

## Interfejs administracyjny

- `GET /healthz`: sprawdzenie gotowości, zwraca `ok`.
- `GET /livez`: sprawdzenie aktywności, zwraca `ok`.
- `GET /metrics`: dane w formacie tekstowym Prometheus, obejmujące liczbę połączeń, opóźnienie TSO, `slow_score` w TiKV, opóźnienie CDC, rozliczenia i zapisy, wycofywanie paginga/bucketów, analizę blokad, ponowienia prób dla Regionów oraz opóźnienia replikacji. Liczba połączeń i żądań pochodzi z liczników czasu rzeczywistego rdzeni roboczych i zmienia się natychmiast po wykonaniu zapytania.

Każde połączenie z interfejsem administracyjnym jest obsługiwane w osobnym zadaniu. Odczyt nagłówków podlega przekroczeniu czasu oczekiwania, a liczba jednoczesnych połączeń jest ograniczona. Powolni klienci nie blokują żądań do `/metrics`, `/healthz` ani `/livez`.

## Sieć i jądro

Nasłuchiwacz włącza `SO_REUSEPORT` oraz `TCP_DEFER_ACCEPT`, a dla połączeń konfiguruje keep-alive oraz, w miarę możliwości, `TCP_USER_TIMEOUT`. Polega wyłącznie na automatycznej optymalizacji za pomocą ustawień sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, nie ograniczając wartości `SO_RCVBUF`, aby uniknąć wyłączenia automatycznej optymalizacji okna odbioru.
