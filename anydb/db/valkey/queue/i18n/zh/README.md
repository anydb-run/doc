# anydb_valkey_queue

列表、流和有序集合的阻塞操作都需要验证唤醒顺序。测试用两个队列实例共享同一个模拟存储，分别接收唤醒通知，检查写入端能否唤醒另一端的等待者。

## 运行测试

在工作区根目录执行以下命令。第一条运行整个队列库的测试，第二条只运行流的阻塞读取场景。

```sh
cargo nextest run -p anydb_valkey_queue
cargo nextest run -p anydb_valkey_queue --test queue stream_blocking::
```

列表和有序集合的阻塞场景分别使用 `list_blocking::` 和 `zset_blocking::` 筛选。流的消费组删除、覆盖及过期回收集中在 `stream_reclaim::`。
