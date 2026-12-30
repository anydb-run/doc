# phonetic_code

Heç bir xarici asılılığı olmayan `no_std` klassik səs kodlaşdırma alqoritmləri kitabxanası; qaydaları və çıxış ardıcıllığı PostgreSQL `contrib/fuzzystrmatch` ilə tam uyğunlaşdırılıb, Soundex, tək Metaphone, Double Metaphone və Daitch-Mokotoff altılıq səs kodlarını əhatə edir.

- [Xüsusiyyətlər](#xüsusiyyətlər)
- [İstifadə nümunələri](#istifadə-nümunələri)
- [İnterfeys izahı](#interfeys-izahı)

## Xüsusiyyətlər

- Heç bir xarici asılılıq, `unsafe` kodu yoxdur; yalnız `core` və `alloc` tələb olunur
- `soundex` dörd bayt kod qaytarır; ASCII hərfləri olmadıqda dörd sıfır bayt qaytarır, davranış PostgreSQL ilə eynidir
- `soundex_difference` iki Soundex kodu arasında bit-bərabər mövqelərin sayını hesablayır (`0..=4`)
- `metaphone` giriş və çıxış uzunluğunun 255 baytlıq həddini ciddi yoxlayır, səhvləri `PhoneticErr` vasitəsilə qaytarır
- `double_metaphone` UTF-8 simvollarına görə `Ç`/`ç` və `Ñ`/`ñ`-ı dekodlayır, latın əlifbasından olmayan ilk baytların toqquşmasını aradan qaldırır, dörd baytlıq əsas kodu və isteğe bağlı fərqli alternativ kodu qaytarır
- `daitch_mokotoff` ilk bayta görə qruplaşdırma qaydasına əsasən dilimləyir və PostgreSQL ağac gəzinti sırasına uyğun olaraq altı rəqəmli bütün fonetik kodları çıxışa verir

## İstifadə nümunəsi

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Dörd baytlıq Soundex kodunu və bit səviyyəsində oxşarlıq dərəcəsini hesablayır.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Tək kodlu Metaphone-u hesablayır və 255 bayt həcmini, həmçinin sıfırdan fərqli çıxış məhdudiyyətini yoxlayır.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone-un əsas kodunu, isteğe bağlı alternativ kodu və UTF-8 normallaşdırma nəticəsini hesablayır.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL sırasına uyğun olaraq altı rəqəmli Daitch-Mokotoff fonetik kodlarını çıxışa verir.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Arayüz izahı

- `soundex(input: &str) -> [u8; 4]`: Dörd baytlıq Soundex kodu yaradır (ASCII hərfləri olmadıqda `[0; 4]` qaytarır)
- `soundex_difference(left: &str, right: &str) -> u8`: İki Soundex kodunun oxşar mövqelərin sayını hesablayır (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Tək kodlu Metaphone yaradır, giriş və çıxışın 255 baytı aşmamasını təmin edir
- `double_metaphone(input: &str) -> (String, Option<String>)`: Dörd baytlıq əsas kodu və isteğe bağlı fərqli alternativ kodu yaradır
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL sırasına görə bütün altı rəqəmli Daitch-Mokotoff fonetik kodlarını yaradır
- `PhoneticErr`：səhv enumı, `InputTooLong`, `OutputTooLong` və `ZeroOutputLen` variantlarını ehtiva edir, `Display` və `core::error::Error`-ni həyata keçirir
