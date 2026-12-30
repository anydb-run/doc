# Samsvar med bytejokertegn

Samsvar direkte med vilkårlige bytestrengar, inkludert nullbyte og ugyldig UTF-8, utan teiknodedekoding. Eigna for nøkkelfiltrering, vertsreglar og `LIKE`-testar i SQL. Samsvaret dekkjer heile inndataen, med null minneallokering heile vegen.

## Bytejokertegn

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` skil mellom store og små bokstavar. `*` samsvarar med vilkårleg lengd, `?` samsvarar med eitt byte. `[a-z]` og `[z-a]` representerer same intervall, og `^` i byrjinga inverterer mengda. Backslash skiljar det neste byte-merket; ein opna venstre kramme utan samsvarande høgare kramme samsvarar bokstavleg.

## LIKE i SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % samsvarar med vilkårleg mange teikn, _ samsvarar med eitt teikn og ikkje eitt byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Foldar berre store og små for engelske alfabet.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' gjer det etterfølgjande prosenttegnet til eit bokstavleg teikn.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Mønsteret kan ikkje ende med eit skiljetegn.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Skil mellom store og små bokstavar, skiljar med backslash som standard.
- `like_match_ci`: Skil ikkje mellom store og små engelske bokstavar, skiljar med backslash som standard.
- `like_match_with`: Tilpassa skiljetegn, send `None` for å slå av skiljing, bruk `Fold::Ascii` for å folde engelske bokstavar.

`_` teljast etter Unicode-kodepunkt, eitt kinesisk teikn eller eitt emoji tek kvar eitt `_`. Skilje vurdert før jokertegn, slik at `ESCAPE '%'` samsvarar med eit bokstavleg prosentteikn. Ved behov for fullt Unicode-bokstavsfolding, skriv begge sider med små bokstavar først, deretter bruk `like_match`.

## Kompromiss

`LIKE` held berre posisjonen for tilbakefall ved det siste `%`, og tilbaketrekkinga går berre framover. Ved fast mønster aukar tida lineært med tekstlengda; i verste tilfalle ikkje over tekstlengd gonga med mønsterlengd. Bokstavlege delar i byrjinga handterast med eitt stykke samanlikning, medan kontinuerlege bokstavlege delar etter `%` (med skiljet store/små) lokaliserast med eitt teiknsøk.

Bytejokertegnliknar held òg berre posisjonen for det siste jokertegnet med variabel lengd, men tilbakefall kan gjenta samanlikninga av mønsteret sin ende. Lange mønster og gjentakande inndata aukar tida.

Begge er retta mot korte mønster og korte tekstar. Når same mønster skal brukast gjentatt på svært lang tekst, bør ein bruke omvendt indeks eller førekompilert regulært uttrykk.
