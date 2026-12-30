![Comparação do uso de memória e do throughput multilíngue entre mcut e bibliotecas principais de tokenização em Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plataforma de medição real: **Apple M2 Max** (`darwin · arm64 · medição local · bench profile (LTO=fat)`), com cada motor isolado e medido em subprocessos independentes ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Início frio (ms) | Live heap residente (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alocação por operação em regime estacionário |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 vezes / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 vezes / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 vez / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 vezes / 662424 B |

- **Zero heap residente e RSS extremamente baixo**: `mcut-stream` / `mcut-sm` utilizam apenas mapeamento somente leitura de páginas de falha via `&'static [u8]`, com `Init Heap = 0.0 KB`, economizando aproximadamente uma ordem de grandeza de memória física em relação a `jieba-rs` (heap de 32,5 MB) e `charabia` (heap de 44,7 MB).
- **Zero alocação de heap no caminho crítico**: a interface em fluxo `cut_each` executa `0` alocações de heap por segmentação de documento; `jieba-rs` e `charabia` geram, respectivamente, `1` e milhares de alocações de heap a cada operação.
- **Cobertura completa de chinês simplificado/tradicional e multilíngue**: `mcut-stream` e `mcut-sm` suportam nativamente chinês simplificado, chinês tradicional, japonês, tailandês e textos mistos em sete idiomas; `charabia` não inclui japonês nas funcionalidades padrão offline. Consulte os [detalhes completos da avaliação](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
