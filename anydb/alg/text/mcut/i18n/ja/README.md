# mcut

ゼロコピー、低メモリ、高スループット、多言語混合（簡体中国語、繁体中国語、日本語、タイ語など）に対応する形態素解析ライブラリ。全文検索、ハイライト位置特定、リソース制約環境向け。

新語や現代SNSのホットワードは手動ルールなしで自然に区切れる（例：`企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`、`新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`、`这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。`C++`、`Rust语言`、`GPT-4o模型` などのスクリプト横断ドメイン専用語は、プレビルド済みの `.mdict` ユーザー辞書により語全体として直接ロックできる。

統一された多言語自動識別インターフェースのみを公開する：すぐ使えるグローバルインスタンス `MCUT` と設定可能な `Cutter::builder()` は共にゼロコスト静的ディスパッチ trait `Cut` を実装。コアロジックの crate `mcut` と言語別に分割されたオプションモデルパッケージは完全にデカップリング（デフォルトでは大辞書を埋め込み、小辞書の選択または全除去して外部マウントも可能）；全モデルは `&'static [u8]` リードオンリースライスでオンデマンドページフォールトマッピング、コールドスタート時ヒープ割り当てゼロ、推論は純漢字スタック上ファストパス + `fearless_simd` ベクトル化境界判定、定常時 `cut_each` はヒープ割り当てゼロ、全ライブラリ `#![forbid(unsafe_code)]`。

## 性能評価

${ ./bench.md }

## 使用法と分詞モード

以下の例は [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) と同じロジックです：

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
  // 1. すぐ使えるグローバルインスタンス MCUT による precise、full、search モードのデモ
  let text = "南京市长江大桥";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. 混合言語、繁体字中国語、英語/数字/バージョン番号識別子の自動認識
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

  // 3. ゼロヒープ割り当てストリーミング出力、空白と句読点のバイトオフセットを保持
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, 世界 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. 事前構築 .mdict ゼロコピーユーザー辞書のオーバーライド（Rust言語 / GPT-4oモデル 等のクロススクリプト専門語に対応）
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

  // 5. LangCut 経由で新言語を取り込み、組み込み多言語ミックスルーティングを維持
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ 南京市!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. ゼロコピー空モデルの統計情報を参照
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### 分詞モード

- `CutMode::Precise`：ポイントワイズ境界スコアによる 1 パス最優セグメンテーション。タイ語 TCC 音節クラスター保護とユーザー辞書ハード境界を両立。
- `CutMode::Search`：precise 単語をベースに、長さが 2 文字を超える単語について辞書ヒットの 2/3 文字部分語を補完；辞書部分語に未ヒットの長い未登録語は負閾値で弱境界分割後に原語を出力し、検索エンジンの逆インデックスリコールを向上。
- `CutMode::Full`：全辞書プレフィックスマッチを列挙（クロススクリプトユーザー辞書含む）、辞書ヒット分析に適する；辞書未ヒットの漢字は単字、日本語は細スクリプト区間、タイ語は TCC クラスターにフォールバック。

空白で分離しない語族（韓国語、英語、ロシア語、アラビア語、ギリシア語、ヘブライ語、天城文字など）は precise および search モードで単語内のアポストロフィ、ハイフン、アンダースコア、カンマ区切り/小数点結合を自動保持（例：`UTF-8`、`GPT-4o`、`v1.20.3`、`1,000,000`、`3.5`、`don't`、`по-русски`、`foo_bar`）。数字は `TokenKind::Number` に統一マーク。

### 辞書の階層分割パッケージングと機能裁剪

モデル重みを「言語 × スケール」で 6 個の依存ゼロ `#![no_std]` データ crate に分割し、`dep:` で厳格ゲート制御によりオンデマンド取得；今後はアルゴリズム crate のみのアップグレード時に辞書データ再ダウンロード不要。同一言語の large/small 機能が同時に有効な場合（例：`--all-features` または複数依存の混用）、加算優先で大辞書を選択しリンカによるデッドコードエリミネーションで小辞書を除去：

| 機能 / 辞書パッケージ | 辞書 / スロット規模 | 原始サイズ | 圧縮ダウンロード (`gz`) | 評価維持 `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`、デフォルト） | 158,000 語 / 328,032 スロット | 4.15 MiB | 2.12 MiB | 簡体字 `0.9804`（境界 `0.9930`）· 繁体字 `0.9591` |
| `mcut_ja`（`ja`、デフォルト） | 60,000 語 / 161,960 スロット | 2.09 MiB | 1.03 MiB | 日本語 `0.9843`（境界 `0.9943`） |
| `mcut_th`（`th`、デフォルト） | 35,000 語 / 158,360 スロット | 1.99 MiB | 1.00 MiB | タイ語 `0.9214`（境界 `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 語 / 101,360 スロット | 1.35 MiB | 0.68 MiB | 簡体字 `0.9162`（境界 `0.9695`）· 繁体字 `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 語 / 60,328 スロット | 0.82 MiB | 0.39 MiB | 日本語 `0.9816`（境界 `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 語 / 108,576 スロット | 1.37 MiB | 0.68 MiB | タイ語 `0.9015`（境界 `0.9629`） |

- デフォルト機能：`default = ["global", "lg"]`（グローバル `MCUT` と `zh`/`ja`/`th` の大語彙を有効化し、3 言語合計で `8.23 MiB` の元データ / `4.15 MiB` の `gz` ダウンロード）。
- 軽量エッジビルド：`default-features = false, features = ["global", "sm"]`（3言語小型語彙合計 `3.54 MiB` 原始 / `1.76 MiB` `gz` ダウンロード）。
- 言語別裁剪とミックス：単独 `zh` 有効化、または `["global", "zh", "ja-sm"]` 等のミックスに対応。
- 外部ゼロ埋め込み：`default-features = false` でモデルと `MCUT` を一切埋め込まず、`Model::from_slice` / `UserDict::from_slice` と組み合わせて実行時 `mmap` スライスをゼロコピーマッピング；`Cutter::builder().with_model(model)` で特定言語をオーバーライドする場合、対応する組み込み `.rodata` ページが全くアクセスされない。

## 中国語常用文の分詞効果

以下は `mcut_bench -- --sample` 実測による、`MCUT` が中国語のよくある曖昧文、繁体文、多言語混在文での出力：

| 原文 | Precise モード | Search モード |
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

新語や現代のソーシャルメディア流行語も、手動ルールなしで自然にセグメント化できます（例：`这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。`C++`、`Rust言語`、`GPT-4oモデル` などのクロススクリプト分野固有用語は、プリビルドの `.mdict` ユーザー辞書で単語全体としてロック可能です（上のセクションのステップ 4 を参照）。

## アルゴリズムと設計

- ブロックベクトル化・ポイントワイズ線形分類（PLC）：[Vaporetto](https://arxiv.org/abs/2406.17185) を参考に、分かち書きを各文字ギャップにおける線形スコアリングとしてモデル化し、Viterbi ラティスとヒープ動的配列を完全に排除する。通常パスでは固定 128 スロット連続スタックバッファと [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` によるプレフィックストリム一括境界判定を採用；純 BMP 漢字短句はさらにミニマルスタック・ファストパスに収束し、3 バイトステップで直接デコード、`HAN4` 型バイアスを事前フォールド、`i16` 溢出不発生を数学的に証明した前提の下、単一命令 `wrapping_add` で累積加算を行い、追加ワークメモリは定数 $O(1)$。`Search` モードではスコアリング段階で `u64`/`u128` ビットマスクに記録された 2/3 文字語典ヒット結果を再利用し、長語の二次テーブル参照を不要とする。
- 8 スロット SWAR SwissTable フューズドプレフィックスツリー（`FusedTrie`）：単文字重み、2/3-gram 重み、二層語典プレフィックスマッチングを同一の静的ゼロコピー構造に融合し、読み込み時に固定スロットグループのスライスで検証することで、ホットパスのセグメンテーションと除算オーバーヘッドを回避する。ホットゾーンの BMP 漢字は直接索引配列で 1 ステップ、14-bit コンパクト文字 ID にマッピング；4 バイト単文字重みテーブルは L1 キャッシュに常駐；深さ ≥ 2 の遷移スロットはグループ 8 スロット単位の `u64` キャリーレス SWAR 7-bit タグ並列比較を採用し、約 95% のミスクエリは単文字制御バイトのロード後に主スロットテーブルをアクセスせずに終了；内部ノードには 20-bit 子ノードブルームフィルタと 2-bit 語彙強弱階層ビットを付与し、4 文字先行のソフトウェアプリフェッチでメモリアクセスレイテンシをマスクする。
- SIMD 文境界スキャンとクロススクリートルーティング：仮名なし文書は `fearless_simd` `u8x16` 区間一括高速判定で文単位切り分けをスキップ、CJK 句読点と全角シンボルは範囲ファストパスで Unicode スロートーブルルックアップを回避；仮名を含む文書は仮名と 515 個の中日相互排他漢字（`O(1)` コンパイル時 `[u64; 328]` ビットマップルックアップ）で中・日・文内混合セグメントルーティングを自動判定。
- 統一ゼロコスト trait 抽象化：`Cut` が `MCUT`、`Cutter`、`PlcSegmenter` エントリを統一、`LangCut` と `LangPack` はコンパイル時ジェネリクスチェーン `LangChain<L, E>`（またはスライス/`Vec`）で新言語を拡張、ゼロサイズプレースホルダ `NoLang::IS_EMPTY` がコンパイル時に不要分岐を排除。
- `.mcut` と `.mdict` バイナリ形式：`.mcut`（80 バイトファイルヘッダに 30 バイト 2 層辞書重み + 型テーブル + `FusedTrie`）と `.mdict`（32 バイトファイルヘッダ + 混合スクリプトマーク + Daciuk 最小非巡回 FST）は共にマジックナンバー、ロード時範囲外検証、`ihash::hash32` チェックサムを備え、検証通過でゼロコピー参照可能。

## オフライン学習と事前構築辞書

プリビルド辞書は継続的にイテレーションされ、コーパスは従来の静的辞書よりタイムリーに更新されています：`Ultra-FineWeb-zh`、`FineWeb-2`、Universal Dependencies のベーシックコーパスに加え、[Bluesky](https://bsky.network/) のリアルタイムなソーシャルネットワークの流行語も同時に接続し、`嘉豪`、`情绪价值`、`硬控`、`草台班子`、`打工人`、`大模型`、`小红书`、`脆友`、`松弛感`、`智能体`、`豆包`、`青鳥` などの現代の新語を即座に正確にセグメント化します。

完全な語料、クローラ、訓練ツールは [mcut_train](https://atomgit.com/i18n-site/mcut_train) に独立ホスティング：

- PageRank ベースのソーシャルコーパス収集（`mcut_train crawl`）：ライブ配信とトピックシードを組み合わせてマルチリンガルなフォロー関係グラフを構築し、トピックセンシティブな Personalized PageRank でアクティブなアカウントをスクリーニング（デフォルト `min_follower = 10`、簡体・繁体中国語には上限を設けず可能な限り取得）、低投稿・フォロワー水増しアカウントをフィルタした後、`data/{zh,zh-TW,ja,th}` の言語別ディレクトリに 1 人 1 ファイルの [NestedText](https://nestedtext.org/)（`.nt`）ファイルとして保存；書き込み前に自動で同一著者内での元投稿と SimHash による重複排除を実施し、`last_rkey` によるチェックポイントからの増分更新をサポート。
- セマンティックハッシュ重複排除（`mcut_train dedup`）：64ビット Charikar SimHash と5セグメント LSH（ハミング距離4以下で類似判定）により投稿横断重複排除と独立文節分割を行い、著者標識付き語料ストリームを同期出力して著者横断分布を測定。
- 双流無監督新語発掘（`mcut_train mine`）：マルチシャード Web 語料とSNSマルチ著者語料ストリームを融合し、Min-Split 相互情報（PMI）、左右分岐エントロピー（[Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)）、隣接種類数（[Feng et al. 2004](https://aclanthology.org/J04-1004/)）、C-value 部分文字列吸収補正を総合して新語を発見し、`filter/*.txt` と人手語彙監査でフラグメント・ノイズをフィルタリング。
- AutoPhrase 品詞境界 + 語レベル MDL EM 自己蒸留（`mcut_train em-segment`）：[AutoPhrase](https://arxiv.org/abs/1702.04457) と Unigram LM（[Kudo 2018](https://arxiv.org/abs/1804.10959)）を参照し、品詞境界と語レベル MDL 圧縮利得の検証を通過した高内聚新語のみを語彙に統合し、3ラウンド EM Viterbi 再区切りを実行、OpenCC（`s2twp`/`s2hk`）と実際の繁体中国語SNS新語の融合により二層階核心/拡張語彙表を生成。
- L1-L2 線形 SVM と影響力クリッピング（`mcut_train train`）：座標下降法で L1 則化 L2-loss 線形 SVM を解き、周波数重み付き影響力 $\sum |w| \cdot \sqrt{f}$ により高収益 n-gram を選別し、量子化して `.mcut` にパッケージ。

最新SNS語料の定期取得と辞書の再学習更新が必要な場合は、以下の手順を実行：

```bash
# 1. 独立語料・訓練リポジトリをクローン
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank ベースで最新の Bluesky 語料を data/{zh,zh-TW,ja,th} に増分取得
./script/crawl.sh

# 3. セマンティックハッシュ重複排除、双流新語発掘、EM 再区切り、6モデルを mcut_dict に再学習
./script/train_all.sh

# 4. 新規 OOV 語彙監査と新旧モデルの区切り比較（ノイズ語を filter/zh.txt に追記して再実行すればよい）
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. テキスト辞書をゼロコピー .mdict バイナリ辞書にコンパイル、またはモデル/辞書の統計情報を確認
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## 性能評価詳細

${ ./bench/detail.md }
