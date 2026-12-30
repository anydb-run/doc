# phonetic_code

బాహ్య ఆధారాలు లేని `no_std` శాస్త్రీయ ధ్వని ఎన్‌కోడింగ్ అల్గారిథం లైబ్రరీ; నియమాలు మరియు అవుట్‌పుట్ క్రమం PostgreSQL `contrib/fuzzystrmatch`‌తో పూర్తిగా సమన్వయం చేయబడ్డాయి. ఇందులో Soundex, సింగిల్-కోడ్ Metaphone, Double Metaphone మరియు Daitch-Mokotoff ఆరు-అక్షర ధ్వని కోడ్‌లు ఉన్నాయి.

- [సవిశేషాలు](#సవిశేషాలు)
- [ఉపయోగ ఉదాహరణ](#ఉపయోగ-ఉదాహరణ)
- [ఇంటర్‌ఫేస్ వివరణ](#ఇంటర్‌ఫేస్-వివరణ)

## సవిశేషాలు

- బాహ్య ఆధారాలు లేవు, `unsafe` కోడ్ కూడా లేదు; `core` మరియు `alloc` మాత్రమే అవసరం
- `soundex` నాలుగు-బైట్ ఎన్‌కోడింగ్‌ను తిరిగి ఇస్తుంది; ASCII అక్షరాలు లేనప్పుడు నాలుగు సున్నా బైట్‌లను తిరిగి ఇస్తుంది—ప్రవర్తన PostgreSQL‌తో సరిపోతుంది
- `soundex_difference` రెండు Soundex ఎన్‌కోడింగ్‌లలో బిట్‌వారీగా సమానమైన స్థానాల సంఖ్యను లెక్కిస్తుంది (`0..=4`)
- `metaphone` ఇన్‌పుట్ మరియు అవుట్‌పుట్ పొడవులకు 255 బైట్ల పరిమితిని కఠినంగా తనిఖీ చేసి, `PhoneticErr` ద్వారా దోషాన్ని తిరిగి ఇస్తుంది
- `double_metaphone` UTF-8 అక్షరాలు `Ç`/`ç` మరియు `Ñ`/`ñ`లను డీకోడ్ చేసి, లాటిన్‌కు చెందని మొదటి బైట్‌ల కొలిషన్‌లను తొలగిస్తుంది; నాలుగు-బైట్ ప్రధాన కోడ్‌తో పాటు ఎంపికాత్మక భిన్నమైన ప్రత్యామ్నాయ కోడ్‌ను తిరిగి ఇస్తుంది
- `daitch_mokotoff` మొదటి బైట్ ఆధారిత బకెట్‌లు విభజన నియమాల ప్రకారం స్లైస్ చేసి, PostgreSQL ట్రీ-ట్రావర్సల్ క్రమంలో అన్ని ఆరు-అక్షర ధ్వని కోడ్‌లను అవుట్‌పుట్ చేస్తుంది

## ఉపయోగ ఉదాహరణ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // నాలుగు-బైట్ Soundex ఎన్‌కోడింగ్‌ను మరియు బిట్‌వారీ సారూప్యతను లెక్కించండి.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // సింగిల్-కోడ్ Metaphoneను లెక్కించి, 255 బైట్ల మరియు సున్నా కాని అవుట్‌పుట్ పరిమితులను తనిఖీ చేయండి.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone ప్రధాన కోడ్, ఎంపికాత్మక ప్రత్యామ్నాయ కోడ్ మరియు UTF-8 నార్మలైజేషన్ ప్రభావాన్ని లెక్కించండి.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("ప్రివెట్"), (String::new(), None));

  // PostgreSQL క్రమంలో ఆరు-అక్షర Daitch-Mokotoff ధ్వని కోడ్‌లను అవుట్‌పుట్ చేయండి.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ఇంటర్‌ఫేస్ వివరణ

- `soundex(input: &str) -> [u8; 4]`：నాలుగు-బైట్ Soundex ఎన్‌కోడింగ్‌ను రూపొందిస్తుంది (ASCII అక్షరాలు లేనప్పుడు `[0; 4]`ను తిరిగి ఇస్తుంది)
- `soundex_difference(left: &str, right: &str) -> u8`：రెండు Soundex ఎన్‌కోడింగ్‌లలో సమానమైన స్థానాల సంఖ్యను లెక్కిస్తుంది (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：సింగిల్-కోడ్ Metaphoneను రూపొందిస్తుంది; ఇన్‌పుట్ మరియు అవుట్‌పుట్ 255 బైట్‌లను దాటకూడదు
- `double_metaphone(input: &str) -> (String, Option<String>)`：నాలుగు-బైట్ ప్రధాన కోడ్‌తో పాటు ఎంపికాత్మక భిన్నమైన ప్రత్యామ్నాయ కోడ్‌ను రూపొందిస్తుంది
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL క్రమంలో అన్ని ఆరు-అక్షర Daitch-Mokotoff ధ్వని కోడ్‌లను రూపొందిస్తుంది
- `PhoneticErr`：దోష ఎన్యుమరేషన్; `InputTooLong`, `OutputTooLong` మరియు `ZeroOutputLen`లను కలిగి ఉంటుంది; `Display` మరియు `core::error::Error`లను అమలు చేస్తుంది
