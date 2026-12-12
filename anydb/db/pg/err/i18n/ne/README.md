# anydb_pg_err

PostgreSQL 19 को निदान, SQLSTATE निर्देशिका, तथा `db/pg/*` मा साझा प्रकार र आन्तरिक फलन मेटाडेटा।

## मोड्यूल संरचना

- `pg_err`: `PgDiag` PostgreSQL लाइन निदान पेलोड हो, जसको उपनाम साझा `anydb_base::SqlDiag` हो।
- `pg_err_gen`: उत्पन्न गरिएका SQLSTATE स्थिरांक, सर्तका नाम र सन्देश टेम्प्लेट; बाहिर `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` र `lookup_errmsg_sqlstate` प्रकट गर्छ।
- `oid`: `OidMap` ले `pg_type` का OID र सरणी OID कायम राख्छ, र यो सम्पूर्ण कार्यक्षेत्रमा PostgreSQL प्रकार सङ्ख्याको एकमात्र स्रोत हो।
- `pg_type`: `PgTypeMeta` ले प्रत्येक प्रकारका `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` र `typelem` एकीकृत रूपमा उपलब्ध गराउँछ; साथै विस्तारित प्रकार नामको म्यापिङ र प्रकार नाम विश्लेषण पनि प्रदान गर्छ।
- `builtin`: आन्तरिक फलन नामको समग्र सूची, जसलाई बाइन्डर, डिपार्सर र `pg_proc` डिक्सनरी सबैले संयुक्त रूपमा खोज्न सक्छन्।

## विशेषताहरू

डिफल्ट विशेषताहरू खाली छन्। `errmsg-lookup` उपकरण वा परीक्षणले SQLSTATE अनुसार PostgreSQL सन्देश टेम्प्लेट पछाडि खोज्न आवश्यक परेको अवस्थामा मात्र सक्रिय हुन्छ; उत्पादन इमेजमा डिफल्ट रूपमा यो तालिका समावेश हुँदैन:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## प्रकार मेटाडेटा

`OidMap` र `PgTypeMeta` लाई `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` र `db/pg/sysview` ले साझा गर्छन्। `pg_type` निर्देशिकाका पङ्क्तिहरू, पङ्क्ति विवरणका `typlen`, र तार्किक प्रतिलिपिका विस्तारित प्रकार घोषणाहरू सबै यहीँबाट मान लिन्छन्, जसले प्रत्येक तहले छुट्टाछुट्टै सङ्ख्या तालिका कायम राख्नुपर्ने अवस्था हटाउँछ।

विस्तारित प्रकारहरूले `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` र `clob` लाई समेट्छन्; स्केलर र एक-आयामी सरणीका OID हरू सबै `OidMap::EXT_BASE` पछिको आरक्षित दायराभित्र पर्छन्।
