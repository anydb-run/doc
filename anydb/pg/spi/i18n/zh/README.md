# anydb_pg_spi

PostgreSQL 协议前端与底层存储/SQL 引擎之间的静态分派接口层。

通过 `!Send` `impl Future` Trait（`AuthLookupSpi`、`SqlSessionSpi`、`ReplHandlerSpi`）消除 `dyn` 虚表与跨核锁，让 PostgreSQL 网络、协议与复制模块能够独立编译与测试。

多引擎共享的静态分派契约由 `anydb_engine_spi` 承载，本 crate 只保留 PostgreSQL 专属边界。
