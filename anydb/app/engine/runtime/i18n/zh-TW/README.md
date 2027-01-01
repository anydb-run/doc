# anydb_runtime

每核共享的協定無關叢集執行時。各引擎前端都建構在它之上，因此任何前端都不依賴另一個協定套件。

- [它解決什麼問題](#它解決什麼問題)
- [使用方式](#使用方式)
- [介面](#介面)
- [特性](#特性)

## 它解決什麼問題

計算節點上的每個核心都要解析鍵空間、開啟目錄、讀取租戶與用量、跟進目錄變更、維護 GC 安全點。這些能力與傳輸協定無關，放進協定套件會迫使各引擎互相依賴，因此本 crate 只保留共性部分：

- 鍵空間集合：一個 `<prefix>_sys` 控制面，每個啟用的引擎一個 `<prefix>_<engine>` 資料面，每個檢視只綁定一個儲存後端
- 目錄、租戶平面，以及寫入全部啟用引擎平面的用量儲存
- 有序目錄變更流，以及投影為工作核失效通知的轉換
- 每鍵空間的 GC 安全點、屏障與目錄 GC 佇列推進
- 共享的配置、錯誤與每核指標型別

## 使用方式

儲存後端與變更流主體都是靜態泛型，所有呼叫單態化，執行期不選擇儲存變體。`slot_li` 列出控制面與各引擎平面。呼叫端為每個啟用的鍵空間檢視解析一個 `(槽位, 編解碼器, 後端)` 三元組，再裝配執行時：

```rust
use std::rc::Rc;

use anydb_ddl::SafePointSet;
use anydb_runtime::{CoreClusterRuntime, CoreKeyspaceSet, Result};
use anydb_spi_kv::KvStore;
use anydb_spi_type::{KeyspaceCodec, KeyspaceLayout, KeyspaceSlot};

// 每個檢視三元組由呼叫端的 KvStore 實作解析。
fn assemble<B: KvStore + Clone>(
  layout: KeyspaceLayout,
  view_li: impl IntoIterator<Item = (KeyspaceSlot, KeyspaceCodec, B)>,
  safe_point: Rc<SafePointSet>,
) -> Result<CoreClusterRuntime<B>> {
  let keyspace = CoreKeyspaceSet::from_view_li(layout, view_li)?;
  CoreClusterRuntime::from_part(7, keyspace, safe_point)
}
```

`CoreClusterRuntime<B>` 預設使用後台 CDC 變更流主體。需要其他變更流時顯式傳入 `S: CdcFeedSpi`。

## 介面

- `CoreKeyspaceSet<B>`：解析後的鍵空間檢視，由 `from_view_li` 從 `(槽位, 編解碼器, 後端)` 三元組建構
- `CoreClusterRuntime<B, S = BackgroundCdcFeed>`：單核的節點內執行時，提供 `node_id()`、`keyspace()`、`catalog()`、`safe_point()`、`tenant_plane()`、`usage_store()`、`open_usage_channel()`、`cancel_hub()`、`cancel_registry()` 與 `delete_keyspace_range()`
- `CoreClusterRuntime::register_kv_barrier`：為長任務固定一個鍵空間水位，傳回可續期的控制代碼
- `open_sys_meta_cdc` 與 `open_key_range_cdc`：基於靜態變更流主體 `S` 為每個鍵空間開啟一條有序變更流
- `runtime::advance_gc` 與 `runtime::advance_gc_routed`：按存活屏障推進鍵空間安全點，並清空可回收的 GC 任務
- `AnyDbConfig`：完整的引擎配置；`validate` 將其轉為 `ValidatedConfig`，其中帶有已校驗的 `TlsPolicy`
- `RuntimeMetric`：守護行程 `/metrics` 端點取樣的每核計數器

## 特性

`[features]` 只有 `default = []`，沒有可選特性。行為僅透過靜態泛型 `B: KvStore` 與 `S: CdcFeedSpi` 選擇。
