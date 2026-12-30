# 在线扩容与运维

对象存储池的扩容、权重引流、限速排空与硬盘上下线属于集群级基础设施运维，统一走管理端口下的 `/api/v1/obj/pool/*` 接口（建议仅在内网或管理网开放，仅限根租户 `CAP_CLUSTER_ADMIN` 权限调用，鉴权模型详见 [控制面分工与令牌](../deploy/control.md)）。

## 扩容推荐流程

把新机器或新硬盘编成更省空间的宽比例纠删码新池时，推荐按以下顺序不停服完成：

- 扩容预检：调用 `POST /api/v1/obj/pool/expand/preflight` 校验新池参数与盘状态是否合法，不产生实际变更。
- 在线挂载新池：确认预检通过后，调用 `POST /api/v1/obj/pool/expand` 把新池挂入当前集群并推进拓扑世代号（`generation`）。
- 权重引流：调用 `POST /api/v1/obj/pool/weight` 调高新池写入权重（或降低老池权重），使新增对象自动落向新池。
- 排空老池：需要停用老池时，调用 `POST /api/v1/obj/pool/drain` 将目标池置为 `Draining` 并把写入权重归零，停止接收新写入；既有对象在至少 `K` 份分片存活时照常读取。

## 接口字段说明

扩容预检与挂载新池共用同一请求结构（`LocalPoolSpec`）：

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
