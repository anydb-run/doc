# anydbd

`anydbd` es el demonio de servicio de anydb: en `N` núcleos de trabajo se vinculan los escuchadores de PostgreSQL, un núcleo Infra independiente gestiona el CDC del catálogo, la GC y la facturación, y además proporciona el endpoint de administración de Prometheus.

Está orientado a escenarios en los que se necesita ejecutar servicios compatibles con PostgreSQL para múltiples organizaciones en una sola máquina o contenedor. Cada núcleo de trabajo se vincula a su propio escuchador `SO_REUSEPORT`, sin planificador central; cada sesión pertenece a un único núcleo.

El arranque de un clúster real sigue `server::run_topology`: `anydb::run_topology` establece una topología de vinculación de `N + 1` (núcleo Infra + núcleos de trabajo), cada núcleo de trabajo se vincula a su propio escuchador, y el primer núcleo de trabajo también gestiona el extremo administrativo.

Al habilitar varias características de motor simultáneamente, el mismo núcleo de trabajo, además de vincular el escuchador de PostgreSQL, también asigna puertos predeterminados a los demás motores según el descriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), y todos los protocolos comparten el mismo bucle de eventos `hio`. El procesamiento de protocolos de motores distintos de PostgreSQL será integrado posteriormente por sus respectivos crates de servicio; la configuración actual se encarga de la escucha, el número de núcleos de trabajo y el apagado ordenado.

La característica `pg` habilita simultáneamente el servicio Wire y el endpoint de administración; al habilitar solo `mariadb`, `oracle` o `valkey`, `serve` solo vincula el puerto predeterminado del motor correspondiente y el endpoint de administración no está disponible. Cada característica individual se puede compilar de forma independiente, sin arrastrar pilas de protocolos no relacionadas.

## Gestión de organizaciones y grupos de cómputo

En un despliegue dedicado, se puede establecer `ANYDB_VALKEY_PLANE=sys` para habilitar el directorio de organizaciones, o `usage` para habilitar la consulta del consumo de la propia organización. Ambos se despliegan por separado, utilizando espacios de claves y credenciales independientes. En el arranque es obligatorio proporcionar `ANYDB_VALKEY_PASSWORD`. Si no se establece un propósito, los escuchadores ordinarios no ofrecen estos comandos. `SELECT` no permite cambiar de propósito. Véase [Interfaz administrativa](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

El estado de desactivación de una organización se almacena en el espacio de claves del sistema. Cuando los directorios de PostgreSQL y del sistema están separados, los nodos de trabajo se suscriben adicionalmente a los metadatos de las organizaciones y reanudan la suscripción según su propio progreso. Valkey reutiliza el flujo de cambios del sistema. Tras confirmar la desactivación, cada nodo cierra las conexiones antiguas solo cuando recibe la notificación. Las cuentas administrativas y de lectura de consumo desplegadas por separado deben revocar sus privilegios por separado.

El prototipo utiliza nuevos formatos para los registros de organizaciones y bases de datos. Al cambiar de versión, se emplea un espacio de claves vacío y se reinicializan los grupos de cómputo y los permisos de las cuentas. El servicio no migra automáticamente los datos antiguos.

Si se establecen simultáneamente `ANYDB_POLICY_SOCKET` y `ANYDB_POLICY_PASSWORD`, los núcleos de trabajo de PostgreSQL y Valkey leen la biblioteca administrativa mediante sockets locales. Primero, active la cuenta de solo lectura del servicio con `anydb_admin::AdminExt::set_policy_password`. La ausencia o el valor vacío de alguna de las variables provocará un error. Si ninguna de las dos está establecida, se utilizará el grupo predeterminado local, con un límite de CPU de 1 segundo por solicitud.

Cada núcleo de trabajo almacena en caché los límites de tiempo según la organización y los usuarios vinculados. El grupo de solo lectura de los usuarios no vinculados es el 1. La plataforma configura el hash de `group` mediante números de grupo; las cuentas de organización son de solo lectura. La primera lectura fusiona las solicitudes concurrentes; si hay acierto en caché, no es necesario esperar a la biblioteca administrativa. Los usuarios activos activan una actualización en segundo plano tras 2,5 segundos en caché y deben obtener un valor nuevo tras 5 segundos. Los usuarios inactivos no activan sondeos.

La lectura de grupos incluye una espera en cola de hasta 2 segundos, que no se contabiliza en la CPU del servicio. Si no hay una política válida, se rechaza la ejecución y PostgreSQL revierte las transacciones abiertas. Las solicitudes ya iniciadas conservan su presupuesto original. La configuración de grupos no modifica los permisos de la biblioteca ni el consumo histórico.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Primero, inicie PD y TiKV. Especifique la dirección de PD mediante `--pd-endpoint-li` o el archivo de configuración. El servicio resuelve el espacio de claves a través de PD y se conecta a TiKV; al crear el espacio de claves por primera vez, es necesario activar `--auto-create-keyspace`.

Para detener el proceso, use `SIGTERM` o `SIGINT`: el servicio deja de aceptar nuevas conexiones y las conexiones inactivas se cierran tras recibir `FATAL 57P01`; las sesiones aún activas esperan como máximo `--shutdown-grace-ms` y, al excederse el tiempo, se revierten mediante un token de cancelación y se liberan los recursos.

`anydb_conn{state="active"|"idle"}` en `/metrics` se obtiene de cada `ServerStat` y refleja el número actual de sesiones y conexiones en espera, no el recuento de sentencias ejecutadas.

### Compilación para depuración

En el área de trabajo, las compilaciones de desarrollo y prueba de `anydb_srv` activan la optimización de nivel 1, conservando las aserciones de depuración y el desdoblamiento de excepciones. Esto reduce la tabla de desdoblamiento de pilas de la compilación de protocolo completo y evita superar el rango de desplazamiento del formato compacto de desdoblamiento de macOS.

Puede compilar el servidor con `cargo build -p anydb_srv --all-features --bin anydbd` y, a continuación, ejecutar `size -m target/debug/anydbd` para ver el tamaño de `__eh_frame`.

## Línea de comandos

- `--config <PATH>`: lee el archivo de configuración `.nt`.
- `--keyspace <NAME>`: nombre del keyspace de la API v2; el valor predeterminado es `anydb`.
- `--keyspace-id <24-BIT>`: identificador explícito del keyspace.
- `--auto-create-keyspace <true|false>`: crea el keyspace mediante la API v2 de PD si no existe; está activado por defecto y `false` explícito lo desactiva.
- `--worker-core-cnt <N>`: número de núcleos de trabajo para SQL; además, se asigna 1 núcleo Infra.
- `--pin-cpu-li <0,2,4>`: lista explícita de CPU a las que fijarse.
- `--default-org-timeout <MS>`: plantilla del período de creación para `CREATE ORG`; el valor predeterminado `0` indica que no hay límite.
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

La prioridad se establece de forma fija como: línea de comandos > archivo `.nt` > valor predeterminado integrado.

## Archivo de configuración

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

`autoid.max_entries` y `autoid.max_entry` son compatibles y equivalentes.

`default_org_timeout` solo afecta a la plantilla del período de creación cuando `CREATE ORG` no especifica explícitamente un límite; no es un límite estricto durante la ejecución.

## Escritura por lotes del consumo

`usage.flush_interval_ms` controla el intervalo entre escrituras en segundo plano del consumo en TiKV; el valor predeterminado es de 60 segundos. Las consultas verifican en tiempo real el límite de CPU según el grupo de cómputo. Ambas configuraciones son independientes.

La biblioteca de servicios agrega los nanosegundos de CPU de los hilos por número de usuario estable; los usuarios no reconocidos se muestran en una columna separada. El almacenamiento se calcula a partir del cambio neto local de cada proceso; cada minuto se comprueba si el incremento o decremento alcanza los 128 MB, y el saldo restante se envía a la hora UTC en punto. El directorio de organizaciones y la base de datos dedicada a la consulta del consumo no se conectan a la cola de facturación. Las estadísticas diagnósticas que el extremo administrativo muestra según el rol ya no se escriben en la biblioteca de facturación.

El mismo colector fusiona los incrementos de todas las organizaciones y comienza a cronometrar tras recibir el primero. Las consultas continuas no posponen el envío. En estado inactivo no se escribe el consumo de la base de datos; cada nodo de cada motor actualiza y envía el progreso solo a la hora en punto. Cuando los elementos pendientes alcanzan la mitad de la capacidad, se realiza una actualización explícita o se produce un apagado normal, se intenta el envío anticipado. Cada actualización se divide en bloques según el espacio de claves de destino; si falla, se reutiliza el número de lote para reintentar.

El servicio PostgreSQL de un único bucle de eventos recopila los incrementos junto con el latido cada 10 segundos y comprueba si han vencido. Con la configuración predeterminada, un incremento que acaba de perder el latido puede tardar unos 70 segundos en comenzar a escribirse. En un servicio multinúcleo, el colector se activa al recibir un incremento.

Al apagar un PostgreSQL multinúcleo, se espera a que los núcleos de trabajo terminen y reciban los incrementos restantes. Valkey espera a que el extremo de escritura se registre antes de que comience el escuchador de servicios y, en un apagado normal, espera como máximo 1 segundo para vaciar la cola. Si se supera el tiempo límite, aun así se intentará enviar los datos recibidos y se conservará el estado de informe faltante. Una salida anormal del proceso puede hacer que se pierdan incrementos no enviados. Reducir el intervalo disminuye la ventana de riesgo durante el funcionamiento normal, pero también aumenta el número de escrituras.

## Publicación del consumo por base de datos

Un backend de confianza llama a `server::ledger::publish_database` y le pasa el almacenamiento de consumo del espacio de claves de servicio, la conexión a la biblioteca de facturación, el acuse de recibo de apertura de la base de datos verificado por el directorio y `end_hour`. Cada base de datos es procesada por una tarea de publicación en orden cronológico. Las consultas ordinarias no se conectan a la biblioteca de facturación.

- `end_hour` es la hora límite que no se incluye en las estadísticas. El acumulado se realiza por mes natural UTC; el día 1 del mes siguiente a las 00:00 se utiliza para cerrar la cuenta del mes anterior.
- El progreso de los nodos se lee automáticamente desde instantáneas de TiKV del motor de servicio. Los nodos en registro, activos y con informe faltante participan en la verificación. Si la hora límite de la solicitud supera la hora de confirmación del nodo más lento, se rechaza la publicación. Utilice `TiKvUsageStore::source_progress` para investigar el problema. La programación automática en segundo plano y la corrección de informes faltantes aún están pendientes de integración.
- Los usuarios predeterminados conservan un valor cero incluso cuando están inactivos. El consumo no atribuido se muestra en una columna separada con el número de usuario cero. El resumen y los detalles de toda la base de datos provienen de la misma lectura, por lo que no pueden facturarse por duplicado. Si la publicación falla, primero se reintentará el mismo lote.

Ejecute `./app/admin/test.sh --ledger` en el directorio raíz del repositorio. Se requieren la imagen de prueba de Docker, `valkey-server` y `valkey-cli`. Puede usar `VALKEY_SERVER` para especificar la ruta del programa. El script inicia instancias temporales de TiKV y Valkey para verificar la repetición en dos nodos, la capacidad entre meses, el rechazo de informes omitidos y las consultas de solo lectura, y realiza la limpieza al finalizar. Si se especifica `ANYDB_TEST_PD`, se reutilizará un clúster de pruebas externo y se conservarán los datos de prueba contenidos en él.

## Verificación de la recuperación en segundo plano de Valkey

Ejecute `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` y verifique si las tareas acumuladas pueden vaciarse tras el reinicio, si se puede continuar inmediatamente tras alcanzar el límite por ronda y si se puede detener el escaneo en estado de inactividad. Los datos de pequeño alcance se eliminan clave por clave; los de gran alcance pueden recuperarse de forma agrupada. La prueba debe inspeccionar la cola de elementos pendientes de recuperación; no se puede inferir el número de tareas procesadas ni el uso de almacenamiento a partir del número de veces que se ha eliminado un segmento completo.

## Interfaz de administración

- `GET /healthz`: comprobación de disponibilidad que devuelve `ok`.
- `GET /livez`: comprobación de actividad que devuelve `ok`.
- `GET /metrics`: datos en formato de texto de Prometheus, que incluyen el número de conexiones, la latencia de TSO, el `slow_score` de TiKV, la latencia de CDC, la escritura de facturación, la degradación de paging/bucket, el análisis de bloqueos, los reintentos de Region y la latencia de replicación. El número de conexiones y el recuento de solicitudes provienen de contadores en tiempo real de los núcleos de trabajo y cambian inmediatamente tras la consulta.

Cada conexión a la interfaz de administración se procesa en una tarea independiente. La lectura del encabezado tiene un tiempo de espera y el número de conexiones concurrentes está limitado; los clientes lentos no bloquean `/metrics`, `/healthz` ni `/livez`.

## Red y kernel

El escuchador activa `SO_REUSEPORT` y `TCP_DEFER_ACCEPT`, y configura keep-alive y un `TCP_USER_TIMEOUT` de mejor esfuerzo para las conexiones. Solo depende del ajuste automático de sysctl mediante `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sin forzar `SO_RCVBUF`, para evitar desactivar el ajuste automático de la ventana de recepción.
