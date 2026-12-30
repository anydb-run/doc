# mcut_bench

Ein eigenständiges Benchmarking-Tool, das unter identischen Korpus- und Kompilierungsoptimierungsbedingungen den Durchsatz, den Heap-Speicherbedarf beim Kaltstart sowie den RSS-Speicherbedarf von [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) im Vergleich zu gängigen Rust-basierten Segmentierungsbibliotheken ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) seitlich vergleicht.

Dieses Tool dient ausschließlich der lokalen Evaluierung und Datenerhebung und wird nicht extern veröffentlicht.

## Ausführung

```bash
# Durchführung der isolierten Unterprozess-Memory- und Throughput-Benchmarks für alle Engines
cargo run --profile bench -p mcut_bench

# Ausgabe der JSON-Ergebnisse für SVG-Diagramme und Dokumentengeneratoren
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Erstellen von Vergleichs-SVG-Diagrammen und Eintrag in die chinesisch-englischen Evaluierungsdokumente
./bench/bench.js --local

# Ausgabe der Precise-/Search-Tokenisierungsergebnisse für gängige Testsätze in vereinfachtem, traditionellem Chinesisch und gemischten Texten
cargo run --profile bench -p mcut_bench -- --sample
```

## Evaluierungsdesign

- Prozessisolation: Im Standard-Steuermodus wird für jede Engine ein eigenständiger `--worker <engine>`-Unterprozess abgeleitet, um gegenseitige Kontamination des Heap-Speichers und von `Max RSS` durch interne statische Caches oder geladene Wörterbücher der einzelnen Bibliotheken zu vermeiden.
- Speicherstatistik: Über einen benutzerdefinierten `#[global_allocator]` mit atomaren Zählern werden live die Heap-Lebendbytes, der Heap-Peak und die Allokationsanzahl erfasst; die tatsächliche Hochwasserlinie des Residentsatzes (`Max RSS`) wird über `libc::getrusage` gesammelt.
- Szenenabdeckung: Gleichzeitig werden `mcut-stream` (Standard-umfängliches Wörterbuch), `mcut-sm` (kleines Wörterbuch), `mcut-zh` und die gängigen Baselines verglichen und abgedeckt: vereinfachtes Chinesisch Kurzsätze (`zh_short`), vereinfachtes Chinesisch Langtexte (`zh_doc`), traditionelles Chinesisch Langtexte (`zht_doc`), Chinesisch Suchmodus (`zh_search`), Japanisch Langtexte (`ja_doc`), Thai Langtexte (`th_doc`) und mehrsprachige Mischlangtexte in sieben Sprachen (`mixed_doc`).
- Vergleichsbereich: `charabia` aktiviert im offline-bereitstellbaren Bereich `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (ohne die `japanese`- und `korean`-Features, die beim Bauen das Herunterladen großer Wörterbücher erfordern).
