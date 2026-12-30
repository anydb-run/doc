![mcut અને મુખ્ય Rust ટોકનિઝેશન લાઇબ્રેરીઓની કોલ્ડ સ્ટાર્ટ, હીપ એલોકેશન અને કુલ સીનિયો ક્કેશન થ્РУЖPUT વિગતો](https://x-0.kdns.fr/lCV2ykMVSeIu7K5qxaXxgWFVs94SZvlpyPo8zrSFkVM)

પરીક્ષણ પર્યાવરણ: **Apple M2 Max** (`darwin · arm64 · સ્થાનિક માપ · bench profile (LTO=fat)`), કંપાઇલેશન કન્ફિગ `profile.bench` (`opt-level = 3, lto = "fat", codegen-units = 1`), દરેક પરીક્ષણમાં 8 ચક્ર વોર્મ-અપ અને સાધારણીકરણ ≥ `350 ms` સુધી.

પરીક્ષણ કોરપસ: `zh_short` (1026 B), `zh_doc` (5934 B), `zht_doc` (2652 B), `zh_search` (5934 B), `ja_doc` (2304 B), `th_doc` (2830 B), `mixed_doc` (3126 B).

### મેમરી અને કોલ્ડ સ્ટાર્ટ ઓવરહેડ

| Engine | Init (ms) | Heap Live (KB) | Heap Peak (KB) | Init Allocs | Max RSS (KB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `mcut-stream` | 15.22 | 0.0 | 0.0 | 0 | 10560 |
| `mcut-sm` | 6.77 | 0.0 | 0.0 | 0 | 5760 |
| `mcut-vec` | 1.80 | 0.0 | 0.0 | 0 | 10560 |
| `mcut-zh` | 0.86 | 0.0 | 0.0 | 0 | 6336 |
| `jieba-rs` | 52.59 | 33273.4 | 33297.4 | 155 | 39376 |
| `charabia` | 106.58 | 45791.6 | 45802.1 | 352329 | 50704 |
| `unicode-seg` | 0.04 | 0.0 | 0.0 | 0 | 2000 |

### દરેક સ્થિતિનો વાહુપ્રવાહ સરખાવો (MB/s, વધુ છે વધુ સારું)

| Engine | zh_short | zh_doc | zht_doc | zh_search | ja_doc | th_doc | mixed_doc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `mcut-stream` | 207.87 | 234.20 | 245.84 | 222.16 | 106.40 | 60.62 | 84.16 |
| `mcut-sm` | 224.52 | 255.18 | 265.73 | 241.00 | 108.23 | 61.13 | 82.80 |
| `mcut-vec` | 183.75 | 212.97 | 224.67 | 204.05 | 100.79 | 59.11 | 80.68 |
| `mcut-zh` | 207.90 | 238.68 | 251.64 | 224.92 | - | - | - |
| `jieba-rs` | 203.59 | 206.29 | 171.57 | 159.87 | - | - | - |
| `charabia` | 28.78 | 24.75 | 26.87 | - | - | 42.06 | 33.12 |
| `unicode-seg` | 143.37 | 103.16 | 105.98 | - | 93.56 | 93.98 | 119.58 |

### સ્થિર અવસ્થા એક-વાર ટોકનાઇઝેશન હિપ એલોકેશન (zh_doc)

| Engine | Allocs / call | Bytes / call |
| --- | ---: | ---: |
| `mcut-stream` | 0 | 0 |
| `mcut-sm` | 0 | 0 |
| `mcut-vec` | 10 | 163680 |
| `mcut-zh` | 0 | 0 |
| `jieba-rs` | 1 | 142416 |
| `charabia` | 2525 | 662424 |
| `unicode-seg` | 0 | 0 |

### સ્ટ્રીમ અને સ્લાઇસ આઉટપુટ સુસંગતતા ચકાસણી

| સ્થિતિ | ટોકન સંખ્યા | cut_each 64-bit આલમ્પ્રિંટ | cut 64-bit આલમ્પ્રિંટ | સુસંગત |
| --- | ---: | --- | --- | --- |
| `zh_short` | 149 | `5933f66f24268cd2` | `5933f66f24268cd2` | PASS |
| `zh_doc` | 1048 | `91ccee723623b9f6` | `91ccee723623b9f6` | PASS |
| `zht_doc` | 490 | `3b8d62f6af91d2bb` | `3b8d62f6af91d2bb` | PASS |
| `zh_search` | 1180 | `cc752f05eb54f13c` | `cc752f05eb54f13c` | PASS |
| `ja_doc` | 412 | `6c6fed1b58378798` | `6c6fed1b58378798` | PASS |
| `th_doc` | 194 | `1a018e1d6291fde1` | `1a018e1d6291fde1` | PASS |
| `mixed_doc` | 318 | `75d6ab296548b535` | `75d6ab296548b535` | PASS |

નોંધ: `mcut-zh` માત્ર સાદું/સામાન્ય ચાઇનિઝ મોડેલો ઇનિશિયલાઇઝ કરે છે; `mcut-stream` અને `mcut-sm` ચાઇનીઝ, જાપાનિઝ, થાઈ ત્રણેય ભાષાના મોડેલો વોર્મ-અપ કરે છે (ક્રમશઃ `lg` અને `sm` શબ્દસંગ્રહ); `charabia` ઓફલાઇન પર્યાવરણમાં `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` ફીચર્સ સક્રિય કરે છે.
