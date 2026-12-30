# mcut_bench

An independent benchmarking tool that, under identical corpora and compilation optimization settings, conducts a horizontal comparison of [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) against mainstream Rust tokenization libraries—[jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), and [unicode-segmentation](https://docs.rs/unicode-segmentation)—in terms of throughput, cold-start heap memory usage, and process RSS footprint.

This tool is intended for local evaluation and data collection only and is not publicly released.

## How to Run

```bash
# Run standalone subprocess memory and throughput benchmarks for all engines
cargo run --profile bench -p mcut_bench

# Output JSON benchmark results for consumption by SVG chart and documentation generators
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generate comparative SVG charts and write them into bilingual evaluation documents
./bench/bench.js --local

# Print Precise / Search tokenization results for common Simplified/Traditional Chinese and mixed test sentences
cargo run --profile bench -p mcut_bench -- --sample
```

## Benchmark Design

- Process isolation: The default controller mode spawns a separate `--worker <engine>` subprocess for each engine, preventing internal static caches or loaded dictionaries of different libraries from contaminating each other's heap memory and `Max RSS`.
- Memory accounting: A custom `#[global_allocator]` with atomic counters tracks live heap bytes, heap peak, and allocation count in real time, while `libc::getrusage` captures the system's actual high-water-mark resident set size (`Max RSS`).
- Scenario coverage: Compares `mcut-stream` (default large dictionary), `mcut-sm` (small dictionary), `mcut-zh`, and mainstream baselines simultaneously, covering Simplified Chinese short sentences (`zh_short`), Simplified Chinese long documents (`zh_doc`), Traditional Chinese long documents (`zht_doc`), Chinese search mode (`zh_search`), Japanese long documents (`ja_doc`), Thai long documents (`th_doc`), and seven-language mixed long documents (`mixed_doc`).
- Baseline scope: `charabia` enables `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` within the offline-available range (excluding the `japanese` and `korean` features that require network access at build time to download large dictionaries).
