# mcut_bench

Ferramenta independente de avaliación comparativa, baixo o mesmo corpus e criterios de optimización de compilación, para contrastar o rendemento, a memoria heap de inicio en frío e o uso de RSS do proceso de [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) fronte ás principais bibliotecas de segmentación de texto en Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Esta ferramenta úsase exclusivamente para avaliación local e recollida de datos; non se publica externamente.

## Modos de execución

```bash
# Avaliación de memoria e throughput en subprocesos independentes para todos os motores
cargo run --profile bench -p mcut_bench

# Saída dos resultados recollidos en JSON para os diagramas SVG e os xeradores de documentación
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Xera os diagramas SVG de comparación e inscríbeos nos documentos de avaliación en chinés e inglés
./bench/bench.js --local

# Mostra os resultados de tokenización Precise / Search para frases de proba comúns en chinés simplificado, tradicional e mesturadas
cargo run --profile bench -p mcut_bench -- --sample
```

## Deseño da avaliación

- Aislamento de procesos: no modo de control predeterminado, cada motor xera un subproceso `--worker <engine>` independente, evitando así que as cachés estáticas internas ou os léxicos xa cargados das distintas bibliotecas contaminen entre si a memoria de montón e o `Max RSS`.
- Estatísticas de memoria: mediante un contador atómico dun `#[global_allocator]` personalizado, rexístranse en tempo real os bytes activos do montón, o pico do montón e o número de asignacións; e a través de `libc::getrusage` recóllese o pico real do conxunto residente do sistema (`Max RSS`).
- Cobertura de escenarios: compárase simultaneamente `mcut-stream` (léxico grande predeterminado), `mcut-sm` (léxico pequeno), `mcut-zh` coas liñas base principais, cubrindo frases curtas en chinés simplificado (`zh_short`), textos longos en chinés simplificado (`zh_doc`), textos longos en chinés tradicional (`zht_doc`), modo de busca en chinés (`zh_search`), textos longos en xaponés (`ja_doc`), textos longos en tailandés (`th_doc`) e textos longos mesturados en sete idiomas (`mixed_doc`).
- Ámbito de comparación: `charabia` activa `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` no marco do que está dispoñible en modo sen conexión (non inclúe as características `japanese` e `korean`, que requiren descargue de léxicos grandes en liña durante a compilación).
