# anydb_copr

Compile `ExprIr` subtrees that the optimizer determines can be pushed down into TiPB expressions for shared use by SQL planning and TiKV Coprocessor.

Before compilation, reconfirm that the expression can be pushed down. Any subtree that cannot be pushed down causes an immediate error and is left for the upper layer to evaluate locally. Once separated into its own crate, the KV client no longer depends on the SQL expression, function, and tokenization stack.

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

## API

- `compile_expr_ir`: Validates pushdown eligibility and compiles the root node and its arguments into a TiPB expression with type signatures.
