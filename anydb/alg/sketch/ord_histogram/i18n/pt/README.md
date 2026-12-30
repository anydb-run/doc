# Histograma de chaves ordenadas

`ord_histogram` processa chaves ordenáveis. Uma única ordenação fornece a frequência de cada chave, sua posição original e o coeficiente de correlação entre a ordem das chaves e a frequência, além de permitir a construção de histogramas com distintos números de buckets. Adequado para sequências de bytes, inteiros e chaves compostas.

## Uso

Chaves idênticas permanecem sempre no mesmo bucket. Mesmo quando um ponto de acesso frequente ultrapassa a posição de divisão pretendida, sua frequência é preservada integralmente.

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

## Método de estimativa

- `Ranked::new` ordena as chaves e, para empates, adota a classificação média. Comprime as frequências no mesmo buffer e acumula a covariância por grupo. O coeficiente de correlação para amostras vazias ou constantes assume o valor 1 por convenção.
- `histogram` ajusta o alvo com base no número de linhas restantes e no número de buckets, garantindo que cada bucket contenha ao menos uma chave distinta. Cada bucket registra as chaves e frequências nas extremidades, o número acumulado de linhas e a contagem de valores distintos no bucket.
- `selectivity_eq` localiza o bucket por busca binária. A frequência nos pontos extremos do bucket é exata; os intervalos entre buckets retornam zero. Para as demais chaves dentro do bucket, utiliza-se a frequência média após a exclusão das duas extremidades, o que pode superestimar chaves inexistentes.
- `selectivity_range` distingue intervalos abertos e fechados por meio de `Bound`; duas buscas binárias bastam para resolver. Buckets inteiros e extremidades conhecidas são calculados com base no número real de linhas. Quando as chaves possuem apenas ordem, não é possível inferir distâncias dentro do bucket: um único limite desconhecido adota a classificação média interna; quando dois limites distintos caem no mesmo bucket, a estimativa usa o intervalo esperado de posições uniformes. Para distribuições assimétricas ou intervalos estreitos, aumente o número de buckets ou mantenha contagens exatas.

## Memória e complexidade

A ordenação da amostra custa O(n log n); após a ordenação, a divisão em buckets é linear em relação ao número de chaves distintas. O histograma copia apenas as chaves de fronteira, e a consulta custa O(log b), onde b é o número de buckets. `into_counts` transfere o buffer de ordenação. `retain_frequent` faz seleção antes de ordenar, preservando o prefixo em ordem decrescente de frequência e, para empates, em ordem crescente. Ambos mantêm a capacidade original; ao reter resultados pequenos por longos períodos, a capacidade pode ser reduzida conforme necessário.

## Frequências já agregadas

Quando já se dispõe de frequências de inteiros positivos estritamente crescentes por chave, use `Histogram::from_counts` para construir o histograma diretamente. O tempo de execução cresce linearmente com o número de chaves distintas, sem expansão por peso. Sequências desordenadas, chaves duplicadas, peso nulo ou transbordamento do total retornam `None`.

`compact_counts` mescla in place os pesos de chaves adjacentes na maior chave do grupo, adequando o armazenamento de estatísticas com escopo limitado. Quando a capacidade é maior que um, as chaves mínima e máxima são preservadas, com o peso total inalterado. O valor retornado é o erro máximo acumulado no número de linhas introduzido por essa rodada de mesclagem. Múltiplas compressões exigem o acúmulo do limite superior do erro. Os pesos após a compressão não podem ser usados como frequência exata de uma chave individual.
