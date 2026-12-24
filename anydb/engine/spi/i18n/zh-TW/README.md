# anydb_engine_spi

面向多协议引擎的静态分派 SPI 契约层（全程 `!Send` 与 RPITIT，零 `dyn` 虚表与跨线程锁）。

## 契约劃分

- 身份認證與連接准入 (`auth`)：`EngineLoginReq` 統一擷取 TLS SNI、`org` 啟動參數與 `user@org`；`EngineAuthSpi` 與線性 `ConnLease` 管控組織/庫/角色三層連接配額。
- 會話生命週期與連接脫水 (`session`)：`IdleSessionSpi` 與 `EngineSessionSpi` 規範連接脫水停放、恢復、四級超時中止與單核 `UsageSlice` 採樣。
- 共享變更流與防迴環 (`cdc`)：`CdcOrigin`、`LogicalMutation`、`LogicalBatch` 與 `ReplSourceSpi` / `ReplSinkSpi` 統一四引擎邏輯複製入站與出站邊界。
- SaaS 計量匯流 (`metering`)：`UsageSinkSpi` 承接各工作核發出的分引擎、分組織、分庫、分角色增量帳單切片。
- 引擎裝配 (`module`)：`EngineModuleSpi` 以編譯期關聯類型將不同協議埠頭與 Keyspace 視圖靜態裝配到運行拓撲。
