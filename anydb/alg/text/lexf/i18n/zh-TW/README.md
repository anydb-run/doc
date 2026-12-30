# lexf

全文檢索中，使用者搜尋 `cut` 希望命中 `cutting`，搜尋 `数据库` 希望命中 `數據庫`，搜尋 `1000.5` 希望命中 `1,000.50`。

`lexf` 將分詞後的每個詞展開成若干檢索形態：先給出規範化的原形，再給出詞根與變體。

建立索引與查詢使用同一套規則展開，兩端自然對齊，跨屈折、跨繁簡、跨書寫格式都能召回。

規則全部基於演算法和內建碼表，不載入詞典或模型，無外部依賴，不含 `unsafe`。

設計上配合 [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) 的 `CutMode::Search` 分詞結果使用，輸出可直接寫入 PostgreSQL 相容的全文索引。

## 使用

```rust
//! ! 將檢索詞展開為規範化形態與詞幹

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // 索引端：每個詞給出原形以及詞根、變體
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("數據庫", cfg), ["數據庫", "数据库"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // 查詢端：前綴查詢與精確短語不提取詞幹
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // 搭配 mcut：整段文字偵測一次語言，所有詞共用同一組緩衝區
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

輸出：

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## 展開規則

所有詞先做通用規範化：轉小寫，全形字元轉半形，各文字的十進位數字轉 ASCII 數字，彎引號、各類連字號和空格統一，去掉組合附加符號。

隨後依詞中出現的文字分流處理：

| 文字 | 規範化 | 詞幹 |
|---|---|---|
| 拉丁字母 | 去變音符（`café` → `cafe`）；德語雙字母（`häuser` → `haeuser`）；兩段連字號詞合併（`e-mail` → `email`） | 英語用 Snowball Porter2 加詞形還原（`studies` → `study`）；德、法、西、葡、意、荷、瑞典、土耳其語用簡化的 Snowball 規則 |
| 漢字 | 繁體轉簡體（OpenCC 碼表） | 無 |
| 日文假名 | 半形片假名轉全形，片假名轉平假名 | 去掉敬體與活用詞尾（`ます`、`ました` 等） |
| 韓文 | 無 | 去掉助詞與詞尾（`를`、`에서` 等） |
| 西里爾字母 | `ё` → `е` | Snowball 俄語 |
| 阿拉伯字母 | 去母音符號，統一 alef、taa marbuta 等變體 | Light10 前後綴剝離 |
| 希臘字母 | 去重音，`ς` → `σ` | 常見屈折後綴 |

數字和字母數字混合的詞單獨處理：

- 純數字：去掉千分位逗號（僅當逗號後均為三位一組，`3,14` 不受影響），去掉小數末尾的 0。
- 字母數字混合（`gpt-4o`、`v1.2.0`）：只做規範化，不提取詞幹。

帶連字號的拉丁詞不提取詞幹。

## 介面

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

展開一個詞，每得到一個形態就呼叫一次 `emit`。

輸出順序固定：規範化原形在前，然後是規範化變體，最後是詞幹。

輸出已去除重複，空形態不輸出，最多輸出 `cfg.max_form` 個。

首尾空白會被忽略，空白詞不輸出任何形態。

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each` 的便捷版本，結果收集為 `Vec<String>`。

每次呼叫都會新建緩衝區，批次處理時用 `expand_each`。

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`：語言提示，預設 `LangHint::Auto`。漢字、假名、韓文等由文字本身決定處理方式，該欄位主要影響拉丁字母詞選用哪種語言的詞幹規則。
- `max_form`：每個詞最多輸出的形態數，預設 `DEFAULT_MAX_FORM`（6）。為 0 時不輸出。
- `mode`：展開深度，預設 `Mode::NormAndStem`。

`lang` 為 `Auto` 時，拉丁字母詞按自身的變音符逐詞判斷語言，沒有變音符時按英語處理。

`lang` 指定為中文、日文等非拉丁語言時，其中的拉丁字母詞按英語處理。

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`：只做規範化。用於前綴查詢（如 `'cutin':*`）和精確短語，避免詞幹改變前綴。
- `NormAndStem`：規範化加詞幹，用於建立索引和一般查詢。

### Scratch

```rust
pub struct Scratch
```

可重複使用的工作緩衝區。

在迴圈中反覆傳入同一個 `Scratch`，處理每個詞時不再分配堆記憶體。

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

語言提示。

`LangHint::from_code` 接受 ISO 代碼或 PostgreSQL 全文檢索設定名稱，不區分大小寫，如 `"de"`、`"German"`；無法識別時回傳 `None`。

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

偵測一段文字的主要語言，適合整篇文件偵測一次，再把結果填入 `LexConfig::lang`。

非拉丁文字按字元所屬的 Unicode 區段計數，取最多者。假名占比足夠時，同段漢字計入日文。

拉丁文字結合語言特有的變音符和 Snowball 停用詞表中各語言獨有的功能詞評分。

不包含受支援文字的字母時回傳 `LangHint::Other`；拉丁文字無法區分時回傳 `LangHint::En`。
