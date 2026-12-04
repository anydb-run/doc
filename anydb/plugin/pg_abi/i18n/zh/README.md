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

构建脚本在发现 PostgreSQL 19 服务端头文件时，会编译镜像于 `ref/protocol/postgres/contrib` 的上游源码。头文件目录可用 `PG_ABI_PG19_INCLUDE` 指定，源码目录可用 `PG_ABI_PG19_CONTRIB` 指定；未找到头文件时测试自动跳过，不影响普通构建。

为覆盖上述扩展，宿主补齐了 `hash_bytes`、`pg_strfold`/`str_tolower`/`varstr_cmp`、`pg_mblen_*`、`pg_crc32_table`、`pg_number_of_ones`、`pg_popcount_optimized`、`pq_*` 二进制收发、`pg_cryptohash_*`、`uuid_in`/`uuid_out`、`reloptions` 与溢出安全分配等 ABI 符号。Linux 使用 `--export-dynamic` 导出宿主符号，macOS 使用 `-Wl,-undefined,dynamic_lookup`。
