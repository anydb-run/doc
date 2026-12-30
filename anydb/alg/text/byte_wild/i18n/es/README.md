# Coincidencia con comodines de bytes

Coincide directamente con cualquier cadena de bytes, incluidos los de longitud cero y los UTF-8 no válidos, sin necesidad de decodificar caracteres. Es adecuado para filtrar claves, reglas de host y evaluaciones `LIKE` en SQL. La coincidencia abarca toda la entrada y no asigna memoria en ningún momento.

## Comodines de bytes

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` distingue entre mayúsculas y minúsculas. `*` coincide con cualquier longitud, mientras que `?` coincide con un solo byte. `[a-z]` y `[z-a]` representan el mismo rango, y el `^` inicial invierte el conjunto. La barra invertida escapa el byte siguiente; un corchete izquierdo sin cerrar se interpreta como un carácter literal.

## LIKE en SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % coincide con cualquier número de caracteres, mientras que _ coincide con un carácter, no con un byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Solo normaliza las mayúsculas y minúsculas de las letras inglesas.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' convierte el signo de porcentaje que le sigue en un literal.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // El patrón no puede terminar con un carácter de escape.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: distingue entre mayúsculas y minúsculas y utiliza la barra invertida como carácter de escape por defecto.
- `like_match_ci`: no distingue entre mayúsculas y minúsculas de las letras inglesas y utiliza la barra invertida como carácter de escape por defecto.
- `like_match_with`: permite personalizar el carácter de escape. Pasando `None` se desactiva el escape, y con `Fold::Ascii` se normalizan las letras inglesas.

`_` cuenta por puntos de código Unicode: un carácter chino o una expresión facial ocupan un `_`. La comprobación de escapes se realiza antes que la de los comodines, por lo que `ESCAPE '%'` puede coincidir con un signo de porcentaje literal. Para una normalización completa de mayúsculas y minúsculas según Unicode, convierta ambos extremos a minúsculas y utilice `like_match`.

## Consideraciones

`LIKE` solo conserva la posición de retroceso del último `%`, y el retroceso solo avanza hacia atrás. Cuando el patrón es fijo, el tiempo de ejecución crece linealmente con la longitud del texto y, en el peor de los casos, no supera el producto de la longitud del texto por la del patrón. Los prefijos literales se comparan mediante un único slice, y los literales consecutivos que siguen a un `%` y distinguen mayúsculas y minúsculas se localizan mediante una única búsqueda de caracteres.

Los comodines de bytes también registran únicamente la posición del último comodín de longitud variable, pero el retroceso puede provocar comparaciones repetidas del sufijo del patrón, lo que incrementa el tiempo de ejecución cuando el patrón es largo o la entrada contiene repeticiones.

Ambos están orientados a patrones y textos cortos. Si se necesita aplicar repetidamente el mismo patrón a un texto muy largo, se debe recurrir a un índice invertido o a expresiones regulares precompiladas.
