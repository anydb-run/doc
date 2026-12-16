# AnyDB 组织管理命令行

平台维护计算组，组织管理员给数据库用户分组，财务只读本组织按库和用户发布的月用量。程序使用 [clap_args](https://docs.rs/clap_args/) 解析参数，复用 [管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)。

这里的组织号来自当前 AnyDB 来源。软件厂商的下游站点可独立分配本地组织号，后台须根据开通回执核对两者。站内用户可加入多个组织，项目属于组织，数据库属于项目。项目成员通过 base0 查询获授权的项目，不持有组织级密码。

## 安装

在 AnyDB 主仓根目录执行。

```sh
cargo install --path app/admin/cli --locked
anydb-admin --help
```

## 查看每个数据库的用量

由凭据管理工具向进程注入 `ANYDB_READER_PASSWORD`。示例中计费库在本机 6380 端口。首行查看整月全部库，第二行点查 PostgreSQL 库，第三行查看用户明细。

```sh
anydb-admin --port 6380 usage 42 202612
anydb-admin --port 6380 usage 42 202612 --engine pg --db 1
anydb-admin --port 6380 usage 42 202612 --user 7
```

列表按行输出库标识、名称及用量。当前需要平台发布快照。未登记时列表为空，点查返回 `null`。已登记的库若 `usage` 为 `null` 表示待同步，不能算作零消耗。

## 后台发布

后台进程单独注入 `ANYDB_PUBLISHER_PASSWORD`。示例将账本提供的累计值发布到本月 PostgreSQL 库 1。发布用户明细可追加 `--user 7`。只读账号无发布权限。

```sh
anydb-admin --port 6380 publish 42 202612 pg 1 orders.json
```

`orders.json` 中的 `as_of_ms` 是截至时间，按 Unix 毫秒记录。下例当月累计 CPU 时间为 1,500 毫秒，发布时填 1,500,000 微秒。1 GB 数据保留 12 小时后已删除，当前容量为零，累计存储用量仍为 500,000,000 字节·天。

```json
{"name":"orders","usage":{"as_of_ms":1797000000000,"cpu_us":1500000,"storage_byte":0,"storage_byte_day":500000000}}
```

## 开通和调整计算组

配置库默认连接本机 6379 端口。平台账号默认为 `platform`，可用 `--admin` 指定。分别在目标实例注入其 `ANYDB_ADMIN_PASSWORD`。开通分组账号时另需 `ANYDB_ORG_PASSWORD`，开通计费只读账号时另需独立的 `ANYDB_READER_PASSWORD`。

```sh
anydb-admin init
anydb-admin org-password 42
anydb-admin grant 42 paid
anydb-admin --port 6380 reader-password 42
```

密码命令重置对应账号权限、替换密码并断开旧连接。若断开连接失败，密码可能已变更，需重试并检查旧连接。使用访问控制文件时由运维执行 `ACL SAVE` 并验证重启结果。

组织仅需分组账号密码，即可为用户 7 选择平台已开通的组。增加和移除返回是否实际变更。

```sh
anydb-admin groups 42
anydb-admin add 42 7 paid
anydb-admin groups 42 7
anydb-admin cpu 42 7
anydb-admin remove 42 7 paid
```

新建管理库的单次 CPU 时限默认为免费组 1 秒、付费组 30 秒。命令参数单位为毫秒。初始化保留已有值，已有实例可执行 `anydb-admin set-group free 1000` 将免费组调到 1 秒。平台可用 `set-group paid 30000` 修改每次请求的组时限，用 `revoke 42 paid` 暂停授权。重新授权会恢复保留的选择。命令显示管理库当前配置。引擎在本地缓存更新后对新请求生效。

## 让服务读取分组

为平台命令注入 `ANYDB_ADMIN_PASSWORD` 和独立的 `ANYDB_POLICY_PASSWORD`。下例在管理库创建或轮换服务只读账号。

```sh
export ANYDB_POLICY_SOCKET=/run/anydb/groups.sock
anydb-admin --socket "$ANYDB_POLICY_SOCKET" init
anydb-admin --socket "$ANYDB_POLICY_SOCKET" policy-password
```

给服务进程只注入 `ANYDB_POLICY_SOCKET` 和 `ANYDB_POLICY_PASSWORD`。管理库要支持 `EVAL_RO`。分组命令应使用组织目录返回的用户号。未绑定的登录只用默认组。

## 连接方式

- 远程连接在子命令前指定 `--host 主机名 --port 端口 --tls`，使用受信任的服务器证书。
- 本机可改用 `--socket 路径`。管理库与计费库的地址独立配置，业务连接不能切换进入管理库。
- 密码只从环境变量读取。读取凭据具有整个组织的用量可见性，仅用于厂商后台或获授权的财务程序。
