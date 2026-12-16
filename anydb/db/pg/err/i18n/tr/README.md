# anydb_pg_err

PostgreSQL 19 teşhisleri, SQLSTATE dizini ve `db/pg/*` altındaki paylaşılan tür ile yerleşik işlev meta verileri.

## Modül yapısı

- `pg_err`: `PgDiag`, PostgreSQL bağlantıları için teşhis verisi yüküdür ve paylaşılan `anydb_base::SqlDiag` ile takma adlandırılmıştır.
- `pg_err_gen`: Oluşturulan SQLSTATE sabitleri, koşul adları ve mesaj şablonları; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ve `lookup_errmsg_sqlstate` işlevlerini sunar.
- `oid`: `OidMap`, `pg_type` kaynağından alınan OID'leri ve dizi OID'lerini tutarak tüm çalışma alanı genelinde PostgreSQL tür numaraları için tek güvenilir kaynak görevi görür.
- `pg_type`: `PgTypeMeta`, her türün `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ve `typelem` değerlerini tutarlı biçimde sağlar; ayrıca uzantı türü ad eşlemeleri ve tür adı çözümlemesi de sunar.
- `builtin`: Bağlayıcı, ayrıştırıcı ve `pg_proc` sözlüğü tarafından paylaşılan, yerleşik işlev adlarının eksiksiz bir kaydıdır.

## Özellikler

Varsayılan olarak hiçbir özellik etkin değildir. `errmsg-lookup`, yalnızca bir araç veya test PostgreSQL mesaj şablonlarını SQLSTATE üzerinden tersine aramayı gerektirdiğinde etkinleştirilir; üretim görüntüleri bu tabloyu varsayılan olarak içermez:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tür meta verileri

`OidMap` ve `PgTypeMeta`, `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ve `db/pg/sysview` modülleri tarafından paylaşılır. `pg_type` dizinindeki satır kayıtlarında ve satır açıklamalarındaki `typlen` değerleri ile mantıksal replikasyon için uzantı türü duyurularının tümü, her katmanın kendi sayısal tablosunu tutmasını önlemek amacıyla buradan alınır.

Uzantı türleri `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ve `clob` türlerini kapsar. Hem skalerlerin hem de tek boyutlu dizilerin OID'leri, `OidMap::EXT_BASE` değerini takip eden ayrılmış aralıkta yer alır.
