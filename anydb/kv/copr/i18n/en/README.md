# anydb_copr

Compiles the `ExprIr` subtrees the optimizer marked pushable into TiPB expressions shared by SQL planning and the TiKV coprocessor.

The compiler rechecks pushability and rejects anything that must stay local. Keeping it separate lets the KV client avoid the SQL expression, function and tokenizer stacks.

## Usage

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

## Interface

- `compile_expr_ir`: validates pushability and compiles the root and its arguments into a typed TiPB expression.
