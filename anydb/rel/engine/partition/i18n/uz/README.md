# anydb_partition

anydb ning deklarativ partitsiya qatlami.

`RANGE`, `LIST`, `HASH` va ko'p qavatli bo'lmag'ul partitsiyalar bitta partitsiya katalogini umumbulishadi. Har bir partitsiya mustaqil `phys_table_id` ga ega; `DROP PARTITION` faqat bitta fizik intervalni yo'q qiladi, sarflangan vaqt tarixiy qatorlar sonidan mustaqil.

Partitsiyalarni qisqartirish TiKV da hali amalga oshirilmagan `TypePartitionTableScan` ga tayoqli emas: replaniruvchi avval predikat bo'yicha qisqartiradi, so'ngra tegib tushgan partitsiyalarni chegara qo'yilgan parallel `Append` ga kengaytiradi. Doimiy yo'naltirish doimiy chegaralardagi ikkilik qidiruv, ro'yxat yo'naltirishi bitta standartlashtirilgan yadro qidiruvi, shek yo'naltirishi bitta modul qidiruvi.

Partitsiyalar orali `UPDATE` da manba va maqsad fizik jadvalar farqlanadigan holatda bir bosimlik commit taqiqlanadi, barcha operatsiyalar bitta Percolator tranzaksiyadan o'tadi. Materializatsiyalangan ko'rinish yangilashlari va CDC inkremental tadbirlari uchun `anydb_ddl` ni ko'ring.

## Ishlatish

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Bitta partitsiya tegib tushganda faqat bitta skanerlash yuboriladi; o'n minglab partitsiya tegib tushganda ham oyna byudjetdan oshmaydi.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfeys

### Partitsiya katalogi

- `SchemeCfg`, `PartitionScheme::new`: partitsiya kalitini, strategiyani va ildiz jadval identifikatorini e'lon qiladi; konstruktorda chegaralar kengligi, turi va qoplighi tekshiriladi.
- `PartitionMeta`: partitsiya nomi, mantiqiy jadval raqami, fizik jadval raqami, ixtiyoriy `TierPolicy` qoplighi va hayot davri holati.
- `PartitionDirectory::route`: har bir qavat partitsiya kaliti bo'yicha yoparoq partitsiyaga yo'naltiradi, `INSERT`/`UPDATE` uchun ishlatiladi.
- `PartitionDirectory::prune`: `PartPred` bo'yicha qisqartiradi, doimiy tartibda joylashgan yoparoq ro'yxatini qaytaradi; `Detached` partitsiyalar avtomatik chiqarib tashlanadi.
- `PartitionDirectory::attach`, `create_default`: yangi partitsiya qo'shishdan oldin `DEFAULT` partitsiyasidagi mavjud qatorlarni skanerlaydi, yangi chegara yoki aniq ko'rsatilgan partitsiyaga tegib tushganda rad etadi.
- `PartitionDirectory::set_tier_policy`: jadval darajasi strategiyasini partitsiya bo'yicha qoplaydi; `Hash` partitsiyalari doimiy asosidagi avtomatik qatlamlashni rad etadi.
- `begin_detach`, `poll_detach`, `drop_partition`: ikki bosimlik ajratish; avval yangi yozuvlarni rad etadi va ushbu partitsiya hamda uning bo'g'ir daraxtidagi har bir yoparoq fizik jadvaldagi eski tranzaksiyalar to'liq bo'shashini kuzatadi, so'nra shu fizik jadvalarni yo'q qiladi, muvaffaqiyatsizlikda takrorlangan chaqirish mumkin.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` haqiqat bo'lganda mantiqiy jadval raqami ildiz jadvalga olinadi, fizik jadval raqami har doim yoparoq partitsiyaga ko'rsatadi.

### Fan-out va tartibli erta to'xtatish

- `FanoutBudget`: `kv/flow` moslashuvchan oynasini o'rab oladi, `max_in_flight` bir oynada parallel cheklovni belgilaydi.
- `AppendPlan::execute`: oynalar bo'yicha skanerlash yuboriladi, xo'jayin oynada parallel ishlaydi, oynalar soni partitsiyalar soni bo'yicha chiziq o'sadi, shu vaqtda yo'lda bo'lgan skanerlashlar soni chegaralanadi.
- `AppendPlan::execute_stream`: har bir sahifa tayyor bo'lganda uni chaqiruvchiga beradi, tarixiy partitsiya qatorlarini saqlamaydi; callback `ControlFlow::Break` qaytarsa darhol to'xtaydi, keyingi partitsiyalarni skanerlamaydi va har bir oynada boshida predikat byudjetini tekshiradi.
- `OrderedAppendPlan`: `ORDER BY` to'liq doimiy partitsiya kaliti bilan boshlanib qoldiq filtr predikati bo'lmasa, partitsiya tartibida skanerlab oldindan to'xtatadi; standart partitsiya, doimiy bo'lmagan strategiya yoki mos kelmas tartiblash avtomatik oddiy `Append` ga qaytadi. Qisqa sahifani to'liq iste'mol etmaslik xo'jayinning shartnomani buzishi deb hisoblanadi.

### Partitsiyalar orali qator ko'chirish

- `MovePlan`: manba/maqsad yo'li, ikki qavatli partitsiya kaliti, eski va yangi qator hamda ularning indeks elementlari, tekshiruv talab qiladigan unikallik shartlari.
- `move_row`: eski qatorni bloklaydi va uning qiymati rejadagi eski qator bilan mosligini tekshiradi, eski qator va indekslarni o'chiradi, maqsad chegarasi va unikallik shartlarini tekshiradi, yangi qator va indekslarni qo'shadi, PostgreSQL tartibi bo'yicha `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` va `RETURNING` ni ishga tushiradi; `BEFORE UPDATE` hodisasi OLD va NEW qiymatlarni bir vaqtda olib boradi. Bloklangan qiymat mos kelmasa `40001` qaytariladi, parallel o'zgartirilgan qator ko'chirilishidan saqlanadi.
- Manba va maqsad fizik jadvalar farqlanadigan holatda `MoveTxnReq::forbid_one_pc` doim haqiqat; orqa uchlari hali ham bir bosimlik commit qaytarsa xatolik qaytariladi.
- `MoveHost`: tranzaksiya ichida bloklash, qator va indekslarni o'qish/yozish, unikalik aniqlash, triggerlarning `!Send` xo'jayin roli.
