![Speicherverbrauch und mehrsprachiger Durchsatz: mcut im Vergleich zu etablierten Rust-Tokenisierungsbibliotheken](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplattform: **Apple M2 Max** (`darwin · arm64 · 本机实测 · bench profile (LTO=fat)`), wobei jede Engine in einem isolierten Unterprozess erfasst wird ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Kaltstart (ms) | Permanenter Live-Heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Steady-State-Allokationen |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 Aufrufe / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 Aufrufe / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 Aufruf / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 Aufrufe / 662424 B |

- **Keine Heap-Residency und extrem niedriger RSS:** `mcut-stream` / `mcut-sm` nutzen ausschließlich eine schreibgeschützte Page-Fault-Abbilleitung über `&'static [u8]`, `Init Heap = 0.0 KB` – das spart gegenüber `jieba-rs` (32,5 MB Heap) und `charabia` (44,7 MB Heap) rund eine Zehnerpotenz an physischem Arbeitsspeicher.
- **Keine Heap-Allokationen im Hot Path:** Die Streaming-Schnittstelle `cut_each` führt bei jeder Dokumentsegmentierung `0` Heap-Allokationen aus; `jieba-rs` und `charabia` erzeugen jeweils `1` bzw. tausende Heap-Allokationen pro Aufruf.
- **Vollständige Abdeckung von vereinfachtem und traditionellem Chinesisch sowie Mehrsprachigkeit**: `mcut-stream` und `mcut-sm` unterstützen nativ vereinfachtes Chinesisch, traditionelles Chinesisch, Japanisch, Thai und gemischte Texte in sieben Sprachen; `charabia` enthält unter den Standard-Offline-Features kein Japanisch – siehe [vollständige Testübersicht](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
