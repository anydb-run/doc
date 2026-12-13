# anydb_sysview

PostgreSQL 19 ning virtual tizim kataloglari: `pg_catalog` va `information_schema` real vaqtda sintezlanadi, diskka yozilmaydi, nusxalanmaydi va sinxronlashtirishni kutmaydi.

U koʻp ijarachili muhitda tizim jadvallarining shishib ketishi muammosini hal qiladi: million jadvallar million fizik katalog satrlarini yuzaga keltirmaydi, mijoz koʻradigan obyektlar doim joriy katalogga mos boʻladi.

## Skanerlash

`VirtualSysTableScan` satrlarni blok boʻyicha oqim tarzida chiqaradi. Sanab chiqishda xotira hajmi oʻzgarmaydi; `oid = X`, `attrelid = X` yoki `(relnamespace, relname)` predikatlari bitta `SYS_META_OID` nuqtali qidiruv sifatida tahlil qilinadi va butun nomlash maydoni yurgan oʻtilmaydi.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` ning `RoleScope` i fizik koʻrinish doirasini belgilaydi: baza darajasidagi rollar faqat joriy bazani oʻqiydi, ijarachi administratorlari butun ijarachini oʻqiydi, klaster superfoyllari esa ijarachilar oʻrtasida kiradi. Ijarachilar oʻrtasidagi izolyatsiya SQL `WHERE` ga bogʻliq emas.

Statik lug�atlar kompilyatsiya davrida yaratiladi: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` va boshqalar; qidiruvda dyux xotira ajratilmaydi.

## Kataloglarni qamrab olish

- Asosiy kataloglar PG 17/18/19 da ustunlar rivojlanishini oʻz ichiga oladi: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (jadvalning qator xavfsizligi holatini aks ettiradi), `pg_attribute.attgenerated`, shuningdek, yashirin `tableoid` va `xmin`.
- Ketma-ketliklar, cheklovlar, standart qiymatlar, siyosatlar va triggerlarning OID lari bir xil snop darajasidagi ajratish jadvali orqali qatʼiy tartibda yaratiladi: FNV-1a dastlabqi qiymat va chiziqli izlash; avval saqlangan OID lar ushlab qolinadi, bir nechta obyektlar hech qachon bir xil raqamga ega boʻlmaydi.
- `pg_roles`, `pg_user`, `pg_authid` va `pg_db_role_setting` ijarachining rollari katalogidan sintezlanadi: ulanishlar chegarasi, amal qilish muddati va ruxsat belgilari rollar metamaʼlumotlaridan olinadi; maʼlumotlar bazasi hamda rollar uchun muddat chegaralari mos ravishda sozlamalar satrlariga aks ettiriladi; manba rollar metamaʼlumotlarini taqdim etmasa, sessiyaning oʻz roliga qaytadi.
- `pg_database.datconnlimit` maʼlumotlar bazasidagi ulanishlar chegarasini aks ettiradi; `0` (meros qilingan/cheklanmagan) qiymati `-1` ga oʻtkaziladi.
- Monitoring koʻrinishlari pgAdmin 4 paneli va obyektlar daraxtini qamrab oladi: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` va boshqalar. `rolbypassrls` rolning haqiqiy `BYPASSRLS` xususiyatini aks ettiradi, superfoyllar uchun esa `true` ga qaytadi.
- `information_schema` ning toʻliq toʻplami: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` va boshqalar.
- `pg_trigger` tashqi kalitlar asosida ichki trigger satrlarini yaratadi; `pg_policy`/`pg_policies` siyosat buyruqlarini, yumshoq yoki cheklangan rejimni hamda rollar roʻyxatini aks ettiradi; `pg_policies.schemaname` jadval tegishli boʻlgan schemadan tahlil qilinadi; `information_schema.triggers` va `information_schema.sequences` jadvallar hamda ketma-ketliklar kataloglaridan real vaqtda sintezlanadi.

## Hisob-kitob koʻrinishlari

`pg_stat_tenant_usage` (9001) dan `pg_billing_current` (9005) gacha boʻlgan koʻrinishlar faqat oʻqish uchun virtual koʻrinishlar boʻlib, har bir ijarachi uchun nol saqlash hajmi bilan ishlaydi.

`storage_byte_sec` `u128` dan va kechiktirilgan oʻtkazmadan foydalanadi: bemalol bazalar boʻsh kovaklarni yozmaydi, oʻqishda esa joriy mantiqiy hajm oʻtgan soniyalar soniga koʻpaytiriladi. `pg_stat_tenant_usage` bir ijarachiga tegishli barcha koʻrinadigan bazalarni bitta satrga jamlaydi; `pg_billing_current` ning `storage_gb_month` va `storage_gib_month` qiymatlari ham oʻtkazilgan bayt-soniyalar asosida hisoblanadi.

## Tizim funksiyalari

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ruxsat va tavsif funksiyalarini baholaydi. Triggerlar, qoidalar va boʻlim tavsiflari `MetaSource` ning opsional usullari orqali OID boʻyicha qidiriladi; indekslar va cheklovlarni qidirish sessiyaning koʻrinadigan doirasini qamrab oladi (ijarachi administratorlari va klaster superfoyllari bazalar oʻrtasida qidirishlari mumkin), topilmasa «topilmadi» xatosi qaytariladi. `pg_get_viewdef` koʻrinish OID sini ham qabul qiladi; `pg_database_size` joriy koʻrinadigan bazada qidiradi va indeks baytlarini ham hisobga oladi. `set_config` orqali kiritilgan oʻzgarishlar ayni sessiyada koʻrinadi.
