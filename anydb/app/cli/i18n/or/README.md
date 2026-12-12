# anydb_cli

`anydb` ହେଉଛି anydbର ଏକକ କମାଣ୍ଡ-ଲାଇନ୍ ପ୍ରବେଶଦ୍ୱାର: ଏହା ଶୁଦ୍ଧ Rustରେ କାର୍ଯ୍ୟାନ୍ୱିତ PostgreSQL v3 ଇଣ୍ଟରାକ୍ଟିଭ୍ କ୍ଲାଏଣ୍ଟ ହେବା ସହିତ ଟେନାଣ୍ଟ, ଡାଟାବେସ୍, ରୋଲ୍, ରେପ୍ଲିକେସନ୍ ଓ ବିଲିଂ ପାଇଁ ଏକକ ଓପରେସନ୍ ଓ ରକ୍ଷଣାବେକ୍ଷଣ ଉପକରଣ ମଧ୍ୟ। ବାଇନାରିର ନାମ `anydb`, crateର ନାମ `anydb_cli` ଏବଂ ଏହା ଜାଣିଶୁଣି `app/embed` ଉପରେ ନିର୍ଭରଶୀଳ ନୁହେଁ, ତେଣୁ ଏହାକୁ ଏମ୍ବେଡେଡ୍ ଇଞ୍ଜିନ୍ ସହ ସମାନ୍ତରାଳ ଭାବେ ବିଲ୍ଡ କରାଯାଇପାରିବ।

ପ୍ରୋଟୋକଲ୍ ସ୍ତରଟି ସିଧାସଳଖ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)ର ଫ୍ରେମ୍ ବିଭାଜନ ଓ TLS ଟ୍ରାନ୍ସମିସନ୍, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)ର ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍, SCRAM-SHA-256, `RowDescription` ଓ `DataRow` ଏନ୍‌କୋଡିଂ/ଡିକୋଡିଂକୁ ପୁନଃବ୍ୟବହାର କରେ। keyspace ଓ ଇନ୍‌ସ୍ପେକ୍ସନ୍ କମାଣ୍ଡଗୁଡ଼ିକ PD HTTP API v2 ମାଧ୍ୟମରେ ଆକ୍ସେସ୍ ହୁଏ; TiKV କ୍ଲାଏଣ୍ଟ ରନ୍‌ଟାଇମ୍ ଚାଲୁ କରିବା ଆବଶ୍ୟକ ନୁହେଁ।

## ବୈଶିଷ୍ଟ୍ୟ

- ଏକକ-କୋର୍ `hio` ରନ୍‌ଟାଇମ୍‌ରେ କନେକ୍ସନ୍, TLS ଓ PD HTTP ଅନୁରୋଧ ସବୁ ବର୍ତ୍ତମାନ କୋର୍‌ରେ ସମ୍ପୂର୍ଣ୍ଣ ହୁଏ; ଥ୍ରେଡ୍‌ଗୁଡ଼ିକ ମଧ୍ୟରେ କୌଣସି ସେୟାର୍ କରାଯାଇଥିବା ସ୍ଥିତି ନଥାଏ।
- `clap_args` କମାଣ୍ଡ-ଲାଇନ୍ ପାର୍ସିଂ ଦାୟିତ୍ୱ ନିଏ ଏବଂ ସ୍ୱୟଂଚାଳିତ `--version` / `--help`କୁ ସମର୍ଥନ କରେ; ପ୍ରତ୍ୟେକ ସବ୍‌କମାଣ୍ଡର ସ୍ୱତନ୍ତ୍ର ସହାୟତା ପୃଷ୍ଠା ରହିଛି।
- `serde_nt` NestedText କନଫିଗରେସନ୍ ପଢ଼େ; ପ୍ରାଥମିକତା କ୍ରମ ସ୍ଥିର ଭାବେ କମାଣ୍ଡ-ଲାଇନ୍ > ପରିବେଶ ଚଳ > `.nt` > ଡିଫଲ୍ଟ ମୂଲ୍ୟ।
- ପ୍ରମାଣୀକରଣ cleartext, MD5 ଓ SCRAM-SHA-256 (RFC 5802 / 7677)କୁ ସମର୍ଥନ କରେ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ଓ `--no-tls` ଟ୍ରାନ୍ସମିସନ୍ ସୁରକ୍ଷା ନିୟନ୍ତ୍ରଣ କରେ; `--no-tls`ର ପ୍ରାଥମିକତା ସର୍ବାଧିକ।
- ଫଳାଫଳକୁ ଏକକ ଭାବେ ସଜାଡ଼ା ସାରଣୀ, CSV କିମ୍ବା JSONରେ ଆଉଟ୍‌ପୁଟ୍ କରାଯାଏ; JSONରେ ପୂର୍ଣ୍ଣସଂଖ୍ୟା, ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟ ଓ ବୁଲିୟାନ୍ ମୂଲ୍ୟଗୁଡ଼ିକ ମୂଳ ପ୍ରକାରରେ ରହେ, ଅନ୍ୟ ସବୁକୁ ଷ୍ଟ୍ରିଙ୍ଗ୍ ଭାବେ ଆଉଟ୍‌ପୁଟ୍ କରାଯାଏ।
- `42501` ସର୍ଭର୍‌ରୁ ଫେରାଇଲେ, ପ୍ରକ୍ରିୟାଟି ଅଶୂନ୍ୟ ଏକ୍‌ଜିଟ୍ କୋଡ୍ ସହ ବନ୍ଦ ହୁଏ ଏବଂ କାର୍ଯ୍ୟକାରୀ HINT ମୁଦ୍ରଣ କରେ।

## ବିଲ୍ଡ ଓ ଚାଲୁ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ସିଧାସଳଖ ମଧ୍ୟ ଚାଲୁ କରାଯାଇପାରେ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ବୈଶ୍ୱିକ ବିକଳ୍ପ

| ବିକଳ୍ପ | ବିବରଣୀ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ଠିକଣା, ଡିଫଲ୍ଟ `127.0.0.1` |
| `--port <PORT>` | ପୋର୍ଟ, ଡିଫଲ୍ଟ `5432` |
| `--user <USER>` | ଲଗ୍‌ଇନ୍ ରୋଲ୍; `role@tenant` ରୂପରେ ଲେଖାଯାଇପାରେ |
| `--password <PASSWORD>` | ପାସ୍‌ୱାର୍ଡ; ଦିଆନଗଲେ `PGPASSWORD`ରୁ ପଢ଼ାଯାଏ |
| `--database <DATABASE>` | ଲକ୍ଷ୍ୟ ଡାଟାବେସ୍ |
| `--tenant <TENANT>` | ସେସନ୍ ଟେନାଣ୍ଟ; `role@tenant`ରେ ଥିବା ଟେନାଣ୍ଟଠାରୁ ଅଧିକ ପ୍ରାଥମିକତା ପାଏ |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace ପ୍ରିଫିକ୍ସ, ଡିଫଲ୍ଟ `anydb` |
| `--pd <PD>` | PD HTTP ଠିକଣା, ଡିଫଲ୍ଟ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ବାଧ୍ୟତାମୂଳକ କ୍ଲିୟାର୍‌ଟେକ୍ସ୍ଟ; `sslmode`କୁ ଅଣଦେଖା କରେ |
| `--format <FORMAT>` | `table`, `json`, `csv`; ଡିଫଲ୍ଟ `table` |
| `--config <PATH>` | `.nt` କନଫିଗରେସନ୍ ଫାଇଲ୍ ପଢ଼େ |

ସ୍ପଷ୍ଟ ଭାବେ ଦିଆଯାଇଥିବା `--keyspace-prefix`କୁ ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍ `keyspace` ଭାବେ anydbdକୁ ପଠାଯାଏ ଏବଂ `keyspace` / `doctor` ସବ୍‌କମାଣ୍ଡଗୁଡ଼ିକ PD API v2 ଆକ୍ସେସ୍ ପାଇଁ ମଧ୍ୟ ଏହାକୁ ବ୍ୟବହାର କରନ୍ତି।

ଲଗ୍‌ଇନ୍ ରାଉଟିଂ `pg/server` ସହ ସମନ୍ୱିତ:

1. `--tenant`କୁ ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍ `tenant` ଓ `options=-c tenant=...` ମାଧ୍ୟମରେ ପଠାଯାଏ।
2. `--user role@tenant` ସଂଯୁକ୍ତ ରୋଲ୍ ନାମକୁ ସିଧାସଳଖ ସର୍ଭର୍‌ରେ ବିଶ୍ଳେଷଣ ପାଇଁ ଦିଏ।
3. TLS SNI ପାଇଁ `--host` ବ୍ୟବହୃତ ହୁଏ; ସର୍ଟିଫିକେଟ୍ `<tenant>.domain` ଚୁକ୍ତି ଅନୁସାରେ ଓଭରରାଇଟ୍ ହେଲେ, ସର୍ଭର୍ ସର୍ବାମ୍ନେ ଡାହାଣ ଲେବଲ୍‌ରୁ ଟେନାଣ୍ଟ ନିର୍ଣ୍ଣୟ କରେ।

## କନଫିଗରେସନ୍ ଫାଇଲ୍

NestedText କନଫିଗରେସନ୍ ଉଦାହରଣ:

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

`default_tenant_timeout` କେବଳ `tenant create` / `tenant set-timeout`ରେ ସ୍ପଷ୍ଟ ଭାବେ କୌଣସି ଟାଇମ୍‌ଆଉଟ୍ ପାରାମିଟର୍ ନଦିଆଯିବା ସମୟରେ `statement_timeout`ର ବିକଳ୍ପ ଭାବେ କାର୍ଯ୍ୟ କରେ। CLI କୌଣସି ବୈଶ୍ୱିକ କଠୋର ସୀମା ଲଗାଏ ନାହିଁ; ଶେଷ ସୀମାଟି ଟେନାଣ୍ଟ, ଡାଟାବେସ୍, ରୋଲ୍ ଓ ସେସନ୍—ଏହି ଚାରି ସ୍ତରର ଅଶୂନ୍ୟ ମୂଲ୍ୟମାନଙ୍କ ମଧ୍ୟରୁ ସର୍ବନିମ୍ନଟି ନିଆଯାଏ।

## ସବ୍‌କମାଣ୍ଡ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`କୁ ପୁନରାବୃତ୍ତି କରାଯାଇପାରେ। ଇଣ୍ଟରାକ୍ଟିଭ୍ ମୋଡ୍‌ରେ `;` ସହିତ ଷ୍ଟେଟ୍‌ମେଣ୍ଟ ଶେଷ ହୁଏ ଏବଂ `\q`, `quit`, `exit` ଦ୍ୱାରା ବାହାରିହୁଏ। `RowDescription` ଓ `DataRow`କୁ ପ୍ରୋଟୋକଲ୍ ସ୍ତରରୁ ସିଧାସଳଖ ପାର୍ସ କରାଯାଏ; ସାରଣୀ ମୋଡ୍ କଲମ୍‌ର ଚଉଡ଼ା ଗଣନା ପାଇଁ ଧାଡ଼ିଗୁଡ଼ିକୁ ସଂଗ୍ରହ କରେ। CSV / JSON ମଧ୍ୟ ସମାନ ଭାବେ ସମର୍ଥିତ।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ଡିଫଲ୍ଟରେ କେବଳ ଲୋଡ୍ କରେ; ଉପସ୍ଥିତ ନଥିଲେ `--auto-create` ଯୋଡ଼ି `POST /pd/api/v2/keyspaces` ଚାଲୁ କରାଯାଏ। `state`ର ସ୍ଥିତି `ENABLED` ନହେଲେ ଏହା ଅଶୂନ୍ୟ ଏକ୍‌ଜିଟ୍ କୋଡ୍ ଫେରାଏ।

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ବର୍ତ୍ତମାନ ସେସନ୍‌ରେ `SET anydb.tenant` କାର୍ଯ୍ୟ କରାଏ; ପ୍ରକ୍ରିୟା ବନ୍ଦ ହେବା ପରେ ଏହା ରହେ ନାହିଁ। ପରବର୍ତ୍ତୀ କମାଣ୍ଡଗୁଡ଼ିକ ପାଇଁ ସ୍ପଷ୍ଟ ଭାବେ `--tenant acme` ଦିଅନ୍ତୁ।

ଟାଇମ୍‌ଆଉଟ୍ ପାରାମିଟର୍ `ms`, `s`, `m`, `h`, `d` ସଫିକ୍ସକୁ ସମର୍ଥନ କରେ ଏବଂ `CREATE TENANT ... WITH (...)` କିମ୍ବା `ALTER TENANT ... SET (...)` ସୃଷ୍ଟି କରେ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ବର୍ତ୍ତମାନ ଟେନାଣ୍ଟର ସୀମା ଅତିକ୍ରମ କଲେ କିମ୍ବା ଟେନାଣ୍ଟର ଭିତର ସୀମାକୁ `0`ରେ ସେଟ୍ କଲେ, ସର୍ଭର୍ `42501` ଫେରାଏ; CLI ଏହାକୁ ଯଥାବସ୍ଥାରେ ପ୍ରଦର୍ଶନ କରି ମୂଲ୍ୟ କମାଇବା କିମ୍ବା `TenantAdmin`ଙ୍କ ସହ ଯୋଗାଯୋଗ କରିବାକୁ ସୂଚାଏ। `RESET` ଉପସ୍ତରଗୁଡ଼ିକୁ ପୁନର୍ବାର ଟେନାଣ୍ଟର ସୀମା ଉତ୍ତରାଧିକାର କରାଇଥାଏ।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ରୋଲ୍‌ଗୁଡ଼ିକ `SYS_META_ROLE` (ଫିଜିକାଲ୍ ଟେବୁଲ୍ 14)ରେ ରଖାଯାଏ ଏବଂ ଟେନାଣ୍ଟ ଅନୁସାରେ ପୃଥକୀକୃତ ହୁଏ; ସମାନ ନାମର ରୋଲ୍ ଅନ୍ୟ ଟେନାଣ୍ଟରେ ଦୃଶ୍ୟମାନ ହୁଏ ନାହିଁ। `--conn-limit` ଓ ଟାଇମ୍‌ଆଉଟ୍ ସୀମା ମଧ୍ୟ ଟେନାଣ୍ଟର ଉପର ସୀମା ଦ୍ୱାରା ସୀମିତ ହୁଏ।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` ଅନୁସାରେ keyset ପେଜିଂ କରେ (`WHERE (pk...) > (last_pk...)`) ଏବଂ ଧାରାବାହିକ ଭାବେ 256-ବିଟ୍ ନିର୍ଦ୍ଧିଷ୍ଟ XOF ହ୍ୟାଶ୍ (`ihash`) ଗଣନା କରେ; ମେମୋରି ବ୍ୟବହାର O(1)। ପ୍ରତ୍ୟେକ ବ୍ଲକ୍‌ରେ ଧାଡ଼ି ସଂଖ୍ୟା ଓ ହ୍ୟାଶ୍ ତୁଳନା କରାଯାଏ; ପ୍ରଥମ ବିଚାଳନାରେ ଯାଞ୍ଚିତ ଧାଡ଼ି ସଂଖ୍ୟା ଆଉଟପୁଟ୍ କରି ଅଶୂନ୍ୟ ଏକ୍‌ଜିଟ୍ କୋଡ୍ ଫେରାଏ। `--sslmode` / `--no-tls` ଉଭୟ ପ୍ରାନ୍ତରେ ଏକାସାଙ୍ଗରେ ପ୍ରଭାବଶାଳୀ।

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

କେବଳ-ପଢ଼ା ପ୍ରଶ୍ନ: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ଓ `pg_billing_usage_daily`। `export` ଯେତେବେଳେ ବିଶ୍ୱବ୍ୟାପୀ ଫର୍ମାଟ୍ `table` ହୁଏ, ସ୍ୱୟଂଚାଳିତ ଭାବେ CSVକୁ ବଦଳାଏ; `--format json` ବ୍ୟବହାର କରି JSON ଏକ୍ସପୋର୍ଟ କରାଯାଇପାରେ।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

କ୍ରମାନୁସାରେ PD ସଂସ୍କରଣ, API v2 keyspace ସ୍ଥିତି, Region ସଂଖ୍ୟା, Store ତାଲିକା (`slow_score` ସହିତ, ଯଦି PD ଯୋଗାଏ) ଓ PostgreSQL ପୋର୍ଟର ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ସଂଯୋଗଯୋଗ୍ୟତା ଓ `SSLRequest` ପ୍ରତିକ୍ରିୟା ଯାଞ୍ଚ କରାଯାଏ। PD, TiKV (Region ସଂଖ୍ୟା କିମ୍ବା Store ସ୍ଥିତି) କିମ୍ବା PostgreSQL ଡିଟେକ୍ସନ୍ ବିଫଳ ହେଲେ, କିମ୍ବା keyspace ଅନୁପସ୍ଥିତ, ସକ୍ରିୟ ନୁହେଁ, Store ଅଫ୍‌ଲାଇନ୍, ଟୁମ୍‌ଷ୍ଟୋନ୍ ଅବସ୍ଥାରେ କିମ୍ବା `slow_score` 1ରୁ ଅଧିକ ହେଲେ ଅଶୂନ୍ୟ ଏକ୍‌ଜିଟ୍ କୋଡ୍ ଫେରାଏ; ତଥାପି ସମ୍ପୂର୍ଣ୍ଣ ନିରୀକ୍ଷଣ ଫଳାଫଳ ଆଉଟପୁଟ୍ ହୁଏ।

## TLS ବ୍ୟାଖ୍ୟା

- `disable`: କେବଳ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ `StartupMessage` ପଠାଏ।
- `allow`: ପ୍ରଥମେ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ `StartupMessage` ପଠାଏ; ସର୍ଭର ପ୍ରତ୍ୟାଖ୍ୟାନ କଲେ (ଯଥା `28000`) ପୁନଃସଂଯୋଗ କରି `SSLRequest` ମାଧ୍ୟମରେ TLSକୁ ଅପଗ୍ରେଡ୍ କରେ। libpq ସହ ସୁସଙ୍ଗତ।
- `prefer`: ପ୍ରଥମେ `SSLRequest` ପଠାଏ; ସର୍ଭର ଗ୍ରହଣ କଲେ TLSକୁ ଅପଗ୍ରେଡ୍ କରେ, ପ୍ରତ୍ୟାଖ୍ୟାନ କିମ୍ବା ହ୍ୟାଣ୍ଡଶେକ୍ ବିଫଳ ହେଲେ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍‌କୁ ଫେରିଯାଏ।
- `require`: TLS ଅପଗ୍ରେଡ୍ ଅନିବାର୍ଯ୍ୟ, କିନ୍ତୁ ସର୍ଟିଫିକେଟ୍ ଯାଞ୍ଚ କରାଯାଏ ନାହିଁ (libpq ସେମାନ୍ଟିକ୍‌ ସହ ସୁସଙ୍ଗତ)।
- `verify-ca`: ସର୍ଟିଫିକେଟ୍ ଚେନ୍ ଯାଞ୍ଚ କରେ କିନ୍ତୁ ହୋଷ୍ଟନାମ୍ ଯାଞ୍ଚ କରେ ନାହିଁ; `verify-full`: ସର୍ଟିଫିକେଟ୍ ଚେନ୍ ଓ ହୋଷ୍ଟନାମ୍—ଉଭୟ ଯାଞ୍ଚ କରେ। ରୁଟ୍ ସର୍ଟିଫିକେଟ୍ ପାଇଁ ପ୍ରଥମେ `SSL_CERT_FILE` ପଢ଼ାଯାଏ; ନ ମିଳିଲେ Debian, RHEL, Alpine ଇତ୍ୟାଦିର ସାଧାରଣ ସିଷ୍ଟମ୍ ବଣ୍ଡେଲ୍ ପଥଗୁଡ଼ିକୁ କ୍ରମେ ଯାଞ୍ଚ କରାଯାଏ, ଶେଷରେ `SSL_CERT_DIR` ଡିରେକ୍ଟୋରିକୁ ଫେରିଯାଏ।

## ଜଣାଶୁଣା ସୀମା

- `repl slot-status` ଆଉଟପୁଟ୍ `pg_replication_slots`ର ମୂଳ LSN ଦିଏ; `pgoutput` ଏଣ୍ଡ-ଟୁ-ଏଣ୍ଡ ବିଳମ୍ବ ଓ TiKV `ResolvedTs` ପାଇଁ TiKV/CDC ରନ୍‌ଟାଇମ୍‌ ସହ ସିଧାସଳଖ ସଂଯୋଗ ଆବଶ୍ୟକ, ଏହି CLI ସେହି ସଂଯୋଗ ସ୍ଥାପନ କରେ ନାହିଁ।
- `doctor` PD, keyspace, Region ମୋଟ ସଂଖ୍ୟା, Store ସ୍ୱାସ୍ଥ୍ୟ (PD ଦ୍ୱାରା ପ୍ରକାଶିତ `slow_score` ସହିତ) ଓ PG ପୋର୍ଟର ସଂଯୋଗଯୋଗ୍ୟତା ସୂଚାଏ; ପ୍ରତ୍ୟେକ ଟେବୁଲ୍‌ର Region ବଣ୍ଟନ ଓ ହଟ୍‌ସ୍ପଟ୍ ପାଇଁ ଅତିରିକ୍ତ PD ପରିସଂଖ୍ୟାନ API ଆବଶ୍ୟକ।

## ପରୀକ୍ଷଣ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ପରୀକ୍ଷଣ କଭରେଜ୍:

- `clap_args` ପାର୍ସିଂ, `serde_nt` କନଫିଗରେସନ୍ ପ୍ରାଥମିକତା, `--sslmode` / `--no-tls` ଓ `role@tenant` ଲକ୍ଷ୍ୟ ଫର୍ମାଟିଂ।
- SQL ଜେନେରେସନ୍, ସମୟ ବିଶ୍ଳେଷଣ, JSON/CSV ଫର୍ମାଟିଂ ଓ ହ୍ୟାଶ୍ ବ୍ଲକିଂ ଲଜିକ୍।
- `pg/net` ଲିସେନର୍ ବ୍ୟବହାର କରି ନିର୍ମିତ ହାଲୁକା mock PG Wire ରେସ୍ପନ୍ଡର୍: cleartext ଓ SCRAM-SHA-256 ପ୍ରମାଣୀକରଣ, `shell -c`, `billing current`, `tenant create` DDLର ମୂଳ ରୂପରେ ଯାଞ୍ଚ, ଏବଂ `42501` ପାସ୍‌ଥ୍ରୁ।
- `sslmode=allow` ସମୟରେ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ `28000` ଦ୍ୱାରା ପ୍ରତ୍ୟାଖ୍ୟାନ ହେବା ପରେ ପୁନଃସଂଯୋଗ କରି TLSକୁ ଅପଗ୍ରେଡ୍ କରେ; `hash_page` ତ୍ରୁଟି ପରେ ମଧ୍ୟ ସଂଯୋଗକୁ ପୁନଃବ୍ୟବହାର କରାଯାଇପାରେ।
- PD ଓ PG ଏଣ୍ଡପଏଣ୍ଟ୍‌ଗୁଡ଼ିକୁ ସିମୁଲେଟ୍ କରି ଅଫ୍‌ଲାଇନ୍ କିମ୍ବା ଅଧିକ ଲୋଡ୍‌ରେ ଥିବା Store, ଅନୁପସ୍ଥିତ Region ସଂଖ୍ୟା, ଏବଂ ଅନିବାର୍ଯ୍ୟ TLS ପ୍ରତ୍ୟାଖ୍ୟାନ ସମୟରେ `doctor` ଅଶୂନ୍ୟ ଏକ୍‌ଜିଟ୍ କୋଡ୍ ଫେରାଏ କି ନାହିଁ ଯାଞ୍ଚ କରେ।
