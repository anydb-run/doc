# mcut_bench

Sendependa benchmarka ilo, kiu sub la sama korpuso kaj kompila optimumiga agordo kompare flanke kun flanke [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) kaj ĉeffluajn Rustajn vortumajn bibliotekojn ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) pri ilia traktokapablo, malvarma-starta staka memoro kaj RSS-memora okupo de la procezo.

Tiu ilio servas nur por loka pritestado kaj datumakirado; ĝi ne estas publikigita eksteren.

## Rulmaniero

```bash
# Ruli la sendependan filprocezan memoran kaj trafluon pritestadon por ĉiuj motoroj
cargo run --profile bench -p mcut_bench

# Eligi la JSON-akirajn rezultojn por SVG-grafikoj kaj dokumenta generilo konsumi
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generi komparajn SVG-grafikojn kaj skribi en ĉin- kaj anglospeca pritestada dokumento
./bench/bench.js --local

# Eligi la Precize / Serĉo segmentigajn rezultojn por komunaj simplifikitaj kaj traditionalaj ĉinaj kaj miksitaj testfrazoj
cargo run --profile bench -p mcut_bench -- --sample
```

## Pritestada desegno

- Proceza izolado: La defulta mastrumreĝimo derivas sendependan `--worker <engine>`-filproceson por ĉiu motoro, evitante ke la internaj statikaj kaŝmemoroj aŭ jam ŝargitaj vortaroj de diversaj bibliotekoj reciproke poluentes la stakmemoron kaj `Max RSS`.
- Memorstato: Tra propra `#[global_allocator]`-atoma nombrilo, realtempe registri la vivajn stakajn bajtojn, stakan pikon kaj alokan nombron; kaj tra `libc::getrusage` akiri la faktean altan akvomarke loĝan aro de la sistemo (`Max RSS`).
- Scenaro kovrado: Simultane kompari `mcut-stream` (defalta granda vortaro), `mcut-sm` (malgranda vortaro), `mcut-zh` kaj ĉefajn bazliniojn, kovrante simplifikitan ĉinan mallongan frazon (`zh_short`), simplifikitan ĉinan longan tekston (`zh_doc`), tradicionalan ĉinan longan tekston (`zht_doc`), ĉinan serĉreĝimon (`zh_search`), japanan longan tekston (`ja_doc`), tajvanan longan tekston (`th_doc`) kaj septan lingvan miksit longan tekston (`mixed_doc`).
- Kompara gamo: `charabia` validigas `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` en la disponebla fora (senreta) gamo (ne inkluzive de la `japanese` kaj `korean` trajtoj, kiuj bezonas retan aliron por elŝuti grandajn vortarojn ĉe la konstru-fazo).
