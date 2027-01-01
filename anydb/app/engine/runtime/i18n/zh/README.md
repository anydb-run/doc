# anydb_runtime

每核共享的协议无关集群运行时。各引擎前端都构建在它之上，因此任何前端都不依赖另一个协议包。

- [它解决什么问题](#它解决什么问题)
- [使用方式](#使用方式)
- [接口](#接口)
- [特性](#特性)

## 它解决什么问题

计算节点上的每个内核都要解析键空间、打开目录、读取租户与用量、跟进目录变更、维护 GC 安全点。这些能力与线协议无关，放进协议包会迫使各引擎互相依赖，因此本 crate 只保留共性部分：

- 键空间集合：一个 `<prefix>_sys` 控制面，每个启用的引擎一个 `<prefix>_<engine>` 数据面，每个视图只绑定一个存储后端
- 目录、租户平面，以及写入全部启用引擎平面的用量存储
- 有序目录变更流，以及投影为工作核失效通知的转换
- 每键空间的 GC 安全点、屏障与目录 GC 队列推进
- 共享的配置、错误与每核指标类型

## 使用方式

存储后端与变更流主体都是静态泛型，所有调用单态化，运行期不选择存储变体。`slot_li` 列出控制面与各引擎平面。调用方为每个启用的键空间视图解析一个 `(槽位, 编解码器, 后端)` 三元组，再装配运行时：

```rust
use std::rc::Rc;

use anydb_ddl::SafePointSet;
use anydb_runtime::{CoreClusterRuntime, CoreKeyspaceSet, Result};
use anydb_spi_kv::KvStore;
use anydb_spi_type::{KeyspaceCodec, KeyspaceLayout, KeyspaceSlot};

// 每个视图三元组由调用方的 KvStore 实现解析。
fn assemble<B: KvStore + Clone>(
  layout: KeyspaceLayout,
  view_li: impl IntoIterator<Item = (KeyspaceSlot, KeyspaceCodec, B)>,
  safe_point: Rc<SafePointSet>,
) -> Result<CoreClusterRuntime<B>> {
  let keyspace = CoreKeyspaceSet::from_view_li(layout, view_li)?;
  CoreClusterRuntime::from_part(7, keyspace, safe_point)
}
```

`CoreClusterRuntime<B>` 默认使用后台 CDC 变更流主体。需要其他变更流时显式传入 `S: CdcFeedSpi`。

## 接口

- `CoreKeyspaceSet<B>`：解析后的键空间视图，由 `from_view_li` 从 `(槽位, 编解码器, 后端)` 三元组构建
- `CoreClusterRuntime<B, S = BackgroundCdcFeed>`：单核的节点内运行时，提供 `node_id()`、`keyspace()`、`catalog()`、`safe_point()`、`tenant_plane()`、`usage_store()`、`open_usage_channel()`、`cancel_hub()`、`cancel_registry()` 与 `delete_keyspace_range()`
- `CoreClusterRuntime::register_kv_barrier`：为长任务固定一个键空间水位，返回可续期的句柄
- `open_sys_meta_cdc` 与 `open_key_range_cdc`：基于静态变更流主体 `S` 为每个键空间打开一条有序变更流
- `runtime::advance_gc` 与 `runtime::advance_gc_routed`：按存活屏障推进键空间安全点，并清空可回收的 GC 任务
- `AnyDbConfig`：完整的引擎配置；`validate` 将其转为 `ValidatedConfig`，其中带有已校验的 `TlsPolicy`
- `RuntimeMetric`：守护进程 `/metrics` 端点采样的每核计数器

## 特性

`[features]` 只有 `default = []`，没有可选特性。行为仅通过静态泛型 `B: KvStore` 与 `S: CdcFeedSpi` 选择。
