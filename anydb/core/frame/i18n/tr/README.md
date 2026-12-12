# anydb_frame

Uyarlanabilir sıkıştırma çerçeveleri, kayıtlar, sayfalar ve overflow dosyaları için CRC32 bütünlük doğrulaması içeren LZ4 kodlaması sunar.

Kısa yükler ve sıkıştırılamayan yükler olduğu gibi korunur; yalnızca sıkıştırma gerçekten bir avantaj sağladığında çerçeve eklenir. Çerçeve başlığı, orijinal uzunluğu ve IEEE CRC-32 değerini kaydeder. Açma sırasında imza, sürüm, uzunluk ve sağlama toplamı tutarlı bir şekilde doğrulanarak kesinti ve bozulmalar tespit edilebilir. Sıkıştırma açma sonucu varsayılan olarak 64 MiB ile sınırlandırılır.

## Kullanım

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Paketleme");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Açma") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Sıkıştırılabilir yükler çerçeve ekler"),
}
```

Sık yapılan çağrılar aynı tamponu yeniden kullanabilir:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Paketleme");
```

## Arayüzler

- `Frame::pack_adaptive`: Kısa yükleri ve sıkıştırılamayan yükleri olduğu gibi döndürür; çerçeve imzasıyla başlayan orijinal yükler her zaman çerçeve eklenir, böylece iki biçim birbirinden ayırt edilebilir.
- `Frame::pack_adaptive_into`: Çağıranın tamponuna yazar ve sıkıştırma tamponunu yeniden kullanmak için ayrı bir `scratch` kullanır; aynı boyuttaki veriler tekrar sıkıştırıldığında tampon artık sıfırlanmaz.
- `Frame::unpack`: Çerçeve eklenmemiş girdiler doğrudan ödünc alınır; çerçeve eklenmiş girdiler ise açıldıktan sonra kendi bayt dizisiyle döndürülür.
