# anydb_cli

`anydb` é o punto de entrada unificado de liña de comandos para anydb: é tanto un cliente interactivo en Rust puro para PostgreSQL v3 como unha ferramenta integral de administración para organizacións, bases de datos, roles, replicación e facturación. O binario denomínase `anydb`, a caixa denomínase `anydb_cli` e evita deliberadamente depender de `app/embed` para poder compilarse en paralelo co motor integrado.

A capa de protocolo reutiliza directamente a estrutura de paquetes e o transporte TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), así como os paquetes de inicio, SCRAM-SHA-256, `RowDescription` e a codificación/decodificación de `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Os comandos de espazo de claves e comprobación de estado acceden mediante a API HTTP v2 de PD e non requiren iniciar o tempo de execución do cliente TiKV.

## Funcionalidades

- Nun tempo de execución `hio` dun único núcleo, as conexións, TLS e as solicitudes HTTP de PD xestiónanse todas no núcleo actual, sen estado compartido entre fíos.
- `clap_args` xestiona o análise da liña de comandos e admite automaticamente `--version` / `--help`; cada subcomando ten a súa propia páxina de axuda dedicada.
- `serde_nt` le a configuración NestedText; a prioridade establécese como liña de comandos > variables de contorno > `.nt` > valores predeterminados.
- A autenticación admite texto sen cifrar, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controlan a seguridade do transporte; `--no-tls` ten a máxima prioridade.
- Os resultados emítense uniformemente como táboas aliñadas, CSV ou JSON; en JSON, os enteiros, os números de punto flotante e os booleanos conservan os seus tipos nativos, mentres que todos os demais valores emítense como cadeas.
- Cando o servidor devolve `42501`, o proceso sae cun código distinto de cero e imprime unha HINT procesable.

## Compilación e execución

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Tamén podes executalo directamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcións globais

| Opción | Descrición |
| --- | --- |
| `--host <HOST>` | Enderezo de PostgreSQL / anydbd, predeterminado `127.0.0.1` |
| `--port <PORT>` | Porto, predeterminado `5432` |
| `--user <USER>` | Role de inicio de sesión, que se pode escribir como `role@org` |
| `--password <PASSWORD>` | Contraseña; se non se proporciona, le `PGPASSWORD` |
| `--database <DATABASE>` | Base de datos de destino |
| `--org <ORG>` | Organización da sesión; ten precedencia sobre a organización de `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefixo do espazo de claves da API v2, predeterminado `anydb` |
| `--pd <PD>` | Enderezo HTTP de PD, predeterminado `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forzar texto plano, ignorando `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; por defecto `table` |
| `--config <PATH>` | Lê un ficheiro de configuración `.nt` |

Un `--keyspace-prefix` proporcionado explicitamente envíase a anydbd como o parámetro de inicialización `keyspace` e, ao mesmo tempo, é empregado polos subcomandos `keyspace` / `doctor` para acceder á API v2 de PD.

O enrutamento de inicio de sesión está aliñado con `pg/server`:

1. `--org` pásase mediante o parámetro de inicialización `org` e `options=-c org=...`.
2. `--user role@org` pasa directamente o nome composto do rol ao servidor para a súa resolución.
3. O SNI de TLS emprega `--host`; cando un certificado substitúe a convención `<org>.domain`, o servidor resolve a organización a partir da etiqueta máis á esquerda.

## Ficheiros de configuración

Exemplo de configuración con NestedText:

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

`default_org_timeout` serve como valor de reserva para `statement_timeout` unicamente cando non se especifican explicitamente parámetros de tempo de espera en `org create` / `org set-timeout`. A CLI non impón ningún límite máximo global; o límite efectivo é o valor non nulo máis pequeno entre as capas de organización, base de datos, rol e sesión.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` pode repetirse. No modo interactivo, as instrucións rematan con `;`, e `\q`, `quit` ou `exit` finalizan a sesión. `RowDescription` e `DataRow` son analizados directamente pola capa do protocolo; o modo de táboa recolle as filas para calcular as anchuras das columnas; tamén se admiten CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` realiza por defecto unicamente unha carga; se o keyspace non existe, engada `--auto-create` para emitir unha solicitude `POST /pd/api/v2/keyspaces`. `state` devolve un código de saída distinto de cero cando o estado non é `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` executa `SET anydb.org` na sesión actual e non persiste despois de que finalice o proceso; os comandos posteriores deben pasar explicitamente `--org acme`.

Os parámetros de tempo de espera admiten os sufixos `ms`, `s`, `m`, `h` e `d`, xerando `CREATE ORG ... WITH (...)` ou `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Cando `SET` supera o límite actual da organización ou establece un límite intranorganización en `0`, o servidor devolve `42501`; o CLI amósao tal como está e suxire baixar o valor ou contactar con `OrgAdmin`. `RESET` fai que a capa subordinada reherde o límite da organización.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Os rols guárdanse en `SYS_META_ROLE` (táboa física 14) e están illados por organización; un rol co mesmo nome é invisíbel en outras organizacións. `--conn-limit` e os límites de tempo de espera tamén están condicionados polo tope da organización.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realiza unha paginación por conxunto de chaves mediante `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calculando un hash XOF determinista de 256 bits (`ihash`) de forma secuencial fila a fila con memoria O(1). Cada bloque compara o número de filas e o hash; a primeira discrepancia amosa o número de filas verificadas e devolve un código de saída non nulo. `--sslmode` / `--no-tls` aplícanse simultaneamente a ambos os extremos.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas de só lectura sobre `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. `export` cambia automaticamente a CSV cando o formato global é `table`; use `--format json` para exportar en JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Comproba secuencialmente a versión de PD, o estado do keyspace da API v2, o número de rexións, a lista de almacéns (incluído `slow_score` se PD o fornece) e a conectividade en texto plano, así como a resposta a `SSLRequest` no porto de PostgreSQL. Devólvese un código de saída distinto de cero cando fallan as probas de PD, TiKV (número de rexións ou estado dos almacéns) ou PostgreSQL, ou cando falta ou está desactivado un keyspace, un almacén está fóra de liña ou eliminado, ou `slow_score` supera 1; con todo, prodúcese a saída diagnóstica completa.

## Notas sobre TLS

- `disable`: Envía unicamente un `StartupMessage` en texto plano.
- `allow`: Envía primeiro un `StartupMessage` en texto plano; se o servidor o rexeita (por exemplo, `28000`), reconéctase e actualiza a conexión a TLS mediante `SSLRequest`. Coherente con libpq.
- `prefer`: Envía primeiro `SSLRequest`; actualiza a conexión a TLS se o servidor a acepta e volve ao texto plano se se rexeita ou falla o intercambio.
- `require`: A actualización a TLS é obrigatoria, pero non se valida o certificado (coherente coa semántica de libpq).
- `verify-ca`: Valida a cadea de certificados, pero non o nome de host; `verify-full`: valida tanto a cadea como o nome de host. O certificado raíz léese primeiro desde `SSL_CERT_FILE`; en caso contrario, compróbanse sucesivamente os repositorios habituais do sistema (Debian, RHEL, Alpine e outros camiños) e, finalmente, recórrese ao directorio `SSL_CERT_DIR`.

## Limitacións coñecidas

- `repl slot-status` mostra o LSN en bruto procedente de `pg_replication_slots`; a latencia de extremo a extremo de `pgoutput` e `ResolvedTs` de TiKV require unha conexión directa ao tempo de execución de TiKV/CDC, que esta CLI non establece.
- `doctor` informa sobre PD, o keyspace, o número total de rexións, o estado dos almacéns (incluído o `slow_score` exposto por PD) e a alcanzabilidade do porto de PG; a distribución das rexións por táboa e a detección de puntos críticos requiren interfaces adicionais de estatísticas de PD.

## Probas

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura das probas:

- Análise de `clap_args`, prioridade da configuración de `serde_nt`, `--sslmode` / `--no-tls` e formatación do obxectivo `role@org`.
- Xeración de SQL, análise de duración, formatación JSON/CSV e lóxica de fragmentación por hashes.
- Un respondedor lixeiro de proba de PG Wire baseado nun escoitador `pg/net`: autenticación en texto claro e SCRAM-SHA-256, `shell -c`, validación de paso de DDL de `billing current` e `org create`, e paso transparente de `42501`.
- `sslmode=allow` reconéctase e actualiza a conexión a TLS despois de que o texto plano sexa rexeitado con `28000`; a conexión segue sendo reutilizable tras un erro de `hash_page`.
- Simula os puntos finais PD e PG para verificar que `doctor` devolve un código de saída distinto de cero cando unha Store está desconectada ou sobrecargada, falta o número de rexións ou se rexeita o TLS requirido.
