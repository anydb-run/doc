![mcut ir pagrindinių Rust žodžių segmentavimo bibliotekų atminties užimtumo bei daugkalbės pralaidumo palyginimas](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testavimo platforma: **Apple M2 Max** (`darwin · arm64 · 本机实测 · bench profile (LTO=fat)`), kiekvienas variklis duomenis renka izoliuotai atskirame subprocese ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Variklis | Šaltas paleidimas (ms) | Nuolatinis Live krovas (KB) | Maksimalus RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabilios būslos priskyrimas per kartą |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 kartų / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 kartų / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 karta / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 kartos / 662424 B |

- **Nulinis nuolatinis krovas ir labai žemas RSS**: `mcut-stream` / `mcut-sm` naudoja tik `&'static [u8]` skaitymui skirtą puslapių mapavimą, `Init Heap = 0.0 KB`, palyginus su `jieba-rs` (32.5 MB krovas) ir `charabia` (44.7 MB krovas), sutaupoma maždaug viena eilute fizinės atminties.
- **Karštame kelyje – nulinis krovo priskyrimas**: `cut_each` srautinė sąsaja per kiekvieną dokumento skaidymą atlieka `0` krovo priskyrimus; `jieba-rs` ir `charabia` atitinkamai sukuria `1` ir kelis šimtus krovo priskyrimų per kartą.
- **Visapusiškas paprastųjų ir tradicinių kiniškų bei kelių kalbų teksto palaikymas**: `mcut-stream` ir `mcut-sm` natyviai palaiko paprastąjį kinų, tradicinį kinų, japonų, tajų bei septynių kalbų mišrius tekstus; `charabia` offline numatytoje konfigūracijoje japonų kalbą nepalaiko. Išsamesnė informacija – [išsamioje vertinimo detalų lentelėje](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
