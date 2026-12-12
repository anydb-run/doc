# anydb_expr

anydb の純粋計算スカラー式カーネル。

式はフラットスライス `ExprIr` にコンパイルされ、同じ IR がゼロ割り当ての1行評価と `fearless_simd` ベースの列形式マイクロバッチ評価を同時に駆動する。組み込み関数は PostgreSQL 19 でよく使われるスカラー関数、拡張整数型、JSONB をカバーする。

パーサー、カタログ、ストレージエンジンに依存せず、データベース接続なしでオフライン実行できる。

## 使用

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 定数式：2 + 3。直接読み取り専用セグメントに常駐。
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

// 定数畳み込みはコンパイル時に完了する。
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// 1行評価：列の値は評価コンテキストから提供される。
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

// 列形式評価：同じ IR でマイクロバッチをフィルタし選択ベクトルを更新。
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

## 特性

デフォルトではいかなる方言機能も有効にせず、方言に依存しないスカラーカーネルと PostgreSQL セマンティクスのみをコンパイルする。

- `pg`：PostgreSQL セマンティクスとプッシュダウン判定。
- `mariadb`：MariaDB の算術、`ENUM`/`SET`、`YEAR`、ベクトルテキスト変換、JSON、`MATCH AGAINST` モジュール。
- `oracle`：Oracle 専用関数（`NVL`、`DECODE`、`TO_CHAR`、日付、正規表現分岐を含む）。

各上位 crate は自身が実際に評価する方言のみを有効にするため、Valkey とコントロールプレーンのビルドでは SQL 方言の式がコンパイルされない。

## インターフェース

- `ExprIr`、`ExprId`、`ExprNode`：フラットな式ツリー。ノードと引数は2つのスライスに分けて保存し、`'static const` 定数とコンパイル時畳み込みをサポートする。
- `EvalCtx`、`eval_row`：1行評価。固定スタックフレームで反復実行し、算術と比較では割り当てを行わない。
- `eval_batch`、`eval_batch_project`：カラム形式のマイクロバッチ評価。フィルタリングと `int4` 算術投影は SIMD を経由し、`SelVec` を更新。結果は単一行評価と一致する。
- `can_cast`、`type_class`：コンパイル時変換マトリックス。暗黙変換、代入、明示変換を区別する。
- `FuncId`、`FUNC_BY_NAME`：`phf` 完全ハッシュによる組み込み関数レジストリ。
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`：TiKV プッシュダウンのセマンティクス判定。`ExprIr` の共通部分式に基づきメモ化し、計算量は `O(V + E)`。
- `SchemaHint`、`ColumnHint`：カラムとパラメータの静的型、`numeric` の精度、テキストのソート規則。

## 組み込み関数

- 文字列：`lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`。部分文字列検索は `memchr::memmem` に基づく。
- 正規表現：ユーザー定義の正規表現演算子と `regexp_*` 関数のみが `regex` と `fancy-regex` を使用する。
- 時刻と UUID：`now`、`date_trunc`、`extract`、`age`、`timezone`、および `uuidv4`、`uuidv7`。
- JSONB：`->`、`->>`、`#>`、`#>>`、`@>`、`?` に対応する関数。`sonic-rs` に基づく。
- 数学とハッシュ：`abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` など。
- ベクトル：`vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`。マイクロカーネルと TiKV `VectorFloat32` に一致。
- `i8` から `u128` までの拡張整数型のオーバーフローと除算ゼロチェックは `anydb_int` に委譲する。

## TiKV プッシュダウン

- `ExactPushable`：3 値論理、`IS NULL`、整数型と固定長バイナリの比較、`vec_l2_norm` と `vec_dims` などセマンティクスが完全に等価な演算子。
- `GuardPushable`：実行層で条件が証明された後にのみプッシュダウン可能。浮動小数点演算子はオペランドと結果が有限であること、整数除算は除数がゼロでなく商がオーバーフローしないこと、ベクトル距離は `f32` の累積がオーバーフローしないこと、コサイン距離はさらにゼロでないベクトルであること、`numeric` は精度が 38 を超えないことを要求。
- `LocalOnly`：浮動小数点から整数への変換、無制限または 38 桁超の `numeric`、正規表現 `~`/`~*`、C 以外のソート規則、`JSONB` と `INET` など TiKV と整合性を保てない演算子、および TiPB コンパイラがコード生成できない `Int128`/`Uint128`/`Uuid` のリテラルと未置換パラメータ。

## セマンティクス

- 3 値論理：`AND`、`OR` はショートカット評価。`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE`、`NULLIF` は PostgreSQL と一致。
- オーバーフロー時は `22003`、除算ゼロ時は `22012` を返す。
- バッチ処理のフィルタリングでは結果が `TRUE` の行のみを保持し、既存の選択ベクトルはビット単位で積集合を取る。
