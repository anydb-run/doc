![Porównanie mcut z popularnymi bibliotekami tokenizacji Rust pod względem zużycia pamięci i przepustowości wielojęzycznej](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma testowa: **Apple M2 Max** (`darwin · arm64 · test lokalny · bench profile (LTO=fat)`), każdy silnik zbiera dane w odizolowanym podprocesie ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Silnik | Rozruch zimny (ms) | Stały stos Live (KB) | Maks. RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alokacje w stanie ustalonym |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 razy / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 razy / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 raz / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 razy / 662424 B |

- **Zero stałego stosu i ekstremalnie niski RSS**: `mcut-stream` / `mcut-sm` korzysta wyłącznie z mapowania read-only z wadą strony (`&'static [u8]`), `Init Heap = 0,0 KB`, co w porównaniu z `jieba-rs` (stos 32,5 MB) i `charabia` (stos 44,7 MB) oznacza oszczędność rzędu jednego porządu wielkości pamięci fizycznej.
- **Zerowe alokacje na stercie dla gorącej ścieżki**: interfejs strumieniowy `cut_each` wykonuje `0` alokacji na stercie przy każdym podziale dokumentu; `jieba-rs` i `charabia` generują odpowiednio `1` oraz ponad tysiąc alokacji na stercie za każdym razem.
- **Pełne wsparcie dla chińskiego uproszczonego i tradycyjnego oraz wielu języków**: `mcut-stream` i `mcut-sm` natywnie obsługują teksty w chińskim uproszczonym, chińskim tradycyjnym, japońskim, tajskim oraz mieszane teksty w siedmiu językach; `charabia` w domyślnych funkcjach offline nie zawiera obsługi języka japońskiego — szczegóły w [pełnym raporcie z testów](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
