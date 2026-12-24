# anydb_cli

`anydb` anydb ର ଏକୀକୃତ କମାଣ୍ଡ-ଲାइन ପ୍ରବେଶ ଦ୍ୱାର ଅଟେ: ଏହା PostgreSQL v3 ପାଇଁ ଏକ ଶୁଦ୍ଧ Rust ଇଣ୍ଟରାକ୍ଟିଭ୍ କ୍ଲାଇଏଣ୍ଟ ମଧ୍ୟ ହେଉଛି, ଏବଂ ସଂସ୍ଥା, ଡାଟାବେସ୍, ଭୂମିକା, replication ଓ ବିଲିଂ ପାଇଁ ଏକ ସମ୍ପୂର୍ଣ୍ଣକାରି ଅପରେସନ୍ସ ଟୁଲ୍ ମଧ୍ୟ। ଦ୍ୱିଟାଏ ଫାଇଲ୍‌ର ନାମ `anydb`, କ୍ରେଟ୍‌ର ନାମ `anydb_cli`, ଏବଂ ଏହା ଉଦ୍ଦେଶ୍ୟତାପୂର୍ବକ `app/embed` ଉପରେ ନିର୍ଭରତା ରଖେ ନାହିଁ, ଯାହା ଦ୍ୱାରା ଏହାକୁ ଏମ୍ବେଡେଡ୍ ଇଞ୍ଜିନ୍ ସହିତ ସମାନ୍ତରାଲ ଭାବରେ ବିଲ୍ଡ କରାଯାଇପାରିବ।

ପ୍ରୋଟୋକଲ୍ ସ୍ତରରେ ସିଧାସଳଖ ଭାବରେ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ର ଫ୍ରେମ୍ ଫର୍ମାଟ୍ ଓ TLS ଟ୍ରାନ୍ସପୋର୍ଟ, ଏବଂ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ର ସ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍, SCRAM-SHA-256, `RowDescription` ଓ `DataRow` ର ଏନକୋଡିଂ/ଡିକୋଡିଂ ବ୍ୟବହୃତ ହୋଇଛି। କିଏସ୍ପେସ୍ ଏବଂ ହେଲ୍ଥ ଚେକ୍ କମାଣ୍ଡଗୁଡ଼ିକ PD HTTP API v2 ମାଧ୍ୟମରେ ଆବେଦନ କରାଯାଏ, TiKV କ୍ଲାଇଏଣ୍ଟ ରଣ୍ଟାଇମ୍ ଆରମ୍ଭ କରିବାର ଆବଶ୍ୟକତା ନାହିଁ।

## ଫିଚରଗୁଡ଼ିକ

- ଏକକ-କୋର `hio` ରଣ୍ଟାଇମ୍ ଅଧୀନରେ, କନେକ୍ସନ୍, TLS ଓ PD HTTP ଆବେଦନଗୁଡ଼ିକ ସବୁ ବର୍ତ୍ତମାନୀ କୋର ଉପରେ ପ୍ରକ୍ରିୟାକରିତ ହୁଏ, ଥ୍ରେଡଗୁଡ଼ିକ ମଧ୍ୟରେ କୌଣସି ଅବସ୍ଥା ସାଂଘାତିକ ନୁହେଁ।
- `clap_args` କମାଣ୍ଡ-ଲାइन ବିଶ୍ଳେଷଣର ଦାୟିତ୍ୱ ନେଏ, ଏବଂ ସ୍ୱୟଂଚାଳିତ ଭାବରେ `--version` / `--help` ପ୍ରଦାନ କରେ; ପ୍ରତ୍ୟେକ ସବକମାଣ୍ଡ୍‌ର ସ୍ୱତନ୍ତ୍ର ସହାୟତା ପୃଷ୍ଠା ଅଛି।
- `serde_nt` NestedText ଗଠନ ପଢ଼ିବା ପାଇଁ ବ୍ୟବହୃତ ହୁଏ; ପ୍ରାୟୋରିଟି ସ୍ଥିର ଅଟେ: କମାଣ୍ଡ-ଲାइन > ପରିବେଶ ଚଳେଚଳ > `.nt` ଫାଇଲ୍ > ଡିଫଲ୍ଟ ମୂଲ୍ୟ।
- ଚିହ୍ନଟ ସମ୍ପାଦନା ପ୍ଲେନ୍‌ଟେକ୍ସ୍ଟ, MD5 ଓ SCRAM-SHA-256 (RFC 5802 / 7677) ସମର୍ଥନ କରେ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ଓ `--no-tls` ଟ୍ରାନ୍ସପୋର୍ଟ ସୁରକ୍ଷା ନିୟନ୍ତ୍ରଣ ପାଇଁ ବ୍ୟବହୃତ ହୁଏ; ଏଥିମଧ୍ୟରୁ `--no-tls` ର ପ୍ରାୟୋରିଟି ସବୁଠାରୁ ଅଧିକ।
- ଫଳାଫଳଗୁଡ଼ିକ ସମାନ ଭାବରେ ସମାନ୍ତର କ୍ରମିତ ଟେବୁଲ, CSV କିମ୍ବା JSON ଫର୍ମାଟ୍‌ରେ ଆଉଟ୍ପୁଟ୍ ହୁଏ; JSON ରେ, ପୂର୍ଣ୍ଣାଙ୍କ, ଦଶମିକ ସଂଖ୍ୟା ଓ ବୁଲିଆନ୍ ମୂଲ୍ୟ ସେମାନଙ୍କର ନାଟିଭ୍ ଟାଇପ୍ ରଖିଥାନ୍ତି, ଅନ୍ୟ ସମସ୍ତ ମୂଲ୍ୟ ଟେକ୍ସ୍ଟ ଚରାଚର ଆକୃତିରେ ଆଉଟ୍ପୁଟ୍ ହୁଏ।
- ଯେତେବେଳେ ସର୍ଭର `42501` ପ୍ରତ୍ୟାହ୍ନ କରେ, ପ୍ରକ୍ରିୟା ଅ-ଶୂନ୍ୟ ଏକ୍ସିଟ୍ କୋଡ୍ ସହିତ ସମାପ୍ତ ହୁଏ ଏବଂ ଏକ କାର୍ଯ୍ୟକ୍ଷମ HINT ପ୍ରଦର୍ଶନ କରେ।

## ବିଲ୍ଡ ଓ ଚାଲୁ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ଆପଣ ସିଧାସଳଖ ଭାବରେ ମଧ୍ୟ ଚାଳନା କରିପାରିବେ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ବୈଶ୍ୱିକ ବିକଳ୍ପ

| ବିକଳ୍ପ | ବିବରଣୀ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ଠିକଣା, ଡିଫଲ୍ଟ `127.0.0.1` |
| `--port <PORT>` | ପୋର୍ଟ, ଡିଫଲ୍ଟ `5432` |
| `--user <USER>` | ପ୍ରବେଶ ଭୂମିକା, `role@org` ଆକୃତିରେ ଲେଖାଯାଇପାରିବ |
| `--password <PASSWORD>` | ପାସୱଡ଼; ଦିଆଯାଇ ନଥିଲେ, `PGPASSWORD` ରୁ ପଢ଼ିଆଯାଏ |
| `--database <DATABASE>` | ଲକ୍ଷ୍ୟ ଡାଟାବେସ୍ |
| `--org <ORG>` | ସେସନ୍ ସଂସ୍ଥା; ଏହାର ପ୍ରାୟୋରିଟି `role@org` ରେ ଥିବା ସଂସ୍ଥା ଠାରୁ ଅଧିକ |
| `--keyspace-prefix <PREFIX>` | API v2 କିଏସ୍ପେସ୍ ପ୍ରାନ୍ତଫଳ, ଡିଫଲ୍ଟ `anydb` |
| `--pd <PD>` | PD HTTP ଠିକଣା, ଡିଫଲ୍ଟ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ପ୍ଲେନ୍‌ଟେକ୍ସ୍ଟ ଟ୍ରାନ୍ସମିସନ୍ ବ୍ୟବହାର କରାଯିବ, `sslmode` ଉପେକ୍ଷା କରାଯିବ |
| `--format <FORMAT>` | `table`, `json`, `csv`; ଡିଫଲ୍ଟ `table` |
| `--config <PATH>` | ଏକ `.nt` କନଫିଗରେସନ୍ ଫାଇଲ୍ ପଢ଼ି ଆଣେ |

ସ୍ପଷ୍ଟ ଭାବରେ ଦିଆଯାଇଥିବା `--keyspace-prefix` `keyspace` ସ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର ଭାବରେ anydbd କୁ ପ୍ରଦାନ କରାଯାଏ, ଏବଂ ଏହା `keyspace` / `doctor` ସବକମାଣ୍ଡଗୁଡ଼ିକ ପାଇଁ PD API v2 ପ୍ରବେଶ ପାଇଁ ବ୍ୟବହୃତ ହୁଏ।

ପ୍ରବେଶ ଗୁଡ଼ାଇଂ `pg/server` ସହିତ ସଙ୍ଗତ ଅଟେ:

1. `--org` `org` ସ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର ଓ `options=-c org=...` ମାଧ୍ୟମରେ ପ୍ରଦାନ କରାଯାଏ।
2. `--user role@org` ଯୂକ୍ତ ଭୂମିକା ନାମକୁ ସିଧାସଳଖ ସର୍ଭରକୁ ପ୍ରଦାନ କରେ, ଯେଉଁଠାରେ ଏହା ବିଶ୍ଳେଷିତ ହୁଏ।
3. TLS SNI ପାଇଁ `--host` ବ୍ୟବହୃତ ହୁଏ; ଯେତେବେଳେ ସର୍ଟିଫିକେଟ୍ `<org>.domain` ନିୟମ ଅବଲମ୍ବନ କରେ, ସର୍ଭର ବାମ ପାର୍ଶ୍ୱର ପ୍ରଥମ ଲେବଲ୍‌ରୁ org ବାହାର କରେ।

## କନଫିଗରେସନ୍ ଫାଇଲ୍‌ଗୁଡ଼ିକ

NestedText କନଫିଗରେସନ୍ ଉଦାହରଣ:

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

`default_org_timeout` କେବଳ `org create` / `org set-timeout` ରେ ଟାଇମ୍ଅଉଟ୍ ପାରାମିଟର ସ୍ପଷ୍ଟ ଭାବରେ ନଦିଆଯାଇଥିଲେ, `statement_timeout` ର ପ୍ରତିସ୍ଥାପକ ମୂଲ୍ୟ ଭାବରେ କାର୍ଯ୍ୟ କରେ। CLI ରେ କୌଣସି ସମ୍ୱିଦୀ ଗ୍ଲୋବାଲ୍ ଅତିସୀମା ନିର୍ଦ୍ଧାରିତ ନାହିଁ; ବାସ୍ତବକ ପ୍ରଭାବିତ ସୀମା org, ଡାଟାବେସ୍, ଭୂମିକା ଓ ସେସନ୍ ସ୍ତରମାନଙ୍କ ମଧ୍ୟରୁ ସବୁଠାରୁ କମ୍ ଅ-ଶୂନ୍ୟ ମୂଲ୍ୟ ଅଟେ।

## ସବ୍‌କମାଣ୍ଡଗୁଡ଼ିକ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ପୁନରାବୃତ୍ତିରେ ବ୍ୟବହାର କରାଯାଇପାରିବ। ଇଣ୍ଟରାକ୍ଟିଭ୍ ମୋଡ୍‌ରେ, ବାକ୍ୟ `;` ଦ୍ୱାରା ସମାପ୍ତ ହୁଏ, `\q`, `quit` କିମ୍ବା `exit` ଦ୍ୱାରା ସେସନ୍ ସମାପ୍ତ କରାଯାଇପାରିବ। `RowDescription` ଓ `DataRow` ପ୍ରୋଟୋକଲ୍ ସ୍ତରରେ ସିଧାସଳଖ ବିଶ୍ଳେଷିତ ହୁଏ; ଟେବୁଲ୍ ମୋଡ୍‌ରେ ଧାଡ଼ିଗୁଡ଼ିକ ସଂଗ୍ରହ କରି କଲମ୍ ପ୍ରଶସ୍ତତା ଗଣନା କରାଯାଏ; CSV / JSON ଫର୍ମାଟ୍ ମଧ୍ୟ ସମର୍ଥିତ।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ଡିଫଲ୍ଟ ଭାବରେ କେବଳ ଲୋଡିଂ କାମ କରେ; ଯଦି keyspace ନାହିଁ, `--auto-create` ଯୋଡ଼ିଲେ `POST /pd/api/v2/keyspaces` ଆବେଦନ ପ୍ରାରମ୍ଭ ହୁଏ। ଅବସ୍ଥା `ENABLED` ନଥିଲେ, `state` ଅ-ଶୂନ୍ୟ ଏକ୍ସିଟ୍ କୋଡ୍ ପ୍ରଦାନ କରେ।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ବର୍ତ୍ତମାନୀ ସେସନ୍‌ରେ `SET anydb.org` ଚାଳନା କରେ, କିନ୍ତୁ ଏହି ସେଟିଂ ପ୍ରକ୍ରିୟା ଶେଷ ପରେ ରଖାଯାଏ ନାହିଁ; ପରବର୍ତ୍ତୀ କମାଣ୍ଡଗୁଡ଼ିକରେ `--org acme` ସ୍ପଷ୍ଟ ଭାବରେ ପ୍ରଦାନ କରିବାକୁ ହେବ।

ଟାଇମ୍ଅଉଟ୍ ପାରାମିଟରଗୁଡ଼ିକ `ms`, `s`, `m`, `h` ଏବଂ `d` ପ୍ରାନ୍ତଫଳ ସମର୍ଥନ କରେ, ଏବଂ `CREATE ORG ... WITH (...)` କିମ୍ବା `ALTER ORG ... SET (...)` ଉତ୍ପାଦନ କରେ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ଯେତେବେଳେ `SET` ବର୍ତ୍ତମାନୀ ସଂସ୍ଥା ସୀମା ଅତିକ୍ରମ କରେ, କିମ୍ବା ସଂସ୍ଥାର ଆଭ୍ୟନ୍ତରୀଣ ସୀମାକୁ `0` ରଖାଯାଏ, ସର୍ଭର `42501` ପ୍ରତ୍ୟାହ୍ନ କରେ; CLI ଏହି ତ୍ରୁଟିକୁ ଯଥାକ୍ରମ ପ୍ରଦର୍ଶନ କରେ ଏବଂ ମୂଲ୍ୟ କମ୍ କରିବା କିମ୍ବା `OrgAdmin` ସହିତ ସମ୍ପର୍କ ସ୍ଥାପନ କରିବାର ପରାମର୍ଶ ଦିଏ। `RESET` ଧରିବାପରେ ସନ୍ତାନ ସ୍ତର ସଂସ୍ଥା ସୀମାକୁ ପୁନର୍ବାର ବାହମ୍ଭୂତ ହୁଏ।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ଭୂମିକାଗୁଡ଼ିକ `SYS_META_ROLE` (ଭୂତିକ ଟେବୁଲ 14) ର ସଂରକ୍ଷିତ ହୁଅନ୍ତି, ଏବଂ ସଂସ୍ଥା ଅନୁସାରେ ପୃଥକ୍ କରାଯାଆନ୍ତି; ସମାନ ନାମର ଭୂମିକା ଅନ୍ୟ ସଂସ୍ଥାରେ ଦୃଶ୍ୟମାନ ନୁହେଁ। `--conn-limit` ଓ ଟାଇମ୍ଅଉଟ୍ ସୀମା ମଧ୍ୟ ସଂସ୍ଥା ସୀମା ଦ୍ୱାରା ସୀମିତ।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (ଅର୍ଥାତ୍ `WHERE (pk...) > (last_pk...)`) ମାଧ୍ୟମରେ କିଏସେଟ୍ ପେଜିନେସନ୍ ଚାଳନା କରେ, O(1) ମେମୋରିରେ ଧାଡ଼ିବାର ଧାଡ଼ି ୨୫୬-ବିଟ୍ ନିର୍ଦ୍ଧାରିତ XOF ହାଶ୍ (`ihash`) ଗଣନା କରେ। ପ୍ରତ୍ୟେକ ବ୍ଲକ୍‌ରେ ଧାଡ଼ି ସଂଖ୍ୟା ଓ ହାଶ୍ ମୂଲ୍ୟ ତୁଳନା କରାଯାଏ; ପ୍ରଥମ ପାର୍ଥକ୍ୟ ଚିହ୍ନଟ ହେଲେ, ପ୍ରମାଣିତ ଧାଡ଼ି ସଂଖ୍ୟା ଆଉଟ୍ପୁଟ୍ ହୁଏ ଏବଂ ଅ-ଶୂନ୍ୟ ଏକ୍ସିଟ୍ କୋଡ୍ ପ୍ରଦାନ କରାଯାଏ। `--sslmode` / `--no-tls` ଦୁଇ ପାର୍ଶ୍ୱରେ ମଧ୍ୟ ବ୍ୟବହୃତ ହୁଏ।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` ଏବଂ `pg_billing_usage_daily` ପାଇଁ କେବଳ ପଢ଼ିବା କ୍ୱେରୀ। ବୈଶ୍ୱିକ ଫର୍ମାଟ୍ `table` ହେଲେ, `export` ସ୍ୱୟଂଚାଳିତ ଭାବେ CSV କୁ ଫିଲବକ୍ କରିବ; `--format json` ବ୍ୟବହାର କରି JSONରେ ଏକ୍ସପୋର୍ଟ କରାଯାଇପାରିବ।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

କ୍ରମାନୁସାରେ PD ସଂସ୍କରଣ, API v2 କୀ-ସ୍ପେସ୍ ଅବସ୍ଥା, Region ସଂଖ୍ୟା, Store ତାଲିକା (PD `slow_score` ଯୋଗାଇଲେ ଏହାକୁ ମଧ୍ୟ ଯାଞ୍ଚ କରାଯିବ), ଏବଂ PostgreSQL ପୋର୍ଟର ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ସଂଯୋଗ ଓ `SSLRequest` ପ୍ରତିକ୍ରିୟା ଯାଞ୍ଚ କରାଯିବ। PD, TiKV (Region ସଂଖ୍ୟା କିମ୍ବା Store ଅବସ୍ଥା) କିମ୍ବା PostgreSQL ଯାଞ୍ଚ ବିଫଳ ହେଲେ, କିମ୍ବା କୀ-ସ୍ପେସ୍ ଅନୁପସ୍ଥିତ/ଅକ୍ଷମ, Store ଅଫ୍‌ଲାଇନ୍/ଟୁମ୍ବଷ୍ଟୋନ୍ ହୋଇଥିଲେ, କିମ୍ବା `slow_score` 1 ଠାରୁ ଅଧିକ ହେଲେ, ପ୍ରୋଗ୍ରାମ୍ ଏକ ଅଶୂନ୍ୟ ଏକ୍ଜିଟ୍ କୋଡ୍ ଫେରାଇବ; ତଥାପି ସମ୍ପୂର୍ଣ୍ଣ ଡାୟାଗ୍ନୋଷ୍ଟିକ୍ ଆଉଟ୍‌ପୁଟ୍ ଉତ୍ପନ୍ନ ହେବ।

## TLS ସମ୍ବନ୍ଧୀୟ ବ୍ୟାଖ୍ୟା

- `disable`: କେବଳ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ `StartupMessage` ପଠାଯାଏ।
- `allow`: ପ୍ରଥମେ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ `StartupMessage` ପଠାଯାଏ; ଯଦି ସର୍ଭର ଅସ୍ୱୀକାର କରେ (ଯଥା `28000` ପ୍ରତିକ୍ରିୟା), ତେବେ ପୁନଃ ସଂଯୋଗ କରି `SSLRequest` ଦ୍ୱାରା TLS କୁ ଉନ୍ନୀତ କରାଯାଏ। libpq ଆଚରଣ ସହ ସମ୍ମିଳିତ।
- `prefer`: ପ୍ରଥମେ `SSLRequest` ପଠାଯାଏ; ଯଦି ସର୍ଭର ଗ୍ରହଣ କରେ ତେବେ TLS କୁ ଉନ୍ନୀତ ହୁଏ, ଯଦି ଅସ୍ୱୀକୃତ କିମ୍ବା ହ୍ୟାଣ୍ଡସେକ୍ ହିଆପା କରେ ତେବେ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ ସଂଯୋଗକୁ ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରାଯାଏ।
- `require`: TLS କୁ ଉନ୍ନୀତ କରିବା ଅବଶ୍ୟକ, କିନ୍ତୁ ସର୍ଟିଫିକେଟ୍ ପ୍ରମାଣିତ ନହୁଏ (libpq ସେମାନ୍ତିକ୍ସ ସହ ସମ୍ମିଳିତ)।
- `verify-ca`: ସର୍ଟିଫିକେଟ୍ ଚେନ୍ ପ୍ରମାଣିତ ହୁଏ, କିନ୍ତୁ ହୋଷ୍ଟନେମ୍ ପ୍ରମାଣିତ ନହୁଏ; `verify-full`: ସର୍ଟିଫିକେଟ୍ ଚେନ୍ ଏବଂ ହୋଷ୍ଟନେମ୍ ଉଭୟ ପ୍ରମାଣିତ ହୁଏ। ପ୍ରଥମେ `SSL_CERT_FILE` ରୁ ରୁଟ୍ ସର୍ଟିଫିକେଟ୍ ପଢ଼ାଯାଏ; ଯଦି ମିଳେ ନାହିଁ, ତେବେ କ୍ରମେ ସାଧାରଣ ସିଷ୍ଟମ୍ ସର୍ଟିଫିକେଟ୍ ପ୍ୟାକ୍ (Debian, RHEL, Alpine ଏବଂ ଅନ୍ୟାନ୍ୟ ପାଥ୍) ଚେଷ୍ଟା କରାଯାଏ, ଶେଷରେ `SSL_CERT_DIR` ଡିରେକ୍ଟୋରୀକୁ ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରାଯାଏ।

## ଜଣାଶୁଣା ସୀମାବଧୁକ

- `repl slot-status` ଯେଉଁଟି `pg_replication_slots` ର ମୌଳିକ LSN ପ୍ରଦର୍ଶନ କରେ; `pgoutput` ଏବଂ TiKV `ResolvedTs` ର ଏଣ୍ଡ୍-ଟୁ-ଏଣ୍ଡ୍ ବିଳମ୍ବ ପାଇଁ TiKV/CDC ରନଟାଇମ୍ ସହିତ ପ୍ରତ୍ୟକ୍ଷ ସଂଯୋଗ ଆବଶ୍ୟକ, ଯାହା ଏ CLI ରେ ସ୍ଥାପିତ ନାହିଁ।
- `doctor` PD, କିଆସ୍ପେସ୍, ମୋଟ Region ସଂଖ୍ୟା, Store ସ୍ୱାସ୍ଥ୍ୟ ଅବସ୍ଥା (PD ଦ୍ୱାରା ପ୍ରଦତ୍ତ `slow_score` ସହିତ) ଏବଂ PG ପୋର୍ଟ ପ୍ରାପ୍ୟତା ରିପୋର୍ଟ କରେ; ଟେବୁଲ୍-ସ୍ତରୀୟ Region ବିତରଣ ଏବଂ ହଟସ୍ପଟ୍ ଡିଟେକ୍ସନ୍ ପାଇଁ ଅତିରିକ୍ତ PD ପରିସଂଖ୍ୟାନ ଇଣ୍ଟରଫେସ୍ ଆବଶ୍ୟକ।

## ପରୀକ୍ଷଣ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ପରୀକ୍ଷା ଆବୃତ୍ତି ପରିସର:

- `clap_args` ପାର୍ସିଙ୍ଗ, `serde_nt` କନଫିଗ୍ ପ୍ରିଅରାଇଟି, `--sslmode` / `--no-tls` ଏବଂ `role@org` ଟାର୍ଗେଟ୍ ଫର୍ମାଟ୍।
- SQL ଜେନରେସନ୍, ଦୈର୍ଘ୍ୟ ପାର୍ସିଙ୍ଗ, JSON/CSV ଫର୍ମାଟିଂ ଏବଂ ହାସ୍ କସ୍ଟିଂ ଲଞ୍ଜିକ୍।
- `pg/net` ଲିଷ୍ଟେନର ଉପରେ ନିର୍ମିତ ହାଏଲ୍ୱେଟ୍ PG Wire ସିମୁଲେଟେଡ୍ ରେସପୋଣ୍ଡର: ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ ଏବଂ SCRAM-SHA-256 ଅଥେଣ୍ଟିକେସନ୍, `shell -c`, `billing current`, `org create` DDL ପାସ୍-ଥ୍ରୁ ପ୍ରମାଣନ ଏବଂ `42501` ପାସ୍-ଥ୍ରୁ ସହାୟକ।
- `sslmode=allow` ରେ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ ସଂଯୋଗ `28000` ତ୍ରୁଟି ଦ୍ୱାରା ଅସ୍ୱୀକୃତ ହେବାପରେ ପୁନଃ ସଂଯୋଗ କରି TLS କୁ ଉନ୍ନୀତ ହୁଏ; `hash_page` ତ୍ରୁଟି ଘଟିଲେ ମଧ୍ୟ ସଂଯୋଗ ପୁନଃବ୍ୟବହାର ଯୋଗ୍ୟ।
- PD ଏବଂ PG ଏଣ୍ଡପଏଣ୍ଟ ସିମୁଲେଟ୍ କରାଯାଏ, ଯେତେବେଳେ Store ଅଫଲାଇନ୍ କିମ୍ବା ଅଭାରଣ ଅବସ୍ଥାରେ, Region ଗଣନା ଅଭାବ, କିମ୍ବା ଆବଶ୍ୟକୀୟ TLS ଅସ୍ୱୀକୃତ ହେଲେ, `doctor` କୁ ନ-ଶୂନ୍ ଇକ୍ସିଟ୍ କୋଡ୍ ଦେଉଛି କି ନାହିଁ ପ୍ରମାଣିତ କରିବା ପାଇଁ।
