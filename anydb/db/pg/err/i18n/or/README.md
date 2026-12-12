# anydb_pg_err

PostgreSQL 19 ର ଡାୟାଗ୍ନୋସ୍ଟିକ୍ସ, SQLSTATE ଡିରେକ୍ଟୋରି, ଏବଂ `db/pg/*` ର ସେୟାର୍ ଟାଇପ୍ ଓ ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍ ମେଟାଡାଟା।

## ମଡ୍ୟୁଲ୍ ଗଠନ

- `pg_err`:`PgDiag` ହେଉଛି PostgreSQL ରୈଖିକ ଡାୟାଗ୍ନୋସ୍ଟିକ୍ସ ପେଲୋଡ୍, ଯାହା ସେୟାର୍ଡ `anydb_base::SqlDiag` ର ଏକ ଆଲିଆସ୍।
- `pg_err_gen`: ଉତ୍ପନ୍ନ SQLSTATE କନ୍‌ଷ୍ଟାଣ୍ଟ୍, କଣ୍ଡିସନ୍ ନାମ ଓ ସନ୍ଦେଶ ଟେମ୍ପ୍ଲେଟ୍; ବାହ୍ୟ ଦିଗରେ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ଓ `lookup_errmsg_sqlstate` ପ୍ରକାଶ କରେ।
- `oid`: `OidMap` `pg_type` ର OID ଓ ଆରେ OID ରକ୍ଷଣାବେକ୍ଷଣ କରେ, ଏହା ସମଗ୍ର ୱାର୍କସ୍ପେସ୍‌ରେ PostgreSQL ଟାଇପ୍ ନମ୍ବରର ଏକମାତ୍ର ଉତ୍ସ।
- `pg_type`: `PgTypeMeta` ପ୍ରତ୍ୟେକ ଟାଇପ୍ ପାଇଁ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ଓ `typelem` ଏକସ୍ଥଳରେ ଦେଏ, ସହିତ ଏକ୍ସଟେନ୍ସନ୍ ଟାଇପ୍ ନାମ ମ୍ୟାପିଂ ଓ ଟାଇପ୍ ନାମ ରିଜଲଭିଂ ପ୍ରଦାନ କରେ।
- `builtin`: ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍ ନାମର ସମ୍ପୂର୍ଣ୍ଣ ତାଲିକା, ଯାହାକୁ ବାଇଣ୍ଡର୍, ଡିପାର୍ସର୍ ଓ `pg_proc` ଡିକ୍ସନାରୀ ମିଳିତ ଭାବେ ଖୋଜନ୍ତି।

## ବୈଶିଷ୍ଟ୍ୟ

ଡିଫଲ୍ଟ ବୈଶିଷ୍ଟ୍ୟ ଖାଲି। `errmsg-lookup` କେବଳ ଟୁଲ୍ କିମ୍ବା ଟେଷ୍ଟ୍‌କୁ SQLSTATE ଆଧାରରେ PostgreSQL ସନ୍ଦେଶ ଟେମ୍ପ୍ଲେଟ୍ ଉତ୍ତରଦିଗରେ ଖୋଜିବାକୁ ଆବଶ୍ୟକ ହେଲେ ସକ୍ରିୟ ହୁଏ; ପ୍ରଡକ୍ସନ୍ ଇମେଜ୍‌ରେ ଡିଫଲ୍ଟ ଭାବେ ଏହି ଟେବୁଲ୍ ରହେ ନାହିଁ:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## ଟାଇପ୍ ମେଟାଡାଟା

`OidMap` ଓ `PgTypeMeta`କୁ `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ଓ `db/pg/sysview` ସେୟାର୍ କରନ୍ତି। `pg_type` ଡିରେକ୍ଟୋରି ଲାଇନ୍, ଲାଇନ୍ ବର୍ଣ୍ଣନାର `typlen`, ଲଜିକାଲ୍ ରେପ୍ଲିକେସନ୍‌ର ଏକ୍ସଟେନ୍ସନ୍ ଟାଇପ୍ ଘୋଷଣା—ସବୁ ଏଠାରୁ ମୂଲ୍ୟ ନିଏ, ଯାହାଦ୍ୱାରା ପ୍ରତ୍ୟେକ ସ୍ତର ନିଜ ନିଜ ସଂଖ୍ୟା ଟେବୁଲ୍ ରକ୍ଷଣାବେକ୍ଷଣ କରିବାର ଆବଶ୍ୟକତା ଦୂର ହୁଏ।

ଏକ୍ସଟେନ୍ସନ୍ ଟାଇପ୍ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ଓ `clob`କୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ; ସ୍କାଲାର୍ ଓ ଏକମାତ୍ରିକ ଆରେର OID `OidMap::EXT_BASE` ପରେ ଥିବା ସଂରକ୍ଷିତ ପରିସରରେ ରହେ।
