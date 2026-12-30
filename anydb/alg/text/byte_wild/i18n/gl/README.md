# Coincidencia con comodines de bytes

Coincide directamente con calquera cadea de bytes, incluídos os de lonxitude cero e os UTF-8 inválidos, sen necesidade de decodificar caracteres. É axeitada para filtrar claves, regras de host e comprobacións `LIKE` en SQL. A coincidencia abrangue toda a entrada sen asignar memoria durante todo o proceso.

## Comodines de bytes

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` distingue entre maiúsculas e minúsculas. `*` coincide con calquera lonxitude, mentres que `?` coincide cun byte. `[a-z]` e `[z-a]` representan o mesmo intervalo, e o `^` inicial nega o conxunto. A barra invertida escapa o byte seguinte; un corchete esquerdo sen pechar considérase un carácter literal.

## LIKE en SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % coincide con calquera número de caracteres, mentres que _ coincide cun carácter, non cun byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Só se normalizan as letras latinas entre maiúsculas e minúsculas.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' converte o símbolo de porcentaxe que o segue nun carácter literal.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // O patrón non pode rematar cun carácter de escape.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: distingue entre maiúsculas e minúsculas e, por defecto, usa a barra invertida para escapar.
- `like_match_ci`: non distingue entre maiúsculas e minúsculas nas letras latinas e, por defecto, usa a barra invertida para escapar.
- `like_match_with`: permite personalizar o carácter de escape; pásase `None` para desactivar o escape ou `Fold::Ascii` para normalizar as letras latinas.

`_` conta por puntos de código Unicode: un carácter chinés ou unha emoticona ocupan un `_`. A comprobación do escape realízase antes que a dos comodines, polo que `ESCAPE '%'` pode coincidir cun símbolo de porcentaxe literal. Para realizar unha normalización completa de maiúsculas e minúsculas segundo Unicode, convén converter primeiro ambos os extremos a minúsculas e despois usar `like_match`.

## Compromisos

`LIKE` só conserva a posición de retroceso do último `%`, e o retroceso só avanza cara atrás. Cando o patrón é fixo, o tempo de execución medra linealmente coa lonxitude do texto e, no peor dos casos, non supera a lonxitude do texto multiplicada pola do patrón. Os fragmentos literais iniciais compáranse cunha única operación de subreixa, mentres que os fragmentos literais consecutivos posteriores a `%` que requiren distinción entre maiúsculas e minúsculas localízanse cunha única busca de caracteres.

Os comodines de bytes tamén rexistran unicamente a posición do último comodín de lonxitude variable, pero o retroceso pode obrigar a comparar repetidamente o sufixo do patrón, o que incrementa o tempo de execución cando o patrón é longo ou a entrada se repite.

Ambos están orientados a patróns e textos curtos. Se se debe aplicar repetidamente o mesmo patrón a un texto moi longo, cómpre empregar un índice invertido ou expresións regulares precompiladas.
