# anydbd

`anydbd` és el dimoni de servei d'anydb: vincula els oients de PostgreSQL a `N` nuclis de treball, delega a un nucli Infra independent el CDC del catàleg, la neteja (GC) i la facturació, i ofereix alhora l'endpoint de gestió de Prometheus.

Està destinat a escenaris en què cal executar serveis compatibles amb PostgreSQL multinquilins en una única màquina o dins de contenidors. Cada nucli de treball s'uneix al seu propi oient `SO_REUSEPORT`, sense cap programador central; cada sessió pertany a un únic nucli.

L'inici d'un clúster real passa per `server::run_topology`: `anydb::run_topology` construeix una topologia de vinculació de `N + 1` nuclis (nucli Infra + nuclis de treball), on cada nucli de treball s'uneix al seu propi oient i el primer nucli de treball allotja alhora l'endpoint de gestió. La configuració `--mock` continua utilitzant el monofil de `serve`, pensat per a proves deterministes.

Quan s'activen simultàniament diverses funcionalitats de motor, a més de vincular l'oient de PostgreSQL, el mateix nucli de treball vincula els ports predeterminats dels altres motors segons el descriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521` i Valkey `6379`); tots els protocols comparteixen el mateix bucle d'esdeveniments `hio`. El processament dels protocols dels motors que no siguin PostgreSQL queda a càrrec posteriorment dels crates de servei corresponents; la configuració actual gestiona els oients, el nombre de nuclis de treball i l'apagada elegant.

La funcionalitat `pg` activa simultàniament el servei Wire i l'endpoint de gestió; quan només s'activen `mariadb`, `oracle` o `valkey`, `serve` només vincula el port predeterminat del motor corresponent i l'endpoint de gestió no està disponible. Cada funcionalitat es pot compilar de manera independent, sense dependre d'altres piles de protocols.

## Plugins personalitzats

`ServerApp` carrega per defecte totes les extensions integrades activades per les funcionalitats actuals i permet afegir-hi extensions personalitzades. Els plugins sense estat s'instal·len automàticament durant l'inici mitjançant `with_auto_plugin`, mentre que `with_plugin` només registra l'extensió i espera a `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exemple d'extensió personalitzada")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Per als plugins que mantenen estat intern al nucli mitjançant `Rc`, `Cell` o mecanismes similars, s'utilitzen `with_plugin_factory` o `with_auto_plugin_factory`. El tancament de la fàbrica es transmet entre nuclis i la instància del plugin no necessita implementar `Send`, ja que es reconstrueix a cada nucli de treball:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Vegeu `examples/custom_plugin.rs` per a un exemple complet.

Les extensions integrades que no calguin es poden suprimir a `Cargo.toml`, mantenint alhora les funcionalitats de motor necessàries:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Només es compilen les extensions que s'activen entre `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` i `hstore`; les extensions no activades ni les seves dependències no s'inclouen al binari.

## Construcció i execució

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` utilitza un clúster determinista dins del procés, adequat per al desenvolupament i les proves d'integració. Sense aquest paràmetre, es llegeix `--pd-endpoint-li`, es resolen els keyspace mitjançant PD, es descobreixen els emmagatzematges i es crea un client TiKV real.

Per aturar el procés, utilitzeu `SIGTERM` o `SIGINT`: el servei deixa d'acceptar connexions noves i les connexions inactives es tanquen després de rebre `FATAL 57P01`; les sessions encara actives esperen com a màxim `--shutdown-grace-ms` i, si s'excedeix el termini, es revoquen mitjançant un token d'interrompció i es recuperen els recursos.

`anydb_conn{state="active"|"idle"}` a `/metrics` s'obté de cada `ServerStat` i reflecteix el nombre actual de sessions i connexions inactives, no pas el comptador d'execució d'instruccions.

## Línia d'ordres

- `--config <PATH>`: llegeix el fitxer de configuració `.nt`.
- `--keyspace <NAME>`: nom del keyspace de l'API v2; per defecte, `anydb`.
- `--keyspace-id <24-BIT>`: identificador explícit del keyspace.
- `--auto-create-keyspace <true|false>`: crea el keyspace mitjançant l'API v2 de PD si no existeix; per defecte està activat, però `false` explícit substitueix el valor predeterminat.
- `--worker-core-cnt <N>`: nombre de nuclis de treball per a SQL; a més, hi ha 1 nucli Infra.
- `--pin-cpu-li <0,2,4>`: llista explícita de CPU a les quals vincular-se.
- `--default-tenant-timeout <MS>`: plantilla de temps per a `CREATE TENANT`; per defecte, `0` indica que no hi ha límit.
- `--tls-mode <disabled|allow|require>`: mode de seguretat de la transmissió; `disabled` explícit no es transforma en `allow` per cap parella de certificats.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificat i clau privada del servidor.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adreces d'escolta per a trànsit en clar i TLS independent; totes dues poden estar actives alhora.
- `--admin-listen <ADDR>`: adreça de l'endpoint de gestió; per defecte, `127.0.0.1:9187`.
- `--pg-port <PORT>`: port inclòs en el nom del fitxer de sòcol local.
- `--uds-dir <DIR>`: directori dels sòcols locals; si s'estableix, també s'escolta `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: període de gràcia per a l'apagada; per defecte, `30000`.
- `--grpc-compression <none|gzip>` i `--grpc-gzip-level`, `--grpc-compress-min-byte` i `--grpc-max-decode-byte`: compressió gRPC de TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` i `--autoid-ttl-ms`: memòria cau d'AutoID.
- `--pd-endpoint-li <A,B>`: adreces de PD separades per comes.
- `--mock`: utilitza un clúster determin

La prioritat es fixa com: línia d'ordres > fitxer `.nt` > valor predeterminat integrat.

## Fitxer de configuració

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

`autoid.max_entries` i `autoid.max_entry` són equivalents i es poden utilitzar indistintament.

`default_tenant_timeout` només afecta la plantilla de període de creació quan `CREATE TENANT` no especifica explícitament un límit; no és un límit estricte durant l'execució.

## Interfície d'administració

- `GET /healthz`: comprovació de preparat; retorna `ok`.
- `GET /livez`: comprovació de supervivència; retorna `ok`.
- `GET /metrics`: dades en format text de Prometheus, que inclouen el nombre de connexions, la latència de TSO, el `slow_score` de TiKV, la latència de CDC, la descarrega de facturació, el retrocés de paging/bucket, la resolució de bloquejos, els reintentos de Region i la latència de replicació. El nombre de connexions i els comptadors de sol·licituds provenen de comptadors en temps real dels nuclis de treball i canvien immediatament després de la consulta.

Cada connexió a l'interfície d'administració es processa en una tasca independent. La lectura dels caps de sol·licitud té un límit de temps i el nombre de connexions simultànies està limitat; els clients lents no bloquegen `/metrics`, `/healthz` ni `/livez`.

## Xarxa i nucli

El receptor activa `SO_REUSEPORT` i `TCP_DEFER_ACCEPT` i configura keep-alive i un `TCP_USER_TIMEOUT` de la millor manera possible per connexió. Només depèn de l'ajust automàtic pels sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sense forçar `SO_RCVBUF`, per evitar desactivar l'ajust automàtic de la finestra de recepció.
