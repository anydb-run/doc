![mcut v porovnaní s hlavnými Rust tokenizačnými knižnicami: spotreba pamäte a multilingválna priepustnosť](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testovacia platforma: **Apple M2 Max** (`darwin · arm64 · lokálne meranie · bench profile (LTO=fat)`), jednotlivé enginy sa zbierajú izolovane v samostatných podprocesoch ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Studený štart (ms) | Trvalá Live pamäť (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alokácie v stabilnom stave |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0× / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0× / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1× / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525× / 662424 B |

- **Nulové trvalé obsadenie heapu a extrémne nízke RSS**: `mcut-stream` / `mcut-sm` používajú výlučne read-only mapovanie strán cez `&'static [u8]`, `Init Heap = 0.0 KB`, čo ušetrí fyzickú pamäť približne o rádovú veľkosť oproti `jieba-rs` (kopa 32.5 MB) a `charabia` (kopa 44.7 MB).
- **Nulové alokácie v horúcej ceste**: streamové rozhranie `cut_each` pri každom rozetínaní dokumentu vykoná `0` alokácií; `jieba-rs` a `charabia` pri každom volaní vytvoria `1` resp. tisíce alokácií.
- **Úplné pokrytie tradičnej aj zjednodušenej čínštiny a viacerých jazykov**: `mcut-stream` a `mcut-sm` natívne podporujú zjednodušenú čínštinu, tradičnú čínštinu, japončinu, thajčinu a texty zmiešané zo siedmich jazykov; `charabia` v predvolených offline funkciách neobsahuje japončinu, podrobnosti sú uvedené v [kompletnom detailnom hodnotení](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
