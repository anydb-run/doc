# anydb_pg_err

PostgreSQL 19 විනිශ්චය තොරතුරු, SQLSTATE දාහැවිල්ල, සහ `db/pg/*` යටතේ බෙදාගත වර්ග සහ අභ්‍යන්තර ශ්‍රිත මෙටාදත්ත.

## මොඩියුල් ව්‍යුහය

- `pg_err`：`PgDiag` යනු PostgreSQL සම්බන්ධතාවයක විනිශ්චය දත්ත පෙළය වන අතර, එය බෙදාගත `anydb_base::SqlDiag` ලෙස ද හැඳින්වේ.
- `pg_err_gen`：ජනනය වන SQLSTATE නියත, කොන්දේසි නාම සහ පණිවිඩ ආකෘති; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` සහ `lookup_errmsg_sqlstate` සපයයි.
- `oid`：`OidMap` විසින් `pg_type` වෙතින් ලැබෙන OID සහ ඇරේ OID පවත්වාගෙන යන අතර, මුළු කාර්ය ප්‍රදේශය පුරා PostgreSQL වර්ග අංක සඳහා එය එකම මූලාශ්‍රය වේ.
- `pg_type`：`PgTypeMeta` විසින් සෑම වර්ගයකටම `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` සහ `typelem` ඒකාබද්ධව සපයන අතර, විස්තාරණ වර්ග නාම සම්බන්ධතා සහ වර්ග නාම විශ්ලේෂණ ද සපයයි.
- `builtin`：බන්ඩ්ලරය, ප්‍රති-විශ්ලේෂකය සහ `pg_proc` ශබ්දකෝෂය බෙදාගන්නා අභ්‍යන්තර ශ්‍රිත නාමවල සම්පූර්ණ පියවිද්‍ය.

## විශේෂාංග

පෙරනිමියෙන් කිසිදු විශේෂාංගයක් සක්‍රිය නොකෙරේ. `errmsg-lookup` සක්‍රිය වන්නේ මෙවලමකට හෝ පරීක්ෂණයකට SQLSTATE මඟින් PostgreSQL පණිවිඩ ආකෘති ප්‍රති-සෙවීමක් අවශ්‍ය වන විට පමණි; නිෂ්පාදන පින්තූරයක් තුළ පෙරනිමියෙන් මෙම වගුව ඇතුළත් නොවේ:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## වර්ග මෙටාදත්ත

`OidMap` සහ `PgTypeMeta` යන ඒවා `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` සහ `db/pg/sysview` විසින් බෙදාගනු ලැබේ. `pg_type` දාහැවිල්ල පේළි සහ පේළි විස්තරවල `typlen` අගයන්, තාර්කික පිටපත්කරණයේ විස්තාරණ වර්ග ප්‍රකාශන ද මෙතැනින් ලැබෙන්නේ, විවිධ ස්තර වෙන වෙනම සංඛ්‍යාත්මක වගු පවත්වාගෙන යාම වැළැක්වීමටය.

විස්තාරණ වර්ග අතර `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` සහ `clob` ඇතුළත් වේ. අදිශ සහ එක්-මාන ඇරේවල OID සියල්ලම `OidMap::EXT_BASE` පසු වෙන්කර ඇති පරාසය තුළ පිහිටයි.
