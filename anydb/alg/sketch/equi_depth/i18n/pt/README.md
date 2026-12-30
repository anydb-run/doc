# Histograma de profundidade igual

`equi_depth` comprime amostras numéricas em buckets ordenados para estimar a densidade em pontos únicos, a proporção de intervalos e as estatísticas de fusão de fragmentos. Cada bucket registra seu limite superior e a contagem; o histograma armazena separadamente o valor mínimo.

## Fusão de fragmentos

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Interfaces disponíveis

- `build` recebe amostras não ordenadas e, após remover valores não finitos, as ordena no local. `from_sorted` utiliza amostras finitas já ordenadas em ordem ascendente. Limites superiores idênticos são fundidos, de modo que o número efetivo de buckets pode ser menor que o limite máximo.
- `merge` avança sequencialmente pelos limites superiores usando dois ponteiros. Dentro de cada bucket, a contagem acumulada é estimada com base em uma distribuição uniforme, e em seguida calculam-se as diferenças entre valores adjacentes. O tempo de fusão cresce linearmente com o número de buckets de entrada, alocando apenas o espaço para o resultado. A contagem total permanece inalterada; reorganizar os buckets resulta em perda de precisão, e a ordem de fusão pode afetar a distribuição.
- `selectivity_eq` localiza por busca binária o bucket que contém o valor. Para um bucket de ponto único, a correspondência se limita a esse ponto; se o valor estiver fora do intervalo, utiliza-se a densidade do bucket de extremidade. `selectivity_range` estima a proporção coberta por um intervalo fechado; as extremidades ausentes indicam limites ilimitados.
- Use `lower()` e `bucket_li()` para ler o valor mínimo e os buckets. Um histograma vazio é criado com `Histogram::default()`. Ao restaurar um histograma não vazio, `restore` verifica se os limites superiores estão em ordem crescente, se as contagens são positivas e se o total não transborda.
