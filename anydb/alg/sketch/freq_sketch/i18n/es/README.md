# Estimación de frecuencia en flujos

`freq_sketch` estima el número de apariciones de claves de bytes usando un espacio fijo. No requiere almacenar las claves originales, permite registrar recuentos de forma incremental y fusionar fragmentos diferentes con la misma configuración.

## Uso

Ejemplo para contar las apariciones del mismo producto en dos fragmentos.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Selección de parámetros

- `Sketch<W, D>` consta de D filas, cada una con W contadores sin signo, y ocupa 4 × W × D bytes de espacio para los contadores. El ancho de fila debe ser una potencia de dos mayor que uno, y el número de filas debe ser positivo. La suma de los índices de todas las filas no puede exceder los 64 bits; las dimensiones se verifican en tiempo de compilación.
- `add` y `estimate` calculan un único hash para la clave. Cada fila selecciona una ranura mediante un segmento de bits disjunto, y la consulta devuelve el contador mínimo de todas las filas. Las colisiones de hash pueden inflar el resultado. Con un número fijo de filas, aumentar el ancho de fila suele reducir las colisiones.
- `add_hash` y `estimate_hash` reutilizan un hash uniforme ya calculado. Los números secuenciales no pueden usarse directamente como hash. Todos los fragmentos, consultas y actualizaciones deben emplear la misma codificación, el mismo algoritmo de hash y la misma semilla.
- `merge` acumula por ranura, de modo que los pesos de la misma clave en distintos fragmentos se suman. Las fusiones duplicadas provocarán recuentos repetidos. Cuando una ranura alcanza `u32::MAX`, deja de incrementarse, por lo que las frecuencias superiores a ese valor pueden subestimarse. `total` acumula de forma independiente el peso total y, al alcanzar `u64::MAX`, deja de incrementarse.

Las actualizaciones y las consultas acceden a D ranuras cada una, mientras que la fusión recorre toda la tabla de contadores.

## Guardado y restauración

`write` añade al búfer de bytes el peso total, el ancho de los contadores y el número de grupos. Cada ocho ranuras se representan con un byte que indica las posiciones no nulas; solo se escriben los valores distintos de cero y toda la tabla se codifica en formato little-endian usando entre uno y cuatro bytes, según el valor máximo.

`read` lee una instantánea completa y comprueba su longitud y el peso de cada fila. Cuando los contadores se saturan, la suma de las filas puede ser inferior al peso total. El llamador debe registrar los límites de las instantáneas y mantener coherentes el número de filas, el ancho de fila, la codificación de claves y el algoritmo de hash. Tras la restauración, es posible seguir actualizando y fusionando.
