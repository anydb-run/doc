# anydb_pg_repl

Standard PostgreSQL 19 va TiKV o‘rtasidagi ikki tomonlama mantiqiy replikatsiya.

Chiqish yo‘nalishida TiKV CDC `pgoutput` v1–v4 formatiga aylantiriladi; o‘zgartirilmagan PostgreSQL 19 slave bazasi `anydb` ga bevosita `CREATE SUBSCRIPTION` bajarishi mumkin.

Kirish yo‘nalishida standart master bazasi o‘qiladi, o‘zgarmagan TOAST ustunlari saqlanib qoladi va har bir yozuvga belgi qo‘yiladi; bu chiqish CDC’si yozuvlarni master bazaga qayta yuborishining oldini oladi.

## Chiqish

`LsnTsoCodec` TiKV commit vaqt tamgasini uchta PostgreSQL pozitsiyasiga akslantiradi:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Bu akslantirish TSO’ning pastki 59 bitida to‘liq tartib hosil qiladi. Ishga tushirishda `assert_commit_ts` yordamida oynadan tashqaridagi vaqt tamg‘alari rad etiladi.

`PrimaryKeepalive.wal_end` qiymati `(min_unflushed_commit_ts - 1) << 1` dan oshmaydi; yurak urishlari slave bazasiga hali yetib bormagan tranzaksiyalarni tasdiqlamaydi.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` va `START_REPLICATION ... LOGICAL` xabarlarni qayta ishlaydi. `systemid` qiymati `hash64(pd_cluster_id, keyspace_id)` dan olinadi va PD identifikatori tashqariga chiqarilmaydi.

`START_REPLICATION` ning `streaming`, `two_phase` va `messages` parametrlari o‘zgartirilmay `StreamSetup` ga o‘tkaziladi va oqimda e’lon qilinadi. `streaming` uchun `proto_version` kamida 2, `two_phase` uchun esa kamida 3 bo‘lishi hamda slot yaratilganda `two_phase` faollashtirilgan bo‘lishi talab etiladi; aks holda protokol xatosi qaytariladi.

Slot holati `SYS_REPL_SLOT` ga yoziladi, ijaraga olish epoch qiymati monoton oshib boradi. Olish, tasdiqlash va qaytarish jarayonlari o‘qilgan satr uchun compare-and-put yozuvi orqali amalga oshiriladi; ikkita worker bir xil epoch’ni bir vaqtda qo‘lga kiritishi mumkin emas. Eski worker `LeaseFenced` xatosini oladi va tasdiqlangan pozitsiyani ustidan yozib qo‘ymaydi. Har bir `StandbyStatusUpdate` `confirmed_commit_ts - 1` qiymati bilan PD `SetGCBarrier` ga murojaat qilib GC Barrier o‘rnatadi; belgi keyspace prefiksi bilan `anydb_ks{id}_slot_{id}` ko‘rinishida bo‘ladi.

`SYS_REPL_SNAPSHOT` klaster darajasida `SNAPSHOT 'export' | 'use' | 'nothing'` yozuvlarini saqlaydi; istalgan yadroda ishlayotgan `tablesync` worker bir xil `snapshot_ts` ni o‘qiy oladi. Snapsht eksportlanayotganda PD xizmatining xavfsizlik nuqtasi ham ro‘yxatga olinadi, shu tariqa dastlabki `COPY` tugashidan oldin ma’lumotlar GC tomonidan tozalanib ketmaydi.

## Kadr

`ResolvedHeap` ma’lumotlar oqimi va `SYS_META_OBJ` / `SYS_DDL_JOB` voqealarini `(commit_ts, start_ts)` bo‘yicha bitta tartiblangan oqimga birlashtiradi.

- A rejimidagi `TRUNCATE` o‘z commit vaqt tamgasida `Truncate ('T')` xabarini yuboradi; unda buyruqning `CASCADE` va `RESTART IDENTITY` bayroqlari hamda o‘chirilgan eski skope belgilanadi, shuningdek `old_scope_id` dagi kechiktirilgan o‘chirish kalitlari bloklanadi.
- Kengaytirilgan turlar (`i8..u128`, `vector`) ularni havola qiluvchi birinchi `Relation ('R')` yuborilishidan oldin `Type ('Y')` xabarini yuboradi.
- `Relation` faqat `0x01` asosiy kalit bayrog‘ini belgilaydi; `NOT NULL` va standart qiymatlar slave bazasining katalogi tomonidan ta’minlanadi.
- Sovuq holatda mavjud bo‘lmagan `OldValue` `commit_ts - 1` da qayta qidiriladi; agar u hali ham topilmasa xato qaytariladi va yangilanish hech qachon yangi satr sifatida qabul qilinmaydi.
- v4 to‘xtatilish yozuvi 24 baytli `abort_lsn` / `abort_time` ma’lumotlarini o‘z ichiga oladi.
- Tranzaksiyalar satrma-satr yuboriladi; har bir satr orasida yuborish navbati tozalanadi. Bitta oqimda ko‘pi bilan 64 MiB ma’lumot buferlanadi (`ReplConfig::max_buffer_len`).

## Kirish

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` va `verify-full` qiymatlarini qabul qiladi.

`PgReplSubscriber` ketma-ket ravishda `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, dastlabki `COPY` va `START_REPLICATION ... (origin 'none', proto_version '4')` amallarini bajaradi. `applied_lsn` oxirgi diskka yozilgan commit pozitsiyasini ko‘rsatadi; chaqiruvchi uni doimiy saqlab, qayta ulanishdan keyin `resume_from` ga uzatishi mumkin.

`InboundState` qabul qilingan xabarlarni `InboundSink` ga tatbiq etadi. `Origin` eng so‘nggi yuqori oqim manbai pozitsiyasini qayd etib iste’mol qiladi; `Message` iste’mol qilinadi, ammo holatni o‘zgartirmaydi; `BeginPrepare` ikki bosqichli tranzaksiyani boshlaydi; `Prepare` esa uni `InboundSink::prepare` ga topshiradi. `'u'` ustuni uchun avval TiKV’dagi joriy satr o‘qiladi, so‘ng eski qiymat qayta yoziladi; `NULL` hech qachon yozilmaydi.

Diskka yozish hook’i `session_replication_role = replica` qiymatini ham qabul qilganda, har bir tranzaksiyaga `REPL_INBOUND_SOURCE = 1` belgisi qo‘yiladi; bu chiqish `filter_loop` bilan birgalikda ikki tomonlama nol sikl hosil qiladi.

## Orqa qism chegarasi

`ReplBackend` yagona saqlash shartnomasidir. Joriy etish qatlami uni keyspace mijozlari, katalog keshi va PD mijozlari yordamida amalga oshiradi; `pg/repl` `pg/server` ostida joylashib, faqat `pg/spi` ga bog‘liq.

`PgReplService` `ReplHandlerSpi` ni amalga oshiradi; ulanishni server o‘zi saqlab qoladi va PostgreSQL 19 `tablesync` talablariga muvofiq SQL hamda replikatsiya buyruqlarini aralashtirib yo‘naltiradi.

## Cheklovlar

- Fizik replikatsiya buyruqlarini (`BASE_BACKUP`, `UPLOAD_MANIFEST`) rad etish.
- `REPLICA IDENTITY NOTHING` belgilangan jadvaldagi `DELETE` rad etiladi: `pgoutput` kalit tuple'ini taqdim qila olmaydi.
- `prefer` avval TLS orqali ulanadi, faqat server yangilanishni rad etganda ochiq matnga qaytadi; `allow` esa avval ochiq matn orqali ulanadi, server ochiq matnni rad etsa TLS orqali qayta urinishadi. Avtotentifikatsiya muvaffaqiyatsiz bo'lsa, qayta urinish amalga oshirilmaydi.
- Dvigatel orqa qismdan mustaqil; TiKV adapteri va PostgreSQL 19 konteyneri uchun boshidan oxirigacha testlar joylashtirish va integratsiya qatlamiga kiradi.
