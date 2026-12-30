# mcut_bench

Samostatný benchmarkovací nástroj, ktorý pri rovnakom textovom korpusu a rovnakých možnostiach kompilácie a optimalizácie porovnáva [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) s poprednými Rustovými knižnicami na segmentáciu textu ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) z hľadiska priepustnosti, spotreby pamäte pri studenom štarte a využitia RSS procesu.

Tento nástroj slúži výhradne na lokálne testovanie a zber údajov, nie je určený na verejné zverejnenie.

## Spôb spustenia

```bash
# Spustí nezávislé podprocesy na testovanie pamäte a prenosovej rýchlosti pre všetky engine
cargo run --profile bench -p mcut_bench

# Vypíše výsledky zberu v JSON pre tvorcov SVG grafov a generátorov dokumentácie
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Vygeneruje komparatívne SVG grafy a zapíše ich do testovacieho dokumentu v číňanine a angličtine
./bench/bench.js --local

# Vypíše výsledky tokenizácie v režime Precise / Search pre bežné testovacie vety v zjednodšenej, traditionalnej aj zmiešanej číňanine
cargo run --profile bench -p mcut_bench -- --sample
```

## Dizajn testovania

- Izolácia procesov: V predvolenom režime mastera sa pre každý engine spustí nezávislý podproces `--worker <engine>`, čím sa zabráni vzáemnej kontaminácii statických medzipamätí alebo načítaných slovníkov medzi knižnicami, ktorá by ovplyvnila pamäť hromady a `Max RSS`.
- Štatistiky pamäte: Pomocou prispôsobeného `#[global_allocator]` sa prostredníctvom atomárnych početov v reálnom čase zaznamenávajú živé bajty hromady, vrcholová hodnota hromady a počet alokácií, zatiaľ čo skutočné maximálne rezidentné množstvo (`Max RSS`) sa zhromažďuje prostredníctvom `libc::getrusage`.
- Pokrytie scenárov: Zároveň porovnáva `mcut-stream` (predvolaný veľký slovník), `mcut-sm` (malý slovník), `mcut-zh` a hlavné baseline, pokrývajúc zjednodušené čínske krátke vety (`zh_short`), zjednodušené čínske dlhé texty (`zh_doc`), traditionalné čínske dlhé texty (`zht_doc`), čínski vyhľadávací režim (`zh_search`), japonské dlhé texty (`ja_doc`), thajské dlhé texty (`th_doc`) a zmiešané dlhé texty v siedmich jazykoch (`mixed_doc`).
- Rozsah komparácie: `charabia` má povolené `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` v rámci offline dostupnosti (nezahŕňa funkcie `japanese` a `korean`, ktoré vyžadujú stiahnutie veľkých slovníkov počas kompilácie).
