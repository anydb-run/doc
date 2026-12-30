# icode

RustとJavaScript向けの列形式バイナリシリアライズライブラリ。

Rust側は`serde`に依存せず、`icode::Encode`と`icode::Decode`の派生マクロでエンコード・デコードを実装します。JavaScript側は[@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode)がエンコード・デコードと静的コード生成を提供し、Rust側のワイヤフォーマットと互換です。

出力は決定論的なリトルエンディアン符号化形式を採用し、異なるアーキテクチャやバイトオーダーの環境でも同一のバイトストリームを生成します。

同じフレーム形式において、構造体の末尾にデフォルト値付きフィールドを追加した後でも、新旧の構造体は相互に読み取ることができる。Rust は入力中の文字列を `&str` として借用（リファレンス）することをサポートしている。

旧フレーム形式からアップグレードする際は、まず旧デコーダで既存データをデコードし、その後新エンコーダで再エンコードする。Rust 側と JavaScript 側を同期して更新すること。新旧形式が併存する場合、デコーダの選択は外部のバージョン識別子で行い、末尾バイトだけで形式を判断してはならない。

## パフォーマンス評価

${ ./bench.md }

## 使用方法

### Rust

完全な実行可能コードは [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) を参照してください。

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// Defaultを実装していない型は、デコード時に値が欠落した場合`#[icode(default = ...)]`で初期化します。
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// 既存のフィールド順序と型は変更せず、構造体の末尾にのみ新しいフィールドを追加します。
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// コンテナレベルの`#[icode(default)]`は、個別に指定されていないフィールドに対してDefault::default()をデフォルトで使用します。
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. 構造体と列挙型の基本的なエンコード・デコード。`icode::Encode`と`icode::Decode`を派生。
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. Bufferを再利用し、呼び出し間のヒープ割り当てを削減。
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. ゼロコピーで`&'a str`フィールドを借用してデコード。
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. 構造体末尾のフィールド進化に対する双方向互換性（ネストされた構造体を含む）。
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

インターフェースと派生マクロの詳細：

- `encode` / `decode`：1回のシリアライズと逆シリアライズのエントリーポイント。
- `Buffer`：内部の列バッファとエンコーダ状態を複数回にわたって再利用し、繰り返しのメモリ割り当てを回避します。
- `Encode` / `Decode<'a>` / `DecodeOwned`：派生マクロで生成されるエンコード・デコードtraitをサポートします。デフォルトの`derive`機能を無効にした場合、コアインターフェースと手動実装のみがコンパイルされます。
- `#[derive(icode::Encode, icode::Decode)]`：名前付き構造体、タプル構造体、ユニット構造体、列挙型に対応し、借用ライフタイムパラメータも利用可能です。

### JavaScript

JavaScript側は[@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode)によってエンコード・デコードが提供されます。完全な例は[basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js)を参照してください。

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. コンビネータを使用して直接、列形式でエンコード・デコード。
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. 構造体末尾のフィールド進化に対する双方向互換性。
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. スパース配列列挙型（空洞は無ペイロードのバリアントを表す）。
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. 数値記述に基づき、必要に応じてインポートするJSエンコード・デコードモジュールを生成。
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

JavaScriptモジュールの詳細：

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`：エンコード・デコードを独立したコンビネータに分離。構造体、タプル、列挙型のペイロードはすべて位置配列にマッピングされ、バンドラと組み合わせて必要な部分のみをツリーシェイキングで最適化します。
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`：数値型記述に基づき静的JSエンコード・デコードモジュールを生成し、コマンドラインツール`icode2js`で一括出力します。
- 完全な型一覧、エラーコード、コード生成に関する説明は[icode.jsドキュメント](https://atomgit.com/i18n-site/rs/tree/main/icode.js)を参照してください。

## 構造の進化と互換性

構造体は位置ベースでフィールドを対応付ける。エンコード済みフィールドの順序・型・エンコード方式を不変とし、末尾にデフォルト値付きフィールドを追加すればバージョン間で読み取りが可能になる。このルールはネストされた構造体やコレクション内の構造体にも適用される。

- 新構造体で旧データを読み取るとき、欠落した末尾カラムにはデフォルト値を埋めるのみ。宣言済みのカラムが切り詰められた場合はエラーを返す。
- 旧構造体で新データを読み取ると、未知の末尾カラムはスキップされ、再エンコード時にこれらのカラムは破棄される。拡張フィールドを保持する必要がある場合は、完全な構造を理解しているプログラムによって書き戻すこと。
- 同型フィールドの順序を入れ替えると、意味がサイレントに変化し得る。通常タプルと列挙型ペイロードは独立した構造体境界を持たないため、拡張が必要な場合は構造体でラップする。複数バリアントの列挙型において末尾に構造体を含むバリアントを追加し、新バリアントの件数がゼロである場合、新旧バージョン間で双方向読み取りが可能になる。一方、単一バリアントの列挙型を複数バリアントに拡張するとタグカラムのレイアウトが変わるため、この対象外である。
- コレクションのキーの一意性を維持すること。読み取り後に異なるキーが同一値にマージされた場合、`BTreeMap` と `BTreeSet` は `Error::DuplicateKey` を返す。

設定属性の詳細：

- `#[icode(default)]`（フィールド）：構造体末尾に追加されたフィールドをマークします。値が欠落している場合は`Default::default()`が呼び出されます。この属性以降のスキップされないフィールドも同様に`default`または`skip`をマークする必要があります。
- `#[icode(default)]`（構造体）：現在の構造体内で個別に設定されておらず、スキップでもないフィールドに`Default::default()`を一括で有効にします。フィールドの型は`Default`を実装している必要があります。
- `#[icode(default = 式)]`：欠落フィールドに対する初期化式を指定する。`Default` を実装していない型や、ゼロ以外のデフォルト値が必要な場合に適用。式内の `Self` は元の構造体または列挙型を指し、`return` はそのフィールドの初期値のみを返す。
- `#[icode(skip)]`：このフィールドのエンコードとデコードを無視します。デコード時には`Default::default()`で埋められるか、`#[icode(skip, default = 式)]`と組み合わせて初期値を指定できます。
- `#[icode(crate = パス)]`：crateをラップして`icode`を再エクスポートする際に、マクロ展開のパスを指定します。

ネストされたフィールド全体が欠落する場合、外層フィールドの初期化ルールに従ってオブジェクトを構築する。例の `EndpointV2` を例に取ると、既存の旧エンドポイントを読み取るとき `port` が欠落していると `8080` が得られる。エンドポイント全体が欠落しており外層が `#[icode(default)]` を使用している場合、派生された `EndpointV2::default()` はポートを `0` に設定する。

## フレーム形式

各ルート値は 1 フレームにエンコードされ、カラムデータ、先順走査で並べられた構造体メタデータ、バイト逆順で書き込まれるメタデータ総長が順に格納される。メタデータの整数値とパックカラム異常カウントはいずれも最短路無符号 LEB128 を使用。

構造体ノードがない場合でも、フレーム末尾には `0` が書き込まれる。例として `()` は `[0]` に、`7u8` は `[7, 0]` にエンコードされる。新たに追加された列挙型バリアントが初めて構造体を導入する場合でも、そのフレームで使用されていない限り、既存バリアントのフレームレイアウトは変わらない。

構造体カラムグループは要素件数がゼロを超えたときのみノードを出力し、空コレクション、`Option::None`、件数がゼロの列挙型バリアントはペイロードもノードも生成しない。ノードはまずコンパクトヘッダ `(フィールド数 << 2) | (ペイロードあり << 1) | (後続あり)` を書き、その後対応フラグが 1 の場合のみ、非ゼロのペイロードバイト数と非ゼロの後続メタデータバイト数を書く。フィールド数は `skip` を除外し、ゼロバイトフィールドを含む。後続長は現在のノードを含まない。

書き込みフィールド数を `w`、読み込みフィールド数を `r`、必須プレフィックス長を `p` とする。

- `w < p` の場合はデコードを拒否する。
- それ以外は先頭の `min(w, r)` 列を読み込む。各ネストされたノードはこのルールを独立して適用する。
- `w <= r` の場合、本ノード内のペイロードおよび後継メタデータがちょうど使い切られており、残りの `r - w` 個のフィールドはデフォルト値が使用される。
- `w > r` の場合、ノード境界に従って未知の尾部をスキップし、未知の列の内部コンテンツは解析しない。

このルールはツリーの深さで検証できる。リーフノードはフィールド数から共通プレフィックスを決定し、列がゼロバイトしか占有してなくても、その存在を判定できる。親ノードが子ノードのヘッダを読み込んだ後、まず 2 つの長さに基づいてサブツリーを切り出し、そのスライス内で再帰的にデコードする。したがって、子ノードが尾部の列をどれだけパディングまたはスキップしても、親ノードは常にサブツリーの終了位置から次の兄弟列を読み取る。各訪問済みノードは 1 回のみ読み取られ、未知のサブツリーをスキップする時間はサブツリーのサイズに依存しない。

この保証は入力のフレームが有効であり、両者が共通プレフィックスについて合意していることを必要とする。フレームにはフィールド名と型が含まれていないため、同幅フィールドの順序変更を自動検出することはできず、未知の尾部列の内部セマンティクスを検証することもできない。

## 列の検証

- ビットパック列の各デルタは `base + delta <= 255` を満たす必要があり、最終バイトの未使用の上位ビットはゼロでなければならない。デコーダはまずビット幅を用いて列全体がオーバーフローしないことを証明でき、できない場合は項目ごとに個別に検査する。
- `PFOR` はリングウィンドウを使用する。`d = (value - base) mod 256` とする。`d < 15` の場合、半バイトに `d` を直接書き込む。それ以外の値にはマーカー `15` を書き、元のバイトをマーカーの順序でエスケープテーブルに格納する。マーカーとテーブルエントリは 1 対 1 で対応しなければならない。
- 長さ列は `255` をマーカーとして、補助列に格納された長さを示す。まず各補助値が `255` 以上であることを確認し、次に総長さの上限を検査する。
- 文字列辞書では、まず各エントリの UTF-8 エンコーディングを検証し、次に重複を検査する。ハッシュが同一の候補エントリはバイト単位で比較する。新しい ID は `0` から始まり、初出順に増加する。既出の ID は繰り返し使用可能。デコード時は各行でまず ID を検査し、次に行のバイト数を累計して上限を検査し、最後に全エントリが使用済みであることを確認する。
- エンコーダはサンプリングに基づいて圧縮方式を選択できる。デコーダは完全なデータまたは証明可能な境界に基づいてのみ有効性を判定する。

## デコード上限

`decode` および `Buffer::decode` はデフォルトで列ごとに展開長を制限し、既定値は `DEFAULT_LIMIT`（`2^24`）である。集合は同列の全行の要素総数で計算し、定長配列は展開後の要素数で、文字列は展開後の UTF-8 バイト総数で計算する。圧縮率は制限額に影響しない。

`decode_with_limit(raw, max_len)` および `Buffer::decode_with_limit(raw, max_len)` は今回の呼び出しのみを対象とする。64 ビットプラットフォームでは `0..=2^30-1` を指定でき、32 ビットプラットフォームでは最大 `2^27-1` である。範囲外の場合は `Error::Len` が返される。エンコード時はデフォルトのデコード上限を適用しない。大量のデータを扱う場合は、読み取り側で十分な上限を設定するか、バッチ単位でエンコードする必要がある。上限はフレーム内で実際にデコードされる列のみを制約する。欠落フィールドのデフォルト値はローカルコードで構築されるため、呼び出し側はそのオーバーヘッドと結果の総メモリ使用量を別途制御する必要がある。

## コア設計

- 決定論的リトルエンディアン：すべての整数と浮動小数点数は固定のリトルエンディアン形式とビット幅でエンコードされるため、生成されるバイトストリームはプラットフォームのバイトオーダーやポインタ幅に依存しません。
- 列形式ストレージとバイトプレーン分割：同名のフィールドは連続して集約格納され、整数（フレーム基準値を減算後）と浮動小数点数は有効なバイトプレーンに分割されます。これにより`zlib`や`zstd`向けの局所相関性が向上します。
- 適応型列エンコード：バイトプレーンは値の分布に応じて、定数、ビット幅パッキング、`PFOR`例外パッチ、または生のチャネルから選択されます。文字列列は基数に応じて、定数、階層化辞書、生のスライスチャネルを切り替えます。
- ベクトルプリミティブの分離：アーキテクチャ固有のベクトル実装は内部の統一コアtraitに集約されます。リトルエンディアンアーキテクチャではSIMDパスに振り分けられ、その他のアーキテクチャや末尾長の場合はスカラー実装にフォールバックします。
- デコード完全性検証：決定的ルールに基づき、フレームの尾部、正規 LEB128、ノードの非ゼロフラッグの双射、列境界、圧縮列の尾部の未使用ゼロ埋めビット、列挙の判別値および UTF-8 の有効性を検証する。

## パフォーマンス評価の詳細

${ ./bench/detail.md }
