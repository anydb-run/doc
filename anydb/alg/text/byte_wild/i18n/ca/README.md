# Coincidència amb comodins de bytes

Coincideix directament amb qualsevol cadena de bytes, inclosos els de longitud zero i els UTF-8 no vàlids, sense necessitat de decodificar caràcters. És adequat per filtrar claus, regles d'amfitllant i comparacions `LIKE` en SQL. La coincidència abasta tota la entrada i no assigna memòria en cap moment.

## Comodins de bytes

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` distingeix entre majúscules i minúscules. `*` coincideix amb qualsevol longitud, i `?` coincideix amb un byte. `[a-z]` i `[z-a]` representen el mateix interval; el `^` inicial inverteix el conjunt. La barra invertida escapa el byte següent, i un claudàtor esquerre sense tancar es tracta com a caràcter literal.

## LIKE en SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % coincideix amb qualsevol nombre de caràcters, mentre que _ coincideix amb un caràcter, no pas amb un byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Només converteix a minúscules les lletres angleses.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' converteix el signe de percentatge que el segueix immediatament en un literal.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // El patró no pot acabar amb un caràcter d'escapament.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: distingeix entre majúscules i minúscules i, per defecte, utilitza la barra invertida per escapar caràcters.
- `like_match_ci`: no distingeix entre majúscules i minúscules en lletres angleses i, per defecte, utilitza la barra invertida per escapar caràcters.
- `like_match_with`: permet personalitzar el caràcter d'escapament; passant `None` es desactiva l'escapament, i amb `Fold::Ascii` es converteixen a minúscules les lletres angleses.

`_` compta per punts de codi Unicode: un caràcter xinès o una icona emoticon ocupen cadascun un `_`. La detecció d'escapament es fa abans que la dels comodins, de manera que `ESCAPE '%'` pot coincidir amb un signe de percentatge literal. Per obtenir una conversió completa de majúscules a minúscules segons Unicode, primer convertiu tots dos extrems a minúscules i després utilitzeu `like_match`.

## Compromisos

`LIKE` només conserva la posició de retrocés del darrer `%`, i el retrocés només avança cap enrere. Quan el patró és fix, el temps d'execució creix linealment amb la longitud del text i, en el pitjor cas, no supera la longitud del text multiplicada per la longitud del patró. Els literals inicials es comparen mitjançant un únic tall, i els literals consecutius que segueixen un `%` i distingeixen entre majúscules i minúscules es localitzen mitjançant una única cerca de caràcters.

Els comodins de bytes també només registren la posició del darrer comodí de longitud variable, però el retrocés pot fer que es torni a comparar el sufix del patró; els patrons llargs i les entrades repetides augmenten el temps d'execució.

Ambdues opcions estan orientades a patrons i textos curts. Si cal aplicar repetidament el mateix patró a un text molt llarg, cal utilitzar un índex invertit o expressions regulars precompilades.
