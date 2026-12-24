# anydb_int

anydb mühərriki tərəfindən paylaşılan sabit enli tam ədəd nüvəsi.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` və `u128` növlərini əhatə edir. Bütün əməliyyatlar yoxlanılır: daşma, sıfıra bölünmə və etibarsız sürüşdürmə hallarında ayrı-ayrı xəta qaytarılır.

Qabıq növlərinin adları bit eninə görə verilir; `Int16` 16 bitlik işarəli tam ədədi ifadə edir. SQL dialektlərində `int2`, `int4` və `int8` bayt sayına görə adlandırılır və bu modulun bit eninə əsaslanan adlandırma üsulundan fərqlənir — qatlar arası uyğunlaşdırma zamanı bu fərqi nəzərə almaq lazımdır.

Xarici işləmə zamanı asılılıqları yoxdur; `#![no_std]` ilə qurulur. Onluq formatlaşdırma yastıq buferindən istifadə edir və çıxış ünvanını çağırıcı müəyyən edir.

## İstifadə

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Daşma halında None qaytarır; try_* konkret xəta səbəbini saxlayır.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // İkilik kodlaşdırma və açma sabit enli böyük-sonlu formatdan istifadə edir.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Onluq mətn Display vasitəsilə çıxışa verilir, alt qatda yastıq buferindən yenidən istifadə olunur.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: on enin hamısı üçün ortaq yoxlamalı arifmetik əməliyyatlar, bit əməliyyatları, sürüşdürmələr, həmçinin mətn/ikilik kodlaşdırma və açma.
- `checked_*`: daşma və ya sıfıra bölünmə halında `None` qaytarır; standart kitabxananın davranışı ilə eynidir.
- `try_*`: toplama, çıxma, vurma, bölmə və qalıq əməliyyatları `ExtIntError` qaytarır və `OutOfRange` ilə `DivisionByZero` hallarını fərqləndirir.
- `parse_text`: onluq açma; ixtiyari işarəni dəstəkləyir; işarəsiz növlər mənfi işarəni rədd edir, başdakı və sondakı ASCII boşluqlar isə nəzərə alınmır.
- `ExtIntError`: `InvalidInput` (səhv formatlı mətn), `OutOfRange` (həddən kənar), `DivisionByZero` (sıfıra bölünmə), `InvalidShift` (etibarsız sürüşdürmə) və `BufferTooSmall` (hədəf buferin kiçik olması).
- `encode_be` / `decode_be`: sabit enli böyük-sonlu bayt kodlaşdırması və açması; uzunluqlar uyğun gəlmədikdə xəta qaytarır.
- `encode_memcmp` / `decode_memcmp`: ardıcıllığı qoruyan böyük-sonlu kodlaşdırma; indeks açarları və oxşar ssenarilərdə yenidən istifadə oluna bilər.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: enlər arası çevirmə; həddən kənar olduqda `OutOfRange` qaytarır.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkret tiplər.
