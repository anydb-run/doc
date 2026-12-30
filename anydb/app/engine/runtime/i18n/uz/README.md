# anydb_runtime

Har bir yadroga oʻrtak boʻlgan protokolga bogʻliq boʻlmagan klaster runtime. PostgreSQL, MariaDB, Oracle va Valkey old tomonlari ushbu qatlamni umuman foydalanadi; bunda istalgan old tomon boshqa protokol paketiga teskari bogʻliq boʻlib qolmasligi taʼminlanadi.

## Qaysi muammoni hal qiladi

Har bir hisoblash tugunining har bir yadrusi Keyspace ni tahlil qilish, katalogni ochish, tashkiliy maʼlumot va ishlatilish koʻrsatkichlarini oʻqish, katalog oʻzgarishlariga obuna boʻlish hamda GC xavfsiz nuqtasini oldinga surish imkoniyatiga ega boʻlishi kerak. Ushbu qobiliyatlar simit protokoliga bogʻliq emas; ularni protokol paketi ichiga joylashtirish dvigatellar oʻrtasida oʻzaro bogʻliqlikni majburlaydi.

Ushbu crate faqat protokolga bogʻliq boʻlmagan qismlarni saqlab qoladi:

- Besh koʻrinishli Keyspace tahlili (`<prefix>_sys` va toʻrt ta `<prefix>_<engine>`)
- Katalog, tashkiliy qatlam va dvigatellararo ishlatilish koʻrsatkichlari umumiy hisobi
- Tartiblangan katalog oʻzgarishlariga obuna va yadrolararo invalidatsiya proyeksiyasi
- PD xavfsiz nuqta roʻyxatga olish va katalog GC navbati oldinga siljitish

## Ishlatish usuli

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Haqiqiy klasterda `CoreClusterRuntime::connect_real` dan foydalaniladi, qolgan interfeyslar bir xil.

## Xususiyatlar

- Boʻsh xususiyat: faqat haqiqiy TiKV/PD yoʻli
- `mock`: Jaron ichidagi TiKV/PD emulyatorini yoqish, testlar va yakka tizim sozlash uchun
- `sql`: Protokolga bogʻliq boʻlmagan SQL ish muhiti `SqlRuntimeEnv` ni taqdim etadi, SQL dialekt old tomonlari uchun qayta foydalanish maqsadida

`mock` nashr qurilishiga kirmaydi; `sql` faqat bajarish kontekstini, dialektlarni, tokenizatsiyani, boʻlinishlarni va iyota kluchlarini kiritadi, hech qanday protokol tahlilchisini kiritmaydi.
