# anydb_pg_err

የ PostgreSQL 19 ማስተዋወቂያዎች፣ የ SQLSTATE መሀደር፣ እንዲሁም በ`db/pg/*` ሥር ያሉ የጋራ የዓይነትና የተጠናቀቁ ተግባራት መረጃ።

## የሞዱል መዋቅር

- `pg_err`: `PgDiag` ለ PostgreSQL ግንኙነቶች የሚውል የማስተዋወቂያ ይዘት ሲሆን፣ ከጋራው `anydb_base::SqlDiag` ጋር በአንድ ስም ይወከላል።
- `pg_err_gen`: የተፈጠሩ የ SQLSTATE ቋሚዎች፣ የሁኔታ ስሞችና የመልእክት ሞዴሎችን ይዟል፤ `SQLSTATE_*`፣ `lookup_sqlstate`፣ `lookup_condition` እና `lookup_errmsg_sqlstate`ን ያቀርባል።
- `oid`: `OidMap` ከ`pg_type` የተወሰዱ OIDsንና የአሬይ OIDsን ይይዛል፤ በመላው የሥራ ስፍራ ውስጥ የ PostgreSQL ዓይነት ቁጥሮችን የሚያቀርብ አንድ ዋና ምንጭ ነው።
- `pg_type`: `PgTypeMeta` የእያንዳንዱን ዓይነት `oid`፣ `typname`፣ `typlen`፣ `typalign`፣ `typbyval`፣ `typarray` እና `typelem` በአንድ ዘዴ ይሰጣል፤ በተጨመረም የማስፋፊያ ዓይነት ስም ማዛወሪያዎችንና የዓይነት ስም መወሰን ያቀርባል።
- `builtin`: በባይንደር፣ በዲፓርሰር እና በ`pg_proc` ዲክሽነሪ የሚጋራ የተጠናቀቁ ተግባራት ስሞች ሙሉ መዝገበ ቃላት ነው።

## ባህሪያት

በነባሪ ሁኔታ ምንም ባህሪያት አይቀላቀሉም። `errmsg-lookup` አንድ መሣሪያ ወይም ሙከራ በ SQLSTATE መሠረት የ PostgreSQL የመልእክት ሞዴሎችን በተቃራኒ መልኩ ለመፈለግ ሲያስፈልግ ብቻ ይቀላቀላል፤ የምርት ምስሎች በነባሪ ሁኔታ ይህንን ሰንጠረዥ አያካትቱም፦

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## የዓይነት መረጃ

`OidMap` እና `PgTypeMeta` በ`db/pg/proto`፣ `db/pg/repl`፣ `db/pg/binder`፣ `db/pg/deparse`፣ `db/pg/plpgsql` እና `db/pg/sysview` ውስጥ ይጋራሉ። በ`pg_type` መሀደር ረድፎችና በረድፍ መግለጫዎች ውስጥ ያሉት የ`typlen` እሴቶች፣ እንዲሁም ለአመክንዮ ሪፕሌኬሽን የሚቀርቡ የማስፋፊያ ዓይነት መግለጫዎች ሁሉ ከዚህ ምንጭ ይወሰዳሉ፤ ይህም እያንዳንዱ ንብርብር የራሱን የቁጥር ሰንጠረዥ እንዳይጠብቅ ያደርጋል።

የማስፋፊያ ዓይነቶች `i8`፣ `u8`፣ `u16`፣ `u32`፣ `u64`፣ `i128`፣ `u128`፣ `vector`፣ `year`፣ `set64`፣ `binary_float`፣ `binary_double`፣ `raw`፣ `blob` እና `clob`ን ያካትታሉ። ለስካላሮችም ሆነ ለአንድ-ልኬት አሬይዎች የሚሆኑት OIDs ከ`OidMap::EXT_BASE` በኋላ በተይዘው ክልል ውስጥ ይገኛሉ።
