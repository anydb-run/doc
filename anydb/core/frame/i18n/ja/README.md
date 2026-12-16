# anydb_frame

適応圧縮フレーム。レコード、ページ、スピルファイルに対して、CRC32による整合性チェックを伴うLZ4エンコードを提供します。

短いペイロードや圧縮不能なペイロードはそのまま保存されます。フレームは、圧縮によって実際に利点が得られる場合にのみ追加されます。フレームヘッダーには元々の長さとIEEE CRC-32が記録されます。展開時には、マジックナンバー、バージョン、長さ、チェックサムがすべて検証され、切断や破損が検出されます。デフォルトの展開後出力の最大サイズは64 MiBです。

## 使用方法

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

高頻度で呼び出す場合は、同じバッファを再利用してください。

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## インターフェース

- `Frame::pack_adaptive`: 短いペイロードや圧縮不能なペイロードはそのまま返されます。フレームのマジックナンバーで始まる生ペイロードは常にフレーム化されるため、2つの形式を区別できます。
- `Frame::pack_adaptive_into`: 呼び出し元のバッファに書き込み、別の`scratch`バッファを介して圧縮バッファを再利用します。同じサイズのデータを繰り返し圧縮する場合、バッファの再初期化は行われません。
- `Frame::unpack`: フレーム化されていない入力はそのまま借用されます。フレーム化された入力は展開されて、所有バイトとして返されます。
