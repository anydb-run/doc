# 分片租约测试

用同一个 `MemLeaseAuthority` 创建多个客户端，可以模拟节点重启、交接和隔离。用 `advance_ms` 推进逻辑时钟，无需等待真实时间。

租约有效时，持有者用 `renew` 续期。同号客户端重新调用 `acquire` 会收到 `LeaseActive`，原租约仍然有效。其他节点会收到 `NotLeader` 和当前持有者编号。

到达权威截止时刻后，首个成功申请者取得更高纪元。需要模拟强制抢占时，显式调用 `preempt`。

从仓库根目录运行边界测试和真实见证对照测试。

```sh
./test.sh -p anydb_mock_cluster --test cluster_spi_test
./test.sh --module kv -p anydb_kv_shard --test spi_conformance
```
