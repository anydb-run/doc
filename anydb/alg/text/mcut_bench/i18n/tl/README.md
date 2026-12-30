# mcut_bench

Isang standalone na benchmark evaluation tool na, gamit ang iisang korpus at pamantayan ng optimization sa pag-compile, naghahambing nang pahalang ng throughput, cold-start heap memory, at proseso RSS usage ng [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) sa mga pangunahing Rust tokenization library ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Ang tool na ito ay pang-lokal na evaluation at data collection lamang; hindi ito ipinapubliko palabas。

## Paraan ng Pagpapatakbo

```bash
# Pataasin ang memory at throughput na evaluation ng bawat engine bilang independent na child process
cargo run --profile bench -p mcut_bench

# I-output ang JSON na data collection results para mabago ng SVG charts at document generator
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Mag-generate ng comparison SVG charts at i-write sa Chinese-English na evaluation document
./bench/bench.js --local

# I-print ang Precise / Search na tokenization results ng mga karaniwang Simplified/Traditional Chinese at mixed test sentences
cargo run --profile bench -p mcut_bench -- --sample
```

## Disenyo ng Evaluation

- Process isolation: Ang default na master mode ay nag-derive ng independent na `--worker <engine>` child process para sa bawat engine, upang maiwasan ang cross-contamination ng heap memory at `Max RSS` mula sa mga internal na static cache o naka-load na dictionary ng bawat library。
- Memory statistics: Gamit ang custom `#[global_allocator]` na atomic counter, real-time na nare-cord ang mga live na heap bytes, heap peak, at allocation count, at gamit ang `libc::getrusage` ay kinolekta ang actual na high-water mark na resident set (`Max RSS`)。
- Scenario coverage: Nagsasamang-kumpara ng `mcut-stream` (default na malaking dictionary), `mcut-sm` (maliit na dictionary), `mcut-zh` at mga mainstream baseline, na saklaw ang mga Simplified Chinese short sentences (`zh_short`), Simplified Chinese long documents (`zh_doc`), Traditional Chinese long documents (`zht_doc`), Chinese search mode (`zh_search`), Japanese long documents (`ja_doc`), Thai long documents (`th_doc`), at mixed long document na may pitong wika (`mixed_doc`)。
- Baseline scope: Ang `charabia` ay nag-e-enable ng `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` sa available na saklaw ng offline (hindi kasama ang `japanese` at `korean` features na kailangan ng internet para i-download ang malalaking dictionary sa build time)。
