# anydb_pg_err

PostgreSQL 19 diaqnostikaları, SQLSTATE qovluğu və `db/pg/*` altında yerləşən ortaq növ və daxili funksiyaların metadatası.

## Modul strukturu

- `pg_err`: `PgDiag` PostgreSQL bağlantıları üçün diaqnostik yükü təmsil edir və ortaq `anydb_base::SqlDiag`-ın tip aliasidir.
- `pg_err_gen`: Yaradılmış SQLSTATE sabitləri, şərt adları və mesaj şablonları; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` və `lookup_errmsg_sqlstate` funksiyalarını təqdim edir.
- `oid`: `OidMap` `pg_type`-dən alınan OID-ləri və massiv OID-lərini saxlayır və bütün iş sahəsində PostgreSQL növ nömrələri üçün yeganə mənbə kimi xidmət edir.
- `pg_type`: `PgTypeMeta` hər növün `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` və `typelem` məlumatlarını vahid şəkildə təqdim edir, həmçinin genişləndirmə növlərinin ad uyğunlaşdırmalarını və növ adlarının həllini təmin edir.
- `builtin`: Binder, deparser və `pg_proc` lüğəti tərəfindən paylaşılan daxili funksiyaların adlarının tam reyestri.

## Xüsusiyyətlər

Standart olaraq heç bir xüsusiyyət aktivləşdirilmir. `errmsg-lookup` yalnız bir alət və ya test PostgreSQL mesaj şablonlarını SQLSTATE əsasında ters axtarış etməli olduqda aktivləşdirilir; istehsal obrazları bu cədvəli standart olaraq ehtiva etmir:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Növ metadatası

`OidMap` və `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` və `db/pg/sysview` tərəfindən paylaşılır. `pg_type` qovluğu sətirlərindəki və sətir təsvirlərindəki `typlen` dəyərləri, həmçinin məntiqi replikasiya üçün genişləndirmə növlərinin elanları bura mənbədən götürülür ki, hər bir qat öz nömrə cədvəlini saxlamasın.

Genişləndirmə növləri `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` və `clob` növlərini əhatə edir. Skalyarlar və birölçülü massivlər üçün OID-lər `OidMap::EXT_BASE`-dən sonra gələn təyin olunmuş diapazona daxildir.
