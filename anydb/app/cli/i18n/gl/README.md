# anydb_cli

`anydb` é a entrada unificada de liña de comandos de anydb: é á vez un cliente interactivo de PostgreSQL v3 implementado integramente en Rust e unha ferramenta integral de xestión para inquilinos, bases de datos, roles, replicación e facturación. O binario chámase `anydb`, o crate chámase `anydb_cli` e, deliberadamente, non depende de `app/embed`, polo que pode compilarse en paralelo co motor embebido.

A capa de protocolo reutiliza directamente a fragmentación e a transmisión TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), xunto co paquete de inicio, SCRAM-SHA-256 e a codificación/decodificación de `RowDescription` e `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). As operacións de keyspace e os comandos de inspección accédese a través da API HTTP v2 de PD, sen necesidade de iniciar o tempo de execución do cliente de TiKV.

## Características

- O tempo de execución `hio` de núcleo único executa as conexións, TLS e as solicitudes HTTP de PD no núcleo actual, sen estado compartido entre fíos.
- `clap_args` encárgase da análise da liña de comandos e admite `--version` / `--help` automático; cada subcomando ten a súa propia páxina de axuda.
- `serde_nt` lê a configuración NestedText; a prioridade é fixa: liña de comandos > variables de contorno > `.nt` > valores predeterminados.
- A autenticación admite cleartext, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controlan a seguridade da transmisión; `--no-tls` ten a máxima prioridade.
- Os resultados publícanse de forma unificada en táboa aliñada, CSV ou JSON; no JSON, os enteiros, os flotantes e os booleanos conservan os seus tipos nativos, mentres que o resto publícase como cadea.
- Cando o servidor devolve `42501`, o proceso sae cun código distinto de cero e imprime un HINT accionable.

## Compilación e execución

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Tamén se pode executar directamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcións globais

| Opción | Descrición |
| --- | --- |
| `--host <HOST>` | Enderezo de PostgreSQL / anydbd; por defecto, `127.0.0.1` |
| `--port <PORT>` | Porto; por defecto, `5432` |
| `--user <USER>` | Role de inicio de sesión; pódese escribir como `role@tenant` |
| `--password <PASSWORD>` | Contraseña; se non se indica, léese desde `PGPASSWORD` |
| `--database <DATABASE>` | Base de datos obxectivo |
| `--tenant <TENANT>` | Inquilino da sesión; ten prioridade sobre o inquilino de `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefixo do keyspace da API v2; por defecto, `anydb` |
| `--pd <PD>` | Enderezo HTTP de PD; por defecto, `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forza texto claro e ignora `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; por defecto, `table` |
| `--config <PATH>` | Lê o ficheiro de configuración `.nt` |

O `--keyspace-prefix` especificado explicitamente envíase a anydbd como parámetro de inicio `keyspace` e, ao mesmo tempo, permítelles aos subcomandos `keyspace` / `doctor` acceder á API v2 de PD.

A encamiñación de inicio de sesión alíñase con `pg/server`:

1. `--tenant` pásase mediante o parámetro de inicio `tenant` e `options=-c tenant=...`.
2. `--user role@tenant` entrega directamente o nome de role composto ao servidor para que o resolva.
3. O SNI de TLS usa `--host`; cando os certificados se sobreescriben segundo a convención `<tenant>.domain`, o servidor obtén o inquilino a partir da etiqueta máis á esquerda.

## Ficheiros de configuración

Exemplo de configuración NestedText:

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

`default_tenant_timeout` só actúa como valor de respaldo para `statement_timeout` cando `tenant create` / `tenant set-timeout` non especifica explicitamente ningún parámetro de tempo de espera. A CLI non impón ningún límite global máximo; o límite final determínase como o menor valor distinto de cero entre as catro capas: inquilino, base de datos, role e sesión.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` pódese repetir. No modo interactivo, as instrucións remátanse con `;`, e `\q`, `quit` ou `exit` saen. `RowDescription` e `DataRow` analízanse directamente na capa de protocolo; o modo táboa recolle as filas para calcular o ancho das columnas; CSV / JSON tamén o admiten.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` só carga por defecto; se falta, engádese `--auto-create` para executar `POST /pd/api/v2/keyspaces`. `state` devolve un código de saída distinto de cero cando o estado non é `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` executa `SET anydb.tenant` na sesión actual; o cambio non se conserva tras pechar o proceso; para os comandos seguintes, indíquese explicitamente `--tenant acme`.

Os parámetros de tempo de espera admiten os sufixos `ms`, `s`, `m`, `h` e `d`, e xeran `CREATE TENANT ... WITH (...)` ou `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Cando `SET` supera o límite do inquilino actual ou establece o límite interno do inquilino en `0`, o servidor devolve `42501`; a CLI móstrao tal cal e indica reducir o valor ou contactar con `TenantAdmin`. `RESET` fai que as capas inferiores volvan herdar o límite do inquilino.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Os roles almacénanse en `SYS_META_ROLE` (táboa física 14) e illanse por inquilino; os roles co mesmo nome non son visibles noutros inquilinos. `--conn-limit` e os límites de tempo de espera tamén están suxeitos ao tope do inquilino.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realiza unha paginación por conxunto de claves segundo `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calcula en fluxo e liña por liña un hash XOF determinista de 256 bits (`ihash`), cun consumo de memoria O(1). Compara o número de filas e o hash de cada bloque; ante a primeira discrepancia, mostra o número de filas xa verificadas e retorna un código de saída distinto de cero. `--sslmode` / `--no-tls` aplícanse simultaneamente a ambos os extremos.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas de só lectura a `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. Cando o formato global é `table`, `export` cambia automaticamente a CSV; pódese usar `--format json` para exportar en JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Comproba sucesivamente a versión de PD, o estado do keyspace da API v2, o número de rexións, a lista de almacéns (incluído `slow_score`, se PD o proporciona) e a conectividade en texto claro do porto de PostgreSQL, así como a resposta a `SSLRequest`. Retorna un código de saída distinto de cero se falla a detección de PD, TiKV (número de rexións ou estado dos almacéns) ou PostgreSQL, ou se o keyspace falta, non está activado, un almacén está desconectado, é unha lápida ou `slow_score` supera 1; con todo, o diagnóstico completo segue mostrándose.

## Notas sobre TLS

- `disable`: envía unicamente o `StartupMessage` en texto claro.
- `allow`: envía primeiro o `StartupMessage` en texto claro; se o servidor o rexeita (por exemplo, con `28000`), volve conectarse e actualiza a TLS mediante `SSLRequest`. Comportamento compatible con libpq.
- `prefer`: envía primeiro `SSLRequest`; se o servidor o acepta, actualiza a TLS; se o rexeita ou a negociación falla, volve ao texto claro.
- `require`: require a actualización a TLS, pero non valida os certificados (semántica compatible con libpq).
- `verify-ca`: valida a cadea de certificados, pero non o nome de host; `verify-full`: valida tanto a cadea de certificados como o nome de host. Para o certificado raíz, léese primeiro `SSL_CERT_FILE` e, se non está dispoñible, compróbanse sucesivamente os paquetes de confianza habituais do sistema (rutas de Debian, RHEL, Alpine, etc.); finalmente, recórrese ao directorio `SSL_CERT_DIR`.

## Limitacións coñecidas

- `repl slot-status` mostra o LSN orixinal de `pg_replication_slots`; a latencia de extremo a extremo de `pgoutput` e o `ResolvedTs` de TiKV requiren unha conexión directa ao tempo de execución de TiKV/CDC, que este CLI non establece.
- `doctor` informa sobre PD, o keyspace, o número total de rexións, a saúde dos almacéns (incluído `slow_score` exposto por PD) e a alcanzabilidade do porto de PG; a distribución das rexións por táboa e a identificación de puntos críticos requiren interfaces estatísticas adicionais de PD.

## Probas

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura das probas:

- Análise de `clap_args`, prioridade de configuración de `serde_nt`, formateo de `--sslmode` / `--no-tls` e de obxectivos do tipo `role@tenant`.
- Xeración de SQL, análise de duración, formateo JSON/CSV e lóxica de partición de hashes por bloques.
- Responder leve de PG Wire simulado mediante o escoitador de `pg/net`: autenticación en texto claro e SCRAM-SHA-256, `shell -c`, verificación literal de `billing current` e do DDL de `tenant create`, así como retransmisión de `42501`.
- `sslmode=allow` volve conectarse e actualiza a TLS despois de que a conexión en texto claro sexa rexeitada con `28000`; a conexión aínda se pode reutilizar se se produce un erro en `hash_page`.
- Simulación dos puntos finais de PD e PG para comprobar que `doctor` retorna un código de saída distinto de cero cando un almacén está desconectado ou sobrecargado, falta o número de rexións necesario ou se rexeita a TLS obrigatoria.
