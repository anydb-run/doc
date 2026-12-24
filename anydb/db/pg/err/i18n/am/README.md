# anydb_pg_err

የPostgreSQL 19 የመዳከሚያ መረጃ፣ የSQLSTATE ዳይሬክቶሪ፣ እንዲሁም በ`db/pg/*` ሥር ያሉ የጋራ ዓይነቶችና የተዋሃዱ ፈንክሽኖች መቶኔ መረጃ።

## የሞዱል መዋቅር

- `pg_err`፦ `PgDiag` የPostgreSQL ግንኙነት መዳከሚያ ጭነት ሲሆን፣ የጋራው `anydb_base::SqlDiag` ተብሎም ይጠራል።
- `pg_err_gen`፦ የሚፈጠሩ SQLSTATE ቋሚዎች፣ የሁኔታ ስሞችና የመልእክት ሞዴሎች፤ `SQLSTATE_*`፣ `lookup_sqlstate`፣ `lookup_condition` እና `lookup_errmsg_sqlstate`ን ይሰጣል።
- `oid`፦ `OidMap` ከ`pg_type` የሚመጡ OIDዎችንና የአሬይ OIDዎችን ይጠብቃል፤ ይህም በመላው የሥራ ስፍራ ውስጥ የPostgreSQL ዓይነት ቁጥሮችን የሚያቀርብ ብቸኛ ምንጭ ነው።
- `pg_type`፦ `PgTypeMeta` ለእያንዳንዱ ዓይነት `oid`፣ `typname`፣ `typlen`፣ `typalign`፣ `typbyval`፣ `typarray` እና `typelem`ን በአንድነት ይሰጣል፤ እንዲሁም የተስፋፋ ዓይነት ስም ማሰራጨትና የዓይነት ስም መተርጎምን ይሰጣል።
- `builtin`፦ ለባይንደሩ፣ ለተቃራኒ ትርጓሜ አዘጋጁ እና ለ`pg_proc` ዲክሽነሪ የሚጋራ የተዋሃዱ ፈንክሽኖች ስሞች ሙሉ መዝገበ ቃላት።

## ተግባራት

በነባሪ ምንም ተግባር አይቀላቀልም። `errmsg-lookup` መሣሪያዎች ወይም ሙከራዎች በSQLSTATE በኩል የPostgreSQL የመልእክት ሞዴሎችን በተቃራኒ ለመፈለግ ሲያስፈልጋቸው ብቻ ነው የሚቀላቀለው፤ የምርት ምሪጆች በነባሪ ይህን ሰንጠረዥ አያካትቱም፦

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## የዓይነት መረጃ

`OidMap` እና `PgTypeMeta` በ`db/pg/proto`፣ `db/pg/repl`፣ `db/pg/binder`፣ `db/pg/deparse`፣ `db/pg/plpgsql` እና `db/pg/sysview` ይጋራሉ። የ`pg_type` ዳይሬክቶሪ ረድፎችና በረድፍ መግለጫዎች ውስጥ ያሉ የ`typlen` እሴቶች፣ እንዲሁም የሎጂካል ኮፒ ለስፋት ዓይነቶች መግለጫዎች ከዚህ ምንጭ የሚመጡ ሲሆን፣ ይህም እያንዳንዱ ንብርብር የራሱን የቁጥር ሰንጠረዥ እንዳይጠብቅ ያደርጋል።

የተስፋፉ ዓይነቶች `i8`፣ `u8`፣ `u16`፣ `u32`፣ `u64`፣ `i128`፣ `u128`፣ `vector`፣ `year`፣ `set64`፣ `binary_float`፣ `binary_double`፣ `raw`፣ `blob` እና `clob`ን ያካትታሉ። የስካላር እና የአንድ-ልኬት አሬይ OIDዎች ሁሉ ከ`OidMap::EXT_BASE` በኋላ በተቀደደው ክልል ውስጥ ይገኛሉ።
