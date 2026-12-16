# anydb_cli

`anydb` is die verenigde opdragreël-intrapunt vir anydb: dit is sowel 'n suiwer-Rust-interaktiewe kliënt vir PostgreSQL v3 as 'n alles-in-een-bedryfsinstrument vir organisasies, databasisse, rolle, replikasie en fakturering. Die binêre lêer heet `anydb`, die crate heet `anydb_cli`, en dit vermy doelbewus 'n afhanklikheid van `app/embed` sodat dit parallel met die ingebedde enjin gebou kan word.

Die protokolvlak hergebruik direk die raamwerk en TLS-transport van [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), asook die opstartpakkette, SCRAM-SHA-256, `RowDescription` en `DataRow`-kodeer-/ontkodering van [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- en gesondheidskontrole-opdragte word via die PD HTTP API v2 toeganklik gemaak en vereis nie dat die TiKV-kliënt-looptyd begin word nie.

## Kenmerke

- Op 'n enkelkern-`hio`-looptyd word verbindings, TLS en PD HTTP-versoeke op die huidige kern hanteer, sonder gedeelde toestand tussen draadjies.
- `clap_args` hanteer opdragreël-parsing en ondersteun outomatiese `--version` / `--help`; elke subopdrag het sy eie toegewyde hulpbladsy.
- `serde_nt` lees NestedText-konfigurasie; die prioriteit is vasgestel as opdragreël > omgewingsvariabele > `.nt` > verstekke.
- Ontsluiting ondersteun klaarteks, MD5 en SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` en `--no-tls` beheer transportbeveiliging; `--no-tls` het die hoogste prioriteit.
- Resultate word eenvormig as uitgelynde tabelle, CSV of JSON uitgevoer; in JSON behou heelgetalle, dryfpuntgetalle en booleanse waardes hul inheemse tipes, terwyl alle ander waardes as stringe uitgevoer word.
- Wanneer `42501` deur die bediener teruggegee word, sluit die proses met 'n nie-nul-afsluitkode en druk 'n uitvoerbare HINT af.

## Bou en uitvoer

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Jy kan dit ook direk uitvoer:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale opsies

| Opsie | Beskrywing |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adres, verstek `127.0.0.1` |
| `--port <PORT>` | Poort, verstek `5432` |
| `--user <USER>` | Aanmeldingsrol, wat as `role@org` geskryf kan word |
| `--password <PASSWORD>` | Wagwoord; indien nie verskaf nie, word `PGPASSWORD` gelees |
| `--database <DATABASE>` | Teikendatabasis |
| `--org <ORG>` | Sessie-organisasie; het voorkeur bo die organisasie in `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2-keyspacevooraansel, verstek `anydb` |
| `--pd <PD>` | PD HTTP-adres, verstek `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Dwing klarteks af en ignoreer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; verstek `table` |
| `--config <PATH>` | Lees ’n `.nt`-konfigurasiebestand |

’n Eksplisiet opgegewe `--keyspace-prefix` word na anydbd as die `keyspace`-opstartparameter gestuur en word terselfdertyd deur die `keyspace` / `doctor`-subopdragte gebruik om toegang tot die PD API v2 te verkry.

Inlogroete is op `pg/server` afgestem:

1. `--org` word via die `org`-opstartparameter en `options=-c org=...` oorgedra.
2. `--user role@org` dra die saamgestelde rolnaam direk na die bediener oor vir ontleding.
3. TLS SNI gebruik `--host`; wanneer ’n sertifikaat die `<org>.domain`-konvensie oorskry, bepaal die bediener die org uit die linkerkantste etiket.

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
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` dien slegs as ’n terugval vir `statement_timeout` wanneer geen tydperkparameters eksplisiet in `org create` / `org set-timeout` opgegewe word nie. Die CLI stel geen globale harde limiet nie; die effektiewe limiet is die kleinste nie-nulwaarde oor die org-, databasis-, rol- en sessielaag.

## Subopdragte

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` is herhaalbaar. In interaktiewe modus eindig stellings op `;`, en `\q`, `quit`, of `exit` beëindig die sessie. `RowDescription` en `DataRow` word direk deur die protokol laag ontlei; tabelmodus versamel rye om kolombreedtes te bereken; CSV / JSON word ook ondersteun.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` voer verstek slegs ’n laai uit; as die keyspace ontbreek, voeg `--auto-create` by om ’n `POST /pd/api/v2/keyspaces`-versoek te stuur. `state` gee ’n nie-nul-afsluitingskode terug wanneer die status nie `ENABLED` is nie.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` voer `SET anydb.org` in die huidige sessie uit en bly nie bestaan ná die proses se afsluiting nie; daaropvolgende opdragte moet `--org acme` eksplisiet oordra.

Tyduitloopparameters ondersteun die `ms`, `s`, `m`, `h` en `d`-agtervoegsels en genereer `CREATE ORG ... WITH (...)` of `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wanneer `SET` die huidige org-plafon oorskry of 'n binne-org-plafon op `0` stel, gee die bediener `42501` terug; die CLI vertoon dit soos dit is en stel voor dat die waarde verlaag word of dat `OrgAdmin` gekontak word. `RESET` veroorsaak dat die kindlaag die org-plafon weer oorerf.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolle word in `SYS_META_ROLE` (fisiese tabel 14) gestoor en word per org geïsoleer; 'n rol met dieselfde naam is in ander orgs onsigbaar. `--conn-limit` en tydperkplafone word eweneens deur die org se plafon beperk.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` voer sleutelstelbladsyverwerking uit deur `ORDER BY <pk>` te gebruik (`WHERE (pk...) > (last_pk...)`), en bereken stroomsgewys, ry vir ry, 'n 256-bis-bepalende XOF-hasj (`ihash`) met O(1)-geheue. Elke blok vergelyk die aantal rye en die hasj; die eerste afwyking gee die aantal geverifieerde rye uit en gee 'n nie-nul-afsluitingskode terug. `--sslmode` / `--no-tls` word gelyktydig op beide eindes toegepas.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Lees-eenheidnavrae teen `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` en `pg_billing_usage_daily`. `export` val outomaties terug na CSV wanneer die globale formaat `table` is; gebruik `--format json` om as JSON te uitvoer.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontroleer agtereenvolgens die PD-weergawe, die API v2-keystore se status, die streek-aantal, die stoorlys (insluitend `slow_score` indien deur PD verskaf) asook die klarteks-verbinding en die `SSLRequest`-antwoord op die PostgreSQL-poort. 'n Nie-nul-uitkodes word teruggegee wanneer PD-, TiKV- (streek-aantal of stoorstatus) of PostgreSQL-ondersoeke misluk, of wanneer 'n keystore ontbreek of gedeaktiveer is, 'n stoor aflyn of begrawe is, of `slow_score` 1 oorskry; die volledige diagnostiese uitvoer word steeds gegenereer.

## TLS-aantekeninge

- `disable`: Stuur slegs 'n klarteks-`StartupMessage`.
- `allow`: Stuur eers 'n klarteks-`StartupMessage`; indien die bediener dit verwerp (bv. `28000`), herverbind dit en skakel oor na TLS via `SSLRequest`. Ooreenstemmend met libpq.
- `prefer`: Stuur eers `SSLRequest`; skakel oor na TLS indien die bediener aanvaar, en val terug op klarteks indien dit verwerp word of die handdruk misluk.
- `require`: TLS-oorskakeling is verpligtend, maar die sertifikaat word nie gevalideer nie (ooreenstemmend met libpq-semantiek).
- `verify-ca`: Valideer die sertifikaatketting maar nie die hostnaam nie; `verify-full`: valideer sowel die ketting as die hostnaam. Die wortelsertifikaat word eers uit `SSL_CERT_FILE` gelees; andersins word algemene stelselbundels (Debian, RHEL, Alpine en ander paaie) agtereenvolgens ondersoek, met 'n finale terugval na die `SSL_CERT_DIR`-gids.

## Bekende beperkings

- `repl slot-status` lewer die rou LSN uit `pg_replication_slots`; eind-tot-eind-latensie vir `pgoutput` en TiKV se `ResolvedTs` vereis 'n direkte verbinding met die TiKV/CDC-loper, wat hierdie CLI nie tot stand bring nie.
- `doctor` rapporteer PD, keystore, totale streek-aantal, stoorgesondheid (insluitend die `slow_score` wat deur PD bekendgestel word) en PG-poortbereikbaarheid; streekverspreiding per tabel en hotspotsontdekking vereis bykomende PD-statistiek-interfaces.

## Toetse

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Toetsdekking:

- `clap_args`-ontleding, `serde_nt`-konfigurasievoorkeur, `--sslmode` / `--no-tls` en `role@org`-teikenformatering.
- SQL-generering, duurontleding, JSON/CSV-formatering en hash-stuklogika.
- 'n Ligte gemokte PG Wire-responder gebou op 'n `pg/net`-luisteraar: klarteks- en SCRAM-SHA-256-autentifikasie, `shell -c`, `billing current`, `org create`-DDL-deurvoervalidasie en `42501`-deurvoer.
- `sslmode=allow` herverbind en skakel oor na TLS nadat klarteks met `28000` verwerp is; die verbinding bly herbruikbaar ná 'n `hash_page`-fout.
- Simuleer PD- en PG-eindpunte om te verifieer dat `doctor` ’n nie-nul-afsluitingskode teruggee wanneer ’n Store buite werking of oorlaai is, die aantal streke ontbreek, of die vereiste TLS verwerp word.
