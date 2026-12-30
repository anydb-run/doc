# phonetic_code

გარე დამოკიდებულებების გარეშე `no_std` კლასიკური ხმოვანი კოდირების ალგორითმების ბიბლიოთეკა; წესები და გამომავალი მონაცემების თანმიმდევრობა სრულად ემთხვევა PostgreSQL-ის `contrib/fuzzystrmatch`-ს, მოიცავს Soundex-ს, ერთკოდოვან Metaphone-ს, Double Metaphone-სა და Daitch-Mokotoff-ის ექვსსიმბოლოიან ხმოვან კოდებს

- [ახასიათებლები](#ახასიათებლები)
- [გამოყენების მაგალითები](#გამოყენების-მაგალითები)
- [ინტერფეისის აღწერა](#ინტერფეისის-აღწერა)

## ახასიათებლები

- გარე დამოკიდებულებების გარეშე, `unsafe` კოდის გარეშე; საჭიროა მხოლოდ `core` და `alloc`
- `soundex` აბრუნებს ოთხბაიტიან კოდს; ASCII ასოების არარსებობისას აბრუნებს ოთხ ნულოვან ბაიტს — ქცევა ემთხვევა PostgreSQL-ისას
- `soundex_difference` ითვლის Soundex-ის ორ კოდში ბიტობრივად თანხვედრილი პოზიციების რაოდენობას (`0..=4`)
- `metaphone` მკაცრად ამოწმებს შეყვანისა და გამომავალი მონაცემების 255-ბაიტიან ზღვარს და `PhoneticErr`-ით აბრუნებს შეცდომას
- `double_metaphone` UTF-8 სიმბოლოებად აღიქვამს `Ç`/`ç` და `Ñ`/`ñ`, ახსნის არალათინური პირველი ბაიტების შეჯახებებს და აბრუნებს ოთხბაიტიან ძირითად კოდსა და არჩევით, განსხვავებულ დამატებით კოდს
- `daitch_mokotoff` პირველი ბაიტის მიხედვით ჯგუფებად ყოფს შეყვანას და PostgreSQL-ის ხის გადასვლის თანმიმდევრობით აბრუნებს ექვსსიმბოლოიანი ხმოვანი კოდის ყველა ვარიანტს

## გამოყენების მაგალითები

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // გამოთვალეთ ოთხბაიტიანი Soundex-ის კოდი და ბიტობრივი მსგავსება.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // გამოთვალეთ ერთკოდოვანი Metaphone და შეამოწმეთ 255-ბაიტიანი ზღვარი და არანულოვანი გამომავალი მონაცემების მოთხოვნა.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // გამოთვალეთ Double Metaphone-ის ძირითადი კოდი, არჩევითი დამატებითი კოდი და UTF-8 ნორმალიზაციის ეფექტი.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("გამარჯობა"), (String::new(), None));

  // PostgreSQL-ის თანმიმდევრობით გამოაბრუნეთ Daitch-Mokotoff-ის ექვსსიმბოლოიანი ხმოვანი კოდის ყველა ვარიანტი.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ინტერფეისის აღწერა

- `soundex(input: &str) -> [u8; 4]`: ქმნის ოთხბაიტიან Soundex-ის კოდს (ASCII ასოების არარსებობისას აბრუნებს `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: ითვლის Soundex-ის ორ კოდში თანხვედრილი პოზიციების რაოდენობას (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: ერთკოდოვან Metaphone-ს ქმნის, შეყვანა და გამოსავალი 255 ბაიტს არ აღემატება
- `double_metaphone(input: &str) -> (String, Option<String>)`: ოთხბაიტიან ძირითად კოდსა და არჩევით განსხვავებულ დამატებით კოდს ქმნის
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL-ის თანმიმდევრობით Daitch-Mokotoff-ის ექვსსიმბოლოიანი ხმოვანი კოდის ყველა ვარიანტს ქმნის
- `PhoneticErr`: შეცდომის ენუმი, მოიცავს `InputTooLong`, `OutputTooLong` და `ZeroOutputLen`; ახორციელებს `Display` და `core::error::Error`
