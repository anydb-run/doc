## Avaliação de Desempenho

A seguir, é resumido o desempenho de média geométrica interplataforma de 6 máquinas de teste (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); para a classificação completa dos 16 grupos de algoritmos e a lista de falhas, consulte [smhasher3](https://crates.io/crates/smhasher3).

Os detalhes e gráficos por segmento de cada plataforma estão no final do documento, em [Detalhes da Avaliação de Desempenho](#detalhes-da-avaliacao-de-desempenho).

![Comparação da média geométrica de throughput interplataformas](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

As bibliotecas de referência incluem [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versão AES `lh_aes` e versão puramente aritmética `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` e `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) e a biblioteca padrão `std`.

Throughput médio geométrico cross-plataforma para cenários de fatia (unidade: GiB/s; quanto maior, mais rápido):

| Algoritmo     | Fatia curta 4..=128 B | Fatia longa 256 B..=256 KiB | Fatia curta aleatória | Média geométrica |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                       39.40 |                  4.15 |            17.66 |
| gxhash4       |                  6.26 |                       37.50 |                  4.02 |            16.42 |
| foldhash_fast |                  5.31 |                       13.77 |                  3.51 |             8.87 |
| lh_aes        |                  2.30 |                       27.62 |                  1.85 |             8.76 |
| lanehash64    |                  2.94 |                       19.97 |                  2.11 |             8.25 |
| xxh3          |                  4.04 |                       13.93 |                  2.59 |             7.86 |
| ahash         |                  4.20 |                       13.00 |                  3.30 |             7.71 |

`HashMap` com múltiplas chaves — throughput médio geométrico cross-plataforma (10,000 chaves, incluindo URLs de 32..=59 B; unidade: Mop/s; quanto maior, mais rápido):

| Gerador de hash  | Leitura/escrita u64 | Leitura/escrita de string curta | Leitura/escrita de URL | Média geométrica total |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |               139.0 |                            33.6 |                   24.6 |                   48.6 |
| ihash            |               128.6 |                            33.3 |                   24.9 |                   47.4 |
| foldhash_fast    |               122.4 |                            33.0 |                   23.7 |                   45.7 |
| ahash            |               110.7 |                            30.8 |                   23.6 |                   43.2 |
| foldhash_quality |               111.3 |                            31.3 |                   22.4 |                   42.7 |
| gxhash4          |               105.9 |                            29.8 |                   23.1 |                   41.8 |
| rapidhash        |               106.9 |                            29.6 |                   21.3 |                   40.7 |
| std              |                61.6 |                            26.3 |                   16.4 |                   29.9 |

Notas sobre qualidade e cenários:

- `gxhash4` não passou em 4 conjuntos de testes do `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` e `foldhash_fast` omitiram ou simplificaram a finalização por avalanche para acelerar a leitura/escrita de chaves curtas, não passando nos testes do `SMHasher3`; para o detalhamento completo das falhas, consulte [smhasher3](https://crates.io/crates/smhasher3).
- Todas as variantes de 32 / 64 / 128 / 256 bits do `ihash` passaram com zero falhas em todos os 20 conjuntos de testes; para mais detalhes, veja [Qualidade de Hash](#qualidade-de-hash).
