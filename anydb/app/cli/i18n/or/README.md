# anydb_cli

`anydb` ହେଉଛି anydb ପାଇଁ ଏକକ କମାଣ୍ଡ-ଲାଇନ୍ ପ୍ରବେଶବିନ୍ଦୁ: ଏହା PostgreSQL v3 ପାଇଁ ଶୁଦ୍ଧ Rust ଇଣ୍ଟରାକ୍ଟିଭ୍ କ୍ଲାଏଣ୍ଟ୍ ହେବା ସହିତ ସଂସ୍ଥା, ଡାଟାବେସ୍, ଭୂମିକା, ରେପ୍ଲିକେସନ୍ ଏବଂ ବିଲିଂ ସମ୍ବନ୍ଧୀୟ ପରିଚାଳନା ଉପକରଣ ମଧ୍ୟ। ଏହି ବାଇନାରିର ନାମ `anydb`, crateର ନାମ `anydb_cli` ଏବଂ ଏହାକୁ ଜାଣିଶୁଣି `app/embed` ଉପରେ ନିର୍ଭରଶୀଳ କରାଯାଇନାହିଁ, ଯାହାଦ୍ୱାରା ଏହାକୁ ଏମ୍ବେଡେଡ୍ ଇଞ୍ଜିନ୍ ସହିତ ସମାନ୍ତରାଳ ଭାବେ ବିଲ୍ଡ କରାଯାଇପାରିବ।

ପ୍ରୋଟୋକଲ୍ ସ୍ତରଟି [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)ର ଫ୍ରେମ୍ ଫର୍ମାଟ୍ ଏବଂ TLS ଟ୍ରାନ୍ସମିସନ୍‌କୁ ସିଧାସଳଖ ପୁନଃବ୍ୟବହାର କରେ; ଏହା ସହିତ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)ର ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍, SCRAM-SHA-256, `RowDescription` ଏବଂ `DataRow`ର ଏନ୍‌କୋଡିଂ/ଡିକୋଡିଂ ମଧ୍ୟ ବ୍ୟବହାର କରେ।

## ଫିଚରଗୁଡ଼ିକ

- ଏକକ-କୋର୍ `hio` ରନ୍‌ଟାଇମ୍‌ରେ କନେକ୍ସନ୍ ଏବଂ TLS ହ୍ୟାଣ୍ଡସେକ୍ ଉଭୟ ବର୍ତ୍ତମାନ କୋର୍‌ରେ ହିଁ ପରିଚାଳିତ ହୁଏ ଏବଂ ବିଭିନ୍ନ ଥ୍ରେଡ୍‌ ମଧ୍ୟରେ କୌଣସି ସ୍ଥିତି ସେୟାର୍ କରାଯାଏ ନାହିଁ।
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

ଏହାକୁ ସିଧାସଳଖ ମଧ୍ୟ ଚଳାଇହେବ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ବୈଶ୍ୱିକ ବିକଳ୍ପ

- `--host <HOST>`: PostgreSQL / anydbd ଠିକଣା, ଡିଫଲ୍ଟ `127.0.0.1`
- `--port <PORT>`: ପୋର୍ଟ, ଡିଫଲ୍ଟ `5432`
- `--user <USER>`: ଲଗ୍‌ଇନ୍ ଭୂମିକା; ଏହାକୁ `role@org` ରୂପରେ ଲେଖାଯାଇପାରେ
- `--password <PASSWORD>`: ପାସ୍‌ୱାର୍ଡ; ଯଦି ପ୍ରଦାନ କରାଯାଏ ନାହିଁ, ତେବେ `PGPASSWORD`ରୁ ପଢ଼ାଯିବ
- `--database <DATABASE>`: ଲକ୍ଷ୍ୟ ଡାଟାବେସ୍
- `--org <ORG>`: ସେସନ୍ ସଂସ୍ଥା; ଏହାର ପ୍ରାଥମିକତା `role@org`ରେ ଥିବା ସଂସ୍ଥାଠାରୁ ଅଧିକ
- `--keyspace-prefix <PREFIX>`: ସମସ୍ତ ଇଞ୍ଜିନ୍‌ରେ ସାଧାରଣ ଭାବେ ବ୍ୟବହୃତ କୀସ୍ପେସ୍ ପ୍ରିଫିକ୍ସ, ଡିଫଲ୍ଟ `anydb`
- `--sslmode <MODE>`: `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full`
- `--no-tls`: ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ଟ୍ରାନ୍ସମିସନ୍ ବ୍ୟବହାର କରିବାକୁ ବାଧ୍ୟ କରେ ଏବଂ `sslmode`କୁ ଅଣଦେଖା କରେ
- `--format <FORMAT>`: `table`, `json`, `csv`; ଡିଫଲ୍ଟ `table`
- `--config <PATH>`: `.nt` କନଫିଗରେସନ୍ ଫାଇଲ୍‌କୁ ପଢ଼େ

ସ୍ପଷ୍ଟ ଭାବେ ପ୍ରଦାନ କରାଯାଇଥିବା `--keyspace-prefix`କୁ `keyspace` ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍ ଭାବେ anydbdକୁ ପଠାଯିବ।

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

କନଫିଗର୍ କରାଯାଇଥିବା କୀସ୍ପେସ୍ ପ୍ରିଫିକ୍ସ ଏବଂ ଚୟନ କରାଯାଇଥିବା ଇଞ୍ଜିନ୍ (`--engine`)ର ସୂଚନା ଦେଖାଏ ଏବଂ `pg` ସକ୍ରିୟ ଥିବାବେଳେ PostgreSQL ପୋର୍ଟର ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ କନେକ୍ଟିଭିଟି ଓ `SSLRequest` ପ୍ରତିକ୍ରିୟାକୁ ଯାଞ୍ଚ କରେ। `--engine`ର ମୂଲ୍ୟ ଅବୈଧ ହେଲେ, PostgreSQL ଡିଟେକ୍ସନ୍ ବିଫଳ ହେଲେ କିମ୍ବା ଟାଇମ୍‌ଆଉଟ୍ ହେଲେ, କିମ୍ବା TLS ଆବଶ୍ୟକ ହୋଇଥିବାବେଳେ ତାହା ପ୍ରତ୍ୟାଖ୍ୟାନ ହେଲେ, ଶୂନ୍ୟ ବ୍ୟତୀତ ଏକ ଏକ୍ଜିଟ୍ କୋଡ୍ ଫେରାଯାଏ; ତଥାପି ସମ୍ପୂର୍ଣ୍ଣ ଡାୟାଗ୍ନୋଷ୍ଟିକ୍ ଆଉଟ୍‌ପୁଟ୍ ଉତ୍ପନ୍ନ ହୁଏ।

## TLS ସମ୍ବନ୍ଧୀୟ ବ୍ୟାଖ୍ୟା

- `disable`: କେବଳ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ `StartupMessage` ପଠାଯାଏ।
- `allow`: ପ୍ରଥମେ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ `StartupMessage` ପଠାଯାଏ; ଯଦି ସର୍ଭର ଅସ୍ୱୀକାର କରେ (ଯଥା `28000` ପ୍ରତିକ୍ରିୟା), ତେବେ ପୁନଃ ସଂଯୋଗ କରି `SSLRequest` ଦ୍ୱାରା TLS କୁ ଉନ୍ନୀତ କରାଯାଏ। libpq ଆଚରଣ ସହ ସମ୍ମିଳିତ।
- `prefer`: ପ୍ରଥମେ `SSLRequest` ପଠାଯାଏ; ଯଦି ସର୍ଭର ଗ୍ରହଣ କରେ ତେବେ TLS କୁ ଉନ୍ନୀତ ହୁଏ, ଯଦି ଅସ୍ୱୀକୃତ କିମ୍ବା ହ୍ୟାଣ୍ଡସେକ୍ ହିଆପା କରେ ତେବେ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ ସଂଯୋଗକୁ ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରାଯାଏ।
- `require`: TLS କୁ ଉନ୍ନୀତ କରିବା ଅବଶ୍ୟକ, କିନ୍ତୁ ସର୍ଟିଫିକେଟ୍ ପ୍ରମାଣିତ ନହୁଏ (libpq ସେମାନ୍ତିକ୍ସ ସହ ସମ୍ମିଳିତ)।
- `verify-ca`: ସର୍ଟିଫିକେଟ୍ ଚେନ୍ ପ୍ରମାଣିତ ହୁଏ, କିନ୍ତୁ ହୋଷ୍ଟନେମ୍ ପ୍ରମାଣିତ ନହୁଏ; `verify-full`: ସର୍ଟିଫିକେଟ୍ ଚେନ୍ ଏବଂ ହୋଷ୍ଟନେମ୍ ଉଭୟ ପ୍ରମାଣିତ ହୁଏ। ପ୍ରଥମେ `SSL_CERT_FILE` ରୁ ରୁଟ୍ ସର୍ଟିଫିକେଟ୍ ପଢ଼ାଯାଏ; ଯଦି ମିଳେ ନାହିଁ, ତେବେ କ୍ରମେ ସାଧାରଣ ସିଷ୍ଟମ୍ ସର୍ଟିଫିକେଟ୍ ପ୍ୟାକ୍ (Debian, RHEL, Alpine ଏବଂ ଅନ୍ୟାନ୍ୟ ପାଥ୍) ଚେଷ୍ଟା କରାଯାଏ, ଶେଷରେ `SSL_CERT_DIR` ଡିରେକ୍ଟୋରୀକୁ ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରାଯାଏ।

## ଜଣାଶୁଣା ସୀମାବଧୁକ

- `repl slot-status` ଦ୍ୱାରା `pg_replication_slots`ରେ ଥିବା ମୂଳ LSN ଦେଖାଯାଏ; `pgoutput` ଏବଂ ରେପ୍ଲିକେସନ୍ ୱାଟର୍‌ମାର୍କ୍‌ର ଏଣ୍ଡ୍-ଟୁ-ଏଣ୍ଡ୍ ବିଳମ୍ବ ପାଇଁ ସର୍ଭର୍‌ର ରେପ୍ଲିକେସନ୍ ରନ୍‌ଟାଇମ୍‌କୁ ସିଧାସଳଖ କ୍ୱେରି କରିବା ଆବଶ୍ୟକ।
- `doctor` ନୋଡ୍ ପହଞ୍ଚଯୋଗ୍ୟତା, TLS ନେଗୋସିଏସନ୍ ଏବଂ ଇଞ୍ଜିନ୍ ସ୍ୱିଚ୍ କନଫିଗରେସନ୍‌କୁ ଯାଞ୍ଚ କରେ, କିନ୍ତୁ ଟେବୁଲ୍-ସ୍ତରୀୟ ଶାର୍ଡିଂ ବଣ୍ଟନ ସୂଚନା ପ୍ରଦାନ କରେ ନାହିଁ।

## ପରୀକ୍ଷଣ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ପରୀକ୍ଷା ଆବୃତ୍ତି ପରିସର:

- `clap_args` ପାର୍ସିଙ୍ଗ, `serde_nt` କନଫିଗ୍ ପ୍ରିଅରାଇଟି, `--sslmode` / `--no-tls` ଏବଂ `role@org` ଟାର୍ଗେଟ୍ ଫର୍ମାଟ୍।
- SQL ଜେନରେସନ୍, ଦୈର୍ଘ୍ୟ ପାର୍ସିଙ୍ଗ, JSON/CSV ଫର୍ମାଟିଂ ଏବଂ ହାସ୍ କସ୍ଟିଂ ଲଞ୍ଜିକ୍।
- `pg/net` ଲିଷ୍ଟେନର ଉପରେ ନିର୍ମିତ ହାଏଲ୍ୱେଟ୍ PG Wire ସିମୁଲେଟେଡ୍ ରେସପୋଣ୍ଡର: ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ ଏବଂ SCRAM-SHA-256 ଅଥେଣ୍ଟିକେସନ୍, `shell -c`, `billing current`, `org create` DDL ପାସ୍-ଥ୍ରୁ ପ୍ରମାଣନ ଏବଂ `42501` ପାସ୍-ଥ୍ରୁ ସହାୟକ।
- `sslmode=allow` ରେ ପ୍ଲେନ୍-ଟେକ୍ସଟ୍ ସଂଯୋଗ `28000` ତ୍ରୁଟି ଦ୍ୱାରା ଅସ୍ୱୀକୃତ ହେବାପରେ ପୁନଃ ସଂଯୋଗ କରି TLS କୁ ଉନ୍ନୀତ ହୁଏ; `hash_page` ତ୍ରୁଟି ଘଟିଲେ ମଧ୍ୟ ସଂଯୋଗ ପୁନଃବ୍ୟବହାର ଯୋଗ୍ୟ।
- PostgreSQL TCP ଏବଂ `SSLRequest` ଏଣ୍ଡପଏଣ୍ଟ୍‌କୁ ସିମୁଲେଟ୍ କରି, ପୋର୍ଟ ଅପହଞ୍ଚ ହେଲେ କିମ୍ବା ଆବଶ୍ୟକ TLS ପ୍ରତ୍ୟାଖ୍ୟାନ ହେଲେ `doctor` ଶୂନ୍ୟ ବ୍ୟତୀତ ଏକ ଏକ୍ଜିଟ୍ କୋଡ୍ ଫେରାଏ କି ନାହିଁ ତାହା ଯାଞ୍ଚ କରେ।
