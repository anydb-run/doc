# Contagem de desduplicação em fluxo

`sampled_ndv` recebe hashes de 64 bits com distribuição uniforme e mantém amostras até o limite de capacidade. Adequado para estatísticas fragmentadas de visitantes, chaves de índice ou tipos de eventos.

## Uso

Dois fragmentos possuem um conjunto de chaves em comum. Após a fusão, cada hash é contado apenas uma vez.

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

## Precisão e fusão

Antes de exceder a capacidade pela primeira vez, o resultado é igual ao número de hashes distintos. Colisões de hash fundem chaves diferentes. Após o limite, a exigência de zeros consecutivos nos bits menos significativos é gradualmente aumentada, e a cardinalidade é estimada multiplicando a quantidade mantida pelo inverso da taxa de amostragem. Com capacidades muito pequenas, a amostra pode ficar vazia e o resultado também pode ser zero. Não insira diretamente números sequenciais.

Os fragmentos compartilham a mesma capacidade, codificação de chaves, algoritmo de hash e semente. `merge` aplica a condição de amostragem mais rigorosa antes de desduplicar. A fusão repetida da mesma amostra não gera contagem duplicada.

Use `mask()` e `sample()` para salvar o estado; a ordem de iteração não é fixa. `Sketch::restore` rejeita máscaras de bits menos significativos não contínuas, hashes duplicados, hashes que não atendem às condições de amostragem e instantâneos que excedem a capacidade. O chamador é responsável por registrar o algoritmo, a semente e a capacidade.
