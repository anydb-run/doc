# crc32c_simd

Donanım hızlandırmalı Castagnoli CRC kütüphanesi; akışkan, sıfır atamalı artımsal hesaplama ile stdsuz ortamda güvenli tablo tabanlı geri düşmeyi destekler.

## Temel Özellikler

- Donanım emri hızlı yolu: aarch64'te üç yollu paralel CRC emirleri ve derleme zamanı kaydırma tablosu katlaması, x86_64'te üç yollu SSE4.2 emirleri ve çalışma zamanı özellik algılamasıyla otomatik yönlendirme.
- Derleme zamanı güvenli geri düşme: Donanım hızlandırması desteklenmeyen veya std özelliği devre dışı bırakılmış hedeflerde, derleme zamanında üretilen sekiz yollu dilim tablo arama uygulamasına otomatik olarak geri düşülür.
- Sıfır atamalı akışkan arayüz: Tek seferlik crc32c, artımsal crc32c_append ve yeniden kullanılabilir durum makinesi Crc32cHasher.

## Kullanım Örneği

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Tek seferde standart test vektörü hesaplama
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Parçalı hesaplama ile akışkan özetleyici sonucu aynı
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
