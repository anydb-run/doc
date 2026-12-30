![ମୁଖ୍ୟ Rust ଟୋକାନାଇଜେସନ ଲାଇବ୍ରେରୀ ସହ mcut ର ମେମୋରି ଉପୟୋଗ ଓ ବହୁଭାଷା ଥ୍ରୁପୁଟ ତୁଳନା](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

ପ୍ରାୟୋଗିକ ପରୀକ୍ଷଣ ପ୍ଲାଟଫର୍ମ: **Apple M2 Max**（`darwin · arm64 · ସ୍ଥାନୀୟ ପରୀକ୍ଷଣ · bench profile (LTO=fat)`），ପ୍ରତ୍ୟେକ ଇଞ୍ଜିନ୍ ସ୍ୱାଧୀନ ଉପ-ପ୍ରକ୍ରିୟାରେ ଅଲଗା କରି ତଥ୍ୟ ସଂଗ୍ରହ କରାଯାଇଛି（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| ଇନ୍ଜିନ୍ | ଠାର୍ଡ୍-ଷ୍ଟାର୍ଟ (ms) | ନିଃସ୍ଥ Live ହିଅପ୍ (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | ସ୍ଥିର-ଅବସ୍ଥା ପ୍ରତି ଅଲୋକେସନ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 ଥର / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 ଥର / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 ଥର / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 ଥର / 662424 B |

- **ଶୂନ-ହିଅପ୍ ନିଃସ୍ଥତା ଏବଂ ଅତ୍ୟନ୍ତ ନିମ୍ନ RSS**：`mcut-stream` / `mcut-sm` କେବଳ `&'static [u8]` read-only page-fault mapping ଦ୍ୱାରା କାର୍ଯ୍ୟ କରେ，`Init Heap = 0.0 KB`，`jieba-rs`（32.5 MB ହିଅପ୍）ଏବଂ `charabia`（44.7 MB ହିଅପ୍）ତୁଳନାରେ ପ୍ରାୟ ଏକ ସ୍ତର physical memory ସ୍ୱାଧୀନ କରେ।
- **ଗରମ୍-ପାଥ୍ ଶୂନ-ହିଅପ୍-ଅଲୋକେସନ**：`cut_each` streaming interface ପ୍ରତ୍ୟେକ document segmentation ରେ `0` heap allocation କରେ；`jieba-rs` ଓ `charabia` କ୍ରମଶଃ `1` ଓ ହଜାରଗୁଡ଼ିଏ heap allocation ସୃଷ୍ଟି କରେ।
- **ସରଳୀକୃତ ଓ ପାରମ୍ପରିକ ଚୀନୀ ସହ ବହୁଭାଷାକୁ ସମ୍ପୂର୍ଣ୍ଣ ସମର୍ଥନ**：`mcut-stream` ଓ `mcut-sm` ସରଳୀକୃତ ଚୀନୀ, ପାରମ୍ପରିକ ଚୀନୀ, ଜାପାନୀ, ଥାଇ ଏବଂ ସାତ ଭାଷାର ମିଶ୍ରିତ ପାଠ୍ୟକୁ ମୂଳରୁ ସମର୍ଥନ କରେ; `charabia` ଅଫ୍‌ଲାଇନ୍ ଡିଫଲ୍ଟ ବୈଶିଷ୍ଟ୍ୟରେ ଜାପାନୀ ଭାଷା ଅନ୍ତର୍ଭୁକ୍ତ ନୁହେଁ, ବିସ୍ତୃତ ମୂଲ୍ୟାୟନ ବିବରଣୀ ପାଇଁ ଦେଖନ୍ତୁ[ସମ୍ପୂର୍ଣ୍ଣ ମୂଲ୍ୟାୟନ ବିବରଣୀ](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)।
