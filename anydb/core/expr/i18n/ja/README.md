# anydb_expr

anydb の純粋な計算スカラー式カーネル。

式は `ExprIr` のフラットなスライスの形でコンパイルされ、同じ IR がゼロアロケーションの単一行評価と `fearless_simd` ベースのカラムナマイクロバッチ評価の両方を駆動する。組み込み関数は PostgreSQL 19 の一般的なスカラー、拡張整数、JSONB をカバーする。

パーサ、カタログ、ストレージエンジンへの依存がなく、データベース接続なしでオフライン実行できる。

## Usage

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 定数式: 2 + 3、読み取り専用セグメントに直接配置される。
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// 定数折り込みはコンパイル時に完了する。
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// 単一行評価: 列の値は評価コンテキストによって供給される。
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// カラムナ評価: 同じ IR がマイクロバッチをフィルタリングし、選択ベクトルを更新する。
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

完全な例は `examples/expr.rs` を参照。

## Features

デフォルトでは、どのダイアレクト機能も有効になっておらず、ダイアレクト非依存のスカラーカーネルと PostgreSQL セマンティクスのみがコンパイルされる。

- `pg`: PostgreSQL セマンティクスおよびプッシュダウン判定。
- `mariadb`: MariaDB 演算、`ENUM`/`SET`、`YEAR`、ベクトルテキスト変換、JSON、`MATCH AGAINST` モジュール。
- `oracle`: `NVL`、`DECODE`、`TO_CHAR`、日付および正規表現ブランチを含む、Oracle 固有の関数。

各アップストリームクレートは、実際に評価する方言のみを有効にします。そのため、Valkeyおよびコントロールプレーンのビルドでは、SQL方言の式はコンパイルされません。

## インターフェース

- `ExprIr`, `ExprId`, `ExprNode`: ノードと引数を2つの独立したスライスに格納するフラットな式ツリーで、`'static const`定数とコンパイル時定数畳み込みをサポートします。
- `EvalCtx`, `eval_row`: 固定スタックフレーム上で反復的に実行される単一行評価です。算術演算と比較ではメモリ割り当てを行いません。
- `eval_batch`, `eval_batch_project`: 列指向のマイクロバッチ評価です。フィルタリングと`int4`算術プロジェクションではSIMDを使用して`SelVec`を更新し、単一行評価と整合する結果を生成します。
- `can_cast`, `type_class`: 暗黙的キャスト、代入キャスト、明示的キャストを区別するコンパイル時キャストマトリクスです。
- `FuncId`, `FUNC_BY_NAME`: `phf`による完全ハッシュを使用する組み込み関数レジストリです。
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKVプッシュダウンのセマンティクスを判定し、`ExprIr`内の共通部分式に対して`O(V + E)`の計算量でメモ化します。
- `SchemaHint`, `ColumnHint`: 列とパラメータの静的型、`numeric`の精度、およびテキストの照合順序を指定します。

## 組み込み関数

- 文字列: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`。部分文字列検索には`memchr::memmem`を使用します。
- 正規表現: ユーザー定義の正規表現演算子と`regexp_*`関数のみが`regex`と`fancy-regex`を使用します。
- 日時とUUID: `now`, `date_trunc`, `extract`, `age`, `timezone`、および`uuidv4`と`uuidv7`。
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?`に対応する関数で、内部で`sonic-rs`を使用します。
- 数学とハッシュ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`など。
- ベクトル: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`。マイクロカーネルはTiKVの`VectorFloat32`と整合しています。
- 拡張整数（`i8`から`u128`まで）のオーバーフローとゼロ除算のチェックは、`anydb_int`に委譲されます。

## TiKVプッシュダウン

- `ExactPushable`: 3値論理、`IS NULL`、整数および固定長バイナリの比較、`vec_l2_norm`、`vec_dims`など、セマンティクスがTiKVと完全に等価な演算子です。
- `GuardPushable`: 実行レイヤーが必要条件を満たしたことを証明した後にのみプッシュ可能。浮動小数点演算子はオペランドおよび結果が有限であることを要する。整数除算は除数がゼロでなく、かつ商がオーバーフローしないことを要する。ベクトル距離演算子は`f32`の累積がオーバーフローしないことを要する。コサイン距離はさらにベクトルがゼロでないことを要する。`numeric`は精度が38桁を超えないことを要する。
- `LocalOnly`: TiKVと一貫性を維持できない演算子。例えば浮動小数点から整数への変換、無制限または38桁を超える`numeric`値、正規表現`~`/`~*`、C以外のコロケーション（照合順序）、`JSONB`、`INET`、さらにTiPBコンパイラが出力できない`Int128`/`Uint128`/`Uuid`リテラルおよび未置換パラメータを含む。

## セマンティクス

- 三値論理: `AND`および`OR`はショートサーキットする。`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE`、`NULLIF`はPostgreSQLのセマンティクスに従う。
- オーバーフローは`22003`を返す。ゼロ除算は`22012`を返す。
- バッチフィルタリングでは、結果が`TRUE`の行のみが保持される。既存の選択ベクトルはビット単位で論積（積集合）が計算される。
