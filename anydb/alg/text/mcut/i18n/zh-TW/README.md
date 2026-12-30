# mcut

零拷貝、低記憶體、高吞吐量、支援多語種混合（簡體中文、繁體中文、日文、泰文等）分詞庫，面向全文檢索、高亮定位與資源受限場景。

新詞與當代社交熱詞無需手工規則即可自然切分（如 `企業的護城河是什麼` → `企業 / 的 / 護城河 / 是 / 什麼`，`新能源汽車供應鏈、高性價比微服務、去中心化區塊鏈與半導體光刻機` → `新能源汽車 / 供應鏈 / 高性價比 / 微服務 / 去中心化 / 區塊鏈 / 與 / 半導體 / 光刻機`，`這一屆網友都說嘉豪很有鬆弛感，打工人面對草台班子，逛小紅書看脆友聊智能體和豆包還有青鳥行動` → `這 / 一屆 / 網友 / 都 / 說 / 嘉豪 / 很 / 有 / 鬆弛感 / 打工人 / 面對 / 草台班子 / 逛 / 小紅書 / 看 / 脆友 / 聊 / 智能體 / 和 / 豆包 / 還有 / 青鳥 / 行動`）。針對 `C++`、`Rust語言`、`GPT-4o模型` 等跨腳本領域專詞，可透過預先建構 `.mdict` 使用者詞典直接整詞鎖定。

僅暴露統一的多語種自動辨識介面：開箱即用的全域實例 `MCUT` 與可設定 `Cutter::builder()` 均實作零成本靜態分派 trait `Cut`。核心邏輯 crate `mcut` 與按語言拆分的可選模型包徹底解耦（預設嵌入大詞表，亦可選小詞表或全剔除外部掛載）；全部模型透過 `&'static [u8]` 唯讀切片按需缺頁映射，冷啟動零堆積分配，推理採用純漢字堆疊上快路徑 + `fearless_simd` 向量化邊界判定，穩態 `cut_each` 零堆積分配，全函式庫 `#![forbid(unsafe_code)]`。

## 效能評測

${ ./bench.md }

## 使用與分詞模式

以下範例與 [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) 的邏輯一致：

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
  // 1. 開箱即用的全域實例 MCUT 示範精確、全切分與搜尋模式
  let text = "南京市長江大橋";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. 自動辨識混雜語種、繁體中文與英文/數字/版本號識別碼
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85支援UTF-8與GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "繁體中文與日本語テスト及Rust 1.85混合搜尋引擎";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. 零堆積分配串流輸出，同時保留空白與標點位元組偏移
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, 世界 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. 預先建構 .mdict 零拷貝使用者詞典覆蓋（支援 Rust語言 / GPT-4o模型 等跨腳本專詞）
  let owned = OwnedUserDict::from_word_li(["Rust語言", "GPT-4o模型"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("我喜歡用Rust語言呼叫GPT-4o模型", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. 透過 LangCut 接入新語言，繼續保留內建多語種混雜路由
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ 南京市!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. 檢視零拷貝空模型統計資訊
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### 分詞模式

- `CutMode::Precise`：按點式邊界得分做單遍最佳切分，兼顧泰文 TCC 音節簇保護與使用者詞典硬邊界。
- `CutMode::Search`：在精確詞基礎上，為長度大於 2 字的詞補充詞典命中的 2/3 字子詞；未命中詞典子詞的長未登錄詞按負閾值拆分弱邊界後輸出原詞，提升搜尋引擎倒排召回。
- `CutMode::Full`：列舉所有詞典前綴匹配（含跨腳本使用者詞典），適合詞典命中分析；無詞典命中的漢字按單字、日文按細腳本段、泰文按 TCC 簇回退。

非空格分隔語系（韓、英、俄、阿、希臘、希伯來、天城文等）在精確與搜尋模式下自動保留詞內撇號、連字號、底線與千分位/小數點連接（如 `UTF-8`、`GPT-4o`、`v1.20.3`、`1,000,000`、`3.5`、`don't`、`по-русски`、`foo_bar`），數字統一標記為 `TokenKind::Number`。

### 詞表分層拆包與特徵裁剪

模型權重按「語言 × 規模」拆分為 6 個零依賴 `#![no_std]` 資料 crate，透過 `dep:` 嚴格門控按需拉取；以後僅升級演算法 crate 時無需重新下載詞典資料。當同一語種的大/小特徵同時開啟（如 `--all-features` 或多方依賴混用）時，可加性優先選用大詞表並由連結器死碼消除小詞表：

| 特徵 / 詞表包 | 詞表 / 槽位規模 | 原始體積 | 壓縮下載 (`gz`) | 保留評測 `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，預設） | 158,000 詞 / 328,032 槽 | 4.15 MiB | 2.12 MiB | 簡體 `0.9804`（邊界 `0.9930`）· 繁體 `0.9591` |
| `mcut_ja`（`ja`，預設） | 60,000 詞 / 161,960 槽 | 2.09 MiB | 1.03 MiB | 日文 `0.9843`（邊界 `0.9943`） |
| `mcut_th`（`th`，預設） | 35,000 詞 / 158,360 槽 | 1.99 MiB | 1.00 MiB | 泰文 `0.9214`（邊
| `mcut_zh_sm`（`zh-sm`） | 48,000 詞 / 101,360 槽 | 1.35 MiB | 0.68 MiB | 簡體 `0.9162`（邊界 `0.9695`）· 繁體 `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 詞 / 60,328 槽 | 0.82 MiB | 0.39 MiB | 日文 `0.9816`（邊界 `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 詞 / 108,576 槽 | 1.37 MiB | 0.68 MiB | 泰文 `0.9015`（邊界 `0.9629`） |

- 預設特性：`default = ["global", "lg"]`（啟用全域 `MCUT` 與 `zh`/`ja`/`th` 大詞表，三語合計 `8.23 MiB` 原始 / `4.15 MiB` `gz` 下載）。
- 輕量邊緣建構：`default-features = false, features = ["global", "sm"]`（三語小詞表合計 `3.54 MiB` 原始 / `1.76 MiB` `gz` 下載）。
- 按語種裁減與混搭：支援單開 `zh`、或混搭如 `["global", "zh", "ja-sm"]`。
- 外部零嵌入：`default-features = false` 完全不嵌入模型與 `MCUT`，配合 `Model::from_slice` / `UserDict::from_slice` 直接零拷貝映射執行期 `mmap` 切片；透過 `Cutter::builder().with_model(model)` 覆蓋某語種時，對應內建 `.rodata` 頁完全不被存取。

## 中文常見句子分詞效果

以下為 `mcut_bench -- --sample` 實測 `MCUT` 在常見中文歧義句、繁體句與多語混排句下的輸出：

| 原文 | Precise 模式 | Search 模式 |
|---|---|---|
| 南京市長江大橋 | 南京市 / 長江大橋 | 南京 / 南京市 / 長江 / 大橋 / 長江大橋 |
| 結婚的和尚未結婚的 | 結婚 / 的 / 和 / 尚未 / 結婚 / 的 | 結婚 / 的 / 和 / 尚未 / 結婚 / 的 |
| 研究生命的起源 | 研究 / 生命 / 的 / 起源 | 研究 / 生命 / 的 / 起源 |
| 乒乓球拍賣完了 | 乒乓球 / 拍賣 / 完了 | 乒乓 / 乒乓球 / 拍賣 / 完了 |
| 下雨天留客天留人不留 | 下雨天 / 留 / 客 / 天 / 留人 / 不留 | 下雨 / 雨天 / 下雨天 / 留 / 客 / 天 / 留人 / 不留 |
| 工信處女幹事每月經過下屬科室都要親口交代24口交換機等技術性器件的安裝工作 | 工 / 信 / 處女 / 幹事 / 每月 / 經過 / 下屬 / 科室 / 都 / 要 / 親口 / 交代 / 24 / 口 / 交換機 / 等 / 技術性 / 器件 / 的 / 安裝 / 工作 | 工 / 信 / 處女 / 幹事 / 每月 / 經過 / 下屬 / 科室 / 都 / 要 / 親口 / 交代 / 24 / 口 / 交換 / 交換機 / 等 / 技術 / 技術性 / 器件 / 的 / 安裝 / 工作 |
| 中國人民銀行宣布下調存款準備金率 | 中國人民銀行 / 宣布 / 下調 / 存款 / 準備金 / 率 | 中國 / 國人 / 人民 / 銀行 / 中國人 / 中國人民銀行 / 宣布 / 下調 / 存款 / 準備 / 準備金 / 率 |
| Rust 1.85支援UTF-8、GPT-4o與v1.20.3高性能全文檢索 | Rust / 1.85 / 支援 / UTF-8 / GPT-4o / 與 / v1.20.3 / 高性能 / 全文 / 檢索 | Rust / 1.85 / 支援 / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / 與 / v1.20.3 / v1 / 20 / 3 / 性能 / 高性能 / 全文 / 檢索 |
| 我用C++和Rust語言開發搜尋引擎 | 我 / 用 / C / 和 / Rust / 語言 / 開發 / 搜尋引擎 | 我 / 用 / C / 和 / Rust / 語言 / 開發 / 搜尋 / 索引 / 引擎 / 搜尋引擎 |
| 今天去南京市長江大橋。明日は東京でテストします。 | 今天 / 去 / 南京市 / 長江大橋 / 明日 / は / 東京 / で / テスト / し / ます | 今天 / 去 / 南京 / 南京市 / 長江 / 大橋 / 長江大橋 / 明日 / は / 東京 / で / テス / スト / テスト / し / ます |
| 繁體中文搜尋引擎與人工智慧資料庫系統 | 繁體 / 中文 / 搜尋 / 引擎 / 與 / 人工智慧 / 資料庫 / 系統 | 繁體 / 中文 / 搜尋 / 引擎 / 與 / 人工 / 智慧 / 人工智慧 / 資料 / 資料庫 / 系統 |
| 臺北市政府推動高速鐵路與自然語言處理技術 | 臺北市 / 政府 / 推動 / 高速鐵路 / 與 / 自然語言 / 處理 / 技術 | 臺北 / 臺北市 / 政府 / 推動 / 高速 / 鐵路 / 高速鐵路 / 與 / 自然 / 語言 / 自然語言 / 處理 / 技術 |
| 繁體中文與日本語テスト及Rust 1.85混合搜尋引擎 | 繁體 / 中文 / 與 / 日本 / 語 / テスト / 及 / Rust / 1.85 / 混合 / 搜尋 / 引擎 | 繁體 / 中文 / 與 / 日本 / 語 / テス / スト / テスト / 及 / Rust / 1.85 / 混合 / 搜尋 / 引擎 |

新詞與當代社交熱詞同樣無需手工規則即可自然切分（如 `這一屆網友都說嘉豪很有鬆弛感，打工人面對草台班子，需要情緒價值也被影片硬控，逛小紅書看脆友聊大模型、智能體和豆包還有青鳥行動` → `這 / 一屆 / 網友 / 都 / 說 / 嘉豪 / 很 / 有 / 鬆弛感 / 打工人 / 面對 / 草台班子 / 需要 / 情緒價值 / 也 / 被 / 影片 / 硬控 / 逛 / 小紅書 / 看 / 脆友 / 聊 / 大模型 / 智能體 / 和 / 豆包 / 還有 / 青鳥 / 行動`）。針對 `C++`、`Rust語言`、`GPT-4o模型` 等跨腳本領域專詞，可透過預構建 `.mdict` 使用者詞典直接整詞鎖定（見上節第 4 步）。

## 演算法與設計

- 區塊向量化點式線性分類（PLC）：借鑑 [Vaporetto](https://arxiv.org/abs/2406.17185) 將分詞建模為每個字元間隙的線性打分，徹底消除 Viterbi 格點與堆動態陣列。常規路徑採用固定 128 槽連續棧緩衝與 [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` 前綴裁剪批次邊界判定；純 BMP 漢字短句進一步落入極簡棧快路徑，直接按 3 位元組步進解碼、預折疊 `HAN4` 類型偏置，並在經數學證明無 `i16` 溢出的前提下使用單指令 `wrapping_add` 累加，額外工作記憶體常數 $O(1)$。`Search` 模式複用打分階段記入 `u64`/`u128` 位掩碼的 2/3 字詞典命中結果，免去長詞二次查表。
- 8 槽 SWAR SwissTable 融合前綴樹（`FusedTrie`）：將單字權重、2/3-gram 權重與雙層級詞典前綴匹配融合於同一靜態零複製結構中，並在載入期按固定槽組切片校驗，避免熱路徑分段與除法開銷。熱區 BMP 漢字透過直尋陣列一步映射到 14-bit 緊湊字元 ID；4 位元組單字權重表駐留 L1 快取；深度 ≥ 2 的轉移槽採用每組 8 槽的 `u64` 無進位 SWAR 7-bit 標籤並發比對，約 95% 未命中考詢在載入單字控制位元組後即終止而不觸碰主槽表；內部節點再附帶 20-bit 子節點布隆過濾器與 2-bit 詞表強弱層級位，配合提前 4 字的軟體預取掩蓋訪存延遲。
- SIMD 句界掃描與跨腳本路由：無假名文件透過 `fearless_simd` `u8x16` 整段快速判定直接跳過按句切分，CJK 標點與全形符號經區間快路徑繞開 Unicode 慢表查詢；含假名文件結合假名與 515 個中日互斥漢字（`O(1)` 編譯期 `[u64; 328]` 位圖查表）自動判定中、日或句內混合切段路由。
- 統一零成本 trait 抽象：`Cut` 統一 `MCUT`、`Cutter`、`PlcSegmenter` 入口，`LangCut` 與 `LangPack` 透過編譯期泛型鏈 `LangChain<L, E>`（或切片/`Vec`）擴充新語言，零大小佔位 `NoLang::IS_EMPTY` 在編譯期消除多餘分支。
- `.mcut` 與 `.mdict` 二進位格式：`.mcut`（80 位元組文件標頭含 30 位元組雙層級詞典權重 + 類型表 + `FusedTrie`）與 `.mdict`（32 位元組文件標頭 + 混合腳本標記 + Daciuk 最小無環 FST）均帶魔數、載入期越界校驗與 `ihash::hash32` 校驗和，校驗通過即可零拷貝引用。

## 離線訓練與預先建構詞典

預構建詞典保持持續迭代，語料較傳統靜態詞庫更新及時：除 `Ultra-FineWeb-zh`、`FineWeb-2` 與 Universal Dependencies 基礎語料外，同時接入 [Bluesky](https://bsky.network/) 真實社交網路即時熱詞，使 `嘉豪`、`情緒價值`、`硬控`、`草台班子`、`打工人`、`大模型`、`小紅書`、`脆友`、`鬆弛感`、`智能體`、`豆包`、`青鳥` 等當代新詞開箱即準確切分。

完整語料、爬蟲與訓練工具已獨立託管在 [mcut_train](https://atomgit.com/i18n-site/mcut_train)：

- 基於 PageRank 的社交語料採集（`mcut_train crawl`）：結合直播流與主題種子構建多語種關注關係圖，經主題敏感 Personalized PageRank 篩選活躍帳號（預設 `min_follower = 10`、簡繁中文不設上限有多少抓多少），過濾低貼文與刷關注號後按 `data/{zh,zh-TW,ja,th}` 分語言目錄以每人一個 [NestedText](https://nestedtext.org/)（`.nt`）檔案儲存；寫入前自動做單作者內原貼文與 SimHash 去重並支援按 `last_rkey` 斷點增量更新。
- 語意雜湊去重（`mcut_train dedup`）：使用 64 位元 Charikar SimHash 與 5 段 LSH（漢明距離不超過 4 判定相似）跨帖去重並分割獨立分句，同步輸出帶作者識別的語料串流以度量跨作者分布。
- 雙流無監督新詞挖掘（`mcut_train mine`）：融合多 shard 網頁語料與社交多作者語料串流，綜合 Min-Split 互資訊（PMI）、左右分支熵（[Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)）、鄰接種類數（[Feng et al. 2004](https://aclanthology.org/J04-1004/)）與 C-value 子串吸收糾偏發現新詞，並經 `filter/*.txt` 與人工詞表稽核過濾碎片及雜訊。
- AutoPhrase 詞性邊界 + 詞級 MDL EM 自蒸餾（`mcut_train em-segment`）：借鏡 [AutoPhrase](https://arxiv.org/abs/1702.04457) 與 Unigram LM（[Kudo 2018](https://arxiv.org/abs/1804.10959)），僅將透過詞性邊界與詞級 MDL 壓縮增益檢驗的高內聚新詞併入詞表，執行 3 輪 EM Viterbi 重分詞並經 OpenCC（`s2twp`/`s2hk`）與真實繁中社交新詞融合生成雙層級核心/擴充詞表。
- L1-L2 線性 SVM 與影響度裁剪（`mcut_train train`）：座標下降求解 L1 正則 L2-loss 線性 SVM，按頻率加權影響度 $\sum |w| \cdot \sqrt{f}$ 篩選高收益 n-gram 並量化打包為 `.mcut`。

需要定期抓取最新社交語料並重訓更新詞典時，按下面步驟執行：

```bash
# 1. 複製獨立語料與訓練倉庫
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. 基於 PageRank 增量抓取最新 Bluesky 語料至 data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. 語意雜湊去重、雙流新詞挖掘、EM 重分詞並重訓 6 檔模型到 mcut_dict
./script/train_all.sh

# 4. 稽核新增 OOV 詞表及新舊模型分詞對比（將雜訊詞附加至 filter/zh.txt 後重跑即可）
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. 將文字詞典編譯為零拷貝 .mdict 二進位詞典，或檢視模型/詞典統計資訊
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## 效能評測明細

${ ./bench/detail.md }
