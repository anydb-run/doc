![ព័ត៌មានលម្អិតអំពីចាប់ផ្តើមត្រជាក់ ការបែងចែកស៊ុត និងអត្រាចម្លងគ្រប់បរិបទ របស់ mcut និងបណ្ណាល័យកាត់ពាក្យ Rust ដ៏ពេញនិយម](https://x-0.kdns.fr/lCV2ykMVSeIu7K5qxaXxgWFVs94SZvlpyPo8zrSFkVM)

បរិយាកាសសាកល្បង៖ **Apple M2 Max**（`darwin · arm64 · សាកល្បងលើម៉ាស៊ីនខ្លួនឯង · bench profile (LTO=fat)`），ការកំណត់កompiler `profile.bench`（`opt-level = 3, lto = "fat", codegen-units = 1`），រាល់ការសាកល្បងសម្រួលមុន 8 វក់ និងសម្របសម្រួលដោយស្វ័យប្រវែងទៅ ≥ `350 ms`។

កូរ៉ុសសាកល្បង៖ `zh_short` (1026 B), `zh_doc` (5934 B), `zht_doc` (2652 B), `zh_search` (5934 B), `ja_doc` (2304 B), `th_doc` (2830 B), `mixed_doc` (3126 B)។

### អតិផរណានិងការចំណាយនៃការចាប់ផ្តើមដ៏ត្រជាក់

| Engine | Init (ms) | Heap Live (KB) | Heap Peak (KB) | Init Allocs | Max RSS (KB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `mcut-stream` | 15.22 | 0.0 | 0.0 | 0 | 10560 |
| `mcut-sm` | 6.77 | 0.0 | 0.0 | 0 | 5760 |
| `mcut-vec` | 1.80 | 0.0 | 0.0 | 0 | 10560 |
| `mcut-zh` | 0.86 | 0.0 | 0.0 | 0 | 6336 |
| `jieba-rs` | 52.59 | 33273.4 | 33297.4 | 155 | 39376 |
| `charabia` | 106.58 | 45791.6 | 45802.1 | 352329 | 50704 |
| `unicode-seg` | 0.04 | 0.0 | 0.0 | 0 | 2000 |

### ការប្រៀបធៀបចរន្តទិន្នន័យគ្រប់ស្ថានភាព (MB/s, កាន់តែខ្ពស់កាន់តែល្អ)

| Engine | zh_short | zh_doc | zht_doc | zh_search | ja_doc | th_doc | mixed_doc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `mcut-stream` | 207.87 | 234.20 | 245.84 | 222.16 | 106.40 | 60.62 | 84.16 |
| `mcut-sm` | 224.52 | 255.18 | 265.73 | 241.00 | 108.23 | 61.13 | 82.80 |
| `mcut-vec` | 183.75 | 212.97 | 224.67 | 204.05 | 100.79 | 59.11 | 80.68 |
| `mcut-zh` | 207.90 | 238.68 | 251.64 | 224.92 | - | - | - |
| `jieba-rs` | 203.59 | 206.29 | 171.57 | 159.87 | - | - | - |
| `charabia` | 28.78 | 24.75 | 26.87 | - | - | 42.06 | 33.12 |
| `unicode-seg` | 143.37 | 103.16 | 105.98 | - | 93.56 | 93.98 | 119.58 |

### ការបែងចែកកំណៅសម្រាប់ការបំបែកពាក្យម្តងនៅស្ថានភាពស្ថិរ (zh_doc)

| Engine | Allocs / call | Bytes / call |
| --- | ---: | ---: |
| `mcut-stream` | 0 | 0 |
| `mcut-sm` | 0 | 0 |
| `mcut-vec` | 10 | 163680 |
| `mcut-zh` | 0 | 0 |
| `jieba-rs` | 1 | 142416 |
| `charabia` | 2525 | 662424 |
| `unicode-seg` | 0 | 0 |

### ការផ្ទៀងផ្ទាត់ភាពស្របត្រូវនៃការវាយន streaming និងការវាយន slice

| ស្ថានភាព | ចំនួន token | cut_each 64-bit អ័ព្ទចន្ទ | cut 64-bit អ័ព្ទចន្ទ | ស្របត្រូវ |
| --- | ---: | --- | --- | --- |
| `zh_short` | 149 | `5933f66f24268cd2` | `5933f66f24268cd2` | PASS |
| `zh_doc` | 1048 | `91ccee723623b9f6` | `91ccee723623b9f6` | PASS |
| `zht_doc` | 490 | `3b8d62f6af91d2bb` | `3b8d62f6af91d2bb` | PASS |
| `zh_search` | 1180 | `cc752f05eb54f13c` | `cc752f05eb54f13c` | PASS |
| `ja_doc` | 412 | `6c6fed1b58378798` | `6c6fed1b58378798` | PASS |
| `th_doc` | 194 | `1a018e1d6291fde1` | `1a018e1d6291fde1` | PASS |
| `mixed_doc` | 318 | `75d6ab296548b535` | `75d6ab296548b535` | PASS |

ការពន្យល់៖ `mcut-zh` ដំណើរការដំបូងតែម៉ូដែលចិនសាមញ្ញ/ចិនប្រពៃណី; `mcut-stream` និង `mcut-sm` សម្រួលមុនម៉ូដែលភាសាទាំងបី (ចិន ជប៉ុន ថៃ) (ជាវាយនយានិ `lg` និង `sm` ឯកឯង); `charabia` ក្នុងបរិយាកាស offline បើកលក្ខណៈ `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition`។
