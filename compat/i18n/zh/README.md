# AnyDB 兼容性测试套件

AnyDB 多协议（PostgreSQL 19 / MariaDB 11.8 / Oracle IvorySQL / Valkey 8.1+）兼容性评测、上游测试集语法转换脚本与主流开源应用/管理工具无头端到端验证仓库。

## 目录结构

- `pg/`：PostgreSQL 19 错误码同步、语法回归转换器、`pgadmin_e2e`、`pg/app/miniflux` 应用端到端验证与独立 `pg/regress` crate
- `mariadb/`：MariaDB 11.8 MTR 测试转换与 PHP/Node/Go/phpMyAdmin 兼容套件
- `oracle/`：IvorySQL 回归集、Oracle 数据字典与 JVM/Python/DBeaver 兼容套件
- `valkey/`：Valkey Tcl 测试转换与 BullMQ/asynq/Redisson/RedisInsight 套件
- 上游参考与竞品只读源码清单由同级 [ref](https://atomgit.com/anydb/ref) 仓库独立维护（如 `../ref/protocol/postgres`）
