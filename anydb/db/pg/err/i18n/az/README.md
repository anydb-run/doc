# anydb_pg_err

PostgreSQL 19 diaqnostik məlumatları, SQLSTATE kataloqu, eləcə də `db/pg/*` altındakı paylaşılan tiplərin və daxili funksiyaların metaməlumatları.

## Modul strukturu

- `pg_err`: `PgDiag` PostgreSQL bağlantısının diaqnostik yüküdür; takma adı paylaşılan `anydb_base::SqlDiag`-dır.
- `pg_err_gen`: Yaranmış SQLSTATE sabitləri, şərt adları və mesaj şablonları; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` və `lookup_errmsg_sqlstate` funksiyalarını təmin edir.
- `oid`: `OidMap` `pg_type` mənbəsindən gələn OID-ləri və massiv OID-lərini saxlayaraq bütün iş sahəsində PostgreSQL tip nömrələri üçün yeganə mənbə rolunu oynayır.
- `pg_type`: `PgTypeMeta` hər tip üçün `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` və `typelem` qiymətlərini vahid şəkildə təqdim edir, həmçinin genişləndirilmiş tip adlarının uyğunlaşdırılmasını və tip adlarının təhlilini həyata keçirir.
- `builtin`: Bağlayıcı, əks-təhlilçi və `pg_proc` lüğəti tərəfindən paylaşılmaq üçün daxili funksiya adlarının tam qeydiyyatı.

## Funksiyalar

Varsayılan olaraq heç bir funksiya aktivləşdirilmir. `errmsg-lookup` yalnız alət və ya test SQLSTATE vasitəsilə PostgreSQL mesaj şablonlarını əks istiqamətdə axtarmaq lazım olduqda aktivləşdirilir; istehsal mühiti imicləri bu cədvəli varsayılan olaraq ehtiva etmir:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Növ metadatası

`OidMap` və `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` və `db/pg/sysview` tərəfindən paylaşılır. `pg_type` kataloqundakı sətirlərdə və sətir təsvirlərindəki `typlen` qiymətləri, eləcə də lojik replikasiyanın genişləndirilmiş tip bəyanları məhz buradan gəlir ki, hər bir təbəqə öz ədədi cədvəlini ayrıca aparmasın.

Genişləndirilmiş tiplərə `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` və `clob` daxildir. Skalyarların və birölçülü massivlərin OID-ləri `OidMap::EXT_BASE`-dən sonrakı ehtiyat diapazonunda yerləşir.
