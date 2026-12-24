# anydb_pg_err

为 PostgreSQL 提供标准错误消息、SQLSTATE 查询和内置函数名查找。

## 用法

- `PgErr` 按错误类别构造诊断信息，返回 `anydb_base::PgDiag`。
- `lookup_sqlstate` 根据条件名查找 SQLSTATE，忽略英文字母大小写。反向查询直接调用 `anydb_base::lookup_condition`。
- `builtin_func_name` 返回内置函数的标准名称，供绑定器和反解析器使用。
- 测试和工具可启用 `errmsg-lookup`，用 `lookup_errmsg_sqlstate` 从英文错误消息反查 SQLSTATE。默认构建不包含消息模板。

## 共享类型

直接从 `anydb_base` 引入诊断类型、`PG_ERR_TABLE` 和 `PgErrorDef`。类型编号与元数据也由该库的 `OidMap` 和 `PgTypeMeta` 提供。扩展类型及数组元素分别由 `OidMap::extension_type` 和 `OidMap::extension_array_element` 解析。
