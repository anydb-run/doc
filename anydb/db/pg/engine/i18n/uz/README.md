# anydb_pg_engine

Protsess ichidagi PostgreSQL 19 mexanizmi. U kataloqlar, sessiyalar, DDL, DML, rutinlar, ikkinchi qatlam holati va mantiqiy replikatsiyani sim protokoli serveri tomonidan boshqariladigan statik modullarga birlashtiradi.

## U qanday muammoni hal qiladi

PostgreSQL ijro stog'i sim protokolinin oʻzidan ancha kattadir. Mexanizmni protokol serveri bilan bir ilova qatlami paketiga aralashtirish boshqa mexanizmlarni ushbu tahlilgich va ijrochiga bogʻlanishga majbur qiladi, shuningdek, ilova qatlamini tekshirish qiyin boʻladigan darajada shishib ketadi.

Ushbu crate faqat PostgreSQL mexanizmi qismini saqlab qoladi:

- Katalog doimiy saqlash, ijarachilar katalogi va deskriptorlar keshi
- Sessiyada `parser -> plan -> exec -> sysview -> gen` butun zanjirining ijrosi
- DDL, DML, boʻlimlash, indekslar, triggerlar va PL/pgSQL rutinlari
- Ikkinchi qatlam holati (HNSW, GIN, toʻliq matnli qidiruv, oshirib yozish)
- Ikki tomonlama mantiqiy replikatsiya va plagin kengaytmalarining hosti

Protokoldan mustaqil Keyspace, katalog oʻzgarishlariga obuna boʻlish, GC va konfiguratsiya [`anydb_runtime`](https://crates.io/crates/anydb_runtime) dan olinadi; sim protokol serveri esa `anydb_pg_server` dan olinadi.

## Ishlatish usuli

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` haqiqiy ijarachi autentifikatsiyasi, kiruvchi replikatsiya, `pgoutput` chiquvchi qismi va sim protokol serveri turini bogʻlaydi; ilova qatlami uni toʻgʻridan-toʻgʻri roʻyxatdan oʻtkazadi, placeholder implementatsiya talab etilmaydi.

## Xususiyatlar

- Boʻsh xususiyat: mexanizmning oʻzi
- `mock`: Protsess ichidagi TiKV/PD emulyatorini yoqadi, sinovlar va yagona kompyuterda debug qilish uchun
- `pg_abi`: Asli C kengaytmalarining hostiga bogʻlanadi
- `builtin_all` va alohida kengaytma xususiyatlari (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ichki kengaytmalarni yoqadi

`mock` chiqariladigan buildga kiritilmaydi.
