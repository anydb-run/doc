# phonetic_code

வெளிப்புறச் சார்புகள் எதுவும் இல்லாத `no_std` பாரம்பரிய ஒலிப்புக் குறியாக்க அல்காரிதம் நூலகம்; விதிகளுடனும் வெளியீட்டு வரிசையுடனும் PostgreSQL `contrib/fuzzystrmatch`-உடன் முழுமையாக ஒத்துப்போகும்; Soundex, ஒற்றை-குறியீடு Metaphone, Double Metaphone மற்றும் Daitch-Mokotoff ஆறு-ஒலிப்புக் குறியீடுகளை உள்ளடக்கியது.

- [அம்சங்கள்](#அம்சங்கள்)
- [பயன்பாட்டு எடுத்துக்காட்டுகள்](#பயன்பாட்டு-எடுத்துக்காட்டுகள்)
- [இடைமுக விளக்கம்](#இடைமுக-விளக்கம்)

## அம்சங்கள்

- வெளிப்புறச் சார்புகள் எதுவும் இல்லை, `unsafe` குறியீடும் இல்லை; `core` மற்றும் `alloc` மட்டுமே தேவை
- `soundex` நான்கு-பைட் குறியீட்டைத் திருப்பித் தருகிறது; ASCII எழுத்துகள் இல்லையெனில் நான்கு பூஜ்யப் பைட்களைத் திருப்பித் தருகிறது, நடத்தை PostgreSQL-உடன் ஒத்துப்போகிறது
- `soundex_difference` இரண்டு Soundex குறியீடுகளில் பிட்-அடிப்படையில் ஒத்திருக்கும் இடங்களின் எண்ணிக்கையைக் கணக்கிடுகிறது (`0..=4`)
- `metaphone` உள்ளீட்டு மற்றும் வெளியீட்டு நீளத்திற்கான 255 பைட் வரம்பைக் கடுமையாகச் சரிபார்த்து, `PhoneticErr` வழியாகப் பிழையைத் திருப்பித் தருகிறது
- `double_metaphone` UTF-8 எழுத்துகளாக `Ç`/`ç` மற்றும் `Ñ`/`ñ`-ஐப் பிரித்து, லத்தீன் அல்லாத முதல்-பைட் மோதல்களை நீக்குகிறது; நான்கு-பைட் முதன்மைக் குறியீட்டையும் தேர்வுச் சார்ந்த வேறுபட்ட மாற்றுக் குறியீடுகளையும் திருப்பித் தருகிறது
- `daitch_mokotoff` முதல்-பைட் அடிப்படையிலான பட்டி விதிகளின்படி துண்டுகளை உருவாக்கி, PostgreSQL மரம் அறிதல் வரிசையில் அனைத்து ஆறு-ஒலிப்புக் குறியீடுகளையும் வெளியிடுகிறது

## பயன்பாட்டு எடுத்துக்காட்டுகள்

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // நான்கு-பைட் Soundex குறியீட்டையும் பிட்-அடிப்படையிலான ஒத்திசைவையும் கணக்கிடுக.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // ஒற்றை-குறியீடு Metaphone-ஐக் கணக்கிட்டு, 255 பைட் மற்றும் பூஜ்யமல்லாத வெளியீட்டு வரம்புகளைச் சரிபார்க்க.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone முதன்மைக் குறியீடு, தேர்வுச் சார்ந்த மாற்றுக் குறியீடு மற்றும் UTF-8 சீரமைப்பின் விளைவைக் கணக்கிட.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("வணக்கம்"), (String::new(), None));

  // PostgreSQL வரிசையில் ஆறு Daitch-Mokotoff ஒலியியல் குறியீடுகளை வெளியிடுக.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## இடைமுக விளக்கம்

- `soundex(input: &str) -> [u8; 4]`: நான்கு-பைட் Soundex குறியீட்டை உருவாக்குகிறது (ASCII எழுத்துக்கள் இல்லையெனில் `[0; 4]` திருப்பித் தருகிறது)
- `soundex_difference(left: &str, right: &str) -> u8`: இரண்டு Soundex குறியீடுகளின் ஒத்த இட எழுத்து எண்ணிக்கையைக் கணக்கிடுகிறது (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: ஒற்றை-குறியீட்டு Metaphone உருவாக்குகிறது; உள்ளீடு மற்றும் வெளியீடு 255 பைட்களுக்குள் இருக்க வேண்டும்
- `double_metaphone(input: &str) -> (String, Option<String>)`: நான்கு-பைட் முக்கிய குறியீட்டையும் விருப்பத்திற்குரிய மாற்று குறியீட்டையும் உருவாக்குகிறது
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL வரிசையில் அனைத்து ஆறு-இலக்க Daitch-Mokotoff ஒலியியல் குறியீடுகளையும் உருவாக்குகிறது
- `PhoneticErr`: பிழை எண்முறை; `InputTooLong`, `OutputTooLong` மற்றும் `ZeroOutputLen` ஆகியவற்றைக் கொண்டுள்ளது; `Display` மற்றும் `core::error::Error` ஆகியவற்றைச் செயல்படுத்துகிறது
