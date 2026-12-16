# anydb_cli

`anydb` és el punt d'entrada unificat per a la línia d'ordres d'anydb: alhora és un client interactiu escrit íntegrament en Rust per a PostgreSQL v3 i una eina integral d'operacions per a organitzacions, bases de dades, rols, replicació i facturació. El binari s'anomena `anydb`, el paquet es diu `anydb_cli` i evita expressament dependre de `app/embed` per tal que es pugui compilar en paral·lel amb el motor integrat.

La capa de protocol reutilitza directament la delimitació de paquets i el transport TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), així com els paquets d'inici, SCRAM-SHA-256, `RowDescription` i la codificació/descodificació de `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Els comandaments relacionats amb l'espai de claus i les comprovacions d'estat s'accedeixen mitjançant l'API HTTP v2 de PD i no requereixen iniciar l'entorn d'execució del client de TiKV.

## Funcionalitats

- En un entorn d'execució `hio` d'un únic nucli, les connexions, el TLS i les sol·licituds HTTP de PD es gestionen tots en el nucli actual, sense cap estat compartit entre fils.
- `clap_args` gestiona l'anàlisi de la línia d'ordres i admet automàticament `--version` / `--help`; cada subcomandament té la seva pròpia pàgina d'ajuda dedicada.
- `serde_nt` llegeix la configuració NestedText; l'ordre de prioritat fix és: línia d'ordres > variables d'entorn > `.nt` > valors predeterminats.
- L'autenticació admet text en clar, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` controlen la seguretat del transport; `--no-tls` té la màxima prioritat.
- Els resultats es mostren uniformement com a taules alineades, CSV o JSON; en format JSON, els nombres sencers, els nombres de coma flotant i els valors booleanes conserven els seus tipus natius, mentre que tots els altres valors s'emeten com a cadenes.
- Quan el servidor retorna `42501`, el procés finalitza amb un codi diferent de zero i mostra un AVÍS amb instruccions per resoldre el problema.

## Compilació i execució

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

També el podeu executar directament:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcions globals

| Opció | Descripció |
| --- | --- |
| `--host <HOST>` | Adreça de PostgreSQL / anydbd; per defecte, `127.0.0.1` |
| `--port <PORT>` | Port; per defecte, `5432` |
| `--user <USER>` | Rol d'inici de sessió, que es pot escriure com `role@org` |
| `--password <PASSWORD>` | Contrasenya; si no es proporciona, llegeix `PGPASSWORD` |
| `--database <DATABASE>` | Base de dades de destinació |
| `--org <ORG>` | Organització de la sessió; té prioritat sobre l'organització inclosa a `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefix de l'espai de claus de l'API v2; per defecte, `anydb` |
| `--pd <PD>` | Adreça HTTP de PD; per defecte, `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Força l'ús de text en clar, ignorant `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; per defecte, `table` |
| `--config <PATH>` | Llegeix un fitxer de configuració `.nt` |

Un `--keyspace-prefix` proporcionat explícitament s'envia a anydbd com a paràmetre d'inici `keyspace` i, alhora, s'utilitza pels subcomandes `keyspace` / `doctor` per accedir a l'API v2 de PD.

El ruteig d'inici de sessió s'alinea amb `pg/server`:

1. `--org` es transmet mitjançant el paràmetre d'inici `org` i `options=-c org=...`.
2. `--user role@org` transmet el nom compost del rol directament al servidor perquè el resolgui.
3. El SNI de TLS utilitza `--host`; quan un certificat substitueix la convenció `<org>.domain`, el servidor resol l'org a partir de l'etiqueta més a l'esquerra.

## Fitxers de configuració

Exemple de configuració en NestedText:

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

`default_org_timeout` serveix com a valor de reserva per a `statement_timeout` només quan no s'especifiquen explícitament paràmetres de temps d'espera en `org create` / `org set-timeout`. La CLI no imposa cap límit màxim global; el límit efectiu és el valor no nul més petit entre les capes d'org, base de dades, rol i sessió.

## Subcomandes

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` es pot repetir. En mode interactiu, les instruccions finalitzen amb `;`, i `\q`, `quit` o `exit` tanquen la sessió. `RowDescription` i `DataRow` s'analitzen directament per la capa del protocol; el mode taula recull les files per calcular l'amplada de les columnes; també es donen suport CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` realitza per defecte només una càrrega; si el keyspace no existeix, afegiu `--auto-create` per emetre una sol·licitud `POST /pd/api/v2/keyspaces`. `state` retorna un codi de sortida diferent de zero quan l'estat no és `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` executa `SET anydb.org` a la sessió actual i no persisteix després que el procés finalitzi; les comandes posteriors han de passar explícitament `--org acme`.

Els paràmetres de temps d'espera admeten els sufixos `ms`, `s`, `m`, `h` i `d`, i generen `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quan `SET` supera el límit actual de l'org o estableix un límit intra-org a `0`, el servidor retorna `42501`; la CLI el mostra tal qual i suggereix reduir el valor o contactar amb `OrgAdmin`. `RESET` fa que la capa filla torni a heretar el límit de l'org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Els rols s'emmagatzemen a `SYS_META_ROLE` (taula física 14) i estan aïllats per org; un rol amb el mateix nom és invisible en altres orgs. El `--conn-limit` i els límits de temps d'espera també estan restringits pel sostre de l'org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realitza una paginació per conjunts de claus mitjançant `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calculant un flux de hash XOF determinista de 256 bits (`ihash`) fila per fila de manera contínua, amb memòria O(1). Cada bloc compara el nombre de files i el hash; la primera discrepància mostra el nombre de files verificades i retorna un codi de sortida diferent de zero. `--sslmode` / `--no-tls` s'apliquen simultàniament a ambdós extrems.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultes de només lectura contra `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. `export` torna automàticament a CSV quan el format global és `table`; utilitzeu `--format json` per exportar en JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Comprova seqüencialment la versió de PD, l'estat del keyspace de l'API v2, el nombre de regions, la llista d'emmagatzematges (incloent-hi `slow_score` si PD el proporciona) i la connectivitat en text pla, així com la resposta a `SSLRequest` al port de PostgreSQL. Es retorna un codi de sortida diferent de zero quan fallin les comprovacions de PD, TiKV (nombre de regions o estat dels emmagatzematges) o PostgreSQL, o quan un keyspace falta o estigui deshabilitat, un emmagatzematge estigui fora de línia o eliminat, o `slow_score` superi 1; tot i així, es genera la sortida diagnòstica completa.

## Notes sobre TLS

- `disable`: Només envia un `StartupMessage` en text pla.
- `allow`: Primer envia un `StartupMessage` en text pla; si el servidor el rebutja (per exemple, amb `28000`), es torna a connectar i actualitza la connexió a TLS mitjançant `SSLRequest`. Coherent amb libpq.
- `prefer`: Primer envia `SSLRequest`; actualitza la connexió a TLS si el servidor l'accepta i retrocedeix al text pla si el rebutja o si el protocol d'apretó de mans falla.
- `require`: La actualització a TLS és obligatòria, però el certificat no es valida (coherent amb la semàntica de libpq).
- `verify-ca`: Valida la cadena de certificats, però no el nom d'hoste; `verify-full`: valida tant la cadena com el nom d'hoste. Primer es llegeix el certificat arrel des de `SSL_CERT_FILE`; si no es troba, es comproven seqüencialment els paquets de certificats habituals del sistema (Debian, RHEL, Alpine i altres rutes) i, finalment, es recorre al directori `SSL_CERT_DIR`.

## Limitacions conegudes

- `repl slot-status` mostra el LSN brut de `pg_replication_slots`; la latència de cap a cap de `pgoutput` i `ResolvedTs` de TiKV requereixen una connexió directa al temps d'execució de TiKV/CDC, que aquesta CLI no estableix.
- `doctor` informa sobre PD, el keyspace, el nombre total de regions, l'estat de salut dels emmagatzematges (incloent-hi `slow_score` exposat per PD) i l'accessibilitat del port de PG; la distribució de regions per taula i la detecció de punts calents requereixen interfícies addicionals d'estadístiques de PD.

## Proves

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura de les proves:

- Parseig de `clap_args`, prioritat de configuració de `serde_nt`, `--sslmode` / `--no-tls` i formatatge de destinacions de tipus `role@org`.
- Generació de SQL, parseig de durades, formatatge JSON/CSV i lògica de fragmentació per hash.
- Un responent lleuger de simulació de PG Wire basat en un oient `pg/net`: autenticació en text pla i SCRAM-SHA-256, `shell -c`, validació de pas a través de DDL com `billing current` i `org create`, i pas a través de `42501`.
- `sslmode=allow` es torna a connectar i actualitza la connexió a TLS després que el text pla sigui rebutjat amb `28000`; la connexió continua sent reutilitzable després d'un error de `hash_page`.
- Simula els punts finals PD i PG per verificar que `doctor` retorna un codi de sortida diferent de zero quan un Store està fora de línia o sobrecarregat, falta el recompte de regions o es rebutja el TLS requerit.
