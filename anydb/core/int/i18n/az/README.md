# anydb_int

anydb mühərriki üçün ortaq sabit enli tam ədəd nüvəsi.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` və `u128` növlərini əhatə edir. Bütün əməliyyatlar yoxlanılır: daşma, sıfıra bölünmə və qeyri-qanuni sürüşdürmə hallarında müvafiq olaraq aydın xəta qaytarılır.

Qablaşdırma növlərinin adları bit eninə görə verilir: `Int16` 16 bitlik işarəli ədəddir. SQL dialektlərindəki `int2`, `int4` və `int8` bayt sayına görə adlandırıldığından bu modulun bit eninə əsaslanan adlandırmasından fərqlənir; qatlar arası uyğunlaşdırma zamanı bu fərqi nəzərə alın.

Xarici çalışma zamanı asılılıqları yoxdur və `#![no_std]` istifadə olunur. Onluq formatlaşdırma yığın buferindən istifadə edir, çıxış ünvanını isə çağırıcı tərəf müəyyən edir.

## İstifadə

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Daşma halında None qaytarılır; try_* funksiyaları konkret səbəbi saxlayır.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // İkilik kodlaşdırma və açma sabit enli böyük-uc yerləşdirmə ilə aparılır.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Onluq mətn Display vasitəsilə çıxışa verilir, alt qatda yığın buferindən yenidən istifadə olunur.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Arayüz

- `ExtInt`: on en üçün ortaq yoxlamalı əməliyyatlar, bit əməliyyatları, sürüşdürmə, mətn və ikilik kodlaşdırma/açma funksiyaları.
- `checked_*`: daşma və ya sıfıra bölünmə halında `None` qaytarır, standart kitabxana ilə eyni davranır.
- `try_*`: toplama, çıxma, vurma, bölmə və qalıq əməliyyatları `ExtIntError` qaytarır; `OutOfRange` və `DivisionByZero` hallarını fərqləndirir.
- `parse_text`: onluq ədədin parslanması; isteğe bağlı artı və ya minus işarəsini dəstəkləyir; işarəsiz növlər minus işarəsini qəbul etmir, başdakı və sondakı ASCII boşluqlar isə nəzərə alınmır.
- `ExtIntError`: `InvalidInput` (qeyri-qanuni mətn), `OutOfRange` (həddən kənar), `DivisionByZero`, `InvalidShift` və `BufferTooSmall` (çıxış buferi kifayət etmir).
- `encode_be` / `decode_be`: sabit enli böyük-uc bayt kodlaşdırma və açma; uzunluqlar uyğun gəlmədikdə xəta qaytarılır.
- `encode_memcmp` / `decode_memcmp`: ardıcıllığı qoruyan böyük-uc kodlaşdırma; indeks açarları və digər hallarda təkrar istifadə üçün nəzərdə tutulub.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: müxtəlif enli növlər arasında çevirmə; həddən kənar keçid zamanı `OutOfRange` qaytarılır.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkret növlər.
