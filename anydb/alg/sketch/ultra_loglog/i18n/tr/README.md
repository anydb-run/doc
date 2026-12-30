# ultra_loglog

`no_std` ve `alloc` destekli UltraLogLog cardinalite tahmin kütüphanesi; Otmar Ertl'in VLDB 2024'te sunduğu 8 bitlik kaydedici kodlamasını ve kapalı formül FGRA tahmincisini uygular.

[fearless_simd](https://crates.io/crates/fearless_simd) ile kaydedici birleştirmesini vektörel hızlandırma, [libm](https://crates.io/crates/libm) ile standart kütüphanesiz matematiksel hesaplamalar, [ihash](https://crates.io/crates/ihash) ile varsayılan bayt karma sağlar.

## Performans Değerlendirmesi

Apple Silicon'da release build altında çalışan benchmark testlerinin ölçülen sonuçları aşağıdadır.

Birleştirme çıktı hızı (vektörel ve skaler referans implementasyon karşılaştırması):

- `p=10` (1024 bayt kaydedici): Vektörel `91.5 ns` (`11.19 GB/s`), skaler `941.9 ns`, hızlanma `10.30x`
- `p=12` (4096 bayt kaydedici): Vektörel `370.9 ns` (`11.04 GB/s`), skaler `4150.9 ns`, hızlanma `11.19x`
- `p=14` (16384 bayt kaydedici): Vektörel `1488.4 ns` (`11.01 GB/s`), skaler `26190.1 ns`, hızlanma `17.60x`

Tekli ve 4-yollu açılmış toplu ekleme çıktı hızı (1.000.000 rastgele 64 bit karma):

- `p=10`: Tekli `1.75 ns/op` (`570.5 M/s`), toplu `1.59 ns/op` (`630.5 M/s`)
- `p=12`: Tekli `2.32 ns/op` (`431.2 M/s`), toplu `2.16 ns/op` (`463.4 M/s`)
- `p=14`: Tekli `3.79 ns/op` (`263.6 M/s`), toplu `3.44 ns/op` (`290.7 M/s`)

Doğruluk değerlendirmesi (cardinalite `100000`, 256 bağımsız dene grubu):

- `p=10` (1024 bayt bellek): Ortalama sapma `-0.034%`, ölçülen göreli standart hata `2.304%`, teorik değer `2.444%`, aynı bellekte HyperLogLog teorik değeri `3.250%`
- `p=12` (4096 bayt bellek): Ortalama sapma `-0.162%`, ölçülen göreli standart hata `1.200%`, teorik değer `1.222%`, aynı bellekte HyperLogLog teorik değeri `1.625%`

## Özellikler

- Doğruluk parametresi aralığı `4..=20` ile sınırlıdır; aralık dışı değer veya doğruluk uyumsuzluğu durumunda açıkça hata döndürülür.
- Tek baytlık kaydedici `(k << 2) | h` biçiminde kodlanır; `0` boş yuvayı, üst 6 bit birincil sıralamayı, alt 2 bit ikincil geçmiş bitlerini temsil eder.
- Ekleme ve birleştirme aynı kaydedici geçiş kurallarını paylaşır; değişme, birleşme ve idempotentlik özelliklerini sağlar.
- Birleştirme çekirdeği dallanmasız vektörel komutlarla implemente edilir ve skaler referans implementasyonla bayt bayt eşdeğerdir.
- Magic number, sürüm, yedek alan ve kaydedici geçerlilik doğrulaması içeren serileştirme biçimi; sıfır kopyalı ödünç görünü üzerinden doğrudan tahmini destekler.
- Tamamen güvenli Rust implementasyonu, sıfır `unsafe`

## Kullanım Demosu

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // İki bağımsız sketch'e kesişen anahtar kümelerini yazar.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Vektörel kaydedici birleştirmesi kullanır.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serileştirir ve sıfır kopyalı ödünç görünü üzerinden doğrular ve okur.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Arayüz Açıklaması

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: Doğruluk sınırları ve serileştirme başlık uzunluğu sabitleri
- `UltraLogLog`: Değişken cardinalite tahmin sketch'i; `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref` yöntemlerini sunar.
- `UltraLogLogRef`: Serileştirilmiş baytlara dayalı sıfır kopyalı salt-okunur görünü; `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty` yöntemlerini sunar.
- `merge_bytes`: Vektörel komutlara dayalı yerinde kaydedici bayt birleştirme fonksiyonu
- `merge_bytes_scalar`, `merge_reg_scalar`: Skaler referans birleştirme fonksiyonları; eşdeğerlik doğrulaması ve karşılaştırmalı değerlendirme için kullanılır.
- `Error`: Parametre doğrulama, birleştirme ve tersine serileştirme başarısızlığında döndürülen hata enum'ü; `Display` ve `core::error::Error` uygular.
