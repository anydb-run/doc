![mcut र मुख्यधारा Rust टोकनाइजेसन लाइब्रेरीहरूको कोल्ड स्टार्ट, हिप आवंटन र सम्पूर्ण परिदृश्य थ्रुपुट विवरण](https://x-0.kdns.fr/lCV2ykMVSeIu7K5qxaXxgWFVs94SZvlpyPo8zrSFkVM)

परीक्षण वातावरण: **Apple M2 Max** (`darwin · arm64 · स्थानीय मापन · bench profile (LTO=fat)`), कम्पाइलर सेटिङ `profile.bench` (`opt-level = 3, lto = "fat", codegen-units = 1`), प्रत्येक परीक्षणमा ८ फेरियाँ वार्म-अप र स्वयं-कल्यब्रेसन ≥ `350 ms` सम्म।

परीक्षण सामग्री: `zh_short` (1026 B), `zh_doc` (5934 B), `zht_doc` (2652 B), `zh_search` (5934 B), `ja_doc` (2304 B), `th_doc` (2830 B), `mixed_doc` (3126 B)।

### मेमोरी र कल स्टार्ट खर्च

| Engine | Init (ms) | Heap Live (KB) | Heap Peak (KB) | Init Allocs | Max RSS (KB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `mcut-stream` | 15.22 | 0.0 | 0.0 | 0 | 10560 |
| `mcut-sm` | 6.77 | 0.0 | 0.0 | 0 | 5760 |
| `mcut-vec` | 1.80 | 0.0 | 0.0 | 0 | 10560 |
| `mcut-zh` | 0.86 | 0.0 | 0.0 | 0 | 6336 |
| `jieba-rs` | 52.59 | 33273.4 | 33297.4 | 155 | 39376 |
| `charabia` | 106.58 | 45791.6 | 45802.1 | 352329 | 50704 |
| `unicode-seg` | 0.04 | 0.0 | 0.0 | 0 | 2000 |

### विविध परिदृश्यहरूमा थ्रुपुट तुलना (MB/s, बढी राम्रो)

| Engine | zh_short | zh_doc | zht_doc | zh_search | ja_doc | th_doc | mixed_doc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `mcut-stream` | 207.87 | 234.20 | 245.84 | 222.16 | 106.40 | 60.62 | 84.16 |
| `mcut-sm` | 224.52 | 255.18 | 265.73 | 241.00 | 108.23 | 61.13 | 82.80 |
| `mcut-vec` | 183.75 | 212.97 | 224.67 | 204.05 | 100.79 | 59.11 | 80.68 |
| `mcut-zh` | 207.90 | 238.68 | 251.64 | 224.92 | - | - | - |
| `jieba-rs` | 203.59 | 206.29 | 171.57 | 159.87 | - | - | - |
| `charabia` | 28.78 | 24.75 | 26.87 | - | - | 42.06 | 33.12 |
| `unicode-seg` | 143.37 | 103.16 | 105.98 | - | 93.56 | 93.98 | 119.58 |

### स्थिर-अवस्थामा एक्काइ टोकाइजासन ह्युप अलोकेशन (zh_doc)

| Engine | Allocs / call | Bytes / call |
| --- | ---: | ---: |
| `mcut-stream` | 0 | 0 |
| `mcut-sm` | 0 | 0 |
| `mcut-vec` | 10 | 163680 |
| `mcut-zh` | 0 | 0 |
| `jieba-rs` | 1 | 142416 |
| `charabia` | 2525 | 662424 |
| `unicode-seg` | 0 | 0 |

### स्ट्रिमिङ र स्लाइस आउटपुट सुसंगति परीक्षण

| परिदृश्य | टोकन संख्या | cut_each 64-bit फिङ्गरप्रिन्ट | cut 64-bit फिङ्गरप्रिन्ट | सुसंगत |
| --- | ---: | --- | --- | --- |
| `zh_short` | 149 | `5933f66f24268cd2` | `5933f66f24268cd2` | PASS |
| `zh_doc` | 1048 | `91ccee723623b9f6` | `91ccee723623b9f6` | PASS |
| `zht_doc` | 490 | `3b8d62f6af91d2bb` | `3b8d62f6af91d2bb` | PASS |
| `zh_search` | 1180 | `cc752f05eb54f13c` | `cc752f05eb54f13c` | PASS |
| `ja_doc` | 412 | `6c6fed1b58378798` | `6c6fed1b58378798` | PASS |
| `th_doc` | 194 | `1a018e1d6291fde1` | `1a018e1d6291fde1` | PASS |
| `mixed_doc` | 318 | `75d6ab296548b535` | `75d6ab296548b535` | PASS |

विवरण: `mcut-zh` ले केवल सरल/परम्परागत चीनी मोडेल इनिशियलाइज गर्दछ; `mcut-stream` र `mcut-sm` ले चीनी, जापानी, थाइ—तीनै भाषाका मोडेल वार्म-अप गर्दछन् (क्रमशः `lg` र `sm` शब्दसूची); `charabia` ले अफलाइन वातावरणमा `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` फियचरहरू सक्रिय गर्दछ।
