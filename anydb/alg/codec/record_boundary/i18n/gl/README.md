# Escaneo de límites de rexistros entre bloques

Localiza rexistros completos dentro de calquera fluxo de bytes partido. O escáner conserva o estado de inicio de campo, citas e escapadas, sen gardar a entrada nin asignar memoria. É axeitado para ler texto delimitado bloque a bloque ou para enviar rexistros codificados liña por liña.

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

`Scanner::csv` recibe sucesivamente o delimitador, o carácter de cita e o de escape. Só a cita ao comezo dun campo activa o modo de cita. Se o carácter de cita e o de escape son iguais, dúas citas consecutivas representan unha cita literal. Aínda que estes dous bytes pertenzan a bloques de datos diferentes, determínase correctamente. `Scanner::text` omite o byte que segue a un carácter de escape.

`feed` só recibe a parte que aínda non foi escaneada. A lonxitude devolta calcúlase desde o inicio do fragmento actual e inclúe o salto de liña final. Ao alcanzar un límite, o estado réstase automaticamente e o fragmento restante pode seguir pasándose. Devolver `None` indica que o bloque actual se esgotou; consérvese o estado para o bloque seguinte. Para descartar o rexistro actual, chámase a `reset`.

`split` toma directamente os rexistros do búfer completo, conservando os finais de liña e o último segmento sen salto de liña. Só delimita as fronteiras. Ao rematar a entrada, o parser de nivel superior decide se se aceptan citas incompletas e como se informan os erros dos campos.
