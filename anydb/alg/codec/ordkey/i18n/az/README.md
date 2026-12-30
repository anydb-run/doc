# ordkey

Saxlama mühərrikləri, indeks qatı və obyekt metaməlumatları üçün ardıcıllığı qoruyan bijektiv demet açarlarının kodlaşdırma kitabxanasıdır; `no_std` və təmiz təhlükəsiz Rustu dəstəkləyir, [fearless_simd](https://crates.io/crates/fearless_simd) vasitəsilə sıfır bayt skanını və bit üzrə inversiyanı sürətləndirir.

İn’yektiivliyi, prefiks asariliyi və ciddi ardıcıllıq qoruyan izomorfizmi təmin edir; istənilən demetin birləşdirilməsi yeganə və tərs çevrilə bilən şəkildə dekodlanır, heç bir emirik ayırıcı və ya kəsilmiş qiymət fərziyyəsi ehtiva etmir.

## Xüsusiyyətlər

- Sabit genişlikli ədədlərin tam ardıcıllıq xəritələnməsi: işarəsiz tam ədədləri, işarə biti çevrilmiş işarəli tam ədədləri, IEEE-754 tam ardıcıllıqlı üzən nöqtəli ədədləri və bulean qiymətləri əhatə edir; həmçinin bit üzrə inversiya edilmiş ciddi azalan variantı dəstəkləyir
- Dəyişən uzunluqlu bayt, sıfır qaçış kodlaşdırması: artan ardıcıllıqda `0x00` baytı `0x00 0xFF` kimi qaçışa çevrilir və `0x00 0x00` ilə başa çatdırılır; adi, sıfır baytsız giriş yalnız 2 bayt əlavə xərc yaradır, azalan ardıcıllıqda isə bunun dəqiq bit üzrə tam əmsalı istifadə olunur
- Dəqiq prefiksin yuxarı həddi: `prefix_end` və `bytes_prefix_bounds` minimal qarşılıqlı istisna olunan yuxarı həddi hesablayır; tam `0xFF` girişləri aşkar şəkildə `None` qaytarır və səssiz dolanmanın qarşısını alır
- Sərt standart dekodlama: `KeyCursor` və bayt dekodlayıcısı kəsilmiş girişləri, qeyri-qanuni qaçışları, qeyri-qanuni bulean qiymətləri və axırda qalan çirkli baytları rədd edir
- Sıfır `unsafe` tətbiqi; `no_std` əlavə `alloc` mühitində işləyə bilər

## İstifadə nümunəsi

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Mürəkkəb obyekt versiyası demetini kodlaşdırın: (domen etiketi, vedrə nömrəsi, obyekt açarı, azalan zaman damğası).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Dəqiq yarımaçıq prefiks intervalını hesablayın; ayırıcıların birləşdirilərək atlanaraq skan edilməsini dəstəkləyin.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Arayüz izahı

- `KeyEncoder`: Zəncirvari demet kodlayıcısı; əsas tiplərin artan və azalan variantlarını, bitişən bayt zəncirlərinin və bitişməyən prefikslərin yazılmasını dəstəkləyir
- `KeySink`: Kodlayıcının çıxış abstraksiyası; standart tətbiq `Vec<u8>`-dir
- `KeyCursor`: Sıfır köçürməli ardıcıl dekodlayıcı; `finish` axırda qalan baytların olmamasını ciddi şəkildə yoxlayır
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Müstəqil bayt sahələrinin kodlaşdırma və dekodlama funksiyaları
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Də
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: sabit uzunluqlu yığın massivləri üçün sıfır ayırma ilə kodlama/dekodlama funksiyaları
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: vektorlaşdırılmış bayt skanı və bit üzrə tərsinə çevirmə köməkçi funksiyaları
- `Error`: kodlama və dekodlama xətası enumu, `Display` və `core::error::Error` interfeyslərini həyata keçirir
