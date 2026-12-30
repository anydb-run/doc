# Matchning med byte-jokertecken

Matchar direkt valfri byte-sträng, inklusive noll bytes och ogiltig UTF-8, utan behov av teckenavkodning. Lämplig för nyckelfiltrering, värdregler och `LIKE`-bedömningar i SQL. Matchningen täcker hela indata och allokerar inget minne under processens gång.

## Byte-jokertecken

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` är skiftlägeskänsligt. `*` matchar valfri längd, `?` matchar en byte. `[a-z]` och `[z-a]` representerar samma intervall, och ett inledande `^` inverterar mängden. En backslash eskaperar nästa byte; en obalanserad vänster hakparentes matchas som ett tecken.

## SQL:s LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % matchar valfritt antal tecken, medan _ matchar ett tecken, inte en byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Endast skiftläget för engelska bokstäver slås ihop.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' omvandlar det efterföljande procenttecknet till ett bokstavligt tecken.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Mönstret får inte sluta med ett eskapetecken.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Skiftlägeskänsligt, använder som standard en backslash för escaping.
- `like_match_ci`: Inte skiftlägeskänsligt för engelska bokstäver, använder som standard en backslash för escaping.
- `like_match_with`: Användardefinierat eskapetecken; skicka `None` för att inaktivera escaping, eller `Fold::Ascii` för att slå ihop engelska bokstäver.

`_` räknas per Unicode-kodpunkt; ett kinesiskt tecken eller en emoji räknas som ett `_`. Escaping bedöms före jokertecken, så `ESCAPE '%'` kan matcha ett bokstavligt procenttecken. För fullständig Unicode-sammanslagning av skiftläge konverterar man båda ändarna till gemener först och använder sedan `like_match`.

## Avvägningar

`LIKE` behåller endast den sista tillbakagångspunkten för `%`, och tillbakagången flyttas endast bakåt. När mönstret är fast ökar körtiden linjärt med textens längd och överstiger i värsta fall inte textlängden multiplicerad med mönsterlängden. Inledande fasta tecken jämförs med en enda slice-operation, och efter `%` lokaliseras sammanhängande fasta tecken med en skiftlägeskänslig teckensökning.

Byte-jokertecken registrerar också endast positionen för det sista jokertecknet med variabel längd, men tillbakagången kan leda till upprepade jämförelser av mönstrets suffix, vilket ökar körtiden för långa mönster och upprepade indata.

Båda är anpassade för korta mönster och kort text. Om samma mönster behöver matchas upprepade gånger i en mycket lång text bör man istället använda ett omvänt index eller ett förkompilerat reguljärt uttryck.
