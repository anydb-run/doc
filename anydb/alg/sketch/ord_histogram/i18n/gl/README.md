# Histograma de claves ordenadas

`ord_histogram` procesa claves ordenables. Nunha única ordenación obtén a frecuencia de cada clave, a súa posición orixinal e o coeficiente de correlación entre a orde das claves e a orde posicional, e permite construír histogramas con distintos números de intervalos. É axeitado para secuencias de bytes, enteiros e claves compostas.

## Uso

As claves idénticas sempre se sitúan no mesmo intervalo. Aínda que un pico de frecuencia atravesa a posición obxectivo dun intervalo, a súa frecuencia consérvase por completo.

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

## Métodos de estimación

- `Ranked::new` ordena as claves e, para as que están a iguala, calcula a clasificación media. Comprime as frecuencias no mesmo búfer e acumula a covarianza por grupos. Para mostras baleiras e constantes, o coeficiente de correlación establécese por convención en un.
- `histogram` axusta o obxectivo segundo o número de liñas restantes e o número de intervalos, garantindo que cada intervalo conteña polo menos unha clave distinta. En cada intervalo rexístranse as claves e frecuencias dos extremos, o número acumulado de liñas e a cantidade de valores distintos dentro do intervalo.
- `selectivity_eq` localiza o intervalo mediante busca binaria. As frecuencias nos extremos do intervalo son precisas; nos espazos entre intervalos devólvese cero. Para as demais claves dun intervalo úsase a frecuencia media calculada tras eliminar os dous extremos, o que pode sobreestimar claves que non existen.
- `selectivity_range` distingue intervalos abertos e pechados mediante `Bound` e resólvese con dúas buscas binarias. Os intervalos completos e os extremos coñecidos calcúlanse segundo o número real de liñas. Cando as claves só dispoñen de orde, non se pode inferir a distancia dentro dun intervalo; cando hai un único límite descoñecido, emprégase a clasificación media interna, e cando dous límites distintos pertencen ao mesmo intervalo, estímase segundo a lonxitude esperada nunha distribución uniforme. Nos intervalos asimétricos ou estreitos convén aumentar o número de intervalos ou conservar as contaxes precisas.

## Memoria e complexidade

Ordenar a mostra consome O(n log n); despois da ordenación, a asignación aos intervalos é lineal respecto do número de claves distintas. O histograma só copia as claves dos límites, e as consultas consomen O(log b), onde b é o número de intervalos. `into_counts` transfire o búfer de ordenación. `retain_frequent` primeiro selecciona e despois ordena, conservando o prefixo segundo unha orde decrecente de frecuencia e, para frecuencias iguais, unha orde crecente das claves. Ambos conservan a capacidade orixinal; cando se manteñan durante moito tempo resultados pequenos, a capacidade pode reducirse segundo as necesidades.

## Frecuencias xa agregadas

Cando xa se dispón de frecuencias de enteiros positivos estritamente crecentes por clave, pódese construír directamente o histograma con `Histogram::from_counts`. O tempo de execución medra linealmente co número de claves distintas e non expande os datos segundo os pesos. Se as claves están desordenadas, se hai claves repetidas, pesos nulos ou un desbordamento da contaxe total, devólvese `None`.

`compact_counts` fusiona in situ os pesos das claves adxacentes na clave máxima do grupo, o que resulta axeitado para limitar o espazo ocupado polas estatísticas de rango restrinxido. Cando a capacidade é superior a un, conservanse a clave mínima e a máxima, e o peso total permanece inalterado. O valor devolvido é o erro máximo acumulado nas liñas introducido por esa fusión. En operacións de compresión múltiples, cúmpre acumular o límite superior do erro. Os pesos resultantes da compresión non poden empregarse como frecuencias precisas de claves individuais.
