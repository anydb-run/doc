# Estimación de frecuencia en fluxo

`freq_sketch` estima o número de aparicións de claves de bytes cun espazo fixo. Non require gardar as claves orixinais, admita escribir o número de repetición nunha soa pasada e tamén permite fusionar particións distintas coa mesma configuración.

## Uso

O exemplo conta o número de aparicións dun mesmo produto en dúas particións.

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

- `Sketch<W, D>` componse de D filas, cada unha con W contadores sen signo, e ocupa 4 × W × D bytes de espazo de contaxe. A anchura das filas debe ser unha potencia de dous maior que un, e o número de filas debe ser positivo. A suma de todos os índices de fila non pode exceder os 64 bits; as dimensións compróbanse en tempo de compilación.
- `add` e `estimate` calculan o hash da clave unha soa vez. Cada fila escolla unha ranura mediante segmentos de bits non solapados, e a consulta toma a contaxe mínima entre todas as filas. As colisións de hash poden inflar o resultado. Cando o número de filas é fixo, aumentar a súa anchura adoita reducir as colisións.
- `add_hash` e `estimate_hash` reutilizan un hash uniforme xa existente. Os identificadores consecutivos non poden empregarse directamente como hash. Todas as particións, consultas e actualizacións deben usar a mesma codificación, o mesmo algoritmo de hash e a mesma semente.
- `merge` acumula por ranura; as ponderacións dunha mesma clave nas particións súmanse. Fusionar en repeticións conta os valores máis veces. Cando unha ranura alcanza `u32::MAX`, deixa de crecer, polo que as frecuencias por riba dese valor poden subestimarse. `total` acumula de forma independente a ponderación total e tamén deixa de crecer ao alcanzar `u64::MAX`.

As actualizacións e as consultas acceden cada unha a D ranuras; a fusión percorre a táboa completa de contaxes.

## Gardado e restauración

`write` engade ao búfer de bytes a ponderación total, a anchura dos contadores e o número de grupos. Cada oito ranuras indícanse cun byte que marca as posicións non nulas; só se escriben os valores distintos de cero, e a táboa completa codifícase en little-endian cun tamaño de entre un e catro bytes segundo o valor máximo.

`read` le unha instantánea completa e comprueba a lonxitude e a ponderación de cada fila. Despois de que os contadores saturen, a suma das filas pode ser menor ca ponderación total. O chamador é responsable de rexistrar os límites das instantáneas e de manter constantes o número e a anchura das filas, a codificación das claves e o algoritmo de hash. Tras a restauración, aínda se poden continuar as actualizacións e as fusións.
