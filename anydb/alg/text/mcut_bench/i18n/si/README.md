# mcut_bench

සමාන භාෂා සංග්‍රහයක් සහ එකම කම්පයිල් ඔප්ටිමයිසේෂන් ප්‍රමිතීන් යටතේ [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) සහ ප්‍රධාන Rust වචන විභජන ලයිබ්‍රරි ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) අතර කාර්යසාධනය, ශීත ආරම්භයේදී භාවිත කරන ස්ටැක් මතකය සහ ප්‍රොසෙස් RSS පරිභෝජනය තිරස්ව සංසන්දනය කරන ස්වාධීන මූලාශ්‍ර පරීක්ෂණ මෙවලමක්.

මෙම මෙහෙවලය local එක්වරමින සහ දත්ත අඩවීම් සඳහා පාවදුරා පමණි; බාහිරයට release නොකරනවා.

## පාවදුරා

```bash
# සියලුම engine සඳහා ස්වාධීන sub-process memory සහ throughput එක්වරමින
cargo run --profile bench -p mcut_bench

# SVG chart සහ document generator පාවදුරාට JSON අඩවුම් ප්‍රතිඵල නිකුත් කිරීම
cargo run --profile bench -p mcut_bench -- --json data/local.json

# comparison SVG chart ජනනය කර සහ Simplified/Traditional Chinese එක්වරමින ලේඛනයට ලියා ඇඟවීම
./bench/bench.js --local

# සමාජික Simplified/Traditional Chinese සහ mixed test sentence සඳහා Precise / Search tokenization ප්‍රතිඵල ප්‍රිත් කිරීම
cargo run --profile bench -p mcut_bench -- --sample
```

## එක්වරමින නිර්මාණය

- Process isolation: default master mode, සෑම engine එකකටම ස්වාධීන `--worker <engine>` sub-process ජනනය කරනවා; library එකක internal static cache හෝ loaded dictionary වෙනත් library එකක heap memory හා `Max RSS` contaminate කරනවා නැති වෙනවා.
- Memory statistics: custom `#[global_allocator]` atomic counter පාවදුරා real-time heap live bytes, heap peak, allocation count අඩවනවා; `libc::getrusage` පාවදුරා system actual high-water mark resident set (`Max RSS`) අඩවනවා.
- Scenario coverage: `mcut-stream` (default large dictionary), `mcut-sm` (small dictionary), `mcut-zh` සහ mainstream baseline එකට ඒකකින් පාවදුරනවා; Simplified Chinese short sentences (`zh_short`), Simplified Chinese long text (`zh_doc`), Traditional Chinese long text (`zht_doc`), Chinese search mode (`zh_search`), Japanese long text (`ja_doc`), Thai long text (`th_doc`), සහ seven-language mixed long text (`mixed_doc`) include කරනවා.
- Baseline range: offline available range එකේ `charabia` enable කරනවා `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (`japanese` සහ `korean` features exclude කරනවා; build time එකේ network download large dictionary අවශ්‍යයි).
