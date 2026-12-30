# vacuum_filter

Dinamik Vacuum Filter; yüksek yük altında yazma, sorgulama ve silme işlemlerini destekler. `no_std` ve taşınabilir vektörleştirme senaryoları için tasarlanmıştır.

Wang & Zhou (VLDB) tarafından sunulan Alternate Range adresleme ve simetrik involüsyon haritalamasına dayanır; yerelliği korurken yüksek yuva kullanım oranını destekler. Tahliye zinciri sınırı aşıldığında tüm yer değiştirmeler ters sırada geri alınır ve `Error::Full` döndürülür; böylece yazılmış anahtarlar kaybolmaz.

Farklı parmak izi genişliklerine sahip `Vf8` ve `Vf16` seçenekleri sunar; her ikisi de sıfır `unsafe` içeren yerleşik vektör hücre eşleştirme çekirdeklerine sahiptir. `no_std` ortamlarında hedef platformun temel arka ucu otomatik olarak kullanılır.

${ ./bench.md }

## Kullanım

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Bir anahtarı siler; yazılmış diğer anahtarlar erişilebilir kalır.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Toplu sorgulama, önceden hesaplanmış özet değerlerini yeniden kullanır ve iç içe geçmiş vektör eşleştirmesi uygular.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16, yanlış pozitif oranını düşürür; arayüz Vf8 ile simetriyi korur.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Arayüz

`Vf8` ve `Vf16`, simetrik bir metot kümesi sunar:

- `with_capacity(item_n)`: Hedef kapasiteye göre hücre dizisini tahsis eder; boş ve çok küçük kapasite sınırlarını otomatik olarak yönetir.
- `insert_hash(hash)` / `insert_key(key)`: Önceden hesaplanmış bir özet değerini veya orijinal anahtarı yazar; tahliye sınırı aşıldığında tüm işlemler geri alınır ve `Error::Full` döndürülür.
- `contains_hash(hash)` / `contains_key(key)`: Ana ve yedek hücrelerdeki parmak izi yuvalarını paralel olarak eşleştirir.
- `contains_batch(hash_li, out)`: Girdi ve çıktı dilimlerinin ortak ön ekine göre toplu sorgulama yapar.
- `delete_hash(hash)` / `delete_key(key)`: Eşleşen bir parmak izi kopyasını kaldırır ve silme işleminin başarılı olup olmadığını döndürür.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Me
- `clear()`：Tüm yuvaları temizler ve ayrılmış belleği korur.

## Hata türleri

- `Error::Full`：Kovma sınırına ulaşıldığı için eklemeye devam edilemez, tüm geri alma işlemleri tamamlanmıştır.
- `Error::CapacityOverflow`：Kapasite hesabı adreslenebilir bellek aralığını aşıyor.

## Özellikler ve bağımlılıklar

Varsayılan olarak çalışma zamanı vektör komutu dağıtımını açmak için `std` özelliği etkinleştirilir; varsayılan özellikler kapatıldıktan sonra yalnızca `alloc`'a bağımlıdır.

- [ihash](https://crates.io/crates/ihash)：Orijinal anahtar karma hesaplama.
- [fearless_simd](https://crates.io/crates/fearless_simd)：Güvenli ve taşınabilir vektör eşleştirme.
