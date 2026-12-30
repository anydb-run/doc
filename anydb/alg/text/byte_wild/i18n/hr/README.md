# Podudaranje bajtnih zamjenskih znakova

Izravno podudara bilo koji niz bajtova, uključujući niz bajtova nulte duljine i nevaljane UTF-8, bez potrebe za dekodiranjem znakova. Pogodno za filtriranje ključeva, pravila za računala i provjere `LIKE` u SQL-u. Podudaranje obuhvaća cijeli ulazni niz, a tijekom postupka se ne dodjeljuje nikakva memorija.

## Bajtni zamjenski znakovi

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` razlikuje velika i mala slova. `*` podudara bilo koju duljinu, a `?` podudara jedan bajt. `[a-z]` i `[z-a]` označavaju isti raspon, dok `^` na početku negira skup. Znak backslash eskapira sljedeći bajt, a nezatvorena lijeva uglasta zagrada podudara se doslovno.

## SQL-ov LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % podudara proizvoljan broj znakova, dok _ podudara jedan znak, a ne jedan bajt.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Sklapa se samo velika i mala slova engleske abecede.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' pretvara postotni znak koji slijedi odmah nakon njega u doslovni znak.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Obrazac ne smije završavati eskapiranim znakom.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: razlikuje velika i mala slova; zadanom eskapira se znakom backslash.
- `like_match_ci`: ne razlikuje velika i mala slova engleske abecede; zadanom eskapira se znakom backslash.
- `like_match_with`: prilagodljiv eskapirajući znak; proslijedite `None` za isključivanje eskapiranja ili `Fold::Ascii` za sklapanje engleskih slova.

`_` računa se prema Unicodeovim kodnim točkama; jedan kanji ili jedan emoji zauzimaju po jedan `_`. Provjera eskapiranja provodi se prije zamjenskih znakova, pa `ESCAPE '%'` može podudariti doslovni postotni znak. Za potpuno Unicodeovo sklapanje velikih i malih slova, najprije pretvorite oba kraja u mala slova, a zatim upotrijebite `like_match`.

## Kompromisi

`LIKE` zadržava samo položaj povratnog koraka za posljednji `%`, a povlačenje se uvijek pomiče naprijed. Kada je obrazac fiksan, vrijeme izvođenja linearno raste s duljinom teksta, a u najgorem slučaju ne prelazi umnožak duljine teksta i duljine obrasca. Doslovni dio na početku uspoređuje se jednom pomoću reza, dok se nakon `%` uzastopni doslovni dijelovi, ovisno o razlikovanju velikih i malih slova, pronalaze jednom pretragom znakova.

Bajtni zamjenski znakovi također bilježe samo položaj posljednjeg zamjenskog znaka promjenjive duljine, ali povlačenje može dovesti do ponovljene usporedbe nastavka obrasca, čime dugi obrasci i ponavljani ulazi povećavaju vrijeme izvođenja.

Oba su pristupa namijenjena kratkim obrascima i kratkim tekstovima. Ako isti obrazac treba višestruko podudarati s vrlo dugim tekstom, treba upotrijebiti invertni indeks ili unaprijed kompilirani regularni izraz.
