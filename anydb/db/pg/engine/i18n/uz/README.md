# anydb_pg_engine

Ichki jarayonli PostgreSQL 19 mexanizmi. U katalog, sessiya, DDL, DML, jarayonlar, ikkinchi darajadagi holat va mantiqiy replikatsiyani tarmoq protokoli serveri tomonidan boshqariladigan statik modulga yig'adi.

## Hal qiladigan muammo

PostgreSQL'ning ijro steki tarmoq protokolining o'zidan ancha kattaroq. Mexanizm va protokol serverini bitta ilova qatlamidagi crate'ga aralashtirish boshqa mexanizmlarni ushbu parser va executor bilan bog'lanishga majbur qiladi hamda ilova qatlamini shu darajada shishiradiki, uni tekshirish qiyin bo'ladi.

Bu crate faqat PostgreSQL mexanizmi qismini saqlab qoladi:

- Katalog saqlanish, tashkilot katalogi va deskriptor keshi
- Sessiya ijrosi: to'liq `parser -> plan -> exec -> sysview -> gen` pipeline
- DDL, DML, bo'limlash, indekslar, triggerlar va PL/pgSQL jarayonlari
- Ikkinchi darajadagi holat (HNSW, GIN, to'liq matnli qidiruv, spill)
- Ikkilangan mantiqiy replikatsiya va plugin kengaytma hosti

Protokolga bog'liq bo'lmagan Keyspace, katalog o'zgarishi obunasi, GC va konfiguratsiya [`anydb_runtime`](https://crates.io/crates/anydb_runtime) dan olinadi; tarmoq protokoli serveri esa `anydb_pg_server` dan olinadi.

## Ishlatish

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` haqiqiy tashkilot autentifikatsiyasini, kiruvchi replikatsiyani, `pgoutput` chiquvchini va tarmoq protokoli serveri turlarini ulaydi; ilova qatlami uni bevosita ro'yxatga oladi—o'rinbosar stublar talab qilinmaydi.

## Xususiyatlar

- Hech qanday xususiyat yoqilmagan: mexanizm yadrosi
- `mock`: testlash va yagona tugunli debug qilish uchun ichki jarayonli TiKV/PD simulyatorini yoqadi
- `pg_abi`: tabiiy C kengaytma hostini bog'laydi
- `builtin_all` va alohida kengaytma xususiyatlari (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ichki kengaytmalarni yoqadi

`mock` chiqarilish qurilmalaridan chiqariladi.
