# anydb_runtime

每核共享的协议无关集群运行时。PostgreSQL、MariaDB、Oracle 与 Valkey 前端共用这一层，避免任何一个前端反向依赖另一个协议包。

## 它解决什么问题

一个计算节点每核都需要解析 Keyspace、打开目录、读取租户与用量、订阅目录变更、推进 GC 安全点。这些能力与线协议无关，放在协议包内部会迫使引擎之间互相依赖。

本 crate 只保留协议无关部分：

- 五视图 Keyspace 解析（`<prefix>_sys` 与四枚 `<prefix>_<engine>`）
- 目录、租户平面与跨引擎用量汇总
- 有序目录变更订阅与跨核失效投影
- PD 安全点注册与目录 GC 队列推进

## 使用方式

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

真实集群改用 `CoreClusterRuntime::connect_real`，其余接口一致。

## 特性

- 空特性：仅真实 TiKV/PD 路径
- `mock`：启用进程内 TiKV/PD 模拟器，供测试与单机调试
- `sql`：附带协议无关的 SQL 运行环境 `SqlRuntimeEnv`，供 SQL 方言前端复用

`mock` 不会进入发布构建；`sql` 只引入执行上下文、方言、分词、分区与元组键，不引入任何协议解析器。
