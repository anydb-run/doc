# anydb_cli

`anydb` is die eenvormige opdragreëltoegangspunt vir anydb: dit is sowel ’n interaktiewe PostgreSQL v3-kliënt wat in suiwer Rust geïmplementeer is, as ’n alles-in-een instandhoudingshulpmiddel vir huurders, databasisse, rolle, replikasie en fakturering. Die binêre lêer se naam is `anydb`, die crate se naam is `anydb_cli`; dit maak doelbewus nie staat op `app/embed` nie en kan dus parallel met die ingebedde enjin gebou word.

Die protokolvlak hergebruik direk die raamdeling en TLS-oordrag van [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) sowel as die aanvangspakket, SCRAM-SHA-256, `RowDescription`- en `DataRow`-kodeer/dekodeer van [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- en inspeksieopdragte word via die PD HTTP API v2 toeganklik gemaak; daar is nie nodig om die TiKV-kliënt se uitvoeringstyd te begin nie.

## Kenmerke

- Suiwer enkelkern `hio`-uitvoeringstyd; verbindings, TLS en PD HTTP-versoeke word op die huidige kern voltooi, sonder gedeelde toestande tussen draadjies.
- `clap_args` is verantwoordelik vir opdragreël-ontleding en ondersteun outomatiese `--version` / `--help`; elke subopdrag het sy eie bladsy hulp.
- `serde_nt` lees NestedText-konfigurasies; die prioriteitsvolgorde is vasgestel as opdragreël > omgewingsvariabels > `.nt` > verstekwaardes.
- Outentikasie ondersteun cleartext, MD5 en SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` en `--no-tls` beheer oordragveiligheid; `--no-tls` het die hoogste prioriteit.
- Resultate word eenvormig as uitgelynde tabelle, CSV of JSON uitgevoer; in JSON behou heelgetalle, dryfgetalle en booleanse waardes hul inheemse tipes, die res word as stringe uitgevoer.
- Wanneer `42501` deur die bediener terugbesorg word, verlaat die proses met ’n nie-nul-uitkode en druk ’n bruikbare HINT af.

## Bou en uitvoering

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Kan ook direk uitgevoer word:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale opsies

| Opsie | Beskrywing |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adres, verstek `127.0.0.1` |
| `--port <PORT>` | Poort, verstek `5432` |
| `--user <USER>` | Inlogrol, kan as `role@tenant` geskryf word |
| `--password <PASSWORD>` | Wagwoord; as dit nie verskaf word nie, word `PGPASSWORD` gelees |
| `--database <DATABASE>` | Teikendatabasis |
| `--tenant <TENANT>` | Sessiehuurder; het voorkeur bo die huurder in `role@tenant` |
| `--keyspace-prefix <PREFIX>` | API v2-keyspacevoorvoegsel, verstek `anydb` |
| `--pd <PD>` | PD HTTP-adres, verstek `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Dwing cleartext af, ignoreer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, verstek `table` |
| `--config <PATH>` | Lees die `.nt`-konfigurasielêer |

’n Eksplisiet verskafte `--keyspace-prefix` word as die aanvangsparameter `keyspace` na anydbd gestuur en terselfdertyd gebruik deur die `keyspace` / `doctor`-subopdragte om die PD API v2 te benader.

Inlogrotering stem ooreen met `pg/server`:

1. `--tenant` word via die aanvangsparameter `tenant` en `options=-c tenant=...` oorgedra.
2. `--user role@tenant` oorhandig die saamgestelde rolnaam direk aan die bediener vir ontleding.
3. TLS SNI gebruik `--host`; wanneer sertifikate volgens die `<tenant>.domain`-konvensie oorskryf word, verkry die bediener die huurder aan die hand van die heel linkse etiket.

## Konfigurasielêer

NestedText-konfigurasievoorbeeld:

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

`default_tenant_timeout` dien slegs as vangnet vir `statement_timeout` wanneer geen tydperkparameter eksplisiet verskaf word tydens `tenant create` / `tenant set-timeout` nie. Die CLI stel geen globale harde plafon nie; die uiteindelike beperking word bepaal deur die nie-nul-minimum oor die vier lae: huurder, databasis, rol en sessie.

## Subopdragte

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan herhaal word. In interaktiewe modus word stellings met `;` beëindig; `\q`, `quit` of `exit` sluit af. `RowDescription` en `DataRow` word direk deur die protokolvlak ontleed; tabelmodus versamel rye om kolombreedtes te bereken; CSV / JSON word eweneens ondersteun.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` laai verstek net in; as dit ontbreek, word `--auto-create` bygevoeg om `POST /pd/api/v2/keyspaces` te gebruik. `state` lewer ’n nie-nul-uitkode terug wanneer die status nie `ENABLED` is nie.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` voer `SET anydb.tenant` in die huidige sessie uit; die verandering word nie ná die proses se afsluiting behou nie; daaropvolgende opdragte moet `--tenant acme` eksplisiet oordra.

Tydperkparameters ondersteun die agtervoegsels `ms`, `s`, `m`, `h`, `d` en genereer `CREATE TENANT ... WITH (...)` of `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wanneer `SET` die huidige huurder se limiet oorskry of die binnehuurlimiet op `0` stel, lewer die bediener `42501` terug; die CLI wys dit onveranderd en stel voor om die waarde te verlaag of `TenantAdmin` te kontak. `RESET` laat die onderliggende laag die huurderlimiet weer oorerf.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolle word in `SYS_META_ROLE` (fisiese tabel 14) gestoor en per huurder geïsoleer; rolle met dieselfde naam is in ander huurders onsigbaar. `--conn-limit` en tydperklimiete word eweneens deur die huurder se plafon beperk.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` voer keyset-bladsywerwing uit volgens `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), bereken stroomsgewys per reël 'n 256-bis-bepalende XOF-hashing (`ihash`), en die geheuegebruik is O(1). Vir elke blok word die reëlaantal en die hashing vergelyk; die eerste verskil lewer die aantal gevalideerde reëls uit en gee 'n nie-nul-afsluitingskode terug. `--sslmode` / `--no-tls` geld vir albei kante gelyktydig.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Leesnet-vrae na `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` en `pg_billing_usage_daily`. Wanneer die globale formaat `table` is, skakel `export` outomaties na CSV oor; gebruik `--format json` om JSON uit te voer.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontroleer opeenvolgend die PD-weergawe, die API-v2-keyspace-status, die Region-aantal, die Store-lys (insluitend `slow_score`, indien PD dit verskaf), asook die PostgreSQL-poort se klarteks-konnektiviteit en `SSLRequest`-antwoord. As PD-, TiKV- (Region-aantal of Store-status) of PostgreSQL-toetsing misluk, of indien die keyspace ontbreek, nie geaktiveer is nie, 'n Store aflyn is, 'n grafsteen bestaan of `slow_score` hoër as 1 is, word 'n nie-nul-afsluitingskode teruggegee; die volledige diagnoseresultate word steeds uitgevoer.

## TLS-verduideliking

- `disable`: Stuur slegs 'n klarteks-`StartupMessage`.
- `allow`: Stuur eers 'n klarteks-`StartupMessage`; indien die bediener dit weier (byvoorbeeld met `28000`), herstel die verbinding en skakel TLS deur `SSLRequest` in. Ooreenstemmend met libpq.
- `prefer`: Stuur eers `SSLRequest`; indien die bediener aanvaar, skakel TLS in, en indien dit weier of die handdruk misluk, val terug na klarteks.
- `require`: Moet TLS opskakel, maar sertifikaate word nie geverifieer nie (ooreenstemmend met libpq se semantiek).
- `verify-ca`: Verifieer die sertifikaatketting, maar nie die hostnaam nie; `verify-full`: Verifieer sowel die sertifikaatketting as die hostnaam. Die wortelsertifikaat word eers uit `SSL_CERT_FILE` gelees; indien dit ontbreek, word algemene stelselbundels (Debian-, RHEL- en Alpine-paaie, ens.) opeenvolgend ondersoek, en uiteindelik word na die `SSL_CERT_DIR`-gids teruggeval.

## Bekende grense

- `repl slot-status` voer die oorspronklike LSN van `pg_replication_slots` uit; `pgoutput` se eind-tot-eind-vertraging en TiKV se `ResolvedTs` vereis 'n regstreekse TiKV/CDC-tydverkskoneksie, wat hierdie CLI nie tot stand bring nie.
- `doctor` verskaf inligting oor PD, keyspace, totale Region-aantal, Store-gesondheid (insluitend die deur PD bekendgemaakte `slow_score`) en PG-poort-bereikbaarheid; per-tabel Region-verspreiding en warmplekke vereis bykomende PD-statistiek-interfaces.

## Toetsing

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Toetsdekking:

- `clap_args`-ontleding, `serde_nt`-konfigurasieprioriteit, `--sslmode` / `--no-tls` en `role@tenant`-bestemmingsformatering.
- SQL-generering, duurontleding, JSON/CSV-formatering en hashing-bloklogika.
- 'n Ligte mock-PG-Wire-antwoorder opgebou met die `pg/net`-luisteraar: klarteks- en SCRAM-SHA-256-autentifikasie, `shell -c`, `billing current`, `tenant create`-DDL se ongewysigde validasie, asook `42501`-deurgee.
- `sslmode=allow` herstel die verbinding en skakel TLS in nadat klarteks met `28000` geweier is; die verbinding kan steeds hergebruik word ná 'n `hash_page`-fout.
- Simuleer PD- en PG-eindpunte om te verifieer dat `doctor` 'n nie-nul-afsluitingskode teruggee wanneer Stores aflyn of onder hoë las is, die Region-aantal ontbreek, of die vereiste TLS geweier word.
