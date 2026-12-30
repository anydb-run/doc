# 压缩作业调度测试

`MockCompactScheduler` 按首次提交顺序分配作业。即使多次调用 `plan_jobs` 使用同一时间戳，先提交的作业仍先被领取。

例如，依次提交 A、B、C 并领取 A 和 B。若 A、B 先后超时，分别调用 `reclaim_stale_jobs` 回收，下一轮 `claim_job` 仍依次返回 A、B、C。旧工作进程用原纪元发送心跳或提交结果会收到 `StaleEpoch`。

在空调度器上调用 `conformance::verify_reclaim_order` 可核对上述行为。替身和真实调度器共用此用例。

```sh
./test.sh -p anydb_mock_compact --test compact_mock_test -- if241
./test.sh --module compact -p anydb_kv_compact_spi --test compact_spi_test -- if241
```
