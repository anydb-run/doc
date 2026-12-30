# phonetic_code

Harici bağımlılığı olmayan `no_std` tabanlı klasik fonetik kodlama algoritması kütüphanesidir; kurallar ve çıktı sırası PostgreSQL `contrib/fuzzystrmatch` ile tam olarak uyumludur. Soundex, tek kodlu Metaphone, Double Metaphone ve Daitch-Mokotoff'un altı haneli fonetik kodlarını içerir.

- [Özellikler](#özellikler)
- [Kullanım Örnekleri](#kullanım-örnekleri)
- [Arayüz Açıklaması](#arayüz-açıklaması)

## Özellikler

- Harici bağımlılık ve `unsafe` kod içermez; yalnızca `core` ve `alloc` gerektirir.
- `soundex` dört baytlık kod döndürür; ASCII harf bulunmadığında dört sıfır bayt döndürür, davranış PostgreSQL ile tutarlıdır.
- `soundex_difference`, iki Soundex kodunun bit düzeyinde eşleşen konum sayısını (`0..=4`) hesaplar.
- `metaphone`, girdi ve çıktı uzunluğu için 255 baytlık sınırı sıkı denetler ve hatayı `PhoneticErr` aracılığıyla döndürür.
- `double_metaphone`, `Ç`/`ç` ve `Ñ`/`ñ` karakterlerini UTF-8'e göre çözer, Latin dışı başlangıç baytı çakışmalarını ortadan kaldırır; dört baytlık ana kod ile isteğe bağlı farklı alternatif kod döndürür.
- `daitch_mokotoff`, başlangıç baytı gruplandırma kurallarına göre dilimler oluşturur ve PostgreSQL ağaç gezinme sırasına göre altı haneli tüm fonetik kodları çıktı olarak verir.

## Kullanım Örnekleri

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Dört baytlık Soundex kodunu ve bit düzeyinde benzerliği hesaplayın.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Tek kodlu Metaphone'u hesaplayın ve 255 bayt ile sıfır olmayan çıktı sınırlarını denetleyin.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone'un ana kodunu, isteğe bağlı alternatif kodunu ve UTF-8 normalleştirme etkisini hesaplayın.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL sırasına göre altı haneli Daitch-Mokotoff fonetik kodlarını çıktı olarak verin.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Arayüz Açıklaması

- `soundex(input: &str) -> [u8; 4]`: Dört baytlık Soundex kodu oluşturur (ASCII harf yoksa `[0; 4]` döndürür).
- `soundex_difference(left: &str, right: &str) -> u8`: İki Soundex kodunun aynı konumdaki bit sayısını (`0..=4`) hesaplar.
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Tek kodlu Metaphone oluşturur; girdi ve çıktının 255 baytı geçmemesini şart koşar.
- `double_metaphone(input: &str) -> (String, Option<String>)`: Dört baytlık ana kod ile isteğe bağlı farklı alternatif kod oluşturur.
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL sırasına göre altı haneli tüm Daitch-Mokotoff fonetik kodlarını oluşturur.
- `PhoneticErr`: Hata enum'ıdır; `InputTooLong`, `OutputTooLong` ve `ZeroOutputLen` durumlarını içerir, `Display` ve `core::error::Error` arayüzlerini uygular.
