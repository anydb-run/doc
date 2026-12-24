# AnyDB 組織管理介面

透過 [hivk](https://docs.rs/hivk/) 連線至管理與計費資料庫。平台設定運算群組；組織管理員將資料庫使用者指派至群組，財務程式僅讀取自身組織的使用量。

連線設定請直接使用 `hivk::Conf`。`io_uring` 在 Linux 上預設啟用。若需讓應用程式自行選擇後端，請停用本函式庫的預設功能，並在應用程式中啟用所需的 [hio](https://docs.rs/hio/) 後端。

此處的組織編號來自目前的 AnyDB 來源。軟體廠商的下游站點可獨立指派本地方組織編號；後端必須將兩者與啟用收據交叉比對。站點使用者可加入多個組織；專案屬於組織，資料庫屬於專案。專案成員透過 base0 查詢已授權的專案，且不持有組織層級的憑證。

## 檢視本組織中各資料庫的使用量

以 UTC 曆月讀取。以下範例透過環境變數提供唯讀密碼，並列出 2026 年 12 月組織 42 的已註冊資料庫。

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `usage_page` 從游標 0 開始，並回傳下一游標及目前頁的資料。欄位為引擎與資料庫 ID，例如 `pg:1` 與 `valkey:1`。迭代期間欄位可能重複；請依欄位去重，切勿直接對分頁結果求和作為計費依據。
- 使用 `let query = scope.query("pg", 1);` 指定引擎與資料庫編號。呼叫 `org.usage(query).await?` 可查詢單一資料庫。將 `Scope.user` 設為 `Some(7)` 可檢視使用者 7 的已發布詳細資訊。若資料庫未註冊，回傳 `None`；若已註冊但尚未完成同步，回傳的 `Database.usage` 為 `None`。
- `org.usage_li([query, scope.query("valkey", 1)]).await?` 執行批次點查詢；也可傳入會產出查詢的迭代器。讀取器以 `BATCH` 為單位分批發送請求。結果依輸入順序傳回，並保留重複項目及未註冊資料庫的空位。
- `as_of_ms` 為資料截止時間，`cpu_ns` 為當月累計運算納秒數，`storage_byte` 為目前邏輯位元組數，`storage_byte_sec` 為當月累計位元組秒數。儲存空間依實際使用量隨時間累加；目前容量僅供顯示。CPU 僅接受執行時間；請勿將包含網路等待的端到端延遲視為 CPU。

## 平台發布快照

後端使用專用帳號連接到 `usage::Publisher`，該帳號僅限存取計費資料庫中的 `usage:*` 鍵。所需指令為 `HGET`、`HSET`、`HSETNX`、`EVAL` 及 `EVALSHA`。帳號設定權限另由運維程式授予。

`publisher.publish(42, scope.query("pg", 1), &row).await?` 接受單一資料庫的累計值。`Database { name, usage: None }` 僅註冊缺少的資料庫，不會覆寫現有使用量。之後傳入 `Some(Usage { ... })` 以發布量測值。

對同一欄位，僅接受較新的 as-of 時間戳；過期快照及內容相同的重試會傳回 `false`，相同時間戳的內容衝突則拋出錯誤。當累計 CPU 或位元組秒數減少，或現有快照無法解碼時，發布將被拒絕。目前容量可能隨刪除而減少。總覽與使用者明細為兩種查詢視角，不會重複計費。

後端在 Rust 中驗證整數，並使用 Lua 以原子方式比較及替換原始內容，防止大整數精度損失。此程序僅在後端執行。客戶關係與計價由 [base0](https://atomgit.com/net3/base0) 中的網站服務處理；業務查詢不存取計費資料庫。

## 服務讀取群組時間上限

平台透過 `Admin::set_policy_password` 設定專用唯讀帳號。服務使用 `PolicyReader::local` 透過本地端 socket 連線；其他程式可將連線設定傳入 `PolicyReader::connect`。

`cpu_ms(Some((42, 7)))` 使用單一唯讀腳本計算組織 42 的授權與使用者 7 的選取項目之交集，並回傳其中最大的單次 CPU 毫秒值。當交集為空或呼叫 `cpu_ms(None)` 時，則會使用免費層級。缺少設定、無效的時間限制以及連線失敗都會引發錯誤。此帳號無法修改群組或讀取使用量。

## 管理員群組

- 使用 `Admin::connect` 連線至管理員資料庫。`init` 會填入初始群組；`set_group` 會調整每個請求的毫秒預算。`grant_group` 和 `revoke_group` 則用於啟用或停用可指派給組織的群組。
- `set_org_password` 用於設定管理員資料庫中的群組帳號；`set_reader_password` 則用於設定計費資料庫中的唯讀帳號。請分別將 `hivk::Conf` 和非空密碼傳遞給每個連線。遠端連線應設定 `Conf::tls`。使用存取控制檔案的部署，必須在帳號變更後仍維持權限。
- `Org::connect` 用於連線至管理員資料庫。`group_li` 會列出可指派的群組；`add_user_group` 和 `remove_user_group` 可用來修改選取項目。`user_group_li` 會回傳選取項目與授權項目之交集。`user_cpu_ms` 會取得所有活動群組中的最大值，若無活動群組則會回退至免費群組。請僅在登入或政策重新載入時進行查詢。
- 呼叫方必須先驗證組織、使用者和資料庫識別碼。管理員帳號絕對不得一般登入使用者接觸，而下遊客戶也不得持有廠商的組織級唯讀密碼。
