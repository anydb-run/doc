# anydb_copr

把优化器判定可下推的 `ExprIr` 子树编译为 TiPB 表达式，供 SQL 规划与 TiKV Coprocessor 共用。

编译前再次确认表达式可下推，不可下推的子树直接报错，由上层留在本地求值。独立成 crate 后，KV 客户端不再依赖 SQL 表达式、函数与分词栈。

## 使用

```rust
use anydb_copr::compile_expr_ir;
use anydb_expr::EvalPolicy;

fn push_down<'a>(
  ir: &anydb_expr::ExprIr<'a>,
  root: anydb_expr::ExprId,
  schema: &anydb_expr::SchemaHint<'a>,
) -> anydb_kv::KvResult<anydb_kv_proto::tipb::Expr> {
  compile_expr_ir(ir, root, schema, EvalPolicy::PG)
}
```

## 接口

- `compile_expr_ir`：校验可下推性，把根节点及其参数编译为带类型签名的 TiPB 表达式。
