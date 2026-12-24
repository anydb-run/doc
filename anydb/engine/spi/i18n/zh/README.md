# anydb_engine_spi

面向多协议引擎的静态分派 SPI 契约层（全程 `!Send` 与 RPITIT，零 `dyn` 虚表与跨线程锁）。

## 契约划分

- 身份认证与连接准入 (`auth`)：`EngineLoginReq` 统一提取 TLS SNI、`org` 启动参数与 `user@org`；`EngineAuthSpi` 与线性 `ConnLease` 管控组织/库/角色三层连接配额。
- 会话生命周期与连接脱水 (`session`)：`IdleSessionSpi` 与 `EngineSessionSpi` 规范连接脱水停放、恢复、四级超时中止与单核 `UsageSlice` 采样。
- 共享变更流与防回环 (`cdc`)：`CdcOrigin`、`LogicalMutation`、`LogicalBatch` 与 `ReplSourceSpi` / `ReplSinkSpi` 统一四引擎逻辑复制入站与出站边界。
- SaaS 计量汇流 (`metering`)：`UsageSinkSpi` 承接各工作核发出的分引擎、分组织、分库、分角色增量账单切片。
- 引擎装配 (`module`)：`EngineModuleSpi` 以编译期关联类型将不同协议端口与 Keyspace 视图静态装配到运行拓扑。
- 插件调用接口（`plugin`）提供 `PluginFuncDef`、`PluginOpDef`、`PluginTypeDef`、`PluginHost` 和 `PluginScope`。规划与执行层从这里查询和调用插件，安装与撤销由 `anydb_plugin_spi` 管理。
