# Estimativa de frequência de fluxo

`freq_sketch` estima o número de ocorrências de chaves de bytes usando um espaço fixo. Não é necessário salvar as chaves originais; suporta a escrita única do número de repetições e também a mesclagem de diferentes fragmentos com a mesma configuração.

## Uso

Exemplo de contagem do número de ocorrências do mesmo produto em dois fragmentos.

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

## Seleção de parâmetros

- `Sketch<W, D>` é composto por D linhas, cada uma com W contadores sem sinal, ocupando 4 × W × D bytes de espaço de contagem. A largura da linha deve ser uma potência de dois maior que um, e o número de linhas deve ser positivo. A soma dos índices de todas as linhas não pode exceder 64 bits; o tamanho é verificado em tempo de compilação.
- `add` e `estimate` calculam o hash da chave apenas uma vez. Cada linha usa segmentos de bits não sobrepostos para selecionar as posições, e a consulta retorna a contagem mínima entre todas as linhas. Colisões de hash podem fazer com que o resultado seja maior que o real. Com um número fixo de linhas, aumentar a largura da linha geralmente reduz as colisões.
- `add_hash` e `estimate_hash` reutilizam um hash uniforme já existente. Números sequenciais não podem ser usados diretamente como hash. Todos os fragmentos, consultas e atualizações devem usar a mesma codificação, o mesmo algoritmo de hash e a mesma semente.
- `merge` acumula por posição; o peso da mesma chave em diferentes fragmentos é somado. Mesclagens repetidas causam contagem duplicada. Quando uma posição atinge `u32::MAX`, ela para de crescer, e frequências acima desse valor podem ser subestimadas. `total` acumula independentemente o peso total e para de crescer ao atingir `u64::MAX`.

Atualizações e consultas acessam D posições cada uma; a mesclagem percorre toda a tabela de contagem.

## Salvamento e restauração

`write` adiciona ao buffer de bytes o peso total, a largura da contagem e a contagem de grupos. A cada oito posições, um byte indica as posições não nulas; apenas os valores não nulos são escritos, e toda a tabela é codificada em little-endian com um a quatro bytes, conforme o valor máximo.

`read` lê um instantâneo completo e valida o comprimento e o peso de cada linha. Após a saturação da contagem, a soma das linhas pode ser menor que o peso total. O chamador é responsável por registrar os limites do instantâneo e manter consistentes o número de linhas, a largura das linhas, a codificação das chaves e o algoritmo de hash. Após a restauração, é possível continuar atualizando e mesclando.
