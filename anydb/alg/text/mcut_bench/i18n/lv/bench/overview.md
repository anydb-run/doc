![mcut un galveno Rust vārdsegmentētāju atmiņas lietojuma un daudzvalodu caurlaidas salīdzinājums](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testēšanas platforma: **Apple M2 Max**（`darwin · arm64 · vietējais mērījums · bench profile (LTO=fat)`），katrs dzinējs tiek izmērīts atsevišķā apakšprocesā（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）:

| Dzinats | Aukstā palaišana (ms) | Pastāvīgā Live kārta (KB) | Maks. RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabila stāvokļa alokācijas |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 reizes / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 reizes / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 reizi / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 reizes / 662424 B |

- **Nulle kārta pastāvīgā režīmā un ļoti zems RSS**: `mcut-stream` / `mcut-sm` izmanto tikai `&'static [u8]` lasīšanas-neskaitīšanas lapu kļūdas kartēšanu, `Init Heap = 0.0 KB`, ietaupot aptuveni par vienu lieluma kārtu fiziskās atmiņas salīdzinājumā ar `jieba-rs` (32,5 MB kārta) un `charabia` (44,7 MB kārta).
- **Karajā ceļā nulle kārta alokācijas**: `cut_each` straumes interfeiss katras dokumenta sadalīšanas darbā veic `0` kārta alokācijas; `jieba-rs` un `charabia` katru reizi veic attiecīgi `1` un tūkstošiem kārta alokаций.
- **Pilnīgs vienkāršā un tradicionālā ķīniešu, kā arī daudzvalodu pārklājums**: `mcut-stream` un `mcut-sm` natīvi atbalsta vienkāršoto ķīniešu, tradicionālo ķīniešu, japāņu, taizemiešu un jauktu septiņu valodu tekstu; `charabia` bezsaistes noklusējuma funkcijās neietver japāņu valodu, sīkāku informāciju skatiet [pilnīgajā testēšanas pārskatā](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
