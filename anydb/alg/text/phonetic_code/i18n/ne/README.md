# phonetic_code

बाह्य निर्भरताविहीन `no_std` शास्त्रीय ध्वन्यात्मक कोडिङ एल्गोरिदम लाइब्रेरी, जसका नियम र आउटपुट क्रम PostgreSQL `contrib/fuzzystrmatch` सँग पूर्ण रूपमा मेल खान्छन्; यसमा Soundex, एकल Metaphone, Double Metaphone र Daitch-Mokotoff का छ-अक्षरीय ध्वन्यात्मक कोड समावेश छन्।

- [विशेषताहरू](#विशेषताहरू)
- [प्रयोग उदाहरण](#प्रयोग-उदाहरण)
- [इन्टरफेस विवरण](#इन्टरफेस-विवरण)

## विशेषताहरू

- बाह्य निर्भरता र `unsafe` कोड दुवै शून्य; केवल `core` र `alloc` आवश्यक पर्छन्
- `soundex` ले चार-बाइट कोड फिर्ता गर्छ; ASCII अक्षर नभएमा चारवटा शून्य-बाइट फिर्ता गर्छ, जसको व्यवहार PostgreSQL सँग एउटै छ
- `soundex_difference` ले दुई Soundex कोडमा बिटअनुसार मेल खाने बिटहरूको सङ्ख्या (`0..=4`) गन्छ
- `metaphone` ले इनपुट र आउटपुटको लम्बाइ 255 बाइटको सीमाभित्र रहेको कडाइसँग जाँच गर्छ र त्रुटि भएमा `PhoneticErr` मार्फत फिर्ता गर्छ
- `double_metaphone` ले UTF-8 अक्षरहरू `Ç`/`ç` र `Ñ`/`ñ` डिकोड गर्छ तथा गैर-लेटिन प्रथम-बाइटहरूबीचको टकराव हटाउँछ; चार-बाइट मुख्य कोड र वैकल्पिक भिन्न वैकल्पिक कोड फिर्ता गर्छ
- `daitch_mokotoff` ले प्रथम-बाइटका आधारमा बकेट बनाएर स्लाइस गर्छ र PostgreSQL को ट्री-ट्राभर्सल क्रमअनुसार सबै छ-अक्षरीय ध्वन्यात्मक कोड आउटपुट गर्छ

## प्रयोग उदाहरण

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // चार-बाइट Soundex कोडिङ र बिटवाइज समानता गणना गर्नुहोस्।
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // एक-कोड Metaphone गणना गर्नुहोस्, र 255 बाइट र गैर-शून्य आउटपुट सीमाहरू जाँच गर्नुहोस्।
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone को मुख्य कोड, वैकल्पिक कोड र UTF-8 सामान्यीकरण प्रभाव गणना गर्नुहोस्।
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("नमस्ते"), (String::new(), None));

  // PostgreSQL क्रम अनुसार छ-अङ्कीय Daitch-Mokotoff ध्वन्यात्मक कोड आउटपुट गर्नुहोस्।
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## इन्टरफेस विवरण

- `soundex(input: &str) -> [u8; 4]`: चार बाइटको Soundex कोडिङ उत्पन्न गर्दछ (ASCII अक्षर नभएमा `[0; 4]` फर्काउँछ)
- `soundex_difference(left: &str, right: &str) -> u8`: दुई Soundex कोडिङका समान स्थानहरूको सङ्ख्या गणना गर्दछ (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: एकल कोड Metaphone उत्पन्न गर्दछ, इनपुट र आउटपुट 255 बाइटभन्दा बढी नहुने गरी सीमित गर्दछ
- `double_metaphone(input: &str) -> (String, Option<String>)`: चार बाइटको मुख्य कोड र वैकल्पिक रूपमा फरक वैकल्पिक कोड उत्पन्न गर्दछ
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL क्रम अनुसार सबै छ अङ्कका Daitch-Mokotoff ध्वन्यात्मक कोडहरू उत्पन्न गर्दछ
- `PhoneticErr`: त्रुटि इनम, जसमा `InputTooLong`, `OutputTooLong` र `ZeroOutputLen` समावेश छन्, र यसले `Display` र `core::error::Error` कार्यान्वयन गर्दछ
