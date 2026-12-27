# anydb_pg_abi

PostgreSQL 19 原生 C-ABI 动态扩展加载宿主。

提供 `dlopen`/`dlsym` 加载、V1 `fmgr` 调用、`palloc`/`MemoryContext`、`ereport` `sigsetjmp` 跳转、`varlena`/数组封装、GUC、SRF 与 SPI 垫片，使标准 PostgreSQL C 扩展无需重编即可运行在 AnyDB 中。

## 上游扩展实测

集成测试直接从上游 `contrib` 源码编译并动态加载以下真实扩展，不做任何 C 行为桩替换：

- `ltree`：`ltree`/`lquery`/`ltxtquery` 类型注册、V1 调用、`varlena` 编解码、`pg_strfold` 折叠、传统 CRC32 表、`pq_sendtext`/`pq_endtypsend` 二进制发送与 `ereport` 错误路径。
- `citext`：大小写不敏感比较、`str_tolower`/`varstr_cmp`、`hash_bytes`/`hash_bytes_extended`。
- `isn`：`int8` 存储类型、`DefineCustomBoolVariable` 注册的 `isn.weak` GUC、`errsave` 错误码与 `set_config_option`。
- `uuid-ossp`：`uuid_in`/`uuid_out`、MD5/SHA-1 增量摘要，校验 v3/v5 结果与上游回归值一致。
- `earthdistance`：`point` 参数编解码与浮点距离计算。
- `btree_gin`：真实的 GIN 操作符类安装脚本、`gin_btree_consistent` 调用，以及宿主补齐的整数、浮点、文本、日期时间、`numeric`、`varbit`、`inet` 等核心比较函数。
- `pg_stat_statements`：完整升级脚本链、GUC 定义路径、`pg_stat_statements_reset` 与集合返回入口在缺少 `shared_preload_libraries` 时的上游错误路径。

集成测试用小型 SQL 宿主真实执行扩展安装脚本，覆盖 `CREATE TYPE`/`CREATE FUNCTION`/`CREATE OPERATOR`/`CREATE CAST`/`CREATE AGGREGATE` 等语句，并通过本地 C 夹具验证 `FuncCallContext` 集合返回、SPI 子查询、GUC 状态与 `palloc`/`MemoryContext` 分配、重置、删除生命周期。

扩展库与数据库引擎的集成测试共用 `plugin/pg_abi/tests/fixture_path` 查找动态库。调试构建生成本地 C 夹具。扩展库测试按构建脚本给出的目录查找，引擎测试只接受当前构建配置下唯一的夹具。缺失或有多个候选时，加载测试失败。生产代码通过扩展搜索目录加载用户指定的库。

设置 `PG_ABI_PG19_CONTRIB` 指向上游源码目录，可用 `PG_ABI_PG19_INCLUDE` 指定 PostgreSQL 19 服务端头文件目录。缺少源码目录或头文件时跳过上游扩展测试。启用上游构建后，任一预期模块缺失或加载失败都会报错。

为覆盖上述扩展，宿主补齐了 `hash_bytes`、`pg_strfold`/`str_tolower`/`varstr_cmp`、`pg_mblen_*`、`pg_crc32_table`、`pg_number_of_ones`、`pg_popcount_optimized`、`pq_*` 二进制收发、`pg_cryptohash_*`、`uuid_in`/`uuid_out`、`reloptions` 与溢出安全分配等 ABI 符号。Linux 使用 `--export-dynamic` 导出宿主符号，macOS 使用 `-Wl,-undefined,dynamic_lookup`。
