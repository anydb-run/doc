# anydb_runtime

每核共享的協定無關叢集執行時。PostgreSQL、MariaDB、Oracle 與 Valkey 前端共用這一層，避免任何一個前端反向依賴另一個協定包。

## 它解決什麼問題

一個計算節點每核都需要解析 Keyspace、開啟目錄、讀取組織與用量、訂閱目錄變更、推進 GC 安全點。這些能力與傳輸協定無關，放在協定包內部會迫使引擎之間互相依賴。

本 crate 只保留協定無關部分：

- 五視圖 Keyspace 解析（`<prefix>_sys` 與四枚 `<prefix>_<engine>`）
- 目錄、組織平面與跨引擎用量彙總
- 有序目錄變更訂閱與跨核失效投影
- PD 安全點註冊與目錄 GC 佇列推進

## 使用方式

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

真實叢集改用 `CoreClusterRuntime::connect_real`，其餘介面一致。

## 特性

- 空特性：僅真實 TiKV/PD 路徑
- `mock`：啟用進程內 TiKV/PD 模擬器，供測試與單機除錯
- `sql`：附帶協定無關的 SQL 執行環境 `SqlRuntimeEnv`，供 SQL 方言前端重用

`mock` 不會進入發布構建；`sql` 只引入執行上下文、方言、分詞、分區與元組鍵，不引入任何協定解析器。
