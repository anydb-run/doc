# anydb_valkey_store

存储测试同时检查命令结果和底层记录。例如，分片计数器测试会读取各分片的增量，核对它们的总和。并发测试在事务预写时暂停写入，控制两个操作的先后顺序。

## 运行测试

在工作区根目录执行以下命令。第一条运行整个存储库的测试，第二条只运行计数器并发冲突和旧版本回收场景。

```sh
cargo nextest run -p anydb_valkey_store
cargo nextest run -p anydb_valkey_store --test store fence::
```

地理检索的内存峰值测试使用独立的全局分配器，单独编译为 `geo_limit_test`。只运行 `--test store` 时不会包含这组测试。

```sh
cargo nextest run -p anydb_valkey_store --test geo_limit_test
```
