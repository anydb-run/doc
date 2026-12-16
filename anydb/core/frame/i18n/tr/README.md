# anydb_frame

Uyarlanabilir sıkıştırma çerçeveleri; kayıtlar, sayfalar ve spill dosyaları için CRC32 bütünlük denetimleriyle birlikte LZ4 kodlaması sağlar.

Kısa ve sıkıştırılamayan yükler olduğu gibi saklanır; yalnızca sıkıştırma gerçekten bir avantaj sağladığında bir çerçeve eklenir. Çerçeve başlığı orijinal uzunluğu ve IEEE CRC-32 değerini kaydeder. Ayrıştırma sırasında sihirli sayı, sürüm, uzunluk ve sağlama toplamı doğrulanarak kısaltma ve bozulma tespit edilir. Sıkıştırılmamış çıktı için varsayılan maksimum değer 64 MiB'dir.

## Kullanım

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Yüksek frekanslı çağrılar için aynı arabelleği yeniden kullanın:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Arayüz

- `Frame::pack_adaptive`: Kısa ve sıkıştırılamayan yükler olduğu gibi döndürülür; çerçeve sihirli sayısıyla başlayan ham yükler her zaman çerçevelenir, böylece iki biçim birbirinden ayırt edilebilir.
- `Frame::pack_adaptive_into`: Çağıranın arabelleğine yazar ve sıkıştırma arabelleğini ayrı bir `scratch` aracılığıyla yeniden kullanır; aynı boyutta tekrar tekrar sıkıştırma yapıldığında arabelleği artık sıfırlamaz.
- `Frame::unpack`: Çerçevelenmemiş girdi doğrudan ödünç alınır; çerçevelenmiş girdi ise sıkıştırması açılarak sahip olunan baytlar olarak döndürülür.
