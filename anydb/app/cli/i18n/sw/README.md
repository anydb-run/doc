# anydb_cli

`anydb` ni kuingilia kimuungano cha mstari wa amri cha anydb: ni mteja wa kuingiliana wa Rust safi kwa PostgreSQL v3, pia ni zana ya usimamizi ya jumla kwa ajili ya mashirika, hifadhi ya data, majukumu, naku na utungo. Binari hii imepangwa kama `anydb`, crate imepangwa kama `anydb_cli`, na kwa makusudi imepunguzwa kutegemea `app/embed`, iliweze kujenga sambamba na injini ya kuingizwa.

Tabaka la protokoli linarudisha moja kwa moja muundo wa fremu na usafirishaji wa TLS kutoka [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pamoja na paki za kuanzisha, SCRAM-SHA-256, na encoding/decoding ya `RowDescription` na `DataRow` kutoka [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Amri za keyspaces na uchunguzi wa afu zinafikiwa kupitia PD HTTP API v2, bila haja ya kuanzisha runtime ya mteja wa TiKV.

## Sifa za Uwezo

- Chini ya runtime ya kizungu kimoja cha `hio`, muunganisho, TLS na ombi za PD HTTP zinasimuliwa kwenye kizungu halikwani, na hali haisambani kati ya misafiri tofauti.
- `clap_args` hujibu uchakataji wa amri za mstari, na inaruhusu kutoa kiwewe `--version` / `--help`; kila subcommand ina ukurasa wake wa msaada tofauti.
- `serde_nt` hutumika kusoma muundo wa NestedText; utaratibu umethibitishwa kuwa: mstari wa amri > kengele za mazingira > faili la `.nt` > thamani ya chasara.
- Uthibitishaji wa utambulisho unaruhusu maandishi ya wazi, MD5 na SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` na `--no-tls` hutumika kudhibiti usalama wa usafirishaji; kati yake, `--no-tls` ina utaratibu wa juu zaidi.
- Matokeo hutolewa kwa muundo wa jedwali lilo sanifu, CSV au JSON; katika JSON, namba kamili, namba za kuzunguka na thamani za Boolean hufikishwa kwa aina zao za asili, na thamani zote nyingine hutolewa katika umbo la string.
- Mwanga wa `42501` unapopendwa na seva, mchakuto utakataishwa na kodi ya kutokea isiyofanana na sifuri, na kutaja HINT inayoruhusu hatua.

## Ujenzi na Uendeshaji

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Unaweza pia kuifanya moja kwa moja:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Chaguo za Jumla

| Chaguo | Maelezo |
| --- | --- |
| `--host <HOST>` | Anwani ya PostgreSQL / anydbd, kawaida `127.0.0.1` |
| `--port <PORT>` | Bandari, kawaida `5432` |
| `--user <USER>` | Jukumu la kuingia, inaweza kuandikwa katika umbo la `role@org` |
| `--password <PASSWORD>` | Nenosiri; ikiwa hapatangizwa, `PGPASSWORD` itasomwa |
| `--database <DATABASE>` | Hifadhidata inayolengwa |
| `--org <ORG>` | Shirika la mkutano; utaratibu wake ni juu zaidi kuliko shirika katika `role@org` |
| `--keyspace-prefix <PREFIX>` | Mwongozo wa keyspaces wa API v2, chasara `anydb` |
| `--pd <PD>` | Anwani ya PD HTTP, kawaida `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Kunyang'anya kutumia usafirishaji wa maandishi ya wazi, kuzima `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; chasara `table` |
| `--config <PATH>` | Husoma faili ya usanifu ya `.nt` |

`--keyspace-prefix` inayotolewa kwa uwazi itapita kama parameter ya kuanzisha `keyspace` kwenda anydbd, na pia itatumika na subcommands `keyspace` / `doctor` kuufikia PD API v2.

Utaratibu wa kuingia unafanana na `pg/server`:

1. `--org` hupitishwa kupitia parameter ya kuanzisha `org` na `options=-c org=...`.
2. `--user role@org` hupita jina la jukumu la muungano moja kwa moja kwa seva ili liundwe.
3. TLS SNI hutumia `--host`; ikiwa shahada inajaza makubaliano ya `<org>.domain`, seva itaunda org kutoka kwenye lebo ya upande wa kushoto zaidi.

## Faili za Usanifu

Mfano wa usanifu wa NestedText:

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

`default_org_timeout` hutumiwa kama thamani ya kutoroka kwa `statement_timeout` tu wakati parameter ya muda wa kukata haipendekeziwa kwa uwazi katika `org create` / `org set-timeout`. CLI haiweki mipaka ya juu ya kimataifa; ukubwa unaoathiriwa ni thamani ya chini zaidi isiyofanana na sifuri katika viwango vyote vya org, hifadhi ya data, jukumu na mkutano.

## Amri Ndogo

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` inaweza kutumika mara nyingi. Katika hali ya kuingiliana, sentensi huishia na `;`, na `\q`, `quit` au `exit` zinaweza kumaliza mkutano. `RowDescription` na `DataRow` huundwa moja kwa moja na tabaka la protokoli; muundo wa jedwali huchukua mistari ili kufafanua unene wa safu; muundo wa CSV / JSON pia unakubalika.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` kwa sasa hufanya kazi ya kuchajia peke yake; ikiwa keyspace haipo, unaweza kuongeza `--auto-create` ili kutoa ombi la `POST /pd/api/v2/keyspaces`. Tukiwa hali sio `ENABLED`, `state` itaweka kodi ya kutokea isiyofanana na sifuri.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` hufanya `SET anydb.org` katika mkutano wa sasa, lakini mabadiliko haya hayabaki baada ya mchakuto kukatika; amri zinazofuata zikilazimishwa kupa `--org acme` kwa uwazi.

Parameter ya muda wa kukata inaruhusu miundo ya `ms`, `s`, `m`, `h` na `d`, na kutoa `CREATE ORG ... WITH (...)` au `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ikiwa `SET` inazidi ukubwa wa shirika la sasa, au ukubwa wa ndani wa shirika unawekwa kama `0`, seva italeta `42501`; CLI itaonyesha kosa hii kama ilivyo, na kushauri kupunguza namba au kuwasiliana na `OrgAdmin`. `RESET` itaweza viwango vya chini kuondoa tena ukubwa wa shirika.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Majukumu huandikwa kwenye `SYS_META_ROLE` (jeddli ya kimwili 14), na kutenganishwa kwa shirika; jukumu lenye jina linalofanana haliona katika shirika nyingine. `--conn-limit` na mipaka ya muda wa kukata pia zinaangaliwa na mipaka ya shirika.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` hufanya kurukwa kwa seti ya kizazi kupitia `ORDER BY <pk>` (yaani `WHERE (pk...) > (last_pk...)`), ikikokotoa kwa kumbukumbu ya O(1) mstari kwa mstari ili kufanya hesabu ya 256-biti ya XOF ya kutosha (`ihash`). Kila sehemu inalinganisha idadi ya mistari na thamani ya hesabu; tofauti ya kwanza inapatikana, idadi ya mistari iliyo dhibitiwa inaonekana na kodi ya kutokea isiyofanana na sifuri inaweka. `--sslmode` / `--no-tls` zinatumiwa pandi zote mbili.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Utafutitaji wa usomaji pekee katika `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` na `pg_billing_usage_daily`. Kama umbo la jumla likiwa `table`, `export` litarudi kiotomatiki kwenye CSV; kutumia `--format json` kunaweza kutoa JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kwa mpangilio angalia toleo la PD, hali ya nafasi ya ufunguo ya API v2, idadi ya maeneo, orodha ya Store (ikiwa PD inatoa `slow_score`, angalia pia), pamoja na muunganisho wa maandishi ya kawaida na jibu la `SSLRequest` kwenye bandari ya PostgreSQL. Ikiwa uchambuzi wa PD, TiKV (idadi ya maeneo au hali ya Store) au PostgreSQL unashindwa, au nafasi ya ufunguo haipo/imezuiwa, Store iko nje/imekumbishwa, au `slow_score` inazidi 1, programu itarudisha msimbo wa kutoka usio sifuri; hata hivyo, toleo kamili la ugunduzi litakazalishwa.

## Maelezo kuhusu TLS

- `disable`: Tuma tu `StartupMessage` ya maandishi ya kawaida.
- `allow`: Kwanza tuma `StartupMessage` ya maandishi ya kawaida; ikiwa seva inakatalia (kwa mfano, inarudisha `28000`), sambaza upya na uendelee hadi TLS kwa kutumia `SSLRequest`. Tabia inafanana na libpq.
- `prefer`: Kwanza tuma `SSLRequest`; ikiwa seva inakubali, endelee hadi TLS; ikiwa inakatalia au uungezekano unashindwa, rudisha kwenye muunganisho wa maandishi ya kawaida.
- `require`: Lazima uendelee hadi TLS, lakini usithibitishe vyeti (hii inalingana na maana ya libpq).
- `verify-ca`: Thibitisha mnyororo wa vyeti, lakini usithibitishe jina la host; `verify-full`: Thibitisha mnyororo wa vyeti na jina la host kwa pamoja. Kwanza soma cheti kuu kutoka `SSL_CERT_FILE`; ikiwa hakipatikani, jaribu kwa mpangilio vifurushi vya kawaida vya vyeti vya mfumo (Debian, RHEL, Alpine na njia nyingine), hatimaye rudisha kwenye saraka ya `SSL_CERT_DIR`.

## Vikwazo vinavyojulikana

- `repl slot-status` inatoa LSN halisi kutoka `pg_replication_slots`; kuchelewa kutoka ncha hadi ncha kati ya `pgoutput` na `ResolvedTs` ya TiKV kunahitaji muunganisho wa moja kwa moja na matumizi ya TiKV/CDC, ambayo CLI hii haitengeni.
- `doctor` inaripoti PD, nafasi ya ufunguo, jumla ya maeneo, afya ya Store (ikiwemo `slow_score` inayotolewa na PD) na ufikivu wa bandari ya PG; mgawanyo wa maeneo kwa kiwango cha jedwali na ugunduzi wa sehemu zenye msongamano vinahitaji vifaa vya ziada vya takwimu za PD.

## Majaribio

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Upanuzi wa majaribio:

- Uchanganuzi wa `clap_args`, upendeleo wa usanidi wa `serde_nt`, `--sslmode` / `--no-tls` na muundo wa malengo wa `role@org`.
- Uzalishaji wa SQL, uchanganuzi wa muda, uundaji wa maumbo ya JSON/CSV na mantiki ya kugawanya kwa hashi.
- Kisimulisho pepesi cha jibu la PG Wire kilijengwa kwenye msikilizaji wa `pg/net`: kinaunga mkono uthibitishaji wa maandishi ya wazi na SCRAM-SHA-256, `shell -c`, `billing current`, uthibitishaji wa kupitisha DDL ya `org create` na kupitisha `42501`.
- `sslmode=allow` inapokataliwa katika muunganisho wa maandishi ya wazi kwa sababu ya hitilafu `28000`, inageuka kuu na kuboresha hadi TLS; hata ikiwa hitilafu ya `hash_page` inatokea, muunganisho bado unaweza kutumiwa tena.
- Kujigiza ncha za PD na PG ili kuthibitisha ikiwa `doctor` inarudisha msimbo wa kutoka usio sifuri wakati Store iko nje ya mtandao au imezidiwa uwezo, idadi ya Region haupo, au TLS inayohitajika inakataliwa.
