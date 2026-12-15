# AnyDB 性能评测套件

AnyDB 独立性能评测工作区，覆盖 OLTP、HTAP、Vector、亿级 Valkey 容器、多组织隔离、百万空闲连接、CDC 与账单计量微基准。

## 运行冒烟测试

```bash
cargo bench -p anydb_bench -- --smoke
```

评测环境、复现步骤与镜像核验见[基线说明](baseline.md)。
