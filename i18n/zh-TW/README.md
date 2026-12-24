# AnyDB 文件倉庫

AnyDB 多語言文件統一倉庫，集中存放主引擎與周邊倉庫的 `i18n/` 文件源碼及多語言譯文，避免大量翻譯文件膨脹代碼倉庫體積。

## 目錄映射

各代碼倉庫根目錄及子 crate 下的 `i18n` 目錄均以相對符號連結指向本倉庫對應路徑：

- [anydb](https://atomgit.com/anydb/anydb)：`anydb/i18n` 與 `anydb/<layer>/<crate>/i18n`
- [compat](https://atomgit.com/anydb/compat)：`compat/i18n`
- [bench](https://atomgit.com/anydb/bench)：`bench/i18n`
- [ref](https://atomgit.com/anydb/ref)：`ref/i18n`

## 翻譯與生成

在倉庫根目錄執行 `i18n-site`（讀取根目錄 `i18n.nt`，以 `zh` 為源語言掃描 `./**/i18n`），再在各代碼倉庫執行 `bun x mdt .` 從 `README.mdt` 生成最新 `README.md`。
