# anydb_cli

`anydb` är den enhetliga kommandoradsingången för anydb: den fungerar både som en interaktiv klient i ren Rust för PostgreSQL v3 och som ett komplett operationsverktyg för organisationer, databaser, roller, replikering och fakturering. Binärfilen heter `anydb`, crate-namnet är `anydb_cli`, och den undviker medvetet att bero på `app/embed` så att den kan byggas parallellt med den inbäddade motorn.

Protokollagret återanvänder direkt inramning och TLS-transport från [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), samt startpaket, SCRAM-SHA-256, kodning/avkodning av `RowDescription` och `DataRow` från [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Kommandon för nyckelutrymme och hälsokontroller nås via PD HTTP API v2 och kräver inte att TiKV-klientens körtid startas.

## Funktioner

- På en enhetkärnig `hio`-körning hanteras anslutningar, TLS och PD HTTP-förfrågningar alla på den aktuella kärnan, utan delat tillstånd mellan trådar.
- `clap_args` hanterar kommandoradsanalys och stöder automatisk `--version` / `--help`; varje underkommando har sin egen dedikerade hjälpsida.
- `serde_nt` läser NestedText-konfigurationer; prioriteringsordningen är fastställd som kommandorad > miljövariabler > `.nt` > standardvärden.
- Autentisering stöder klartext, MD5 och SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` och `--no-tls` styr transportsäkerhet; `--no-tls` har högsta prioritet.
- Resultat matas konsekvent ut som justerade tabeller, CSV eller JSON; i JSON behåller heltal, flyttal och booleska värden sina ursprungliga typer, medan alla andra värden skickas ut som strängar.
- När `42501` returneras av servern avslutas processen med en icke-nollkod och skriver ut en handlingsbar HINT.

## Bygg och kör

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan också köra den direkt:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globala alternativ

| Alternativ | Beskrivning |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adress, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Inloggningsroll, som kan skrivas som `roll@organisation` |
| `--password <PASSWORD>` | Lösenord; om det inte anges läses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabas |
| `--org <ORG>` | Sessionsorganisation; har företräde framför organisationen i `roll@organisation` |
| `--keyspace-prefix <PREFIX>` | Nyckelutrymmesprefix för API v2, standard `anydb` |
| `--pd <PD>` | PD HTTP-adress, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvingar klartext och ignorerar `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard `table` |
| `--config <PATH>` | Läser en `.nt`-konfigurationsfil |

Ett explicit angivet `--keyspace-prefix` skickas till anydbd som startparametern `keyspace` och används samtidigt av underkommandona `keyspace` / `doctor` för att komma åt PD API v2.

Inloggningsstyrning är anpassad efter `pg/server`:

1. `--org` skickas via startparametern `org` och `options=-c org=...`.
2. `--user role@org` skickar det sammansatta rollnamnet direkt till servern för upplösning.
3. TLS SNI använder `--host`; när ett certifikat åsidosätter konventionen `<org>.domain` löser servern upp org från vänstersta etiketten.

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

`default_org_timeout` fungerar som reservinställning för `statement_timeout` endast när inga tidsgränsparametrar uttryckligen anges i `org create` / `org set-timeout`. Kommandoradsverktyget inför ingen global övre gräns; den effektiva gränsen är det minsta icke-nollvärdet på org-, databas-, roll- och sessionsnivå.

## Underkommandon

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan upprepas. I interaktivt läge avslutas instruktioner med `;`, och `\q`, `quit` eller `exit` avslutar sessionen. `RowDescription` och `DataRow` tolkas direkt av protokollagret; tabellläget samlar rader för att beräkna kolumnbredder; CSV / JSON stöds också.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` utför som standard endast en laddning; om keyspace saknas, lägg till `--auto-create` för att skicka en `POST /pd/api/v2/keyspaces`-begäran. `state` returnerar en icke-noll exitkod när tillståndet inte är `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` exekverar `SET anydb.org` i den aktuella sessionen och är inte beständig efter att processen avslutats; efterföljande kommandon bör explicit skicka `--org acme`.

Timeoutparametrar stöder suffixen `ms`, `s`, `m`, `h` och `d` och genererar `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

När `SET` överskrider den aktuella orggränsen eller sätter en inre orggräns till `0` returnerar servern `42501`; CLI:n visar felet som det är och föreslår att värdet sänks eller att man kontaktar `OrgAdmin`. `RESET` får det underordnade lagret att åter ärva orggränsen.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller lagras i `SYS_META_ROLE` (fysisk tabell 14) och isoleras per org; en roll med samma namn är osynlig i andra orgar. `--conn-limit` och timeoutgränser är på samma sätt begränsade av orgens tak.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utför sidnumrering med nyckeluppsättning via `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) och beräknar en 256-bitars deterministisk XOF-hash (`ihash`) strömmvis rad för rad med O(1)-minne. Varje block jämför radantal och hash; den första avvikelsen skriver ut antalet verifierade rader och returnerar en exitkod som inte är noll. `--sslmode` / `--no-tls` tillämpas på båda ändarna samtidigt.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Läsåtkomstfrågor mot `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` och `pg_billing_usage_daily`. `export` faller automatiskt tillbaka till CSV när det globala formatet är `table`; använd `--format json` för att exportera som JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollerar sekventiellt PD-version, API v2-keyspaces status, antal regioner, listan över lagringsenheter (inklusive `slow_score` om den tillhandahålls av PD) samt anslutningsbarhet för klartext och `SSLRequest`-svar på PostgreSQL-porten. En exitkod som inte är noll returneras om sondningar av PD, TiKV (antal regioner eller status för lagringsenhet) eller PostgreSQL misslyckas, eller om en keyspace saknas eller är inaktiverad, en lagringsenhet är offline eller har tagits bort, eller om `slow_score` överstiger 1; den fullständiga diagnostiska utdatan genereras ändå.

## TLS-anteckningar

- `disable`: Skickar endast en klartext-`StartupMessage`.
- `allow`: Skickar först en klartext-`StartupMessage`; om servern avvisar den (t.ex. med `28000`), ansluts om och uppgraderas till TLS via `SSLRequest`. Överensstämmer med libpq.
- `prefer`: Skickar först `SSLRequest`; uppgraderas till TLS om servern accepterar, och faller tillbaka till klartext om den avvisas eller om handskakningen misslyckas.
- `require`: TLS-uppgradering är obligatorisk, men certifikatet valideras inte (överensstämmer med libpq-semantik).
- `verify-ca`: Validerar certifikatkedjan men inte värdnamnet; `verify-full`: validerar både kedjan och värdnamnet. Rotcertifikatet läses först från `SSL_CERT_FILE`; annars söks vanliga systembundlar (Debian, RHEL, Alpine och andra sökvägar) i turordning, med en slutgiltig fallback till katalogen `SSL_CERT_DIR`.

## Kända begränsningar

- `repl slot-status` returnerar den råa LSN:en från `pg_replication_slots`; slut-till-slut-fördröjning för `pgoutput` och TiKV:s `ResolvedTs` kräver en direkt anslutning till TiKV/CDC-runtime, vilket detta CLI inte etablerar.
- `doctor` rapporterar PD, keyspace, totalt antal regioner, status för lagringsenheter (inklusive den `slow_score` som PD exponerar) samt anslutningsbarhet till PG-porten; regionfördelning per tabell och detektering av heta punkter kräver ytterligare PD-statistikgränssnitt.

## Tester

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testtäckning:

- `clap_args`-parsing, konfigurationsprioritet för `serde_nt`, `--sslmode` / `--no-tls` samt formatering av mål i formatet `role@org`.
- SQL-generering, parsing av tidsåtgång, JSON/CSV-formatering samt logik för hash-chunking.
- En lättviktsmockad PG Wire-responder byggd på en `pg/net`-lyssnare: autentisering med klartext och SCRAM-SHA-256, `shell -c`, validering av DDL-pass-through för `billing current` och `org create`, samt pass-through för `42501`.
- `sslmode=allow` ansluter om och uppgraderar till TLS efter att klartext har avvisats med `28000`; anslutningen förblir återanvändbar efter ett `hash_page`-fel.
- Simulerar PD- och PG-slutpunkter för att verifiera att `doctor` returnerar en exitkod som inte är noll när en Store är offline eller överbelastad, när antalet regioner saknas, eller när nödvändig TLS nekas.
