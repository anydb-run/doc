# Ujemanje z bajtnimi divjimi znaki

Neposredno ujema poljubne bajtne nize, vključno z nič bajti in neveljavno kodo UTF-8, brez dekodiranja znakov. Primerno za filtriranje ključev, pravila za gostitelje in presojo `LIKE` v SQL-ju. Ujemanje zajame celoten vhod, pri čemer se ves čas ne prireja pomnilnika.

## Bajtni divji znaki

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` razlikuje med velikimi in malimi črkami. `*` ujema poljubno dolžino, `?` pa en bajt. `[a-z]` in `[z-a]` pomenita isti razpon, začetni `^` pa zbirko zanika. Naklon obrne naslednji bajt; nezapravljen levi oklepaj se ujema kot literalni znak.

## SQL-jev LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % ujema poljubno število znakov, _ pa en znak in ne en bajt.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Zamenja se le velikost angleških črk.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' pretvori takoj za njim stoječi odstotek v literalni znak.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Vzorec se ne sme končati z escapirnim znakom.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: razlikuje med velikimi in malimi črkami, privzeto uporablja naklon za escapiranje.
- `like_match_ci`: ne razlikuje med velikimi in malimi angleškimi črkami, privzeto uporablja naklon za escapiranje.
- `like_match_with`: lastni escapirni znak; z `None` escapiranje izklopite, s `Fold::Ascii` pa zamenjate angleške črke.

`_` šteje po kodnih točkah Unicode: en kitajski znak ali en emoji zavzame po en `_`. Escapiranje se presodi pred divjimi znaki, zato lahko `ESCAPE '%'` ujame literalni odstotek. Za popolno zamenjavo velikosti črk Unicode najprej obe strani pretvorite v male črke, nato pa uporabite `like_match`.

## Kompromisi

`LIKE` ohrani le nazadnjo pozicijo za vračanje zadnjega `%`, vračanje pa napreduje samo v smeri naprej. Pri fiksnem vzorcu čas izvajanja linearno narašča z dolžino besedila in v najslabšem primeru ne preseže produkta dolžine besedila in dolžine vzorca. Literale na začetku primerja z enim rezom, zaporedne literale za `%`, pri katerih se razlikuje med velikimi in malimi črkami, pa locira z enim iskanjem znakov.

Tudi bajtni divji znaki beležijo le pozicijo zadnjega divjega znaka spremenljive dolžine, vendar lahko vračanje večkrat primerja končico vzorca, zato daljši vzorci in ponavljajoči se vhodi podaljšajo čas izvajanja.

Oba pristopa sta namenjena kratkim vzorcem in kratkim besedilom. Če je treba isti vzorec večkrat ujemati po zelo dolgem besedilu, je treba uporabiti invertni indeks ali vnaprej sestavljene regularne izraze.
