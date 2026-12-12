# anydb_frame

Adaptiv sıxışdırma çərçivələri qeydlər, səhifələr və overflow faylları üçün CRC32 bütövlük yoxlaması ilə birlikdə LZ4 kodlaşdırmasını təmin edir.

Qısa və sıxışdırıla bilməyən yük olduğu kimi saxlanılır; yalnız sıxışdırma həqiqətən fayda verdiyi hallarda çərçivə əlavə olunur. Çərçivə başlığı ilkin uzunluğu və IEEE CRC-32-ni qeyd edir; açarkən sihirli ədəd, versiya, uzunluq və yoxlama cəmi vahid şəkildə yoxlanılır, beləliklə kəsilmə və zədələnmə aşkar edilə bilər. Açılmış nəticənin standart yuxarı həddi 64 MiB-dir.

## İstifadə

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Paketləmə");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Açma") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Sıxışdırıla bilən yükə çərçivə əlavə olunacaq"),
}
```

Yüksək tezlikli çağırışlarda eyni buferdən yenidən istifadə edilə bilər:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Paketləmə");
```

## Arayüz

- `Frame::pack_adaptive`: qısa və sıxışdırıla bilməyən yük olduğu kimi qaytarılır; çərçivə sihirli ədədi ilə başlayan ilkin yük həmişə çərçivə ilə sarımlanır, beləliklə iki forma bir-birindən fərqləndirilə bilər.
- `Frame::pack_adaptive_into`: çağıranın buferinə yazılır və sıxışdırma buferini yenidən istifadə etmək üçün ayrıca `scratch` işlədilir; eyni ölçünü təkrar sıxışdırdıqda bufer artıq sıfırlanmır.
- `Frame::unpack`: çərçivəsi olmayan giriş birbaşa borc alınır, çərçivəli giriş isə açıldıqdan sonra öz baytlarını qaytarır.
