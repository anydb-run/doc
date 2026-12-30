# anydb_fts

anydb 的三項二級能力：全文檢索、行級安全與叢集事件通知。

三個子系統彼此獨立，均依單核所有權設計：會話、計劃快取與儲存句柄不跨執行緒共享，跨核僅透過 `hio_mesh` 傳遞訊息。

## 全文檢索

`TsVector` 儲存依詞典序排列的詞元、位置與權重；`TsQuery` 支援 `&`、`|`、`!` 與 `<->` 位置短語。

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

英語設定會捨棄停用詞，但位置計數仍照常遞增，因此跨停用詞的短語間距與 PostgreSQL 一致。分詞僅做 ASCII 小寫折疊；多位元組字元依原位元組保留。

倒排索引不會將一整條 posting list 放入單一鍵。所有列共用 `t{phys}_i{idx}{scope}` 前綴，`ShardedGin::with_prefix` 允許非 SQL 引擎改用 `v{org}{db}V{ver}` 邏輯前綴：

- `\x00 || 詞元 || \x01 || u48 分片`：壓縮分片，值為 `roaring::RoaringBitmap`，每片最多 `2^16` 個文件偏移。
- `\x02 || doc_id`：文件至句柄的精簡列；`\x03 || 類型 || 句柄`：句柄至文件編號。
- `\x04 || 詞元 || \x01 || doc_id`：線上寫入的 `+1` / `-1` 增量。
- `\x06 || doc_id`：完整 `tsvector`，僅在短語或排序需精確校驗時讀取。
- `\x07 || doc_id`：BM25 統計列，編碼文件長度與每個詞元的詞頻，排序時無須重讀完整向量。

文件編號由 `anydb_autoid` 的 `GinDoc` 序列分配，重啟、刪除與壓縮皆不會使其回退。

布林求值會先將查詢編譯成後綴程式，再迭代執行，不會為每個節點建立裝箱 future。`Not` 以串流補集掃描文件列，不再先將全部文件實體化；`And` 的負項直接從前項結果中扣除。短語取反與加權取反仍需依位置或權重精確校驗，因此保留全集合候選，由回表校驗收窄。回表校驗依 `SCAN_PAGE` 分頁讀取向量與句柄，寬查詢不會同時駐留全部向量。

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

生產環境以 `TiKvGinStore` 將 `GinStore` 綁定至目前的 `SqlTxn`；每個讀寫方法都會先檢查並套用呼叫方的 `TimeoutBudget`，過期預算在發出批次請求前傳回 `Error::Timeout`。`GinStore` 的其餘實作可用於嵌入與測試。

## 行級安全

`RlsPolicy` 對應一行 `pg_policy`。`RlsPlanner::compile` 將一個 `RlsRequest` 編譯成 `using`、`check`、安全屏障與計劃快取鍵。

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

組合規則與 PostgreSQL 一致：`PERMISSIVE` 策略先做 `OR`，`RESTRICTIVE` 策略再做 `AND`，兩組之間以 `AND` 連接。沒有任何 applicable 的寬鬆策略時預設拒絕。策略的 `role_li` 為空即代表 `PUBLIC`。

`WITH CHECK` 涵蓋 `INSERT`、`UPDATE`、`INSERT ... ON CONFLICT DO UPDATE`、`MERGE` 與 `COPY FROM`。更新語句未指定 `WITH CHECK` 時會回退至 `USING`。校驗失敗時傳回 `Error::RlsViolation`，SQLSTATE 為 `42501`；錯誤會報告第一個真正貢獻了 `WITH CHECK` 表達式的策略，而非僅參與 `USING` 或僅用於 `SELECT` 的策略。

`LEAKPROOF` 屏障將策略條件拆成兩部分：

- `barrier.pushdown` 僅包含 leakproof 表達式，可安全下推至儲存層或索引；
- `barrier.local` 包含其餘表達式，必須在屏障之上求值。

使用者提供的非 leakproof 條件永遠不會先於策略條件執行，`1 / (secret - 10)` 看不到被策略隱藏的行。`AND` 逐項拆分，只要 `OR` 中有一個非 leakproof 分支，整個 `OR` 便留在本地。


計劃快取鍵 `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` 包含檢視安全上下文解析後的實際角色，以及固化在條件中的模式 A 作用域。`SECURITY DEFINER` 檢視依擁有者角色匹配策略，並透過 `SecurityMode::definer` 明確攜帶擁有者的 `bypass_rls`/`is_owner` 旗標，因此具備 `BYPASSRLS` 或表擁有者身分的呼叫者也无法提升該函式權限；`SECURITY INVOKER` 使用呼叫者自身的旗標。

`INSERT ... ON CONFLICT DO UPDATE` 與 `MERGE` 單一語句可能走多個分支。`RlsPlan::branch_check_li` 與 `branch_using_li` 為每個動作保留獨立條件；`enforce_branch` 與 `visible_branch` 只校驗實際執行的分支，`enforce` 則保留所有分支的保守 `AND`。

`FilterPlan::barrier` 表示策略條件與使用者條件合併後是否仍需要屏障；即使策略全部為 leakproof，只要使用者條件不為 leakproof，該旗標仍為真。

## 叢集通知

`NotifyBuffer` 在交易內暫存 `NOTIFY`：

- 負載上限 8000 位元組，頻道名稱上限 63 位元組；
- 同一交易內依 `(頻道, 負載)` 去重；
- `SAVEPOINT` 記錄深度，`RELEASE` 將內層通知併入上層，`ROLLBACK TO` 僅捨棄內層；
- 只有呼叫方 `COMMIT` 時，`commit_buffer` 才會把存活通知寫入同一事務的 `MutationOverlay`。

`SYS_NOTIFY_LOG` 的鍵為：

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

所有掃描與 GC 都從 `(org_id, database_id)` 字首開始，跨組織不可見。時間桶按 TSO 物理毫秒每 60 秒切分，GC 只刪除整桶，不觸碰目前桶。

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` 在構造時接收啟動 `now_tso`，從該時間戳開始訂閱，不回放更早歷史。`poll` 每次都從該水位重掃，並按持久化鍵去重：鍵按 `start_ts` 排序，但事務按提交順序可見，若用鍵序做水位，晚提交的長事務會被永久跳過。去重集合就是這個正確性的代價；`advance_since_ts` 把水位推進到 GC 安全提交界，並清理界下所有鍵，使長期訂閱下集合大小保持有界。

`poll` 把 `'A'` 幀放入目標會話佇列，再透過 `WakeMatrix` 的 `CoreWakeGate` 喚醒對應 Worker Core；運行中的核不會產生系統呼叫，只有睡眠邊沿才真正喚醒。`drain_core_frame_li` 把一個核的全部待發幀交給 Infra Core，由它經 mesh 發送；最終 `SessionNotifyQueue` 由 Worker Core 自己持有，並呼叫 `ready_for_query` 釋放。

每個會話的幀只在 `ReadyForQuery('I')` 邊界發出。`T` 或 `E` 邊界繼續快取，因此通知不會插進多行 `DataRow` 中間。

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## 使用約束

- 一個索引、一個頻道訂閱集合由一個核擁有；寫者不共享記憶體，跨核透過 `hio_mesh` 交付。
- 文件位置使用 `u16`，單文件可表示 16383 個詞元位置。
- 分詞只摺疊 ASCII 大小寫；分詞器不做詞幹化，`english` 配置只過濾停用詞。
- 位置片語的運算數必須是詞元或片語鏈；布林子表達式參與 `<->` 時無法給出位置區間。
- `NotifyHub` 按 Hub 級水位訂閱，靠鍵去重保證晚提交事務不丟；持久化日誌本身不是提交序佇列。
- `drain_core_frame_li` 是跨核交接點：幀離開 Hub 映射，經 mesh 到達擁有該會話的 Worker。
- GC 以整時間桶為單位，目前桶不會提前清理。

## 測試

`engine/fts/tests/` 涵蓋：

- 跨分片高頻詞交集與壓縮歸併。測試從分片邊界前開始分配文件編號，驗證自動歸併、手動清空增量以及歸併前後的命中集合一致；
- 片語 `<->` 與距離 `<N>`、墓碑與重建；
- RLS 寬鬆/嚴格組合、預設拒絕、`WITH CHECK` 的 `42501`、ON CONFLICT/`MERGE` 分支校驗、`LEAKPROOF` 屏障、模式 A 作用域與計畫快取鍵；
- 通知去重、`SAVEPOINT` 回滾、提交/回滾寫日誌、組織與庫隔離、啟動歷史不回放、晚提交事務、跨核幀交接、睡眠核喚醒、`ReadyForQuery('I')` 幀邊界。
