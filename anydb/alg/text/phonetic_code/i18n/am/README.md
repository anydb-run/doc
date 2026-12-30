# phonetic_code

ውጫዊ ጥገኝነት የሌላት `no_std` የጥንታዊ የድምፅ ኮዲንግ አልጎሪዝም ላይብረሪ፣ ደንቦቹና የውጤት ቅደም ተከተላቸው ከ PostgreSQL `contrib/fuzzystrmatch` ጋር ሙሉ በሙሉ ይጣጣማሉ፣ Soundex፣ ትኩስ Metaphone፣ Double Metaphone እና Daitch-Mokotoff ስድስት-ቁጥር ድምፅ ኮዶችን ያጠቃለላል።

- [ባህሪያት](#ባህሪያት)
- [የአጠቃቀም ምሳሌዎች](#የአጠቃቀም_ምሳሌዎች)
- [የመገናኛ መግለጫ](#የመገናኛ_መግለጫ)

## ባህሪያት

- ውጫዊ ጥገኝነትም ሆነ `unsafe` ኮድ የሌለ፣ `core` እና `alloc` ብቻ ያስፈልጋሉ
- `soundex` አራት-ባይት ኮድ ይመልሳል፣ ASCII ፊደላት ሲጠፉ አራት ዜሮ ባይቶችን ይመልሳል፣ ባህሪው ከ PostgreSQL ጋር ይጣጣማል
- `soundex_difference` ሁለት Soundex ኮዶች በቢት-በቢት የሚገጣጠሙትን ቦታዎች ብዛት ይቆጥራል (`0..=4`)
- `metaphone` የግብዓት እና የውጤት ርዝመት 255 ባይት ገደብን በጥብቅ ይፈትላል፣ ስህተቶችን በ `PhoneticErr` ይመልሳል
- `double_metaphone` `Ç`/`ç` እና `Ñ`/`ñ`ን በ UTF-8 ፊደል ይተርጉማል እና ከላቲን ውጭ የመጀመሪያ-ባይት ግጭቶችን ያስወግዳል፣ አራት-ባይት ዋና ኮድን እና ከተቻለ የተለያየ አማራጭ ኮድን ይመልሳል
- `daitch_mokotoff` በመጀመሪያ-ባይት የባክት ህልፈት ደንብ ይከፋፈላል እና በ PostgreSQL የዛፍ ማሰሪያ ቅደም ተከተል ሁሉንም ስድስት-ቁጥር ድምፅ ኮዶች ያሳልፋል

## የአጠቃቀም ምሳሌዎች

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // አራት-ባይት Soundex ኮድን እና በቢት-በቢት ተመሳሳይነትን ያሰላል።
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // ትኩስ Metaphoneን ያሰላል፣ እንዲሁም 255 ባይት እና ከዜሮ-ልብ ውጤት ገደቦችን ይፈትላል።
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone ዋና ኮድን፣ ከተቻለ አማራጭ ኮድን እና UTF-8 መስተካከል ውጤትን ያሰላል።
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("ሰላም"), (String::new(), None));

  // በ PostgreSQL ቅደም ተከተል ስድስት-ቁጥር Daitch-Mokotoff ድምፅ ኮዶችን ያሳልፋል።
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## የመገናኛ መግለጫ

- `soundex(input: &str) -> [u8; 4]`፦ አራት-ባይት Soundex ኮድ ይፈጥራል (ASCII ፊደላት ሲጠፉ `[0; 4]` ይመልሳል)
- `soundex_difference(left: &str, right: &str) -> u8`፦ በሁለት Soundex ኮዶች መካከል ተመሳሳይ የሆኑትን ቦታዎች ብዛት ያሰላል (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`፦ ትኩስ Metaphone ይፈጥራል፣ ግብዓትና ውጤት ከ 255 ባይት አይቆጥሩም ትቸው
- `double_metaphone(input: &str) -> (String, Option<String>)`፦ አራት-ባይት ዋና ኮድን እና ከተቻለ የተለያየ አማራጭ ኮድን ይፈጥራል
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`፦ በ PostgreSQL ቅደም ተከተል ሁሉንም ስድስት-ቁጥር Daitch-Mokotoff ድምፅ ኮዶች ይፈጥራል
- `PhoneticErr`፦ የስህተት ኢንሱሜር፣ `InputTooLong`፣ `OutputTooLong` እና `ZeroOutputLen`ን ያካትታል፣ `Display` እና `core::error::Error` ያከናውናል
