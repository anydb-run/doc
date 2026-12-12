# anydb_pg_err

PostgreSQL 19 teşhisleri, SQLSTATE dizini ve `db/pg/*` tarafından paylaşılan tür ile yerleşik işlev meta verileri.

## Modül yapısı

- `pg_err`: `PgDiag`, PostgreSQL bağlantı teşhis yüküdür; paylaşılan `anydb_base::SqlDiag` yapısına takma ad olarak atanır.
- `pg_err_gen`: Oluşturulan SQLSTATE sabitleri, koşul adları ve mesaj şablonları; dışarıya `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ve `lookup_errmsg_sqlstate` işlevlerini sunar.
- `oid`: `OidMap`, `pg_type` tablosundaki OID'leri ve dizi OID'lerini yönetir; tüm çalışma alanı için tek PostgreSQL tür numarası kaynağıdır.
- `pg_type`: `PgTypeMeta`, her tür için `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ve `typelem` alanlarını standart bir biçimde sunar; aynı zamanda genişletilmiş tür adları için eşleme ve tür adı çözümlemesi sağlar.
- `builtin`: Bağlayıcı, ters ayrıştırıcı ve `pg_proc` sözlüğü tarafından ortaklaşa sorgulanan yerleşik işlev adlarının tam listesi.

## Özellikler

Varsayılan özellikler boş bırakılmıştır. `errmsg-lookup` özelliği yalnızca bir araç veya testin SQLSTATE üzerinden PostgreSQL mesaj şablonlarını tersine araması gerektiğinde etkinleştirilir; üretim imajları bu tabloyu varsayılan olarak içermez:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tür meta verileri

`OidMap` ve `PgTypeMeta`, `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ve `db/pg/sysview` tarafından ortaklaşa kullanılır. `pg_type` dizini satırları, satır açıklamalarındaki `typlen` değeri ve mantıksal kopyalamanın genişletilmiş tür bildirimleri bu yapıdan alınır; böylece her katmanın ayrı bir sayısal tabloyu yönetmesi önlenir.

Genişletilmiş türler `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ve `clob` türlerini kapsar; skaler ve tek boyutlu dizilerin OID'leri `OidMap::EXT_BASE` değerinden sonraki ayrılmış aralıkta yer alır.
