# lexf

全文检索里，用户搜 `cut` 希望命中 `cutting`，搜 `数据库` 希望命中 `數據庫`，搜 `1000.5` 希望命中 `1,000.50`。

`lexf` 把分词后的每个词展开成若干检索形态：先给出规范化的原形，再给出词根与变体。

建索引和查询用同一套规则展开，两端自然对齐，跨屈折、跨繁简、跨书写格式都能召回。

规则全部基于算法和内置码表，不加载词典或模型，无外部依赖，不含 `unsafe`。

设计上配合 [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) 的 `CutMode::Search` 分词结果使用，输出可直接写入 PostgreSQL 兼容的全文索引。

## 使用

```rust
//! 将检索词展开为规范化形态与词干

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // 索引端：每个词给出原形以及词根、变体
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("數據庫", cfg), ["數據庫", "数据库"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // 查询端：前缀查询与精确短语不提取词干
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // 配合 mcut：整段文本检测一次语言，所有词复用同一组缓冲区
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

输出：

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## 展开规则

所有词先做通用规范化：转小写，全角字符转半角，各文字的十进制数字转 ASCII 数字，弯引号、各类连字符和空格统一，去掉组合附加符号。

随后按词中出现的文字分流处理：

| 文字 | 规范化 | 词干 |
|---|---|---|
| 拉丁字母 | 去变音符（`café` → `cafe`）；德语双字母（`häuser` → `haeuser`）；两段连字符词合并（`e-mail` → `email`） | 英语用 Snowball Porter2 加词形还原（`studies` → `study`）；德、法、西、葡、意、荷、瑞典、土耳其语用简化的 Snowball 规则 |
| 汉字 | 繁体转简体（OpenCC 码表） | 无 |
| 日文假名 | 半角片假名转全角，片假名转平假名 | 去掉敬体与活用词尾（`ます`、`ました` 等） |
| 韩文 | 无 | 去掉助词与词尾（`를`、`에서` 等） |
| 西里尔字母 | `ё` → `е` | Snowball 俄语 |
| 阿拉伯字母 | 去元音符号，统一 alef、taa marbuta 等变体 | Light10 前后缀剥离 |
| 希腊字母 | 去重音，`ς` → `σ` | 常见屈折后缀 |

数字和字母数字混合的词单独处理：

- 纯数字：去掉千分位逗号（仅当逗号后均为三位一组，`3,14` 不受影响），去掉小数末尾的 0。
- 字母数字混合（`gpt-4o`、`v1.2.0`）：只做规范化，不提取词干。

带连字符的拉丁词不提取词干。

## 接口

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

展开一个词，每得到一个形态就调用一次 `emit`。

输出顺序固定：规范化原形在前，然后是规范化变体，最后是词干。

输出已去重，空形态不输出，最多输出 `cfg.max_form` 个。

首尾空白会被忽略，空白词不输出任何形态。

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each` 的便捷版本，结果收集为 `Vec<String>`。

每次调用都会新建缓冲区，批量处理时用 `expand_each`。

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`：语言提示，默认 `LangHint::Auto`。汉字、假名、韩文等由文字本身决定处理方式，该字段主要影响拉丁字母词选用哪种语言的词干规则。
- `max_form`：每个词最多输出的形态数，默认 `DEFAULT_MAX_FORM`（6）。为 0 时不输出。
- `mode`：展开深度，默认 `Mode::NormAndStem`。

`lang` 为 `Auto` 时，拉丁字母词按自身的变音符逐词判断语言，没有变音符时按英语处理。

`lang` 指定为中文、日文等非拉丁语言时，其中的拉丁字母词按英语处理。

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`：只做规范化。用于前缀查询（如 `'cutin':*`）和精确短语，避免词干改变前缀。
- `NormAndStem`：规范化加词干，用于建索引和普通查询。

### Scratch

```rust
pub struct Scratch
```

可复用的工作缓冲区。

在循环中反复传入同一个 `Scratch`，处理每个词时不再分配堆内存。

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

语言提示。

`LangHint::from_code` 接受 ISO 代码或 PostgreSQL 全文检索配置名，不区分大小写，如 `"de"`、`"German"`；无法识别时返回 `None`。

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

检测一段文本的主要语言，适合整篇文档检测一次，再把结果填入 `LexConfig::lang`。

非拉丁文字按字符所属的 Unicode 区块计数，取最多者。假名占比足够时，同段汉字计入日文。

拉丁文字结合语言特有的变音符和 Snowball 停用词表中各语言独有的功能词打分。

不包含受支持文字的字母时返回 `LangHint::Other`；拉丁文字无法区分时返回 `LangHint::En`。
