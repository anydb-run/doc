# anydb_cli

`anydb` ହେଉଛି anydb ପାଇଁ ଏକୀକୃତ କମାଣ୍ଡ-ଲାଇନ୍ ପ୍ରବେଶବିନ୍ଦୁ: ଏହା PostgreSQL v3 ପାଇଁ ଏକ ଶୁଦ୍ଧ-Rust ଇଣ୍ଟରାକ୍ଟିଭ୍ କ୍ଲାଏଣ୍ଟ ଏବଂ ସଂସ୍ଥା, ଡାଟାବେସ୍, ଭୂମିକା, ରେପ୍ଲିକେସନ୍ ଓ ବିଲିଂ ପାଇଁ ଏକ-ସ୍ଥାନୀୟ ପରିଚାଳନା ଉପକରଣ। ବାଇନାରିର ନାମ `anydb`, କ୍ରେଟ୍‌ର ନାମ `anydb_cli`, ଏବଂ ଏହା ଜାଣିଶୁଣି `app/embed` ଉପରେ ନିର୍ଭର କରେନାହିଁ, ଯାହାଦ୍ୱାରା ଏହାକୁ ଏମ୍ବେଡେଡ୍ ଇଞ୍ଜିନ୍ ସହ ସମାନ୍ତରାଳ ଭାବେ ବିଲ୍ଡ କରାଯାଇପାରିବ।

ପ୍ରୋଟୋକଲ୍ ସ୍ତରଟି [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)ରୁ ଫ୍ରେମିଂ ଏବଂ TLS ଟ୍ରାନ୍ସପୋର୍ଟକୁ, ଏବଂ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)ରୁ ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍, SCRAM-SHA-256, `RowDescription` ଓ `DataRow`ର ଏନ୍‌କୋଡିଂ/ଡିକୋଡିଂକୁ ସିଧାସଳଖ ପୁନଃବ୍ୟବହାର କରେ। କୀସ୍ପେସ୍ ଏବଂ ହେଲ୍ଥ-ଚେକ୍ କମାଣ୍ଡଗୁଡ଼ିକ PD HTTP API v2 ମାଧ୍ୟମରେ ପହଞ୍ଚଯୋଗ୍ୟ ଏବଂ ସେଗୁଡ଼ିକ ପାଇଁ TiKV କ୍ଲାଏଣ୍ଟ ରନ୍‌ଟାଇମ୍ ଆରମ୍ଭ କରିବା ଆବଶ୍ୟକ ନୁହେଁ।

## ବୈଶିଷ୍ଟ୍ୟ

- ଏକ-କୋର୍ `hio` ରନ୍‌ଟାଇମ୍‌ରେ କନେକ୍ସନ୍, TLS ଏବଂ PD HTTP ଅନୁରୋଧ ସବୁ ବର୍ତ୍ତମାନର କୋର୍‌ରେ ହିଁ ସମ୍ଭାଳାଯାଏ, ଯେଉଁଠାରେ ଥ୍ରେଡ୍‌ଗୁଡ଼ିକ ମଧ୍ୟରେ କୌଣସି ସେୟାର୍ଡ ଷ୍ଟେଟ୍ ନଥାଏ।
- `clap_args` କମାଣ୍ଡ-ଲାଇନ୍ ପାର୍ସିଂକୁ ସମ୍ଭାଳେ ଏବଂ ସ୍ୱୟଂଚାଳିତ `--version` / `--help`କୁ ସମର୍ଥନ କରେ; ପ୍ରତ୍ୟେକ ସବ୍‌କମାଣ୍ଡର ନିଜସ୍ୱ ସମର୍ପିତ ସହାୟତା ପୃଷ୍ଠା ରହିଛି।
- `serde_nt` NestedText କନଫିଗରେସନ୍ ପଢ଼େ; ପ୍ରାଥମିକତାର କ୍ରମ ନିର୍ଦ୍ଧାରିତ ଭାବେ କମାଣ୍ଡ ଲାଇନ୍ > ପରିବେଶ ଚଳକ > `.nt` > ଡିଫଲ୍ଟ।
- ପ୍ରମାଣୀକରଣ କ୍ଲିୟାର୍‌ଟେକ୍ସ୍ଟ, MD5 ଏବଂ SCRAM-SHA-256 (RFC 5802 / 7677)କୁ ସମର୍ଥନ କରେ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ଏବଂ `--no-tls` ଟ୍ରାନ୍ସପୋର୍ଟ ସୁରକ୍ଷାକୁ ନିୟନ୍ତ୍ରଣ କରେ; `--no-tls`ର ପ୍ରାଥମିକତା ସର୍ବାଧିକ।
- ଫଳାଫଳଗୁଡ଼ିକ ସମାନ ଭାବେ ସଜାଯାଇଥିବା ଟେବୁଲ୍, CSV କିମ୍ବା JSON ରୂପରେ ଆଉଟ୍‌ପୁଟ୍ ହୁଏ; JSONରେ ପୂର୍ଣ୍ଣସଂଖ୍ୟା, ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟ ସଂଖ୍ୟା ଏବଂ ବୁଲିୟାନ୍‌ଗୁଡ଼ିକ ନିଜର ମୂଳ ପ୍ରକାର ବଜାୟ ରଖନ୍ତି, ଯେତେବେଳେ ଅନ୍ୟ ସମସ୍ତ ମୂଲ୍ୟକୁ ଷ୍ଟ୍ରିଂ ଭାବେ ଜାରି କରାଯାଏ।
- ସର୍ଭର୍‌ରୁ `42501` ଫେରାଇ ଦିଆଗଲେ, ପ୍ରକ୍ରିୟାଟି ଅଶୂନ୍ୟ କୋଡ୍ ସହ ବନ୍ଦ ହୋଇଯାଏ ଏବଂ କାର୍ଯ୍ୟକାରୀ HINT ମୁଦ୍ରଣ କରେ।

## ବିଲ୍ଡ ଓ ଚାଲୁ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ଆପଣ ଏହାକୁ ସିଧାସଳଖ ମଧ୍ୟ ଚାଲାଇପାରିବେ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ବୈଶ୍ୱିକ ବିକଳ୍ପ

| ବିକଳ୍ପ | ବିବରଣୀ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ଠିକଣା, ଡିଫଲ୍ଟ `127.0.0.1` |
| `--port <PORT>` | ପୋର୍ଟ, ଡିଫଲ୍ଟ `5432` |
| `--user <USER>` | ଲଗ୍‌ଇନ୍ ଭୂମିକା, ଯାହାକୁ `role@org` ରୂପରେ ଲେଖାଯାଇପାରେ |
| `--password <PASSWORD>` | ପାସ୍‌ୱାର୍ଡ; ଯଦି ପ୍ରଦାନ କରାଯାଏନାହିଁ, `PGPASSWORD`ରୁ ପଢ଼ାଯିବ |
| `--database <DATABASE>` | ଲକ୍ଷ୍ୟ ଡାଟାବେସ୍ |
| `--org <ORG>` | ସେସନ୍ ସଂସ୍ଥା; `role@org`ରେ ଥିବା ସଂସ୍ଥା ଅପେକ୍ଷା ଏହାର ପ୍ରାଥମିକତା ଅଧିକ |
| `--keyspace-prefix <PREFIX>` | API v2 କୀସ୍ପେସ୍ ପ୍ରିଫିକ୍ସ, ଡିଫଲ୍ଟ `anydb` |
| `--pd <PD>` | PD HTTP ଠିକଣା, ଡିଫଲ୍ଟ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode`କୁ ଅଣଦେଖା କରି କ୍ଲିୟରଟେକ୍ସ୍ଟ୍ ବ୍ୟବହାରକୁ ବାଧ୍ୟ କରେ |
| `--format <FORMAT>` | `table`, `json`, `csv`; ଡିଫଲ୍ଟ `table` |
| `--config <PATH>` | ଏକ `.nt` କନଫିଗରେସନ୍ ଫାଇଲ୍ ପଢ଼ି ଆଣେ |

ସ୍ପଷ୍ଟ ଭାବେ ଯୋଗ କରାଯାଇଥିବା `--keyspace-prefix`କୁ anydbd ପାଖରେ `keyspace` ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍ ଭାବେ ପଠାଯାଏ ଏବଂ ଏହାକୁ `keyspace` / `doctor` ସବ୍‌କମାଣ୍ଡଗୁଡ଼ିକ ମଧ୍ୟ PD API v2କୁ ଆକ୍ସେସ୍ କରିବା ପାଇଁ ବ୍ୟବହାର କରନ୍ତି।

ଲଗଇନ୍ ରାଉଟିଂ `pg/server` ସହ ସମନ୍ୱିତ:

1. `--org`କୁ `org` ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍ ଏବଂ `options=-c org=...` ମାଧ୍ୟମରେ ପଠାଯାଏ।
2. `--user role@org` ସଂଯୁକ୍ତ ରୋଲ୍ ନାମକୁ ସିଧାସଳଖ ସର୍ଭର୍‌କୁ ରିଜଲ୍ୟୁସନ୍ ପାଇଁ ପଠାଏ।
3. TLS SNI `--host` ବ୍ୟବହାର କରେ; ଯେତେବେଳେ ଏକ ସର୍ଟିଫିକେଟ୍ `<org>.domain` ପରମ୍ପରାକୁ ଅତିକ୍ରମ କରେ, ସର୍ଭର୍ ସବୁଠାରୁ ବାମ ଲେବଲ୍‌ରୁ orgକୁ ରିଜଲ୍ୟୁ କରେ।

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

`default_org_timeout` କେବଳ `org create` / `org set-timeout`ରେ ସ୍ପଷ୍ଟ ଭାବେ କୌଣସି ଟାଇମ୍‌ଆଉଟ୍ ପାରାମିଟର୍ ନଥିଲେ `statement_timeout` ପାଇଁ ଫଲ୍‌ବ୍ୟାକ୍ ଭାବେ କାମ କରେ। CLI କୌଣସି ବୈଶ୍ୱିକ କଠୋର ସୀମା ଲାଗୁ କରେ ନାହିଁ; ପ୍ରଭାବୀ ସୀମା ହେଉଛି org, ଡାଟାବେସ୍, ରୋଲ୍ ଏବଂ ସେସନ୍ ସ୍ତରଗୁଡ଼ିକ ମଧ୍ୟରୁ ସବୁଠାରୁ କମ୍ ଅଶୂନ୍ୟ ମୂଲ୍ୟ।

## ସବ୍‌କମାଣ୍ଡଗୁଡ଼ିକ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`କୁ ପୁନରାବୃତ୍ତି କରାଯାଇପାରେ। ଇଣ୍ଟରାକ୍ଟିଭ୍ ମୋଡ୍‌ରେ ସ୍ତରଗୁଡ଼ିକ `;`ରେ ସମାପ୍ତ ହୁଏ, ଏବଂ `\q`, `quit`, କିମ୍ବା `exit` ସେସନ୍‌କୁ ସମାପ୍ତ କରେ। `RowDescription` ଏବଂ `DataRow`କୁ ପ୍ରୋଟୋକଲ୍ ସ୍ତର ଦ୍ୱାରା ସିଧାସଳଖ ପାର୍ସ କରାଯାଏ; ଟେବୁଲ୍ ମୋଡ୍ କଲମ୍‌ର ଚଉଡ଼ା ଗଣନା କରିବା ପାଇଁ ଧାଡ଼ୀଗୁଡ଼ିକୁ ସଂଗ୍ରହ କରେ; CSV / JSON ମଧ୍ୟ ସମର୍ଥିତ।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ଡିଫଲ୍ଟରେ କେବଳ ଲୋଡ୍ କାର୍ଯ୍ୟ କରେ; keyspace ଅନୁପସ୍ଥିତ ଥିଲେ, `POST /pd/api/v2/keyspaces` ଅନୁରୋଧ ପଠାଇବା ପାଇଁ `--auto-create` ଯୋଗ କରନ୍ତୁ। ଅବସ୍ଥା `ENABLED` ନୁହେଁ ଥିଲେ `state` ଅଶୂନ୍ୟ ଏକ୍ଜିଟ୍ କୋଡ୍ ଫେରାଏ।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ବର୍ତ୍ତମାନର ସେସନ୍‌ରେ `SET anydb.org` କାର୍ଯ୍ୟକ୍ରିୟା କରେ ଏବଂ ପ୍ରକ୍ରିୟା ସମାପ୍ତ ହେବା ପରେ ଏହା ସ୍ଥାୟୀ ରହେ ନାହିଁ; ପରବର୍ତ୍ତୀ କମାଣ୍ଡଗୁଡ଼ିକ ସ୍ପଷ୍ଟ ଭାବେ `--org acme` ପାସ୍ କରିବା ଉଚିତ।

ଟାଇମଆଉଟ୍ ପାରାମିଟରଗୁଡ଼ିକ `ms`, `s`, `m`, `h`, ଏବଂ `d` ସଫିକ୍ସକୁ ସମର୍ଥନ କରେ, ଯାହା `CREATE ORG ... WITH (...)` କିମ୍ବା `ALTER ORG ... SET (...)` ଜେନେରେଟ୍ କରେ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ଯେତେବେଳେ `SET` ବର୍ତ୍ତମାନର org କ୍ୟାପ୍‌କୁ ଅତିକ୍ରମ କରେ କିମ୍ବା intra-org କ୍ୟାପ୍‌କୁ `0`ରେ ସେଟ୍ କରେ, ସର୍ଭର `42501` ଫେରାଏ; CLI ଏହାକୁ ଯେପରି ଥାଏ ସେପରି ପ୍ରଦର୍ଶନ କରେ ଏବଂ ମୂଲ୍ୟକୁ କମାଇବା କିମ୍ବା `OrgAdmin`ଙ୍କ ସହ ଯୋଗାଯୋଗ କରିବାକୁ ପରାମର୍ଶ ଦେଇଥାଏ। `RESET` କରିବା ଫଳରେ ଚାଇଲ୍ଡ ଲେୟର୍ ପୁନର୍ବାର org କ୍ୟାପ୍‌କୁ ଇନ୍‌ହେରିଟ୍ କରେ।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ରୋଲ୍‌ଗୁଡ଼ିକ `SYS_META_ROLE`ରେ (ଫିଜିକାଲ୍ ଟେବୁଲ୍ 14) ସଂରକ୍ଷିତ ହୁଏ ଏବଂ org ଅନୁସାରେ ପୃଥକ ରହେ; ସମାନ ନାମର ଏକ ରୋଲ୍ ଅନ୍ୟ orgଗୁଡ଼ିକରେ ଦୃଶ୍ୟମାନ ହୁଏ ନାହିଁ। `--conn-limit` ଏବଂ ଟାଇମଆଉଟ୍ କ୍ୟାପ୍‌ଗୁଡ଼ିକ ମଧ୍ୟ org ସିଲିଂ ଦ୍ୱାରା ସୀମିତ ହୁଏ।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) ମାଧ୍ୟମରେ କୀସେଟ୍ ପେଜିନେସନ୍ କରେ, ଏବଂ O(1) ମେମୋରି ସହିତ ଧାଡ଼ି ଧାଡ଼ି ଭାବେ ଷ୍ଟ୍ରିମିଂରେ ଏକ 256-ବିଟ୍ ନିର୍ଦ୍ଧାରିତ XOF ହ୍ୟାଶ୍ (`ihash`) ଗଣନା କରେ। ପ୍ରତ୍ୟେକ ବ୍ଲକ୍‌ରେ ଧାଡ଼ି ସଂଖ୍ୟା ଏବଂ ହ୍ୟାଶ୍ ତୁଳନା କରାଯାଏ; ପ୍ରଥମ ବିସଙ୍ଗତିରେ ସଂପୂର୍ଣ୍ଣ ହୋଇଥିବା ଧାଡ଼ି ସଂଖ୍ୟା ପ୍ରଦର୍ଶନ କରାଯାଏ ଏବଂ ଶୂନ୍ୟ ବ୍ୟତୀତ ଏକ ଏକ୍ସିଟ୍ କୋଡ୍ ଫେରାଯାଏ। `--sslmode` / `--no-tls` ଉଭୟ ପ୍ରାନ୍ତରେ ଏକାସାଙ୍ଗେ ପ୍ରୟୋଗ ହୁଏ।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, ଏବଂ `pg_billing_usage_daily` ଉପରେ କେବଳ-ପଢ଼ା କ୍ୱେରି। ଗ୍ଲୋବାଲ୍ ଫର୍ମାଟ୍ `table` ହେଲେ `export` ସ୍ୱୟଂଚାଳିତ ଭାବେ CSVକୁ ଫଲ୍‌ବ୍ୟାକ୍ କରେ; JSON ଭାବେ ଏକ୍ସପୋର୍ଟ କରିବାକୁ `--format json` ବ୍ୟବହାର କରନ୍ତୁ।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

କ୍ରମାନୁସାରେ PD ସଂସ୍କରଣ, API v2 କିସ୍ପେସ୍ ସ୍ଥିତି, Region ସଂଖ୍ୟା, Store ତାଲିକା (PD ଦ୍ୱାରା ଯୋଗାଯାଇଥିଲେ `slow_score` ସହିତ), ଏବଂ PostgreSQL ପୋର୍ଟରେ plaintext ସଂଯୋଗ ସହିତ `SSLRequest` ପ୍ରତିକ୍ରିୟା ଯାଞ୍ଚ କରେ। PD, TiKV (Region ସଂଖ୍ୟା କିମ୍ବା Store ସ୍ଥିତି), କିମ୍ବା PostgreSQL ପ୍ରୋବ୍ ବିଫଳ ହେଲେ, କିମ୍ବା କୌଣସି keyspace ଅନୁପସ୍ଥିତ କିମ୍ବା ଅକ୍ଷମ ହୋଇଥିଲେ, କୌଣସି Store ଅଫ୍‌ଲାଇନ୍ କିମ୍ବା tombstoned ହୋଇଥିଲେ, କିମ୍ବା `slow_score` 1 ଅତିକ୍ରମ କଲେ, ଶୂନ୍ୟ ବ୍ୟତୀତ exit code ଫେରାଯାଏ; ତଥାପି ସମ୍ପୂର୍ଣ୍ଣ ଡାୟାଗ୍ନୋଷ୍ଟିକ୍ ଆଉଟପୁଟ୍ ଉତ୍ପନ୍ନ ହୁଏ।

## TLS ସୂଚନା

- `disable`: କେବଳ plaintext `StartupMessage` ପଠାଏ।
- `allow`: ପ୍ରଥମେ plaintext `StartupMessage` ପଠାଏ; ସର୍ଭର ଏହାକୁ ପ୍ରତ୍ୟାଖ୍ୟାନ କଲେ (ଯେପରି `28000`), ପୁନଃସଂଯୋଗ କରି `SSLRequest` ମାଧ୍ୟମରେ TLSକୁ ଅପଗ୍ରେଡ୍ କରେ। libpq ସହ ସୁସଙ୍ଗତ।
- `prefer`: ପ୍ରଥମେ `SSLRequest` ପଠାଏ; ସର୍ଭର ଗ୍ରହଣ କଲେ TLSକୁ ଅପଗ୍ରେଡ୍ କରେ, ପ୍ରତ୍ୟାଖ୍ୟାନ କିମ୍ବା ହ୍ୟାଣ୍ଡସେକ୍ ବିଫଳ ହେଲେ plaintextକୁ ଫେରିଯାଏ।
- `require`: TLS ଅପଗ୍ରେଡ୍ ବାଧ୍ୟତାମୂଳକ, କିନ୍ତୁ ସର୍ଟିଫିକେଟ୍ ଯାଞ୍ଚ କରାଯାଏ ନାହିଁ (libpq ସେମାଣ୍ଟିକ୍ସ ସହ ସୁସଙ୍ଗତ)।
- `verify-ca`: ସର୍ଟିଫିକେଟ୍ ଶୃଙ୍ଖଳାକୁ ଯାଞ୍ଚ କରେ, କିନ୍ତୁ hostnameକୁ ନୁହେଁ; `verify-full`: ଶୃଙ୍ଖଳା ଓ hostname ଉଭୟକୁ ଯାଞ୍ଚ କରେ। ମୂଳ ସର୍ଟିଫିକେଟ୍ ପ୍ରଥମେ `SSL_CERT_FILE`ରୁ ପଢ଼ାଯାଏ; ନହେଲେ ସାଧାରଣ ସିଷ୍ଟମ୍ ବଣ୍ଡଲ୍‌ଗୁଡ଼ିକ (Debian, RHEL, Alpine, ଏବଂ ଅନ୍ୟାନ୍ୟ ପଥ) କ୍ରମାନୁସାରେ ଯାଞ୍ଚ କରାଯାଏ, ଶେଷରେ `SSL_CERT_DIR` ଡିରେକ୍ଟୋରିକୁ ଫଲ୍‌ବ୍ୟାକ୍ କରାଯାଏ।

## ଜଣାଶୁଣା ସୀମାବଦ୍ଧତା

- `repl slot-status` `pg_replication_slots`ରୁ raw LSN ଆଉଟପୁଟ୍ କରେ; `pgoutput` ଏବଂ TiKV `ResolvedTs` ପାଇଁ ଏଣ୍ଡ-ଟୁ-ଏଣ୍ଡ ଲେଟେନ୍ସି ପାଇଁ TiKV/CDC ରନ୍‌ଟାଇମ୍‌କୁ ସିଧାସଳଖ ସଂଯୋଗ ଆବଶ୍ୟକ, ଯାହା ଏହି CLI ସ୍ଥାପନ କରେ ନାହିଁ।
- `doctor` PD, keyspace, ମୋଟ Region ସଂଖ୍ୟା, Store ସ୍ୱାସ୍ଥ୍ୟ (PD ଦ୍ୱାରା ଉପଲବ୍ଧ କରାଯାଇଥିବା `slow_score` ସହିତ), ଏବଂ PG ପୋର୍ଟର ପହଞ୍ଚଯୋଗ୍ୟତା ରିପୋର୍ଟ କରେ; ପ୍ରତି-ଟେବୁଲ୍ Region ବଣ୍ଟନ ଏବଂ ହଟ୍‌ସ୍ପଟ୍ ଚିହ୍ନଟ ପାଇଁ ଅତିରିକ୍ତ PD ଷ୍ଟାଟିଷ୍ଟିକ୍ସ ଇଣ୍ଟରଫେସ୍ ଆବଶ୍ୟକ।

## ପରୀକ୍ଷଣ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ପରୀକ୍ଷଣ ଆବରଣ:

- `clap_args` ପାର୍ସିଂ, `serde_nt` କନଫିଗରେସନ୍ ଅଗ୍ରାଧିକାର, `--sslmode` / `--no-tls`, ଏବଂ `role@org` ଟାର୍ଗେଟ୍ ଫର୍ମାଟିଂ।
- SQL ଜେନେରେସନ୍, ଅବଧି ପାର୍ସିଂ, JSON/CSV ଫର୍ମାଟିଂ, ଏବଂ ହ୍ୟାଶ୍ ଚଙ୍କିଂ ଲଜିକ୍।
- `pg/net` ଲିସେନର୍ ଉପରେ ନିର୍ମିତ ଏକ ହାଲୁକା mock PG Wire ରେସ୍ପୋଣ୍ଡର୍: cleartext ଏବଂ SCRAM-SHA-256 ପ୍ରମାଣୀକରଣ, `shell -c`, `billing current`, `org create` DDL ପାସ୍‌ଥ୍ରୁ ଯାଞ୍ଚ, ଏବଂ `42501` ପାସ୍‌ଥ୍ରୁ।
- `sslmode=allow` plaintextକୁ `28000` ସହିତ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯିବା ପରେ ପୁନଃସଂଯୋଗ କରି TLSକୁ ଅପଗ୍ରେଡ୍ କରେ; `hash_page` ତ୍ରୁଟି ପରେ ମଧ୍ୟ ସଂଯୋଗ ପୁନଃବ୍ୟବହାରଯୋଗ୍ୟ ରହେ।
- Simulates PD ଏବଂ PG ଏଣ୍ଡପଏଣ୍ଟଗୁଡ଼ିକୁ ଏହା ଯାଞ୍ଚ କରିବା ପାଇଁ ଯେ, ଯେତେବେଳେ କୌଣସି Store ଅଫ୍‌ଲାଇନ୍ କିମ୍ବା ଓଭରଲୋଡ୍ ହୋଇଥାଏ, Region ସଂଖ୍ୟା ଅନୁପସ୍ଥିତ ଥାଏ, କିମ୍ବା ଆବଶ୍ୟକ TLS ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯାଏ, ସେତେବେଳେ `doctor` ଏକ ଅଶୂନ୍ୟ ଏକ୍ଜିଟ୍ କୋଡ୍ ଫେରାଇଥାଏ।
