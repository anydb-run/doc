# burr_map

Statik salt-okunur anahtar-değer eşlemeleri için Bumped Ribbon Retrieval (BuRR) uygulaması; 1 ila 64 bit arası herhangi bir bit genişliğinde değer depolama, bilgi teorisi alt sınırına yakın alan kullanımı, hizalama gerektirmeyen sıfır kopyalamalı görünümler ve `fearless_simd` tabanlı şeritli GF(2) vektörel nokta çarpımı sorgulaması destekler.

${ ./bench.md }

## Özellikler

- Tamamen `no_std` + `alloc` ile uygulanmıştır, `unsafe` kod içermez
- Çok katmanlı şeritli doğrusal sistemler ve sepetleme taşma eşiği (bump threshold) kullanır; son öğeler sıralı, kesin geriye dönük alana yerleştirilerek benzersiz anahtar kümesinin başarıyla oluşturulmasını sağlar
- Yazılan değerler otomatik olarak bit genişliği maskesiyle kırpılır; sorgulanan anahtar eşlemede bulunmadığında aynı bit genişliğinde rastgele bir değer döndürülür
- Sıkı bir şekilde sürüm numaralı serileştirme formatı; kod çözme sırasında imza, sürüm, bit genişliği, düzen, dolgu bitleri ve son fazlalık tam olarak doğrulanır. Herhangi bir hizalamadaki bayt dilimlerinden sıfır kopyalamalı ödünç almayı destekler
- Yaygın bayt hizalamalı bit genişlikleri (8, 16, 32, 64 bit) için dallanmasız SIMD nokta çarpımı ve dört yollu iç içe toplu sorgu sağlar; `no_std` ortamlarında derleme zamanı temel vektör seviyesine geri döner

## Kullanım Örneği

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 8 bit değer genişliğiyle statik salt-okunur bir eşleme oluşturun
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Serileştirildikten sonra sorgulama için doğrudan sıfır kopyalamalı görünümden yararlanın
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Arayüz Açıklamaları

### BurrMap

- `from_pairs`: Önceden karma değerleri alınmış `(hash, val)` çiftlerinden eşleme oluşturur; tekrar eden karmaları ve sınırların dışındaki bit genişliklerini reddeder
- `from_key_vals`: Bayt anahtarları `ihash::hash64` ile karma değerlendikten sonra eşleme oluşturur
- `get_hash` / `get_key`: Tek anahtar sorgulama
- `get_batch`: Toplu karma sorgulama; girdi ve çıktı dilimlerinin ortak önekini yazar
- `len` / `is_empty` / `bits`: Anahtar sayısını, boş olup olmadığını ve değer bit genişliğini döndürür
- `bytes` / `overhead_ratio`: Tam serileştirilmiş bayt sayısını ve ideal alt sınıra göre ek alan oranını döndürür
- `to_bytes` / `from_bytes`: Kodlama ve kod çözme sırasında sıkı doğrulama yapan ikili formatlar
- `as_ref`: Sıfır kopyalamalı `BurrMapRef` görünümünü ödünç alır

### BurrMapRef

- `from_bytes`: Yığınsız doğrulama yaparak bayt dilimini ödünç alır, hizalama gerektirmez
- `get_hash` / `get_key` / `get_batch`: `BurrMap` ile tutarlı sorgu arayüzleri
- `len` / `is_empty` / `bits`: Anahtar sayısını, boş olup olmadığını ve değer bit genişliğini döndürür

### Error

- `DuplicateKey`: Girdide tekrar eden anahtar karması bulundu
- `InvalidBits`: Değer bit genişliği `1..=64` aralığında değil
- `InvalidFormat`: İmza, sürüm, ayrılmış bayraklar, dolgu bitleri veya son baytlar geçersiz
- `Truncated`: Girdi arabelleği erken sona erdi
- `InvalidLayout`: Başlık, katman parametreleri veya geriye dönük alan kısıtlamaları bozulmuş

## İlgili Bağımlılıklar

- [ihash](https://crates.io/crates/ihash): Deterministik, yüksek hızlı, 64 bit, şifrelenmemiş karma
- [fearless_simd](https://crates.io/crates/fearless_simd): `unsafe` gerektirmeyen, platformlar arası SIMD soyutlaması
