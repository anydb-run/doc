# anydbd

`anydbd` је сервисни демон за anydb: на `N` радних језгара везује PostgreSQL слушаоце, док засебно Infra језгро носи catalog CDC, GC и наплату и истовремено пружа Prometheus административни endpoint.

Намењен је сценаријима у којима треба покренути мултитенантне PostgreSQL компатибилне сервисе на једном рачунару или у контејнеру. Свако радно језгро везује сопствени `SO_REUSEPORT` слушалац, без централног распоређивача; свака сесија припада само једном језгру.

Покретање стварног кластера иде преко `server::run_topology`: `anydb::run_topology` успоставља топологију везивања `N + 1` (Infra језгро + радна језгра), свако радно језгро везује сопствени слушалац, а прво радно језгро истовремено носи административни endpoint. Конфигурација `--mock` и даље иде преко једнотредног `serve`, за директно покретање детерминистичких тестова.

Када се истовремено омогући више функција енџина, исто радно језгро поред везивања PostgreSQL слушаоца, према описнику `EngineModuleSpi`, везује и подразумеване портове за остале енџине (MariaDB `3306`, Oracle `1521`, Valkey `6379`), а сви протоколи деле исти `hio` циклус догађаја. Обраду протокола енџина који нису PostgreSQL касније преузимају одговарајући сервисни crate-ови; тренутна поставка покрива слушање, број радних језгара и грациозно гашење.

Функција `pg` истовремено омогућава Wire сервис и административни endpoint; када се омогући само `mariadb`, `oracle` или `valkey`, `serve` везује само подразумевани порт одговарајућег енџина, а административни endpoint није доступан. Свака појединачна функција може се засебно компајлирати, без међусобног повлачења неповезаних протоколних стекова.

## Прилагођени додаци

`ServerApp` подразумевано учитава све уграђене екстензије омогућене тренутном функцијом, а на њих се могу надовезати прилагођене екстензије. Додаци без стања аутоматски се инсталирају при покретању преко `with_auto_plugin`, док `with_plugin` само региструје екстензију и чека `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Пример прилагођене екстензије")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Додаци који држе стање унутар језгра, као што су `Rc` и `Cell`, користе `with_plugin_factory` или `with_auto_plugin_factory`; фабрички closure се преноси између језгара, а сама инстанца додатка не мора бити `Send` и поново се ствара у сваком радном језгру:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Комплетан пример погледајте у `examples/custom_plugin.rs`.

Непотребне уграђене екстензије могу се уклонити у `Cargo.toml`, уз задржавање потребних функција енџина:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Од `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` у бинарни се укључују само оне екстензије које су омогућене; неомогућене екстензије и њихове зависности не улазе у бинарни фајл.

## Изградња и покретање

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` користи детерминистички кластер унутар процеса, погодан за развој и интеграционе тестове. Без овог параметра чита се `--pd-endpoint-li`, преко PD-а се парсира keyspace, открива store и успоставља стварни TiKV клијент.

За заустављање процеса користи се `SIGTERM` или `SIGINT`: сервис престаје да прихвата нове везе, а неактивне везе се затварају након што приме `FATAL 57P01`; још активне сесије чекају највише `--shutdown-grace-ms`, након чега се преко токена за прекид врши rollback и ослобађање.

`anydb_conn{state="active"|"idle"}` на `/metrics` узима се из сваког `ServerStat` и одражава тренутни број сесија и заустављених веза, а не број извршених наредби.

## Командна линија

- `--config <PATH>`: чита `.nt` конфигурациону датотеку.
- `--keyspace <NAME>`: име keyspace-а за API v2, подразумевано `anydb`.
- `--keyspace-id <24-BIT>`: експлицитни идентификатор keyspace-а.
- `--auto-create-keyspace <true|false>`: када keyspace недостаје, креира се преко PD API v2; подразумевано је омогућено, а експлицитно `false` преписује подразумевану вредност.
- `--worker-core-cnt <N>`: број SQL радних језгара; постоји још 1 Infra језгро.
- `--pin-cpu-li <0,2,4>`: експлицитна листа везивања за CPU.
- `--default-tenant-timeout <MS>`: шаблон временског ограничења приликом `CREATE TENANT`; подразумевано `0` значи без ограничења.
- `--tls-mode <disabled|allow|require>`: режим безбедности транспорта; експлицитно `disabled` неће бити преписано у `allow` због пара сертификата.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: серверски сертификат и приватни кључ.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: адресе за слушање у отвореном тексту и засебно преко TLS-а; обе су истовремено активне.
- `--admin-listen <ADDR>`: адреса административног endpoint-а, подразумевано `127.0.0.1:9187`.
- `--pg-port <PORT>`: порт у називу локалне socket датотеке.
- `--uds-dir <DIR>`: директоријум локалних socket датотека; када се постави, додатно се слуша `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: период грациозног гашења, подразумевано `30000`.
- `--grpc-compression <none|gzip>` и `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: gRPC компресија за TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: кеш за AutoID.
- `--pd-endpoint-li <A,B>`: PD адресе одвојене зарезима.
- `--mock`: користи детерминистички кластер унутар процеса.

Приоритет је фиксан: командна линија > `.nt` датотека > уграђена подразумевана вредност.

## Конфигурациони фајл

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

Достапан је и `autoid.max_entries` и `autoid.max_entry`; оба су еквивалентна.

`default_tenant_timeout` утиче само на шаблон периода креирања када `CREATE TENANT` не наведе експлицитно ограничење; није крути горњи лимит током извршавања.

## Интерфејс за управљање

- `GET /healthz`: провера спремности, враћа `ok`.
- `GET /livez`: провера живости, враћа `ok`.
- `GET /metrics`: Prometheus текст који обухвата број веза, TSO кашњење, TiKV `slow_score`, CDC кашњење, брисање података за наплату, повлачење paging/bucket-а, разрешавање лок-ова, поновне покушаје Region-а и кашњење репликације. Број веза и број захтева потичу из реалних бројача радних језгара и мењају се одмах након упита.

Свака веза према интерфејсу за управљање обрађује се у засебном задатку; читање заглавља захтева има таймаут, а број паралелних веза ограничен је. Спори клијенти неће блокирати `/metrics`, `/healthz` или `/livez`.

## Мрежа и језгро

Слушалац омогућава `SO_REUSEPORT` и `TCP_DEFER_ACCEPT`, а за везе подешава keep-alive и, најулучије, `TCP_USER_TIMEOUT`. Ослања се искључиво на аутоматско подешавање sysctl-а за `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, не ограничава `SO_RCVBUF` и избегава искључивање аутоматске адаптације прозора за пријем.
