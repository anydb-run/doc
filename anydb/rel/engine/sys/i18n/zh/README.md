[![license](https://img.shields.io/badge/license-MulanPSL--2.0-blue.svg)](https://license.coscl.org.cn/MulanPSL2)

# 租户管理系统表

`anydb_rel_sys` 定义 AnyDB 管理租户、账号、资源和授权所需的系统表。这些表由原生引擎管理。普通 PostgreSQL 应用通过模式、角色及对象授权管理自己的数据。

## 租户

`tenant` 用 `tenant_id` 标识租户。根租户编号为 1，父编号指向自己，深度为 0。每个子租户将自己的编号追加到父级的 `ancestor_path`，整条路径最多 16 层。

`tenant_child` 用父编号和名称查找子租户。名称限 255 个字符，同级唯一。改名时先核对旧记录指向该租户，再在同一事务中更新索引。根租户没有对应的子节点记录。

原生写入由 `TenantPlane` 在事务中执行。新租户继承父级的加密连接要求、可用引擎、超时上限、子租户配额、资源配额和子树规则标记。暂停状态、配额耗尽标记和本地规则掩码留在各自租户。

原生接口允许创建时指定超时，也允许重建路由索引，路由名最多 63 字节。

## 账号与凭据

`db_user` 存放租户内的数据库账号。同一租户内账号名唯一。Rust 接口用 `PrincipalId` 表示账号编号，行结构的 `principal_id` 字段通过 `#[rel_col(name = "db_user_id")]` 映射到 SQL 列 `db_user_id`。应用自行维护网站身份。

`db_user_pg` 存放 PostgreSQL 角色属性，`db_user_member` 记录角色成员关系，`credential` 存放凭据。原生 SQL 查询隐藏 `verifier`。

## 资源与授权

`resource` 记录资源归属和开通状态。新资源默认处于开通中，完成安装后再发布。

`"grant"` 以自增的 `grant_id` 为主键。`resource_id` 为空表示全租户授权，指定资源时必须填写本租户的有效资源编号。`grantor_id` 允许为空，表示未记录授权人，例如由服务执行的授权。资源编号和授权人编号均不能使用 0。

授权按租户、资源和账号唯一。按库查账号、按账号查库分别使用两个覆盖索引。
