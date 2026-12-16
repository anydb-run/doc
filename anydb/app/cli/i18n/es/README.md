# anydb_cli

`anydb` es el punto de entrada unificado en línea de comandos para anydb: es tanto un cliente interactivo en Rust puro para PostgreSQL v3 como una herramienta integral de operaciones para organizaciones, bases de datos, roles, replicación y facturación. El binario se llama `anydb`, el crate se llama `anydb_cli` y, deliberadamente, evita depender de `app/embed` para poder compilarse en paralelo con el motor embebido.

La capa de protocolo reutiliza directamente el enmarcado y el transporte TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), así como los paquetes de inicio, SCRAM-SHA-256, `RowDescription` y la codificación/decodificación de `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Los comandos de keyspace y de comprobación de estado se acceden a través de la API HTTP v2 de PD y no requieren iniciar el tiempo de ejecución del cliente de TiKV.

## Características

- En un tiempo de ejecución `hio` de un solo núcleo, las conexiones, el TLS y las solicitudes HTTP de PD se gestionan en el núcleo actual, sin estado compartido entre hilos.
- `clap_args` se encarga del análisis de la línea de comandos y admite automáticamente `--version` y `--help`; cada subcomando tiene su propia página de ayuda dedicada.
- `serde_nt` lee la configuración NestedText; el orden de prioridad es fijo: línea de comandos > variables de entorno > `.nt` > valores predeterminados.
- La autenticación admite texto plano, MD5 y SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` y `--no-tls` controlan la seguridad del transporte; `--no-tls` tiene la máxima prioridad.
- Los resultados se presentan uniformemente como tablas alineadas, CSV o JSON; en JSON, los enteros, los números de punto flotante y los booleanos conservan sus tipos nativos, mientras que todos los demás valores se emiten como cadenas.
- Cuando el servidor devuelve `42501`, el proceso finaliza con un código distinto de cero e imprime una HINT que indica los pasos a seguir.

## Compilación y ejecución

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

También puedes ejecutarlo directamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opciones globales

| Opción | Descripción |
| --- | --- |
| `--host <HOST>` | Dirección de PostgreSQL / anydbd, por defecto `127.0.0.1` |
| `--port <PORT>` | Puerto, por defecto `5432` |
| `--user <USER>` | Rol de inicio de sesión, que puede escribirse como `role@org` |
| `--password <PASSWORD>` | Contraseña; si no se proporciona, lee `PGPASSWORD` |
| `--database <DATABASE>` | Base de datos de destino |
| `--org <ORG>` | Organización de la sesión; tiene prioridad sobre la organización incluida en `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefijo del keyspace de la API v2, por defecto `anydb` |
| `--pd <PD>` | Dirección HTTP de PD, por defecto `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forzar texto plano, ignorando `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; por defecto `table` |
| `--config <PATH>` | Lee un archivo de configuración `.nt` |

Un `--keyspace-prefix` proporcionado explícitamente se envía a anydbd como el parámetro de inicio `keyspace` y, al mismo tiempo, es utilizado por los subcomandos `keyspace` / `doctor` para acceder a la API v2 de PD.

El enrutamiento de inicio de sesión se alinea con `pg/server`:

1. `--org` se pasa mediante el parámetro de inicio `org` y `options=-c org=...`.
2. `--user role@org` pasa el nombre compuesto del rol directamente al servidor para su resolución.
3. El SNI de TLS utiliza `--host`; cuando un certificado anula la convención `<org>.domain`, el servidor resuelve el org a partir de la etiqueta más a la izquierda.

## Archivos de configuración

Ejemplo de configuración de NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` sirve como valor de respaldo para `statement_timeout` solo cuando no se especifican explícitamente parámetros de tiempo de espera en `org create` / `org set-timeout`. La CLI no impone un límite máximo global; el límite efectivo es el valor no nulo más pequeño entre las capas de org, base de datos, rol y sesión.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` es repetible. En modo interactivo, las sentencias terminan con `;`, y `\q`, `quit` o `exit` finalizan la sesión. `RowDescription` y `DataRow` son analizados directamente por la capa del protocolo; el modo tabla recopila las filas para calcular los anchos de las columnas; también se admiten CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` realiza una carga únicamente por defecto; si el keyspace no existe, añada `--auto-create` para emitir una solicitud `POST /pd/api/v2/keyspaces`. `state` devuelve un código de salida distinto de cero cuando el estado no es `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ejecuta `SET anydb.org` en la sesión actual y no persiste tras finalizar el proceso; los comandos posteriores deben pasar explícitamente `--org acme`.

Los parámetros de tiempo de espera admiten los sufijos `ms`, `s`, `m`, `h` y `d`, y generan `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Cuando `SET` supera el límite actual de la organización o establece un límite intraorganización en `0`, el servidor devuelve `42501`; la CLI lo muestra tal cual y sugiere reducir el valor o contactar al `OrgAdmin`. `RESET` hace que la capa hija vuelva a heredar el límite de la organización.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Los roles se almacenan en `SYS_META_ROLE` (tabla física 14) y están aislados por organización; un rol con el mismo nombre no es visible en otras organizaciones. `--conn-limit` y los límites de tiempo de espera también están restringidos por el techo de la organización.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realiza una paginación por conjunto de claves mediante `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calculando de forma continua, fila por fila, con memoria O(1) un hash XOF determinista de 256 bits (`ihash`). Cada bloque compara el número de filas y el hash; la primera discrepancia muestra la cantidad de filas verificadas y devuelve un código de salida distinto de cero. `--sslmode` / `--no-tls` se aplican simultáneamente a ambos extremos.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas de solo lectura contra `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` y `pg_billing_usage_daily`. `export` recurre automáticamente a CSV cuando el formato global es `table`; use `--format json` para exportar como JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Comprueba secuencialmente la versión de PD, el estado del keyspace de la API v2, el número de regiones, la lista de almacenes (incluido `slow_score` si lo proporciona PD) y la conectividad en texto plano, además de la respuesta a `SSLRequest` en el puerto de PostgreSQL. Se devuelve un código de salida distinto de cero cuando fallan las comprobaciones de PD, TiKV (número de regiones o estado de los almacenes) o PostgreSQL, o cuando un keyspace falta o está desactivado, un almacén está desconectado o eliminado, o `slow_score` supera 1; aun así, se genera la salida diagnóstica completa.

## Notas sobre TLS

- `disable`: Envía únicamente un `StartupMessage` en texto plano.
- `allow`: Envía primero un `StartupMessage` en texto plano; si el servidor lo rechaza (p. ej., con `28000`), se vuelve a conectar y actualiza a TLS mediante `SSLRequest`. Coherente con libpq.
- `prefer`: Envía primero `SSLRequest`; actualiza a TLS si el servidor lo acepta y vuelve al texto plano si se rechaza o si el intercambio de claves falla.
- `require`: La actualización a TLS es obligatoria, pero no se valida el certificado (coherente con la semántica de libpq).
- `verify-ca`: Valida la cadena de certificados, pero no el nombre de host; `verify-full`: valida tanto la cadena como el nombre de host. El certificado raíz se lee primero desde `SSL_CERT_FILE`; de lo contrario, se comprueban sucesivamente los almacenes comunes del sistema (Debian, RHEL, Alpine y otras rutas) y, finalmente, se recurre al directorio `SSL_CERT_DIR`.

## Limitaciones conocidas

- `repl slot-status` muestra el LSN sin procesar de `pg_replication_slots`; la latencia de extremo a extremo para `pgoutput` y `ResolvedTs` de TiKV requiere una conexión directa al entorno de ejecución de TiKV/CDC, que esta CLI no establece.
- `doctor` informa sobre PD, el keyspace, el número total de regiones, el estado de los almacenes (incluido `slow_score` expuesto por PD) y la accesibilidad del puerto de PG; la distribución de regiones por tabla y la detección de puntos críticos requieren interfaces adicionales de estadísticas de PD.

## Pruebas

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura de pruebas:

- Análisis de `clap_args`, prioridad de configuración de `serde_nt`, `--sslmode` / `--no-tls` y formato de destino `role@org`.
- Generación de SQL, análisis de duraciones, formato JSON/CSV y lógica de fragmentación por hash.
- Un respondidor ligero de PG Wire basado en un escuchador de `pg/net`: autenticación en texto claro y SCRAM-SHA-256, `shell -c`, validación de paso de DDL de `billing current` y `org create`, y paso transparente de `42501`.
- `sslmode=allow` se vuelve a conectar y actualiza a TLS después de que el texto plano sea rechazado con `28000`; la conexión sigue siendo reutilizable tras un error de `hash_page`.
- Simula los endpoints PD y PG para verificar que `doctor` devuelva un código de salida distinto de cero cuando un Store está fuera de línea o sobrecargado, cuando falta el recuento de regiones o cuando se rechaza el TLS requerido.
