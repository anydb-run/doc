![Porównanie zużycia pamięci i przepustowości wielojęzycznej: mcut a popularne biblioteki tokenizacji Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma testowa: **Apple M2 Max** (`darwin · arm64 · test lokalny · bench profile (LTO=fat)`), dane każdego silnika zbierane są w izolacji w osobnym podprocesie ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Silnik | Rozruch zimny (ms) | Rezydencyjny stos Live (KB) | Maks. RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alokacje (stan ustalony, na wezwanie) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 kolekcji / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 kolekcji / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 kolekcja / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 kolekcji / 662424 B |

- **Zero steka w stanie stałym i ekstremalnie niski RSS**: `mcut-stream` / `mcut-sm` korzystają wyłącznie z mapowania tylko do odczytu z faultingiem na stronie (`&'static [u8]`), `Init Heap = 0.0 KB`, co w porównaniu z `jieba-rs` (32,5 MB steka) i `charabia` (44,7 MB steka) oszczędza około jeden rząd wielkości pamięci fizycznej.
- **Zero alokacji w gorącej ścieżce**: interfejs strumieniowy `cut_each` wykonuje `0` alokacji steka na każde tokenizowanie dokumentu; `jieba-rs` i `charabia` generują odpowiednio `1` oraz tysiące alokacji steka na wezwanie.
- **Pełne pokrycie chińskiego uproszczonego, tradycyjnego i wielu języków**: `mcut-stream` i `mcut-sm` natywnie obsługują teksty w języku chińskim uproszczonym, chińskim tradycyjnym, japońskim, tajskim oraz teksty mieszane w siedmiu językach; `charabia` w domyślnych funkcjach trybu offline nie zawiera języka japońskiego, szczegóły w [pełnym zestawieniu wyników testów](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
