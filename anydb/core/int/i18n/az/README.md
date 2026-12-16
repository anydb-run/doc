# anydb_int

anydb mühərriki tərəfindən ortaq istifadə olunan sabit genişlikli tam ədəd nüvəsi.

Tip: `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` və `u128`. Bütün əməliyyatlar yoxlanılır: daşma, sıfıra bölünmə və qeyri-düzgün sürüşdürmələr hər biri fərqli xəta qaytarır.

Qablaşdırma tipi adları bit genişliyinə uyğun gəlir; `Int16` 16 bitlik işarəli tam ədəddir. SQL dialektlərində `int2`, `int4` və `int8` bayt sayına görə adlandırılır ki, bu da bu modulun bit genişliyinə əsaslanan adlandırmasından fərqlənir — qatlar arasında uyğunlaşdırma edərkən bu fərqi nəzərdə saxlayın.

Xarici iş vaxtı asılılıqları yoxdur; `#![no_std]` ilə qurulub. Onluq formatlaşdırma yığın buferindən istifadə edir, çıxış ünvanını isə çağırıcı seçir.

## İstifadə

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Daşma zamanı None qaytarılır; try_* xüsusi səbəbi qoruyub saxlayır.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // İkilik kodlaşdırma/açma sabit genişlikli böyük-uc yerləşdirmədən istifadə edir.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Onluq mətn Display vasitəsilə çıxarılır və altında yığın buferindən istifadə olunur.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: on genişliyin hamısı üçün ortaq olan yoxlanmış arifmetik, bit səviyyəli əməliyyatlar, sürüşdürmələr və mətn/ikilik kodlaşdırma/açma.
- `checked_*`: standart kitabxana ilə uyğun olaraq, daşma və ya sıfıra bölünmə zamanı `None` qaytarır.
- `try_*`: toplama, çıxma, vurma, bölmə və qalıq əməliyyatları `ExtIntError` qaytarır; `OutOfRange` ilə `DivisionByZero` fərqləndirilir.
- `parse_text`: istəyə bağlı işarə ilə onluq açma; işarəsiz tiplər minus işarəsini rədd edir, başlanğıc və son ASCII boşluqları isə nəzərə alınmır.
- `ExtIntError`: `InvalidInput` (qeyri-düzgün mətn), `OutOfRange` (aralıqdan kənar), `DivisionByZero`, `InvalidShift` və `BufferTooSmall` (çıxış buferi çox kiçikdir).
- `encode_be` / `decode_be`: sabit genişlikli böyük-uc bayt kodlaşdırma/açma; uzunluq uyğunsuzluğu xəta qaytarır.
- `encode_memcmp` / `decode_memcmp`: ardıcıllığı qoruyan böyük-uc kodlaşdırma; indeks açarları və oxşar hallar üçün təkrar istifadə oluna bilər.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: genişliklər arası çevirmələr; aralıqdan kənar qiymət `OutOfRange` qaytarır.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkret tiplər.
