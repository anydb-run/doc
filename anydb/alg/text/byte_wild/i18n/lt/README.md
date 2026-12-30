# Baitų laukiamųjų ženklų atitikimas

Tiesiogiai atitinka bet kokią baitų seką, įskaitant nulinio ilgio seką ir negaliojančius UTF-8 simbolius, nereikia simbolių dekodavimo. Tinka raktų filtravimui, prieglobdžių taisyklėms ir SQL `LIKE` vertinimui. Atitikimas apima visą įvestį, o per visą procesą atmintis neskiriama.

## Baitų laukiamieji ženklai

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` skiria didžiąsias ir mažąsias raides. `*` atitinka bet kokį ilgį, o `?` – vieną baitą. `[a-z]` ir `[z-a]` reiškia tą patį intervalą, o pradžioje esantis `^` apverčia aibę. Nugarėlė ekranuoja kitą baitą, o neuždaryta kairė skliaustelė traktuojama kaip literalus.

## SQL `LIKE`

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % atitinka bet kokį skaičių simbolių, o _ atitinka vieną simbolį, o ne vieną baitą.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Didžiosios ir mažosios raidės sulenkiamos tik lotyniškam abėcliui.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' paverčia iš karto po save einantį procento ženklą literalu.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Šablonas negali baigtis ekranavimo simboliu.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: skiria didžiąsias ir mažąsias raides; pagal numatymą ekranavimui naudojama nugarėlė.
- `like_match_ci`: neskiria lotyniškų raidžių didžiųjų ir mažųjų; pagal numatymą ekranavimui naudojama nugarėlė.
- `like_match_with`: leidžia pasirinkti ekranavimo simbolį; perdavus `None` ekranavimas išjungiamas, o naudojant `Fold::Ascii` sulenkiamos lotyniškos raidės.

`_` skaičiuojamas pagal Unicode kodų taškus: vienas kinų hieroglifas arba vienas jaustukas užima vieną `_`. Ekranavimo patikra atliekama prieš laukiamųjų ženklų patikrą, todėl `ESCAPE '%'` gali atitikti literalų procento ženklą. Jei reikia visiško Unicode didžiųjų ir mažųjų raidžių sulenkimo, pirmiausia abi puses paverskite mažosiomis raidėmis, tada naudokite `like_match`.

## Kompromisai

`LIKE` išsaugo tik paskutinio `%` grįžimo vietą, o grįžimas vyksta tik pirmyn. Fiksuotam šablonui trukmė didėja tiesiškai teksto ilgiui, o blogiausiu atveju neviršija teksto ilgio, padauginto iš šablono ilgio. Pradžia, esanti literalūs, palyginama vienu pjūvio žingsniu, o po `%` esantys didžiąsias ir mažąsias raides skiriantys iš eigos eilė literalų surandami vienu simbolių paieškos žingsniu.

Baitų laukiamieji ženklai taip pat įsimena tik paskutinio kintamo ilgio laukiamojo ženklo vietą, tačiau grįžtant gali būti pakartotinai lyginama šablono pabaiga, todėl ilgas šablonas ir pasikartojanti įvestis didina trukmę.

Abu metodai skirti trumpiems šablonams ir trumpam tekstui. Jei tas pats šablonas turi būti kartotinai taikomas labai ilgam tekstui, geriau naudoti atvirkštinį indeksą arba iš anksto sukompiliuotą reguliariąją išraišką.
