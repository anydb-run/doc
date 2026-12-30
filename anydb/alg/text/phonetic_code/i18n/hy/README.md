# phonetic_code

Զրո արտաքին կախվածություններով `no_std` դասական հնչյունական կոդավորման ալգորիթմների գրադարան, որի կանոններն ու ելքի հերթականությունը ամբողջությամբ համապատասխանեցված են PostgreSQL `contrib/fuzzystrmatch`-ին, ներառում է Soundex, միակոդային Metaphone, Double Metaphone և Daitch-Mokotoff վեցանիշ հնչյունական կոդեր։

- [Հատկություններ](#特性)
- [Օգտագործման օրինակ](#使用示例)
- [Ինտերֆեյսի նկարագրություն](#接口说明)

## Հատկություններ

- Զրո արտաքին կախվածություններ, զրո `unsafe` կոդ, անհրաժեշտ են միայն `core`-ը և `alloc`-ը
- `soundex`-ը վերադարձնում է չորս բայթանոց կոդ․ ASCII տառերի բացակայության դեպքում վերադարձնում է չորս զրոյական բայթ, վարքը PostgreSQL-ինը համապատասխան է
- `soundex_difference`-ը հաշվում է երկու Soundex կոդերի փոխադարձ համընկնող բիթերի քանակը (`0..=4`)
- `metaphone`-ը խիստ ստուգում է մուտքային և արտաքին երկարության 255 բայթանոց սահմանը, սխալը վերադարձնելով `PhoneticErr`-ի միջոցով
- `double_metaphone`-ը UTF-8 նիշերով անկոդավորում է `Ç`/`ç`-ը և `Ñ`/`ñ`-ը, վերացնում ոչ լատինական առաջին բայթերի հակակպչումը և վերադարձնում չորս բայթանոց հիմնական կոդ ու, ըստ ցանկության, տարբեր փոփոխական կոդ
- `daitch_mokotoff`-ը առաջին բայթի բաժնման կանոնների հիման վրա մասնակտորացնում է և PostgreSQL-ի ծառի անցման կարգով դուրս է բերում բոլոր վեցանիշ ձայնական կոդերը

## Կիրառման օրինակ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Հաշվարկել քառաբայթ Soundex կոդը և բիթային նմանությունը։ -
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Հաշվարկել մեկ կոդով Metaphone-ը և ստուգել 255 բայթի ու ոչ զրոյական ելքի սահմանափակումները։ -
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Հաշվարկել Double Metaphone-ի հիմնական կոդը, կամընտիր այլընտրանքային կոդը և UTF-8 նորմալացման ազդեցությունը։ -
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None)); -
  assert_eq!(double_metaphone("բարև"), (String::new(), None));

  // Թողարկել վեցանիշ Daitch-Mokotoff հնչյունական կոդը PostgreSQL-ի հերթականությամբ։ -
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Ինտերֆեյսի նկարագրություն

- `soundex(input: &str) -> [u8; 4]`: Ստեղծում է չորս բայթանոց Soundex կոդավորում (ASCII տառերի բացակայության դեպքում վերադարձնում է `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: Հաշվարկում է երկու Soundex կոդավորումների համընկնող դիրքերի քանակը (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Ստեղծում է մեկ կոդով Metaphone՝ մուտքը և ելքը 255 բայթով սահմանափակելով
- `double_metaphone(input: &str) -> (String, Option<String>)`: Ստեղծում է չորս բայթանոց հիմնական կոդ և ընտրովի տարբեր այլընտրանքային կոդ
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Ստեղծում է բոլոր վեցանիշ Daitch-Mokotoff հնչյունական կոդերը PostgreSQL-ի հերթականությամբ
- `PhoneticErr`: սխալների թվարկում, ներառյալ `InputTooLong`, `OutputTooLong` և `ZeroOutputLen`, որն իրականացնում է `Display` և `core::error::Error`
