# phonetic_code

പുറം ആശ്രിതങ്ങളൊന്നുമില്ലാത്ത `no_std` ക്ലാസിക്കൽ വാക്ക്യം എൻകോഡിങ് ആൽഗോരിതം ലൈബ്രറി; PostgreSQL `contrib/fuzzystrmatch`-ന്റെ നിയമങ്ങളും ഔട്ട്പുട്ട് ക്രമവും പൂർണമായി പാലിക്കുന്നു. Soundex, സിംഗിൾ-കോഡ് Metaphone, Double Metaphone, Daitch-Mokotoff ആറ്-അക്ഷര വോയ്സ് കോഡുകൾ എന്നിവ ഉൾപ്പെടുന്നു.

- [സവിശേഷതകൾ](#സവിശേഷതകൾ)
- [ഉപയോഗ ഉദാഹരണങ്ങൾ](#ഉപയോഗ-ഉദാഹരണങ്ങൾ)
- [ഇന്റർഫേസ് വിശദീകരണം](#ഇന്റർഫേസ്-വിശദീകരണം)

## സവിശേഷതകൾ

- പുറം ആശ്രിതങ്ങളൊന്നുമില്ല, `unsafe` കോഡുമില്ല; `core`-ഉം `alloc`-ഉം മാത്രം മതി
- `soundex` നാല് ബൈറ്റ് എൻകോഡിങ് തിരികെ നൽകുന്നു; ASCII അക്ഷരങ്ങളില്ലെങ്കിൽ നാല് ശൂന്യ ബൈറ്റുകൾ തിരികെ നൽകുന്നു—PostgreSQL-ന്റെ പെരുമാറ്റത്തോട് പൂർണമായി ഒത്തുചേരുന്നു
- `soundex_difference` രണ്ട് Soundex എൻകോഡിങ്ങുകളിൽ ബിറ്റ് തലത്തിൽ ഒരുപോലെയുള്ള സ്ഥാനങ്ങളുടെ എണ്ണം കണക്കാക്കുന്നു (`0..=4`)
- `metaphone` ഇൻപുട്ടിന്റെയും ഔട്ട്പുട്ടിന്റെയും 255 ബൈറ്റ് പരമാവധി കർശനമായി പരിശോധിക്കുകയും `PhoneticErr` ഉപയോഗിച്ച് പിശക് തിരികെ നൽകുകയും ചെയ്യുന്നു
- `double_metaphone` UTF-8 അക്ഷരങ്ങളായ `Ç`/`ç`-ഉം `Ñ`/`ñ`-ഉം ഡീകോഡ് ചെയ്യുകയും ലാറ്റിൻ അല്ലാത്ത ആദ്യ ബൈറ്റുകളുടെ കൂട്ടിയിടികൾ ഒഴിവാക്കുകയും ചെയ്യുന്നു; നാല് ബൈറ്റ് പ്രധാന കോഡും ഐച്ഛികമായ വ്യത്യസ്ത ബദൽ കോഡുകളും തിരികെ നൽകുന്നു
- `daitch_mokotoff` ആദ്യ ബൈറ്റ് അടിസ്ഥാനമാക്കിയുള്ള ബക്കറ്റ് വിഭജന നിയമങ്ങൾ പ്രകാരം സ്ലൈസ് ചെയ്യുകയും PostgreSQL-ന്റെ ട്രീ-ട്രാവെർസൽ ക്രമത്തിൽ എല്ലാ ആറ് വോയ്സ് കോഡുകളും ഔട്ട്പുട്ട് ചെയ്യുകയും ചെയ്യുന്നു

## ഉപയോഗ ഉദാഹരണങ്ങൾ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // നാല് ബൈറ്റ് Soundex എൻകോഡിങ്ങും ബിറ്റ് തലത്തിലുള്ള സാമ്യവും കണക്കാക്കുക.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // സിംഗിൾ-കോഡ് Metaphone കണക്കാക്കുകയും 255 ബൈറ്റ് പരിധിയും ശൂന്യമല്ലാത്ത ഔട്ട്പുട്ട് നിയമവും പരിശോധിക്കുക.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone പ്രധാന കോഡും ഐച്ഛിക ബദൽ കോഡും UTF-8 നോർമലൈസേഷന്റെ ഫലവും കണക്കാക്കുക.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("നമസ്കാരം"), (String::new(), None));

  // PostgreSQL ക്രമത്തിൽ ആറ് Daitch-Mokotoff വോയ്സ് കോഡുകൾ ഔട്ട്പുട്ട് ചെയ്യുക.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ഇന്റർഫേസ് വിശദീകരണം

- `soundex(input: &str) -> [u8; 4]`: നാല് ബൈറ്റ് Soundex എൻകോഡിങ് സൃഷ്ടിക്കുന്നു (ASCII അക്ഷരങ്ങളില്ലെങ്കിൽ `[0; 4]` തിരികെ നൽകുന്നു)
- `soundex_difference(left: &str, right: &str) -> u8`: രണ്ട് Soundex എൻകോഡിങ്ങുകളിൽ ഒരുപോലെയുള്ള സ്ഥാനങ്ങളുടെ എണ്ണം കണക്കാക്കുന്നു (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: സിംഗിൾ-കോഡ് Metaphone സൃഷ്ടിക്കുന്നു; ഇൻപുട്ടും ഔട്ട്പുട്ടും 255 ബൈറ്റിൽ കവിയരുത്
- `double_metaphone(input: &str) -> (String, Option<String>)`: നാല് ബൈറ്റ് പ്രധാന കോഡും ഐച്ഛികമായ വ്യത്യസ്ത ബദൽ കോഡും സൃഷ്ടിക്കുന്നു
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL ക്രമത്തിൽ എല്ലാ ആറ് Daitch-Mokotoff വോയ്സ് കോഡുകളും സൃഷ്ടിക്കുന്നു
- `PhoneticErr`: പിശക് എന്യുമറേഷൻ; `InputTooLong`, `OutputTooLong`, `ZeroOutputLen` എന്നിവ ഉൾപ്പെടുന്നു, `Display`-ഉം `core::error::Error`-ഉം നടപ്പിലാക്കുന്നു
