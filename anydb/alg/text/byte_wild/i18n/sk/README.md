# Porovnávanie zástupných znakov pre bajty

Porovnáva priamo ľubovoľný reťazec bajtov vrátane nulového bajtu a neplatného UTF-8, bez potreby dekódovania znakov. Vhodné pre filtrovanie kľúčov, pravidlá hostiteľov a podmienky `LIKE` v SQL. Porovnanie pokrýva celý vstup a počas celého procesu neprideluje pamäť.

## Zástupné znaky pre bajty

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` rozlišuje veľkosť písmen. `*` zodpovedá ľubovoľnej dĺžke, `?` zodpovedá jednému bajtu. `[a-z]` a `[z-a]` označujú rovnaký rozsah; úvodné `^` neguje množinu. Spätné lomítko eskapuje nasledujúci bajt; neuzatvorená ľavá hranatá zátvorka sa porovnáva doslovne.

## LIKE v SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % zodpovedá ľubovoľnému počtu znakov, zatiaľ čo `_` zodpovedá jednému znaku, nie jednému bajtu.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Zlučuje iba veľkosť písmen anglickej abecedy.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // `ESCAPE '%'` premení hneď nasledujúce percento na doslovný znak.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Vzorec nesmie končiť eskapovacím znakom.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: rozlišuje veľkosť písmen, predvolene eskapuje spätným lomítkom.
- `like_match_ci`: nerozlišuje veľkosť písmen anglickej abecedy, predvolene eskapuje spätným lomítkom.
- `like_match_with`: prispôsobenie eskapovacieho znaku; odovzdaním `None` sa eskapovanie vypne, pomocou `Fold::Ascii` sa zlučujú anglické písmena.

`_` počíta znaky podľa kódových bodov Unicode; jeden čínsky znak aj jeden emotikon predstavujú jeden `_`. Eskapovanie sa posudzuje pred zástupnými znakmi, takže `ESCAPE '%'` dokáže zodpovedať doslovnému percentu. Ak je potrebné úplné zlučovanie veľkých a malých písmen Unicode, najprv oboje konce prevedte na malé písmená a potom použite `like_match`.

## Kompromisy

`LIKE` si ponecháva iba pozíciu spätného kroku pre posledné `%`; spätný krok sa posúva iba smerom dozadu. Pri pevnom vzore rastie čas spracovania lineárne s dĺžkou textu a v najhoršom prípade neprekročí súčin dĺžky textu a dĺžky vzoru. Úvodné doslovné znaky sa porovnajú jediným rezom reťazca a súvislé doslovné znaky za `%`, ktoré rozlišujú veľkosť písmen, sa lokalizujú jedným vyhľadávaním znakov.

Zástupné znaky pre bajty si rovnako zaznamenávajú iba pozíciu posledného zástupného znaku s variabilnou dĺžkou, no spätný krok môže opakovane porovnávať príponu vzoru; dlhý vzor a opakujúci sa vstup zvyšujú čas spracovania.

Obe metódy sú určené pre krátke vzory a krátky text. Ak treba ten istý vzor opakovane porovnávať s veľmi dlhým textom, namiesto nich sa má použiť invertný index alebo vopred skompilovaný regulárny výraz.
