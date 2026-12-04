# anydb_pg_abi

PostgreSQL 19 原生 C-ABI 动态扩展加载宿主。

提供 `dlopen`/`dlsym` 加载、V1 `fmgr` 调用、`palloc`/`MemoryContext`、`ereport` `sigsetjmp` 跳转、`varlena`/数组封装、GUC、SRF 与 SPI 垫片，使标准 PostgreSQL C 扩展无需重编即可运行在 AnyDB 中。
