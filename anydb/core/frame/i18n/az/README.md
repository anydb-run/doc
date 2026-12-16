# anydb_frame

Adaptiv sıxılma çərçivələri; qeydlər, səhifələr və spill faylları üçün CRC32 bütövlük yoxlamaları ilə LZ4 kodlaşdırması təmin edir.

Qısa və sıxışdırıla bilməyən yükler olduğu kimi saxlanılır; yalnız sıxılma real fayda verdiyi halda çərçivə əlavə olunur. Çərçivə başlığı orijinal uzunluğu və IEEE CRC-32-ni qeyd edir. Açılanda sehrli nömrə, versiya, uzunluq və yoxlama cəmi yoxlanılır, beləliklə kəsilmə və korlanma aşkarlanır. Açılmış çıxış üçün standart maksimum 64 MiB-dir.

## İstifadə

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

Yüksək tezlikli çağırışlar üçün eyni buferdən yenidən istifadə edin:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Arayüz

- `Frame::pack_adaptive`: Qısa və sıxışdırıla bilməyən yükler olduğu kimi qaytarılır; çərçivə sehrli nömrəsi ilə başlayan xam yükler həmişə çərçivələnir, beləliklə iki formanın fərqləndirilməsi təmin olunur.
- `Frame::pack_adaptive_into`: Çağıranın buferinə yazır və ayrıca `scratch` vasitəsilə sıxılma buferindən yenidən istifadə edir; eyni ölçüdəki məlumatlar təkrar-təkrar sıxıldıqda buferi yenidən sıfırlamır.
- `Frame::unpack`: Çərçivələnməmiş giriş birbaşa borc alınır; çərçivələnmiş giriş açılır və mülkiyyətə keçən baytlar kimi qaytarılır.
