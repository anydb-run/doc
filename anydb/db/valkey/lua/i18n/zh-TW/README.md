# anydb_valkey_lua

AnyDB Valkey(Redis) 相容 Lua 5.1 腳本與 Valkey 9 Function 執行時，基於協作式無堆疊/暫存器非同步虛擬機驅動儲存命令，零執行緒池與零跨核心阻塞。

## 預設 RESP2 與 `setresp(3)` 啟用 RESP3

- 對標上游 Valkey 規範，每一次 `EVAL`、`EVALSHA`、`EVAL_RO`、`EVALSHA_RO`、`FCALL`、`FCALL_RO` 呼叫均獨立以 RESP2 初始化腳本執行環境，不繼承或汙染用戶端連線層級協定版本。
- 腳本與 Function 內部同時掛載 `redis` 與 `server` 全域介面表，可透過 `redis.setresp(3)` 或 `server.setresp(3)` 顯式啟用 RESP3（也可隨時呼叫 `setresp(2)` 切回），後續 `call` / `pcall` 及傳回值即依最新協定版本執行雙向類型轉換。
- 在 RESP3 模式下支援 `{ ok = ... }`、`{ err = ... }`、`{ double = ... }`、`{ big_number = ... }`、`{ verbatim_string = { format = ..., string = ... } }`、`{ map = ... }` 與 `{ set = ... }` 全量特殊類型映射；傳回給用戶端時再依連線會話協商版本自動編碼或降級輸出。
