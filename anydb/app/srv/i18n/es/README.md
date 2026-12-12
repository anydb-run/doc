# anydbd

`anydbd` es el demonio de servicio de anydb: en `N` núcleos de trabajo se vinculan los escuchadores de PostgreSQL, un núcleo Infra independiente gestiona el CDC del catálogo, la GC y la facturación, y además proporciona el endpoint de administración de Prometheus.

Está orientado a escenarios que requieren ejecutar servicios compatibles con PostgreSQL multiinquilino en una sola máquina o contenedor. Cada núcleo de trabajo vincula su propio escuchador con `SO_REUSEPORT`, sin planificador central; cada sesión pertenece a un único núcleo.

El arranque de un clúster real usa `server::run_topology`: `anydb::run_topology` establece una topología de `N + 1` núcleos vinculados (núcleo Infra + núcleos de trabajo), cada núcleo de trabajo vincula su propio escuchador y el primer núcleo de trabajo también aloja el endpoint de administración. La configuración `--mock` sigue usando `serve` monohilo, para que las pruebas deterministas lo conduzcan directamente.

Al habilitar varias características de motor simultáneamente, el mismo núcleo de trabajo, además de vincular el escuchador de PostgreSQL, también asigna puertos predeterminados a los demás motores según el descriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), y todos los protocolos comparten el mismo bucle de eventos `hio`. El procesamiento de protocolos de motores distintos de PostgreSQL será integrado posteriormente por sus respectivos crates de servicio; la configuración actual se encarga de la escucha, el número de núcleos de trabajo y el apagado ordenado.

La característica `pg` habilita simultáneamente el servicio Wire y el endpoint de administración; al habilitar solo `mariadb`, `oracle` o `valkey`, `serve` solo vincula el puerto predeterminado del motor correspondiente y el endpoint de administración no está disponible. Cada característica individual se puede compilar de forma independiente, sin arrastrar pilas de protocolos no relacionadas.

## Plugins personalizados

`ServerApp` carga por defecto todas las extensiones integradas habilitadas por las características actuales y permite superponerles extensiones personalizadas. Los plugins sin estado se instalan automáticamente en el arranque mediante `with_auto_plugin`, mientras que `with_plugin` solo registra la extensión y espera a `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Ejemplo de extensión personalizada")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Los plugins que mantienen estado interno del núcleo mediante `Rc`, `Cell`, etc. utilizan `with_plugin_factory` o `with_auto_plugin_factory`; la clausura de fábrica se transmite entre núcleos y la instancia del plugin no requiere `Send`, ya que se reconstruye en cada núcleo de trabajo:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

El ejemplo completo está en `examples/custom_plugin.rs`.

Las extensiones integradas que no se necesiten pueden recortarse en `Cargo.toml`, conservando al mismo tiempo las características de motor requeridas:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Solo se compilan las extensiones habilitadas entre `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` y `hstore`; las extensiones no habilitadas y sus dependencias no se incluyen en el binario.

## Compilación y ejecución

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` utiliza un clúster determinista dentro del proceso, adecuado para desarrollo y pruebas de integración. Al omitir este parámetro, se lee `--pd-endpoint-li`, se analiza el keyspace a través de PD, se descubren los stores y se establece un cliente TiKV real.

Para detener el proceso, use `SIGTERM` o `SIGINT`: el servicio deja de aceptar nuevas conexiones y las conexiones inactivas se cierran tras recibir `FATAL 57P01`; las sesiones aún activas esperan como máximo `--shutdown-grace-ms` y, al excederse el tiempo, se revierten mediante un token de cancelación y se liberan los recursos.

`anydb_conn{state="active"|"idle"}` en `/metrics` se obtiene de cada `ServerStat` y refleja el número actual de sesiones y conexiones en espera, no el recuento de sentencias ejecutadas.

## Línea de comandos

- `--config <PATH>`: lee el archivo de configuración `.nt`.
- `--keyspace <NAME>`: nombre del keyspace de la API v2; el valor predeterminado es `anydb`.
- `--keyspace-id <24-BIT>`: identificador explícito del keyspace.
- `--auto-create-keyspace <true|false>`: crea el keyspace mediante la API v2 de PD si no existe; está activado por defecto y `false` explícito lo desactiva.
- `--worker-core-cnt <N>`: número de núcleos de trabajo para SQL; además, se asigna 1 núcleo Infra.
- `--pin-cpu-li <0,2,4>`: lista explícita de CPU a las que fijarse.
- `--default-tenant-timeout <MS>`: plantilla para el período de creación de `CREATE TENANT`; `0` indica sin límite.
- `--tls-mode <disabled|allow|require>`: modo de seguridad de transporte; `disabled` explícito no se reescribe a `allow` por un par de certificados.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificado y clave privada del servidor.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: direcciones de escucha en texto plano y TLS independientes; ambas pueden estar activas a la vez.
- `--admin-listen <ADDR>`: dirección del endpoint de administración; el valor predeterminado es `127.0.0.1:9187`.
- `--pg-port <PORT>`: puerto incluido en el nombre del socket local.
- `--uds-dir <DIR>`: directorio de sockets locales; al configurarlo, también se escucha en `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: período de gracia para el apagado; el valor predeterminado es `30000`.
- `--grpc-compression <none|gzip>` y `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: compresión gRPC de TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: caché de AutoID.
- `--pd-endpoint-li <A,B>`: direcciones de PD separadas por comas.
- `--mock`: utiliza un clúster determinista dentro del proceso.

La prioridad se establece de forma fija como: línea de comandos > archivo `.nt` > valor predeterminado integrado.

## Archivo de configuración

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

`autoid.max_entries` y `autoid.max_entry` son compatibles y equivalentes.

`default_tenant_timeout` solo afecta la plantilla de período de creación cuando `CREATE TENANT` no especifica explícitamente un límite; no es un límite estricto durante la ejecución.

## Interfaz de administración

- `GET /healthz`: comprobación de disponibilidad que devuelve `ok`.
- `GET /livez`: comprobación de actividad que devuelve `ok`.
- `GET /metrics`: datos en formato de texto de Prometheus, que incluyen el número de conexiones, la latencia de TSO, el `slow_score` de TiKV, la latencia de CDC, la escritura de facturación, la degradación de paging/bucket, el análisis de bloqueos, los reintentos de Region y la latencia de replicación. El número de conexiones y el recuento de solicitudes provienen de contadores en tiempo real de los núcleos de trabajo y cambian inmediatamente tras la consulta.

Cada conexión a la interfaz de administración se procesa en una tarea independiente. La lectura del encabezado tiene un tiempo de espera y el número de conexiones concurrentes está limitado; los clientes lentos no bloquean `/metrics`, `/healthz` ni `/livez`.

## Red y kernel

El escuchador activa `SO_REUSEPORT` y `TCP_DEFER_ACCEPT`, y configura keep-alive y un `TCP_USER_TIMEOUT` de mejor esfuerzo para las conexiones. Solo depende del ajuste automático de sysctl mediante `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sin forzar `SO_RCVBUF`, para evitar desactivar el ajuste automático de la ventana de recepción.
