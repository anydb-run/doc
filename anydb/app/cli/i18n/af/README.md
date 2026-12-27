# anydb_cli

`anydb` is die eenvormige opdragreëlintreepunt vir anydb: dit is sowel ’n suiwer Rust-interaktiewe kliënt vir PostgreSQL v3 as ’n bedryfsinstrument vir organisasies, databasisse, rolle, replikasie en fakturering. Die binêre lêer heet `anydb`, die crate heet `anydb_cli`, en `app/embed` word doelbewus vermy sodat dit parallel met die ingeboude enjin gebou kan word.

Die protokolvlak hergebruik direk die raamformaat en TLS-oordrag uit [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), asook die aanvangspakket, SCRAM-SHA-256, en die kodeer-/dekodeerlogika vir `RowDescription` en `DataRow` uit [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Kenmerke

- Onder die enkelkern-`hio`-tydloper word sowel verbindings as TLS-onderhandelings op die huidige kern afgehandel, en geen status word tussen draadredes gedeel nie.
- `clap_args` behandel opdragreëling-ontleding en ondersteun die outomatiese verskaffing van `--version` / `--help`; elke subopdrag het sy eie hulpbladsy.
- `serde_nt` word gebruik om NestedText-konfigurasies te lees; die prioriteitsvolgorde is vas: opdragreëling > omgewingsvariabele > `.nt`-lêer > verstekwaardes.
- Otentikasie ondersteun klarteks, MD5 en SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` en `--no-tls` word gebruik om oordragveiligheid te beheer; `--no-tls` het die hoogste prioriteit.
- Resultate word eenvormig as ’n uitgelynde tabel, CSV of JSON uitgevoer; in JSON behou heelgetalle, dryfpuntgetalle en booleaanse waardes hul oorspronklike tipes, terwyl alle ander waardes as stringe uitgevoer word.
- Wanneer die bediener `42501` teruggee, beëindig die proses met ’n nie-nul-uitkode en druk ’n uitvoerbare HINT-opmerking af.

## Bou en uitvoer

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

U kan dit ook direk uitvoer:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale opsies

- `--host <HOST>`: PostgreSQL-/anydbd-adres, met `127.0.0.1` as verstek
- `--port <PORT>`: poort, met `5432` as verstek
- `--user <USER>`: aanmeldingsrol; kan in die vorm `role@org` geskryf word
- `--password <PASSWORD>`: wagwoord; indien nie verskaf nie, word `PGPASSWORD` gelees
- `--database <DATABASE>`: teikendatabasis
- `--org <ORG>`: sessie-organisasie; dit het hoër prioriteit as die organisasie in `role@org`
- `--keyspace-prefix <PREFIX>`: sleutelruimtevoorvoegsel wat deur alle enjins gedeel word, met `anydb` as verstek
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: dwing klartoordrag af en ignoreer `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; met `table` as verstek
- `--config <PATH>`: lees die `.nt`-konfigurasie lêer

’n Eksplisiet verskafte `--keyspace-prefix` word as die `keyspace`-aanvangsparameter aan anydbd deurgegee.

Inlogroete bly konsekwent met `pg/server`:

1. `--org` word deur die `org`-aanvangsparameter en `options=-c org=...` deurgegee.
2. `--user role@org` stuur die saamgestelde rolnaam direk na die bediener vir ontleding.
3. TLS SNI gebruik `--host`; wanneer die sertifikaat die `<org>.domain`-konvensie oordra, ontleed die bediener die org uit die heel linksste etiket.

## Konfigurasiebestande

Voorbeeld van ’n NestedText-konfigurasie:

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

`default_org_timeout` dien slegs as ’n terugvalwaarde vir `statement_timeout` wanneer geen tydperkparameter eksplisiet in `org create` / `org set-timeout` aangedui word nie. Die CLI stel geen globale harde maksimum nie; die werklik geldende beperking is die kleinste nie-nulwaarde oor die organisasie-, databasis-, rol- en sessienivelle heen.

## Subopdragte

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan herhaaldelik gebruik word. In interaktiewe modus eindig stellings met `;`, en `\q`, `quit` of `exit` beëindig die sessie. `RowDescription` en `DataRow` word direk deur die protokolvlak ontleed; tabelmodus versamel rye om kolombreedtes te bereken; CSV- en JSON-formate word ook ondersteun.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` voer `SET anydb.org` in die huidige sessie uit, maar hierdie instelling word nie ná die proses se beëindiging behou nie; daaropvolgende opdragte moet `--org acme` eksplisiet deurgee.

Tydperkparameters ondersteun die agtervoegsels `ms`, `s`, `m`, `h` en `d`, en genereer `CREATE ORG ... WITH (...)` of `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wanneer `SET` die huidige organisasie-limiet oorskry, of wanneer die interne organisasie-limiet op `0` gestel word, gee die bediener `42501` terug; die CLI vertoon die fout soos dit is en beveel aan dat die waarde verlaag word of dat `OrgAdmin` gekontak word. `RESET` laat subnivelle die organisasie-limiet weer oorerf.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolle word in `SYS_META_ROLE` (fisiese tabel 14) gestoor en volgens organisasie geïsoleer; rolle met dieselfde naam is in ander organisasies onsigbaar. `--conn-limit` en tydperklimiete word eweneens deur organisasie-limiete beperk.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` voer sleutelruimte-bladsyverdeling uit via `ORDER BY <pk>` (dit wil sê `WHERE (pk...) > (last_pk...)`) en bereken met O(1)-geheue ’n 256-bis deterministiese XOF-hase (`ihash`) ry vir ry in stroomvorm. Elke blok vergelyk die aantal rye en hase; wanneer die eerste verskil ontdek word, word die aantal gevalideerde rye uitgevoer en ’n nie-nul-uitkode teruggee. `--sslmode` / `--no-tls` word op albei eindes toegepas.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Slegs-lees-vraestelle na `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` en `pg_billing_usage_daily`. Wanneer die globale formaat `table` is, val `export` outomaties terug na CSV; gebruik `--format json` om na JSON te eksporteer.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Rapporteer die gekonfigureerde sleutelruimtevoorvoegsel en die gekose enjin (`--engine`), en wanneer `pg` ingeskakel is, toets die klartoegang tot die PostgreSQL-poort en die `SSLRequest`-antwoord. Indien `--engine` ongeldig is, PostgreSQL-opsporing misluk of tyd oorskry, of TLS vereis word maar geweier word, word ’n nie-nul-afsluitingskode teruggegee; die volledige diagnose-uitvoer word steeds gegenereer.

## TLS-verwante opmerkings

- `disable`: Stuur slegs die klarteks-`StartupMessage`.
- `allow`: Stuur eers die klarteks-`StartupMessage`; indien die bediener dit weier (byvoorbeeld deur `28000` terug te gee), maak die verbinding weer oop en skakel na TLS via `SSLRequest`. Ooreenstem met libpq se gedrag.
- `prefer`: Stuur eers `SSLRequest`; indien die bediener dit aanvaar, skakel na TLS, en indien dit geweier word of die handdruk misluk, val terug na 'n klarteksverbinding.
- `require`: TLS-opgradering is verplig, maar sertifikaate word nie geverifieer nie (semantiek ooreenstem met libpq).
- `verify-ca`: Verifieer die sertifikaatketting, maar nie die gasheernaam nie; `verify-full`: Verifieer sowel die sertifikaatketting as die gasheernaam. Lees eers die wortelsertifikaat uit `SSL_CERT_FILE`; indien dit nie gevind word nie, probeer die algemene stelselsertifikaatpakkette (Debian, RHEL, Alpine en ander paaie) een vir een, en val uiteindelik terug na die `SSL_CERT_DIR`-gids.

## Bekende beperkings

- `repl slot-status` gee die ru LSN uit `pg_replication_slots` terug; die end-tot-end-vertraging van `pgoutput` en die replikasiewaterlyn moet direk deur die bediener se replikasie-uitvoeringstoestande opgevra word.
- `doctor` toets nodetoegang, TLS-onderhandeling en die konfigurasie van enjin-aan/af-skakelaars, maar verskaf nie inligting oor die verspreiding van tafels oor skyfies nie.

## Toetse

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Toetsdekking:

- `clap_args`-ontleding, `serde_nt`-konfigurasieprioriteit, `--sslmode` / `--no-tls` asook die `role@org`-doel formaat.
- SQL-generering, tydsduur-ontleding, JSON/CSV-formatering en hash-blok-logika.
- 'n Lig PG Wire-simulasie-antwoorder gebou op die `pg/net`-luisteraar: ondersteun klarteks- en SCRAM-SHA-256-autentifikasie, `shell -c`, `billing current`, DDL-deurvoer-verifikasie vir `org create` asook die deurvoer van `42501`.
- `sslmode=allow` maak die verbinding weer oop en skakel na TLS nadat die klarteksverbinding weens 'n `28000`-fout geweier is; selfs indien 'n `hash_page`-fout voorkom, kan die verbinding steeds hergebruik word.
- Simuleer PostgreSQL se TCP- en `SSLRequest`-eindpunte om te verifieer of `doctor` ’n nie-nul-afsluitingskode teruggee wanneer die poort onbereikbaar is of die vereiste TLS geweier word.
