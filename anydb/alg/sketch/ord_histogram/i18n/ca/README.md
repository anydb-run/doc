# Histograma de claus ordenades

`ord_histogram` processa claus ordenables. Amb una única ordenació s'obté la freqüència de cada clau, la seva posició original i el coeficient de correlació entre l'ordre de les claus i la seva posició, i es pot crear un histograma amb diferents nombres de galledes. És adequat per a seqüències de bytes, enters i claus compostes.

## Ús

Les claus idèntiques sempre es troben a la mateixa galleda. Fins i tot si una clau popular creua la posició objectiu d'una galleda, la seva freqüència es conserva íntegrament.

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

## Mètodes d'estimació

- `Ranked::new` ordena per claus; per a claus idèntiques, pren la mitjana dels rangs. Comprimeix les freqüències dins del mateix búfer i acumula la covariància per grups. Per convenció, el coeficient de correlació és u per a mostres buides i constants.
- `histogram` ajusta l'objectiu segons el nombre de files restants i el nombre de galledes, de manera que cada galleda conservi almenys una clau diferent. Per a cada galleda es registren les claus dels dos extrems amb les seves freqüències, el nombre acumulat de files i el nombre de valors diferents dins de la galleda.
- `selectivity_eq` localitza les galledes mitjançant cerca binària. Les freqüències dels extrems de les galledes són exactes; els espais entre galledes retornen zero. Per a les altres claus dins d'una galleda s'utilitza la freqüència mitjana calculada sense els dos extrems, cosa que pot sobreestimar claus que no hi són.
- `selectivity_range` distingeix intervals tancats i oberts mitjançant `Bound` i es pot resoldre amb dues cerques binàries. Les galledes completes i els extrems coneguts es calculen segons el nombre real de files. Quan les claus només tenen ordre, no es poden inferir les distàncies dins de les galledes; si hi ha un únic límit desconegut, s'utilitza el rang mitjà intern, i si dos límits diferents es troben a la mateixa galleda, s'estima l'extensió esperada suposant una distribució uniforme. En cas d'asimetria o d'interval estret, cal augmentar el nombre de galledes o conservar els recomptes exactes.

## Memòria i complexitat

Ordenar la mostra requereix O(n log n); després de l'ordenació, les galledes es distribueixen linealment segons el nombre de claus diferents. L'histograma només copia les claus dels límits, de manera que les consultes requereixen O(log b), on b és el nombre de galledes. `into_counts` transmet el búfer d'ordenació. `retain_frequent` primer selecciona i després ordena, i conserva el prefix segons una ordre decreixent de freqüència i, per a freqüències iguals, creixent de claus. Tots dos conserven la capacitat original; si es manté durant molt de temps un resultat petit, es pot reduir la capacitat segons calgui.

## Freqüències ja agregades

Quan ja es disposa de freqüències d'enters positius associades a claus estrictament creixents, es pot construir directament l'histograma amb `Histogram::from_counts`. El temps d'execució creix linealment amb el nombre de claus diferents i no s'expandeix segons el pes. Si les claus no estan ordenades, es repeteixen, tenen pes zero o el total desborda, es retorna `None`.

`compact_counts` fusiona in situ els pesos de les claus adjacents dins de la clau màxima del grup, cosa que resulta adequada per a emmagatzematge amb estadístiques de rang limitat. Quan la capacitat és superior a u, es conserven les claus mínima i màxima i el pes total no varia. El valor retornat és l'error màxim acumulat en el nombre de files introduït per aquesta fusió. En realitzar diverses compressions, cal acumular el límit superior de l'error. Els pesos resultants de la compressió no es poden utilitzar com a freqüències exactes de claus individuals.
