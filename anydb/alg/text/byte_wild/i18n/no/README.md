# Matchning med byte-jokere

Matcher direkte mot god vilkårlig byte-secvenser, inkludert nullbyte og ugyldig UTF-8, uten å kreve tegnavkoding. Egner seg for nøkkelfiltrering, vertregler og `LIKE`-vurderinger i SQL. Matchningen dekker hele inndataen og foregår uten minnetildeling.

## Byte-jokere

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` er skillefølsomt. `*` matcher god vilkårlig lengde, mens `?` matcher én byte. `[a-z]` og `[z-a]` uttrykker samme intervall, og et innledende `^` inverterer mengden. Backslash eskaper den neste byteen; en ubalansert venstreklemme behandles som et bokstavelig tegn.

## LIKE i SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % matcher null eller flere tegn, mens _ matcher ett tegn, ikke én byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Bare engelske bokstaver slås sammen uansett stor-/småskrift.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' omgjør det umiddelbart påfølgende prosenttegn til et bokstavelig tegn.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Mønsteret kan ikke slutte med et eskapertegn.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: skillefølsomt, bruker backslash som standard-eskapertegn.
- `like_match_ci`: ikke skillefølsomt for engelske bokstaver, bruker backslash som standard-eskapertegn.
- `like_match_with`: tilpasset eskapertegn. Send `None` for å deaktivere escaping, eller bruk `Fold::Ascii` for å slå sammen engelske bokstaver.

`_` telles per Unicode-kodepunkt; et kinesisk tegn og en emoji teller hver som ett `_`. Eskapering vurderes før jokere, slik at `ESCAPE '%'` kan matche et bokstavelig prosenttegn. Når full Unicode-sammenligning av stor-/småskrift kreves, konverteres begge sider til småbokstaver først, og deretter brukes `like_match`.

## Avveining

`LIKE` beholder bare posisjonen til den siste `%`-jokeren for tilbakesporing, og tilbakesporingen går kun bakover. Når mønsteret er fast, øker kjøretiden lineært med tekstlengden og overstiger i verste fall ikke produktet av tekstlengde og mønstrelengde. Innledende bokstavelige sekvenser sammenlignes med én slice-operasjon, mens sammenhengende skillefølsomme bokstavelige sekvenser etter `%` lokaliseres med én enkelt tekstsøkning.

Byte-jokere registrerer på samme måte bare posisjonen til den siste jokeren med variabel lengde, men tilbakesporingen kan føre til gjentatte sammenligninger av mønstrets suffiks. Lange mønstre og gjentatte inndata øker derfor kjøretiden.

Begge metodene er tilpasset korte mønstre og kort tekst. Hvis det samme mønsteret skal matche gjentatte ganger i svært lang tekst, bør man i stedet bruke en omvendt indeks eller forhåndskompilerte regulære uttrykk.
