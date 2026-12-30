# mcut_bench

Et selvstændigt benchmarkværktøj, der under identiske korpus- og kompileringsoptimeringsbetingelser foretager en sidelæns sammenligning af [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) og de førende Rust-biblioteker til ordsegmentering ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) med hensyn til gennemstrømning, heap-mindebrug ved koldstart og proces-RSS-forbrug.

Værktøjet er udelukkende beregnet til lokal evaluering og dataindsamling og udgives ikke.

## Kørselsmetode

```bash
# Kør uafhængig underprocess-minde- og gennemstrømningsmåling for alle motorer
cargo run --profile bench -p mcut_bench

# Udgiv indsamlede JSON-resultater til SVG-grafik og dokumentgenerator
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generér sammenlignende SVG-grafik og skriv til evalueringsdokumenter på kinesisk og engelsk
./bench/bench.js --local

# Udskriv Precise / Search-orddelingsresultater for almindelige testfraser på forenklet kinesisk, traditionelt kinesisk og blandede sprog
cargo run --profile bench -p mcut_bench -- --sample
```

## Evalueringsdesign

- Procesisolering: standard hovedstyringstilstand spawner en uafhængig `--worker <engine>`-underproces for hver motor for at undgå, at de enkelte bibliotekers interne statiske caches eller indlæste ordbøger forurener hukk-minde og `Max RSS`.
- Mindeoptælling: et skræddersyet `#[global_allocator]` atomært tællere registrerer i realtid hukk-minde-levede bytes, hukk-spids og antal tildelede, og samler via `libc::getrusage` systemets faktiske maksimale resident sæt (`Max RSS`).
- Scenarie-dækning: sammenligner samtidig `mcut-stream` (standard stor ordbog), `mcut-sm` (lille ordbog), `mcut-zh` og fremragende baselines, med dækning af forenklede kinesiske korte fraser (`zh_short`), forenklede kinesiske lange tekster (`zh_doc`), traditionelle kinesiske lange tekster (`zht_doc`), kinesisk søgetilstand (`zh_search`), japanske lange tekster (`ja_doc`), thailandske lange tekster (`th_doc`) og syv-sprogede blandede lange tekster (`mixed_doc`).
- Sammenligningsomfang: `charabia` aktiveres inden for offline-tilgængelige grænser med `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (indeholder ikke `japanese` og `korean`-funktioner, som kræver netværksbaseret download af store ordbøger ved bygningskrav).
