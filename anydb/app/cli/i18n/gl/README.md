# anydb_cli

`anydb` é a interface de liña de comandos unificada de anydb: é tanto un cliente interactivo escrito integramente en Rust para PostgreSQL v3 como unha ferramenta de operacións para xestionar organizacións, bases de datos, roles, replicación e facturación. O binario denomínase `anydb`, o crate denomínase `anydb_cli` e evítase deliberadamente depender de `app/embed` para permitir construír en paralelo co motor embebido.

A capa de protocolo reutiliza directamente o formato de tramas e a transmisión TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), así como a codificación e decodificación dos paquetes de inicio, SCRAM-SHA-256, `RowDescription` e `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Funcionalidades

- No tempo de execución `hio` dun único núcleo, tanto as conexións como o prego TLS fórmanse no núcleo corrente, sen compartir estado entre os distintos fíos.
- `clap_args` encárgase de analizar a liña de comandos e permite ofrecer automaticamente `--version` / `--help`; cada subcomando dispón da súa propia páxina de axuda.
- `serde_nt` utilízase para ler as configuracións NestedText; a orde de prioridade é fixa: liña de comandos > variables de contorno > ficheiro `.nt` > valores predeterminados.
- A autenticación admite texto plano, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controlan a seguridade da transmisión; `--no-tls` ten a máxima prioridade.
- Os resultados emítense de maneira unificada en formato de táboa aliñada, CSV ou JSON; en JSON, os enteiros, os números en coma flotante e os booleanos conservan os seus tipos nativos, mentres que todos os demais valores emítense como cadeas.
- Cando o servidor devolve `42501`, o proceso remata cun código de saída distinto de cero e mostra unha mensaxe HINT operativa.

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

- `--host <HOST>`: enderezo de PostgreSQL / anydbd; por defecto, `127.0.0.1`
- `--port <PORT>`: porto; por defecto, `5432`
- `--user <USER>`: role de inicio de sesión; pódese escribir na forma `role@org`
- `--password <PASSWORD>`: contrasinal; se non se proporciona, léese desde `PGPASSWORD`
- `--database <DATABASE>`: base de datos de destino
- `--org <ORG>`: organización da sesión; ten prioridade sobre a organización incluída en `role@org`
- `--keyspace-prefix <PREFIX>`: prefixo do espazo de claves compartido polos distintos motores; por defecto, `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca` ou `verify-full`
- `--no-tls`: forza o uso de transmisión en texto plano e ignora `sslmode`
- `--format <FORMAT>`: `table`, `json` ou `csv`; por defecto, `table`
- `--config <PATH>`: carga o ficheiro de configuración `.nt`

O `--keyspace-prefix` especificado explicitamente pásase a anydbd como parámetro de inicio `keyspace`.

A encamiñación do inicio de sesión mantense coherente con `pg/server`:

1. `--org` pásase mediante o parámetro de inicio `org` e `options=-c org=...`.
2. `--user role@org` transmite directamente o nome composto do role ao servidor para que o analice.
3. O SNI de TLS utiliza `--host`; cando o certificado cobre a convención `<org>.domain`, o servidor extrae a organización da etiqueta máis á esquerda.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` só se utiliza como valor alternativo para `statement_timeout` cando non se especifica explicitamente ningún parámetro de tempo de espera en `org create` / `org set-timeout`. A CLI non establece un límite máximo global e estrito; a restrición realmente efectiva é o valor non nulo máis pequeno entre os niveis de organización, base de datos, role e sesión.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` pode repetirse. No modo interactivo, as instrucións rematan con `;`, e `\q`, `quit` ou `exit` poden finalizar a sesión. `RowDescription` e `DataRow` analízanse directamente na capa de protocolo; o modo táboa recolle as filas para calcular as anchuras das columnas; tamén se admiten os formatos CSV / JSON.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` executa `SET anydb.org` na sesión corrente, pero esta configuración non se conserva tras rematar o proceso; os comandos posteriores deben pasar explicitamente `--org acme`.

Os parámetros de tempo de espera admiten os sufixos `ms`, `s`, `m`, `h` e `d`, e xeran `CREATE ORG ... WITH (...)` ou `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Cando `SET` supera o límite da organización corrente ou se establece en `0` un límite interno da organización, o servidor devolve `42501`; a CLI mostra o erro tal cal e recomenda reducir o valor ou contactar con `OrgAdmin`. `RESET` fai que os subniveis volvan herdar o límite da organización.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Os roles almacénanse en `SYS_META_ROLE` (táboa física 14) e illanse por organización; os roles co mesmo nome non son visibles noutras organizacións. `--conn-limit` e os límites de tempo de espera tamén están suxeitos aos límites da organización.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` executa a paginación do conxunto de claves mediante `ORDER BY <pk>` (é dicir, `WHERE (pk...) > (last_pk...)`), calculando en fluxo e con O(1) de memoria un hash XOF determinista de 256 bits (`ihash`). Compara o número de filas e o hash de cada bloque; ao detectar a primeira diferenza, mostra o número de filas verificadas e devolve un código de saída distinto de cero. `--sslmode` / `--no-tls` aplícanse a ambos os extremos.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas de só lectura sobre `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. Cando o formato global sexa `table`, `export` reverterá automaticamente a CSV; pódese exportar en JSON empregando `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Informa do prefixo do espazo de claves configurado e do motor seleccionado (`--engine`) e, cando se activa `pg`, comproba a conectividade en texto plano do porto de PostgreSQL e a resposta a `SSLRequest`. Se `--engine` ten un valor non válido, se a comprobación de PostgreSQL falla ou expira, ou se se rexeita o TLS solicitado, devolve un código de saída distinto de cero; con todo, xérase igualmente a saída diagnóstica completa.

## Notas relacionadas co TLS

- `disable`: só envía o `StartupMessage` en texto claro.
- `allow`: primeiro envía o `StartupMessage` en texto claro; se o servidor o rexeita (por exemplo, devolvendo `28000`), restablécese a conexión e actualízase a TLS mediante `SSLRequest`. Comporta-se igual que libpq.
- `prefer`: primeiro envía `SSLRequest`; se o servidor o acepta, actualízase a TLS; se o rexeita ou a negociación fallou, vólvese a unha conexión en texto claro.
- `require`: é obrigatorio actualizar a TLS, pero non se verifican os certificados (coherente coa semántica de libpq).
- `verify-ca`: verifica a cadea de certificados, pero non o nome do host; `verify-full`: verifica tanto a cadea de certificados como o nome do host. Primeiro léense os certificados raíz desde `SSL_CERT_FILE`; se non se atopan, inténtanse sucesivamente os paquetes de certificados do sistema máis habituais (Debian, RHEL, Alpine e outros camiños) e, por último, recórrese ao directorio `SSL_CERT_DIR`.

## Limitacións coñecidas

- `repl slot-status` mostra o LSN orixinal de `pg_replication_slots`; a latencia de extremo a extremo de `pgoutput` e do nivel de auga de replicación require consultar directamente o tempo de execución da replicación do servidor.
- `doctor` comproba a alcanzabilidade dos nodos, a negociación TLS e a configuración dos interruptores do motor, pero non proporciona información sobre a distribución das particións a nivel de táboa.

## Probas

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Ámbito de cobertura das probas:

- Análise de `clap_args`, prioridade de configuración de `serde_nt`, `--sslmode` / `--no-tls` e formato de destino `role@org`.
- Xeración de SQL, análise de duración, formateo en JSON/CSV e lóxica de fragmentación por hash.
- Simulador lixeiro de respostas PG Wire construído sobre o escoitador `pg/net`: admite autenticación en texto claro e SCRAM-SHA-256, `shell -c`, `billing current`, verificación por pasaxe transparente de DDL de `org create` e pasaxe transparente de `42501`.
- `sslmode=allow`: cando unha conexión en texto claro sexa rexeitada por un erro `28000`, restablécese a conexión e actualízase a TLS; a conexión pode reutilizarse mesmo se se produce un erro `hash_page`.
- Simula os puntos finais TCP de PostgreSQL e `SSLRequest` para comprobar se `doctor` devolve un código de saída distinto de cero cando o porto non é alcanzable ou se rexeita o TLS solicitado.
