# fsst_str

FSST静的シンボルテーブルアルゴリズムに基づく短文字列圧縮ライブラリ。単一文字列の独立デコードと、標準ライブラリなし環境をサポート。

URL、ファイルパス、テナントキー、ログフィールドなど、繰り返し度が高い短テキストに適しています。

[fearless_simd](https://crates.io/crates/fearless_simd) を用いてエスケープバイトをスキャンし、エスケープなしのデータブロックでは分岐なしのシンボルコピーパスを実行します。

${ ./bench.md }

## 特徴

- 短文字列単独のランダムデコードが可能。データブロック全体のデコードは不要
- 複数回の反復学習で静的シンボルテーブルを訓練し、利得に基づいて高頻度の短文字列を絞り込み
- 決定論的でコンパクトなシンボルテーブルのシリアライズと厳格なフォーマット検証。破損入力ではエラーを返すがクラッシュは引き起こさない
- エスケープスキャンには移植性が高く安全な SIMD を採用。デフォルトで実行時命令セット検出を有効にし、デフォルト機能を無効にすれば標準ライブラリなし環境でも使用可能
- unsafe コードゼロ、追加の実行時依存ゼロ

## 使用例

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // サンプルから静的シンボルテーブルを訓練
  let compressor = Compressor::train(&sample_li);
  // シンボルテーブルをシリアライズし、逆シリアライズを厳格に検証
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // 出力バッファを再利用して圧縮とデコードを実行
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## インターフェース説明

### Compressor

- `train`：サンプルスライスを受け取り、複数回の反復訓練を実行して圧縮器を構築
- `compress`：出力バッファをクリアした後に圧縮バイトストリームを書き込み、ループでの再利用を容易にする
- `compress_vec`：圧縮し、新規割り当てのバイト配列を返す
- `decompressor`：同一シンボルテーブルを共有する独立デコーダーを生成
- `symbol_count`：現在のシンボルテーブルに収録されているシンボル数を返す

### Decompressor

- `to_bytes`：シンボルテーブルを決定論的なバイト列としてエクスポート
- `from_bytes`：マジックナンバー、バージョン、長さ、ペイロードの境界を検証した後にシンボルテーブルをロード
- `decompress`：出力バッファをクリアした後に単一の独立デコードを実行
- `decompress_vec`：デコードし、新規割り当てのバイト配列を返す
- `symbol_count`：現在のシンボルテーブルに収録されているシンボル数を返す

### Error

- `InvalidFormat`：マジックナンバー、バージョン、または末尾バイトレイアウトが不正
- `Truncated`：テーブルのメタデータ、テーブルペイロード、またはエスケープバイトストリームが切断されている
- `InvalidSymbolCode`：圧縮ストリームが現在のシンボルテーブルの範囲外のコードを参照している
- `InvalidTable`：シリアライズされたシンボルテーブルが不正なシンボル長を宣言している
