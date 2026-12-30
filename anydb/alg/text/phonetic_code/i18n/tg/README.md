# phonetic_code

Китоби классикии алгоритмҳои рамзгузории овозӣ бо `no_std`, ки ягон вобастагии берунадора нест; қоидаҳо ва тартиби баромад пурра ба `contrib/fuzzystrmatch`-и PostgreSQL мувофиқат мекунанд ва Soundex, Metaphone-и яккодагӣ, Double Metaphone ва рамзҳои овозии шашмайнаи Daitch-Mokotoff-ро дар бар мегирад.

- [Хусусиятҳо](#Хусусиятҳо)
- [Намунаи истифода](#Намунаи_истифода)
- [Шарҳи интерфейс](#Шарҳи_интерфейс)

## Хусусиятҳо

- Ягон вобастагии беруна ва ягон коди `unsafe` нест; танҳо `core` ва `alloc` заруранд
- `soundex` рамзгузории чорбайтаро бармегардонад; ҳангоми набудани ҳарфҳои ASCII чор байти сифр бармегардонад ва рафтораш бо PostgreSQL якхела аст
- `soundex_difference` шумораи мавқеъҳои якхелаи ду рамзгузории Soundex-ро аз рӯйи битҳо ҳисоб мекунад (`0..=4`)
- `metaphone` маҳдудияти 255 байтиро барои дарозии вуруд ва баромад қатъиян санҷида, хатоиро тавассути `PhoneticErr` бармегардонад
- `double_metaphone` аломатҳои UTF-8-и `Ç`/`ç` ва `Ñ`/`ñ`-ро декод карда, бархӯрди байтҳои аввали ғайрилотиниро бартараф мекунад ва рамзи асосии чорбайта ва, агар лозим бошад, рамзи алтернативии фарқкунандаро бармегардонад
- `daitch_mokotoff` дар асоси қоидаҳои гурӯҳбандӣ аз рӯйи байти аввал буришҳо месозад ва ҳамаи рамзҳои овозии шашмайнаро мутобиқи тартиби гузариши дарахтии PostgreSQL бармегардонад

## Намунаи истифода

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Ҳисоб кардани рамзгузории чорбайтаи Soundex ва монандии биттӣ.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Ҳисоб кардани Metaphone-и яккодагӣ ва санҷидани маҳдудиятҳои 255 байт ва баромади ғайрисифр.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Ҳисоб кардани рамзи асосии Double Metaphone, рамзи алтернативии ихтиёрӣ ва натиҷаи стандартикунии UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Баромади шаш рамзи овозии Daitch-Mokotoff мутобиқи тартиби PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Шарҳи интерфейс

- `soundex(input: &str) -> [u8; 4]`: рамзгузории чорбайтаи Soundex-ро тавлид мекунад (ҳангоми набудани ҳарфҳои ASCII `[0; 4]`-ро бармегардонад)
- `soundex_difference(left: &str, right: &str) -> u8`: шумораи мавқеъҳои якхелаи ду рамзгузории Soundex-ро ҳисоб мекунад (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Metaphone-и яккодагиро тавлид мекунад ва дарозии вуруд ва баромадро ба 255 байт маҳдуд месозад
- `double_metaphone(input: &str) -> (String, Option<String>)`: рамзи асосии чорбайта ва, агар лозим бошад, рамзи алтернативии фарқкунандаро тавлид мекунад
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: ҳамаи рамзҳои овозии шашмайнаи Daitch-Mokotoff-ро мутобиқи тартиби PostgreSQL тавлид мекунад
- `PhoneticErr`: рӯйхати хатоҳо, ки `InputTooLong`, `OutputTooLong` ва `ZeroOutputLen`-ро дар бар мегирад; `Display` ва `core::error::Error`-ро амалӣ мекунад
