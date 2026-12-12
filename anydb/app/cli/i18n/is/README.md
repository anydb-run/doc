# anydb_cli

`anydb` er sameitt línuviðmótsmörk anydb: bæði gagnvirkur PostgreSQL v3-viðskipti, fullkomlega skrifuð í Rust, og einþjónusta rekstrartól fyrir leigjendur, gagnagrunna, hlutverka, afritun og gjaldtöku. Framkvæmdaskráin heitir `anydb`, crate-nafnið er `anydb_cli`, og er með ásetningi óháð `app/embed`, svo að hægt er að smíða hana samhliða innbyggðum vélinum.

Protokolllagið endurnýtir beint rammaskiptingu og TLS-útsendingu úr [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ræsingarpakka, SCRAM-SHA-256, `RowDescription` og `DataRow`-kóðun og -afkóðun úr [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- og eftirlitsskipanir nálgast PD HTTP API v2 án þess að þurfa að ræsa TiKV-klippivíðskipta keyrsluferli.

## Eiginleikar

- Eittkjarna `hio`-keyrsluferli; tengingar, TLS og PD HTTP-fyrirspurnir fram á núverandi kjarna án þess að deila ástandi milli þráða.
- `clap_args` sér um greiningu línuviðmóts og styður sjálfvirkt `--version` / `--help`; hver undirskipun hefur eina eigin hjálparsíðu.
- `serde_nt` les NestedText-stillingar; forgangsröð er fast: línuviðmót > umhverfisbreytur > `.nt` > sjálfgefið gildi.
- Auðkenning styður cleartext, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` stjórna öryggi útsendingarinnar; `--no-tls` hefur hámarksforgang.
- Niðurstöður eru skilaðar sem stillt töfla, CSV eða JSON; í JSON halda heiltölur, flotitölur og bókstafleg gildi upprunalegum gerðum sínum, en allt annað er skilað sem strengur.
- Þegar `42501` er skilað af þjóninum hættir ferlið keyrslu með ónúllkóða og prentar aðgerðarhæft HINT.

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

| Valkostur | Lýsing |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adresa, sjálfgefið `127.0.0.1` |
| `--port <PORT>` | Haf, sjálfgefið `5432` |
| `--user <USER>` | Innskráningarhlutverk, má skrifa sem `role@tenant` |
| `--password <PASSWORD>` | Lykilorð; ef ekki gefið, lesið úr `PGPASSWORD` |
| `--database <DATABASE>` | Markgagnagrunnur |
| `--tenant <TENANT>` | Leigjandi samsetningar; hefur forgang fram yfir leigjandann í `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Forfesta keyspace fyrir API v2, sjálfgefið `anydb` |
| `--pd <PD>` | PD HTTP-adresa, sjálfgefið `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Krafist ódulkóðaðra samskipta, hunsa `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, sjálfgefið `table` |
| `--config <PATH>` | Lesa `.nt`-stillingarskrá |

Skýrt gefið `--keyspace-prefix` er sent til anydbd sem ræsingaratriðið `keyspace` og er jafnframt notað af undirskipunum `keyspace` / `doctor` til að nálgast PD API v2.

Innskráningarstýring samræmist `pg/server`:

1. `--tenant` er sent sem ræsingaratriðið `tenant` og `options=-c tenant=...`.
2. `--user role@tenant` sendir samsetta hlutverksnafnið beint til þjónsins til greiningar.
3. TLS SNI notar `--host`; þegar vottorð yfirskrifa samkvæmt samkomulaginu `<tenant>.domain`, sækir þjónninn leigjandann út frá vinstri merkinu.

## Stillingarskrá

Dæmi um NestedText-stillingu:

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

`default_tenant_timeout` er aðeins notað sem varakostur fyrir `statement_timeout` þegar engin tímamörk eru skýrt gefin í `tenant create` / `tenant set-timeout`. CLI setur engin almennt yfirþröng tímamörk; lokamörkin eru minnsta gildið (ekki núll) úr fjórum stigum: leigjandi, gagnagrunnur, hlutverk og samsetning.

## Undirskipanir

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` má nota ítrekað. Í gagnvirkum ham lýkur `;` setningu en `\q`, `quit` og `exit` hætta keyrslu. `RowDescription` og `DataRow` eru greind beint af protokolllaginu; töfluhöfn safnar röðum til að reikna dálakrækju, en CSV og JSON eru líka í boði.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` hleður aðeins að staðalbreytingum; ef vantar, bæta við `--auto-create` og keyra `POST /pd/api/v2/keyspaces`. `state` skilar ónúllkóða ef staðan er ekki `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` keyrir `SET anydb.tenant` í núverandi samsetningu en gildið varðveitist ekki eftir að ferlið hættir; næstu skipanir þurfa að gefa `--tenant acme` skýrt.

Tímamörk styða eftirfæðurnar `ms`, `s`, `m`, `h` og `d` og mynda `CREATE TENANT ... WITH (...)` eða `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` skilar `42501` frá þjóninum ef það fer yfir hámark núverandi leigjanda eða stillir hámark innan leigjandans á `0`; CLI sýnir kóðann óbreyttan og mælir með því að lækka gildið eða hafa samband við `TenantAdmin`. `RESET` lætur neðri lög endurheimta hámark leigjandans.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Hlutverk eru geymd í `SYS_META_ROLE` (eðlisfræðileg tafla 14) og aðskilin eftir leigjanda; hlutverk með sama nafni eru ekki sýnileg í öðrum leigjendum. `--conn-limit` og tímamörk eru jafnframt bundin hámarki leigjandans.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` framkvæmir keyset-síðuskiptingu samkvæmt `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), reiknar ákvarðandi 256-bitu XOF-háð (`ihash`) með streymingu línu fyrir línu og notar O(1) minni. Fyrir hvert blokk eru línfjöldi og háður borið saman; við fyrsta ósamsvörun er fjöldi staðfestra lína birt og forritið skilar ekki-núll-útgangskóða. `--sslmode` / `--no-tls` gilda jafnt fyrir báða enda.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Aðeins lestrarfyrirspurnir á `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. Þegar almennt snið er `table` skiptir `export` sjálfkrafa yfir í CSV; hægt er að útflýta JSON með `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Athugað er í röð PD-útgáfa, ástand keyspace fyrir API v2, fjöldi Region, listi yfir Store (þar á meðal `slow_score`, ef PD býður það upp á) og klártextatengingargeta á PostgreSQL-viðmiðun ásamt svörun við `SSLRequest`. Ef athugun á PD, TiKV (fjöldi Region eða ástand Store) eða PostgreSQL mistekst, eða ef keyspace vantar, er ekki virkjað, Store er ótengt, er grafarkross eða `slow_score` er hærra en 1, er skilað ekki-núll-útgangskóða; samt eru öll greiningarniðurstöður birtar í heild.

## Frágreiðsla um TLS

- `disable`: sendir aðeins klártexta-`StartupMessage`.
- `allow`: sendir fyrst klártexta-`StartupMessage`; ef þjónninn hafnar (t.d. með `28000`) er tengt aftur og TLS uppfært með `SSLRequest`. Samkvæmt libpq.
- `prefer`: sendir fyrst `SSLRequest`; ef þjónninn samþykkir er TLS uppfært, en ef hann hafnar eða samstillingin mistekst er farið aftur í klártexta.
- `require`: TLS verður að vera uppfært, en vottorð eru ekki staðfest (samkvæmt merkingu libpq).
- `verify-ca`: staðfestir vottorðakeðjuna en ekki vertinnafn; `verify-full`: staðfestir bæði vottorðakeðjuna og vertinnafn. Rótavottorð eru fyrst sótt úr `SSL_CERT_FILE`; annars eru algengar kerfisbundnar vottorðasafnleiðir (Debian, RHEL, Alpine o.s.frv.) athugaðar í röð, og að lokum er farið í `SSL_CERT_DIR`-mappuna.

## Þekkt mörk

- `repl slot-status` skilar upprunalegu LSN úr `pg_replication_slots`; end-a-end-tafir `pgoutput` og `ResolvedTs` í TiKV krefjast beinnar tengingar við TiKV/CDC-keppnistíma, en þessi CLI byggir ekki slíka tengingu.
- `doctor` gefur upplýsingar um PD, keyspace, heildarfjölda Region, heilsufar Store (þar á meðal `slow_score` sem PD birtir) og aðgengi að PG-viðmiðun; Region-býti og heitir punktar fyrir hverja töflu krefjast viðbótarupplýsinga frá PD-hagkerfum.

## Prófanir

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Prófunarþekking:

- Greining `clap_args`, forgangur stillinga `serde_nt`, `--sslmode` / `--no-tls` og mótun markmiðs `role@tenant`.
- Myndun SQL, greining tímalengdar, mótun JSON/CSV og skipting háðs í blokkir.
- Léttvægur mock PG Wire-svarþjónur byggður á `pg/net`-hlustara: staðfesting með klártexta og SCRAM-SHA-256, `shell -c`, `billing current`, DDL fyrir `tenant create` staðfestuð eins og hún er, auk miðlunar `42501`.
- `sslmode=allow` tengist aftur og uppfærir TLS eftir að klártexta hefur verið hafnað með `28000`; tengingin má enn endurnýta eftir að `hash_page` mistekst.
- Hérmið PD- og PG-endapunktum og sannreyndu að `doctor` skili ekki núll-útgangskóða við ótengt eða mikið álag á Store, fjölda skortiðra Regiona, eða hafnan nauðsynlegrar TLS.
