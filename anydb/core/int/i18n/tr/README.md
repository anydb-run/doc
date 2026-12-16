# anydb_int

anydb motoru tarafından paylaşılan sabit genişlikli tamsayı çekirdeği.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ve `u128` türlerini kapsar. Tüm işlemler kontrol edilir: taşma, sıfıra bölme ve geçersiz kaydırma işlemleri ayrı ayrı hata döndürür.

Kapsayıcı tür adları bit genişliğine göre belirlenir; `Int16` 16-bit işaretli bir tamsayıdır. SQL dillerinde `int2`, `int4` ve `int8` adları bayt sayısına göre verilir; bu, bu modülün bit genişliğine dayalı adlandırmasından farklıdır. Katmanlar arası eşleştirme yaparken bu ayrımı göz önünde bulundurun.

Dış çalışma zamanı bağımlılığı yoktur; `#![no_std]` ile derlenmiştir. Ondalık biçimlendirme bir yığın arabelleği kullanır ve çıktı hedefi çağırıcı tarafından seçilir.

## Kullanım

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Taşma durumunda None döndürülür; try_* işlemleri özel nedeni korur.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // İkili kodlama/çözme sabit genişlikli büyük-biten düzenini kullanır.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Ondalık metin, altta bir yığın arabelleği yeniden kullanılarak Display aracılığıyla yazdırılır.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: on genişliğin tamamı için ortak olan kontrollü aritmetik, bit düzeyinde işlemler, kaydırma ve metin/ikili kodlama/çözme işlevlerini sağlar.
- `checked_*`: standart kütüphaneye uyumlu olarak taşma veya sıfıra bölme durumunda `None` döndürür.
- `try_*`: toplama, çıkarma, çarpma, bölme ve kalan işlemleri `ExtIntError` döndürür; `OutOfRange` ile `DivisionByZero` hatalarını ayırt eder.
- `parse_text`: isteğe bağlı bir işaret içeren ondalık ayrıştırma; işaretsiz türler eksi işaretini reddeder ve baştaki/sondaki ASCII boşlukları göz ardı edilir.
- `ExtIntError`: `InvalidInput` (bozuk biçimli metin), `OutOfRange` (aralık dışı), `DivisionByZero`, `InvalidShift` ve `BufferTooSmall` (hedef arabelleğin çok küçük olması) hatalarını içerir.
- `encode_be` / `decode_be`: sabit genişlikli büyük-biten bayt kodlama/çözme; uzunluk uyuşmazlığı hata döndürür.
- `encode_memcmp` / `decode_memcmp`: sırayı koruyan büyük-biten kodlama; indeks anahtarları ve benzeri kullanım durumları için yeniden kullanılabilir.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: genişlikler arası dönüşümler; aralık dışı değerler `OutOfRange` döndürür.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: somut türler.
