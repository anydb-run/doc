# anydb_valkey_server

AnyDB Valkey(Redis) 無狀態多核伺服端，負責請求調度、分散式 `WATCH`/`MULTI`/`EXEC` 事務、稀疏無限邏輯庫（`u64`）、多租戶 ACL 與 Pub/Sub 叢集事件匯流排。

## 連線級與腳本級協定策略

- 預設情況下，客戶端埠以 RESP2 對外提供服務，支援 `HELLO 2` / `HELLO 3` 動態切換並同步適配訂閱模式命令白名單、阻塞回覆與推送封包格式。
- 伺服端 Lua 與 Function 調度路徑（`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`）預設每次以 RESP2 啟動主機橋，在腳本呼叫 `redis.setresp(3)` / `server.setresp(3)` 時切換主機協定版本，最終依照連線自身協商版本寫出線路協定回應，完整支援 RESP2 連線執行 RESP3 函數，以及 RESP3 連線執行 RESP2 函數。
