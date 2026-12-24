# anydb_plpgsql

PostgreSQL 19 の PL/pgSQL コンパイラ、インタプリタ、および例外サブトランザクションエンジン。

`CREATE FUNCTION`、`CREATE PROCEDURE`、および匿名 `DO` ブロックをインデックス化された中間表現（IR）にコンパイルします。この IR は所属する `hio` レアクター上で実行されます。変数スロットはコンパイル時に番号付けされ、実行時には `Vec<OwnedDatum>` を介してインデックスで直接読み込まれるため、名前による検索は不要です。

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

  // コアごとにキャッシュを 1 つ用意し、ヒットした場合はコンパイル済みの IR を直接再利用します。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("キャッシュ");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 実際の実行器は、prepare/execute を TiKV のトランザクションおよびディレクトリに接続します。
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

- パラメータと戻り値：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、スカラー、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 制御フロー: `DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、ダイナミック `EXECUTE ... USING`。
- 例外処理：`EXCEPTION` を含むブロックに進入すると、暗黙的なセーブポイントがプッシュされます。捕捉した後、そのブロック内で実行された書き込み操作と新規の悲観的ロックのみがロールバックされ、ローカル変数は保持されます。トランザクションは利用可能な状態を維持し（`25P02` 状態にはなりません）、`GET STACKED DIAGNOSTICS` が埋められます。
- トランザクション制御：最上位の非アトミックな `CALL procedure()` のみ `COMMIT`/`ROLLBACK` が許可されます。明示的なトランザクション、通常関数、トリガー、および `EXCEPTION` ブロックはすべて `2D000` を返します。`COMMIT` をまたぐ `FOR rec IN SELECT` カーソルは、ループ開始時に具体化されます。
- `LANGUAGE sql` のインライン解析：`InlineEligibility` は、可変性、重複評価、`STRICT` の整合性、`SECURITY DEFINER`、関数レベルの `SET`、および再帰呼び出しのループをチェックします。

## 意味論

- `DECLARE ... CONSTANT` には初期値が必要です。定数への代入はコンパイル時に拒否されます。`NOT NULL` 変数に `NULL` を書き込むと `22004` がスローされます。
- `GET CURRENT DIAGNOSTICS` は `ROW_COUNT` のみを受理します。`GET STACKED DIAGNOSTICS` は例外フィールドを受理し、アクティブなプロセッサが存在しない場合は `0Z002` をスローします。
- `AND` / `OR` は SQL の三値論理に従って短絡評価を行うため、`false AND expr` は `expr` を評価しません。
- ブロックに進入すると、そこで宣言された変数スロットがリセットされます。ループ内の `DECLARE` ブロックでは、各イテレーションの開始時に変数が空になります。
- `END` タグは、それが属するブロックまたはループのタグと一致する必要があります。ネストされたブロックはセミコロンで終了しなければなりません。
- `OUT` パラメータを持つ `RETURNS SETOF record` 関数は、`RETURN NEXT;` を介して行を返します。`OUT` パラメータを持つスカラー関数は、実行が末尾に達したときに出力行を返します。

## 設計

`PlSqlHost` はオーバーヘッドのない `!Send` trait です。呼び出し側は単一コア内で静的ディスパッチを介して渡します。インタプリタは SQL テキストとパラメータのみをホストに渡し、式内の関数呼び出しや型変換もホストを介して行われるため、この層はディレクトリや型 I/O に依存しません。

`LoweredRoutine` は、コンパイル出力を `anydb_sql_vm` に低減した後の凍結されたエントリポイントです。ルーチン名と共有仮想マシンのエントリブロックを格納し、`run` は呼び出しコア上で PostgreSQL の式セマンティクスに従って実行されます。コンパイル表現は引き続き進化させることができ、呼び出し側はこの単一のシグネチャにのみ依存します。

`EXCEPTION` のセーブポイントの深さは `PlSqlHost::savepoint_depth` によって公開されます。深さが 0 より大きい場合、`TableStore` は楽観的な `kv_flush` を遅延させ、すでに永続化されたキーがローカルでポップできなくなる事態を回避します。

関数キャッシュは OID またはソーステキストのハッシュでインデックス付けされ、侵入型連結リストによって LRU リストが維持されます。検索、昇格、および降格はすべて `O(1)` です。
