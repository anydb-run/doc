# phonetic_code

បណ្តាញឯកសារលីបស្យារីសម្រាប់កូដកម្មសំឡេងបែបបុរាណ `no_std` ដែលមិនពឹងផ្អែកលើធនធានខាងក្រៅសោះ ដោយមានច្បាប់ និងលំដាប់លទ្ធផលស្របគ្នាទាំងស្រុងនឹង `contrib/fuzzystrmatch` របស់ PostgreSQL រួមមាន Soundex, Metaphone មួយកូដ, Double Metaphone និងកូដសំឡេងប្រាំមួយទីតាំងរបស់ Daitch-Mokotoff។

- [លក្ខណៈពិសេស](#លក្ខណៈពិសេស)
- [ឧទាហរណ៍ប្រើប្រាស់](#ឧទាហរណ៍ប្រើប្រាស់)
- [ពិពណ៌នាអ៊ីនធឺហ្វេស](#ពិពណ៌នាអ៊ីនធឺហ្វេស)

## លក្ខណៈពិសេស

- មិនពឹងផ្អែកលើធនធានខាងក្រៅសោះ និងគ្មានកូដ `unsafe` ទេ ដោយត្រូវការតែ `core` និង `alloc`
- `soundex` បង្ហាញកូដបួនបៃត៍; បើគ្មានអក្សរ ASCII វិញ វាបង្ហាញបៃត៍សូន្យចំនួនបួន ដែលមានឥរិយាបថស្របគ្នានឹង PostgreSQL
- `soundex_difference` រាប់ចំនួនទីតាំងដែលស្រដៀងគ្នាតាមប៊ីតរវាងកូដ Soundex ពីរ (`0..=4`)
- `metaphone` ផ្ទៀងផ្ទាត់យ៉ាងតឹងរ៉ឹងនូវដែនកំណត់ 255 បៃត៍សម្រាប់ទាំងអ៊ីនពុត និងលទ្ធផល ហើយបង្ហាញកំហុសតាមរយៈ `PhoneticErr`
- `double_metaphone` វិភាគ `Ç`/`ç` និង `Ñ`/`ñ` តាម UTF-8 ព្រមទាំងលុបបំបាត់ការប៉ះទង្គិចនៃបៃត៍ដំបូងដែលមិនមែនជាលាទីន ហើយបង្ហាញកូដសំខាន់បួនបៃត៍ជាមួយកូដជំនួសផ្សេងទៀតដែលអាចមាន
- `daitch_mokotoff` បំបែកទិន្នន័យតាមច្បាប់បែងចែកតាមបៃត៍ដំបូង និងបង្ហាញក

## ឧទាហរណ៍ប្រើប្រាស់

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // គណនាកូដ Soundex ទំហំ 4 បៃ និងកម្រិតស្រដៀងគ្នាតាម bit។
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // គណនាកូដ Metaphone តែមួយ និងផ្ទៀងផ្ទាត់កម្រិត 255 បៃ និងលទ្ធផលមិនសូន្យ។
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // គណនាកូដចម្បង Double Metaphone កូដជម្រើស និងប្រសិទ្ធភាពនៃការធ្វើឱ្យ UTF-8 ស្តង់ដារ។
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("សួស្តី"), (String::new(), None));

  // បញ្ចេញកូដសំឡេង Daitch-Mokotoff ទំហំ 6 បៃតាមលំដាប់ PostgreSQL។
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ការពិពណ៌នាចំណុចប្រទាក់

- `soundex(input: &str) -> [u8; 4]`៖ បង្កើតកូដ Soundex ទំហំ 4 បៃ (បើគ្មានអក្សរ ASCII នឹងទិញ `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`៖ គណនាចំនួនទីតាំងដូចគ្នារវាងកូដ Soundex ពីរ (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`៖ បង្កើតកូដ Metaphone តែមួយ កំណត់ឱ្យការវាយនភាព និងលទ្ធផលមិនលើស 255 បៃ
- `double_metaphone(input: &str) -> (String, Option<String>)`៖ បង្កើតកូដចម្បងទំហំ 4 បៃ និងកូដជម្រើសខុសគ្នាដែលអាចជ្រើសរើសបាន
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`៖ បង្កើតកូដសំឡេង Daitch-Mokotoff ទំហំ 6 បៃទាំងអស់តាមលំដាប់ PostgreSQL
- `PhoneticErr`៖ ប្រភេទកំហុស រួមមាន `InputTooLong` `OutputTooLong` និង `ZeroOutputLen` អនុវត្ត `Display` និង `core::error::Error`
