# Codificación y decodificación binaria de números decimales

Convierte entre el formato numérico binario de PostgreSQL y los coeficientes decimales. Solo se leen y escriben los campos; el prefijo de longitud lo gestiona el llamador. Los coeficientes enteros habituales se agrupan directamente en la pila; la decodificación reutiliza la entrada y solo se construye una cadena decimal cuando se excede el rango de los enteros.

Este paquete gestiona `NUMERIC`. Las fechas, las horas y los intervalos los gestiona [pg_temporal_wire](../../../pg_temporal_wire) dentro del mismo espacio de trabajo. La conversión de tipos de base de datos y el mapeo de errores del protocolo quedan en `db/pg/proto`.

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

Al multiplicar el coeficiente por diez elevado a la potencia negativa de la escala se obtiene el valor real. `write_i128` acepta una escala no negativa; `write_coefficient` acepta una cadena de dígitos enteros decimales con signo opcional y también admite escalas negativas. `Special::write` escribe valores no numéricos o infinito positivo o negativo. Las escrituras se añaden al búfer existente; si los parámetros no son válidos, se conserva el contenido original.

`Numeric::decode` valida todos los datos y devuelve el coeficiente entero y la escala, un texto decimal preciso o un valor especial. La escala mostrada no supera los 16383; el peso es un entero corto con signo, y el número de grupos es un entero corto sin signo. Cualquier byte sobrante, grupo no válido o dígito distinto de cero que exceda la precisión mostrada genera un error.
