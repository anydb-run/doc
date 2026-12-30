# Ulinganyifu wa Glob ya Bayeti

Inalinganisha moja kwa moja msururu wowote wa bayeti, ikiwa ni pamoja na bayeti sifuri na UTF-8 isiyo thabiti, bila ya kuhitaji ufungushi wa herufuti. Inafaa kwa ukaguzi wa vigeu, sheria za mwenyeji, na hatimu za `LIKE` za SQL. Ulinganyifu husasa ingizo zote, haitengenezi hifadhi ya kumbukumbu wakati wote.

## Glob ya Bayeti

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` inazingatia tofauti ya serifi. `*` inalinganisha urefu wowote, `?` inalinganisha baiti moja. `[a-z]` na `[z-a]` zinawakilisha eneo hilo hili, `^` mwanzoni inateja seti. Backslash unateseka baiti ifuatayo, braketi ya kushoto isiyovaliwa inalinganishwa kama inavyoonekana.

## LIKE ya SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % inalinganisha herufu nyingi zozote, _ inalinganisha herufu moja badala ya baiti moja.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Inashughulikia tu tofauti ya serifi ya herufu za Kiengelesha.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' inabadilisha alama ya asilimia ifuatayo kuwa herufu ya kawaida.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Muundo hauwezi kumaliziwa na herufu ya kuteseka.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: inazingatia tofauti ya serifi, kwa chaguo-msingi hutumia backslash kuteseka.
- `like_match_ci`: haitazingatii tofauti ya herufu na herufi za Kiengelesha, kwa chaguo-msingi hutumia backslash kuteseka.
- `like_match_with`: herufu ya kuteseka inayochaguliwa, kumepandwa `None` kuteseka hufungwa, `Fold::Ascii` hutumika kushughulikia tofauti ya herufu za Kiengelesha.

`_` inahesabiwa kulingana na alama za Unicode, kanji moja au ishara ya hisia moja kila huchukua nafasi ya `_` moja. Kutekelezwa kwa kuteseka kunatoka kabla ya herufu za kulinganisha, hivyo `ESCAPE '%'` inaweza kulinganisha alama ya asilimia ya kawaida. Unahitaji ushirikiano kamili wa Unicode wa tofauti ya herufu na herufi, mwanza mabadilisha mizingi mawili kuwa herufu ndogo, kisha tumia `like_match`.

## Uchaguzi

`LIKE` inalinda tu nafasi ya kurudi ya `%` ya mwisho, kurudi kunakwenda mbele pekee. Muundo umethibitika, muda unauka kwa mstari kulingana na urefu wa maandishi, katika hali mbaya hauwazi kupita urefu wa maandishi kuzidishwa na urefu wa muundo. Sehemu ya kwanza inalinganishwa kwa kukata kimoja, herufu zisizo na tofauti ya serifi zinazofuata baada ya `%` zinapatikana kwa kutafuta kimoja cha herufu.

Herufu za baiti za kulinganisha pia hurekodi tu nafasi ya herufu ya mwisho inayobadilika urefu, lakini kurudi kunaweza kulinganisha upya mwisho wa muundo, muundo mrefu na ingiraji ya kujirudia yatongeza muda.

Vyote viwili vimeundwa kwa muundo mfupi na maandishi mafupi. Ikiwa muundo mmoja unahitaji kufanana mara kwa mara kwenye maandishi marefu sana, tumia indeksi ya kurudisha au muungano wa kawaida uliosandwa.
