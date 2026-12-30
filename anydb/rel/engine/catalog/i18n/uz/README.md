# anydb_catalog

anydb ning cheksiz `u64` katalogi, bir yo'lli `phys_table_id` jismoniy joylashuvi va millisekund darajasidagi bekor qilish.

`OrgId -> DatabaseId -> SchemaId -> TableId` to‘rt darajali nomlar makonining yuqori chegarasi yo‘q; metama’lumotlar `phys_table_id` qiymati `1..=1023` bo‘lgan zaxira tizim jadvallarida saqlanadi, alohida obyektlar ehtiyoj bo‘yicha qidiriladi, doimiy xotirada saqlanadigan ma’lumotlar esa faqat faol jadvallar soniga bog‘liq.


## Foydalanish

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Global identifikatorlarni yagona tarzda `anydb_autoid::SysIdAllocator` ajratadi, katalog qatlami endi mahalliy ajratgichni ushlab turmaydi.

## Interfeys

### Nomlar makoni va tizim jadvallari

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: `(org, database, schema, table)` bo‘yicha qatorlarni qidirish uchun tashkil etilgan.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` teskari qidiruv; `1..=16383` doimiy ravishda ichki boshlang‘ich obyektlar uchun ajratilgan, foydalanuvchi obyektlari esa `16384` dan boshlanadi.
- CDC metama’lumotlar diapazoni `[SYS_META_DB, 64)` bo‘lib, ma’lumotlar omborlari, shemalar, obyektlar, teskari OIDlar, rollar jadvali va tashkilot tizim jadvallarini o‘z ichiga oladi; `meta_stream_range` to‘qqiz baytli jadval prefiksi bilan chegaralarni belgilaydi hamda `_r` qatorlar makoni va `_i` indeks makonini birgalikda qamrab oladi.
- Muvofiqlashtirish jadvallari `[64, 71]` oralig‘ida joylashgan: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; yuqori chastotali `SYS_SSI_EPOCH=72`. Ularning hech biri CDC metama’lumotlar oqimiga kiritilmaydi.
- CDC tizim tashqarisidagi soha `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` butun diapazonni qamrab oladi, kalitlarning kodlanishi va dekodlanishi `org_id_be || db_id_be || ... || node_id` bilan tugaydi va tugun bo‘yicha kilitsiz yangilashni qo‘llab-quvvatlaydi.
- `SYS_AUTOID`: avtomatik oshirib borish oynasining suv sathi; kaliti `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` tashkilot bo‘yicha tozalashning aniq diapazonini beradi.
- `SYS_GC_LEASE`: har bir Keyspace GC muvofiqlashtiruvchisining ijara muddati. Uni ushlab turuvchi 128 bitli jarayonning o‘ziga xos identifikatori bo‘lib, muddatining tugashi PD TSO ning jismoniy millisekundidan olinadi; `Catalog::acquire_gc_lease` o‘qish, muddatining tugashi aniqlanishi va CAS yozuvini bir xil `start_ts` yordamida bajaradi, ma’lumotlar yo‘q bo‘lsa `Assertion::NotExist` yuz beradi.
- `SYS_NODE_LEASE`: tugun pulsi; tugun raqami, ijara egasi, qo‘llanilgan schema versiyasi va eng eski faol tranzaksiyaning `start_ts` qiymatini qayd etadi.

Barcha tizim jadvallari `b't' || encode_i64(id) || b"_r"` shakliga rioya qiladi, shu sababli ular to‘g‘ridan-to‘g‘ri TiKV tranzaksiyalari, Row v2 va CDC dan foydalanishi mumkin. Katalog va avtomatik oshirib borish qatlamlari bir xil yuborish yadrosidan foydalanadi: birgina sohada va kalitlar soni yuqori chegaradan oshmasa, bir bosqichli yuborish sinanadi; `already_committed_ts` ga duch kelinganda natija darhol muvaffaqiyatli hisoblanadi; bir bosqichda natija kutilayotganda faqat asosiy kalitning holati o‘qish orqali tekshiriladi; ikkinchi bosqichga o‘tilgach yordamchi kalitlar uchun qaytarib olish amallari yuborilmaydi.

### Bir yo'lli `phys_table_id` jismoniy joylashuvi

- Jismoniy jadvallar, shemalar, ko‘rinishlar, ketma-ketliklar, OIDlar, qator raqamlari, GIN hujjat raqamlari, GC vazifalari raqamlari va DDL ishlarining raqamlari `anydb_autoid` ning holatsiz monoton oynasi tomonidan yagona tarzda ajratiladi, barcha hisoblash tugunlari esa bir xil suv sathi qatorini baham ko‘radi.

### Kesh va bekor qilish

- `BoundedLru`: `hio_slab::Slab` uyachalari va tizimga integratsiyalangan ikki tomonlama bog‘langan ro‘yxat; mos kelish, qo‘shish va olib tashlash amallari O(1) vaqt talab qiladi; uyachalar jadvali va indekslar ehtiyoj bo‘yicha kengaytiriladi, bo‘sh joylar qayta tiklanayotganda konteynerlar qisqartirilib, ozod etiladi.
- `CatalogCache` `Rc<TableMeta>` va dialekt kengaytmalarini saqlaydi, mos kelishda nol nusxalash amalga oshiriladi; `get_cached` ulashilgan yozuvni bevosita qaytaradi.
- `CatalogInvalidation`: atigi beshta `u64` dan iborat `Copy` xabari bo‘lib, `hio` mesh orqali yadro orasida tarqatilishi mumkin; `table_id == 0` butun keshni tozalashni bildiradi, qolgan holatlarda esa faqat maqsadli jadval keshdan olib tashlanadi. `apply_invalidation` faqat `&self` ni qarzga oladi.
- `MetaStream::invalidation`: to‘qqiz baytli metama’lumotlar diapazonidagi CDC voqealarini bekor qilish xabarlariga aks ettiradi; metama’lumotlarga mansub bo‘lmagan kalitlar esa qo‘shimcha ajratish qilmasdan o‘tkazib yuboriladi.

### Metama’lumotlar modeli

- `ColumnMeta`: `col_id >= 1`, `default_val` Row v2 orqali qayta yozmasdan ustunlarni to‘ldirishni qo‘llab-quvvatlaydi, `attgenerated` esa oddiy, saqlanib hosil qilinadigan va virtual hosil qilinadigan ustunlarni ajratadi.
- `ConstraintMeta`: PostgreSQL 17+ uchun birinchi darajali `NOT NULL` cheklovlarni (`contype = 'n'`) hamda `conenforced`, `conperiod` qoʻllab-quvvatlaydi.
- `IndexMeta`: tartib ifodasining baytlarini, `nulls_not_distinct`, `INCLUDE` ustunlari va onlayn holatni saqlaydi.
- `OrgMeta`: `timeout_ceiling` tashkilotning eng yuqori darajadagi avtoritet hisoblanadi, `max_conn` tashkiliy ulanishlar sonini cheklaydi (`0` – cheksiz), `require_tls` har bir tashkilot boʻyicha TLS majburiy qilinadi.
- `DatabaseMeta`: baza nomi, egasi va saralash ma'lumotlaridan tashqari, `timeout_ceiling` va `max_conn` qoʻshildi; yozilganda oʻziga mansub tashkilotdan keng boʻlishi mumkin emas.
- `RoleMeta`: `(org_id, role_id)` boʻyicha saqlanadi, `(org_id, name)` boʻyicha nom indeksi tuziladi; tarkibiga `scope`, `allowed_db_id`, kirish hamda baza yaratish / rol yaratish / audit / replicatsiya bayroqlari, `conn_limit`, `rolvaliduntil`, SCRAM tekshiruv parametrari va `timeout_ceiling` kiradi. Har xil tashkilotlar `app`, `readonly` kabi xuddi shu nomli rollarga ega boʻlishi mumkin.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: yozilganda pastki qatlam tashkilotdan keng boʻlmasligi tekshiriladi, chegaradan oshishda SQLSTATE `42501` qaytariladi, bir tashkilotda xuddi shu nomli rol uchun `42710` qaytariladi; yaratish va nom oʻzgartirishda mavjud emasligi da'vosi orqali nom indeksi yagonaligi ta'minlanadi, oʻchirish va nom oʻzgartirishda nom indeksi sinxron ravishda yangilanadi.
- `TableMeta.tier_policy`: issiq-sovuq qatlamlash va yozish strategiyasi, standart qiymat – `HOT_ONLY`.
- `DatabaseMeta`: `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype` maydonlari toʻldirildi.
- Kodlash faqat bitta normativ yopiq formatga ega: mustaqil yadro maydonlaridan keyin ixtiyoriy dialekt TLV dumi keladi. Massiv ustunlari bir vaqtning oʻzida aniq `*Array` hamda `AnyArray + elem_type` ikki koʻrinishini saqlaydi, `elem_type` bezosson qayta oʻqishni ta'minlaydi.
- Barcha murakkab yozish amallari bir xil `start_ts` doirasida oʻqish, tekshirish va oldindan yozishni bajaradi; `register_table` yozishdan oldin kuzatilgan bekor qilish suv sathini qayd etadi, tasdiqlanishdan keyin yangilik darajasiga qarab kesh qayta toʻldiriladi.
