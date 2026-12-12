# anydb_int

anydb motoru tarafından ortak kullanılan sabit genişlikli tamsayı çekirdeği.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ve `u128` türlerini kapsar. Tüm işlemler kontrol edilmektedir: taşma, sıfıra bölme ve geçersiz kaydırma işlemleri sırasıyla açık hata değerleri döndürür.

Sarmalayıcı tür adları bit genişliğine göre belirlenir; `Int16` 16 bitlik işaretli bir sayıdır. SQL lehçelerindeki `int2`, `int4` ve `int8` adları ise bayt sayısına göre belirlenir ve bu modülün bit genişliği tabanlı adlandırmasından farklıdır; katmanlar arası eşleştirme yapılırken bu ayrımın dikkate alınması gerekir.

Harici çalışma zamanı bağımlılığı gerektirmez ve `#![no_std]` kullanır. Ondalık biçimlendirme için yığın tamponu kullanılır ve çıktı hedefi çağırıcı tarafından belirlenir.

## Kullanım

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Taşma durumunda None döndürür; try_* işlevleri spesifik nedeni korur.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // İkili kodlama ve kod çözme, sabit genişlikli büyük-kıraç formatındadır.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Ondalık metin, Display aracılığıyla yazdırılır; alt katmanda yığın tamponu yeniden kullanılır.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Arayüz

- `ExtInt`: On farklı genişlik için ortak kontrol işlemleri, bit işlemleri, kaydırma, metin ve ikili kodlama/kod çözme işlevlerini sağlar.
- `checked_*`: Taşma veya sıfıra bölme durumunda `None` döndürür; standart kütüphane ile uyumludur.
- `try_*`: Toplama, çıkarma, çarpma, bölme ve modül işlemleri `ExtIntError` döndürür; `OutOfRange` ile `DivisionByZero` hatalarını ayırt eder.
- `parse_text`: Ondalık sayı ayrıştırma işlemini gerçekleştirir; isteğe bağlı artı/eksi işaretini destekler. İşaretsiz türler eksi işaretini reddeder, baştaki ve sondaaki ASCII boşluklar göz ardı edilir.
- `ExtIntError`: `InvalidInput` (geçersiz metin), `OutOfRange` (sınır aşımı), `DivisionByZero` (sıfıra bölme), `InvalidShift` (geçersiz kaydırma) ve `BufferTooSmall` (hedef tamponun yetersiz olması) hatalarını içerir.
- `encode_be` / `decode_be`: Sabit genişlikli büyük-kıraç bayt kodlama ve kod çözme işlemlerini gerçekleştirir; uzunluk uyuşmazlığında hata döndürür.
- `encode_memcmp` / `decode_memcmp`: Sırayı koruyan büyük-kıraç kodlama işlemlerini gerçekleştirir; indeks anahtarları gibi senaryolarda yeniden kullanılabilir.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Farklı genişlikler arası dönüşüm yapar; sınır aşımında `OutOfRange` döndürür.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: Somut türler.
