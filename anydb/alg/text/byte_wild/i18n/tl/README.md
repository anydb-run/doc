# Pagsasabay ng Byte Wildcard

Direktang pagsasabay ng anumang string ng byte, kasama ang zero byte at hindi wastong UTF-8, walang kailangang character decoding. Angkop para sa key filtering, host rules, at panghusay ng `LIKE` sa SQL. Sumasakop ang matching sa buong input; walang naaalloc na memory sa buong proseso.

## Byte Wildcard

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

Ang `glob_match` ay case-sensitive. Ang `*` ay sumasakpan ng anumang haba; ang `?` ay sumasakpan ng isang byte. Ang `[a-z]` at `[z-a]` ay parehong range; ang `^` sa simula ay kinakabahan ang set. Ang backslash ay pampang-escape ng susunod na byte; kung walang nakasara ang kaliwang square bracket, literal ang pagsasabay.

## LIKE sa SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // Ang % ay sumasakpan ng maraming character; ang _ ay sumasakpan ng isang character at hindi isang byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Uppercase-lowercase folding ng Ingles na letra lamang.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // Ang ESCAPE '%' ay ginagawang literal ang agad na sumusunod na percent sign.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Hindi maaaring mawaan ng escape character ang pattern.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: case-sensitive; default ay backslash ang pampang-escape.
- `like_match_ci`: hindi case-sensitive sa Ingles na letra; default ay backslash ang pampang-escape.
- `like_match_with`: custom na escape character; pagpasa ng `None` para sa pagpapara ng escape, gamit ang `Fold::Ascii` para sa uppercase-lowercase folding ng Ingles na letra.

Ang `_` ay binibilang batay sa Unicode code point; isang Chinese character o isang emoji ay isa lamang na `_`. Ang pagtukoy ng escape ay bago ang wildcard, kaya ang `ESCAPE '%'` ay maaaring pagsasabayin ang literal na percent sign. Kung kailangan ng buong Unicode case folding, unahin ang pagpapa-lowercase ng parehong dulo, tapos gamitin ang `like_match`.

## Mga Tradeoff

Pinangggalan lang ng `LIKE` ang backtrack position ng huling `%`; ang backtrack ay pabulong forward lamang. Kung fixed ang pattern, ang oras ay lumalaki nang linear na kasama ang haba ng teksto, at sa pinakamala, hindi lalampas sa haba ng teksto × haba ng pattern. Ang literal sa simula ay isang slice comparison lamang; ang consecutive na case-sensitive literal pagkatapos ng `%` ay isang character search lamang para sa pagtukoy.

Ang byte wildcard ay kapareho rin, pinangggalan lang ang position ng huling variable-length wildcard, ngunit ang backtrack ay maaaring paulit-ulit na pagsuriin ang pattern suffix; ang mahabang pattern at paulit-ulit na input ay nagdadagdag ng oras.

Parehong nakatuon sa maikling pattern at maikling teksto. Kung ang iisang pattern ay paulit-ulit na gagamitin sa mahahabang teksto, dapat palitan ng inverted index o pre-compiled regex.
