# phonetic_code

ଶୂନ ବାହ୍ୟ ନିର୍ଭରତା ସହିତ `no_std` ଶାସ୍ତ୍ରୀୟ ଧ୍ୱନି ଏନକୋଡିଂ ଆଲଗୋରିଦମ ଲାଇବ୍ରେରୀ, ନିୟମ ଓ ଆଉଟପୁଟ୍ କ୍ରମ PostgreSQL `contrib/fuzzystrmatch` ସହିତ ସମ୍ପୂର୍ଣ୍ଣ ଭାବେ ସମନ୍ଵୟିତ, ଯେଉଁଥିରେ Soundex, ଏକକ-କୋଡ୍ Metaphone, Double Metaphone ଏବଂ Daitch-Mokotoff ଛଅ-ଅକ୍ଷର ଧ୍ୱନି କୋଡ୍ ଅନ୍ତର୍ଭୁକ୍ତ।

- [ବୈଶିଷ୍ଟ୍ୟ](#ବୈଶିଷ୍ଟ୍ୟ)
- [ବ୍ୟବହାର ଉଦାହରଣ](#ବ୍ୟବହାର-ଉଦାହରଣ)
- [ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ](#ଇଣ୍ଟରଫେସ୍-ବିବରଣୀ)

## ବୈଶିଷ୍ଟ୍ୟ

- ଶୂନ ବାହ୍ୟ ନିର୍ଭରତା, ଶୂନ `unsafe` କୋଡ୍, କେବଳ `core` ଏବଂ `alloc` ଆବଶ୍ୟକ
- `soundex` ଚାରି ବାଇଟ୍ ଏନକୋଡିଂ ଫେରାଏ; ASCII ଅକ୍ଷର ନଥିଲେ ଚାରି ଶୂନ ବାଇଟ୍ ଫେରାଏ, ଆଚରଣ PostgreSQL ସହିତ ସମାନ
- `soundex_difference` ଦୁଇଟି Soundex ଏନକୋଡିଂର ବିଟ୍-ୱାରୀ ସମାନ ସଂଖ୍ୟା ଗଣନା କରେ (`0..=4`)
- `metaphone` ଇନପୁଟ୍ ଓ ଆଉଟପୁଟ୍ ଲମ୍ବର 255 ବାଇଟ୍ ସୀମାକୁ କଠୋର ଭାବେ ଯାଞ୍ଚ କରେ, `PhoneticErr` ମାଧ୍ୟମରେ ତ୍ରୁଟି ଫେରାଏ
- `double_metaphone` UTF-8 ଅକ୍ଷର ଅନୁସାରେ `Ç`/`ç` ଏବଂ `Ñ`/`ñ` ଡିକୋଡ୍ କରେ ଏବଂ ଅଣ-ଲାଟିନ୍ ପ୍ରଥମ-ବାଇଟ୍ କୋଲିଜନ୍ ଦୂର କରେ, ଚାରି ବାଇଟ୍ ମୁଖ୍ୟ କୋଡ୍ ଏବଂ ବୈକଳ୍ପିକ ଭିନ୍ନ ବିକଳ୍ପ କୋଡ୍ ଫେରାଏ
- `daitch_mokotoff` ପ୍ରଥମ-ବାଇଟ୍ ବକେଟ୍ ନିୟମ ଆଧାରରେ ସ୍ଲାଇସ୍ କରେ ଏବଂ PostgreSQL ଟ୍ରି ଟ୍ରାଭର୍ସାଲ୍ କ୍ରମରେ ସମସ୍ତ ଛଅ-ଅକ୍ଷର ଧ୍ୱନି କୋଡ୍ ଆଉଟପୁଟ୍ କରେ

## ବ୍ୟବହାର ଉଦାହରଣ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // ଚାରି-ବାଇଟ୍ Soundex ଏନକୋଡିଂ ଏବଂ ବିଟୱାଇଜ୍ ସାମଞ୍ଜସ୍ୟ ଗଣନା କରନ୍ତୁ।
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // ଏକକ-କୋଡ୍ Metaphone ଗଣନା କରନ୍ତୁ ଏବଂ 255 ବାଇଟ୍ ଓ ଅଣ-ଶୂନ୍ୟ ଆଉଟପୁଟ୍ ସୀମା ଯାଞ୍ଚ କରନ୍ତୁ।
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone ର ମୁଖ୍ୟ କୋଡ୍, ଇଚ୍ଛାଧୀନ ବିକଳ୍ପ କୋଡ୍ ଏବଂ UTF-8 ସାଧାରଣୀକରଣ ପ୍ରଭାବ ଗଣନା କରନ୍ତୁ।
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("ନମସ୍କାର"), (String::new(), None));

  // PostgreSQL କ୍ରମ ଅନୁସାରେ ଛଅ ଅଙ୍କର Daitch-Mokotoff ଧ୍ୱନି କୋଡ୍ ଆଉଟପୁଟ୍ କରନ୍ତୁ।
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

- `soundex(input: &str) -> [u8; 4]`：ଚାରି-ବାଇଟ୍ Soundex କୋଡ୍ ତିଆରି କରେ (ASCII ଅକ୍ଷର ନଥିଲେ `[0; 4]` ଫେରାଏ)
- `soundex_difference(left: &str, right: &str) -> u8`：ଦୁଇଟି Soundex କୋଡ୍‌ର ସମାନ ସ୍ଥାନ ସଂଖ୍ୟା ଗଣନା କରେ (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：ଏକକ-କୋଡ୍ Metaphone ତିଆରି କରେ, ଇନପୁଟ୍ ଓ ଆଉଟପୁଟ୍ 255 ବାଇଟ୍‌ରୁ ଅଧିକ ନହେବା ପାଇଁ ସୀମିତ କରେ
- `double_metaphone(input: &str) -> (String, Option<String>)`：ଚାରି-ବାଇଟ୍ ମୁଖ୍ୟ କୋଡ୍ ଏବଂ ବୈକଳ୍ପିକ ଭିନ୍ନ ବିକଳ୍ପ କୋଡ୍ ତିଆରି କରେ
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL କ୍ରମ ଅନୁସାରେ ସମସ୍ତ ଛଅ-ଅଙ୍କର Daitch-Mokotoff ଫୋନେଟିକ୍ କୋଡ୍ ତିଆରି କରେ
- `PhoneticErr`：ତ୍ରୁଟି ଏନମ୍, ଯେଉଥିରେ `InputTooLong`、`OutputTooLong` ଓ `ZeroOutputLen` ଅନ୍ତର୍ଭୁକ୍ତ, ଏବଂ `Display` ଓ `core::error::Error` ଇମ୍ପ୍ଲିମେଣ୍ଟ କରେ
