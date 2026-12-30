![ការប្រៀបធៀបការប្រើស្រាម និងបរិមាណចរន្តពហុភាសារវាស់ mcut ជាមួយក្បួនច្នៃពាក្យ Rust កម្រិត](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

វេទិកាសាកល្បងជាក់ស្តែង៖ **Apple M2 Max**（`darwin · arm64 · សាកល្បងលើម៉ាស៊ីន · bench profile (LTO=fat)`），ម៉ាស៊ីននីមួយៗត្រូវបានប្រមូលទិន្នន័យដោយឡែកក្នុងដំណើរការរងដាច់ដោយឡែក（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）៖

| engine | បើកចាប់ផ្តើម (ms) | Live heap ថេរ (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | ការ alloate ម្តងៗក្នុងស្ថានភាពថេរ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 ដង / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 ដង / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 ដង / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 ដង / 662424 B |

- **Heap ថេរសូន្យ និង RSS ទាបខ្លាំង**៖ `mcut-stream` / `mcut-sm` ប្រើតែ page fault mapping អានតែ តាមរយៈ `&'static [u8]` ប៉ុណ្ណោះ `Init Heap = 0.0 KB` ខ្ចាំង memory ជាក់ស្តែងរាល់ ១ ទិន្នាមន ជាង `jieba-rs`（heap 32.5 MB） ព្រមាត់ `charabia`（heap 44.7 MB）។
- **Hot path alloate heap សូន្យ**៖ interface ស្ទ្រីម `cut_each` ដំណើរការ alloate heap `0` ដងក្នុងការកាត់ដុកូរម្តងៗ៖ `jieba-rs` និង `charabia` កើត alloate heap `1` ដង និងរាប់ពាន់ដងរាល់ដង។
- **គ្របដណ្ដប់ពេញលេញលើអក្សរចិនសាមញ្ញ ចិនប្រពៃណី និងភាសាច្រើន**៖ `mcut-stream`  និង `mcut-sm`  គាំទ្រដោយផ្ទាល់ចំពោះចិនសាមញ្ញ ចិនប្រពៃណី ជប៉ុន ថៃ និងអត្ថបទលាយបញ្ចូលគ្នាចំនួនប្រាំពីរភាសា；`charabia`  ក្រោមលក្ខណៈសម្បត្តិស្តង់ដារពេលមិនតភ្ជាប់អ៊ីនធឺណិត មិនរួមភាសាជប៉ុន សូមមើល[លម្អិតវាយតម្លៃពេញលេញ](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)។
