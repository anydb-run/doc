# mcut

零拷贝、低内存、高吞吐、支持多语种混合（简体中文、繁体中文、日文、泰文等）分词库，面向全文检索、高亮定位与资源受限场景。

新词与当代社交热词无需手工规则即可自然切分（如 `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`，`新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`，`这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。针对 `C++`、`Rust语言`、`GPT-4o模型` 等跨脚本领域专词，可通过预构建 `.mdict` 用户词典直接整词锁定。

仅暴露统一的多语种自动识别接口：开箱即用的全局实例 `MCUT` 与可配置 `Cutter::builder()` 均实现零成本静态分发 trait `Cut`。核心逻辑 crate `mcut` 与按语言拆分的可选模型包彻底解耦（默认嵌入大词表，亦可选小词表或全剔除外部挂载）；全部模型通过 `&'static [u8]` 只读切片按需缺页映射，冷启动零堆分配，推理采用纯汉字栈上快路径 + `fearless_simd` 向量化边界判定，稳态 `cut_each` 零堆分配，全库 `#![forbid(unsafe_code)]`。

## 性能评测

${ ./bench.md }

## 使用与分词模式

下面示例与 [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) 逻辑一致：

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
  // 1. 开箱即用的全局实例 MCUT 演示精确、全切分与搜索模式
  let text = "南京市长江大桥";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. 自动识别混杂语种、繁体中文与英文/数字/版本号标识符
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85支持UTF-8与GPT-4o";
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

  // 3. 零堆分配流式输出，同时保留空白与标点字节偏移
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, 世界 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. 预构建 .mdict 零拷贝用户词典覆盖（支持 Rust语言 / GPT-4o模型 等跨脚本专词）
  let owned = OwnedUserDict::from_word_li(["Rust语言", "GPT-4o模型"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("我喜欢用Rust语言调用GPT-4o模型", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. 通过 LangCut 接入新语言，继续保留内置多语种混杂路由
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ 南京市!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. 查看零拷贝空模型统计信息
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### 分词模式

- `CutMode::Precise`：按点式边界得分做单遍最优切分，兼顾泰文 TCC 音节簇保护与用户词典硬边界。
- `CutMode::Search`：在精确词基础上，为长度大于 2 字的词补充词典命中的 2/3 字子词；未命中词典子词的长未登录词按负阈值拆分弱边界后输出原词，提升搜索引擎倒排召回。
- `CutMode::Full`：枚举所有词典前缀匹配（含跨脚本用户词典），适合词典命中分析；无词典命中的汉字按单字、日文按细脚本段、泰文按 TCC 簇回退。

非空格分隔语系（韩、英、俄、阿、希腊、希伯来、天城文等）在精确与搜索模式下自动保留词内撇号、连字符、下划线与千分位/小数点连接（如 `UTF-8`、`GPT-4o`、`v1.20.3`、`1,000,000`、`3.5`、`don't`、`по-русски`、`foo_bar`），数字统一标记为 `TokenKind::Number`。

### 词表分层拆包与特性裁剪

模型权重按「语言 × 规模」拆分为 6 个零依赖 `#![no_std]` 数据 crate，通过 `dep:` 严格门控按需拉取；以后仅升级算法 crate 时无需重下词典数据。当同一语种的大/小特性同时开启（如 `--all-features` 或多方依赖混用）时，可加性优先选用大词表并由链接器死代码消除小词表：

| 特性 / 词表包 | 词表 / 槽位规模 | 原始体积 | 压缩下载 (`gz`) | 保留评测 `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，默认） | 158,000 词 / 328,032 槽 | 4.15 MiB | 2.12 MiB | 简体 `0.9804`（边界 `0.9930`）· 繁体 `0.9591` |
| `mcut_ja`（`ja`，默认） | 60,000 词 / 161,960 槽 | 2.09 MiB | 1.03 MiB | 日文 `0.9843`（边界 `0.9943`） |
| `mcut_th`（`th`，默认） | 35,000 词 / 158,360 槽 | 1.99 MiB | 1.00 MiB | 泰文 `0.9214`（边界 `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 词 / 101,360 槽 | 1.35 MiB | 0.68 MiB | 简体 `0.9162`（边界 `0.9695`）· 繁体 `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 词 / 60,328 槽 | 0.82 MiB | 0.39 MiB | 日文 `0.9816`（边界 `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 词 / 108,576 槽 | 1.37 MiB | 0.68 MiB | 泰文 `0.9015`（边界 `0.9629`） |

- 默认特性：`default = ["global", "lg"]`（启用全局 `MCUT` 与 `zh`/`ja`/`th` 大词表，三语合计 `8.23 MiB` 原始 / `4.15 MiB` `gz` 下载）。
- 轻量边缘构建：`default-features = false, features = ["global", "sm"]`（三语小词表合计 `3.54 MiB` 原始 / `1.76 MiB` `gz` 下载）。
- 按语种裁减与混搭：支持单开 `zh`、或混搭如 `["global", "zh", "ja-sm"]`。
- 外部零嵌入：`default-features = false` 完全不嵌入模型与 `MCUT`，配合 `Model::from_slice` / `UserDict::from_slice` 直接零拷贝映射运行期 `mmap` 切片；通过 `Cutter::builder().with_model(model)` 覆盖某语种时，对应内置 `.rodata` 页完全不被访问。

## 中文常见句子分词效果

以下为 `mcut_bench -- --sample` 实测 `MCUT` 在常见中文歧义句、繁体句与多语混排句下的输出：

| 原文 | Precise 模式 | Search 模式 |
|---|---|---|
| 南京市长江大桥 | 南京市 / 长江大桥 | 南京 / 南京市 / 长江 / 大桥 / 长江大桥 |
| 结婚的和尚未结婚的 | 结婚 / 的 / 和 / 尚未 / 结婚 / 的 | 结婚 / 的 / 和 / 尚未 / 结婚 / 的 |
| 研究生命的起源 | 研究 / 生命 / 的 / 起源 | 研究 / 生命 / 的 / 起源 |
| 乒乓球拍卖完了 | 乒乓球 / 拍卖 / 完了 | 乒乓 / 乒乓球 / 拍卖 / 完了 |
| 下雨天留客天留人不留 | 下雨天 / 留 / 客 / 天 / 留人 / 不留 | 下雨 / 雨天 / 下雨天 / 留 / 客 / 天 / 留人 / 不留 |
| 工信处女干事每月经过下属科室都要亲口交代24口交换机等技术性器件的安装工作 | 工 / 信 / 处女 / 干事 / 每月 / 经过 / 下属 / 科室 / 都 / 要 / 亲口 / 交代 / 24 / 口 / 交换机 / 等 / 技术性 / 器件 / 的 / 安装 / 工作 | 工 / 信 / 处女 / 干事 / 每月 / 经过 / 下属 / 科室 / 都 / 要 / 亲口 / 交代 / 24 / 口 / 交换 / 交换机 / 等 / 技术 / 技术性 / 器件 / 的 / 安装 / 工作 |
| 中国人民银行宣布下调存款准备金率 | 中国人民银行 / 宣布 / 下调 / 存款 / 准备金 / 率 | 中国 / 国人 / 人民 / 银行 / 中国人 / 中国人民银行 / 宣布 / 下调 / 存款 / 准备 / 准备金 / 率 |
| Rust 1.85支持UTF-8、GPT-4o与v1.20.3高性能全文检索 | Rust / 1.85 / 支持 / UTF-8 / GPT-4o / 与 / v1.20.3 / 高性能 / 全文 / 检索 | Rust / 1.85 / 支持 / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / 与 / v1.20.3 / v1 / 20 / 3 / 性能 / 高性能 / 全文 / 检索 |
| 我用C++和Rust语言开发搜索引擎 | 我 / 用 / C / 和 / Rust / 语言 / 开发 / 搜索引擎 | 我 / 用 / C / 和 / Rust / 语言 / 开发 / 搜索 / 索引 / 引擎 / 搜索引擎 |
| 今天去南京市长江大桥。明日は東京でテストします。 | 今天 / 去 / 南京市 / 长江大桥 / 明日 / は / 東京 / で / テスト / し / ます | 今天 / 去 / 南京 / 南京市 / 长江 / 大桥 / 长江大桥 / 明日 / は / 東京 / で / テス / スト / テスト / し / ます |
| 繁體中文搜尋引擎與人工智慧資料庫系統 | 繁體 / 中文 / 搜尋 / 引擎 / 與 / 人工智慧 / 資料庫 / 系統 | 繁體 / 中文 / 搜尋 / 引擎 / 與 / 人工 / 智慧 / 人工智慧 / 資料 / 資料庫 / 系統 |
| 臺北市政府推動高速鐵路與自然語言處理技術 | 臺北市 / 政府 / 推動 / 高速鐵路 / 與 / 自然語言 / 處理 / 技術 | 臺北 / 臺北市 / 政府 / 推動 / 高速 / 鐵路 / 高速鐵路 / 與 / 自然 / 語言 / 自然語言 / 處理 / 技術 |
| 繁體中文與日本語テスト及Rust 1.85混合搜尋引擎 | 繁體 / 中文 / 與 / 日本 / 語 / テスト / 及 / Rust / 1.85 / 混合 / 搜尋 / 引擎 | 繁體 / 中文 / 與 / 日本 / 語 / テス / スト / テスト / 及 / Rust / 1.85 / 混合 / 搜尋 / 引擎 |

新词与当代社交热词同样无需手工规则即可自然切分（如 `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。针对 `C++`、`Rust语言`、`GPT-4o模型` 等跨脚本领域专词，可通过预构建 `.mdict` 用户词典直接整词锁定（见上节第 4 步）。

## 算法与设计

- 块向量化点式线性分类（PLC）：借鉴 [Vaporetto](https://arxiv.org/abs/2406.17185) 将分词建模为每个字符间隙的线性打分，彻底消除 Viterbi 格点与堆动态数组。常规路径采用固定 128 槽连续栈缓冲与 [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` 前缀裁剪批量边界判定；纯 BMP 汉字短句进一步落入极简栈快路径，直接按 3 字节步进解码、预折叠 `HAN4` 类型偏置，并在经数学证明无 `i16` 溢出的前提下使用单指令 `wrapping_add` 累加，额外工作内存常数 $O(1)$。`Search` 模式复用打分阶段记入 `u64`/`u128` 位掩码的 2/3 字词典命中结果，免去长词二次查表。
- 8 槽 SWAR SwissTable 融合前缀树（`FusedTrie`）：将单字权重、2/3-gram 权重与双层级词典前缀匹配融合于同一静态零拷贝结构中，并在加载期按固定槽组切片校验，避免热路径分段与除法开销。热区 BMP 汉字通过直寻数组一步映射到 14-bit 紧凑字符 ID；4 字节单字权重表常驻 L1 缓存；深度 ≥ 2 的转移槽采用每组 8 槽的 `u64` 无进位 SWAR 7-bit 标签并发比对，约 95% 未命中查询在加载单字控制字节后即终止而不触碰主槽表；内部节点再附带 20-bit 子节点布隆过滤器与 2-bit 词表强弱层级位，配合提前 4 字的软件预取掩盖访存延迟。
- SIMD 句界扫描与跨脚本路由：无假名文档通过 `fearless_simd` `u8x16` 整段快速判定直接跳过按句切分，CJK 标点与全角符号经区间快路径绕开 Unicode 慢表查寻；含假名文档结合假名与 515 个中日互斥汉字（`O(1)` 编译期 `[u64; 328]` 位图查表）自动判定中、日或句内混合切段路由。
- 统一零成本 trait 抽象：`Cut` 统一 `MCUT`、`Cutter`、`PlcSegmenter` 入口，`LangCut` 与 `LangPack` 通过编译期泛型链 `LangChain<L, E>`（或切片/`Vec`）扩展新语言，零大小占位 `NoLang::IS_EMPTY` 在编译期消除多余分支。
- `.mcut` 与 `.mdict` 二进制格式：`.mcut`（80 字节文件头含 30 字节双层级词典权重 + 类型表 + `FusedTrie`）与 `.mdict`（32 字节文件头 + 混合脚本标记 + Daciuk 最小无环 FST）均带魔数、加载期越界校验与 `ihash::hash32` 校验和，校验通过即可零拷贝引用。

## 离线训练与预构建词典

预构建词典保持持续迭代，语料较传统静态词库更新及时：除 `Ultra-FineWeb-zh`、`FineWeb-2` 与 Universal Dependencies 基础语料外，同时接入 [Bluesky](https://bsky.network/) 真实社交网络实时热词，使 `嘉豪`、`情绪价值`、`硬控`、`草台班子`、`打工人`、`大模型`、`小红书`、`脆友`、`松弛感`、`智能体`、`豆包`、`青鳥` 等当代新词开箱即准确切分。

完整语料、爬虫与训练工具已独立托管在 [mcut_train](https://atomgit.com/i18n-site/mcut_train)：

- 基于 PageRank 的社交语料采集（`mcut_train crawl`）：结合直播流与主题种子构建多语种关注关系图，经主题敏感 Personalized PageRank 筛选活跃账号（默认 `min_follower = 10`、简繁中文不设上限有多少抓多少），过滤低发帖与刷关注号后按 `data/{zh,zh-TW,ja,th}` 分语言目录以每人一个 [NestedText](https://nestedtext.org/)（`.nt`）文件存储；写入前自动做单作者内原帖与 SimHash 去重并支持按 `last_rkey` 断点增量更新。
- 语义哈希去重（`mcut_train dedup`）：使用 64 位 Charikar SimHash 与 5 段 LSH（海明距离不超过 4 判定相似）跨帖去重并分割独立分句，同步输出带作者标识的语料流以度量跨作者分布。
- 双流无监督新词挖掘（`mcut_train mine`）：融合多 shard 网页语料与社交多作者语料流，综合 Min-Split 互信息（PMI）、左右分支熵（[Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)）、邻接种类数（[Feng et al. 2004](https://aclanthology.org/J04-1004/)）与 C-value 子串吸收纠偏发现新词，并经 `filter/*.txt` 与人工词表审计过滤碎片及噪声。
- AutoPhrase 词性边界 + 词级 MDL EM 自蒸馏（`mcut_train em-segment`）：借鉴 [AutoPhrase](https://arxiv.org/abs/1702.04457) 与 Unigram LM（[Kudo 2018](https://arxiv.org/abs/1804.10959)），仅将通过词性边界与词级 MDL 压缩增益检验的高内聚新词并入词表，执行 3 轮 EM Viterbi 重分词并经 OpenCC（`s2twp`/`s2hk`）与真实繁中社交新词融合生成双层级核心/扩展词表。
- L1-L2 线性 SVM 与影响度裁剪（`mcut_train train`）：坐标下降求解 L1 正则 L2-loss 线性 SVM，按频率加权影响度 $\sum |w| \cdot \sqrt{f}$ 筛选高收益 n-gram 并量化打包为 `.mcut`。

需要定期抓取最新社交语料并重训更新词典时，按下面步骤执行：

```bash
# 1. 克隆独立语料与训练仓库
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. 基于 PageRank 增量抓取最新 Bluesky 语料至 data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. 语义哈希去重、双流新词挖掘、EM 重分词并重训 6 档模型到 mcut_dict
./script/train_all.sh

# 4. 审计新增 OOV 词表及新旧模型分词对比（将噪声词追加至 filter/zh.txt 后重跑即可）
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. 将文本词典编译为零拷贝 .mdict 二进制词典，或查看模型/词典统计信息
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## 性能评测明细

${ ./bench/detail.md }
