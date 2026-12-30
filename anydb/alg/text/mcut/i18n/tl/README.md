# mcut

Walang kopya, mababang memorya, mataas na throughput, sinusuportahan ang mixed-script (Simplified Chinese, Traditional Chinese, Japanese, Thai, atbp.) na tokenization dictionary, nakatuon sa full-text search, highlighting, at resource-constrained na mga scenario.

Ang mga bagong salita at kontemporaryong social media na hot terms ay walang kailangang manual rules para natural na ma-tokenize (hal. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Para sa mga cross-script na technical terms tulad ng `C++`, `Rust语言`, `GPT-4o模型`, maaaring i-lock ng buong salita gamit ang pre-built `.mdict` user dictionary.

Pinapalawak lamang ang unified na multilingual auto-detection interface: ang ready-to-use na global instance na `MCUT` at ang configurable na `Cutter::builder()` ay parehong nagsasanay ng zero-cost static dispatch trait na `Cut`. Ang core logic crate na `mcut` ay ganap na nalalamitan ang mga optional model packs na naka-split bawat wika (default ay embedded na large lexicon, may option ding small lexicon o ganap na pag-alis at external mount); ang lahat ng model ay through `&'static [u8]` read-only slices na on-demand page-fault mapping, zero heap allocation sa cold start, ang inference ay pure Hanzi stack fast-path + `fearless_simd` vectorized boundary detection, steady-state `cut_each` ay zero heap allocation, buong library ay `#![forbid(unsafe_code)]`.

## Pagganap

${ ./bench.md }

## Paggamit at mga Mode ng Tokenization

Ang sumusunod na halimbawa ay may parehong lohika sa [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Ang ready-to-use na global instance na MCUT ay nagpapakita ng exact, full-tokenize, at search mode
  let text = "Puente ng Ilog Yangtze sa Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Awtomatikong pagkilala ng mixed language, Traditional Chinese, at English/number/version identifiers
  let mixed = "Unit test sa code ng Qdrant, Rust 1.85 ay sumusuporta sa UTF-8 at GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Miksal na search engine sa Traditional Chinese, Japanese, at Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Zero heap allocation na streaming output, na may panatidang whitespace at punctuation byte offsets
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, mundo 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Pre-built na .mdict zero-copy user dictionary override (sumusuporta sa mga cross-script na espesyal na salita tulad ng wika ng Rust / modelo ng GPT-4o)
  let owned = OwnedUserDict::from_word_li(["wika ng Rust", "model ng GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Gusto kong gumamit ng wika ng Rust upang tumawag sa model ng GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Paggamit ng LangCut para i-attach ang bago wika, na may panatiling built-in na multilingual mixed routing
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Lungsod ng Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Pagsusuri ng zero-copy empty model statistics
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Mga Mode ng Tokenization

- `CutMode::Precise`: Isang single-pass na optimal na paghihiwalay base sa point-wise boundary scores, na may pantay na proteksyon ng Thai TCC syllable clusters at hard boundaries ng user dictionary.
- `CutMode::Search`: Sa base ng mga precise terms, para sa mga term na mas mahaba kaysa 2 characters, idadagdag ang dictionary-matched na 2/3 character sub-terms; ang mga long OOV terms na hindi hit sa dictionary sub-terms ay hinahati gamit ang negative threshold sa weak boundaries bago i-outputs ang original term, na pinipaganda ang inverted index recall ng search engine.
- `CutMode::Full`: Enumerates ang lahat ng dictionary prefix matches (kasama ang cross-script user dictionary), angkop sa dictionary hit analysis; ang mga Chinese characters na walang dictionary hit ay single-character fallback, Japanese ay fine script segment fallback, Thai ay TCC cluster fallback.

Ang mga non-space-delimited language families (Korean, English, Russian, Arabic, Greek, Hebrew, Devanagari, atbp.) ay awtomatikong nagpapanatili ng intra-word na apostrophe, hyphen, underscore at thousand-separator/decimal-point na koneksyon (hal. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`) sa both na precise at search mode; ang mga numero ay ganap na inilabel bilang `TokenKind::Number`.

### Layered Lexicon Splitting at Feature Trimming

Ang mga model weights ay naka-split sa "language × scale" bilang 6 na zero-dependency `#![no_std]` data crate, na naka-strict gate sa pamamagitan ng `dep:` para sa on-demand retrieval; sa pag-upgrade lang ng algorithm crate sa dala, hindi na kailangan mag-download muli ng dictionary data. Kapag ang large at small feature ng isang wika ay sabay na naka-enable (hal. `--all-features` o mixed dependency mula sa iba), ang additive precedence ay pipili ng large lexicon at ang linker dead-code elimination ay tatanggalin ang small lexicon:

| Feature / Lexicon Pack | Lexicon / Slot Scale | Original Size | Compressed Download (`gz`) | Retained Eval `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, default） | 158,000 salita / 328,032 slot | 4.15 MiB | 2.12 MiB | Simplified Chinese `0.9804`（hangganan `0.9930`）· Traditional Chinese `0.9591` |
| `mcut_ja`（`ja`, default） | 60,000 salita / 161,960 slot | 2.09 MiB | 1.03 MiB | Japanese `0.9843`（hangganan `0.9943`） |
| `mcut_th`（`th`, default） | 35,000 salita / 158,360 slot | 1.99 MiB | 1.00 MiB | Thai `0.9214`（hangganan `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 salita / 101,360 slot | 1.35 MiB | 0.68 MiB | Simplified Chinese `0.9162`（hangganan `0.9695`）· Traditional Chinese `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 salita / 60,328 slot | 0.82 MiB | 0.39 MiB | Japanese `0.9816`（hangganan `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 salita / 108,576 slot | 1.37 MiB | 0.68 MiB | Thai `0.9015`（hangganan `0.9629`） |

- Default na feature: `default = ["global", "lg"]`（nagpapagana ng global na `MCUT` at malalaking vocabulary ng `zh`/`ja`/`th`, kabuuang `8.23 MiB` raw / `4.15 MiB` `gz` download para sa tatlong wika）。
- Light na edge build: `default-features = false, features = ["global", "sm"]` (tatlóng wika na maliit na word lists ay `3.54 MiB` raw / `1.76 MiB` `gz` download).
- Language-based trimming at mixing: sumusuporta ang single `zh` na lang, o mixed tulad ng `["global", "zh", "ja-sm"]`.
- External zero-embedding: `default-features = false` ay walang embedded model at `MCUT` sa lahat, kasama ang `Model::from_slice` / `UserDict::from_slice` para sa direct zero-copy runtime `mmap` slice mapping; kapag ginamit ang `Cutter::builder().with_model(model)` para i-override ang isang wika, ang koresponding na built-in `.rodata` page ay ganap na hindi ginagaling.

## Epekto ng Tokenization sa Mga Karaniwang Chinese na Sentence

Ang mga sumusunod ay `mcut_bench -- --sample` na actual na output ng `MCUT` sa mga karaniwang ambiguous Chinese sentences, Traditional Chinese, at multilingual mixed sentences:

| Original | Precise Mode | Search Mode |
|---|---|---|
| Puente ng Ilog Yangtze sa Nanjing | Lungsod ng Nanjing / Puente ng Ilog Yangtze | Nanjing / Lungsod ng Nanjing / Ilog Yangtze / Malaking Puente / Puente ng Ilog Yangtze |
| Ang mga ikinasal at ang mga hindi pa ikinasal | ikinasal / na / at / hindi pa / ikinasal / na | ikinasal / na / at / hindi pa / ikinasal / na |
| Pananaliksik sa pinagmulan ng buhay | Pananaliksik / buhay / ng / pinagmulan | Pananaliksik / buhay / ng / pinagmulan |
| Tapos na ang subasta ng bola ng ping pong | Bola ng ping pong / subasta / tapos | Ping pong / bola ng ping pong / subasta / tapos |
| Araw ng ulan iwan ang bisita araw iwan o huwag iwan | Araw ng ulan / iwan / bisita / araw / iwan ang tao / huwag iwan | Ulan / Araw ng ulan / Araw ng ulan / iwan / bisita / araw / iwan ang tao / huwag iwan |
| Tuwing buwan ang kagawad ay lumalampas sa babaang seksyon at ipinaaliwanag sa sariling bibig ang pagsasaklay ng 24-yunit na switch at iba pang teknikal na komponente | Trabaho / Impormasyon / Virgin / Kagawad / Tuwing buwan / Lumalampas / Babaang / Seksyon / Lahat / Kailangan / Sa sariling bibig / Ipaliwanag / 24 / Yunit / Switch / Atbp / Teknikal / Komponente / ng / Pagsasaklay / Gawain | Trabaho / Impormasyon / Virgin / Kagawad / Tuwing buwan / Lumalampas / Babaang / Seksyon / Lahat / Kailangan / Sa sariling bibig / Ipaliwanag / 24 / Yunit / Pagpapaksa / Switch / Atbp / Teknolohiya / Teknikal / Komponente / ng / Pagsasaklay / Gawain |
| Inanunsyo ng People's Bank of China ang pagbaba ng ratio ng reserbang deposito | People's Bank of China / inanunsyo / pagbaba / deposito / reserba / ratio | Tsina / kababayan / mamamayan / bangko / Tsino / People's Bank of China / inanunsyo / pagbaba / deposito / paghahanda / reserba / ratio |
| Sinusuportahan ng Rust 1.85 ang UTF-8, GPT-4o at ang mataas na pagganap na buong-tekstong paghahanap ng v1.20.3 | Rust / 1.85 / sinusuportahan / UTF-8 / GPT-4o / at / v1.20.3 / mataas na pagganap / buong teksto / paghahanap | Rust / 1.85 / sinusuportahan / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / at / v1.20.3 / v1 / 20 / 3 / pagganap / mataas na pagganap / buong teksto / paghahanap |
| Gumagamit ako ng C++ at wika ng Rust upang lumikha ng search engine | Ako / Gumagamit / C / At / Rust / Wika / Lumikha / Search engine | Ako / Gumagamit / C / At / Rust / Wika / Lumikha / Hanapin / Indise / Engine / Search engine |
| Ngayon ay pupunta ako sa Jangtse River Bridge sa Nanjing. Bukas naman ay magte-test ako sa Tokyo. | Ngayon / pupunta / sa Nanjing / Jangtse River Bridge / bukas / ay / Tokyo / sa / test / gawin / ko / | Ngayon / pupunta / sa Nanjing / Nanjing / Jangtse / River / Bridge / Jangtse River Bridge / bukas / ay / Tokyo / sa / Tes / to / test / gawin / ko / |
| Sistema ng database ng artificial intelligence at Traditional Chinese search engine | Traditional / Chinese / I-search / Engine / At / Artificial intelligence / Database / Sistema | Traditional / Chinese / I-search / Engine / At / Artificial / Intelligence / Artificial intelligence / Data / Database / Sistema |
| Itutulak ng Gobyerno ng Lungsod ng Taipei ang high-speed rail at teknolohiya ng natural language processing | Lungsod ng Taipei / Gobyerno / Itutulak / High-speed rail / At / Natural language / Pagproseso / Teknolohiya | Taipei / Lungsod ng Taipei / Gobyerno / Itutulak / Mabilis / Riles / High-speed rail / At / Natural / Wika / Natural language / Pagproseso / Teknolohiya |
| Tradisyonal na Tsino at Hapones na pagsubok at Rust 1.85 hybrid search engine | Tradisyonal / na / Tsino / at / Hapones / wika / pagsubok / at / Rust / 1.85 / hybrid / paghahanap / makina | Tradisyonal / na / Tsino / at / Hapones / wika / pag / su / pagsubok / at / Rust / 1.85 / hybrid / paghahanap / makina |

Ang mga bagong salita at kontemporaryong social trending terms ay natural ding nase-segment nang walang manu-manong panuntunan (hal. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Para sa mga cross-script na domain-specific na termino tulad ng `C++`, `Rust语言`, `GPT-4o模型`, maaaring direktang i-lock ang buong salita sa pamamagitan ng prebuilt na `.mdict` user dictionary (tingnan ang hakbang 4 sa nakaraang seksyon).

## Algorithm at Design

- Block na may vectorized na dot-product linear classification (PLC): sumisaila sa [Vaporetto](https://arxiv.org/abs/2406.17185) na nagmo-model ng tokenization bilang linear scoring bawat character gap, ganap na tinanggihan ang Viterbi lattice at heap dynamic arrays. Ang karaniwang path ay gumagamit ng fixed na 128-slot na contiguous na stack buffer at [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefix pruning na batch boundary determination; ang purong BMP na Chinese na maikling pangungusap ay karagdagang lumalagpas sa minimal na stack fast path, direktang nagdedecode sa 3-byte stride, na-advance-fold ang `HAN4` type bias, at sa ilalim ng matematikong patunayang walang `i16` overflow, gumagamit ng single-instruction `wrapping_add` accumulation, ang extra working memory ay constant $O(1)$. Ang `Search` mode ay muling gumagamit ng 2/3-word na dictionary hit results na narecord sa scoring stage sa `u64`/`u128` bitmask, upang maiwasan ang secondary lookup ng mahahabang mga salita.
- 8-slot na SWAR SwissTable fused prefix tree (`FusedTrie`): nagf-fuse ng single-character weight, 2/3-gram weight, at dual-level dictionary prefix matching sa isang static zero-copy structure, at naka-validate sa fixed slot group slice sa loading time, upang maiwasan ang hot path segmentation at division overhead. Ang hot zone na BMP Chinese characters ay isang-hakbang na naka-map sa 14-bit compact character ID gamit ang direct addressing array; ang 4-byte single-character weight table ay naka-reside sa L1 cache; ang depth ≥ 2 na transition slots ay gumagamit ng per-group 8-slot na `u64` carryless SWAR 7-bit tag parallel comparison, tungkol sa 95% ng miss queries ay humihinto pagkatapos i-load ang single-character control byte nang hindi tumatagos sa main slot table; ang internal nodes ay may dagdag na 20-bit child Bloom filter at 2-bit vocabulary strong/weak level bits, kasama ang 4-character na software prefetch upang i-mask ang memory access latency.
- SIMD Sentence Boundary Scanning at Cross-Script Routing: Ang mga walang kana kana document ay through `fearless_simd` `u8x16` na full-segment fast check ay direkta na nilalaktad ang per-sentence splitting; ang CJK punctuation at fullwidth symbols ay through range fast-path na iwas sa Unicode slow table lookup; ang mga may kana document ay kasama ang kana at 515 Japanese-Chinese mutually exclusive Hanzi (`O(1)` compile-time `[u64; 328]` bitmap lookup) para sa automatic detection ng Chinese, Japanese, o intra-sentence mixed segment routing.
- Unified zero-cost trait abstraction: Ang `Cut` ay nag-uunify ng `MCUT`, `Cutter`, `PlcSegmenter` na mga entry point; ang `LangCut` at `LangPack` ay nag-e-expand ng bago wika through compile-time generic chain na `LangChain<L, E>` (o slice/`Vec`); ang zero-size placeholder na `NoLang::IS_EMPTY` ay ginagawa ng compiler natanggalin ang redundant branches sa compile-time.
- `.mcut` at `.mdict` binary formats: Ang `.mcut` (80-byte file header na may 30-byte dual-level dictionary weights + type table + `FusedTrie`) at `.mdict` (32-byte file header + mixed-script marker + Daciuk minimal acyclic FST) ay parehong may magic number, load-time bounds check at `ihash::hash32` checksum; kapag dumating ang checksum ay maaaring i-reference nang zero-copy.

## Offline Training at Pre-built Dictionary

Patuloy na ina-update ang mga prebuilt na diksyunaryo, at mas napapanahon ang corpus kaysa sa tradisyonal na static na word list: bukod sa `Ultra-FineWeb-zh`, `FineWeb-2`, at Universal Dependencies na base corpus, konektado rin ito sa totoong social network ng [Bluesky](https://bsky.network/) para sa real-time na trending terms, kaya ang mga kontemporaryong bagong salita tulad ng `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` ay tumpak nang nase-segment agad kapag ginamit.

Ang buong corpus, crawlers, at training tools ay indibidwal na naka-host sa [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Pagkuha ng social corpus batay sa PageRank (`mcut_train crawl`): pinagsasama ang live stream at topic seeds upang bumuo ng multilingguwal na follow relationship graph, sinasala ang mga aktibong account gamit ang topic-sensitive Personalized PageRank (default `min_follower = 10`, walang cap para sa Simplified/Traditional Chinese—kunin lahat ng available), at pagkatapos i-filter ang mga account na kakaunti ang post at follow-spam, iniimbak ayon sa direktoryo ng wika sa `data/{zh,zh-TW,ja,th}` na may isang [NestedText](https://nestedtext.org/) (`.nt`) na file bawat tao; bago isulat, awtomatikong nagsasagawa ng deduplication ng original na post sa loob ng isang author at SimHash, at sinusuportahan ang incremental na update mula sa checkpoint gamit ang `last_rkey`.
- Semantic hash deduplication (`mcut_train dedup`): gamit ang 64-bit na Charikar SimHash at 5-segment na LSH (Haming distance na hindi higit sa 4 para sa similarity detection) para sa cross-post deduplication at paghihiwa ng independent na sentences, kasabay na output ng author-identified na corpus stream para sukatin ang cross-author distribution.
- Dual-stream na unsupervised na new word mining (`mcut_train mine`): pinagsasama ang multi-shard na web corpus at social multi-author na corpus stream, pagsasama-ayos ng Min-Split na mutual information (PMI), left-right branching entropy ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), adjacency type count ([Feng et al. 2004](https://aclanthology.org/J04-1004/)), at C-value substring absorption correction para hanapin ang mga bagong salita, at pinapasa sa `filter/*.txt` at manual word list audit para alisan ang mga fragment at noise.
- AutoPhrase na POS boundary + word-level MDL EM self-distillation (`mcut_train em-segment`): nakabatay sa [AutoPhrase](https://arxiv.org/abs/1702.04457) at Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), lamang ang mga high-cohesion na bagong salita na tumawag sa POS boundary at word-level MDL compression gain test ang idinadagdag sa word list, 3-round na EM Viterbi re-tokenization, at sa pamamagitan ng OpenCC (`s2twp`/`s2hk`) at real Traditional Chinese na social new words, na-generate ng dual-level na core/extended word list.
- L1-L2 na linear SVM at impact pruning (`mcut_train train`): coordinate descent para sa L1-regularized L2-loss na linear SVM, frequency-weighted na impact $\sum |w| \cdot \sqrt{f}$ para piliin ang mga high-yield na n-grams at i-quantify, i-package bilang `.mcut`.

Kung kailangang regular na ma-scrape ang pinakabagong social corpus at i-retrain ang diktisyuneryo, sundin ang mga sumusunod na hakbang:

```bash
# 1. Klonehin ang indibidwal na corpus at training repo
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank-based na incremental scraping ng pinakabagong Bluesky corpus pa data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantic hash dedup, dual-stream new word mining, EM re-tokenization, at retraining ng 6 model tiers pa mcut_dict
./script/train_all.sh

# 4. I-audit ang mga bagong OOV word list at comparison ng tokenization ng lumang at bagong model (idagdag ang mga noise words sa filter/zh.txt at re-run na lang)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. I-compile ang text dictionary bilang zero-copy .mdict binary dictionary, o tingnan ang model/dictionary stats
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detalye ng Pagganap

${ ./bench/detail.md }
