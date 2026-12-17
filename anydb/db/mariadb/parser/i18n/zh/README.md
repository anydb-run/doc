# anydb_mariadb_parser

将 MariaDB 语句解析为 AnyDB 共用的 SQL 中间表示。测试覆盖词法、查询、数据写入、表定义和存储过程等语法。

## 测试

在 AnyDB 仓库根目录运行 `./test.sh -p anydb_mariadb_parser --test parser`。只检查全文检索语法时，在命令末尾加 `match_against::`。

用例按语法分类，入口在 `tests/parser/main.rs`。检查单条查询时用 `select` 解析，用 `core` 借用查询主体。多语句脚本直接用 `parse`。
