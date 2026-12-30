# myers_dist

`no_std` desteğine sahip Myers bit paralelliği düzenleme mesafesi ve Ukkonen bantlı ağırlıklı Levenshtein mesafe kütüphanesi, [fearless_simd](https://crates.io/crates/fearless_simd) tabanlı ortak önek ve sonek soyumunu içerir.

Birim maliyet senaryoları Myers bit paralelliği yolunu izler; negatif olmayan özelleştirilmiş ağırlıklar ve eşik kesme senaryoları Ukkonen asimetrik bantlı dinamik programlamayı kullanır; semantik PostgreSQL `levenshtein` ve `levenshtein_less_equal` ile uyumludur.

## Performans Değerlendirmesi

Değerlendirme ortamı Apple M2 Max; `bench` yapılandırma dosyası (tam bağlantıda optimizasyon) kullanılarak ölçüm yapılmış, tüm yollar doğrulama parmak iziyle tutarlı.

- ASCII uzunluk 16: Myers 63.12 ns, skaler dinamik programlama 250.68 ns (3.97 kat hızlanma)
- ASCII uzunluk 64: Myers 277.41 ns, skaler dinamik programlama 3581.13 ns (12.91 kat hızlanma)
- ASCII uzunluk 128: Myers 857.79 ns, skaler dinamik programlama 18604.90 ns (21.69 kat hızlanma)
- ASCII uzunluk 255: Myers 2176.60 ns, skaler dinamik programlama 69448.55 ns (31.91 kat hızlanma)
- Unicode uzunluk 16: karakter dilimi 80.02 ns, dize 122.71 ns, skaler dinamik programlama 337.07 ns (4.21 kat hızlanma)
- Unicode uzunluk 64: karakter dilimi 369.12 ns, dize 650.58 ns, skaler dinamik programlama 4393.22 ns (11.90 kat hızlanma)
- Unicode uzunluk 128: karakter dilimi 1620.96 ns, dize 1163.87 ns, skaler dinamik programlama 18795.30 ns (11.60 kat hızlanma)
- Unicode uzunluk 255: karakter dilimi 3309.11 ns, dize 4949.59 ns, skaler dinamik programlama 72872.69 ns (22.02 kat hızlanma)
- Ortak önek 256 bayt (pozisyon 240'te eşleşme dışı): vektör yolu 6.69 ns, skaler yol 95.93 ns (14.33 kat hızlanma)

## Özellikler

- Ortak önek ve ortak sonek önce SIMD ile soyma, UTF-8 dizgeleri karakter sınırlarında daraltılır, çekirdek hesaplama uzunluğu azaltılır
- Birim maliyette Myers bit paralelliği algoritması kullanılır: kısa girdiler tek kelimeli yolu izler, orta girdiler yığında çok kelimeli blok kullanır, aşırı uzun girdiler `alloc` etkinse yığın tahsisine düşer
- Keyfi negatif olmayan ekleme/silme/ikame ağırlıkları ve eşik kesme desteklenir, gerçek diyagonal ofsete göre bant genişliği sınırlandırılır, sıfır maliyet ve asimetrik ağırlıklar doğru işlenir
- Saf güvenli Rust uygulaması, sıfır `unsafe`, `alloc` devre dışı bırakıldığında bile yığın kapasitesi içinde tahsisatsız çalışır

## Kullanım Demosu

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Birim maliyet bayt düzenleme mesafesi (Myers bit paralelliği).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD ortak önek ve ortak sonek uzunluğu.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 dize Unicode düzenleme mesafesi.
  let d_uni = try_edit_str("Çince_test_önek_甲乙丙_sonek", "Çince_test_önek_甲丁丙戊_sonek").expect("geçerli");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL semantiğine uyumlu ağırlıklı Levenshtein mesafesi.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Negatif ağırlıklara ret.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## API Açıklaması

- `Cost`: Negatif olmayan operasyon ağırlığı yapı struct'ı, `ins`, `del`, `sub` alanları ile `UNIT`, `new`, `try_new`, `is_unit` içerir
- `Error`: Hata enum'ı, `NegativeCost`, `InputTooLong`, `Overflow`'ı kapsar, `Display` ve `core::error::Error` uygular
- `edit_bytes`: Birim maliyet bayt dilimi düzenleme mesafesi (`alloc` özelliğinin etkin olması gerekir)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: Hata dönebilecek birim maliyet düzenleme mesafesi, tahsisatsız `no_std` çağrısını destekler
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: Keyfi negatif olmayan ağırlıklarda kesin ağırlıklı düzenleme mesafesi
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: Eşik kesmeli ağırlıklı düzenleme mesafesi, `min(distance, max_d + 1)` döndürür
- `common_prefix_len`, `common_suffix_len`: Vektör komutlarına dayalı en uzun ortak bayt önek ve sonek uzunluğunu hesaplar
