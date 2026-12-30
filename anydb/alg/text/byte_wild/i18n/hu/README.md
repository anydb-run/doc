# Bájtos helyettesítő karakterek illesztése

Közvetlenül illeszt tetszőleges bájtsorozatot, köztük nulla bájtot és érvénytelen UTF-8-tartalmat is, karakterdekódolás nélkül. Alkalmas kulcsszűrésre, gazdaszabályokra és SQL-ben a `LIKE`-vizsgálatra. Az illesztés a teljes bemenetre kiterjed, és végig nem foglal memóriát.

## Bájtos helyettesítő karakterek

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

A `glob_match` érzékeny a kis- és nagybetűkre. A `*` tetszőleges hosszúságú szöveget, a `?` egy bájtot illeszt. Az `[a-z]` és a `[z-a]` ugyanazt a tartományt jelöli; a halmaz elején álló `^` megfordítja a halmazt. A visszafélperes karakter a következő bájtot escape-li; a zárójelet nem záró bal szögletes zárójel szó szerint illeszkedik.

## SQL-ben a LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // A % tetszőleges számú karaktert, az _ pedig egy karaktert illeszt, nem egy bájtot.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Csak az angol betűk kis- és nagybetűit hajtja végre.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // Az ESCAPE '%' a közvetlenül utána álló százalékjelet szó szerinti karakterré alakítja.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // A minta nem végződhet escape karakterrel.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: kis- és nagybetűk közötti különbséget tesz, alapértelmezés szerint a visszafélperes karaktert használ escape-ként.
- `like_match_ci`: az angol betűk kis- és nagybetűje közötti különbséget nem tesz, alapértelmezés szerint a visszafélperes karaktert használ escape-ként.
- `like_match_with`: egyéni escape karaktert állít be; `None` átadásával kikapcsolja az escape-t, a `Fold::Ascii` pedig az angol betűket hajtja végre.

Az `_` Unicode-kódpontra számít: egy kanji vagy egy emoji egy-egy `_`-et foglal. Az escape-vizsgálat a helyettesítő karakterek előtt történik, ezért az `ESCAPE '%'` szó szerinti százalékjelet is illeszthet. Ha teljes Unicode-szintű kisbetűsítése szükséges, előbb alakítsuk át mindkét oldalt kisbetűre, majd használjuk a `like_match`-et.

## Kompromisszumok

A `LIKE` csak az utolsó `%` visszahúzási pozícióját őrzi meg; a visszahúzás csak előre halad. Fix minta esetén a futási idő a szöveg hosszával lineárisan nő, legfeljebb a szöveg és a minta hosszának szorzatáig. A kezdő szó szerinti részt egyetlen szelet-összehasonlítással, a `%` után következő, kis- és nagybetűérzékeny folyamatos szó szerinti részt pedig egyetlen karakterkereséssel helyezi el.

A bájtos helyettesítő karakterek szintén csak az utolsó változó hosszúságú helyettesítő karakter pozícióját jegyzik meg, de a visszahúzás során a minta utótagja többször is összehasonlítható; hosszú minta vagy ismétlődő bemenet esetén ez növeli a futási időt.

Mindkettő rövid mintákra és rövid szövegekre optimalizált. Ha ugyanazt a mintát hosszú szövegen kell újra meg újra illeszteni, fordított indexet vagy előre kompilált reguláris kifejezést kell alkalmazni.
