# Codificación e decodificación binaria de números decimais

Converte entre o formato numérico binario de PostgreSQL e os coeficientes decimais. Só se len e escriben os campos; o prefixo de lonxitude trátao o chamador. Os coeficientes enteiros habituais agrúpanse directamente na pila; a decodificación toma prestada a entrada e só se constrúe unha cadea decimal cando se sae do rango dos enteiros.

Este paquete ocúpase de `NUMERIC`. As datas, as horas e os intervalos trátaos [pg_temporal_wire](../../../pg_temporal_wire), do mesmo espazo de traballo. A conversión de tipos da base de datos e o mapeo de erros do protocolo quedan en `db/pg/proto`.

## Uso

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

O coeficiente multiplicado por dez elevado á potencia negativa da escala dá o valor real. `write_i128` acepta unha escala non negativa; `write_coefficient` acepta unha cadea de enteiros decimais cun signo positivo ou negativo opcional, e tamén admite escalas negativas. `Special::write` escribeNaN ou infinito positivo ou negativo. As escrituras engádense ao búfer existente; se os parámetros non son válidos, consérvase o contido orixinal.

`Numeric::decode` valida todos os datos e devolve o coeficiente enteiro e a escala, o texto decimal exacto ou un valor especial. A escala mostrada é como máximo 16383, a ponderación é un enteiro curto con signo e o número de grupos é un enteiro curto sen signo. Os bytes sobrantes, os grupos non válidos e os díxitos distintos de cero que excedan a precisión mostrada xeran un erro.
