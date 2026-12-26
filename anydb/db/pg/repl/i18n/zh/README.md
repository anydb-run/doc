# anydb_pg_repl

anydb 与标准 PostgreSQL 19 服务器之间的双向逻辑复制。

出站侧是共享 `anydb_cdc` 流水线的 `ReplSinkSpi` 客户端：把已排好序的 `LogicalBatch` 编码为 `pgoutput` v1-v4，因此未改动的 PostgreSQL 19 订阅端可以直接对 `anydb` 执行 `CREATE SUBSCRIPTION`。

入站侧消费标准发布端，通过 `ReplSourceSpi::apply_batch` 应用解码后的批次并保留未变化的 TOAST 列，给每笔写入打上 `CdcOrigin::Replica`，因此出站 CDC 流不会把写入回声送出。

- [出站](#出站)
- [帧](#帧)
- [入站](#入站)
- [后端边界](#后端边界)
- [限制](#限制)

## 出站

`LsnTsoCodec` 把一个提交时间戳映射成三个 PostgreSQL 位置：

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

该映射在 TSO 低 59 位上构成全序。启动时用 `assert_commit_ts` 拒绝超出窗口的时间戳。

`PrimaryKeepalive.wal_end` 不超过 `(min_unflushed_commit_ts - 1) << 1`，心跳不会确认尚未送达从库的事务。

`ReplHandlerSpi` 处理 `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT`、`READ_REPLICATION_SLOT` 与 `START_REPLICATION ... LOGICAL`。`systemid` 取 `hash64(cluster_id, keyspace_id)`，不暴露原始集群标识。

`START_REPLICATION` 的 `streaming`、`two_phase` 与 `messages` 选项原样进入 `StreamSetup` 与发布端。`streaming` 要求 `proto_version` 为 2 及以上，`two_phase` 要求版本 3 及以上且槽位创建时启用了 `two_phase`，否则命令失败。

槽位状态写入 `SYS_REPL_SLOT`，租约 epoch 单调递增。获取、确认与释放都是对已读行的 compare-and-put 写入，两个 worker 不可能同时赢得同一 epoch；旧 worker 会得到 `LeaseFenced`，不会覆盖已确认位置。每次 `StandbyStatusUpdate` 都以 `confirmed_commit_ts - 1` 通过 `update_service_safe_point` 安装 GC Barrier，标识为带 keyspace 前缀的 `anydb_ks{keyspace}_pg_o{org}_d{db}_slot_{slot}_gen_{gen}`。

`SYS_REPL_SNAPSHOT` 在集群级保存 `SNAPSHOT 'export' | 'use' | 'nothing'` 的记录，落到任意核的 `tablesync` worker 都能读到同一个 `snapshot_ts`。导出快照时还会注册服务安全点，避免初始 `COPY` 完成前被 GC 回收。

## 帧

`engine/cdc` 的共享 `ResolvedHeap` 把数据流与 `SYS_META_OBJ` / `SYS_DDL_JOB` 事件按 `(commit_ts, start_ts)` 合并成一条顺序。排序、`OldValueCache` 补全与 `txn_source` 防回环过滤由 `engine/cdc` 负责；`PgReplSink` 只编码线帧并持有槽位租约。

- 扩展列（`i8..u128`、`vector`）在引用它的第一条 `Relation ('R')` 之前宣告 `Type ('Y')`。
- `Relation` 只设置 `0x01` 键标志；`NOT NULL` 与默认值由订阅端目录提供。
- 前像来自流水线中旧值完整的批次；冷缺失时回退到 `commit_ts - 1` 读取。仍然缺失则流报错；更新绝不会作为插入发出。
- v4 中止记录携带 24 字节的 `abort_lsn` / `abort_time` 正文。
- 事务逐条产出，每行之间会排空帧队列，单条流最多缓冲 64 MiB（`ReplConfig::max_buffer_len`）。

## 入站

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` 接受 `disable`、`allow`、`prefer`、`require`、`verify-ca` 与 `verify-full`。

`PgReplSubscriber` 依次执行 `IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、初始 `COPY` 与 `START_REPLICATION ... (origin 'none', proto_version '4')`。`applied_lsn` 给出最后落盘的提交位点，调用方可持久化并在重连后传给 `resume_from`。

`PgReplSource` 实现 `ReplSourceSpi`，通过 `apply_batch` 应用每条解码后的上游记录。`InboundState` 把收到的消息转换为 `InboundSink` 写入。`Origin` 与逻辑 `Message` 记录被消费但不改变状态，`BeginPrepare` 开启两阶段事务，`Prepare` 再交给 `InboundSink::prepare`。遇到 `'u'` 列时先读取存储中的当前行并保留已存值；绝不写成 `NULL`。

写入端还会收到 `session_replication_role = replica`，源端给每笔事务打上 `CdcOrigin::Replica(REPL_SOURCE_TAG)`（线上为 `REPL_INBOUND_SOURCE = 1`）。配合出站 `filter_loop`，双向回环被封闭。

## 后端边界

`ReplBackend` 是唯一的存储契约。部署层用 keyspace 客户端、目录缓存与 GC 安全点客户端实现它；`db/pg/repl` 位于 `db/pg/server` 之下，且从不依赖它。

`PgReplService` 实现 `ReplHandlerSpi`，套接字仍由服务端持有，由它按 PostgreSQL 19 `tablesync` 的要求自行混合路由 SQL 与复制命令。

## 限制

- 拒绝物理复制命令（`BASE_BACKUP`、`UPLOAD_MANIFEST`）。
- `REPLICA IDENTITY NOTHING` 的表上的 `DELETE` 会被拒绝：`pgoutput` 无法给出键元组。
- `prefer` 先走 TLS，仅在服务端拒绝升级时回退明文；`allow` 先走明文，服务端拒绝明文时改用 TLS 重试。认证失败不会重试。
- 引擎与后端无关；存储适配器与 PostgreSQL 19 容器端到端测试属于部署与集成层。
