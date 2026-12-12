# anydb_cli

`anydb` és el punt d'entrada unificat de la línia d'ordres d'anydb: tant un client interactiu de PostgreSQL v3 implementat íntegrament en Rust com una eina tot-en-un per a la gestió de locataris, bases de dades, rols, replicació i facturació. El binari es diu `anydb`, el crate es diu `anydb_cli` i, deliberadament, no depèn d'`app/embed`, de manera que es pot compilar en paral·lel amb el motor integrat.

La capa de protocol reutilitza directament el desglossament en trames i la transmissió TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), així com els paquets d'inicialització, SCRAM-SHA-256 i la codificació/descodificació de `RowDescription` i `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Els comandaments de keyspace i d'inspecció s'accedeixen mitjançant l'API HTTP v2 de PD, sense necessitat d'iniciar l'entorn d'execució del client de TiKV.

## Característiques

- L'entorn d'execució `hio` d'un sol nucli processa les connexions, TLS i les sol·licituds HTTP de PD íntegrament al nucli actual, sense compartir estat entre fils.
- `clap_args` s'encarrega de l'anàlisi de la línia d'ordres i admet automàticament `--version` / `--help`; cada subcomandament té la seva pròpia pàgina d'ajuda.
- `serde_nt` llegeix la configuració NestedText; la prioritat és fixa: línia d'ordres > variables d'entorn > `.nt` > valors predeterminats.
- L'autenticació admet text pla, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` controlen la seguretat de la transmissió; `--no-tls` té la màxima prioritat.
- Els resultats s'emeten uniformement en forma de taula alineada, CSV o JSON; en JSON, els nombres sencers, els nombres en coma flotant i els valors booleanes conserven els seus tipus nadius, mentre que la resta s'emeten com a cadenes de text.
- Quan el servidor retorna `42501`, el procés finalitza amb un codi de sortida diferent de zero i mostra un HINT operatiu.

## Compilació i execució

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

També es pot executar directament:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcions globals

| Opció | Descripció |
| --- | --- |
| `--host <HOST>` | Adreça de PostgreSQL / anydbd; per defecte, `127.0.0.1` |
| `--port <PORT>` | Port; per defecte, `5432` |
| `--user <USER>` | Rol d'inici de sessió; es pot escriure com `role@tenant` |
| `--password <PASSWORD>` | Contrasenya; si no s'indica, llegeix `PGPASSWORD` |
| `--database <DATABASE>` | Base de dades de destinació |
| `--tenant <TENANT>` | Locatari de la sessió; té prioritat sobre el locatari de `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefix del keyspace de l'API v2; per defecte, `anydb` |
| `--pd <PD>` | Adreça HTTP de PD; per defecte, `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Força text pla i ignora `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; per defecte, `table` |
| `--config <PATH>` | Llegeix el fitxer de configuració `.nt` |

El `--keyspace-prefix` indicat explícitament s'envia a anydbd com el paràmetre d'inicialització `keyspace` i, alhora, queda disponible per als subcomandaments `keyspace` / `doctor` per accedir a l'API v2 de PD.

L'enrutejament d'inici de sessió s'alinea amb `pg/server`:

1. `--tenant` es transmet mitjançant el paràmetre d'inicialització `tenant` i `options=-c tenant=...`.
2. `--user role@tenant` lliura directament el nom de rol compost al servidor perquè el resolgui.
3. L'SNI de TLS utilitza `--host`; quan el certificat sobreescriu el nom segons la convenció `<tenant>.domain`, el servidor obté el locatari a partir de l'etiqueta més a l'esquerra.

## Fitxer de configuració

Exemple de configuració NestedText:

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

`default_tenant_timeout` només s'utilitza com a valor de reserva per a `statement_timeout` quan en `tenant create` / `tenant set-timeout` no s'indica explícitament cap paràmetre de temps d'espera. La CLI no imposa cap límit superior global fix; el límit final és el valor no nul més petit entre les quatre capes: locatari, base de dades, rol i sessió.

## Subcomandaments

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` es pot repetir. En mode interactiu, les instruccions es tanquen amb `;` i es surt amb `\q`, `quit` o `exit`. `RowDescription` i `DataRow` es parsegen directament a la capa de protocol; el mode taula recull les files per calcular l'amplada de les columnes, i CSV / JSON també ho admeten.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Per defecte, `load` només carrega; si falta, s'afegeix `--auto-create` i s'executa `POST /pd/api/v2/keyspaces`. `state` retorna un codi de sortida diferent de zero si l'estat no és `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` executa `SET anydb.tenant` en la sessió actual, però el canvi no es conserva quan el procés finalitza; als comandaments posteriors, cal indicar explícitament `--tenant acme`.

Els paràmetres de temps d'espera admeten els sufixos `ms`, `s`, `m`, `h`, `d` i generen `CREATE TENANT ... WITH (...)` o `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quan `SET` supera el límit del locatari actual o estableix el límit intern del locatari en `0`, el servidor retorna `42501`; la CLI ho mostra tal qual i recomana reduir el valor o contactar amb `TenantAdmin`. `RESET` fa que les capes inferiors tornin a heretar el límit del locatari.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Els rols s'emmagatzemen a `SYS_META_ROLE` (taula física 14) i estan aïllats per locatari; els rols amb el mateix nom no són visibles en altres locataris. Tant `--conn-limit` com els límits de temps d'espera també estan subjectes al sostre del locatari.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realitza paginació per keyset mitjançant `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calcula fil a fil i en flux un hash XOF determinista de 256 bits (`ihash`), amb una ocupació de memòria d'O(1). Per cada bloc, es comparen el nombre de files i el hash; la primera diferència mostra el nombre de files verificades i retorna un codi de sortida diferent de zero. `--sslmode` / `--no-tls` s'apliquen simultàniament a ambdós extrems.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultes de només lectura a `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. Quan el format global és `table`, `export` canvia automàticament a CSV; es pot utilitzar `--format json` per exportar en JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Comprova successivament la versió de PD, l'estat del keyspace de l'API v2, el nombre de regions, la llista de stores (inclòs `slow_score`, si PD el proporciona) i la connectivitat en clar del port de PostgreSQL, així com la resposta a `SSLRequest`. Si fallen les comprovacions de PD, TiKV (nombre de regions o estat de les stores) o PostgreSQL, o bé si el keyspace falta, no està habilitat, una store està desconnectada, és una tomba o `slow_score` supera 1, es retorna un codi de sortida diferent de zero; tot i així, el resultat del diagnòstic es mostra íntegrament.

## Notes sobre TLS

- `disable`: només envia el `StartupMessage` en clar.
- `allow`: primer envia el `StartupMessage` en clar; si el servidor el rebutja (per exemple, amb `28000`), es torna a connectar i s'actualitza la connexió a TLS mitjançant `SSLRequest`. És compatible amb libpq.
- `prefer`: primer envia `SSLRequest`; si el servidor l'accepta, s'actualitza la connexió a TLS; si el rebutja o el protocol d'acord falla, es torna al mode en clar.
- `require`: cal actualitzar obligatòriament a TLS, però no es verifiquen els certificats (semàntica compatible amb libpq).
- `verify-ca`: verifica la cadena de certificats, però no el nom d'amfitrió; `verify-full`: verifica tant la cadena de certificats com el nom d'amfitrió. Per al certificat d'arrel, es llegeix primer `SSL_CERT_FILE` i, si no es troba, es busquen successivament els paquets de certificats habituals del sistema (rutes de Debian, RHEL, Alpine, etc.); finalment, es recorre al directori `SSL_CERT_DIR`.

## Limitacions conegudes

- `repl slot-status` mostra el LSN original de `pg_replication_slots`; per mesurar la latència de cap a cap de `pgoutput` i el `ResolvedTs` de TiKV cal connectar directament a l'entorn d'execució de TiKV/CDC, però aquest CLI no estableix aquesta connexió.
- `doctor` proporciona informació sobre PD, el keyspace, el nombre total de regions, la salut de les stores (inclòs `slow_score` exposat per PD) i l'accessibilitat del port de PG; per obtenir la distribució de regions i els punts calents de cada taula calen interfícies estadístiques addicionals de PD.

## Proves

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura de les proves:

- Anàlisi de `clap_args`, prioritat de configuració de `serde_nt`, formatació de `--sslmode` / `--no-tls` i de l'objectiu `role@tenant`.
- Generació de SQL, anàlisi de durades, formatació en JSON/CSV i lògica de particionament per blocs dels hashes.
- Servidor simulat lleuger de resposta PG Wire construït amb el monitor `pg/net`: autenticació en clar i SCRAM-SHA-256, `shell -c`, verificació literal de `billing current` i del DDL de `tenant create`, així com reenviament transparent del `42501`.
- Amb `sslmode=allow`, després que el mode en clar sigui rebutjat amb `28000`, es torna a connectar i s'actualitza la connexió a TLS; si `hash_page` genera un error, la connexió es pot reutilitzar.
- Es simulen els punts finals de PD i PG per comprovar que `doctor` retorna un codi de sortida diferent de zero quan una store està desconnectada o sobrecarregada, quan falta el nombre de regions requerit o quan es rebutja el TLS obligatori.
