# myers_dist

`no_std` ni qoʻllab-quvvatlaydigan Myers bit parallel tahrir masofasi va Ukkonen tasmali ogʻirlikli Levenshtein masofasi kutubxonasi; [fearless_simd](https://crates.io/crates/fearless_simd) asosidagi umumiy prefiks va sufikslarni ajratib tashlash moduli ichidan biriktirilgan.

Birlik narxli holatlar Myers bit parallel yoʻlidan, manfiy boʻlmagan moslashtirilgan ogʻirliklar va chegaraviy kesish holatlari esa Ukkonen asimmetrik tasmali dinamik dasturlashdan oʻtadi; semantika PostgreSQL da `levenshtein` va `levenshtein_less_equal` bilan mos keladi.

## Unumdorlik bahosi

Baholash muhiti Apple M2 Max; `bench` konfiguratsiya fayli (toʻliq bogʻlash yoqilganda optimallashtirilgan) bilan amaliy oʻlchandi, barcha yoʻllar uchun tekshiruv imzolari bir xil.

- ASCII uzunligi 16: Myers 63.12 ns, skalyar dinamik dasturlash 250.68 ns (3.97 barobar tezlashtirildi)
- ASCII uzunligi 64: Myers 277.41 ns, skalyar dinamik dasturlash 3581.13 ns (12.91 barobar tezlashtirildi)
- ASCII uzunligi 128: Myers 857.79 ns, skalyar dinamik dasturlash 18604.90 ns (21.69 barobar tezlashtirildi)
- ASCII uzunligi 255: Myers 2176.60 ns, skalyar dinamik dasturlash 69448.55 ns (31.91 barobar tezlashtirildi)
- Unicode uzunligi 16: belgi kesimi 80.02 ns, satr 122.71 ns, skalyar dinamik dasturlash 337.07 ns (4.21 barobar tezlashtirildi)
- Unicode uzunligi 64: belgi kesimi 369.12 ns, satr 650.58 ns, skalyar dinamik dasturlash 4393.22 ns (11.90 barobar tezlashtirildi)
- Unicode uzunligi 128: belgi kesimi 1620.96 ns, satr 1163.87 ns, skalyar dinamik dasturlash 18795.30 ns (11.60 barobar tezlashtirildi)
- Unicode uzunligi 255: belgi kesimi 3309.11 ns, satr 4949.59 ns, skalyar dinamik dasturlash 72872.69 ns (22.02 barobar tezlashtirildi)
- Umumiy prefiks 256 bayt (240-oʻrinda mos kelmaslik): vektor yoʻli 6.69 ns, skalyar yoʻl 95.93 ns (14.33 barobar tezlashtirildi)

## Imkoniyatlar

- Umumiy prefiks va sufiks avval SIMD orqali ajratiladi, UTF-8 satrlari belgi chegaralari boʻyicha toraytiriladi, asosiy hisoblash uzunligi qisqaradi
- Birlik narxda Myers bit parallel algoritmdan foydalaniladi: qisqa kiritmalar uchun yagona soʻz yoʻli, oʻrta kiritmalar uchun stakdagi koʻp soʻzli bloklar, oʻta uzun kiritmalarda `alloc` yoqilganda toʻplam ajratishiga qaytadi
- Istalgan manfiy boʻlmagan kiritish, oʻchirish va almashtirish ogʻirliklari hamda chegaraviy kesishni qoʻllab-quvvatlaydi; haqiqiy diagonal siljish boʻyicha tasma kengligini cheklaydi, nol narxli va asimmetrik ogʻirliklarni toʻgʻri qayta ishlaydi
- Toza xavfsiz Rust amaliyoti, `unsafe` dan xoli; `alloc` oʻchirilganda ham stak sigʻimi doirasida ajratmasdan ishlay oladi

## Foydalanish namunasi

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Birlik narxli bayt tahrir masofasi (Myers bit parallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD orqali umumiy prefiks va sufiks uzunligi.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 satr uchun Unicode tahrir masofasi.
  let d_uni = try_edit_str("Xitoycha test prefiksi_jia_yi_bing_sufiksi", "Xitoycha test prefiksi_jia_ding_bing_wu_sufiksi").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL semantikasiga moslashtirilgan ogʻirlikli Levenshtein masofasi.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Manfiy ogʻirliklarni rad etadi.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Interfeys boʻyicha izoh

- `Cost`: manfiy boʻlmagan operatsiya ogʻirliklari strukturası; `ins`, `del`, `sub` maydonlari hamda `UNIT`, `new`, `try_new`, `is_unit` ni oʻz ichiga oladi
- `Error`: xato enumı; `NegativeCost`, `InputTooLong`, `Overflow` variantlarni qamrab oladi, `Display` va `core::error::Error` interfeyslarini amalda ishga tushiradi
- `edit_bytes`: birlik narxli bayt kesimi tahrir masofasi (`alloc` imkoniyati yoqilishi shart)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: xato qaytarishi mumkin boʻlgan birlik narxli tahrir masofalari; ajratmas `no_std` chaqiruvlarni qoʻllab-quvvatlaydi
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: istalgan manfiy boʻlmagan ogʻirliklar ostida aniq ogʻirlikli tahrir masofasi
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: chegaraviy kesish bilan ogʻirlikli tahrir masofasi; `min(distance, max_d + 1)` ni qaytaradi
- `common_prefix_len`, `common_suffix_len`: vektor buyruqlari asosida eng uzun umumiy bayt prefiksi va sufiksi uzunligini hisoblaydi
