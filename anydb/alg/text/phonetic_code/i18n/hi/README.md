# phonetic_code

बिना किसी बाहरी निर्भरता वाली `no_std` क्लासिकल फ़ोनेटिक एन्कोडिंग एल्गोरिदम लाइब्रेरी, जिसके नियम और आउटपुट क्रम PostgreSQL `contrib/fuzzystrmatch` से पूर्णतः सुसंगत हैं; इसमें Soundex, सिंगल-कोड Metaphone, Double Metaphone और Daitch-Mokotoff के छह-अंकीय फ़ोनेटिक कोड शामिल हैं।

- [विशेषताएँ](#विशेषताएँ)
- [उपयोग का उदाहरण](#उपयोग-का-उदाहरण)
- [इंटरफ़ेस विवरण](#इंटरफ़ेस-विवरण)

## विशेषताएँ

- शून्य बाहरी निर्भरता, शून्य `unsafe` कोड; केवल `core` और `alloc` की आवश्यकता
- `soundex` चार-बाइट एन्कोडिंग लौटाता है; ASCII वर्ण न होने पर चार शून्य-बाइट लौटाता है, व्यवहार PostgreSQL के अनुरूप है
- `soundex_difference` दो Soundex एन्कोडिंग में बिट-वार समान स्थानों की संख्या की गणना करता है (`0..=4`)
- `metaphone` इनपुट और आउटपुट लंबाई की 255-बाइट सीमा की सख़्त जाँच करता है, त्रुटि `PhoneticErr` के माध्यम से लौटाता है
- `double_metaphone` UTF-8 वर्णों के अनुसार `Ç`/`ç` और `Ñ`/`ñ` को डिकोड करता है और गैर-लैटिन प्रथम-बाइट टकरावों को समाप्त करता है, चार-बाइट मुख्य कोड और वैकल्पिक विकल्प कोड लौटाता है
- `daitch_mokotoff` प्रथम-बाइट बकेटिंग नियमों के आधार पर स्लाइस करता है और PostgreSQL ट्री-ट्रैवर्सल क्रम में सभी छह-अंकीय फ़ोनेटिक कोड आउटपुट करता है

## उपयोग का उदाहरण

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // चार-बाइट Soundex एन्कोडिंग और बिट-वार समानता की गणना करें।
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // सिंगल-कोड Metaphone की गणना करें, 255-बाइट और गैर-शून्य आउटपुट सीमाओं की जाँच करें।
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone मुख्य कोड, वैकल्पिक विकल्प कोड और UTF-8 सामान्यीकरण प्रभाव की गणना करें।
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("नमस्ते"), (String::new(), None));

  // PostgreSQL के क्रम में छह-अंकीय Daitch-Mokotoff फ़ोनेटिक कोड आउटपुट करें।
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## इंटरफ़ेस विवरण

- `soundex(input: &str) -> [u8; 4]`: चार-बाइट Soundex एन्कोडिंग उत्पन्न करता है (ASCII वर्ण न होने पर `[0; 4]` लौटाता है)
- `soundex_difference(left: &str, right: &str) -> u8`: दो Soundex एन्कोडिंग में समान स्थानों की संख्या की गणना करता है (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: सिंगल-कोड Metaphone उत्पन्न करता है, इनपुट और आउटपुट 255 बाइट से अधिक नहीं
- `double_metaphone(input: &str) -> (String, Option<String>)`: चार-बाइट मुख्य कोड और वैकल्पिक विकल्प कोड उत्पन्न करता है
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL क्रम में सभी छह-अंकीय Daitch-Mokotoff फ़ोनेटिक कोड उत्पन्न करता है
- `PhoneticErr`: त्रुटि एन्यूमरेशन, जिसमें `InputTooLong`, `OutputTooLong` और `ZeroOutputLen` शामिल हैं; `Display` और `core::error::Error` लागू करता है
