# anydb_cli

`anydb` es el punto de entrada unificado de línea de comandos de anydb: es tanto un cliente interactivo en Rust puro para PostgreSQL v3 como una herramienta de operaciones para organizaciones, bases de datos, roles, replicación y facturación. El binario se denomina `anydb`, el crate se llama `anydb_cli` y se evita deliberadamente depender de `app/embed` para poder compilarlo en paralelo con el motor embebido.

La capa de protocolo reutiliza directamente el formato de tramas y el transporte TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), así como la codificación/decodificación del paquete de inicio, SCRAM-SHA-256, `RowDescription` y `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Características

- En un entorno de ejecución `hio` de un solo núcleo, tanto las conexiones como el handshake TLS se procesan en el núcleo actual, sin compartir estado entre hilos.
- `clap_args` se encarga del análisis de la línea de comandos y proporciona automáticamente `--version` / `--help`; cada subcomando cuenta con una página de ayuda independiente.
- `serde_nt` se utiliza para leer la configuración NestedText; la prioridad es fija: línea de comandos > variables de entorno > archivo `.nt` > valores predeterminados.
- La autenticación admite texto plano, MD5 y SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` y `--no-tls` controlan la seguridad de la transmisión; `--no-tls` tiene la prioridad más alta.
- Los resultados se emiten de forma uniforme en formato de tabla alineada, CSV o JSON; en JSON, los enteros, números de punto flotante y valores booleanos conservan su tipo nativo, mientras que todos los demás valores se emiten como cadenas.
- Cualquier vez que el servidor devuelve `42501`, el proceso finaliza con un código de salida no nulo e imprime un HINT accionable.

## Compilación y ejecución

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

También se puede ejecutar directamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opciones globales

- `--host <HOST>`: dirección de PostgreSQL / anydbd; por defecto, `127.0.0.1`
- `--port <PORT>`: puerto; por defecto, `5432`
- `--user <USER>`: rol de inicio de sesión; puede especificarse como `role@org`
- `--password <PASSWORD>`: contraseña; si no se proporciona, se lee desde `PGPASSWORD`
- `--database <DATABASE>`: base de datos de destino
- `--org <ORG>`: organización de la sesión; tiene prioridad sobre la organización de `role@org`
- `--keyspace-prefix <PREFIX>`: prefijo del espacio de claves compartido por todos los motores; por defecto, `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: fuerza el uso de transporte en texto plano e ignora `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; por defecto, `table`
- `--config <PATH>`: lee el archivo de configuración `.nt`

El `--keyspace-prefix` especificado explícitamente se pasa a anydbd como argumento de inicio `keyspace`.

La ruta de inicio de sesión es consistente con `pg/server`:

1. `--org` se transmite mediante el parámetro de inicio `org` y `options=-c org=...`.
2. `--user role@org` transmite el nombre de rol compuesto directamente al servidor para su resolución.
3. TLS SNI utiliza `--host`; cuando el certificado cubre la convención `<org>.domain`, el servidor extrae la organización desde la etiqueta más a la izquierda.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` solo actúa como valor de respaldo para `statement_timeout` cuando no se especifica explícitamente un parámetro de tiempo de espera en `org create` / `org set-timeout`. La CLI no establece un límite global duro; el límite efectivo es el valor no nulo más pequeño entre los niveles de organización, base de datos, rol y sesión.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` puede usarse repetidamente. En modo interactivo, las sentencias terminan con `;`, y `\q`, `quit` o `exit` pueden finalizar la sesión. `RowDescription` y `DataRow` son analizados directamente por la capa de protocolo; el modo de tabla recopila filas para calcular el ancho de columnas; los formatos CSV / JSON también son compatibles.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ejecuta `SET anydb.org` en la sesión actual, pero esa configuración no se conserva tras la finalización del proceso; los comandos posteriores deben pasar `--org acme` explícitamente.

Los parámetros de tiempo de espera admiten los sufijos `ms`, `s`, `m`, `h` y `d`, generando `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Cualquier vez que `SET` exceda el límite actual de la organización o el límite interno se establezca en `0`, el servidor devuelve `42501`; la CLI muestra el error tal cual y sugiere reducir el valor o contactar con `OrgAdmin`. `RESET` hace que los niveles inferiores vuelvan a heredar el límite de la organización.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Los roles se almacenan en `SYS_META_ROLE` (tabla física 14) y están aislados por organización; los roles con el mismo nombre no son visibles en otras organizaciones. `--conn-limit` y los límites de tiempo de espera también están sujetos a los límites de la organización.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realiza la paginación por clave mediante `ORDER BY <pk>` (es decir, `WHERE (pk...) > (last_pk...)`), calculando en flujo y con memoria O(1) un hash XOF determinista de 256 bits (`ihash`) fila por fila. Cada bloque compara el recuento de filas y los valores de hash; al detectar la primera discrepancia, imprime el número de filas verificadas y devuelve un código de salida no nulo. `--sslmode` / `--no-tls` se aplican simultáneamente a ambos extremos.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas de solo lectura a `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` y `pg_billing_usage_daily`. Cuando el formato global es `table`, `export` recurre automáticamente a CSV; use `--format json` para exportar a JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Informa del prefijo de espacio de claves configurado y del motor seleccionado (`--engine`), y cuando `pg` está habilitado comprueba la conectividad en texto plano del puerto de PostgreSQL y la respuesta a `SSLRequest`. Devuelve un código de salida distinto de cero cuando el valor de `--engine` no es válido, la detección de PostgreSQL falla o agota el tiempo de espera, o se rechaza el TLS solicitado; aun así, se sigue generando la salida de diagnóstico completa.

## Notas sobre TLS

- `disable`: solo se envía el `StartupMessage` en texto plano.
- `allow`: primero se envía el `StartupMessage` en texto plano; si el servidor lo rechaza (por ejemplo, devuelve `28000`), se reconecta y actualiza a TLS mediante `SSLRequest`. Comportamiento idéntico al de libpq.
- `prefer`: primero se envía `SSLRequest`; si el servidor lo acepta, se actualiza a TLS; si se rechaza o falla el handshake, se vuelve a la conexión en texto plano.
- `require`: es obligatorio actualizar a TLS, pero no se verifica el certificado (semántica idéntica a libpq).
- `verify-ca`: verifica la cadena de certificados, pero no el nombre de host; `verify-full`: verifica tanto la cadena de certificados como el nombre de host. Primero se lee el certificado raíz desde `SSL_CERT_FILE`; si no se encuentra, se prueban sucesivamente los paquetes de certificados del sistema habituales (Debian, RHEL, Alpine y otras rutas) y, por último, se recurre al directorio `SSL_CERT_DIR`.

## Limitaciones conocidas

- `repl slot-status` muestra el LSN original de `pg_replication_slots`; la latencia de extremo a extremo de `pgoutput` y de la marca de agua de replicación requiere consultar directamente el entorno de ejecución de replicación del servidor.
- `doctor` comprueba la alcanzabilidad de los nodos, la negociación TLS y la configuración de los interruptores de motor, pero no proporciona información sobre la distribución de fragmentos a nivel de tabla.

## Pruebas

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura de pruebas:

- Análisis de `clap_args`, prioridad de configuración de `serde_nt`, `--sslmode` / `--no-tls` y el formato de destino `role@org`.
- Generación de SQL, análisis de duraciones, formato JSON/CSV y lógica de fragmentación por hash.
- Simulador ligero de respuestas PG Wire basado en el listener `pg/net`: admite autenticación en texto plano y SCRAM-SHA-256, `shell -c`, `billing current`, verificación de reenvío de DDL de `org create` y reenvío de `42501`.
- `sslmode=allow` se reconecta y actualiza a TLS cuando la conexión en texto plano se rechaza con el error `28000`; la conexión se puede reutilizar incluso si se produce un error `hash_page`.
- Simula los puntos finales TCP de PostgreSQL y `SSLRequest` para verificar si `doctor` devuelve un código de salida distinto de cero cuando el puerto no es alcanzable o se rechaza el TLS solicitado.
