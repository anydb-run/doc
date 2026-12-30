# Valkey 脚本运行时

纯 Rust 实现的 Lua 运行时为脚本提供二进制字符串、编译缓存与异步命令调用。

`compile_with_timeout` 将源码编译为可复用的指令。`ScriptStore` 通过摘要查找编译结果。每次执行用 `LuaVm::with_host` 绑定当前宿主，重新设置 `KEYS` 和 `ARGV`。

宿主实现 `LuaHost`，负责校验访问权限与执行存储命令。指令预算、超时和取消限制脚本执行，计量由引擎在运行时外部完成。

## 运行示例

在 `db/valkey` 目录运行 `cargo run --example cache`。

```rust
use anydb_base::TimeoutBudget;
use anydb_valkey_lua::{Result, ScriptStore, compile_with_timeout};

fn main() -> Result<()> {
  let src = b"return KEYS[1]";
  let mut cache = ScriptStore::new();
  let compiled = compile_with_timeout(src, TimeoutBudget::empty())?;
  cache.insert(src, compiled);
  let digest = ScriptStore::sha1hex(src);
  let _script = cache.find(&digest)?;
  Ok(())
}
```
