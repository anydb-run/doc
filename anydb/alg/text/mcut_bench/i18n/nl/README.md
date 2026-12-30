# mcut_bench

Onafhankelijke benchmarktool die onder identieke corpus- en compileroptimalisatievoorwaarden de doorvoer, de heap-geheugengebruik bij het opstarten en het RSS-geheugengebruik van [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) vergelijkt met gangbare Rust-taalverdelingsbibliotheken ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Deze tool is uitsluitend bedoeld voor lokale evaluatie en dataverzameling en wordt niet openlijk gepubliceerd.

## Werkwijze

```bash
# Alle engines: onafhankelijke subprocess-geheugen- en doorvoermeting
cargo run --profile bench -p mcut_bench

# JSON-resultaten weergeven voor SVG-grafigeneratie en documentgenerator
cargo run --profile bench -p mcut_bench -- --json data/local.json

# SVG-vergelijkingsgrafen genereren en opnemen in het Chinees-Engelse evaluatiedocument
./bench/bench.js --local

# Precise / Search-tokenisatieresultaten tonen voor gangbare vereenvoudigd- en traditioneel Chinese en gemengde testzinnen
cargo run --profile bench -p mcut_bench -- --sample
```

## Evaluatieontwerp

- Procesisolatie: de standaard-mastermodus genereert per engine een onafhankelijke `--worker <engine>`-subprocess, zodat interne statische caches of geladen woordenboeken het heapgeheugen en `Max RSS` niet onderling verstoren.
- Geheugenmeting: door middel van een aangepaste `#[global_allocator]` met atomaal tellen worden in realtime het aantal levende heapbytes, de heappiek en het aantal allocaties geregistreerd; via `libc::getrusage` wordt de werkelijke hoogste residerende-set van het systeem (`Max RSS`) verzameld.
- Scenariodekking: tegelijkertijd worden `mcut-stream` (standaard groot woordenboek), `mcut-sm` (klein woordenboek), `mcut-zh` en gangbare referentiewaarden vergeleken, met dekking van korte vereenvoudigd-Chinese zinnen (`zh_short`), lange vereenvoudigd-Chinese teksten (`zh_doc`), lange traditioneel-Chinese teksten (`zht_doc`), Chinese zoeksmodus (`zh_search`), lange Japanse teksten (`ja_doc`), lange Thaise teksten (`th_doc`) en gemengde lange teksten in zeven talen (`mixed_doc`).
- Vergelijkingsbereik: in offline modus worden bij `charabia` de features `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` ingeschakeld (zonder de `japanese`- en `korean`-features die tijdens de build het downloaden van grote woordenboeken vereisen).
