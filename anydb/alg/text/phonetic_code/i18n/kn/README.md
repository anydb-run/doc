# phonetic_code

ಬಾಹ್ಯ ಅವಲಂಬನೆಗಳಿಲ್ಲದ `no_std` ಶಾಸ್ತ್ರೀಯ ಧ್ವನಿ ಸಂಕೇತನ ಅಲ್ಗಾರಿದಮ್ ಲೈಬ್ರರಿ; ನಿಯಮಗಳು ಮತ್ತು ಔಟ್‌ಪುಟ್ ಕ್ರಮ PostgreSQL `contrib/fuzzystrmatch` ಅನ್ನು ಸಂಪೂರ್ಣವಾಗಿ ಅನುಸರಿಸುತ್ತವೆ. ಇದರಲ್ಲಿ Soundex, ಏಕ-ಕೋಡ್ Metaphone, Double Metaphone ಮತ್ತು Daitch-Mokotoff ಆರು-ಅಂಕಿ ಧ್ವನಿ ಸಂಕೇತಗಳು ಸೇರಿವೆ.

- [ವೈಶಿಷ್ಟ್ಯಗಳು](#ವೈಶಿಷ್ಟ್ಯಗಳು)
- [ಬಳಕೆ ಉದಾಹರಣೆಗಳು](#ಬಳಕೆ-ಉದಾಹರಣೆಗಳು)
- [ಇಂಟರ್‌ಫೇಸ್ ವಿವರಣೆ](#ಇಂಟರ್‌ಫೇಸ್-ವಿವರಣೆ)

## ವೈಶಿಷ್ಟ್ಯಗಳು

- ಬಾಹ್ಯ ಅವಲಂಬನೆಗಳಿಲ್ಲ, `unsafe` ಕೋಡ್ ಕೂಡ ಇಲ್ಲ; `core` ಮತ್ತು `alloc` ಮಾತ್ರ ಅಗತ್ಯ
- `soundex` ನಾಲ್ಕು-ಬೈಟ್ ಸಂಕೇತವನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ; ASCII ಅಕ್ಷರಗಳು ಇಲ್ಲದಿದ್ದರೆ ನಾಲ್ಕು ಶೂನ್ಯ ಬೈಟ್‌ಗಳನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ—ಈ ವರ್ತನೆ PostgreSQL ಅನ್ನು ಅನುಸರಿಸುತ್ತದೆ
- `soundex_difference` ಎರಡು Soundex ಸಂಕೇತಗಳಲ್ಲಿ ಬಿಟ್-ವಾರು ಹೊಂದಾಣಿಕೆಯಾಗುವ ಸ್ಥಾನಗಳ ಸಂಖ್ಯೆಯನ್ನು ಲೆಕ್ಕಹಾಕುತ್ತದೆ (`0..=4`)
- `metaphone` ಇನ್‌ಪುಟ್ ಮತ್ತು ಔಟ್‌ಪುಟ್ ಉದ್ದಗಳ 255 ಬೈಟ್ ಮಿತಿಯನ್ನು ಕಟ್ಟುನಿಟ್ಟಾಗಿ ಪರಿಶೀಲಿಸಿ, `PhoneticErr` ಮೂಲಕ ದೋಷವನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ
- `double_metaphone` UTF-8 ಅಕ್ಷರಗಳಾದ `Ç`/`ç` ಮತ್ತು `Ñ`/`ñ` ಅನ್ನು ಡಿಕೋಡ್ ಮಾಡಿ, ಲ್ಯಾಟಿನ್-ಅಲ್ಲದ ಮೊದಲ ಬೈಟ್‌ಗಳ ಘರ್ಷಣೆಗಳನ್ನು ನಿವಾರಿಸುತ್ತದೆ; ನಾಲ್ಕು-ಬೈಟ್ ಮುಖ್ಯ ಸಂಕೇತ ಮತ್ತು ಐಚ್ಛಿಕ ವಿಭಿನ್ನ ಪರ್ಯಾಯ ಸಂಕೇತಗಳನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ
- `daitch_mokotoff` ಮೊದಲ ಬೈಟ್ ಆಧಾರಿತ ಬಕೆಟ್‌ಗಳ ನಿಯಮದ ಪ್ರಕಾರ ಸ್ಲೈಸ್ ಮಾಡಿ, PostgreSQL ಟ್ರೀ-ಟ್ರಾವರ್ಸಲ್ ಕ್ರಮದಲ್ಲಿ ಎಲ್ಲ ಆರು-ಅಂಕಿ ಧ್ವನಿ ಸಂಕೇತಗಳನ್ನು ಔಟ್‌ಪುಟ್ ಮಾಡುತ್ತದೆ

## ಬಳಕೆ ಉದಾಹರಣೆಗಳು

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // ನಾಲ್ಕು-ಬೈಟ್ Soundex ಸಂಕೇತ ಮತ್ತು ಬಿಟ್-ವಾರು ಸಾಮ್ಯತೆಯನ್ನು ಲೆಕ್ಕಹಾಕಿ.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // ಏಕ-ಕೋಡ್ Metaphone ಅನ್ನು ಲೆಕ್ಕಹಾಕಿ, 255 ಬೈಟ್ ಮತ್ತು ಶೂನ್ಯವಲ್ಲದ ಔಟ್‌ಪುಟ್ ಮಿತಿಗಳನ್ನು ಪರಿಶೀಲಿಸಿ.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone ಮುಖ್ಯ ಸಂಕೇತ, ಐಚ್ಛಿಕ ಪರ್ಯಾಯ ಸಂಕೇತ ಮತ್ತು UTF-8 ಸಾಮಾನ್ಯೀಕರಣ ಪರಿಣಾಮವನ್ನು ಲೆಕ್ಕಹಾಕಿ.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("ಪ್ರಿವೆಟ್"), (String::new(), None));

  // PostgreSQL ಕ್ರಮದಲ್ಲಿ ಆರು-ಅಂಕಿ Daitch-Mokotoff ಧ್ವನಿ ಸಂಕೇತಗಳನ್ನು ಔಟ್‌ಪುಟ್ ಮಾಡಿ.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ಇಂಟರ್‌ಫೇಸ್ ವಿವರಣೆ

- `soundex(input: &str) -> [u8; 4]`: ನಾಲ್ಕು-ಬೈಟ್ Soundex ಸಂಕೇತವನ್ನು ರಚಿಸುತ್ತದೆ (ASCII ಅಕ್ಷರಗಳು ಇಲ್ಲದಿದ್ದರೆ `[0; 4]` ಹಿಂತಿರುಗಿಸುತ್ತದೆ)
- `soundex_difference(left: &str, right: &str) -> u8`：ಎರಡು Soundex ಎನ್‌ಕೋಡಿಂಗ್‌ಗಳಲ್ಲಿನ ಒಂದೇ ಸ್ಥಾನಗಳ ಸಂಖ್ಯೆಯನ್ನು ಲೆಕ್ಕಹಾಕುತ್ತದೆ（`0..=4`）
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：ಏಕ-ಕೋಡ್ Metaphone ಅನ್ನು ರಚಿಸುತ್ತದೆ，ಇನ್‌ಪುಟ್ ಮತ್ತು ಔಟ್‌ಪುಟ್ 255 ಬೈಟ್‌ಗಳನ್ನು ಮೀರದಂತೆ ನಿಯಂತ್ರಿಸುತ್ತದೆ
- `double_metaphone(input: &str) -> (String, Option<String>)`：ನಾಲ್ಕು-ಬೈಟ್ ಮುಖ್ಯ ಕೋಡ್ ಮತ್ತು ಐಚ್ಛಿಕವಾದ ವಿಭಿನ್ನ ಪರ್ಯಾಯ ಕೋಡ್‌ಗಳನ್ನು ರಚಿಸುತ್ತದೆ
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL ಕ್ರಮದಲ್ಲಿ ಎಲ್ಲ ಆರು-ಅಂಕಿ Daitch-Mokotoff ಧ್ವನಿಕೋಡ್‌ಗಳನ್ನು ರಚಿಸುತ್ತದೆ
- `PhoneticErr`：ದೋಷ ಎನ್ಯುಮರೇಷನ್，`InputTooLong`、`OutputTooLong` ಮತ್ತು `ZeroOutputLen` ಅನ್ನು ಒಳಗೊಂಡಿದೆ，`Display` ಮತ್ತು `core::error::Error` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸುತ್ತದೆ
