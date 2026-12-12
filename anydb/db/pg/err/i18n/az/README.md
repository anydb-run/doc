# anydb_pg_err

PostgreSQL 19 diaqnostikası, SQLSTATE kataloqu, eləcə də `db/pg/*` tərəfindən paylaşılan tiplərin və daxili funksiyaların metaməlumatları.

## Modul strukturu

- `pg_err`: `PgDiag` PostgreSQL xətti üzrə diaqnostik yüküdür və paylaşılabilən `anydb_base::SqlDiag` tipinə alternativ adlandırılmışdır.
- `pg_err_gen`: SQLSTATE sabitlərini, şərt adlarını və mesaj şablonlarını yaradır; kənar istifadə üçün `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` və `lookup_errmsg_sqlstate` funksiyalarını təqdim edir.
- `oid`: `OidMap` `pg_type` tipinin OID-lərini və massiv OID-lərini saxlayır; bütün iş sahəsi üçün PostgreSQL tip nömrələrinin yeganə mənbəyidir.
- `pg_type`: `PgTypeMeta` hər tip üçün `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` və `typelem` məlumatlarını vahid şəkildə təqdim edir; həmçinin genişləndirilmiş tip adlarının uyğunlaşdırılmasını və tip adlarının təhlilini həyata keçirir.
- `builtin`: Daxili funksiyaların tam ad siyahısıdır; bağlayıcı, tərs təhlilçi və `pg_proc` lüğəti tərəfindən birgə sorğu üçün istifadə olunur.

## Xüsusiyyətlər

Varsayılan xüsusiyyətlər boşdur. `errmsg-lookup` yalnız alət və ya test SQLSTATE əsasında PostgreSQL mesaj şablonunu geri axtarmalı olduqda aktivləşdirilir; istehsal mühiti imicləri bu cədvəli varsayılan olaraq ehtiva etmir:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tip metaməlumatları

`OidMap` və `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` və `db/pg/sysview` tərəfindən birgə istifadə olunur. `pg_type` kataloqundakı sətirlər, sətr təsvirlərindəki `typlen` dəyərləri və məntiqi kopyalanan genişləndirilmiş tiplərin elanları məhz buradan götürülür; beləliklə, hər bir səviyyənin ayrıca ədədlər cədvəli saxlamasına ehtiyac qalmır.

Genişləndirilmiş tiplər `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` və `clob` tiplərini əhatə edir; skalyar və birölçülü massiv OID-lərinin hamısı `OidMap::EXT_BASE`-dən sonrakı ehtiyat intervalına düşür.
