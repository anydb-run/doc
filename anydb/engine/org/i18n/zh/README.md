# AnyDB 组织目录与控制面

组织跨引擎共享。系统目录把可信来源和来源内的绑定号映射到组织号。不同来源可以使用相同绑定号。业务系统保留自己的成员、项目和支付关系。

## 组织状态

`OrgAdminSpi::org_set_suspended`（由 `KvAdminPlane` 实现）与 `TenantPlane::set_suspended` 更新组织主记录的停用标记与纪元。登录、连接准入与授权复用 `TenantPlane` 与 `TenantGate` 门禁链，先检查组织是否停用，再校验对应 `EngineMask` 引擎权限。恢复组织时保留单独禁用的引擎与登录。重试创建组织不会重置状态。

停用一个组织只写一条记录，重复设置不写入。工作核收到变更订阅事件后，按组织号和连接租约状态断开旧连接。停用和恢复即便在同一批通知中也分别处理，迟到的停用通知不应断开恢复后重新认证的连接。普通查询无需为此回查组织目录。

管理命令返回时，组织状态已提交。跨节点断连仍依赖通知送达。独立部署的策略和用量读账号需单独撤销。

## 创建数据库

`OrgAdminSpi::db_create` 按来源、组织、命名空间与请求号去重。展示名按组织、空间、引擎唯一。引擎通过 `DbEngine` 幂等安装资源，系统目录最后发布专属属主角色和登录凭据。断线后复用相同参数和 `DbRequest` 请求号即可幂等返回同一 `DbReceipt`，重放不重置密码或恢复已撤销的权限。完整建库示例见 `tenant/engine/admin/examples/provision.rs`：

```sh
cargo run --manifest-path tenant/Cargo.toml -p anydb_admin_core --example provision
```

物理库名和默认登录名采用 `db_<库号>`。普通业务查询不按展示名解析资源。

## 给登录绑定同一用户

管理程序先鉴权，确认两个登录都属于当前组织，再通过 `UserAdminSpi::user_bind`（传入 `UserBindReq`）将登录角色绑定到同一用户号：

```rust
admin
  .user_bind(UserBindReq {
    identity: &identity,
    org_id: Some(org_id),
    user_id,
    engine: EngineId::PG,
    role_id,
    budget,
  })
  .await?;
```

- 相同绑定幂等返回原提交记录；跨用户改绑会被拒绝。
- 角色号只在引擎内有效，名称或编号相同不能证明属于同一用户。
- `UserAdminSpi::user_bind` 返回 `MutationCommit`（包含提交时间戳与变化标记）。有写入时通过 `KvAdminPlane::with_auth_change` 通知宿主刷新或失效本地认证缓存。已登录会话需重新认证才能取得新身份。
- 用户号随登录记录保存在分布式 KV 存储，可通过 `UserAdminSpi::user_view` 与 `OrgAdminSpi::db_user_page` 查询。
