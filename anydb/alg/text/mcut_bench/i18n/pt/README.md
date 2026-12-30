# mcut_bench

Ferramenta de benchmark independente para comparação horizontal, sob o mesmo corpus e critérios de otimização de compilação, do [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) com bibliotecas populares de segmentação de texto em Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) em termos de vazão, uso de memória heap em inicialização a frio e consumo de RSS do processo.

Esta ferramenta destina-se exclusivamente a avaliação local e coleta de dados, não sendo distribuída externamente.

## Como executar

```bash
# Executar a avaliação de memória e throughput em subprocessos independentes para todos os motores
cargo run --profile bench -p mcut_bench

# Exibir resultados de coleta em JSON para consumo pelos geradores de gráficos SVG e documentação
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Gerar gráficos SVG comparativos e gravar nos documentos de avaliação em chinês e inglês
./bench/bench.js --local

# Exibir os resultados de tokenização Precise / Search para frases de teste comuns em chinês simplificado, tradicional e misturado
cargo run --profile bench -p mcut_bench -- --sample
```

## Design da avaliação

- Isolamento de processo: o modo de controle padrão deriva um subprocesso `--worker <engine>` independente para cada motor, evitando que os caches estáticos internos ou dicionários já carregados das bibliotecas contaminem a memória de heap e a `Max RSS` entre si.
- Estatísticas de memória: por meio de contadores atômicos de um `#[global_allocator]` personalizado, registra em tempo real os bytes vivos do heap, o pico de heap e o número de alocações, e coleta o conjunto residente de pico real do sistema via `libc::getrusage` (`Max RSS`).
- Cobertura de cenários: compara simultaneamente `mcut-stream` (vocabulário grande padrão), `mcut-sm` (vocabulário pequeno), `mcut-zh` e as linhas de base principais, abrangendo frases curtas em chinês simplificado (`zh_short`), textos longos em chinês simplificado (`zh_doc`), textos longos em chinês tradicional (`zht_doc`), modo de busca em chinês (`zh_search`), textos longos em japonês (`ja_doc`), textos longos em tailandês (`th_doc`) e texto longo misturado em sete idiomas (`mixed_doc`).
- Escopo da comparação: o `charabia` tem habilitados `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` no escopo utilizável offline (sem os recursos `japanese` e `korean`, que exigem download de dicionários grandes na época da compilação).
