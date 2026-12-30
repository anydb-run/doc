# anydb_usage

基于 R03 同构静态表（`usage_delta`、`usage_meta_delta`、`usage_rollup` 与 `usage_pub`）的跨组织用量累计、小时折叠、实时汇总读取与存量对账引擎。前台请求通过 `UsageSink` / `UsageSender` 将增量交由每核本地队列，后台由 `UsageCollector` 汇总并经 `KvUsageStore` 写入 KV 存储。登录角色、网络流量与读写次数等诊断指标保留在管理端内存视图中。

## 实时与按月汇总读取

`KvUsageStore` 通过 `src/ops.rs` 提供 O(1) 点查接口与懒结算月度读接口（均接受 `TimeoutBudget` 与 `AbortToken` 取消检查）：

- `KvUsageStore::read_db_summary`：O(1) 读取单库实时空间汇总（`DbSummary`，自动过滤已退役墓碑）。
- `KvUsageStore::read_user_space`：O(1) 读取单个用户在指定组织与引擎下的实时空间占用（`UserSpaceSummary`）。
- `KvUsageStore::read_org_space`：O(1) 读取组织的实时空间汇总（`OrgSpaceSummary`）。
- `KvUsageStore::read_user_month` 与 `KvUsageStore::read_org_month`：基于 `UsageCtx` 与当前空间水位对空闲小时执行惰性结算，返回指定月份的 `MonthSummary`。

## 增量写入与小时折叠

- 前台服务通过 `channel` / `channel_pair` 获取 `UsageSink` 与 `UsageReceiver`（经 `UsageReceiver::into_collector` 构造 `UsageCollector`）；`UsageCollector::flush_in` 返回距下次刷盘的等待间隔，空闲时等待下个整点或按配置刷盘周期提交，`finish_input` 在优雅停机时排空队列。
- `KvUsageStore::fold_sealed_hours` 在单事务 CAS 重试循环内通过 `read_many_txn` 确认存活增量行，将其折叠至库、属主、组织及祖先链汇总（`OrgRollupState`），并在同一事务原子删除已归并的明细键。
- 队列背压与容量估算沿用 `LocalUsageMap` / `LocalMetaUsageMap` 分块批量提交：未在队列拥堵前落盘的内存增量不会计入持久汇总。

## 共享存储与独立写入

通过 `with_shared_engine` 登记共用同一键空间的引擎。PG 和 Valkey 在同一次扫描中按 `engine_id` 分别汇总，未标记引擎的元数据归键空间所属引擎处理。

Valkey 各工作线程独立交接。小时明细键包含 `writer_epoch`，同一写入方重试时覆盖自己的累计值，多个写入方在结算时求和。用户和资源分别汇总，不能把两个维度相加。月度汇总保留收发字节与 `lua_cpu_ns`。

## 存量对账与世代隔离

- `KvUsageStore::reconcile_bottommost_stock` 与 `recalculate_prefix_stock` 用于底层静态存量与前缀扫描重算，通过单调重组水位 `GRANULARITY_RECONCILE_WM` 防止旧作业重放，并在单事务内联动更新库、属主、叶子组织与祖先组织汇总。
- `KvUsageStore::reconcile_bucket_incarnation`、`retire_bucket_incarnation` 与 `read_effective_org_space` 为对象存储桶提供按 `incarnation` 世代隔离的增量统计与退役墓碑保护。

## 运行测试

在 AnyDB 仓库根目录执行：

```bash
./test.sh --module tenant -p anydb_usage
```
