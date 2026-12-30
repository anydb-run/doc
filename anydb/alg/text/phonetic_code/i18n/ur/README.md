# phonetic_code

صفر بیرونی انحصارات رکھنے والا `no_std` کلاسیکی صوتی انکوڈنگ الگورتھم لائبریری، جس کے قواعد اور آؤٹ پٹ کی ترتیب مکمل طور پر PostgreSQL `contrib/fuzzystrmatch` سے ہم آہنگ ہیں؛ اس میں Soundex، واحد Metaphone، Double Metaphone اور Daitch-Mokotoff کے چھ صوتی کوڈز شامل ہیں۔

- [خصوصیات](#特性)
- [استعمال کی مثالیں](#使用示例)
- [انٹرفیس کی وضاحت](#接口说明)

## خصوصیات

- صفر بیرونی انحصارات، صفر `unsafe` کوڈ؛ صرف `core` اور `alloc` درکار ہیں
- `soundex` چار بائٹس کا انکوڈ واپس کرتا ہے؛ اگر کوئی ASCII حرف موجود نہ ہو تو چار صفر بائٹس واپس کرتا ہے، طرزِ عمل PostgreSQL سے مطابقت رکھتا ہے
- `soundex_difference` دو Soundex انکوڈز میں بِٹ در بِٹ مماثل مقامات کی تعداد شمار کرتا ہے (`0..=4`)
- `metaphone` ان پٹ اور آؤٹ پٹ کی لمبائی کی 255 بائٹس کی حد کی سختی سے جانچ کرتا ہے اور `PhoneticErr` کے ذریعے خطا واپس کرتا ہے
- `double_metaphone` UTF-8 حروف کے مطابق `Ç`/`ç` اور `Ñ`/`ñ` کو ڈیکوڈ کرتا ہے، غیر لاطینی ابتدائی بائٹس کے تصادم کو دور کرتا ہے، اور چار بائٹس کا مرکزی کوڈ کے ساتھ اختیاری مختلف متبادل کوڈ واپس کرتا ہے
- `daitch_mokotoff` ابتدائی بائٹس کی بنیاد پر بکٹنگ قواعد کے مطابق سلائسنگ کرتا ہے اور PostgreSQL کے درختی ٹریول ترتیب کے مطابق تمام چھ صوتی کوڈز آؤٹ پٹ کرتا ہے

## استعمال کی مثالیں

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // چار بائٹس کا Soundex انکوڈ اور بِٹ در بِٹ مماثلت کا حساب لگائیں۔
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // واحد Metaphone کا حساب لگائیں، اور 255 بائٹس کی حد اور غیر صفر آؤٹ پٹ کی پابندی کی جانچ کریں۔
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone کا مرکزی کوڈ، اختیاری متبادل کوڈ اور UTF-8 نارملائزیشن کا اثر معلوم کریں۔
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("ہیلو"), (String::new(), None));

  // PostgreSQL کی ترتیب کے مطابق چھ Daitch-Mokotoff صوتی کوڈز آؤٹ پٹ کریں۔
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## انٹرفیس کی وضاحت

- `soundex(input: &str) -> [u8; 4]`: چار بائٹس کا Soundex انکوڈ تیار کرتا ہے (ASCII حروف نہ ہونے پر `[0; 4]` واپس کرتا ہے)
- `soundex_difference(left: &str, right: &str) -> u8`: دو Soundex انکوڈز میں یکساں مقامات کی تعداد کا حساب لگاتا ہے (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: واحد Metaphone تیار کرتا ہے، ان پٹ اور آؤٹ پٹ کو 255 بائٹس سے زیادہ ہونے سے روکتا ہے
- `double_metaphone(input: &str) -> (String, Option<String>)`: چار بائٹس کا مرکزی کوڈ اور اختیاری مختلف متبادل کوڈ تیار کرتا ہے
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL کی ترتیب کے مطابق تمام چھ Daitch-Mokotoff صوتی کوڈز تیار کرتا ہے
- `PhoneticErr`: خطا کا ایونٹ، جس میں `InputTooLong`، `OutputTooLong` اور `ZeroOutputLen` شامل ہیں؛ یہ `Display` اور `core::error::Error` کو نافذ کرتا ہے
