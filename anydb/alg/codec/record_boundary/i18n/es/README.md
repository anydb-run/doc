# Escaneo de límites de registros entre bloques

Localiza registros completos en cualquier flujo de bytes fragmentado. El escáner conserva el estado de inicio de campo, de comillas y de escape; no almacena la entrada ni asigna memoria. Es adecuado para leer texto delimitado bloque a bloque o para transmitir registros codificados línea a línea.

## Uso

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` recibe sucesivamente el delimitador, la comilla y el carácter de escape. Solo una comilla al inicio de un campo abre el modo de comillas. Si el carácter de comilla y el de escape son idénticos, dos comillas consecutivas representan una comilla literal. Esto se detecta correctamente incluso si ambos bytes pertenecen a bloques de datos distintos. `Scanner::text` omite el byte que sigue a un carácter de escape.

`feed` solo recibe la parte aún no escaneada. La longitud devuelta se calcula desde el inicio del fragmento actual e incluye el salto de línea final. Al alcanzar un límite, el estado se reinicia automáticamente y el fragmento restante puede seguir pasándose. Un valor `None` indica que el bloque actual se ha agotado; se conserva el estado y se pasa al siguiente bloque. Para descartar el registro actual, llame a `reset`.

`split` toma por referencia los registros en el búfer completo, conservando el final de línea y el último fragmento sin salto de línea. Solo divide en los límites. Si al final de la entrada se aceptan comillas incompletas y cómo se informan los errores de campo, lo decide el analizador de nivel superior.
