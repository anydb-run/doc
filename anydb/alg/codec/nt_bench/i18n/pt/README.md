# nt_bench

Ao avaliar bibliotecas de parser e serialização, contar apenas o tempo gasto não reflete a pressão de memória causada pelas alocações no heap.

`nt_bench` fornece uma base de comparação entre [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) e [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Usando [`nested-text`](https://docs.rs/nested-text) como linha de base, mede simultaneamente o tempo médio e o número de alocações no heap por operação.

Antes de encerrar o benchmark, valida de forma cruzada os resultados do ciclo de desserialização e serialização, garantindo que ambas as partes comparadas tenham semântica consistente.

## Uso

```bash
cargo run --profile bench -p nt_bench
```

As amostras são geradas em memória: 200 dicionários aninhados, cada item contendo duas strings, uma lista de três elementos e um subdicionário de duas chaves (em que `desc` é um valor multilinha de três linhas).

Cada operação é aquecida 10 vezes e então cronometrada por 200 rodadas, imprimindo o tempo médio e o número de alocações por operação.

## Comparação de desempenho

Medição real em `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operação                         | Implementação atual            | [`nested-text`](https://docs.rs/nested-text) | Alocações       |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validação de sintaxe             | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13.849     |
| Análise para árvore de valores   | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13.849   |
| Desserialização (com posse)      | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2.438 vs 17.682 |
| Desserialização (por referência) | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17.682   |
| Serialização                     | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10.415     |

O tempo absoluto varia com o hardware e os parâmetros de compilação; comparar as proporções entre as implementações é mais útil como referência.

## Descrição

- A linha de base usa `loads`, `from_str` e `to_string` de `nested-text`, na mesma configuração de build otimizado deste repositório.
- O número de alocações é contado por meio de um wrapper `GlobalAlloc`; tanto `alloc` quanto `realloc` contam uma vez.
- As amostras são geradas em memória, sem leitura ou escrita em disco, eliminando a interferência de E/S de arquivos.
- Antes de encerrar, valida que os resultados de desserialização das duas implementações são iguais, que as versões emprestada e com posse são idênticas campo a campo e que a saída serializada pode ser analisada em ciclo de ida e volta.
