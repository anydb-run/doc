# anydb_pg_err

የPostgreSQL 19 ምርመራ፣ የSQLSTATE ዳይሬክቶሪ፣ እንዲሁም በ`db/pg/*` የሚካፈሉት የዓይነትና የቀዳሚ ፋንክሽን ሜታዳታ።

## የሞዱል አወቃቀር

- `pg_err`፦ `PgDiag` የPostgreSQL ሊንክ ምርመራ ጭነት ሲሆን፣ ወደ የጋራው `anydb_base::SqlDiag` የሚያንደራጅ ስም ነው።
- `pg_err_gen`፦ የሚፈጠሩ SQLSTATE ቋሚዎች፣ የምህዋር ስሞችና የመልእክት ቅርጻ ቅርጾችን ያቀርባል፤ `SQLSTATE_*`፣ `lookup_sqlstate`፣ `lookup_condition` እና `lookup_errmsg_sqlstate`ንም ለውጭ ያጋልጣል።
- `oid`፦ `OidMap` የ`pg_type` OIDዎችንና የአሬይ OIDዎችን ይጠብቃል፤ በመላው የሥራ ስፍራ ውስጥ የPostgreSQL የዓይነት ቁጥር አንድ ያለው ምንጭ ነው።
- `pg_type`፦ `PgTypeMeta` ለእያንዳንዱ ዓይነት `oid`፣ `typname`፣ `typlen`፣ `typalign`፣ `typbyval`፣ `typarray` እና `typelem`ን በአንድነት ይሰጣል፤ እንዲሁም የተስፋፋ ዓይነት ስም ማንካትና የዓይነት ስም ትንተናን ያቀርባል።
- `builtin`፦ የቀዳሚ ፋንክሽኖች ሙሉ ዝርዝር ሲሆን፣ ባይንደሩ፣ የተቃራኒ ትንተና አድራጊው እና የ`pg_proc` ዲክሽነሪ በጋራ ለመፈለግ ያገለግላል።

## ባህሪያት

የነባሪ ባህሪያት ባዶ ናቸው። `errmsg-lookup` የሚነቃው መሣሪያው ወይም ሙከራው በSQLSTATE መሠረት የPostgreSQL የመልእክት ቅርጻ ቅርጽን በተቃራኒ ለመፈለግ ሲያስፈልግ ብቻ ነው፤ የምርት ምሪጅ በነባሪ ይህንን ሰንጠረዥ አያካትትም፦

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## የዓይነት ሜታዳታ

`OidMap` እና `PgTypeMeta` በ`db/pg/proto`፣ `db/pg/repl`፣ `db/pg/binder`፣ `db/pg/deparse`፣ `db/pg/plpgsql` እና `db/pg/sysview` በጋራ ይጠቀሙባቸዋል። የ`pg_type` ዳይሬክቶሪ ረድፎች፣ በረድፍ መግለጫ ውስጥ ያለው `typlen` እና የሎጂካል ቅጂ የተስፋፋ ዓይነት መግለጫዎች ሁሉ ከዚህ ነው የሚወሰዱት፤ በዚህም እያንዳንዱ ንብርብር የራሱን የቁጥር ሰንጠረዥ እንዳይጠብቅ ይደረጋል።

የማስፋፊያ ዓይነቶች `i8`፣ `u8`፣ `u16`፣ `u32`፣ `u64`፣ `i128`፣ `u128`፣ `vector`፣ `year`፣ `set64`፣ `binary_float`፣ `binary_double`፣ `raw`፣ `blob` እና `clob`ን ይሸፍናሉ፤ የስካላሮች እና የአንድ-ልኬታዊ ማረፋዎች OIDዎች ሁሉ ከ `OidMap::EXT_BASE` በኋላ ባለው የተጠበቀ ክልል ውስጥ ይገኛሉ።
