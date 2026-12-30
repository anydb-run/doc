![mcutと主要Rustトークナイザーライブラリのメモリ使用量と多言語スループット比較](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

実測プラットフォーム：**Apple M2 Max**（`darwin · arm64 · 本機実測 · bench profile (LTO=fat)`）。各エンジンは独立したサブプロセス内で隔離して計測（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| エンジン | コールドスタート (ms) | 常駐 Live ヒープ (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | 定常時 1 回あたりアロケーション |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 回 / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 回 / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 回 / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 回 / 662424 B |

- **ヒープゼロ常駐と極めて低い RSS**：`mcut-stream` / `mcut-sm` は `&'static [u8]` の只読フォールトマッピングのみで動作し、`Init Heap = 0.0 KB`。`jieba-rs`（ヒープ 32.5 MB）や `charabia`（ヒープ 44.7 MB）と比較して約 1 桁の物理メモリを削減。
- **ホットパスにおけるヒープアロケーションゼロ**：`cut_each` ストリーミング API はドキュメントの各分かち書きでヒープアロケーションを `0` 回実行；`jieba-rs` と `charabia` はそれぞれ `1` 回と数千回のヒープアロケーションが発生。
- **簡体字・繁体字と多言語を完全カバー**：`mcut-stream` と `mcut-sm` は簡体字中国語、繁体字中国語、日本語、タイ語、および7言語混在テキストをネイティブでサポート。`charabia` はオフラインのデフォルト特性では日本語が含まれていません。詳細は[完全評価明細](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)を参照。
