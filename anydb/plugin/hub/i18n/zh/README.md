# anydb_plugin

内置扩展的特性聚合枢纽，按 Cargo 特性静态汇总并导出启用的内置扩展与原生 C-ABI 宿主。

## 特性

- `builtin_all`：启用全部内置扩展。
- `pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`：按需启用单个内置扩展；未启用的扩展及其依赖不会编入。
- `pg_abi`：启用原生 PostgreSQL `.control`/`.so` 发现。
- `all`：`builtin_all` 加 `pg_abi`，也是默认值。

## 组合内置与自定义插件

`builtin_plugin_set()` 返回当前特性启用的内置扩展集合，可继续叠加自定义 `PgPlugin`：

```rust
use anydb_plugin::builtin_plugin_set;

let set = builtin_plugin_set()
  .with_plugin(MyPlugin)
  .with_auto_plugin_factory(|| MyCorePlugin::new());
```

`with_plugin` 只注册扩展，等待 `CREATE EXTENSION`；`with_auto_plugin` 在启动时自动安装。持有 `Rc`/`Cell` 等核内状态的插件用 `with_plugin_factory` 或 `with_auto_plugin_factory`，由每个工作核自行重建实例。

`register_enabled_builtins()` 把同一集合直接写入现有的 `PluginRegistry`，适合嵌入式测试或自定义装配。
