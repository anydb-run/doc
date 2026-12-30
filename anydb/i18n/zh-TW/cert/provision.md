# 啟用與部署

AnyDB 的憑證自動化模組基於「資料庫狀態表 + SQL 觸發器 + 定時掃描 + 函式運行時」實現全流程自動簽發與續期，並把憑證寫入 `anydb.tls_cert_store` 供郵件服務與資料庫零重啟熱載入。

模組原始碼位於 `proto/cert/`，流程狀態全部持久化在資料庫表中，不依賴記憶體保存任務狀態，行程重啟後可自動恢復。

## 組成與依賴

- `pg_cron`：啟用 `cron.nt` 後，使用定時任務定期喚起全量掃描（`worker:///cert/scan`）。
- 函式運行時：啟用 `worker.nt`，部署憑證自動化函式並繫結資料庫。
- 網域名稱 DNS 介面：支援透過阿里雲、華為雲、騰訊雲的雲 DNS API 自動讀寫與清理 ACME `DNS-01` 驗證 `TXT` 記錄。

## 部署步驟

1. 在目標資料庫中匯入 `proto/cert/sql/` 下的初始化腳本（建表、狀態函式、觸發器與定時掃描任務）。
   - 觸發器透過 `anydb.invoke('/cert/scan')`、`anydb.invoke('/cert/push')`、`anydb.invoke('/cert/alert')` 喚起函式，詳見 [觸發器呼叫函式](../fn/trigger.md)。
   - 定時任務腳本 `50_cron.sql` 會註冊每分鐘掃描任務：

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. 部署憑證自動化函式（`proto/cert/package/worker/`），確保 `anydb.invoke` 使用的路徑映射至同一函式入口，並依 [啟用與部署](../fn/provision.md) 設定函式金鑰（雲 DNS 憑證與 ACME 帳號金鑰透過信封加密儲存，不寫入程式碼包）。
3. 在 `cert.*` 狀態表中登記需要自動管理憑證的網域名稱與對應 DNS 帳號。

`proto/cert/deploy.js` 已封裝上述 SQL 匯入與函式部署流程，可直接作為自動化部署入口參考。

## 簽發與清理狀態機

- 憑證簽發：依序經過新建訂單、等待 DNS 挑戰生效、輪詢 ACME 訂單、提交 CSR 並保存憑證；失敗時進入指數退避，重試耗盡後寫入 `ops.err_log` 並觸發告警函式。
- DNS 挑戰清理：驗證記錄到期後自動進入清理佇列；修改 DNS 前先核驗歸屬記錄，避免誤刪非本系統管理的 `TXT` 記錄。

## 下一步

- [熱載入與多端推送](./sync.md)：了解憑證如何熱載入到郵件服務、推送至雲 CDN 或 TCP 目標。
- [郵件啟用與網域名稱驗證](../mail/provision.md)：在郵件服務中重用已自動簽發的 TLS 憑證。
