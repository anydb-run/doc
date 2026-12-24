# anydb_cli

`anydb` är anydbs enhetliga kommandoradsingång: den är både en ren Rust-baserad interaktiv klient för PostgreSQL v3 och ett omfattande driftverktyg för organisationer, databaser, roller, replikering och fakturering. Binären heter `anydb`, crate:en heter `anydb_cli`, och den undviker medvetet beroenden av `app/embed` så att den kan byggas parallellt med den inbäddade motorn.

Protokollskiktet återanvänder direkt ramformatet och TLS-överföringen från [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) samt kodning/avkodning av startpaket, SCRAM-SHA-256, `RowDescription` och `DataRow` från [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Nyckelutrymmen och hälsokontrollkommandon nås via PD HTTP API v2, utan att starta TiKVs klientkörning.

## Funktioner

- Under en enkärnig `hio`-körning hanteras anslutningar, TLS och PD HTTP-anrop på den aktuella kärnan; inget tillstånd delas mellan trådarna.
- `clap_args` ansvarar för kommandoradsanalysen och stöder automatisk tillhandahållning av `--version` / `--help`; varje underkommando har en egen hjälpsida.
- `serde_nt` används för att läsa NestedText-konfigurationer; prioriteringen är fast: kommandorad > miljövariabler > `.nt`-fil > standardvärden.
- Autentiseringen stöder klartext, MD5 och SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` och `--no-tls` styr överföringssäkerheten; `--no-tls` har högsta prioritet.
- Resultat skrivs enhetligt ut som justerad tabell, CSV eller JSON; i JSON behåller heltal, flyttal och booleska värden sina ursprungliga typer medan alla övriga värden skrivs som strängar.
- När servern returnerar `42501` avslutas processen med en icke-noll avslutningskod och ett hanterbart HINT-meddelande skrivs ut.

## Bygg och kör

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan också köra direkt:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globala alternativ

| Alternativ | Beskrivning |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adress, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Inloggad roll, kan skrivas som `role@org` |
| `--password <PASSWORD>` | Lösenord; om det inte anges läses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabas |
| `--org <ORG>` | Sessionsorganisation; har högre prioritet än organisationen i `role@org` |
| `--keyspace-prefix <PREFIX>` | Nyckelutrymmesprefix för API v2, standard `anydb` |
| `--pd <PD>` | PD HTTP-adress, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvinga klar textöverföring och ignorera `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard `table` |
| `--config <PATH>` | Läser en `.nt`-konfigurationsfil |

En explicit angiven `--keyspace-prefix` skickas som startparametern `keyspace` till anydbd och används även av underkommandona `keyspace` / `doctor` för att nå PD API v2.

Inloggningsroutingen är identisk med `pg/server`:

1. `--org` skickas via startparametern `org` samt `options=-c org=...`.
2. `--user role@org` skickar det sammansatta rollnamnet direkt till servern för tolkning.
3. TLS SNI använder `--host`; om certifikatet täcker konventionen `<org>.domain` extraherar servern org från den vänstra etiketten.

## Konfigurationsfiler

Exempel på NestedText-konfiguration:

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

`default_org_timeout` fungerar som reservvärde för `statement_timeout` endast om ingen timeout-parameter uttryckligen anges i `org create` / `org set-timeout`. CLI:n sätter ingen global absolut övre gräns; den faktiskt gällande begränsningen är det minsta icke-nollvärdet på organisations-, databas-, roll- och sessionsnivå.

## Underkommandon

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan användas flera gånger. I interaktivt läge avslutas instruktioner med `;` och `\q`, `quit` eller `exit` avslutar sessionen. `RowDescription` och `DataRow` tolkas direkt av protokollskiktet; tabellläget samlar rader för att beräkna kolumnbredder; CSV- och JSON-format stöds också.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` utför som standard endast laddningsoperationer; om nyckelutrymmet inte finns kan `--auto-create` läggas till för att skicka en `POST /pd/api/v2/keyspaces`-förfrågan. När statusen inte är `ENABLED` returnerar `state` en icke-noll avslutningskod.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` utför `SET anydb.org` i den aktuella sessionen, men inställningen sparas inte efter att processen avslutats; efterföljande kommandon bör explicit ange `--org acme`.

Timeout-parametrar stöder suffixen `ms`, `s`, `m`, `h` och `d` och genererar `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

När `SET` överskrider den aktuella organisationsgränsen, eller när en intern organisationsgräns sätts till `0`, returnerar servern `42501`; CLI:n visar felet oförändrat och rekommenderar att värdet sänks eller att man kontaktar `OrgAdmin`. `RESET` får undernivåerna att återigen ärva organisationsgränsen.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller lagras i `SYS_META_ROLE` (fysisk tabell 14) och isoleras per organisation; roller med samma namn är inte synliga i andra organisationer. `--conn-limit` och timeout-gränserna begränsas också av organisationsgränsen.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utför sidning av nyckeluppsättningar med `ORDER BY <pk>` (dvs. `WHERE (pk...) > (last_pk...)`) och beräknar en 256-bitars deterministisk XOF-hash (`ihash`) genom att strömma rader med O(1)-minne. För varje block jämförs radantalet med hashvärdet; vid första avvikelserna skrivs antalet verifierade rader ut och en icke-noll avslutningskod returneras. `--sslmode` / `--no-tls` tillämpas på båda ändarna.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Enskilda läsfrågor mot `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` och `pg_billing_usage_daily`. När det globala formatet är `table` återgår `export` automatiskt till CSV; använd `--format json` för att exportera till JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollera i tur och ordning PD-versionen, statusen för API v2-nyckelutrymmet, antalet regioner, listan över stores (om PD tillhandahåller `slow_score` kontrolleras även den) samt klartextanslutningen till PostgreSQL-porten och svaret på `SSLRequest`. Om detektering av PD, TiKV (antal regioner eller store-status) eller PostgreSQL misslyckas, eller om nyckelutrymmet saknas/är inaktiverat, en store är offline/avlivad, eller `slow_score` överstiger 1, returnerar programmet en exitkod som inte är noll; en fullständig diagnostikoutput genereras dock ändå.

## Anmärkningar om TLS

- `disable`: Skickar endast en klartext-`StartupMessage`.
- `allow`: Skickar först en klartext-`StartupMessage`; om servern avvisar den (till exempel genom att returnera `28000`), ansluts om och uppgraderas till TLS via `SSLRequest`. Beteendet är identiskt med libpq.
- `prefer`: Skickar först `SSLRequest`; om servern accepterar den uppgraderas anslutningen till TLS, och om den avvisas eller om handskakningen misslyckas återgår anslutningen till klartext.
- `require`: TLS-uppgradering är obligatorisk, men certifikat verifieras inte (semantiken är identisk med libpq).
- `verify-ca`: Verifierar certifikatkedjan men inte värdnamnet; `verify-full`: Verifierar både certifikatkedjan och värdnamnet. Först läses rotcertifikat från `SSL_CERT_FILE`; om det inte hittas försöks vanliga systemcertifikatpaket i tur och ordning (Debian, RHEL, Alpine och andra sökvägar), och slutligen återfalls till katalogen `SSL_CERT_DIR`.

## Kända begränsningar

- `repl slot-status` visar det råa LSN-värdet från `pg_replication_slots`; den ände-till-ände-fördröjningen för `pgoutput` och TiKV:s `ResolvedTs` kräver en direkt anslutning till TiKV/CDC-körningstiden, men denna CLI etablerar inte en sådan anslutning.
- `doctor` rapporterar status för PD, nyckelutrymmen, totalt antal regioner, stores hälsa (inklusive det av PD tillhandahållna `slow_score`) samt om PG-porten är nåbar; regionfördelning på tabellnivå och detektering av heta punkter kräver ytterligare statistikgränssnitt från PD.

## Tester

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testtäckning:

- `clap_args`-parsing, konfigurationsprioritet för `serde_nt`, `--sslmode` / `--no-tls` samt målformatet `role@org`.
- SQL-generering, tidsanalys, JSON/CSV-formatering och logik för hash-indelning.
- Lättviktsimulator för PG Wire-responser byggd ovanpå `pg/net`-lyssnaren: stöder klartext- och SCRAM-SHA-256-autentisering, `shell -c`, vidarebefordran och validering av DDL för `billing current` och `org create`, samt vidarebefordran av `42501`.
- `sslmode=allow` ansluter om och uppgraderar till TLS efter att en klartextanslutning avvisats med felet `28000`; anslutningen kan återanvändas även om ett `hash_page`-fel uppstår.
- Simulerar PD- och PG-slutpunkter för att verifiera att `doctor` returnerar en exitkod som inte är noll när en store är offline eller överbelastad, när antalet regioner saknas, eller när den erforderliga TLS-uppgraderingen avvisas.
