# anydb_cli

`anydb` es la entrada de línea de comandos unificada de anydb: tanto un cliente interactivo de PostgreSQL v3 implementado en Rust puro, como una herramienta de operaciones integral para inquilinos, bases de datos, roles, replicación y facturación. El nombre del binario es `anydb`, el nombre del crate es `anydb_cli` y, deliberadamente, no depende de `app/embed`, por lo que puede compilarse en paralelo con el motor embebido.

La capa de protocolo reutiliza directamente el enmarcado y la transmisión TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), los paquetes de inicio, SCRAM-SHA-256 y la codificación/descodificación de `RowDescription` y `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Los comandos de keyspace y de inspección acceden a través de la API HTTP v2 de PD; no se requiere iniciar el tiempo de ejecución del cliente TiKV.

## Características

- Tiempo de ejecución de `hio` de núcleo único: las conexiones, TLS y las peticiones HTTP de PD se completan en el núcleo actual, sin estado compartido entre hilos.
- `clap_args` se encarga del análisis de la línea de comandos y admite `--version` / `--help` automáticos; cada subcomando tiene su propia página de ayuda.
- `serde_nt` lee la configuración NestedText; la prioridad es fija: línea de comandos > variables de entorno > `.nt` > valores predeterminados.
- La autenticación admite cleartext, MD5 y SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` y `--no-tls` controlan la seguridad de la transmisión; `--no-tls` tiene la prioridad más alta.
- Los resultados se emiten de forma unificada como tablas alineadas, CSV o JSON; en JSON, los enteros, los decimales y los booleanos conservan su tipo nativo, y el resto se emite como cadenas.
- Cuando el servidor devuelve `42501`, el proceso finaliza con un código no cero e imprime un HINT accionable.

## Compilación y ejecución

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

También puede ejecutarse directamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opciones globales

| Opción | Descripción |
| --- | --- |
| `--host <HOST>` | Dirección de PostgreSQL / anydbd, predeterminada `127.0.0.1` |
| `--port <PORT>` | Puerto, predeterminado `5432` |
| `--user <USER>` | Rol de inicio de sesión; puede escribirse como `role@tenant` |
| `--password <PASSWORD>` | Contraseña; si no se proporciona, se lee `PGPASSWORD` |
| `--database <DATABASE>` | Base de datos destino |
| `--tenant <TENANT>` | Inquilino de sesión; tiene prioridad sobre el inquilino en `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefijo de keyspace de la API v2, predeterminado `anydb` |
| `--pd <PD>` | Dirección HTTP de PD, predeterminada `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Fuerza texto plano, ignora `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, predeterminado `table` |
| `--config <PATH>` | Lee el archivo de configuración `.nt` |

El `--keyspace-prefix` explícitamente proporcionado se envía como parámetro de inicio `keyspace` a anydbd y se usa simultáneamente por los subcomandos `keyspace` / `doctor` para acceder a la API v2 de PD.

La ruta de inicio de sesión se alinea con `pg/server`:

1. `--tenant` se transmite mediante el parámetro de inicio `tenant` y `options=-c tenant=...`.
2. `--user role@tenant` entrega el nombre de rol compuesto directamente al servidor para su resolución.
3. TLS SNI usa `--host`; cuando el certificado se sobreescribe según la convención `<tenant>.domain`, el servidor obtiene el inquilino a través de la etiqueta más a la izquierda.

## Archivo de configuración

Ejemplo de configuración NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` solo actúa como valor de respaldo de `statement_timeout` cuando `tenant create` / `tenant set-timeout` no proporciona explícitamente ningún parámetro de tiempo de espera. La CLI no impone ningún límite global duro; el límite final es el mínimo no cero de las cuatro capas: inquilino, base de datos, rol y sesión.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` es repetible. En modo interactivo, las sentencias terminan con `;`; `\q`, `quit`, `exit` para salir. `RowDescription` y `DataRow` se analizan directamente en la capa de protocolo; el modo de tabla recopila filas para calcular el ancho de columna; también se admiten CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` por defecto solo carga; si el inquilino no existe, se añade `--auto-create` para usar `POST /pd/api/v2/keyspaces`. `state` devuelve un código de salida no cero cuando el estado no es `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ejecuta `SET anydb.tenant` en la sesión actual; no se conserva tras la finalización del proceso; en los comandos siguientes, pase explícitamente `--tenant acme`.

Los parámetros de tiempo de espera admiten los sufijos `ms`, `s`, `m`, `h`, `d`, generando `CREATE TENANT ... WITH (...)` o `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Cuando `SET` supera el límite actual del inquilino o establece el límite interno del inquilino en `0`, el servidor devuelve `42501`; la CLI lo muestra tal cual y sugiere reducir el valor o contactar con `TenantAdmin`. `RESET` permite que las capas hijas vuelvan a heredar el límite del inquilino.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Los roles se almacenan en `SYS_META_ROLE` (tabla física 14), aislados por inquilino; un rol con el mismo nombre no es visible en otros inquilinos. `--conn-limit` y los límites de tiempo de espera también están sujetos al techo del inquilino.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realiza paginación con keyset según `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calcula de forma secuencial y en streaming un hash XOF determinista de 256 bits (`ihash`) por cada fila, con un uso de memoria de O(1). Cada bloque compara el número de filas y el hash; la primera discrepancia muestra el número de filas verificadas y devuelve un código de salida distinto de cero. `--sslmode` / `--no-tls` se aplican simultáneamente a ambos extremos.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Solo se consulta `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` y `pg_billing_usage_daily` en modo de solo lectura. Cuando el formato global es `table`, `export` cambia automáticamente a CSV; se puede usar `--format json` para exportar en JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Comprueba en secuencia la versión de PD, el estado del keyspace de la API v2, el número de Regiones, la lista de Stores (incluido `slow_score`, si PD lo proporciona) y la conectividad en texto plano del puerto de PostgreSQL, así como la respuesta a `SSLRequest`. Si falla la detección de PD, TiKV (número de Regiones o estado de los Stores) o PostgreSQL, o si el keyspace falta, no está habilitado, un Store está desconectado, tiene un marcador de tumba o `slow_score` supera 1, se devuelve un código de salida distinto de cero; no obstante, el diagnóstico completo se sigue mostrando.

## Notas sobre TLS

- `disable`: solo envía un `StartupMessage` en texto plano.
- `allow`: primero envía un `StartupMessage` en texto plano; si el servidor lo rechaza (p. ej., `28000`), vuelve a conectarse y actualiza a TLS mediante `SSLRequest`. Compatible con libpq.
- `prefer`: primero envía `SSLRequest`; si el servidor lo acepta, actualiza a TLS; si lo rechaza o el intercambio de claves falla, retrocede a texto plano.
- `require`: exige la actualización a TLS, pero no valida los certificados (semántica compatible con libpq).
- `verify-ca`: valida la cadena de certificados pero no el nombre de host; `verify-full`: valida tanto la cadena de certificados como el nombre de host. El certificado raíz se lee primero de `SSL_CERT_FILE`; de lo contrario, se exploran sucesivamente los bundles del sistema más habituales (rutas de Debian, RHEL, Alpine, etc.) y, finalmente, se recurre al directorio `SSL_CERT_DIR`.

## Casos límite conocidos

- `repl slot-status` muestra el LSN original de `pg_replication_slots`; la latencia de extremo a extremo de `pgoutput` y el `ResolvedTs` de TiKV requieren una conexión directa al tiempo de ejecución de TiKV/CDC, que esta CLI no establece.
- `doctor` informa sobre el estado de PD, el keyspace, el número total de Regiones, la salud de los Stores (incluido `slow_score` expuesto por PD) y la accesibilidad del puerto de PG; la distribución de Regiones por tabla y la detección de puntos críticos requieren interfaces estadísticas adicionales de PD.

## Pruebas

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura de las pruebas:

- Análisis de `clap_args`, prioridad de configuración de `serde_nt`, `--sslmode` / `--no-tls` y formateo de destinos con `role@tenant`.
- Generación de SQL, análisis de duraciones, formateo en JSON/CSV y lógica de particionado por bloques de hash.
- Servidor mock ligero de PG Wire implementado con el listener de `pg/net`: autenticación en texto plano y SCRAM-SHA-256, `shell -c`, validación literal del DDL de `billing current` y `tenant create`, y retransmisión de `42501`.
- Con `sslmode=allow`, una vez que el texto plano es rechazado con `28000`, se vuelve a conectar y se actualiza a TLS; tras un error de `hash_page`, la conexión sigue pudiendo reutilizarse.
- Se simulan los puntos finales de PD y PG para verificar que `doctor` devuelve un código de salida distinto de cero cuando un Store está desconectado o sobrecargado, cuando falta el número de Regiones, o cuando se rechaza el TLS obligatorio.
