# mcut_bench

Samostatný benchmarkovací nástroj pro srovnání [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) s populárními rustovými knihovnami pro segmentaci textu ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) z hlediska propustnosti, počáteční spotřeby zásobníkové paměti a RSS procesu při použití stejného korpusu a nastavení kompilátoru.

Tento nástroj slouží pouze pro lokální vyhodnocení a sběr dat; není určen k veřejnému vydání.

## Spuštění

```bash
# Spuštění nezávislého vyhodnocení paměti a throughputu pro všechny enginy v oddělených podprocesech
cargo run --profile bench -p mcut_bench

# Výpis JSON výsledků sběru dat pro spotřebu SVG grafy a generátorem dokumentů
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generování srovnávacích SVG grafů a zápis do vyhodnocovacích dokumentů v čínštině i angličtině
./bench/bench.js --local

# Vytisknutí výsledků tokenizace režimů Precise / Search pro běžné testovací věty v jednodušší, tradiční čínštině a smíšeném jazyce
cargo run --profile bench -p mcut_bench -- --sample
```

## Design vyhodnocení

- Izolace procesů: Výchozí režim hlavního řízení odvozuje pro každý engine nezávislý podproces `--worker <engine>`, aby se předešlo navzájem se kontaminujícímu vlivu interních statických mezipamětí nebo načtených slovníků na heapovou paměť a `Max RSS`.
- Statistiky paměti: Pomocí vlastního `#[global_allocator]` s atomovým počítadlem se v reálném čase eviduje počet živých bajtů v heapu, vrcholová hodnota heapu a počet alokací; skutečnou maximální vysokou hladinu rezidentního souboru systému (`Max RSS`) se sbírá přes `libc::getrusage`.
- Pokrytí scénářů: Současně se porovnávají `mcut-stream` (výchozí velký slovník), `mcut-sm` (malý slovník), `mcut-zh` a hlavní referenční linie, s pokrytím krátkých vět v jednodušší čínštině (`zh_short`), dlouhých textů v jednodušší čínštině (`zh_doc`), dlouhých textů v tradiční čínštině (`zht_doc`), režimu vyhledávání čínštiny (`zh_search`), dlouhých textů v japonštině (`ja_doc`), dlouhých textů v thajštině (`th_doc`) a smíšeného dlouhého textu sedmi jazyků (`mixed_doc`).
- Rozsah srovnání: `charabia` má v režimu offline aktivní funkce `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (nezahrnují funkce `japanese` a `korean`, které vyžadují stažení velkých slovníků přes síť při kompilaci).
