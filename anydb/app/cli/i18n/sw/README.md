# anydb_cli

`anydb` ni mlango mmoja wa mstari wa amri wa anydb: ni mteja shirikishi wa Rust tupu kwa PostgreSQL v3, na pia ni chombo cha uendeshaji kinacholenga mashirika, hifadhidata, majukumu, kunakili na malipo. Faili hii ya binary inaitwa `anydb`, crate inaitwa `anydb_cli`, na kwa makusudi inaepuka kutegemea `app/embed`, ili iweze kujengwa sambamba na injini iliyoingizwa.

Tabaka la itifaki linatumia moja kwa moja umbizo la fremu na usafirishaji wa TLS kutoka [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pamoja na usimbaji/kusimbua wa kifurushi cha kuanzisha, SCRAM-SHA-256, `RowDescription` na `DataRow` kutoka [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Sifa za Uwezo

- Katika mazingira ya utekelezaji ya `hio` ya msingi mmoja, muunganisho na mkono wa TLS hushughulikiwa kwenye msingi wa sasa, na nyuzi hazishiriki hali.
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

Unaweza pia kuiendesha moja kwa moja:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Chaguo za Jumla

- `--host <HOST>`: anwani ya PostgreSQL / anydbd, chaguo-msingi `127.0.0.1`
- `--port <PORT>`: bandari, chaguo-msingi `5432`
- `--user <USER>`: jukumu la kuingia, linaweza kuandikwa katika muundo wa `role@org`
- `--password <PASSWORD>`: nenosiri; kama halikutolewa, basi `PGPASSWORD` itasomwa
- `--database <DATABASE>`: hifadhidata lengwa
- `--org <ORG>`: shirika la kipindi; kipaumbele chake ni cha juu kuliko shirika lililo katika `role@org`
- `--keyspace-prefix <PREFIX>`: kiambishi awali cha keyspace kinachoshirikiwa na injini zote, chaguomsingi ni `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: kulazimisha usafirishaji wa maandishi wazi, kupuuza `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; chaguomsingi ni `table`
- `--config <PATH>`: kusoma faili ya usanidi ya `.nt`

`--keyspace-prefix` iliyotolewa wazi hupitishwa kwa anydbd kama kigezo cha kuanzisha `keyspace`.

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

Huripoti kiambishi awali cha keyspace kilichosanidiwa na injini iliyochaguliwa (`--engine`), na `pg` inapowezeshwa hukagua muunganisho wa wazi wa bandari ya PostgreSQL na mwitikio wa `SSLRequest`. Wakati thamani ya `--engine` si halali, uchunguzi wa PostgreSQL unashindwa au unapita muda, au TLS inahitajika na ikakataliwa, hurudisha msimbo wa kutoka usio sifuri; matokeo kamili ya utambuzi bado yatatolewa.

## Maelezo kuhusu TLS

- `disable`: Tuma tu `StartupMessage` ya maandishi ya kawaida.
- `allow`: Kwanza tuma `StartupMessage` ya maandishi ya kawaida; ikiwa seva inakatalia (kwa mfano, inarudisha `28000`), sambaza upya na uendelee hadi TLS kwa kutumia `SSLRequest`. Tabia inafanana na libpq.
- `prefer`: Kwanza tuma `SSLRequest`; ikiwa seva inakubali, endelee hadi TLS; ikiwa inakatalia au uungezekano unashindwa, rudisha kwenye muunganisho wa maandishi ya kawaida.
- `require`: Lazima uendelee hadi TLS, lakini usithibitishe vyeti (hii inalingana na maana ya libpq).
- `verify-ca`: Thibitisha mnyororo wa vyeti, lakini usithibitishe jina la host; `verify-full`: Thibitisha mnyororo wa vyeti na jina la host kwa pamoja. Kwanza soma cheti kuu kutoka `SSL_CERT_FILE`; ikiwa hakipatikani, jaribu kwa mpangilio vifurushi vya kawaida vya vyeti vya mfumo (Debian, RHEL, Alpine na njia nyingine), hatimaye rudisha kwenye saraka ya `SSL_CERT_DIR`.

## Vikwazo vinavyojulikana

- `repl slot-status` hutoa LSN ghafi kutoka `pg_replication_slots`; ucheleweshaji wa mwanzo-hadi-mwisho kati ya `pgoutput` na watermark ya uzalishaji unahitaji kuhoji moja kwa moja runtime ya uzalishaji ya seva.
- `doctor` hukagua uwezo wa kufikika wa nodi, majadiliano ya TLS na usanidi wa swichi za injini, haitoi taarifa za usambazaji wa vipande kwa kiwango cha jedwali.

## Majaribio

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Upanuzi wa majaribio:

- Uchanganuzi wa `clap_args`, upendeleo wa usanidi wa `serde_nt`, `--sslmode` / `--no-tls` na muundo wa malengo wa `role@org`.
- Uzalishaji wa SQL, uchanganuzi wa muda, uundaji wa maumbo ya JSON/CSV na mantiki ya kugawanya kwa hashi.
- Kisimulisho pepesi cha jibu la PG Wire kilijengwa kwenye msikilizaji wa `pg/net`: kinaunga mkono uthibitishaji wa maandishi ya wazi na SCRAM-SHA-256, `shell -c`, `billing current`, uthibitishaji wa kupitisha DDL ya `org create` na kupitisha `42501`.
- `sslmode=allow` inapokataliwa katika muunganisho wa maandishi ya wazi kwa sababu ya hitilafu `28000`, inageuka kuu na kuboresha hadi TLS; hata ikiwa hitilafu ya `hash_page` inatokea, muunganisho bado unaweza kutumiwa tena.
- Iga TCP ya PostgreSQL na ncha za `SSLRequest`, thibitisha kama `doctor` hurudisha msimbo wa kutoka usio sifuri wakati bandari haifikiki au TLS inayohitajika inakataliwa.
