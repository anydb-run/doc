# anydb_cli

`anydb` er sameinaður skipanalínuaðgangur fyrir anydb: hann er bæði gagnvirkur viðmótsskrá fyrir PostgreSQL v3, skrifuð eingöngu í Rust, og eittstöðvar rekstrartól fyrir samtök, gagnagrunna, hlutverka, endurritun og reikninga. Keyrsluskráin heitir `anydb`, crate-ið heitir `anydb_cli` og það forðast sérstaklega að byggja á `app/embed` svo unnt sé að smíða það samhliða innbyggða vélinni.

Protokolllagið endurnýtir beint rammagerð og TLS-flutning frá [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), auk upphafspakka, SCRAM-SHA-256, `RowDescription` og `DataRow`-kóðunar og -afkóðunar frá [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Aðgangur að skipunum fyrir lykilrúm og heilsukönnun fæst í gegnum PD HTTP API v2 og krefst ekki þess að TiKV-viðskiptaforritið sé ræst.

## Eiginleikar

- Á `hio`-umhverfi með einum kjarna eru tengingar, TLS og PD HTTP-fyrirspurnir allar meðhöndlaðar á núverandi kjarna, án sameiginlegs ástands milli þráða.
- `clap_args` sér um greiningu skipanalínunnar og styður sjálfvirkan `--version` / `--help`; sérhver undirskipun hefur sína eigin hjálparsíðu.
- `serde_nt` les NestedText-stillingar; forgangur er fastur: skipanalína > umhverfisbreytur > `.nt` > sjálfgefnar stillingar.
- Staðfesting styður greinilegan texta, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` stjórna öryggi flutnings; `--no-tls` hefur hæsta forgang.
- Útkoma er jafnt og þétt birt sem stilltar töflur, CSV eða JSON; í JSON halda heiltölur, flotölur og bókstæði upprunalegri gerð sína, en öll önnur gildi eru send sem strengir.
- Þegar `42501` er skilað af þjóninum hættir ferlið keyrslu með kóða sem er ekki núll og prentar aðgerðarhæfa HINT.

## Smíði og keyrsla

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Þú getur líka keyrt það beint:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Almennir valkostir

| Valkostur | Lýsing |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adressa, sjálfgefið `127.0.0.1` |
| `--port <PORT>` | Haf, sjálfgefið `5432` |
| `--user <USER>` | Innskráningarhlutverk, sem má skrifa sem `role@org` |
| `--password <PASSWORD>` | Lykilorð; ef ekki gefið upp, les `PGPASSWORD` |
| `--database <DATABASE>` | Markgagnagrunnur |
| `--org <ORG>` | Sessarsamtök; hafa forgang fram yfir samtökin í `role@org` |
| `--keyspace-prefix <PREFIX>` | Lykilrúmsforskeyti API v2, sjálfgefið `anydb` |
| `--pd <PD>` | PD HTTP-adressa, sjálfgefið `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvingar ódulkóðuð samskipti, án tillits til `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; sjálfgefið `table` |
| `--config <PATH>` | Lesur `.nt`-stillingsskrá |

Beint gefið `--keyspace-prefix` er sent til anydbd sem ræsingarstillingin `keyspace` og notað jafnframt af undirskipunum `keyspace` / `doctor` til að nálgast PD API v2.

Leiðsögn innskráningar er samræmd `pg/server`:

1. `--org` er sent með ræsingarstillingunni `org` og `options=-c org=...`.
2. `--user role@org` sendir samsetta hlutverksnafnið beint til þjónsins til leysingar.
3. TLS SNI notar `--host`; þegar vottorð yfirskrifar samþykktina `<org>.domain` leysir þjónninn út org út frá vinstrustu merkingunni.

## Stillingsskrár

Dæmi um NestedText-stillingu:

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

`default_org_timeout` virkar sem varakostur fyrir `statement_timeout` aðeins þegar engin tímatakmarkanir eru beint gefnar upp í `org create` / `org set-timeout`. CLI setur ekkert almennt hámark; gildandi takmörk eru minnsta ekki-núllgildið yfir org-, gagnagrunns-, hlutverks- og setningarlög.

## Undirskipanir

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` má nota ítrekað. Í gagnvirkum ham lýkir setningu `;`, en `\q`, `quit` eða `exit` lokar setningunni. `RowDescription` og `DataRow` eru greind beint af samskiptalaginu; töfluhamur safnar röðum til að reikna dálkabreiddir; CSV / JSON eru einnig studd.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` framkvæmir aðeins hleðslu sem staðlað; ef keyspace vantar skal bæta `--auto-create` við til að senda `POST /pd/api/v2/keyspaces`-beiðni. `state` skilar ekki-núll útgangskóða þegar staðan er ekki `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` framkvæmir `SET anydb.org` í núverandi setningu en breytingin varðveitist ekki eftir að ferlið lokar; eftirfarandi skipanir þurfa að gefa `--org acme` beint upp.

Tímatakmarkastillingar styðja viðaukanna `ms`, `s`, `m`, `h` og `d` og mynda `CREATE ORG ... WITH (...)` eða `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Þegar `SET` fer yfir núverandi hámark stofnunarinnar eða stillir innra hámark stofnunarinnar á `0`, skilar þjónninn `42501`; CLI-skipunin sýnir það óbreytt og mælir með því að lækka gildið eða hafa samband við `OrgAdmin`. `RESET` veldur því að undirlagið endurtekur erfðir af hámarki stofnunarinnar.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Hlutverk eru geymd í `SYS_META_ROLE` (eðlisfræðileg tafla 14) og eru aðskilin eftir stofnun; hlutverk með sama nafn sést ekki í öðrum stofnunum. `--conn-limit` og tímatakmarkanir eru einnig takmörkuð af hámarki stofnunarinnar.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` framkvæmir síðuskiptingu lyklamengis með `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), reiknar ákveðið 256-bita XOF-hólpstreymi (`ihash`) röð fyrir röð með O(1) minni. Sérhver blokk ber saman fjölda raða og hólpið; fyrsta ósamsvörunin birtir fjölda staðfestra raða og skilar ekki-núll útgangskóða. `--sslmode` / `--no-tls` gilda samtímis um báða enda.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Lesa aðeins fyrirspurnir gegn `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. `export` skiptir sjálfkrafa yfir í CSV þegar almennt snið er `table`; notaðu `--format json` til að flytja út sem JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Athugar í röð PD-útgáfu, stöðu lyklarýmis API v2, fjölda svæða, lista yfir geymslur (þar á meðal `slow_score` ef PD veitir hann) og tengingu án dulkóðunar, auk svars við `SSLRequest` á PostgreSQL-skiptunum. Útgangskóði sem er ekki núllur er skilað þegar athugun á PD, TiKV (fjölda svæða eða stöðu geymslu) eða PostgreSQL mistekst, eða þegar lyklarými vantar eða er óvirkt, geymsla er ótengd eða eytt, eða `slow_score` fer yfir 1; öll greiningarúttak er samt birt.

## TLS-athugasemdir

- `disable`: Sendir aðeins ódulkóðaðan `StartupMessage`.
- `allow`: Sendir fyrst ódulkóðaðan `StartupMessage`; ef þjónninn hafnar honum (t.d. með `28000`), er aftur tengt og TLS er virkjað með `SSLRequest`. Samkvæmt libpq.
- `prefer`: Sendir fyrst `SSLRequest`; virkjar TLS ef þjónninn samþykkir, en fellur aftur til ódulkóðaðra samskipta ef það er hafnað eða handarkvikningin mistekst.
- `require`: TLS-virkjun er skyldug, en vottorðið er ekki staðfest (samkvæmt hegðun libpq).
- `verify-ca`: Staðfestir vottorðakeðjuna en ekki netheitið; `verify-full`: staðfestir bæði keðjuna og netheitið. Rótavottorðið er fyrst lesið úr `SSL_CERT_FILE`; annars eru algengar kerfisbundnar vottorðasöfnur (Debian, RHEL, Alpine og fleiri staðir) athugaðar í röð, og að lokum er fallið til `SSL_CERT_DIR`-mappunnar.

## Þekktar takmarkanir

- `repl slot-status` skilar óunninni LSN frá `pg_replication_slots`; loka-loka seinkun fyrir `pgoutput` og `ResolvedTs` í TiKV krefst beinnar tengingar við TiKV/CDC-umhverfið, en þessi CLI stofnar ekki slíkri tengingu.
- `doctor` greinir PD, lyklarými, heildarfjölda svæða, heilsufar geymslna (þar á meðal `slow_score` sem PD birtir) og hæfileika til að ná til PG-skiptanna; dreifing svæða eftir töflum og greining á hitapunktum krefjast viðbótarupplýsingaflaugs frá PD.

## Prófanir

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Prófunarþekking:

- `clap_args`-greining, forgangur `serde_nt`-stillingar, `--sslmode` / `--no-tls` og formgerð markmiðsins `role@org`.
- SQL-myndanir, greining tímabils, JSON/CSV-formgerð og rökrétt skipting á hash-blokkum.
- Léttvigt mock-PG Wire-svarandi byggður á `pg/net`-hlustara: ódulkóðuð og SCRAM-SHA-256-staðfesting, `shell -c`, `billing current`, staðfesting á DDL-umfjöllun með `org create` og `42501`-framhald.
- `sslmode=allow` tengist aftur og virkjar TLS eftir að ódulkóðuð samskipti hafa verið hafnuð með `28000`; tengingin er enn endurnýjanleg eftir `hash_page`-villu.
- Simulerar PD- och PG-slutpunkter för att verifiera att `doctor` returnerar en exitkod som inte är noll när en Store är offline eller överbelastad, när antalet regioner saknas, eller när krävd TLS förkastas.
