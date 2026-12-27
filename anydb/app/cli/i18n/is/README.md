# anydb_cli

`anydb` er sameinað skipanalínuaðgengi anydb: það er bæði hreint Rust-samskiptaviðmót fyrir PostgreSQL v3 og rekstrartól fyrir stofnanir, gagnagrunna, hlutverk, afritun og gjaldtöku. Framkvæmdaskráin heitir `anydb`, crate-ið heitir `anydb_cli` og markvisst er forðast að byggja á `app/embed` svo hægt sé að smíða það samhliða innbyggða vélinni.

Protokolllagið endurnýtir beint rammaskipan og TLS-flutning úr [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), sem og kóðun og afkóðun ræsingarpakka, SCRAM-SHA-256, `RowDescription` og `DataRow` úr [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Eiginleikar

- Við einkjarna `hio`-keyrslu eru bæði tengingin og TLS-höndunin unnin á núverandi kjarna og engin ástandsskrá er deilt milli þráða.
- `clap_args` sér um skipanalínugreiningu og styður sjálfvirka veitingu `--version` / `--help`; hver undirskipun hefur sína eigin hjálparsíðu.
- `serde_nt` er notað til að lesa NestedText-stillingar; forgangsröðin er föst: skipanalína > umhverfisbreytur > `.nt`-skrá > sjálfgefin gildi.
- Auðkenning styður greiðtexta, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` stjórna öryggi flutnings; þar hefur `--no-tls` hæsta forgang.
- Niðurstöður eru alltaf birtar sem stillt tafla, CSV eða JSON; í JSON varðveita heiltölur, flotölur og boole-gildi upprunalega gerð sína, en öll önnur gildi eru birt sem strengir.
- Þegar þjónninn skilar `42501` hættir ferlið með ónúll-útgangskóða og prentar aðgerðarhæfa HINT-tilkynningu.

## Smíði og keyrsla

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Einnig má keyra beint:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Almennir valkostir

- `--host <HOST>`: PostgreSQL / anydbd-adressa, sjálfgefið `127.0.0.1`
- `--port <PORT>`: haf, sjálfgefið `5432`
- `--user <USER>`: innskráningarhlutverk, má skrifa sem `role@org`
- `--password <PASSWORD>`: lykilorð; ef það er ekki gefið upp er `PGPASSWORD` lesið
- `--database <DATABASE>`: markgagnagrunnur
- `--org <ORG>`: stofnun sessarinnar; hún hefur forgang fram yfir stofnunina í `role@org`
- `--keyspace-prefix <PREFIX>`: forfylling lyklarýmis sem allar vélar deila, sjálfgefið `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: neyðir fram flutning án dulkóðunar og hunsar `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; sjálfgefið `table`
- `--config <PATH>`: les `.nt`-stillingsfíl

Skýrt gefin upp `--keyspace-prefix` er send til anydbd sem ræsingarstilling `keyspace`.

Innskráningarleiðin er í samræmi við `pg/server`:

1. `--org` er sent með ræsirofinum `org` og `options=-c org=...`.
2. `--user role@org` sendir samsetta hlutverksnafnið beint til þjónsins til túlkunar.
3. TLS SNI notar `--host`; þegar vottorðið nær yfir `<org>.domain`-venjuna greinir þjónninn org úr vinstra tagginu.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` er aðeins notað sem varagildi fyrir `statement_timeout` þegar tímamörk eru ekki skýrt tilgreind í `org create` / `org set-timeout`. CLI setur engin almenn harð mörk; raunverulega virka takmörkunin er minnsta ónúllgildið á hverju stigi fyrir sig: org, gagnagrunn, hlutverk og lotu.

## Undirskipanir

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` má nota endurtekið. Í gagnvirkum ham endar setning á `;` og `\q`, `quit` eða `exit` lýkur lotunni. `RowDescription` og `DataRow` eru greind beint af samskiptalaginu; taflahamur safnar röðum til að reikna dálkabreidd; CSV / JSON snið eru einnig studd.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` framkvæmir `SET anydb.org` í yfirstandandi lotu, en sú stilling varðveitist ekki eftir að ferlið hættir; síðari skipanir ættu að senda `--org acme` skýrt.

Tímamörk styðja viðskeytin `ms`, `s`, `m`, `h` og `d` og mynda `CREATE ORG ... WITH (...)` eða `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Þegar `SET` fer yfir hámark núverandi stofnunar, eða þegar innra hámark stofnunarinnar er stillt á `0`, skilar þjónninn `42501`; CLI birtir villuna óbreytta og leggur til að lækka gildið eða hafa samband við `OrgAdmin`. `RESET` lætur undirlagið erfa hámark stofnunarinnar að nýju.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Hlutverk eru geymd í `SYS_META_ROLE` (líkamleg tafla 14) og eru einangruð eftir stofnunum; hlutverk með sama nafni eru ekki sýnileg í öðrum stofnunum. `--conn-limit` og hámark tímamarka eru einnig háð hámarki stofnunarinnar.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` framkvæmir lyklasafnsboðun með `ORDER BY <pk>` (þ.e. `WHERE (pk...) > (last_pk...)`) og reiknar með O(1) minni 256-bita ákvarðanlegt XOF-hrist (``ihash``) röð fyrir röð í straumum. Hver blokk ber saman fjölda raða og hristgildi; við fyrsta misræmi er fjöldi staðfestra raða birtur og ónúll-útgangskóði skilað. `--sslmode` / `--no-tls` gilda fyrir báða enda.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Aðeins-lestrar fyrirspurnir á `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. Þegar heildarsniðið er `table` skiptir `export` sjálfkrafa yfir í CSV; notaðu `--format json` til að útflýta sem JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Greinir frá stilltri forfyllingu lyklarýmis og valinni vél (`--engine`) og athugar, þegar `pg` er virkjað, hvort PostgreSQL-hafið sé aðgengilegt án dulkóðunar og hvernig `SSLRequest` bregst við. Ef gildi `--engine` er ógilt, PostgreSQL-könnun mistekst eða tímaúreksli verður, eða TLS er krafist en hafnað, er ekki-núll-útgangskóða skilað; öll nánari greiningarupplýsingar birtast samt.

## Upplýsingar varðandi TLS

- `disable`: Sendir aðeins klártexta-`StartupMessage`.
- `allow`: Sendir fyrst klártexta-`StartupMessage`; ef þjónninn hafnar henni (t.d. með því að skila `28000`) er tengingin endurupprætt og uppfærð í TLS með `SSLRequest`. Samræmist hegðun libpq.
- `prefer`: Sendir fyrst `SSLRequest`; ef þjónninn samþykkir er uppfært í TLS, en ef henni er hafnað eða samþykkið mistekst er skipt aftur yfir í klártengingu.
- `require`: Verður að uppfæra í TLS, en vottorð eru ekki sannreynd (samræmist merkingu libpq).
- `verify-ca`: Sannreynir vottorðakeðjuna en ekki vertinnafn; `verify-full`: Sannreynir bæði vottorðakeðjuna og vertinnafn. Rótavottorð eru fyrst lesin úr `SSL_CERT_FILE`; ef þau finnast ekki eru algengir kerfisvottorðspakkar prófaðir í röð (Debian, RHEL, Alpine og fleiri staðsetningar) og að lokum er skipt yfir í `SSL_CERT_DIR`-mappuna.

## Þekktar takmarkanir

- `repl slot-status` skilar upprunalegu LSN-gildinu úr `pg_replication_slots`; heildartafi `pgoutput` og afritunarstigsins þarf að kanna beint í afritunarkerfi þjónsins.
- `doctor` athugar aðgengi hnúta, TLS-samkomulag og stillingar vélarvíxlara en veitir ekki upplýsingar um dreifingu skiptinga á töflustigi.

## Prófanir

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Þekja prófana:

- `clap_args`-greining, forgangsröð `serde_nt`-stillinga, `--sslmode` / `--no-tls` og markmiðssniðið `role@org`.
- SQL-myndun, greining tímalengda, JSON/CSV-myndun og röddun í blokkir.
- Vægur PG Wire-svörunarþjónur byggður á `pg/net`-hlustara: styður klártexta- og SCRAM-SHA-256-auðkenningu, `shell -c`, `billing current`, DDL-umsýslu fyrir `org create` og miðlun `42501`.
- `sslmode=allow` endurtekur tengingu og uppfærir hana í TLS eftir að klártenging var hafnað vegna `28000`-villu; jafnvel þótt `hash_page`-villa komi upp má endurnýta tenginguna.
- Hermir eftir TCP- og `SSLRequest`-enda PostgreSQL og sannreynir hvort `doctor` skili ekki-núll-útgangskóða þegar haf er óaðgengilegt eða krafist TLS er hafnað.
