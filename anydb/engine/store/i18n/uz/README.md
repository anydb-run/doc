# anydb_store

anydb qator saqlash va tranzaksiya yoʻnaltirishi.

Qator maʼlumotlari TiKV Row Format v2 boʻyicha kodlanadi va CRC32 tekshiruvi bilan birga beriladi; `values` ichida tegsiz v2 yuklama bor (butun sonlar minimal kenglikda kichik beshta, suzuvchi nuqta 8 baytlik solishtiruvchan kodlashda, matn va vektorlar xom baytlar sifatida), bu TiKV `write_v2_as_datum` ga mos keladi, tekshiruv bayllari esa `encode_for_checksum` ning `i64_le`, `u64_le`, `u32_le(len) || raw` meʼyorlari boʻyicha hisoblanadi. Tekshiruv toʻgʻridan-toʻgʻri xom yuklama boʻlagi ustidan qayta hisoblanadi, qisman ustun proyeksiyasi soʻralmagan ustunlarni dekodlash yoki nusxalamaydi. Oʻqishda ustun maskasi boʻyicha proyeksiya qilinadi, yetishmaydigan ustunlar avtomatik ravishda `ColumnMeta::default_val` ni oladi, shuning uchun `ADD COLUMN DEFAULT <konstanta>` mavjud qatorlarni qayta yozishni talab qilmaydi.

Mode A umumiy jadvalning har bir oʻqish/yozish kaliti `_scope_id` ga ega, skanerlash intervali `[0x04 || scope, 0x04 || (scope + 1))` ichida qamrab olinadi, tashkilotlar oʻrtasida xato oʻqish boʻlmaydi.

Tranzaksiya qatlami pesimizm, optimistik va konveyer shakllarini birlashtirib boshqaradi: yagona kalit nuqta bloki `WakeUpModeForceLock` dan, koʻp kalit partiyaviy bloki `WakeUpModeNormal` dan foydalanadi; `FOR SHARE` / `FOR KEY SHARE` TiKV 9 umumiy bloki sifatiga, `FOR UPDATE` / `FOR NO KEY UPDATE` esa ekskluziv blok sifatiga xaritalanadi, ikkalasi ham `NOWAIT` va `SKIP LOCKED` ni qoʻllaydi.

`READ COMMITTED` uchun `RcCheckTs` default ravishda yoqilgan: toʻqnashuvlar `TimeoutBudget` doirasida chegarali qayta urinishlar bilan ishlanadi; sahifali skanerlash vaqt belgilarini yangilashda butun skanerlashni qayta ochadi, bir xat ichida sahifalar orqali turli snaryadlarni koʻrishning oldini oladi.

`SAVEPOINT` lokal qoplamali qatlamda chuqurlik boʻyicha yozuvlarni, `NOTIFY` ni va har bir kalit uchun blok kuchini saqlaydi; qisman tranzaksiyani ortga qaytarish faqat shu qatlamda yangi qoʻshilgan qator bloklarini ochadi; shu qatlam tashqi umumiy blokini ekskluziv blokka koʻtarganda, ortga qaytarish uni umumiy blokka tushiradi, tashqi blok oʻz oʻrnida qoladi. Ochilishi kerak boʻlgan bloklar hash toʻplami orqali takrorlanishdan tozalaydi, ortga qaytarish xarajati shu qatlamdagi bloklar soniga proporsional.

`SERIALIZABLE` nuqta oʻqish kalitlarining `Mutation::Lock` va jadval darajasidagi `SYS_SSI_EPOCH` versiya qatorlari tekshiruvi orqali yuborishda parallel yozuv ogʻishi rad etiladi va `40001` qaytariladi. Oʻqish toʻplami bloklari va epox qatorlari old yozuvi `DoConstraintCheck` bilan jihozlangan, bundan TiKV 9 versiya toʻqnashuvini tekshirishdan oʻtkazib yuborishning oldini olinadi. `SqlTxn::scan*` ga toʻgʻridan-toʻgʻri qoʻngʻili interval prefiksi boʻyicha epox roʻyxatga olinadi: belgisiz yoki umumiy qoʻlda asosiy kalitlar Mode A sohasi baytlar darajasida farqlanmaydi, shuning uchun ham sohasiz, ham nomzod soha uchun ikkala epox bir vaqtda roʻyxatga olinadi, Mode B skanerlash jadval darajasidagi xiro oʻqishni oʻtkazib yubormasligi uchun. Bir xil jadval yoki soha uchun epox faqat bir marta oʻqiladi.

## Foydalanish

Quyidagi namunalar `mock` xususiyatini yoqadi va jarayon ichidagi simulyatsiya klasterini toʻgʻridan-toʻgʻri boshqaradi:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Yozuvlar lokal qoplamali qatlamda qoladi va faqat yuborilganda TiKV ga oʻtadi.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfeys

### Qator saqlash

- `TableStore::new`: jadval tavsifi va asosiy kalit ustunlari bilan bogʻlaydi, fizik jadval raqamini va Mode A sohasini tekshiradi.
- `TableStore::row_key`, `row_range`: soha bilan berilgan qator kaliti va interval.
- `TableStore::get`, `batch_get`, `scan`: ustun maskasi boʻyicha oʻqish, yetishmaydigan ustunlar katalog default qiymati bilan toʻldiriladi; `batch_get` avval tranzaksiya qoplamali qatlamini tekshiradi, qolgan kalitlar bir snapshot partiyaviy oʻqishga birlashtiriladi, `BatchPointGet` va `IndexLookUp` jadvalga qaytuvda ishlatiladi.
- `TableStore::scan_index`: ikkilamchi indeksni skanerlaydi; `SERIALIZABLE` rejimida shu bilan birga jadval darajasidagi predikat versiyasini roʻyxatga oladi. Kalit intervali `Included` / `Excluded` uchlarini yarim ochiq skanerlash chegaralariga aylantiradi.
- `TableStore::put_row`, `insert`, `update`, `delete`: yozish va ikkilamchi indeksni boshqarish; `put_row` indeksni boshqarmaydi; `tier_policy` yozishni rad etganda `Error::ReadOnlyTier` (`25006`) qaytariladi. `insert` asosiy qator kaliti va pasaytirilmagan `NULL` unikal indeks kalitiga `Assertion::NotExist` qoʻshadi, takrorlangan kiritish old yozuv tomonidan rad etiladi. Oʻchirish va yangilash oʻqilgan xom qator uzunligini qayta ishlatadi, oʻchirish faqat kalit va predikat uchun zarur ustunlarni dekodlaydi; qoplamali indeks oʻchirish faqat `IndexSpec::key_of` orqali kalit tushadi, shuning uchun `INCLUDE` ustunlari oʻchirish proyeksiyasiga kirish shart emas.
- `TableStore::prepare_backfill`: onlayn indeks yaratish uchun qayta ishlatiladigan indeks spesifikasiyasini generatsiya qiladi, DDL qayta toʻldirish uni qatorma-qator ishlatadi.
- `encode_row`, `decode_row`: Row v2 kodlash/dekodlash; yuklama teglardan tozalanadi, `decode_row` TiKV meʼyorlari boʻyicha xom yuklama uchun CRC32 ni qayta hisoblaydi.

### Tranzaksiyalar

- `SqlTxn::begin_mock`, `begin_tikv`: tranzaksiya yaratadi, `SqlTxnCfg` izolyatsiya darajasini, parallellik rejimini, `txn_source` va vaqt oʻtish byudjetini belgilaydi. `begin_mock` faqat `mock` xususiyati yoqilganda kompilyatsiya qilinadi; ishlab chiqarish build default ravishda jarayon ichidagi simulyatsiya klasterini kiritmaydi.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: nuqta oʻqish avval qoplamali qatlamni tekshiradi, soʻng TiKV snapshot ni oʻqiydi; `batch_get` faqat qoplamali qatlimga tushmagan kalitlarni bir partiyaviy snapshot oʻqishiga yuboradi; skanerlash sahifali oʻqish va lokal yozuvlarni birlashtiradi, lokal oʻchirish natijani `limit` dan kam qilmasligi kerak; konveyer yangilashidan keyingi diapazon skanerlashi qoʻllab-quvvatlanmaydi.
- `SqlTxn::lock_key_li`, `get_for_update`: `LockStrength` va `LockWait` boʻyicha bloklaydi; `NoWait` `55P03` qaytaradi, `SkipLocked` toʻqnashuv kalitlarini oʻtkazib yuboradi.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: qisman tranzaksiya yozuvlari va xabarlashuv buferi; asosiy chuqurlik qoplamali yuqori qatlamlar uchun ortga qaytarish jurnalini yozmaydi, `RELEASE` va `ROLLBACK TO` qisman tranzaksiya jurnalini toʻgʻridan-toʻgʻri chiqarib oladi va ota qatlamga qoʻshadi, har bir kalit uchun klon qilmaydi.
- `SqlTxn::flush_chunk`: faqat pesimistik qulflar va saqlash nuqtalari bo'lmaganda pipeline orqali yozishni yoqadi; yozishdan keyin `ROLLBACK TO SAVEPOINT` ni rad etadi.
- `SqlTxn::commit`, `rollback`: tasdiqlashdan oldin SSI tekshiruvini o'tkazadi, qaytarishda esa barcha qulflar darhol bo'shatiladi. Haqiqiy TiKV `start_ts` dagi `RcCheckTs` nuqtali o'qish to'plami orqali bir vaqtda kechayotgan tasdiqlashlarni bir martalik aniqlaydi va qo'shimcha PD timestamp so'ramaydi; emulyator mahalliy versiya jadvalini so'raydi.
- `SqlTxn::attach_schema_validator`: tugunning mahalliy ijarasi isbotini ulaydi; ijarasi amal qilishda va versiya mos bo'lsa, tasdiqlashda katalog o'qishini o'tkazib yuboradi, muddati tugagan yoki versiya mos kelmasa, vakolatli katalog to'siq tekshiruviga qaytadi.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: saqlash nuqtasi chuqurligiga ko'ra `UsageDelta`ni (satr baytlari, indeks baytlari, yozilgan satrlar soni) qayd etadi; `RELEASE` birlashtiradi, `ROLLBACK TO` tashlab yuboradi, faqat `COMMIT` dagi `TxnOutcome.usage` ichida jamlanadi.

### Holatlar va xatolar

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; xatoga uchrashdan keyin faqat qaytarishga ruxsat etiladi, xato kodi — `25P02`.
- `Error::sqlstate`: `40001` serializatsiya muvaffaqiyatsizligi, `55P03` qulflar mavjud emas, `57014` so'rov muddati tugadi, `25P04` tranzaksiya muddati tugadi, `25P03` tranzaksiya ichida befaollik muddati tugadi, `25006` faqat o'qish qatlami, `0A000` qo'llab-quvvatlanmaydi; qadoqlangan katalog va indeks xatolari o'z SQLSTATE qiymatlarini saqlab qoladi hamda `to_pg_diag().sqlstate` bilan mos keladi.
