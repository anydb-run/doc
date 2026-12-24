# anydb_pg_err

PostgreSQL 19 teşhis bilgileri, SQLSTATE dizini ve `db/pg/*` altındaki paylaşılan türlerle yerleşik işlev meta verileri.

## Modül yapısı

- `pg_err`: `PgDiag`, PostgreSQL bağlantısının teşhis yüküdür; paylaşılan `anydb_base::SqlDiag` türünün bir alias'idir.
- `pg_err_gen`: Üretilen SQLSTATE sabitleri, koşul adları ve mesaj şablonları; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ve `lookup_errmsg_sqlstate` sunar.
- `oid`: `OidMap`, `pg_type` tablosundan gelen OID'leri ve dizi OID'lerini yöneterek tüm çalışma alanında PostgreSQL tür numaraları için tek kaynak olarak görev yapar.
- `pg_type`: `PgTypeMeta`, her tür için `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ve `typelem` değerlerini bir arada sunar; ayrıca genişletilmiş tür adı eşlemesi ve tür adı çözümlemesi de sağlar.
- `builtin`: Binder, deparser ve `pg_proc` sözlüğü arasında paylaşılan yerleşik işlev adlarının tam kaydı.

## Özellikler

Varsayılan olarak hiçbir özellik etkinleştirilmez. `errmsg-lookup`, yalnızca bir aracın veya testin SQLSTATE üzerinden PostgreSQL mesaj şablonlarını tersine araması gerektiğinde etkinleştirilir; üretim imajları bu tabloyu varsayılan olarak içermez:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tür meta verileri

`OidMap` ve `PgTypeMeta`, `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ve `db/pg/sysview` modülleri tarafından paylaşılır. `pg_type` dizin satırlarındaki ve satır açıklamalarındaki `typlen` değerleri ile mantıksal kopyalama için genişletilmiş tür bildirimleri, her katmanın kendi sayısal tablolarını tutmasını önlemek amacıyla buradan alınır.

Genişletilmiş türler arasında `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ve `clob` bulunur. Skalerlerin ve tek boyutlu dizilerin OID'leri, `OidMap::EXT_BASE` değerinden sonra gelen ayrılmış aralıkta yer alır.
