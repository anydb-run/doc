# mcut

A zero-copy, low-memory, high-throughput tokenization library supporting mixed-script input (Simplified Chinese, Traditional Chinese, Japanese, Thai, etc.), designed for full-text search, hit highlighting, and resource-constrained scenarios.

New words and contemporary social-media buzzwords are naturally segmented without manual rules (e.g., `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For cross-script domain-specific terms such as `C++`, `Rust语言`, `GPT-4o模型`, they can be pinned as atomic tokens directly via a pre-built `.mdict` user dictionary.

Exposes only a unified multilingual auto-detection interface: both the out-of-the-box global instance `MCUT` and the configurable `Cutter::builder()` implement the zero-cost static-dispatch trait `Cut`. The core logic crate `mcut` is fully decoupled from language-partitioned optional model packages (defaults to embedding the large vocabulary; small vocabulary or full exclusion via external mounting are also available); all models are lazily page-mapped on demand through `&'static [u8]` read-only slices, with zero heap allocation at cold start. Inference uses a pure CJK-stack fast path + `fearless_simd` vectorized boundary detection; steady-state `cut_each` incurs zero heap allocation. The entire crate is `#![forbid(unsafe_code)]`.

## Performance Benchmarks

${ ./bench.md }

## Usage and Tokenization Modes

The following example is logically consistent with [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. Out-of-the-box global instance MCUT demonstrating precise, full, and search modes
  let text = "Nanjing Yangtze River Bridge";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Auto-detect mixed scripts, Traditional Chinese, and English/numeric/version identifiers
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85 supports UTF-8 and GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Traditional Chinese and Japanese テスト and Rust 1.85 mixed search engine";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Zero-heap-allocation streaming output while preserving whitespace and punctuation byte offsets
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, World 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Pre-built .mdict zero-copy user dictionary override (supports cross-script proper nouns such as Rust language / GPT-4o model, etc.)
  let owned = OwnedUserDict::from_word_li(["Rust language", "GPT-4o model"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("I like to use Rust language to call the GPT-4o model", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Plug in a new language via LangCut while retaining built-in multilingual mixed routing
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Inspect zero-copy empty-model statistics
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokenization Modes

- `CutMode::Precise`: single-pass optimal segmentation based on point-wise boundary scores, with protection for Thai TCC syllable clusters and user-dictionary hard boundaries.
- `CutMode::Search`: on top of precise terms, supplements dictionary-hit 2/3-character subwords for words longer than 2 characters; long out-of-vocabulary words that miss dictionary subwords are split at weak boundaries by a negative threshold before emitting the original word, improving inverted-index recall for search engines.
- `CutMode::Full`: enumerates all dictionary prefix matches (including cross-script user dictionaries), suitable for dictionary-hit analysis; CJK characters with no dictionary hit fall back to single characters, Japanese to fine-grained script segments, and Thai to TCC clusters.

Non-space-delimited scripts (Korean, English, Russian, Arabic, Greek, Hebrew, Devanagari, etc.) automatically preserve intra-word apostrophes, hyphens, underscores, and thousands/decimal-point connectors in both precise and search modes (e.g., `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); all numerals are uniformly tagged as `TokenKind::Number`.

### Vocabulary Tiering, Package Splitting, and Feature Gating

Model weights are partitioned by "language × scale" into 6 zero-dependency `#![no_std]` data crates, strictly gated via `dep:` for on-demand pull-in; future algorithm-crate upgrades no longer require re-downloading dictionary data. When large and small features for the same language are both enabled (e.g., `--all-features` or mixed multi-crate dependencies), additive priority selects the large vocabulary and the linker's dead-code elimination removes the small one:

| Feature / vocab package | Vocabulary / slot size | Raw size | Compressed download (`gz`) | Held-out eval `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, default) | 158,000 words / 328,032 slots | 4.15 MiB | 2.12 MiB | Simplified Chinese `0.9804` (boundary `0.9930`) · Traditional Chinese `0.9591` |
| `mcut_ja` (`ja`, default) | 60,000 words / 161,960 slots | 2.09 MiB | 1.03 MiB | Japanese `0.9843` (boundary `0.9943`) |
| `mcut_th` (`th`, default) | 35,000 words / 158,360 slots | 1.99 MiB | 1.00 MiB | Thai `0.9214` (boundary `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 words / 101,360 slots | 1.35 MiB | 0.68 MiB | Simplified Chinese `0.9162` (boundary `0.9695`) · Traditional Chinese `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 words / 60,328 slots | 0.82 MiB | 0.39 MiB | Japanese `0.9816` (boundary `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 words / 108,576 slots | 1.37 MiB | 0.68 MiB | Thai `0.9015` (boundary `0.9629`) |

- Default features: `default = ["global", "lg"]` (enables the global `MCUT` and the large vocabularies for `zh`/`ja`/`th`, totaling `8.23 MiB` raw / `4.15 MiB` `gz` download across the three languages).
- Lightweight edge build: `default-features = false, features = ["global", "sm"]` (three languages' small vocabularies total `3.54 MiB` raw / `1.76 MiB` `gz` download).
- Per-language trimming and mixing: supports enabling `zh` alone, or mixing such as `["global", "zh", "ja-sm"]`.
- External zero-embedding: `default-features = false` embeds no model or `MCUT` at all; pair with `Model::from_slice` / `UserDict::from_slice` to zero-copy map runtime `mmap` slices directly; when overriding a language via `Cutter::builder().with_model(model)`, the corresponding built-in `.rodata` pages are never accessed.

## Tokenization Results for Common Chinese Sentences

The following is the measured output of `MCUT` via `mcut_bench -- --sample` on common Chinese ambiguous sentences, Traditional Chinese sentences, and multilingual mixed sentences:

| Source | Precise mode | Search mode |
|---|---|---|
| Nanjing Yangtze River Bridge | Nanjing / Yangtze River Bridge | Nanjing / Nanjing / Yangtze / Bridge / Yangtze River Bridge |
| The married and the not-yet-married | married / 's / and / not yet / married / 's | married / 's / and / not yet / married / 's |
| Study the origin of life | study / life / 's / origin | study / life / 's / origin |
| Table tennis auction finished | table tennis / auction / finished | ping-pong / table tennis / auction / finished |
| On a rainy day keep the guest, the sky keeps the person, not keep | rainy day / keep / guest / day / keep person / not keep | rain / rainy day / rainy day / keep / guest / day / keep person / not keep |
| The female officer of the Industry and Information Technology Department must, every month as she passes through the subordinate offices, personally hand over instructions on the installation of 24-port switches and other technical components | industry / information / female / officer / every month / pass / subordinate / office / all / need / personally / hand over / 24 / port / switch / etc / technical / component / 's / installation / work | industry / information / female / officer / every month / pass / subordinate / office / all / need / personally / hand over / 24 / port / switch / switch / etc / technical / technical / component / 's / installation / work |
| The People's Bank of China announces a cut in the deposit reserve ratio | People's Bank of China / announce / cut / deposit / reserve / ratio | China / Chinese / people / bank / Chinese / People's Bank of China / announce / cut / deposit / prepare / reserve / ratio |
| Rust 1.85 supports UTF-8, GPT-4o and v1.20.3 high-performance full-text search | Rust / 1.85 / supports / UTF-8 / GPT-4o / and / v1.20.3 / high-performance / full-text / search | Rust / 1.85 / supports / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / and / v1.20.3 / v1 / 20 / 3 / performance / high-performance / full-text / search |
| I use C++ and the Rust language to develop a search engine | I / use / C / and / Rust / language / develop / search engine | I / use / C / and / Rust / language / develop / search / index / engine / search engine |
| Today, go to the Nanjing Yangtze River Bridge. Tomorrow, test in Tokyo. | today / go / Nanjing City / Yangtze River Bridge / tomorrow / as for / Tokyo / in / test / do / polite | today / go / Nanjing / Nanjing City / Yangtze / Bridge / Yangtze River Bridge / tomorrow / as for / Tokyo / in / tes / to / test / do / polite |
| Traditional Chinese search engine and artificial intelligence database system | traditional / Chinese / search / engine / and / artificial intelligence / database / system | traditional / Chinese / search / engine / and / artificial / intelligence / artificial intelligence / data / database / system |
| The Taipei City Government promotes high-speed rail and natural language processing technology | Taipei City / government / promote / high-speed rail / and / natural language / processing / technology | Taipei / Taipei City / government / promote / high-speed / rail / high-speed rail / and / natural / language / natural language / processing / technology |
| Traditional Chinese and Japanese テスト and Rust 1.85 mixed search engine | Traditional / Chinese / and / Japanese / テスト / and / Rust / 1.85 / mixed / search / engine | Traditional / Chinese / and / Japanese / テス / スト / テスト / and / Rust / 1.85 / mixed / search / engine |

New words and contemporary social buzzwords are likewise segmented naturally without manual rules (e.g. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For cross-script domain-specific terms such as `C++`, `Rust语言`, and `GPT-4o模型`, you can lock whole words directly via a prebuilt `.mdict` user dictionary (see step 4 in the previous section).

## Algorithm and Design

- Block-vectorized dot-product linear classification (PLC): Drawing on [Vaporetto](https://arxiv.org/abs/2406.17185), tokenization is modeled as linear scoring at each character gap, eliminating the Viterbi lattice and heap-allocated dynamic arrays entirely. The regular path employs a fixed 128-slot contiguous stack buffer with [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefix-trimmed batch boundary detection; pure BMP Chinese short phrases further fall into a minimal stack fast path, decoding directly with 3-byte steps, pre-folding `HAN4` type bias, and—under a mathematically proven guarantee of no `i16` overflow—accumulating via a single-instruction `wrapping_add`, with constant $O(1)$ extra working memory. `Search` mode reuses 2/3-character dictionary hit results recorded into `u64`/`u128` bitmasks during the scoring phase, eliminating a second lookup for long words.
- 8-slot SWAR SwissTable fused prefix trie (`FusedTrie`): Fuses single-character weights, 2/3-gram weights, and two-level dictionary prefix matching into a single static zero-copy structure, validated at load time via fixed slot-group slicing to avoid hot-path segmentation and division overhead. Hot-zone BMP Chinese characters map in one step through a direct-index array to 14-bit compact character IDs; the 4-byte single-character weight table resides in L1 cache; transition slots at depth ≥ 2 employ per-group-of-8 `u64` carryless SWAR 7-bit label parallel comparison, so that ~95% of miss queries terminate after loading the single-character control byte without touching the main slot table; internal nodes additionally carry a 20-bit child bloom filter and 2-bit dictionary strength level bits, paired with 4-character-ahead software prefetch to mask memory access latency.
- SIMD sentence-boundary scanning and cross-script routing: documents without hiragana are fast-judged in bulk via `fearless_simd` `u8x16` to skip sentence-level segmentation entirely; CJK punctuation and fullwidth symbols bypass the Unicode slow-table lookup through interval fast paths; documents containing hiragana combine kana with 515 mutually exclusive Sino-Japanese characters (a compile-time `[u64; 328]` bitmap lookup, `O(1)`) to automatically determine Chinese, Japanese, or intra-sentence mixed segmentation routing.
- Unified zero-cost trait abstraction: `Cut` unifies the `MCUT`, `Cutter`, and `PlcSegmenter` entry points; `LangCut` and `LangPack` extend new languages through the compile-time generic chain `LangChain<L, E>` (or slice/`Vec`), and the zero-size placeholder `NoLang::IS_EMPTY` eliminates redundant branches at compile time.
- `.mcut` and `.mdict` binary formats: `.mcut` (80-byte file header containing 30 bytes of two-level dictionary weights + type table + `FusedTrie`) and `.mdict` (32-byte file header + mixed-script marker + Daciuk minimal acyclic FST) both carry a magic number, load-time bounds checking, and an `ihash::hash32` checksum; once validated, they can be referenced zero-copy.

## Offline Training and Pre-built Dictionaries

Prebuilt dictionaries are continuously iterated, and their corpora update more promptly than traditional static lexicons: in addition to the base corpora `Ultra-FineWeb-zh`, `FineWeb-2`, and Universal Dependencies, they also ingest real-time buzzwords from the real social network [Bluesky](https://bsky.network/), so contemporary neologisms such as `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, and `青鳥` are accurately segmented out of the box.

The complete corpus, crawler, and training tooling are independently hosted at [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank-based social corpus collection (`mcut_train crawl`): combines live streams and topic seeds to build a multilingual follow graph, screens active accounts via topic-sensitive Personalized PageRank (default `min_follower = 10`; for Simplified and Traditional Chinese there is no upper limit—collect as many as possible), filters out low-posting and follow-spamming accounts, then stores them by language in `data/{zh,zh-TW,ja,th}` directories, with one [NestedText](https://nestedtext.org/) (`.nt`) file per person; before writing, it automatically performs within-author original-post deduplication and SimHash deduplication, and supports checkpoint-based incremental updates via `last_rkey`.
- Semantic-hash deduplication (`mcut_train dedup`): uses 64-bit Charikar SimHash with 5-band LSH (Hamming distance ≤ 4 deemed similar) to deduplicate across posts and split into independent sentences, while simultaneously emitting author-tagged corpus streams to measure cross-author distribution.
- Dual-stream unsupervised new-word mining (`mcut_train mine`): fuses multi-shard web corpora with social multi-author corpus streams, combining Min-Split Pointwise Mutual Information (PMI), left/right branch entropy ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), adjacency type count ([Feng et al. 2004](https://aclanthology.org/J04-1004/)), and C-value substring-absorption correction to discover new words, then filters fragments and noise via `filter/*.txt` and manual lexicon audit.
- AutoPhrase POS-boundary + word-level MDL EM self-distillation (`mcut_train em-segment`): drawing on [AutoPhrase](https://arxiv.org/abs/1702.04457) and Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), only high-cohesion new words that pass POS-boundary and word-level MDL compression-gain tests are merged into the vocabulary; 3 rounds of EM Viterbi re-segmentation are performed, then fused with OpenCC (`s2twp`/`s2hk`) and real Traditional-Chinese social neologisms to generate a two-level core/extended vocabulary.
- L1-L2 linear SVM with impact-based pruning (`mcut_train train`): coordinate descent solves the L1-regularized L2-loss linear SVM; high-yield n-grams are selected by frequency-weighted impact $\sum |w| \cdot \sqrt{f}$ and quantized into `.mcut` packages.

When periodic re-crawling of the latest social corpus and dictionary retraining are needed, follow the steps below:

```bash
# 1. Clone the standalone corpus and training repository
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Incrementally crawl the latest Bluesky corpus via PageRank into data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantic-hash dedup, dual-stream new-word mining, EM re-segmentation, and retrain the 6-tier models into mcut_dict
./script/train_all.sh

# 4. Audit newly added OOV vocabulary and compare tokenization between old and new models (append noise words to filter/zh.txt then re-run)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compile the text dictionary into a zero-copy .mdict binary, or inspect model/dictionary statistics
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Performance Benchmark Details

${ ./bench/detail.md }
