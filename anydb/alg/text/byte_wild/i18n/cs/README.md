# Shoda zástupných znaků pro bajty

Přímo shoduje libovolný bajtový řetězec včetně nulového řetězce a neplatných UTF-8, bez potřeby dekódování znaků. Vhodné pro filtrování klíčů, pravidla pro hostitele a podmínky `LIKE` v SQL. Shoda pokrývá celý vstup a během celého procesu nealokuje paměť.

## Zástupné znaky pro bajty

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` rozlišuje velká a malá písmena. `*` shoduje libovolnou délku, `?` shoduje jeden bajt. `[a-z]` a `[z-a]` označují stejný interval; počáteční `^` neguje množinu. Zpětné lomítko escapuje následující bajt; neuzavřená levá hranatá závorka se shoduje doslovně.

## LIKE v SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % shoduje libovolný počet znaků, _ shoduje jeden znak, nikoli jeden bajt.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Skládá pouze velikost písmen anglické abecedy.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' převede procento, které následuje hned za ním, na doslovný znak.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Vzor nemůže končit escapovacím znakem.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: rozlišuje velká a malá písmena, ve výchozím nastavení escapuje zpětným lomítkem.
- `like_match_ci`: nerozlišuje velikost písmen anglické abecedy, ve výchozím nastavení escapuje zpětným lomítkem.
- `like_match_with`: vlastní escapovací znak; předáním `None` vypnete escapování, pomocí `Fold::Ascii` skládáte anglická písmena.

`_` počítá podle bodů Unicode; jeden čínský znak nebo jeden emoji zabírá jeden `_`. Escapování se vyhodnocuje před zástupnými znaky, takže `ESCAPE '%'` dokáže shodovat doslovné procento. Pokud potřebujete úplné skládání velikosti písmen Unicode, převeďte nejprve obě strany na malá písmena a poté použijte `like_match`.

## Kompromisy

`LIKE` uchovává pouze pozici zpětného kroku posledního `%` a zpětný krok postupuje pouze vzad. Při pevném vzoru roste doba zpracování lineárně s délkou textu, v nejhorším případě nepřesáhne délku textu krát délku vzoru. Úvodní literál se porovná jedním porovnáním řezu, souvislé literály rozlišující velikost písmen za `%` se lokalizují jedním vyhledáním znaku.

Zástupné znaky pro bajty rovněž zaznamenávají pouze pozici posledního zástupného znaku proměnné délky, zpětný krok však může opakovaně porovnávat příponu vzoru; dlouhé vzory a opakovaný vstup zvyšují dobu zpracování.

Obě jsou určeny pro krátké vzory a krátké texty. Pokud se má stejný vzor opakovaně shodovat na velmi dlouhém textu, je třeba použít invertovaný index nebo předkompilovaný regulární výraz.
