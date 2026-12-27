# anydb_cli

`anydb` és el punt d'entrada unificat de la línia d'ordres d'anydb: és alhora un client interactiu escrit íntegrament en Rust per a PostgreSQL v3 i una eina d'operacions per a organitzacions, bases de dades, rols, replicació i facturació. El binari es diu `anydb`, el crate es diu `anydb_cli`, i s'evita deliberadament dependre de `app/embed` per poder compilar-lo en paral·lel amb el motor integrat.

La capa de protocol reutilitza directament el format de trames i el transport TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), així com la codificació i descodificació del paquet d'inici, SCRAM-SHA-256, `RowDescription` i `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Funcionalitats

- Amb el temps d'execució `hio` d'un sol nucli, tant les connexions com l'intercanvi TLS es gestionen al nucli actual, i no es comparteix estat entre fils.
- `clap_args` s’encarrega d’analitzar la línia d’ordres i ofereix automàticament `--version` / `--help`; cada subcomandament disposa d’una pàgina d’ajuda independent.
- `serde_nt` s’utilitza per llegir les configuracions NestedText; l’ordre de prioritat és fix: línia d’ordres > variables d’entorn > fitxer `.nt` > valors predeterminats.
- L’autenticació admet text pla, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` controlen la seguretat de la transmissió; `--no-tls` té la màxima prioritat.
- Els resultats s’emeten uniformement en format de taula alineada, CSV o JSON; en JSON, els nombres sencers, els nombres en coma flotant i els valors booleanes conserven els seus tipus natius, mentre que tots els altres valors s’emeten com a cadenes.
- Quan el servidor retorna `42501`, el procés finalitza amb un codi de sortida diferent de zero i imprimeix un missatge HINT operatiu.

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

- `--host <HOST>`: adreça de PostgreSQL / anydbd; per defecte, `127.0.0.1`
- `--port <PORT>`: port; per defecte, `5432`
- `--user <USER>`: rol d'inici de sessió; es pot escriure en la forma `role@org`
- `--password <PASSWORD>`: contrasenya; si no es proporciona, es llegeix de `PGPASSWORD`
- `--database <DATABASE>`: base de dades de destinació
- `--org <ORG>`: organització de la sessió; té prioritat sobre l'organització de `role@org`
- `--keyspace-prefix <PREFIX>`: prefix de l'espai de claus compartit per tots els motors; per defecte, `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: força l'ús de transport en text pla i ignora `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; per defecte, `table`
- `--config <PATH>`: llegeix el fitxer de configuració `.nt`

El `--keyspace-prefix` proporcionat explícitament es passa a anydbd com a paràmetre d'inici `keyspace`.

El ruteig d’inici de sessió es manté coherent amb `pg/server`:

1. `--org` es transmet mitjançant el paràmetre d’inici `org` i `options=-c org=...`.
2. `--user role@org` transmet directament el nom compost del rol al servidor perquè el resolgui.
3. L’SNI de TLS utilitza `--host`; quan el certificat cobreix la convenció `<org>.domain`, el servidor extreu l’org de l’etiqueta més a l’esquerra.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` només s’utilitza com a valor de reserva per a `statement_timeout` quan no s’especifica explícitament cap paràmetre de temps d’espera en `org create` / `org set-timeout`. La CLI no estableix cap límit màxim global; el límit efectiu és el valor no nul més petit entre els nivells d’organització, base de dades, rol i sessió.

## Subcomandes

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` es pot repetir. En mode interactiu, les instruccions acaben amb `;`, i `\q`, `quit` o `exit` tanquen la sessió. `RowDescription` i `DataRow` es resolen directament a la capa de protocol; el mode de taula recopila les files per calcular l’amplada de les columnes; també es donen suport els formats CSV / JSON.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` executa `SET anydb.org` en la sessió actual, però aquesta configuració no es conserva després que el procés finalitzi; els comandaments posteriors han de passar explícitament `--org acme`.

Els paràmetres de temps d’espera admeten els sufixos `ms`, `s`, `m`, `h` i `d`, i generen `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quan `SET` supera el límit de l’organització actual o es fixa el límit intern d’una organització en `0`, el servidor retorna `42501`; la CLI mostra l’error tal com és i recomana reduir el valor o contactar amb `OrgAdmin`. `RESET` fa que els subnivells tornin a heretar el límit de l’organització.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Els rols s’emmagatzemen a `SYS_META_ROLE` (taula física 14) i estan aïllats per organització; els rols amb el mateix nom no són visibles en altres organitzacions. Tant `--conn-limit` com els límits de temps d’espera estan subjectes als límits de l’organització.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` executa una paginació del conjunt de claus mitjançant `ORDER BY <pk>` (és a dir, `WHERE (pk...) > (last_pk...)`) i calcula per flux, línia per línia i amb una memòria O(1), un hash XOF determinista de 256 bits (`ihash`). Per cada bloc, compara el nombre de files i el hash; quan detecta la primera diferència, mostra el nombre de files verificades i retorna un codi de sortida diferent de zero. `--sslmode` / `--no-tls` s’apliquen a ambdós extrems.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultes de només lectura a `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. Quan el format global és `table`, `export` reverteix automàticament a CSV; utilitzeu `--format json` per exportar en JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Informa del prefix de l'espai de claus configurat i del motor seleccionat (`--engine`) i, quan `pg` està activat, comprova la connectivitat en text pla del port de PostgreSQL i la resposta a `SSLRequest`. Quan el valor de `--engine` és invàlid, la sonda de PostgreSQL falla o expira, o es rebutja el TLS exigit, retorna un codi de sortida diferent de zero; la sortida de diagnòstic completa es genera igualment.

## Notes sobre TLS

- `disable`: només envia el `StartupMessage` en text pla.
- `allow`: primer envia el `StartupMessage` en text pla; si el servidor el rebutja (per exemple, retorna `28000`), es torna a connectar i s'actualitza a TLS mitjançant `SSLRequest`. Coincideix amb el comportament de libpq.
- `prefer`: primer envia `SSLRequest`; si el servidor l'accepta, s'actualitza a TLS; si el rebutja o l'intercanvi falla, reverteix a una connexió en text pla.
- `require`: cal actualitzar a TLS, però no es verifiquen els certificats (coincident amb la semàntica de libpq).
- `verify-ca`: verifica la cadena de certificats, però no el nom d'amfitrió; `verify-full`: verifica tant la cadena de certificats com el nom d'amfitrió. Primer llegeix els certificats arrel des de `SSL_CERT_FILE`; si no se'n troba cap, prova successivament els paquets de certificats del sistema habituals (Debian, RHEL, Alpine i altres rutes) i, finalment, reverteix al directori `SSL_CERT_DIR`.

## Limitacions conegudes

- `repl slot-status` mostra l'LSN original de `pg_replication_slots`; la latència d'extrem a extrem entre `pgoutput` i el nivell d'aigua de replicació requereix consultar directament el temps d'execució de la replicació del servidor.
- `doctor` comprova l'abastabilitat dels nodes, la negociació TLS i la configuració dels interruptors del motor, però no proporciona informació sobre la distribució de fragments a nivell de taula.

## Proves

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Abast de les proves:

- Anàlisi de `clap_args`, prioritat de configuració de `serde_nt`, `--sslmode` / `--no-tls` i el format d'objectiu `role@org`.
- Generació de SQL, anàlisi de durades, formatació JSON/CSV i lògica de fragmentació per hash.
- Simulador lleuger de respostes PG Wire basat en l'escutador
- `sslmode=allow` es torna a connectar i passa a TLS quan una connexió en text pla és rebuda per l'error `28000`; fins i tot si es produeix un error de `hash_page`, la connexió es pot reutilitzar.
- Simula els punts finals TCP de PostgreSQL i `SSLRequest` per verificar si `doctor` retorna un codi de sortida diferent de zero quan el port no és accessible o es rebutja el TLS exigit.
