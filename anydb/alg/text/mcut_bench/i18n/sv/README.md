# mcut_bench

Oberoende benchmarkverktyg som, under identiska korpus- och kompileringsoptimeringsförhållanden, jämför [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) med vanliga Rust-baserade ordningsbibliotek ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) vad gäller genomströmning, minnesanvändning vid kallstart och processens RSS-resursförbrukning.

Verktyget är enbart avsett för lokal utvärdering och datasamling och publiceras inte externt.

## Användning

```bash
# Kör minnes- och genomströmningstest för alla motorer i separata subprocessar
cargo run --profile bench -p mcut_bench

# Skriv ut JSON-samlingsresultat för SVG-diagram och dokumentgeneratorer
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generera jämförelse-SVG-diagram och skriv in i kinesiska och engelska utvärderingsdokument
./bench/bench.js --local

# Skriv ut Precise/Search-tokeniseringresultat för vanliga enklare och traditionella kinesiska samt blandade testsatser
cargo run --profile bench -p mcut_bench -- --sample
```

## Utvärderingsdesign

- Processisolering: Standardläget derivar en separat `--worker <engine>`-subprocess för varje motor, för att undvika att statiska cachar eller laddade ordförråd inom olika bibliotek föroerar varandras hapminne och `Max RSS`.
- Minnessamling: Genom en anpassad `#[global_allocator]` registreras atomära räknare realtidsdata om levande heap-byten, heap-topp och antalet allokeringar, medan `libc::getrusage` används för att samla in den faktiska högsta vattennivån för boende minnesutnyttjande (`Max RSS`).
- Scenotäckning: Jämför parallellt `mcut-stream` (standard med stort ordförråd), `mcut-sm` (litet ordförråd), `mcut-zh` och huvudbaseline, och täcker enkla kinesiska korta meningar (`zh_short`), enkla kinesiska långa texter (`zh_doc`), traditionella kinesiska långa texter (`zht_doc`), kinesiskt sökmode (`zh_search`), japanska långa texter (`ja_doc`), thailändska långa texter (`th_doc`) och blandade sju-språks långa texter (`mixed_doc`).
- Jämförelseomfattning: `charabia` aktiveras inom det offline-tillgängliga området med `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (inte inkludera `japanese` och `korean`-egenskaper som kräver nätverksanslutning för att ladda ner stora ordförråd vid byggning).
