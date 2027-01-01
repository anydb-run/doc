# 在线扩容与运维

对象存储池的扩容、权重引流、限速排空与硬盘上下线属于集群级基础设施运维，统一走管理端口下的 `/api/v1/obj/pool/*` 接口（建议仅在内网或管理网开放，仅限根租户 `CAP_CLUSTER_ADMIN` 权限调用，鉴权模型详见 [控制面分工与令牌](../deploy/control.md)）。

## 扩容推荐流程

把新机器或新硬盘编成更省空间的宽比例纠删码新池时，推荐按以下顺序不停服完成：

- 扩容预检：调用 `POST /api/v1/obj/pool/expand/preflight` 校验新池参数与盘状态是否合法，不产生实际变更。
- 在线挂载新池：确认预检通过后，调用 `POST /api/v1/obj/pool/expand` 把新池挂入当前集群并推进拓扑世代号（`generation`）。
- 权重引流：调用 `POST /api/v1/obj/pool/weight` 调高新池写入权重（或降低老池权重），使新增对象自动落向新池。
- 排空老池：需要停用老池时，调用 `POST /api/v1/obj/pool/drain` 将目标池置为 `Draining` 并把写入权重归零，停止接收新写入；既有对象在至少 `K` 份分片存活时照常读取。同时触发后台跨池迁移调度器，由 `PoolRebalancer` 按预算限速把存量对象搬迁至目标池；搬迁时执行摘要校验，通过 CAS 切换 `ObjLocator` 后再删除源池旧版本，遇并发写入自动跳过避免覆盖新版本；全部对象迁完且确认零引用后自动将老池置为 `Decommissioned`。

## 接口字段说明

扩容预检与挂载新池共用 `ExpandPoolSpec`（按结构自动区分 `ClusterPoolSpec` 或 `LocalPoolSpec`）；本地单机池（`LocalPoolSpec`）字段如下：

- `pool_id`：新池编号（整数）。
- `data_cnt`：纠删码数据份数 `K`。
- `parity_cnt`：纠删码校验份数 `M`。
- `stripe_byte`：条带大小（字节）。
- `weight`：新池初始写入权重。
- `tier`：可选存储层级标签（如 `standard`）。
- `sets`：属于该池的纠删码集合列表。

调整池权重（`POST /api/v1/obj/pool/weight`）：

```json
{
  "pool_id": 2,
  "weight": 100
}
```

排空老池（`POST /api/v1/obj/pool/drain`）：

```json
{
  "pool_id": 1
}
```

后台跨池迁移会把游标与已处理世代号持久化到 `sys/heal/rebalance/{pool_id}/v1`，进程重启后自动从检查点断点续传。

查询后台跨池迁移进度（`GET /api/v1/obj/pool/rebalance`）：管理端口返回以下顶层 JSON 字段，用于确认排空池是否正在搬迁、是否遇到并发冲突或失败重试以及何时进入 `Decommissioned`：

- `ok`：请求是否成功（成功时为 `true`）。
- `active`：当前是否存在处于 `Draining` 状态的池且调度器仍在运行。
- `draining_pool_li`：当前处于 `Draining` 状态、等待或正在迁移的池编号列表。
- `current_pool_id`：最近一轮调度处理的源池编号（无活跃池或已清空时为 `null`）。
- `migrated_objs`：累计已成功迁移并切换出排空池的对象数。
- `migrated_bytes`：累计已成功迁移的载荷字节数。
- `skipped_objs`：累计因冲突或并发变更而跳过的对象数。
- `conflicts`：累计观测到的目标端内容冲突次数。
- `version_conflicts`：累计观测到的并发写入或删除导致的源版本冲突次数。
- `cleaned_up`：累计在恢复流程中清理的历史已提交切换记录数。
- `decommissioned_pools`：累计已完成排空并进入 `Decommissioned` 状态的池数量。
- `errors`：累计调度轮次出错并进入退避重试的次数。
- `last_error`：最近一次错误的诊断信息（无错误时为 `null`）。
- `batch_cnt`：最近处理池检查点中累计执行的迁移批次数。
- `completed`：最近处理池检查点是否已扫描到列表末尾。
- `stopped`：调度器循环是否已在停机流程中正常退出。

上线或下线指定硬盘端点（`POST /api/v1/obj/pool/drive`）：

```json
{
  "endpoint": "/mnt/nvme0",
  "online": false
}
```

成功响应会返回 `ok: true` 以及更新后的拓扑世代号 `generation`（硬盘开关接口还会返回 `toggled` 表示本次是否发生状态切换）。

## 共识成员状态查询

集群共识成员的状态查询与变更通过同一管理端口的 `/api/v1/witness/*` 提供：

- `GET /api/v1/witness/status`：查询当前共识成员与拓扑状态。
- `POST /api/v1/witness/add-candidate`：加入候选节点。
- `POST /api/v1/witness/begin-reconfig`：发起成员变更。

## 下一步

- [对象存储层架构](../arch/storage.md)：了解纠删码比例选择与在线热扩容原理。
- [故障恢复](./recovery.md)：了解读写容错、后台自愈、节点宕机与老节点重新上线。
- [控制面分工与令牌](../deploy/control.md)：了解集群运维路径的安全边界与命令行入口。
