# mcut_bench

Et uavhengig benchmark-verktøy som sammenligner [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) med vanlige Rust-baserte ordknusingbiblioteker ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) side om side under identiske betingelser for korpus og kompileringsoptimalisering, med tanke på gjennomstrømning, minnebruk ved kaldstart og RSS-forbruk.

Verktøyet er kun ment for lokal evaluering og datasamling, og publiseres ikke eksternt.

## Kjøringsprosedyr

```bash
# Kjør minne- og gjennomstrømningstester for alle engines i isolerte delprosesser
cargo run --profile bench -p mcut_bench

# Skriv ut innsamlede JSON-resultater til forbruk i SVG-grafikk og dokumentgeneratorer
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generer sammenlignings-SVG-grafikk og skriv dem inn i evalueringssdokumentene (kinesisk/engelsk)
./bench/bench.js --local

# Skriv ut Precise / Search-tokeniseringsresultater for vanlige forenklete kinesiske, tradisjonelle kinesiske og blandede testsetninger
cargo run --profile bench -p mcut_bench -- --sample
```

## Evalueringsdesign

- Prosessisolering: Den standardstyre modusen starter en uavhengig `--worker <engine>`-delprosess for hver engine for å unngå at de ulike bibliotekenes interne statiske caches eller lastede ordbøker kryssforurenses i haufminnet og `Max RSS`.
- Minnestatistikk: Tilpasset `#[global_allocator]` med atomisk teller registrerer i sanntid levende hauftegn, haufspiss og antall allokeringer, mens `libc::getrusage` innhenter systemets faktiske høyvannsnivå for resident set (`Max RSS`).
- Sjennarier: Sammenligner samtidig `mcut-stream` (standard stort ordbok), `mcut-sm` (liten ordbok), `mcut-zh` og vanlige referansebaselines, og dekker forenklet kinesisk korttekst (`zh_short`), forenklet kinesisk langtekst (`zh_doc`), tradisjonell kinesisk langtekst (`zht_doc`), kinesisk søkemodus (`zh_search`), japansk langtekst (`ja_doc`), thai langtekst (`th_doc`) og syv-språk-blandet langtekst (`mixed_doc`).
- Sammenligningsomfang: `charabia` har `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` aktivert innenfor det som er tilgjengelig frakoblet (inkluderer ikke `japanese`- og `korean`-funksjonene som krever nedlasting av store ordbøker ved byggering).
