# anydb_index

anydb ning ikkinchi darajali indekslari, klasterlash qiymatlari, vektor indekslari va onlayn qayta to‘ldirish.

Kalit–qiymat kodlash TiKV 9 `IndexScanExecutor` bilan qat’iy muvofiqlashtirilgan: yagona klaster indeks `IndexValueForClusteredIndexVersion1` ga yoziladi, oddiy indekslar esa handle’ni kalit oxiriga qo‘shadi; PostgreSQL’dagi `NULLS DISTINCT` va `NULLS NOT DISTINCT` belgilari aniq semantikaga ega. Qismiy indekslar va ifodali indekslar yozilishidan oldin lokal ravishda hisoblanadi, `INCLUDE` orqali qamrab olingan ustunlar esa lokal qiymatlar sifatida saqlanadi va `KvScan` tomonidan dekodlanadi, TiKV’ga tushirilmaydi.

Vektor indeksi KV qo‘shnilik jadvali va `VectorFloat32` ikkilik joylashuvini taqdim etadi, Mode A doirasidagi `[0x04, scope]` bo‘yicha bo‘linishga muvofiq tashkil etiladi hamda L2, kosinus va ichki ko‘paytma qidiruvlarini qo‘llab-quvvatlaydi. Onlayn indeks yaratish `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` holatlar mashinasidan foydalanadi; optimayzer uchun faqat `Public` holati ko‘rinadi.

## Foydalanish

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Kalit ustunlari, INCLUDE ustunlari va handle’ni dekodlash; stolga qayta murojaat qilish talab etilmaydi.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfeyslar

### Kalitlar va qiymatlar

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` doimiy sakkiz bayt; `Common` (barcha Mode A stollarni o‘z ichiga oladi) versiyalangan boshliqdan foydalanadi: `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` ga qarab handle’ni va qiymat belgisini qo‘shishni belgilaydi; `IndexSpec::key_of` esa faqat kalitni kodlaydi va o‘chirish hamda indeksni qayta yozishda qayta foydalaniladi.
- `IndexSpec` ilk bor ishlatilganda kalit prefiksini keshga saqlaydi; keyingi elementlar va dekodlash jarayonida joylashuvni takror tekshirish talab etilmaydi.
- `IndexSpec::decode`: kalit ustunlari, `INCLUDE` ustunlari va handle’ni tiklaydi.
- `supports_tikv_index_pushdown`: `INCLUDE` ustunlari mavjud bo‘lsa, `false` qaytaradi.

### Qismiy indekslar va ifodali indekslar

- `ExprPlan`: `compile_expr` tomonidan katalogdagi baytlardan kompilyatsiya qilinadi va `anydb_expr`ning tekis IR baholashidan qayta foydalanadi.
- `Maintainer::on_update`: predikat `false/NULL <-> true` o‘rtasida o‘zgarganda, faqat tegishli elementlar qo‘shiladi yoki o‘chiriladi.

### Vektor indeksi

- `KvHnsw`: qo‘shni satrlar, vektor satrlari, mumiya satrlari va birlashtirilishini kutayotgan navbat uchun kalit oralig‘i; Mode A doirasi ularni tabiiy ravishda ajratib turadi.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: yozish, birlashtirish, mumiya belgilash va qidiruv; qidiruv siyrak grafda chegaralangan qo‘shnilik orqali to‘ldiriladi va to‘liq vektor skaniga aylanib qolmaydi.
- `KvHnswIndex::with_logical_prefix`: chaqiruvchi tomonidan belgilangan mantiqiy prefiks bilan SQL fizik stol prefiksini almashtiradi; bu Valkey Search kabi SQL bo‘lmagan muhitlarga mustaqil tashkil etish va qayta tiklash doiralari ichida bir xil implementatsiyadan foydalanish imkonini beradi.
- `KvHnswIndex::with_hnsw_params`: ilk yozishda konfiguratsiya satrida ishlatiladigan `M` va `EF_CONSTRUCTION` qiymatlarini belgilaydi.
- `UpperLayerCache`: `BoundedLru` asosidagi qo‘shni satrlarning faqat o‘qish uchun keshi; keshga tushganda mumiya satrlari qo‘shimcha o‘qilmaydi, birlashtirish esa faqat o‘zgartirilgan kalitlarni bekor qiladi.

### Onlayn qayta to‘ldirish

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: holatga qarab yozish va o‘chirish amallarini qo‘llab-quvvatlashni belgilaydi.
- `write_reorg_batch`: bitta TiKV tranzaksiyasida chegaralangan miqdordagi tarixiy elementlarni yozadi; birinchi bosqichli tasdiqlash `one_pc_commit_ts` ni qaytarsa, jarayon bevosita tugatiladi va qo‘shimcha `Commit` yuborilmaydi. Ikki bosqichli tasdiqlashda `min_commit_ts` va `tso` dan kattasi olinadi; tasdiqlash muvaffaqiyatsiz bo‘lsa, qulf imkon qadar qayta olinadi. `NULLS DISTINCT` tufayli past darajaga tushirilgan elementlarga endi `Assertion::NotExist` qo‘shilmaydi, shu sababli takroriy to‘ldirish yagonalik nizosini noto‘g‘ri aniqlamaydi.
