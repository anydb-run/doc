# anydb_plpgsql

PostgreSQL 19 の PL/pgSQL コンパイラ、インタープリターおよび例外サブトランザクションエンジン。

`CREATE FUNCTION`、`CREATE PROCEDURE` および匿名 `DO` ブロックをインデックス付き IR にコンパイルし、所属する `hio` レアクター上で実行する。変数スロットはコンパイル時に番号付けられ、実行時には `Vec<OwnedDatum>` のインデックスで直接読み取りを行い、名前解決は行わない。

## 使用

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

  // コアごとにキャッシュ 1 つ。ヒット後はコンパイル済み IR をそのまま再利用する。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 実際のエグゼキューターは prepare/execute を TiKV トランザクションとカタログに接続する。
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

- パラメータと返り値：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、スカラー、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 制御フロー：`DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、動的 `EXECUTE ... USING`。
- 例外：`EXCEPTION` を持つブロックに入ると暗黙のセーブポイントをプッシュする。キャッチ後は当該ブロックの書き込みと新規悲観ロックのみをロールバックし、ローカル変数は保持され、トランザクションは復元可能（`25P02` には遷移しない）、`GET STACKED DIAGNOSTICS` に値を格納する。
- トランザクション制御：トップレベルの非アトミックな `CALL procedure()` のみ `COMMIT`/`ROLLBACK` が許可される。明示的トランザクション、通常関数、トリガーおよび `EXCEPTION` ブロック内では `2D000` を返す。`COMMIT` にまたがる `FOR rec IN SELECT` のカーソルはループ進入時にマテリアライズ済み。
- `LANGUAGE sql` のインライン解析：`InlineEligibility` が易变性、重複評価、`STRICT` 整合性、`SECURITY DEFINER`、関数レベルの `SET` および再帰呼び出しループを検査する。

## セマンティクス

- `DECLARE ... CONSTANT` は初期値が必須。定数への代入はコンパイル時に拒否される。`NOT NULL` 変数に `NULL` を書き込むと `22004` が発生する。
- `GET CURRENT DIAGNOSTICS` は `ROW_COUNT` のみを受理する。`GET STACKED DIAGNOSTICS` は例外フィールドを受理し、アクティブなハンドラーがない場合 `0Z002` を報告する。
- `AND` / `OR` は SQL の三値論理に従い短絡評価するため、`false AND expr` では `expr` が評価されない。
- ブロックに入ると当該ブロックで宣言されたスロットがリセットされ、ループ内の `DECLARE` ブロックは各イテレーションで空変数から始まる。
- `END` ラベルはブロックまたはループのラベルと一致しなければならない。ネストされたブロックはセミコロンで終わる必要がある。
- `OUT` パラメータ付きの `RETURNS SETOF record` 関数は `RETURN NEXT;` で行を返す。`OUT` パラメータ付きのスカラー関数は実行が末尾に達した際に出力行を返す。

## 設計

`PlSqlHost` はゼロオーバーヘッドの `!Send` trait であり、呼び出し側はシングルスレッド内で静的ディスパッチにより渡す。インタプリタは SQL テキストと引数をホストに渡すのみで、式内の関数呼び出しや型変換もホスト経由で行われるため、ここではディレクトリや型の I/O に依存しない。

`LoweredRoutine` はコンパイル成果物を `anydb_sql_vm` へロータリングした凍結エントリであり、ルーチン名と共有仮想マシンのエントリブロックを保持する。`run` は PostgreSQL の式セマンティクスで呼び出しスレッド上を実行する。中間表現は引き続き進化させられるが、呼び出し側はこのシグネチャのみに依存する。

`EXCEPTION` のセーブポイント深度は `PlSqlHost::savepoint_depth` 経由で公開される；`TableStore` は深度がゼロより大きい場合、楽観的 `kv_flush` を遅延させ、ディスク書き込み済みのキーがローカルでポップ不能になる事態を回避する。

関数キャッシュは OID またはソーステキストのハッシュでインデックス付けし、侵入型リンクリストで LRU を維持する。検索、昇格、淘汰はいずれも `O(1)` である。
