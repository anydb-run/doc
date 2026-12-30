# Samsvið fyrir byte-wildcards

Samsvarar beint hvaða byte-röð sem er, þar á meðal núll-byte og ógilda UTF-8, án þess að þurfa að afkóða staf. Hentar til lyklaskráningar, vettlingareglna og `LIKE`-samsvars í SQL. Samsvarið nær yfir alla inntökuna og engin minnisúthlutun fer fram á meðan á því stendur.

## Byte-wildcards

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` er viðkvæmt fyrir stærðargráðu. `*` samsvarar hvaða lengd sem er og `?` samsvarar einum byte. `[a-z]` og `[z-a]` tákna sama bil, en `^` í upphafi neitar menginu. Bakhlé breytir næsta byte í bókstaflegt samsvar. Ólokuð vinstra hornklofa samsvarar sjálfri sér.

## LIKE í SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % samsvarar hvaða fjölda stafa sem er, en `_` samsvarar einum staf, ekki einum byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Aðeins stórir og litlir enskir stafir eru samræmdir.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' breytir % merkinu sem á eftir í bókstaflegt samsvar.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Mynstrið má ekki enda á flýmerki.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Er viðkvæmt fyrir stærðargráðu og notar sjálfgefið bakhlé sem flýmerki.
- `like_match_ci`: Er ónæmt fyrir stórum og litlum enskum stöfum og notar sjálfgefið bakhlé sem flýmerki.
- `like_match_with`: Leyfir að sérsníða flýmerki. Sendið `None` til að slökkva á flýmerkjum og notið `Fold::Ascii` til að samræma enska stafina.

`_` telur eftir Unicode-kóða; annaðhvort kínverskt tákn eða táknmynd tekur einn `_`. Flýmerkjaskoðun fer fram áður en wildcards eru skoðuð, þannig að `ESCAPE '%'` getur samsvarað bókstaflegu % merki. Ef fullkomin Unicode-samræming stórra og lítilla stafna er þörf, skal fyrst breyta báðum endum í lágstöfum og síðan nota `like_match`.

## Kostir og gallar

`LIKE` varðveitir aðeins afturhvarfsstað síðasta `%` og afturhvarfið færist aðeins aftur á bak. Þegar mynstur er fast eykst reiknitíminn línulega með lengd textans og er í versta falli ekki meira en lengd textans margfaldað með lengd mynsturs. Bókstaflega hlutinn í upphafi er samskiptur með einni skurðsamanburði, og samfelld röð bókstaflegra stafa eftir `%` (stærðargráðuvitandi) er staðsett með einni stafaleit.

Byte-wildcards skráa einnig aðeins stað síðasta wildcards með breytilegri lengd, en afturhvarfið getur valdið endurteknum samanburði á enda mynsturs. Langt mynstur og endurtekin inntaka auka reiknitímann.

Báðar aðferðirnar henta best fyrir stutt mynstur og stuttan texta. Ef sama mynstur þarf að samsvara ítrekað í mjög langan texta skal í staðinn nota öfuga skrá eða fyrirfram safnaðan reglulegan segul.
