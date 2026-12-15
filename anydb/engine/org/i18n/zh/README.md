# AnyDB 组织目录

本目录中的组织号是引擎侧的来源标识。下游站点要先根据可信开通回执解析本地组织和项目。

同一组织可在 PostgreSQL 和 Valkey 分别授权。每个登录保留自己的凭据和库权限，显式绑定到同一用户后，共用该用户的计算组。

## 给两个登录绑定同一用户

管理程序先鉴权，确认两个登录都属于当前组织。下例在开放连接前，将 Valkey 登录关联到已有的 PostgreSQL 登录。完整示例见 `examples/bind_user.rs`。

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- 传入 `None` 时，未绑定登录取得新用户号。传入来源登录时，来源必须已绑定。两个登录都必须允许登录。重复绑定返回原编号，改绑其他用户会失败。
- 给管理库传递组织号和 `owner.get()`。角色号只在引擎内有效，名称或编号相同不能证明属于同一用户。旧登录未绑定时只使用默认组。
- `TiKvOrgStore::bind_user` 返回用户号和可选提交时间戳。有写入时需使登录缓存失效。通过 PostgreSQL 宿主的 `EngineCtx::bind_user` 操作时会通知已注册的登录缓存。已登录会话需重新认证才能取得新身份。
- 用户号随登录记录保存在 TiKV。现阶段绑定需调用 Rust 接口，管理命令行只负责分组和查看已发布用量。
