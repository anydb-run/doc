# tier_codec

シングルコアのストレージエンジン向けの階層型圧縮・復号ライブラリ。入力の特性とストレージ層に応じて、無圧縮保存、LZ4、Zstd 圧縮を選択する。

## 主な特徴

- `LocalTierCodec` は生成したスレッド上でのみ使用できる。`with_local_tier_codec` は初回の借用時にヒープ上にアラインメント済みのコーデックを生成し、同一スレッドでは以降それを再利用し、スレッド終了時に解放する。ネストした借用は `CodecBusy` を返す。生フレームのデコードにはコーデックの初期化を要しない。
- マジックナンバーと高エントロピー高速スクリーニング：JPEG、PNG、WebP、MP4、HEIC、GZIP、ZSTD などの既に圧縮されたマジックナンバーを自動識別して直接バイパス。大容量入力には FearlessSIMD を用いて分布をサンプリングし、inherited_high_entropy を透過伝送することで再探索を回避する。
- 効果と安全策：圧縮率が約 3.125% に満たない場合や入力が小さい場合は自動的に Raw にフォールバック。デコンプレッションの上限とデコードウィンドウを厳格に検証し、デコンプレッション・ボムを防ぐ。

## 使用例

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
