# mcut_bench

独立ベンチマークツールを用い、同一のコーパスとコンパイル最適化の条件で、[mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) と主要な Rust 単語分割ライブラリ（[jieba-rs](https://docs.rs/jieba-rs)、[charabia](https://docs.rs/charabia)、[unicode-segmentation](https://docs.rs/unicode-segmentation)）のスループット、コールドスタート時のヒープメモリ使用量、およびプロセスの RSS 使用量を横断的に比較する。

このツールはローカルでの評価とデータ収集にのみ使用され、外部公開は行われない。

## 実行方法

```bash
# 全エンジンの独立サブプロセスによるメモリとスループット評価を実行
cargo run --profile bench -p mcut_bench

# SVG 図表とドキュメントジェネレーター用に JSON 収集結果を出力
cargo run --profile bench -p mcut_bench -- --json data/local.json

# 比較用 SVG 図表を生成し、中英両言語の評価ドキュメントに書き込み
./bench/bench.js --local

# 一般的な簡体字・繁体字中国語および混合テスト文の Precise / Search 分かち書き結果を出力
cargo run --profile bench -p mcut_bench -- --sample
```

## 評価設計

- プロセス分離：デフォルトのメイン制御モードでは、各エンジンに対して独立した `--worker <engine>` サブプロセスを生成し、各ライブラリ内部の静的キャッシュやロード済み辞書がヒープメモリや `Max RSS` を互いに汚染することを防ぐ。
- メモリ統計：カスタム `#[global_allocator]` の原子カウンターにより、ヒープ生存バイト数、ヒープピーク、割り当て回数をリアルタイムで記録し、`libc::getrusage` でシステムの実際の最高水位レジデントセット（`Max RSS`）を収集する。
- シナリオカバレッジ：`mcut-stream`（デフォルトの大型辞書）、`mcut-sm`（小型辞書）、`mcut-zh` と主要ベースラインを同時に比較し、簡体字中国語短文（`zh_short`）、簡体字中国語長文（`zh_doc`）、繁体字中国語長文（`zht_doc`）、中国語検索モード（`zh_search`）、日本語長文（`ja_doc`）、タイ語長文（`th_doc`）、7言語混合長文（`mixed_doc`）をカバーする。
- 対照範囲：`charabia` ではオフラインで利用可能な範囲内で `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` を有効化（ビルド時にネット接続を必要とする大型辞書のダウンロードを対象とする `japanese` と `korean` 機能は含まない）。
