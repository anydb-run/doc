# crc32c_simd

ハードウェアアクセラレーション対応の Castagnoli 校验ライブラリ。ストリーミング方式のゼロアロケーション増分計算と、標準ライブラリなし環境における安全なテーブル駆動フォールバックに対応。

## 主な特徴

- ハードウェア命令による高速パス：aarch64 では 3WAY 並列 CRC 命令とコンパイル時シフトテーブルの折り畳みを使用し、x86_64 では 3WAY の SSE4.2 命令と実行時機能検出を組み合わせて自動ルーティングを切り替える。
- コンパイル時安全フォールバック：ハードウェアアクセラレーション非対応または std 機能を無効化したターゲットでは、コンパイル時に生成された 8WAY スライステーブル参照実装に自動的にフォールバックする。
- ゼロアロケーションストリーミングインターフェース：単回検証用 crc32c、増分継続計算用 crc32c_append、再利用可能な状態マシン Crc32cHasher を提供する。

## 使用例

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // 単回計算による標準テストベクトル
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // 分割継続計算とストリーミングハッシャーの結果が一致
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
