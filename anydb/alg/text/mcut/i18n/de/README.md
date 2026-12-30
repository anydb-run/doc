# mcut

Zero-Copy, geringer Speicherbedarf, hoher Durchsatz, Tokenisierungsbibliothek für gemischte Mehrsprachigkeit (vereinfachtes Chinesisch, traditionelles Chinesisch, Japanisch, Thailändisch usw.), ausgerichtet auf Volltextsuche, Hervorhebungspositionierung und ressourcenbeschränkte Szenarien.

Neue Wörter und aktuelle soziale Modewörter lassen sich ohne manuelle Regeln natürlich segmentieren (z. B. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Für skriptübergreifende Fachbegriffe wie `C++`, `Rust语言`, `GPT-4o模型` können ganze Wörter direkt über ein vorkompiliertes `.mdict`-Benutzerwörterbuch fixiert werden.

Exposes only a unified multilingual auto-detection interface: the ready-to-use global instance `MCUT` and the configurable `Cutter::builder()` both implement the zero-cost statically-dispatched trait `Cut`. The core logic crate `mcut` is fully decoupled from the optional, language-specific model packages (large vocabularies are embedded by default; small vocabularies or complete removal with external mounting are also available); all models are mapped on demand via page-fault mapping as read-only `&'static [u8]` slices, achieving zero heap allocation on cold start. Inference uses a pure CJK-character stack fast path + `fearless_simd` vectorized boundary detection, steady-state `cut_each` incurs zero heap allocation, and the entire library enforces `#![forbid(unsafe_code)]`.

## Performance Benchmarks

${ ./bench.md }

## Usage and Tokenization Modes

Das folgende Beispiel folgt derselben Logik wie [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. The ready-to-use global instance MCUT demonstrates precise, full, and search modes
  let text = "Nanjings Bürgermeisterbrücke";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatically identifies mixed scripts, Traditional Chinese, and English/number/version identifiers
  let mixed = "Qdrants Code für Unit-Tests, Rust 1.85 unterstützt UTF-8 und GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Traditionelle chinesische Suchmaschine mit Japanisch-Tests und Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Zero-heap-allocation streaming output, preserving byte offsets for whitespace and punctuation
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hallo, Welt 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Vorab erstellte .mdict-Nullkopie-Benutzerwörterbuch-Überschreibung (unterstützt sprachübergreifende Fachbegriffe wie Rust / GPT-4o-Modell)
  let owned = OwnedUserDict::from_word_li(["Rust-Sprache", "GPT-4o-Modell"]).expect("gültiges Benutzerwörterbuch");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Ich nutze Rust, um das GPT-4o-Modell aufzurufen", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Integrate new languages via LangCut while retaining built-in multilingual mixed routing
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hallo ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. View statistics of a zero-copy empty model
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokenization Modes

- `CutMode::Precise`: Single-pass optimal segmentation based on point-wise boundary scores, balancing Thai TCC syllable-cluster protection with user-dictionary hard boundaries.
- `CutMode::Search`: On top of precise words, supplements 2/3-character subwords from dictionary hits for words longer than 2 characters; long out-of-vocabulary words whose subwords miss the dictionary are split at weak boundaries using a negative threshold before the original word is emitted, improving inverted-index recall for search engines.
- `CutMode::Full`: Enumerates all dictionary prefix matches (including cross-script user dictionaries), suitable for dictionary-hit analysis; CJK characters without dictionary hits fall back to single-character segmentation, Japanese to fine-grained script spans, and Thai to TCC clusters.

Non-space-delimited language families (Korean, English, Russian, Arabic, Greek, Hebrew, Devanagari, etc.) automatically preserve intra-word apostrophes, hyphens, underscores, and thousands/decimal-point joins in precise and search modes (e.g. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); numbers are uniformly tagged as `TokenKind::Number`.

### Vocabulary Layering, Package Splitting, and Feature Trimming

Model weights are split by "language × scale" into 6 zero-dependency `#![no_std]` data crates, strictly gated via `dep:` for on-demand pulling; when only the algorithm crate is upgraded in the future, vocabulary data does not need to be re-downloaded. When both large and small features for the same language are enabled simultaneously (e.g. `--all-features` or mixed multi-crate dependencies), the additive large vocabulary takes precedence and the linker eliminates the small vocabulary via dead-code elimination:

| Feature / Vocab Package | Vocab / Slot Size | Raw Size | Compressed Download (`gz`) | Retained Benchmark `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, Standard） | 158.000 Wörter / 328.032 Slots | 4,15 MiB | 2,12 MiB | Vereinfacht `0.9804`（Grenzwert `0.9930`）· Traditionell `0.9591` |
| `mcut_ja`（`ja`, Standard） | 60.000 Wörter / 161.960 Slots | 2,09 MiB | 1,03 MiB | Japanisch `0.9843`（Grenzwert `0.9943`） |
| `mcut_th`（`th`, Standard） | 35.000 Wörter / 158.360 Slots | 1,99 MiB | 1,00 MiB | Thai `0.9214`（Grenzwert `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48.000 Wörter / 101.360 Slots | 1,35 MiB | 0,68 MiB | Vereinfacht `0.9162`（Grenzwert `0.9695`）· Traditionell `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25.000 Wörter / 60.328 Slots | 0,82 MiB | 0,39 MiB | Japanisch `0.9816`（Grenzwert `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24.000 Wörter / 108.576 Slots | 1,37 MiB | 0,68 MiB | Thai `0.9015`（Grenzwert `0.9629`） |

- Standard-Features: `default = ["global", "lg"]`（aktiviert die globale `MCUT`- und `zh`/`ja`/`th`-Großwortliste, dreisprachig insgesamt `8.23 MiB` roh / `4.15 MiB` `gz`-Download）。
- Leichtgewichtiger Edge-Build: `default-features = false, features = ["global", "sm"]` (kleine Wortlisten für alle drei Sprachen zusammen `3.54 MiB` roh / `1.76 MiB` `gz`-Download).
- Per-language trimming and mixing: supports enabling only `zh`, or mixing such as `["global", "zh", "ja-sm"]`.
- Zero external embedding: `default-features = false` embeds no models or `MCUT` at all; combined with `Model::from_slice` / `UserDict::from_slice` to directly zero-copy map runtime `mmap` slices; when overriding a language via `Cutter::builder().with_model(model)`, the corresponding built-in `.rodata` pages are never accessed.

## Tokenization Results for Common Chinese Sentences

The following are measured `MCUT` outputs from `mcut_bench -- --sample` on common ambiguous Chinese sentences, Traditional Chinese sentences, and multilingual mixed-script sentences:

| Source Text | Precise Mode | Search Mode |
|---|---|---|
| Nanjings Bürgermeisterbrücke | Nanjings / Bürgermeisterbrücke | Nanjing / Nanjings / Yangtze / Brücke / Bürgermeisterbrücke |
| Verheiratete und noch nicht Verheiratete | verheiratet / - / und / noch nicht / verheiratet / - | verheiratet / - / und / noch nicht / verheiratet / - |
| Die Herkunft des Lebens erforschen | erforschen / Leben / s / Herkunft | erforschen / Leben / s / Herkunft |
| Tischtennbälle sind ausverkauft | Tischtennis / Auktion / abgelaufen | Ping / Tischtennis / Auktion / abgelaufen |
| Regentag Gast halt Tag halt Mensch halt oder nicht | Regentag / halt / Gast / Tag / Gasthalten / nichthalten | Regen / Regentag / Regentag / halt / Gast / Tag / Gasthalten / nichthalten |
| Die ICST-Agentin muss sich persönlich jeden Monat den untergeordneten Abteilungen die Installation von 24 Switches und anderen technischen Geräten vor Ort erklären | IC / ST / Jungfer / Beamtin / monatlich / durch / untergeordnet / Abteilung / alle / muss / mündlich / erklären / 24 / Stück / Switch / etc. / technisch / Gerät / e / Installation / Arbeit | IC / ST / Jungfer / Beamtin / monatlich / durch / untergeordnet / Abteilung / alle / muss / mündlich / erklären / 24 / Stück / Wech / Switch / etc. / Technik / technisch / Gerät / e / Installation / Arbeit |
| Die Volksbank Chinas kündigt die Senkung der Reservepflichtquote an | Volksbank Chinas / kündigt / Senkung / Reserve / Pflicht / Quote | China / Chinesen / Volk / Bank / Chinese / Volksbank Chinas / kündigt / Senkung / Reserve / Pflicht / Pflichtquote / Quote |
| Rust 1.85 unterstützt UTF-8, GPT-4o und v1.20.3 für hochperformante Volltextsuche | Rust / 1.85 / unterstützt / UTF-8 / GPT-4o / und / v1.20.3 / Hochleistung / Volltext / Suche | Rust / 1.85 / unterstützt / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / und / v1.20.3 / v1 / 20 / 3 / Leistung / Hochleistung / Volltext / Suche |
| Ich entwickle Suchmaschinen in C++ und Rust | ich / nutze / C / und / Rust / Sprache / entwickle / Suchmaschine | ich / nutze / C / und / Rust / Sprache / entwickle / Suche / Index / Engine / Suchmaschine |
| Heute gehe ich zur Nanjing-Yangtze-Brücke. Morgen teste ich in Tōkyō. | heute / gehe / Nanjings / Yangtzebrücke / morgen / Partikel / Tōkyō / Partikel / Test / mache / Politenheitspartikel | heute / gehe / Nanjing / Nanjings / Yangtze / Brücke / Yangtzebrücke / morgen / Partikel / Tōkyō / Partikel / Tes / t / Test / mache / Politenheitspartikel |
| Traditionelle chinesische Suchmaschine und KI-Datenbanksystem | traditionell / chinesisch / Suche / Engine / und / Künstliche_Intelligenz / Datenbank / System | traditionell / chinesisch / Suche / Engine / und / künstlich / Intelligenz / Künstliche_Intelligenz / Daten / Datenbank / System |
| Die Stadtregierung Taipeh fördert Hochgeschwindigkeitsbahn und natürliche Sprachverarbeitung | Taipeh / Regierung / fördert / Hochgeschwindigkeitsbahn / und / natürliche_Sprache / Verarbeitung / Technologie | Tai / Taipeh / Regierung / fördert / hoch / schnell / Hochgeschwindigkeitsbahn / und / natürlich / Sprache / natürliche_Sprache / Verarbeitung / Technologie |
| Traditionelles Chinesisch und Japanisch-テスト sowie Rust 1.85 gemischte Suchmaschine | Traditionell / Chinesisch / und / Japan / Sprache / テスト / sowie / Rust / 1.85 / gemischt / Suche / Maschine | Traditionell / Chinesisch / und / Japan / Sprache / テス / スト / テスト / sowie / Rust / 1.85 / gemischt / Suche / Maschine |

Neue Wörter und aktuelle Social-Media-Schlagworte werden ebenfalls ohne manuelle Regeln natürlich segmentiert (z. B. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Für domänenspezifische Begriffe mit gemischter Schrift wie `C++`, `Rust语言`, `GPT-4o模型` kann über ein vorab erstelltes `.mdict`-Benutzerwörterbuch das gesamte Wort direkt als Einheit fixiert werden (siehe Abschnitt 4, Schritt 4 oben).

## Algorithms and Design

- Blockvektorierte punktwise lineare Klassifikation (PLC): In Anlehnung an [Vaporetto](https://arxiv.org/abs/2406.17185) wird die Tokenisierung als lineares Scoring an jeder Zeichenlücke modelliert, wodurch Viterbi-Gitter und Heap-basierte dynamische Arrays vollständig eliminiert werden. Der reguläre Pfad verwendet einen festen, kontiguierten Stapelpuffer mit 128 Slots sowie [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8`-Präfixbeschnitt für die Batch-Grenzwertbestimmung; reine BMP-Chinesische Kurzsätze fallen zusätzlich in einen minimalen Stapel-Schnellpfad, der direkt mit 3-Byte-Schrittweite dekodiert, den `HAN4`-Typ-Bias vorabbildet und – unter der mathematisch bewiesenen Abwesenheit von `i16`-Overflow – die Einzelanweisung `wrapping_add` zur Akkumulation verwendet; der zusätzliche Arbeitspeicherbedarf bleibt konstant $O(1)$. Der `Search`-Modus wiederverwendet die im Scoring-Stadium in `u64`/`u128`-Bitmasken erfassten 2/3-Zeichen-Wörterbuchtreffer und erspart so eine zweite Tabellenabfrage für lange Wörter.
- 8-Slot-SWAR-SwissTable-Fused-Trie (`FusedTrie`): Einzelzeichen-Gewichte, 2/3-gram-Gewichte und Zweistufen-Wörterbuch-Präfixabgleich werden in einer einzigen statischen Zero-Copy-Struktur fusioniert; bei der Ladezeit erfolgt eine Scheibenvalidierung nach festen Slot-Gruppen, um Segmentierung und Divisions-Overhead im Hot-Path zu vermeiden. Hot-Zone-BMP-Chinesische Zeichen werden über ein Direktadress-Array in einem Schritt auf 14-Bit-Kompakt-Zeichen-IDs abgebildet; die 4-Byte-Einzelzeichen-Gewichtstabelle ist permanent im L1-Cache resident; Transitions-Slots bei einer Tiefe ≥ 2 nutzen pro 8-Slot-Gruppe `u64`-Carry-Free-SWAR-7-Bit-Tag-Parallelvergleich, sodass etwa 95 % der verfehlten Anfragen nach Laden des Einzelzeichen-Kontrollbytes terminieren, ohne die Haupts-Slot-Tabelle zu berühren; interne Knoten tragen zusätzlich einen 20-Bit-Kinder-Bloom-Filter und 2-Bit-Stufenniveau-Bits für die Worttabellenstärke, kombiniert mit einem 4-Zeichen-im-Voraus-Software-Prefetch zur Kaschierung der Speicherzugriffslatenz.
- SIMD sentence-boundary scanning and cross-script routing: Documents without kana are quickly determined via `fearless_simd` `u8x16` whole-segment detection, directly skipping sentence-level splitting; CJK punctuation and full-width symbols bypass Unicode slow-table lookups via interval fast paths; documents containing kana automatically route to Chinese, Japanese, or intra-sentence mixed segmentation using kana plus 515 mutually exclusive Sino-Japanese CJK characters (`O(1)` compile-time `[u64; 328]` bitmap lookup).
- Unified zero-cost trait abstraction: `Cut` unifies the `MCUT`, `Cutter`, and `PlcSegmenter` entry points; `LangCut` and `LangPack` extend new languages via the compile-time generic chain `LangChain<L, E>` (or slice/`Vec`); the zero-size placeholder `NoLang::IS_EMPTY` eliminates redundant branches at compile time.
- `.mcut` and `.mdict` binary formats: `.mcut` (80-byte file header containing 30-byte two-level dictionary weights + type table + `FusedTrie`) and `.mdict` (32-byte file header + mixed-script markers + Daciuk minimal acyclic FST) both carry magic numbers, load-time bounds checks, and `ihash::hash32` checksums; once validation passes, they can be referenced zero-copy.

## Offline Training and Pre-built Dictionaries

Die vorab erstellten Wörterbücher werden kontinuierlich weiterentwickelt; die Korpora werden zeitnaher aktualisiert als bei statischen Wörterbuchsammlungen: Neben den Basiskorpora `Ultra-FineWeb-zh`, `FineWeb-2` und Universal Dependencies werden auch Echtzeit-Trending-Wörter aus echten Social-Media-Netzwerken über [Bluesky](https://bsky.network/) eingebunden, sodass aktuelle Neologismen wie `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` bereits ab der ersten Nutzung korrekt segmentiert werden.

Der vollständige Korpus, die Crawler und die Trainingswerkzeuge sind separat in [mcut_train](https://atomgit.com/i18n-site/mcut_train) gehostet:

- Social-Media-Korpora-Erfassung basierend auf PageRank (`mcut_train crawl`): Aufbau eines mehrsprachigen Follow-Relational-Graphs aus Livestreams und Themenseeds, gefiltert nach aktiven Konten über themensensitives Personalized PageRank (Standard: `min_follower = 10`, vereinfachtes und traditionelles Chinesisch ohne Obergrenze – wird so viel erfasst wie möglich), gefiltert um Konten mit geringer Posting-Häufigkeit und Follow-Farming; Speicherung in sprachspezifischen Verzeichnissen unter `data/{zh,zh-TW,ja,th}` in jeweils einer [NestedText](https://nestedtext.org/)-Datei (`.nt`) pro Person; vor dem Schreiben automatische Deduplizierung von Original-Posts innerhalb eines einzelnen Autors über SimHash sowie Unterstützung inkrementeller Updates anhand von `last_rkey`.
- Semantische Hash-Deduplizierung (`mcut_train dedup`): Verwendet 64-Bit-Charikar-SimHash und 5-Segment-LSH (Hamming-Distanz ≤ 4 gilt als ähnlich), um Beiträge übergreifend zu deduplizieren und in eigenständige Teilsätze zu zerlegen; gleichzeitig wird ein Korpusstrom mit Autorenkennung ausgegeben, um die Verteilung über Autoren hinweg zu messen.
- Zweistromiges unüberwachtes Neologismen-Mining (`mcut_train mine`): Kombiniert mehrshardige Web-Korpora und soziale Korpusströme mehrerer Autoren; entdeckt neue Wörter mittels Min-Split-PMI, links- und rechtsseitiger Verzweigungsentropie ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), Anzahl der Nachbartypen ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) und C-value-Teilstring-Absorptionskorrektur; anschließend werden Fragmente und Rauschen über `filter/*.txt` und eine manuelle Wortlistenprüfung herausgefiltert.
- AutoPhrase-Wortartgrenzen + wortebenenbasierte MDL-EM-Selbstdestillation (`mcut_train em-segment`): In Anlehnung an [AutoPhrase](https://arxiv.org/abs/1702.04457) und Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) werden nur hochkohäsive Neologismen in die Wortliste aufgenommen, die die Prüfung durch Wortartgrenzen und wortebenenbasierten MDL-Kompressionsgewinn bestehen; es werden 3 Runden EM-Viterbi-Resegmentierung ausgeführt und über OpenCC (`s2twp`/`s2hk`) mit echten neuen sozialen Wörtern des traditionellen Chinesisch fusioniert, um zweistufige Kern-/Erweiterungswortlisten zu erzeugen.
- L1-L2-lineare SVM und Einflussgrad-Beschneidung (`mcut_train train`): Löst eine L1-regulierte lineare SVM mit L2-Loss mittels Koordinatenabstieg, filtert n-Gramme mit hohem Nutzen anhand des frequenzgewichteten Einflussgrads $\sum |w| \cdot \sqrt{f}$ und packt sie quantisiert als `.mcut`.

Wenn die neuesten sozialen Korpora regelmäßig gecrawlt und die Wörterbücher durch Neutraining aktualisiert werden müssen, führen Sie die folgenden Schritte aus:

```bash
# 1. Separates Korpus- und Trainings-Repository klonen
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Neueste Bluesky-Korpora inkrementell per PageRank nach data/{zh,zh-TW,ja,th} crawlen
./script/crawl.sh

# 3. Semantische Hash-Deduplizierung, zweistromiges Neologismen-Mining, EM-Resegmentierung und Neutraining der 6 Modellstufen nach mcut_dict
./script/train_all.sh

# 4. Neue OOV-Wortlisten sowie Segmentierungsvergleich zwischen altem und neuem Modell prüfen (Rauschwörter an filter/zh.txt anhängen und erneut ausführen)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Das Textwörterbuch zu einem Zero-Copy-`.mdict`-Binärwörterbuch kompilieren oder Modell-/Wörterbuchstatistiken anzeigen
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Performance Benchmark Details

${ ./bench/detail.md }
