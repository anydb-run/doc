# anydb_pg_engine

Kemashtirilgan PostgreSQL 19 dvigateli. U kataloglar, sessiyalar, DDL, DML, rutinlar, ikkinchi darajali holatlar va mantiqiy replikatsiyani chiziq protokoli serveri boshqaradigan statik modulga birlashtiradi.

## Hal qilingan muammolar

PostgreSQL ijro stegi protokolning o'zidan ancha kattaroq. Dvigateli protokol serveri bilan bir xil ilova qatlami crate'iga aralashtirish boshqa dvigatellarni ham ushbu parser va ijrochiga ulashga majbur qiladi, bu esa ilova qatlami tobora kattalashishi va audit qilish qiyinlashishiga olib keladi.

Ushbu crate faqat PostgreSQL dvigateli qismini saqlaydi:

- Kataloglarni doimiy saqlash, kataloglarni tashkil etish va deskriptorlar keshi
- Sessiya ijro etilishi: to'liq `parser -> plan -> exec -> sysview -> gen` konveyeri
- DDL, DML, bo'limlash, indekslar, triggerlar va PL/pgSQL rutinlari
- Ikkinchi darajali holatlar (HNSW, GIN, to'liq matnli qidiruv, spill)
- Ikkilangan mantiqiy replikatsiya va plugin kengaytma hosti

Protokoldan mustaqil Keyspace, katalog o'zgarishlariga obuna, GC va konfiguratsiya [`anydb_runtime`](https://crates.io/crates/anydb_runtime) dan olinadi; protokol serveri esa `anydb_pg_server` dan olinadi.

## Foydalanish

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` haqiqiy tashkilot autentifikatsiyasi, kiruvchi replikatsiya, `pgoutput` chiquvchi format va protokol serveri turlariga ulanadi; ilova qatlami uni bevosita ro'yxatdan o'tkaza oladi — placeholder stub kodlar talab qilinmaydi.

## Xususiyatlar

- Hech qanday xususiyat yoqilmagan: dvigatel yadrosi
- `mock`: ichki TiKV/PD emulyatorini yoqadi, sinovlar va yagona tugunli sozlash uchun
- `pg_abi`: tabiiy C kengaytma hostini bog'laydi
- `builtin_all` hamda alohida kengaytma xususiyatlari (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ichki kengaytmalarni yoqish

`mock` chiqarilish qurilishida olib tashlanadi.
