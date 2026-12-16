# anydb_plpgsql

PostgreSQL 19 の PL/pgSQL コンパイラ、インタープリタ、および例外サブトランザクションエンジン。

このコンパイラは `CREATE FUNCTION`、`CREATE PROCEDURE`、および匿名 `DO` ブロックをインデックス付き IR にコンパイルし、所有する `hio` リアクタで実行します。変数スロットはコンパイル時に番号付けられ、実行時には `Vec<OwnedDatum>` を経由してインデックスで直接参照され、名前解決は行われません。

## 使用方法

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // コアごとに 1 個のキャッシュ。ヒット時はコンパイル済み IR がそのまま再利用されます。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("キャッシュ");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 実際のエグゼキュータは prepare/execute を TiKV トランザクションおよびカタログに接続します。
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## 機能

- パラメータと戻り値: `IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、スカラー、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 制御フロー: `DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、ダイナミック `EXECUTE ... USING`。
- 例外: `EXCEPTION` 付きブロックに入ると暗黙のセーブポイントがプッシュされます。キャッチ後は、そのブロック内で行われた書き込みおよび新規悲观ロックのみがロールバックされ、ローカル変数は保持され、トランザクションは引き続き利用可能（`25P02` には遷移しない）であり、`GET STACKED DIAGNOSTICS` が設定されます。
- トランザクション制御: 最上位の非アトミック `CALL procedure()` のみで `COMMIT`/`ROLLBACK` が許可されます。明示的なトランザクション、通常の関数、トリガー、および `EXCEPTION` ブロックは `2D000` を返します。`COMMIT` にまたがる `FOR rec IN SELECT` カーソルは、ループ開始時にマテリアライズされます。
- `LANGUAGE sql` インライン解析: `InlineEligibility` は、ボラティリティ、反復評価、`STRICT` 整合性、`SECURITY DEFINER`、関数レベルの `SET`、および再帰呼び出しサイクルを確認します。

## 意味論

- `DECLARE ... CONSTANT` には初期値が必須です。定数への代入はコンパイル時に拒否されます。`NOT NULL` 変数に `NULL` を書き込むと `22004` が送出されます。
- `GET CURRENT DIAGNOSTICS` は `ROW_COUNT` のみを受け付けます。`GET STACKED DIAGNOSTICS` は例外フィールドを受け付け、アクティブなハンドラーが存在しない場合は `0Z002` を送出します。
- `AND` / `OR` は SQL の三値論理に従ってショートサーキットするため、`false AND expr` では `expr` は評価されません。
- ブロックに入ると、そのブロックが宣言したスロットがリセットされます。ループ内の `DECLARE` ブロックは、各イテレーション時に空の変数から開始します。
- `END` ラベルは、対応するブロックまたはループのラベルと一致する必要があります。ネストされたブロックはセミコロンで終了させる必要があります。
- `OUT` パラメータを持つ `RETURNS SETOF record` 関数は `RETURN NEXT;` 経由で行を返します。`OUT` パラメータを持つスカラー関数は、実行が末尾に達した時点で出力行を返します。

## 設計

`PlSqlHost` はゼロオーバーヘッドの `!Send` トレイトです。呼び出し元は単一コア内で静的ディスパッチを通じてこれを渡します。インタープリタは SQL テキストとパラメータのみをホストに渡し、式内の関数呼び出しや型変換もホストを介するため、このレイヤーはカタログや型の I/O に依存しません。

`LoweredRoutine` は、コンパイル済み出力を `anydb_sql_vm` にローディングした後の固定エントリポイントです。ルーティン名と共有バーチャルマシンへのエントリブロックを格納し、`run` は呼び出し元コア上で PostgreSQL の式セマンティクスで実行されます。コンパイル表現は引き続き進化させることができますが、呼び出し元はこの 1 つのシグネチャだけに依存します。

`EXCEPTION` のセーブポイント深度は `PlSqlHost::savepoint_depth` を通じて公開されます。深度が 0 を超えると、`TableStore` はすでに永続化されたキーをローカルでポップできなくなるのを避けるため、楽観的 `kv_flush` を先送りします。

関数キャッシュは OID またはソーステキストのハッシュでインデックスされ、intrusive linked list により LRU リストを維持します。参照、昇格、追い出しはいずれも `O(1)` です。
