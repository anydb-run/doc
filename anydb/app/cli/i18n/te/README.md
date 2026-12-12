# anydb_cli

`anydb` అనేది anydb యొక్క ఏకీకృత కమాండ్-లైన్ ప్రవేశద్వారం: ఇది స్వచ్ఛమైన Rustలో అమలు చేసిన PostgreSQL v3 ఇంటరాక్టివ్ క్లయింట్ మాత్రమే కాకుండా, టెనెంట్లు, డేటాబేస్లు, రోల్స్, రెప్లికేషన్ మరియు బిల్లింగ్ కోసం వన్-స్టాప్ O&M సాధనం కూడా. బైనరీ పేరు `anydb`, crate పేరు `anydb_cli`, ఇది ఉద్దేశపూర్వకంగా `app/embed`పై ఆధారపడదు, అందువల్ల ఎంబెడెడ్ ఇంజిన్తో సమాంతరంగా నిర్మించవచ్చు.

ప్రోటోకాల్ లేయర్ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) యొక్క ఫ్రేమింగ్ మరియు TLS ట్రాన్స్మిషన్, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) యొక్క స్టార్టప్ ప్యాకెట్, SCRAM-SHA-256, `RowDescription` మరియు `DataRow` ఎన్కోడింగ్/డీకోడింగ్ను నేరుగా పునరుపయోగిస్తుంది. keyspace మరియు తనిఖీ కమాండ్లు PD HTTP API v2 ద్వారా యాక్సెస్ చేయబడతాయి, TiKV క్లయింట్ రన్టైమ్ను ప్రారంభించాల్సిన అవసరం లేదు.

## ఫీచర్లు

- ఒకే కోర్ `hio` రన్టైమ్లో, కనెక్షన్లు, TLS మరియు PD HTTP అభ్యర్థనలు అన్నీ ప్రస్తుత కోర్లోనే పూర్తవుతాయి, థ్రెడ్ల మధ్య పంచుకునే స్థితి ఉండదు.
- `clap_args` కమాండ్-లైన్ పార్సింగ్కు బాధ్యత వహిస్తుంది, స్వయంచాలక `--version` / `--help`కు మద్దతు ఇస్తుంది; ప్రతి ఉపకమాండ్కు ప్రత్యేక సహాయ పేజీ ఉంటుంది.
- `serde_nt` NestedText కాన్ఫిగరేషన్ను చదువుతుంది; ప్రాధాన్యత క్రమం కమాండ్-లైన్ > పర్యావరణ చరరాశులు > `.nt` > డిఫాల్ట్ విలువలుగా స్థిరంగా ఉంటుంది.
- ప్రామాణీకరణ cleartext, MD5 మరియు SCRAM-SHA-256 (RFC 5802 / 7677)కు మద్దతు ఇస్తుంది.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` మరియు `--no-tls` ట్రాన్స్మిషన్ భద్రతను నియంత్రిస్తాయి; `--no-tls`కు అత్యధిక ప్రాధాన్యత ఉంటుంది.
- ఫలితాలు ఏకరీతిగా అలైన్ చేసిన టేబుల్, CSV లేదా JSON రూపంలో అవుట్పుట్ చేయబడతాయి; JSONలో పూర్ణాంకాలు, ఫ్లోటింగ్ పాయింట్లు మరియు బూలియన్ విలువలు స్థానిక రకాలను నిలుపుకుంటాయి, మిగిలినవి స్ట్రింగ్లుగా అవుట్పుట్ చేయబడతాయి.
- `42501` సర్వర్ నుండి తిరిగి వచ్చినప్పుడు, ప్రాసెస్ శూన్యం కాని కోడ్తో నిష్క్రమించి, చర్య తీసుకోగల HINTను ముద్రిస్తుంది.

## నిర్మాణం మరియు అమలు

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

నేరుగా కూడా అమలు చేయవచ్చు:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## గ్లోబల్ ఎంపికలు

| ఎంపిక | వివరణ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd చిరునామా, డిఫాల్ట్ `127.0.0.1` |
| `--port <PORT>` | పోర్ట్, డిఫాల్ట్ `5432` |
| `--user <USER>` | లాగిన్ రోల్, `role@tenant`గా రాయవచ్చు |
| `--password <PASSWORD>` | పాస్వర్డ్; ఇవ్వనప్పుడు `PGPASSWORD` చదువుతుంది |
| `--database <DATABASE>` | లక్ష్య డేటాబేస్ |
| `--tenant <TENANT>` | సెషన్ టెనెంట్; `role@tenant`లోని టెనెంట్కు ప్రాధాన్యం |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace ప్రిఫిక్స్, డిఫాల్ట్ `anydb` |
| `--pd <PD>` | PD HTTP చిరునామా, డిఫాల్ట్ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | బలవంతంగా స్పష్ట పాఠ్యం, `sslmode` విస్మరించబడుతుంది |
| `--format <FORMAT>` | `table`, `json`, `csv`, డిఫాల్ట్ `table` |
| `--config <PATH>` | `.nt` కాన్ఫిగరేషన్ ఫైల్ చదువుతుంది |

స్పష్టంగా ఇచ్చిన `--keyspace-prefix` స్టార్టప్ పారామీటర్ `keyspace`గా anydbdకు పంపబడుతుంది, అదే సమయంలో `keyspace` / `doctor` ఉపకమాండ్లు PD API v2ను యాక్సెస్ చేయడానికి కూడా అందిస్తుంది.

లాగిన్ రూటింగ్ `pg/server`తో సమలేఖనం చేయబడింది:

1. `--tenant` స్టార్టప్ పారామీటర్ `tenant` మరియు `options=-c tenant=...` ద్వారా పంపబడుతుంది.
2. `--user role@tenant` సంయుక్త రోల్ పేరును నేరుగా సర్వర్ పరిష్కరించడానికి అప్పగిస్తుంది.
3. TLS SNI `--host`ను ఉపయోగిస్తుంది; సర్టిఫికెట్లు `<tenant>.domain` ఒప్పందం ప్రకారం కవర్ అయినప్పుడు, సర్వర్ ఎడమవైపు లేబుల్ ప్రకారం టెనెంట్ను పొందుతుంది.

## కాన్ఫిగరేషన్ ఫైల్

NestedText కాన్ఫిగరేషన్ ఉదాహరణ:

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

`default_tenant_timeout` `tenant create` / `tenant set-timeout`లో ఎటువంటి టైమ్అవుట్ పారామీటర్లు స్పష్టంగా ఇవ్వనప్పుడు మాత్రమే `statement_timeout`కు ఫాల్బ్యాక్గా పనిచేస్తుంది. CLI ఎటువంటి గ్లోబల్ హార్డ్ పరిమితిని విధించదు, తుది పరిమితి టెనెంట్, డేటాబేస్, రోల్ మరియు సెషన్ అనే నాలుగు పొరలలో శూన్యం కాని కనిష్ఠ విలువను తీసుకుంటుంది.

## ఉపకమాండ్లు

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` పునరావృతం చేయవచ్చు. ఇంటరాక్టివ్ మోడ్లో `;` స్టేట్మెంట్ను ముగిస్తుంది, `\q`, `quit`, `exit` నిష్క్రమిస్తాయి. `RowDescription` మరియు `DataRow` నేరుగా ప్రోటోకాల్ లేయర్ ద్వారా పార్స్ చేయబడతాయి, టేబుల్ మోడ్ నిలువు వెడల్పులను లెక్కించడానికి వరుసలను సేకరిస్తుంది; CSV / JSON కూడా అదే విధంగా మద్దతు ఇస్తాయి.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` డిఫాల్ట్గా లోడ్ మాత్రమే చేస్తుంది; లేనప్పుడు `--auto-create` జోడించి `POST /pd/api/v2/keyspaces` ద్వారా వెళుతుంది. `state` స్థితి `ENABLED` కానప్పుడు శూన్యం కాని నిష్క్రమణ కోడ్ను తిరిగి ఇస్తుంది.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ప్రస్తుత సెషన్లో `SET anydb.tenant` అమలు చేస్తుంది, ప్రాసెస్ నిష్క్రమించిన తర్వాత నిల్వ ఉండదు; తదుపరి కమాండ్లకు `--tenant acme` స్పష్టంగా పంపండి.

టైమ్అవుట్ పారామీటర్లు `ms`, `s`, `m`, `h`, `d` సఫిక్స్లకు మద్దతు ఇస్తాయి, `CREATE TENANT ... WITH (...)` లేదా `ALTER TENANT ... SET (...)` ఉత్పత్తి చేస్తాయి.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ప్రస్తుత టెనెంట్ పరిమితిని మించినప్పుడు లేదా టెనెంట్ లోపలి పరిమితిని `0`కు సెట్ చేసినప్పుడు, సర్వర్ `42501` తిరిగి ఇస్తుంది; CLI యథాతథంగా చూపించి, విలువను తగ్గించమని లేదా `TenantAdmin`ను సంప్రదించమని సూచిస్తుంది. `RESET` ఉప పొరలు టెనెంట్ పరిమితిని మళ్లీ వారసత్వంగా పొందేలా చేస్తుంది.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

రోల్స్ `SYS_META_ROLE` (ఫిజికల్ టేబుల్ 14)లో నిల్వ చేయబడతాయి, టెనెంట్ ప్రకారం వేరు చేయబడతాయి; ఒకే పేరు గల రోల్ ఇతర టెనెంట్లలో కనిపించదు. `--conn-limit` మరియు టైమ్అవుట్ పరిమితులు కూడా టెనెంట్ సీలింగ్ పరిమితులకు లోబడి ఉంటాయి.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` ప్రకారం keyset పేజీకరణ నిర్వహిస్తుంది (`WHERE (pk...) > (last_pk...)`), ప్రతి వరుసను ప్రవాహాధారంగా లెక్కిస్తూ 256-బిట్ నిర్ణయాత్మక XOF హ్యాష్ (`ihash`) సృష్టిస్తుంది; మెమరీ వినియోగం O(1). ప్రతి బ్లాక్‌లో వరుసల సంఖ్యను, హ్యాష్‌ను పోల్చి, మొదటి భిన్నత కనిపించినప్పుడు నిర్ధారించబడిన వరుసల సంఖ్యను అవుట్‌పుట్ చేసి, సున్నా కాని ఎగ్జిట్ కోడ్‌ను తిరిగి ఇస్తుంది. `--sslmode` / `--no-tls` రెండు వైపులకూ ఏకకాలంలో వర్తిస్తాయి.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

మాత్రమే-ఓదావు క్వెరీలు: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` మరియు `pg_billing_usage_daily`. `export` ప్రపంచవ్యాప్త ఫార్మాట్ `table` అయినప్పుడు స్వయంచాలకంగా CSVకు మారుతుంది; JSON ఎగుమతి చేయడానికి `--format json` ఉపయోగించవచ్చు.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

క్రమం తప్పకుండా PD వెర్షన్, API v2 keyspace స్థితి, Regionల సంఖ్య, Store జాబితా (`slow_score`తో సహా, PD అందిస్తే), అలాగే PostgreSQL పోర్ట్‌లోని ప్లెయిన్‌టెక్స్ట్ కనెక్టివిటీ మరియు `SSLRequest` ప్రతిస్పందనను తనిఖీ చేస్తుంది. PD, TiKV (Regionల సంఖ్య లేదా Store స్థితి) లేదా PostgreSQL డిటెక్షన్ విఫలమైతే, లేదా keyspace లేకపోతే, నిష్క్రియంగా ఉంటే, Store ఆఫ్‌లైన్‌లో ఉంటే, tombstoneలో ఉంటే లేదా `slow_score` 1 కంటే ఎక్కువైతే సున్నా కాని ఎగ్జిట్ కోడ్‌ను తిరిగి ఇస్తుంది; అయినప్పటికీ పూర్తి నిర్ధారణ ఫలితాలు అవుట్‌పుట్ అవుతాయి.

## TLS వివరణ

- `disable`: ప్లెయిన్‌టెక్స్ట్ `StartupMessage` మాత్రమే పంపుతుంది.
- `allow`: మొదట ప్లెయిన్‌టెక్స్ట్ `StartupMessage` పంపుతుంది; సర్వర్ తిరస్కరిస్తే (ఉదా. `28000`), మళ్లీ కనెక్ట్ అయి `SSLRequest` ద్వారా TLSకు అప్‌గ్రేడ్ చేస్తుంది. libpqతో సంగతి ఒకటే.
- `prefer`: మొదట `SSLRequest` పంపుతుంది; సర్వర్ స్వీకరిస్తే TLSకు అప్‌గ్రేడ్ చేస్తుంది, తిరస్కరిస్తే లేదా హ్యాండ్‌షేక్ విఫలమైతే ప్లెయిన్‌టెక్స్ట్‌కు తిరిగి మారుతుంది.
- `require`: TLSకు అప్‌గ్రేడ్ చేయడం తప్పనిసరి; అయితే సర్టిఫికేట్‌ను ధృవీకరించదు (libpq అర్థవ్యవస్థతో సంగతి ఒకటే).
- `verify-ca`: సర్టిఫికేట్ చైన్‌ను ధృవీకరిస్తుంది, కానీ హోస్ట్‌నామ్‌ను ధృవీకరించదు; `verify-full`: సర్టిఫికేట్ చైన్‌తో పాటు హోస్ట్‌నామ్‌ను కూడా ధృవీకరిస్తుంది. రూట్ సర్టిఫికేట్‌ను ముందుగా `SSL_CERT_FILE` నుంచి చదువుతుంది; లేకపోతే సాధారణ సిస్టమ్ బండిల్‌లను (Debian, RHEL, Alpine మొదలైన వాటి పాత్‌లు) క్రమం తప్పకుండా గుర్తిస్తుంది; చివరకు `SSL_CERT_DIR` డైరెక్టరీకి తిరిగి మారుతుంది.

## తెలిసిన పరిమితులు

- `repl slot-status` అవుట్‌పుట్ `pg_replication_slots` యొక్క మూల LSNను ఇస్తుంది; `pgoutput` ఎండ్-టు-ఎండ్ లేటెన్సీ మరియు TiKV `ResolvedTs` కోసం TiKV/CDC రన్‌టైమ్‌కు నేరుగా కనెక్షన్ అవసరం; ఈ CLI ఆ కనెక్షన్‌ను ఏర్పరచదు.
- `doctor` PD, keyspace, మొత్తం Regionల సంఖ్య, Store ఆరోగ్యం (PD వెల్లడించే `slow_score`తో సహా) మరియు PG పోర్ట్ అందుబాటు గురించి సమాచారాన్ని అందిస్తుంది; ప్రతి టేబుల్‌లోని Region పంపిణీ మరియు హాట్‌స్పాట్‌ల కోసం అదనపు PD గణాంక ఇంటర్‌ఫేస్‌లు అవసరం.

## పరీక్షలు

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

పరీక్ష కవరేజ్:

- `clap_args` పార్సింగ్, `serde_nt` కాన్ఫిగరేషన్ ప్రాధాన్యత, `--sslmode` / `--no-tls` మరియు `role@tenant` లక్ష్య ఫార్మాటింగ్.
- SQL జనరేషన్, సమయం పార్సింగ్, JSON/CSV ఫార్మాటింగ్ మరియు హ్యాష్ బ్లాకింగ్ లాజిక్.
- `pg/net` లిస్నర్‌ను ఉపయోగించి నిర్మించిన లైట్‌వెయిట్ mock PG Wire రెస్పాండర్: cleartext మరియు SCRAM-SHA-256 ధృవీకరణ, `shell -c`, `billing current`, `tenant create` DDL‌లను అలాగే ధృవీకరించడం, అలాగే `42501` పాస్‌థ్రూ.
- `sslmode=allow` ప్లెయిన్‌టెక్స్ట్ `28000` ద్వారా తిరస్కరించబడిన తర్వాత మళ్లీ కనెక్ట్ అయి TLSకు అప్‌గ్రేడ్ చేస్తుంది; `hash_page` లోపల్లోనూ కనెక్షన్‌ను పునఃఉపయోగించవచ్చు.
- PD మరియు PG ఎండ్‌పాయింట్‌లను అనుకరించి, ఆఫ్‌లైన్ లేదా అధిక భారం ఉన్న Storeలు, లేని Regionల సంఖ్య, తప్పనిసరి TLS తిరస్కరణ సమయంలో `doctor` సున్నా కాని ఎగ్జిట్ కోడ్‌ను తిరిగి ఇస్తుందని నిర్ధారిస్తుంది.
