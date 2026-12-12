# anydb_pg_err

PostgreSQL 19 විනිශ්චය, SQLSTATE විෂයතලය සහ `db/pg/*` හි බෙදාගත් වර්ග සහ අභ්‍යන්තර ශ්‍රිත මෙටාදතාව.

## මොඩියුල් ව්‍යුහය

- `pg_err`：`PgDiag` යනු PostgreSQL රෙව්ල විනිශ්චය පාර්ශ්ව දත්ත (payload) වන අතර, එය බෙදාගත් `anydb_base::SqlDiag` වෙත විකල්ව නම් කෙරේ.
- `pg_err_gen`：නිපදවන SQLSTATE නියත, කොන්දේසි නාම සහ පණිවිඩ ආකෘති; බාහිරට `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` සහ `lookup_errmsg_sqlstate` අනාවරණය කරයි.
- `oid`：`OidMap` විසින් `pg_type` හි OID සහ ඇරේ OID පවත්වාගෙන යන අතර, මුළු කාර්ය ප්‍රදේශයටම අනන්‍ය PostgreSQL වර්ග අංක මූලාශ්‍රය වේ.
- `pg_type`：`PgTypeMeta` විසින් සෑම වර්ගයකටම `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` සහ `typelem` එකම විදිහට සපයන අතර, විස්තාරණ වර්ග නාම සම්බන්ධතා සහ වර්ග නාම විශ්ලේෂණය ද සපයයි.
- `builtin`：අභ්‍යන්තර ශ්‍රිත නාමවල සම්පූර්ණ ලැයිස්තුවක් වන අතර, බයින්ඩර්, අන්‍ය-විශ්ලේෂක සහ `pg_proc` ශබ්දකෝෂය එක්ව සෙවීමට භාවිත වේ.

## ලක්ෂණ

සාමාන්‍ය ලක්ෂණ හිස් වේ. `errmsg-lookup` සක්‍රිය වන්නේ මෙවලමකට හෝ පරීක්ෂණයකට SQLSTATE අනුව PostgreSQL පණිවිඩ ආකෘති ප්‍රති-සෙවීමට අවශ්‍ය වන විට පමණි; නිෂ්පාදන පින්තූර සාමාන්‍යයෙන් මෙම වගුව අඩංගු නොවේ:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## වර්ග මෙටාදතා

`OidMap` සහ `PgTypeMeta` යන දෙකම `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` සහ `db/pg/sysview` විසින් බෙදාගනු ලැබේ. `pg_type` විෂයතල පේළි, පේළි විස්තරවල `typlen` සහ තාර්කික පිටපත්කරණයේ විස්තාරණ වර්ග ප්‍රකාශන සියල්ල මෙයින් අගයන් ලබාගන්නා බැවින්, සෑම ස්තරයක්ම වෙන වෙනම සංඛ්‍යා වගුවක් පවත්වාගෙන යාම වැළක්වේ.

විස්තාරණ වර්ග `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` සහ `clob` ආවරණය කරයි; ස්කේලර් සහ එක-මාන ඇරේවල OID සියල්ල `OidMap::EXT_BASE` පසු වන වෙන්කර ඇති පරාසය තුළ පිහිටයි.
