# anydb_expr

anydb の純粋な計算スカラー式カーネル。

式は `ExprIr` のフラットなスライスにコンパイルされる。同一の中間表現は、ゼロアロケーションの単行評価と、`fearless_simd` ベースのカラム形式マイクロバッチ評価の両方を駆動する。組み込み関数は、一般的な PostgreSQL 19 スカラー、拡張整数、および JSONB をカバーする。

パーサー、カタログ、ストレージエンジンに依存せず、データベース接続なしでオフライン実行できる。

## 使い方

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 定数式：2 + 3。読み取り専用セグメントに直接格納される。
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

// 定数畳み込みはコンパイル時に行われる。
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

// カラム形式評価：同一の中間表現でマイクロバッチをフィルタリングし、選択ベクトルを更新する。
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

完全な例は `examples/expr.rs` を参照すること。

## Features

デフォルトでは方言機能が有効にならない。方言非依存のスカラーカーネルと PostgreSQL セマンティクスのみがコンパイルされる。

- `pg`：PostgreSQL セマンティクスおよびプッシュダウン判定。
- `mariadb`：MariaDB 算術、`ENUM`/`SET`、`YEAR`、ベクトル文字列変換、JSON、および `MATCH AGAINST` モジュール。
- `oracle`：Oracle 専用関数。`NVL`、`DECODE`、`TO_CHAR`、日付、および正規表現ブランチを含む。

各アップストリーム crate は実際に評価する方言のみを有効にする。そのため、Valkey とコントロールプレーンのビルドでは SQL 方言の式はコンパイルされない。

## インターフェース

- `ExprIr`、`ExprId`、`ExprNode`：フラットな式ツリー。ノードと引数は2つの独立したスライスに格納され、`'static const` 定数とコンパイル時畳み込みをサポートする。
- `EvalCtx`、`eval_row`：固定スタックフレーム上で反復実行される単行評価。算術演算と比較演算ではメモリをアロケーションしない。
- `eval_batch`、`eval_batch_project`：カラム形式マイクロバッチ評価。フィルタリングと `int4` 算術射影に SIMD を使用し、`SelVec` を更新して、単行評価と一致する結果を生成する。
- `can_cast`、`type_class`：暗黙変換、代入変換、明示変換を区別するためのコンパイル時変換マトリックス。
- `FuncId`、`FUNC_BY_NAME`：`phf` のパーフェクトハッシュを用いた組み込み関数レジストリ。
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`：TiKV プッシュダウンセマンティクスの判定器。`ExprIr` 内の共通部分式に対してメモ化を行い、計算量は `O(V + E)`。
- `SchemaHint`、`ColumnHint`：列と引数の静的型、`numeric` の精度、およびテキストのソート規則。

## 組み込み関数

- 文字列：`lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`。部分文字列検索は `memchr::memmem` によってサポートされる。
- 正規表現：ユーザー定義の regex 演算子と `regexp_*` 関数のみ `regex` と `fancy-regex` を使用する。
- 時刻と UUID：`now`、`date_trunc`、`extract`、`age`、`timezone`、および `uuidv4` と `uuidv7`。
- JSONB：`->`、`->>`、`#>`、`#>>`、`@>`、`?` に対応する関数。`sonic-rs` によってサポートされる。
- 数学とハッシュ：`abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` など。
- ベクトル：`vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`。マイクロカーネルは TiKV の `VectorFloat32` と一致する。
- 拡張整数（`i8` から `u128`）のオーバーフローとゼロ除算チェックは `anydb_int` に委譲される。

## TiKVプッシュダウン

- `ExactPushable`：TiKV と完全に等価なセマンティクスを持つ演算子。三値論理、`IS NULL`、整数および固定長バイナリ比較、`vec_l2_norm`、`vec_dims` を含む。
- `GuardPushable`：実行層で必要条件が満たされていることが証明された場合にのみプッシュダウン可能。浮動小数点演算子はオペランドと結果がともに有限値であることを要求する。整数除算は除数がゼロでなく、商がオーバーフローしないことを要求する。ベクトル距離演算子は `f32` 累積がオーバーフローしないことを要求する。コサイン距離はさらにベクトルがゼロでないことを要求する。`numeric` は精度が38桁を超えないことを要求する。
- `LocalOnly`：TiKV とセマンティクスを一致させることができない演算子。浮動小数点から整数への変換、無制約または38桁を超える `numeric` 値、正規表現 `~`/`~*`、C 以外のソート規則、`JSONB` と `INET`、および TiPB コンパイラが生成できない `Int128`/`Uint128`/`Uuid` リテラルと未置換パラメータを含む。

## セマンティクス

- 三値論理：`AND` と `OR` は短絡評価をサポートする。`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE`、`NULLIF` は PostgreSQL セマンティクスに従う。
- オーバーフローは `22003` を返す。ゼロ除算は `22012` を返す。
- バッチフィルタリングは結果が `TRUE` の行のみを保持する。既存の選択ベクトルはビット単位で AND 演算される。
