# anydb_frame

適応圧縮フレームにより、レコード、ページ、および溢写ファイルに対して CRC32 完全性検証付き LZ4 エンコードを提供します。

短いペイロードと圧縮不能なペイロードはそのまま保存され、圧縮に明確な利得がある場合にのみフレームが付加されます。フレームヘッダーには元の長さと IEEE CRC-32 が記録され、アンパック時にマジックナンバー、バージョン、長さ、チェックサムを一括検証することで、切り詰めや破損を検出できます。解凍結果のデフォルト上限は 64 MiB です。

## 使用方法

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("パッキング");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("アンパッキング") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("圧縮可能なペイロードにはフレームが付加されます"),
}
```

高頻度の呼び出しでは、同じバッファを再利用できます：

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("パッキング");
```

## インターフェース

- `Frame::pack_adaptive`：短いペイロードと圧縮不能なペイロードはそのまま返します。フレームマジックナンバーで始まる元のペイロードには常にフレームが付加され、2つの形式が区別可能であることが保証されます。
- `Frame::pack_adaptive_into`：呼び出し元のバッファに書き込み、独立した `scratch` で圧縮バッファを再利用します。同じサイズのデータを繰り返し圧縮する場合、再度クリアする必要はありません。
- `Frame::unpack`：フレームが付与されていない入力はそのまま借用し、フレームが付与された入力は解凍後に独自所有のバイトを返します。
