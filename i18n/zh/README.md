# AnyDB 文档仓库

AnyDB 多语言文档统一仓库，集中存放主引擎与周边仓库的 `i18n/` 文档源码及多语言译文，避免大量翻译文件膨胀代码仓库体积。

## 目录映射

各代码仓库根目录及子 crate 下的 `i18n` 目录均以相对软链接指向本仓库对应路径：

- [anydb](https://atomgit.com/anydb/anydb)：`anydb/i18n` 与 `anydb/<layer>/<crate>/i18n`
- [compat](https://atomgit.com/anydb/compat)：`compat/i18n`
- [bench](https://atomgit.com/anydb/bench)：`bench/i18n`
- [ref](https://atomgit.com/anydb/ref)：`ref/i18n`

## 翻译与生成

在仓库根目录执行 `i18n-site`（读取根目录 `i18n.nt`，以 `zh` 为源语言扫描 `./**/i18n`），再在各代码仓库执行 `bun x mdt .` 从 `README.mdt` 生成最新 `README.md`。
