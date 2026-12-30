# phonetic_code

शून्य बाह्य अवलंबित्व असलेली `no_std` शास्त्रीय ध्वन्यात्मक कोडिंग अल्गोरिदम लायब्ररी; नियम आणि आउटपुट क्रम यांची PostgreSQL `contrib/fuzzystrmatch` शी पूर्ण जुळणी; यात Soundex, सिंगल-कोड Metaphone, Double Metaphone आणि Daitch-Mokotoff सहा-अंकी ध्वन्यात्मक कोड समाविष्ट आहेत.

- [वैशिष्ट्ये](#वैशिष्ट्ये)
- [वापराचे उदाहरण](#वापराचे-उदाहरण)
- [इंटरफेसचे विवरण](#इंटरफेसचे-विवरण)

## वैशिष्ट्ये

- शून्य बाह्य अवलंबित्व आणि शून्य `unsafe` कोड; केवळ `core` व `alloc` आवश्यक
- `soundex` चार-बाइट कोड परत करतो; ASCII अक्षरे नसल्यास चार शून्य-बाइट परत करतो, ज्याचे वर्तन PostgreSQL शी सुसंगत आहे
- `soundex_difference` दोन Soundex कोडमधील बिट-निहाय समान स्थानांची संख्या मोजतो (`0..=4`)
- `metaphone` इनपुट आणि आउटपुटच्या 255-बाइट मर्यादेची काटेकोरपणे पडताळणी करतो आणि `PhoneticErr` वापरून त्रुटी परत करतो
- `double_metaphone` UTF-8 अक्षरांनुसार `Ç`/`ç` आणि `Ñ`/`ñ` डिकोड करतो, लॅटिन-बाह्य प्रथम-बाइट टक्करी दूर करतो आणि चार-बाइट मुख्य कोड तसेच पर्यायी वैकल्पिक कोड परत करतो
- `daitch_mokotoff` प्रथम-बाइट बकेटिंग नियमांवर आधारित स्लाइसिंग करतो आणि PostgreSQL च्या ट्री-ट्रॅव्हर्सल क्रमाने सर्व सहा-अंकी ध्वन्यात्मक कोड आउटपुट करतो

## वापराचे उदाहरण

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // चार-बाइट Soundex कोड आणि बिट-निहाय साम्यांक मोजा.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // सिंगल-कोड Metaphone मोजा आणि 255-बाइट तसेच शून्येतर आउटपुटच्या मर्यादांची पडताळणी करा.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone चा मुख्य कोड, पर्यायी वैकल्पिक कोड आणि UTF-8 नॉर्मलायझेशनचा परिणाम मोजा.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("नमस्कार"), (String::new(), None));

  // PostgreSQL च्या क्रमाने सहा-अंकी Daitch-Mokotoff ध्वन्यात्मक कोड आउटपुट करा.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## इंटरफेसचे विवरण

- `soundex(input: &str) -> [u8; 4]`: चार-बाइट Soundex कोड तयार करतो (ASCII अक्षरे नसल्यास `[0; 4]` परत करतो)
- `soundex_difference(left: &str, right: &str) -> u8`: दोन Soundex कोडमधील समान स्थानांची संख्या मोजतो (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: सिंगल-कोड Metaphone तयार करतो; इनपुट आणि आउटपुट 255-बाइटपेक्षा जास्त होऊ देत नाही
- `double_metaphone(input: &str) -> (String, Option<String>)`: चार-बाइट मुख्य कोड आणि पर्यायी वैकल्पिक कोड तयार करतो
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL च्या क्रमाने सर्व सहा-अंकी Daitch-Mokotoff ध्वन्यात्मक कोड तयार करतो
- `PhoneticErr`: त्रुटी एन्युमरेशन; यात `InputTooLong`, `OutputTooLong` आणि `ZeroOutputLen` समाविष्ट आहेत आणि हे `Display` तसेच `core::error::Error` कार्यान्वित करते
