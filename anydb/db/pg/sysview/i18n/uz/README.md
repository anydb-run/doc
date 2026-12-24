# anydb_sysview

PostgreSQL 19 ning virtual tizim kataloglari: `pg_catalog` va `information_schema` real vaqtda sintezlanadi, diskka yozilmaydi, nusxalanmaydi va sinxronlashtirishni kutmaydi.

U ko'p tashkilotli senariylarda tizim jadvallari ko'payib ketishi muammosini hal qiladi: millionta jadval millionta fizik katalog satrini keltirib chiqarmaydi, mijoz tomonidan ko'rilayotgan obyektlar doim joriy katalogga mos keladi.

## Skanerlash

`VirtualSysTableScan` satrlarni blok boʻyicha oqim tarzida chiqaradi. Sanab chiqishda xotira hajmi oʻzgarmaydi; `oid = X`, `attrelid = X` yoki `(relnamespace, relname)` predikatlari bitta `SYS_META_OID` nuqtali qidiruv sifatida tahlil qilinadi va butun nomlash maydoni yurgan oʻtilmaydi.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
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

`SessionAuth` ning `RoleScope` fizik ko'rinadigan doirani belgilaydi: ma'lumotlar ombori darajasidagi rollar faqat joriy omborni o'qiydi, tashkilot administratorlari butun tashkilotni o'qiydi, klaster superfoylanuvchilari esa tashkilotlar orqali kiradi. Tashkilotlararo izolyatsiya SQL `WHERE` ga tayanmaydi.

Statik lug�atlar kompilyatsiya davrida yaratiladi: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` va boshqalar; qidiruvda dyux xotira ajratilmaydi.

## Kataloglarni qamrab olish

- Asosiy kataloglar PG 17/18/19 da ustunlar rivojlanishini oʻz ichiga oladi: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (jadvalning qator xavfsizligi holatini aks ettiradi), `pg_attribute.attgenerated`, shuningdek, yashirin `tableoid` va `xmin`.
- Ketma-ketliklar, cheklovlar, standart qiymatlar, siyosatlar va triggerlarning OID lari bir xil snop darajasidagi ajratish jadvali orqali qatʼiy tartibda yaratiladi: FNV-1a dastlabqi qiymat va chiziqli izlash; avval saqlangan OID lar ushlab qolinadi, bir nechta obyektlar hech qachon bir xil raqamga ega boʻlmaydi.
- `pg_roles`, `pg_user`, `pg_authid` va `pg_db_role_setting` tashkilot rollari katalogidan sintez qilinadi: ulanishlar chegarasi, amal qilish muddati va huquq belgilari rollar metama'lumotlaridan olinadi, ma'lumotlar ombori hamda rollarning muddati chegaralari mos ravishda sozlamalar satrlariga aks ettiriladi; manba rollar metama'lumotlarini taqdim etmagan taqdirda, sessiyaning o'z rollariga qaytiladi.
- `pg_database.datconnlimit` maʼlumotlar bazasidagi ulanishlar chegarasini aks ettiradi; `0` (meros qilingan/cheklanmagan) qiymati `-1` ga oʻtkaziladi.
- Monitoring koʻrinishlari pgAdmin 4 paneli va obyektlar daraxtini qamrab oladi: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` va boshqalar. `rolbypassrls` rolning haqiqiy `BYPASSRLS` xususiyatini aks ettiradi, superfoyllar uchun esa `true` ga qaytadi.
- `information_schema` ning toʻliq toʻplami: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` va boshqalar.
- `pg_trigger` tashqi kalitlar asosida ichki trigger satrlarini yaratadi; `pg_policy`/`pg_policies` siyosat buyruqlarini, yumshoq yoki cheklangan rejimni hamda rollar roʻyxatini aks ettiradi; `pg_policies.schemaname` jadval tegishli boʻlgan schemadan tahlil qilinadi; `information_schema.triggers` va `information_schema.sequences` jadvallar hamda ketma-ketliklar kataloglaridan real vaqtda sintezlanadi.

## Hisob-kitob koʻrinishlari

`pg_stat_org_usage` (9001) dan `pg_billing_current` (9005) gacha bo'lganlar faqat o'qish uchun virtual ko'rinishlar bo'lib, har bir tashkilot uchun nol hajmda saqlanadi.

`storage_byte_sec` `u128` dan foydalanadi va kechiktirilgan hisobga olishni qo'llaydi: bo'sh ma'lumotlar omborlari bo'sh kovaklarni yozmaydi, o'qishda esa joriy mantiqiy hajm o'tgan soniyalar soniga ko'paytiriladi. `pg_stat_org_usage` bir xil tashkilotdagi barcha ko'rinadigan ma'lumotlar omborlarini bitta satrda jamlaydi; `pg_billing_current` ning `storage_gb_month` va `storage_gib_month` qiymatlari ham shu tarzda hisobga olingan bayt-soniyalar asosida hisoblanadi.

## Tizim funksiyalari

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` hamda huquq va tavsif funksiyalarini baholaydi. Triggers, qoida va partitsiya deskriptorlari `MetaSource` ning ixtiyoriy metodlari orqali OID asosida so'raladi; indeks va cheklovlar qidiruvi sessiyaning ko'rinadigan sohasini qamrab oladi (tashkilot administratorlari va klaster superfoydalanuvchilari ma'lumotlar bazalari bo'ylab ishlashi mumkin), topilmasa topilmadi xatosi qaytariladi. `pg_get_viewdef` shuningdek ko'rish OID'ini qabul qiladi; `pg_database_size` joriy ko'rinadigan ma'lumotlar bazasida qidiriladi va indeks baytlarini hisobga oladi. `set_config` o'zgarishlari shu sessiya ichida ko'rinadi.
