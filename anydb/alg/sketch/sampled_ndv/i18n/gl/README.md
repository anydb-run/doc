# Contaxe de desduplicación en fluxo

`sampled_ndv` recibe hashes uniformes de 64 bits e conserva mostras ata alcanzar o límite de capacidade. É axeitado para calcular estatísticas por particións de visitantes, claves de índice ou tipos de eventos.

## Uso

As dúas particións comparten algunhas claves. Tras fusionalas, cada hash só se conta unha vez.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Precisión e fusión

Antes de superar por primeira vez a capacidade, o resultado equivale ao número de hashes distintos. As colisións de hashes fusionan claves diferentes. Unha vez superada a capacidade, aumenta gradualmente o requisito de ceros consecutivos nos bits menos significativos e estima a cardinalidade multiplicando a cantidade conservada polo inverso da taxa de mostraxe. Cando a capacidade é moi pequena, a mostra pode quedar baleira e o resultado tamén pode ser cero. Non introduza directamente números de serie crecentes.

As particións comparten a mesma capacidade, codificación de claves, algoritmo de hash e semente. `merge` aplica condicións de mostraxe máis estritas antes de desduplicar. A fusión repetida da mesma mostra non conta os elementos dúas veces.

Use `mask()` e `sample()` para gardar o estado; a orde de iteración non é fixa. `Sketch::restore` rexeita máscaras de bits menos significativos non consecutivas, hashes repetidos, hashes que non cumpren as condicións de mostraxe e instantáneas que exceden a capacidade. A parte que realiza a chamada é responsable de rexistrar o algoritmo, a semente e a capacidade.
