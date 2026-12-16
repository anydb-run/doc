# anydb_pg_err

PostgreSQL 19 විනිශ්චය දත්ත, SQLSTATE නිර්දේශිකය සහ `db/pg/*` යටතේ පොදු වර්ග සහ අභ්‍යන්තර ශ්‍රිත මෙටාදත්ත.

## මොඩියුල් ව්‍යුහය

- `pg_err`: `PgDiag` යනු PostgreSQL සම්බන්ධතා සඳහා විනිශ්චය දත්ත පැකේජය වන අතර, එය පොදු `anydb_base::SqlDiag` ට අනුබද්ධ කර ඇත.
- `pg_err_gen`: ජනනය කරන ලද SQLSTATE නියත, තත්ත්ව නාම සහ පණිවිඩ ආකෘති; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` සහ `lookup_errmsg_sqlstate` අනාවරණය කරයි.
- `oid`: `OidMap` යනු `pg_type` වෙතින් ලබාගත් OID සහ ඇරේ OID පවත්වාගෙන යන අතර, මුළු වැඩස්ථානය පුරාම PostgreSQL වර්ග අංක සඳහා එකම මූලාශ්‍රය ලෙස ක්‍රියා කරයි.
- `pg_type`: `PgTypeMeta` යනු සෑම වර්ගයකම `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` සහ `typelem` ඒකාකාරව සපයන අතර, විස්තාරණ වර්ග නාම සම්බන්ධතා සහ වර්ග-නාම විසඳීම ද සපයයි.
- `builtin`: බයින්ඩර්, ඩීපාර්සර් සහ `pg_proc` ශබ්දකෝෂය විසින් පොදුවේ භාවිතා කරන අභ්‍යන්තර ශ්‍රිත නාමවල සම්පූර්ණ ලේඛනයක්.

## විශේෂාංග

කිසිදු විශේෂාංගයක් මූලික වශයෙන් සක්‍රිය නොවේ. `errmsg-lookup` සක්‍රිය කරනු ලබන්නේ ක්‍රමෝපායක් හෝ පරීක්ෂණයක් SQLSTATE අනුව PostgreSQL පණිවිඩ ආකෘති ප්‍රති-සෙවීමට අවශ්‍ය වන විට පමණි; නිෂ්පාදන රූප මූලික වශයෙන් මෙම වගුව අඩංගු නොකරයි:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## වර්ග මෙටාදත්ත

`OidMap` සහ `PgTypeMeta` යනු `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` සහ `db/pg/sysview` විසින් පොදුවේ භාවිතා කරනු ලැබේ. `pg_type` නිර්දේශික පේළි සහ පේළි විස්තරවල ඇති `typlen` අගයන් මෙන්ම තාර්කික ප්‍රතිවලිකරණය සඳහා විස්තාරණ වර්ග නිවේදන ද මෙතැනින්ම ලබාගනු ලැබේ; එමඟින් සෑම ස්තරයක්ම තමන්ගේම සංඛ්‍යා වගුවක් පවත්වාගෙන යාම වළක්වයි.

විස්තාරණ වර්ග අතර `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` සහ `clob` ඇත. ස්කේලර් සහ එක්-මාන ඇරේ දෙකේම OID, `OidMap::EXT_BASE` අනුගමනය කරන වෙන් කර ඇති පරාසය තුළ පිහිටයි.
