# Histograma de claves ordenadas

`ord_histogram` procesa claves ordenables. Una única ordenación obtiene la frecuencia de cada clave, su posición original y el coeficiente de correlación entre clave y orden, y permite crear histogramas con distintos números de cubetas. Es adecuado para cadenas de bytes, enteros y claves compuestas.

## Uso

Las claves idénticas siempre se sitúan en la misma cubeta. Incluso si un punto crítico sobrepasa la posición objetivo de la distribución en cubetas, su frecuencia se conserva por completo.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Método de estimación

- `Ranked::new` ordena por clave y, para claves empatadas, toma el rango promedio. Comprime las frecuencias en el mismo búfer y acumula la covarianza por grupos. El coeficiente de correlación de muestras vacías y constantes se establece en uno por convención.
- `histogram` ajusta el objetivo según el número de filas restantes y el número de cubetas, de modo que cada cubeta conserve al menos una clave distinta. Cada cubeta registra las claves y frecuencias de ambos extremos, el número acumulado de filas y el número de valores distintos dentro de la cubeta.
- `selectivity_eq` localiza la cubeta mediante búsqueda binaria. Las frecuencias en los extremos de la cubeta son exactas y los huecos entre cubetas devuelven cero. Para las demás claves dentro de la cubeta se usa la frecuencia promedio tras excluir los dos extremos, lo que puede sobrestimar claves inexistentes.
- `selectivity_range` distingue intervalos cerrados y abiertos mediante `Bound` y dos búsquedas binarias bastan para resolverlo. Las cubetas completas y los extremos conocidos se calculan según el número real de filas. Cuando las claves solo tienen un orden, no se puede inferir la distancia dentro de una cubeta; un único límite desconocido toma el rango medio interno, y si dos límites distintos caen en la misma cubeta, se estima el intervalo esperado asumiendo posiciones uniformes. En intervalos sesgados o estrechos conviene aumentar el número de cubetas o conservar los recuentos exactos.

## Memoria y complejidad

La ordenación de la muestra tarda O(n log n) y, una vez ordenada, la distribución en cubetas es lineal respecto al número de claves distintas. El histograma solo copia las claves de los extremos, por lo que las consultas tardan O(log b), donde b es el número de cubetas. `into_counts` transfiere el búfer de ordenación. `retain_frequent` primero selecciona y luego ordena, conservando el prefijo en orden descendente de frecuencia y, para igual frecuencia, en orden ascendente de clave. Ambas operaciones conservan la capacidad original; si se mantienen resultados pequeños durante mucho tiempo, puede reducirse la capacidad según sea necesario.

## Frecuencias ya agregadas

Cuando ya se disponen de frecuencias de enteros positivos estrictamente crecientes por clave, se puede construir el histograma directamente con `Histogram::from_counts`. El tiempo de ejecución crece linealmente con el número de claves distintas y no expande los datos según el peso. Un orden incorrecto, claves duplicadas, pesos nulos o un desbordamiento del total devuelven `None`.

`compact_counts` fusiona in situ los pesos de claves adyacentes en la clave máxima del grupo, lo que resulta adecuado para limitar el almacenamiento de estadísticas en un rango determinado. Cuando la capacidad es superior a uno, se conservan las claves mínima y máxima y el peso total no cambia. El valor devuelto es el error máximo en el recuento acumulado de filas introducido por esa fusión. Si se realizan varias compresiones, es necesario acumular el límite superior del error. Los pesos tras la compresión no pueden usarse como frecuencia exacta de una sola clave.
