# anydb_int

anydb motoru tarafından paylaşılan sabit genişlikli tamsayı çekirdeği.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ve `u128` türlerini kapsar. Tüm işlemler denetimlidir: taşma, sıfıra bölme ve geçersiz kaydırma, her biri ayrı bir hata döndürür.

Sarmalayıcı tür adları bit genişliğine göre belirlenir; `Int16`, 16 bitlik işaretli bir tamsayıyı temsil eder. SQL lehçelerinde ise `int2`, `int4` ve `int8` bayt sayısına göre adlandırılır ve bu modülün bit genişliğine dayalı adlandırma biçiminden farklıdır — katmanlar arası eşleştirmede bu farka dikkat edilmelidir.

Harici çalışma zamanı bağımlılığı yoktur; `#![no_std]` ile derlenir. Ondalık biçimlendirme için yığın tamponu kullanılır ve çıktı hedefi çağırıcı tarafından belirlenir.

## Kullanım

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Taşma durumunda `None` döndürür; `try_*` yöntemleri spesifik hata nedenini korur.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // İkili kodlama/çözümleme, sabit genişlikli büyük uçlu format kullanır.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Ondalık metin, `Display` üzerinden yazdırılır ve alt katmanda yığın tamponu yeniden kullanılır.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: On farklı genişliğin tümü tarafından paylaşılan denetimli aritmetik işlemler, bit işlemleri, kaydırma işlemleri ile metin/ikili kodlama ve çözümleme.
- `checked_*`: Taşma veya sıfıra bölme durumunda `None` döndürür; standart kütüphanenin davranışıyla tutarlıdır.
- `try_*`: Toplama, çıkarma, çarpma, bölme ve modül işlemleri `ExtIntError` döndürür ve `OutOfRange` ile `DivisionByZero` arasında ayırım yapar.
- `parse_text`: Ondalık ayrıştırma yapar, isteğe bağlı işareti destekler; işaretsiz türler eksi işaretini reddeder, baştaki ve sonda ASCII boşlukları göz ardı edilir.
- `ExtIntError`: `InvalidInput` (hatalı biçimlendirilmiş metin), `OutOfRange` (aralık dışı), `DivisionByZero` (sıfıra bölme), `InvalidShift` (geçersiz kaydırma) ve `BufferTooSmall` (hedef tamponun çok küçük olması).
- `encode_be` / `decode_be`: Sabit genişlikli büyük uçlu bayt kodlama/çözümleme; uzunluk uyuşmazlığında hata döndürür.
- `encode_memcmp` / `decode_memcmp`: Sıralamayı koruyan büyük uçlu kodlama; indeks anahtarları ve benzeri senaryolarda yeniden kullanılabilir.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Farklı genişlikler arası dönüşüm; aralık dışı değerlerde `OutOfRange` döndürür.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: somut türler.
