![Vergleich des Speicherbedarfs und des mehrsprachigen Durchsatzes von mcut und gängiger Rust-Tokenizer-Bibliotheken](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplattform: **Apple M2 Max** (`darwin · arm64 · lokaler Test · bench profile (LTO=fat)`), jede Engine wird in einem isolierten Unterprozess erfasst ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Kaltstart (ms) | Residente Live-Heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Allokation im Regelfall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0-mal / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0-mal / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1-mal / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525-mal / 662424 B |

- **Null Heap-Resident und extrem niedrige RSS**: `mcut-stream` / `mcut-sm` nutzen ausschließlich eine `&'static [u8]`-Read-only-Page-Fault-Mapping, `Init Heap = 0.0 KB`, was gegenüber `jieba-rs` (32,5 MB Heap) und `charabia` (44,7 MB Heap) etwa eine Größenordnung an physischem Speicher einspart.
- **Null Heap-Allokationen im Hot-Path**: Die streamende Schnittstelle `cut_each` führt bei jeder Dokumentsegmentierung `0` Heap-Allokationen aus; `jieba-rs` und `charabia` erzeugen pro Durchlauf jeweils `1` bzw. über tausend Heap-Allokationen.
- **Vollständige Abdeckung von vereinfachtem und traditionellem Chinesisch sowie mehrsprachigen Texten**: `mcut-stream` und `mcut-sm` unterstützen nativ vereinfachtes Chinesisch, traditionelles Chinesisch, Japanisch, Thai und gemischte Texte in sieben Sprachen; `charabia` enthält im standardmäßigen Offline-Modus kein Japanisch, siehe [vollständige Testübersicht](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
