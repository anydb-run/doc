# 运维命令行与接口说明

AnyDB 的 Worker 代码部署、对象存储池运维、见证节点共识变更以及令牌生命周期管理，都通过管理 HTTP 接口完成。

`anydb` 命令行在这些接口之上提供子命令入口，客户端只负责参数整理、鉴权与结果展示，不在本地绕过服务端校验，也不重复实现写盘逻辑。

## 管理地址与鉴权

管理命令统一使用以下连接参数：

- `--admin-addr HOST:PORT`：管理 HTTP 地址，默认 `127.0.0.1:9100`，也可通过环境变量 `ANYDB_ADMIN_ADDR` 指定；只接受 `HOST:PORT`，不接受带 `http://` 或 `https://` 协议前缀的地址。
- `--token-stdin`：从标准输入读取令牌，适合流水线与容器环境。
- `--token-file PATH`：从文件读取令牌；文件必须是普通文件，不能是符号链接或目录，在 Unix 上必须为严格的 `0600` 权限；非 Unix 平台因无法校验 `0600` 权限，会直接拒绝 `--token-file`。
- 环境变量 `ANYDB_API_TOKEN`：未指定上述参数时读取该变量。

令牌格式为统一的 `adb1` 自路由令牌，服务端按调用方当前授权与令牌收窄范围取交集鉴权。

命令行不会把令牌写入默认参数，也不会在输出或错误信息中回显令牌；服务端错误信息中意外出现的令牌会被替换为 `[redacted]`。

不同操作需要的权限如下：

- Worker 部署：具备目标租户部署权限的 `adb1` 令牌。
- 存储池运维与见证节点变更：根租户且具备 `CAP_CLUSTER_ADMIN` 的 `adb1` 令牌。
- 令牌管理：任意已通过验证的 `adb1` 令牌，且不能超出调用方自身权限范围。

未配置令牌、令牌无效或权限不足时，命令会返回非零退出码并给出安全提示。

## Worker 部署

使用 `anydb worker deploy` 调用 `POST /api/v1/worker/deploy` 上传代码包清单与分块内容：

```sh
ANYDB_API_TOKEN='adb1.<tenant_id>.<key_id>.<secret>' \
  anydb worker deploy --request deploy.json
```

`deploy.json` 包含 `manifest` 与 `chunk_li` 两部分：

- `manifest`：Worker 清单，包含目标 `tenant_id`、名称与入口文件等信息。
- `chunk_li`：分块载荷列表，每项包含包内相对路径 `path` 与标准 Base64 编码的 `data_b64`。

服务端会校验 `manifest.tenant_id` 与令牌所属租户一致，非根租户不能跨租户部署；根租户集群管理员可代为部署。成功响应返回本次部署清单的 `etag`。

## 对象存储池运维

以下命令调用 `/api/v1/obj/pool/*` 接口，需要根租户 `CAP_CLUSTER_ADMIN` 权限。

### 查看存储池指标

```sh
anydb pool status --admin-addr 127.0.0.1:9100 --token-file /etc/anydb/token
```

`pool status` 读取管理端 `GET /metrics` 指标端点，并筛选输出 `anydb_obj_pool_*` 指标，例如活跃对象数与已存字节数。

该端点直接返回监控文本，服务端对 `/metrics` 本身不做令牌鉴权；命令行仍按统一管理客户端解析令牌来源，便于与其余运维命令保持一致。

### 调整写权重

```sh
anydb pool weight --pool-id 3 --weight 7 --token-file /etc/anydb/token
```

调用 `POST /api/v1/obj/pool/weight`，请求体包含 `pool_id` 与新的 `weight`，返回本次状态变更的 `generation`。

### 排空存储池

```sh
anydb pool drain --pool-id 3 --token-file /etc/anydb/token
```

调用 `POST /api/v1/obj/pool/drain`，把指定存储池从 `Active` 持久化切换到 `Draining`，返回 `generation`。

排空前建议先通过 `pool weight` 降低写入权重，确认新写入已引流后再执行排空。

### 切换磁盘端点在线状态

```sh
anydb pool drive --endpoint nvme0:9102 --online false --token-file /etc/anydb/token
```

调用 `POST /api/v1/obj/pool/drive`，请求体包含 `endpoint` 与布尔值 `online`，返回是否发生切换以及 `generation`。

### 预检与提交热扩容

```sh
anydb pool expand --spec pool.json --preflight --token-file /etc/anydb/token
anydb pool expand --spec pool.json --token-file /etc/anydb/token
```

`--spec` 指向 `LocalPoolSpec` 格式的 JSON 文件，包含 `pool_id`、数据分片数 `data_cnt`、校验分片数 `parity_cnt`、条带字节数 `stripe_byte`、权重 `weight`、`tier` 与驱动器集合 `sets` 等字段。

- 带 `--preflight`：调用 `POST /api/v1/obj/pool/expand/preflight`，只校验候选存储池配置，不打开驱动器，也不写入状态。
- 不带 `--preflight`：调用 `POST /api/v1/obj/pool/expand`，提交扩容并返回新的 `generation`。

建议先执行一次 `--preflight`，确认配置无误后再提交正式扩容。

## 见证节点共识运维

以下命令调用 `/api/v1/witness/*` 接口，需要根租户 `CAP_CLUSTER_ADMIN` 权限。

### 查看共识状态

```sh
anydb witness status --token-file /etc/anydb/token
```

调用 `GET /api/v1/witness/status`，输出当前见证节点标识、本地地址、投票成员、通信对端、是否已隔离以及已提交日志槽位。

### 添加追赶候选

```sh
anydb witness add-candidate \
  --node-id 2 --addr 127.0.0.1:19000 --token-file /etc/anydb/token
```

调用 `POST /api/v1/witness/add-candidate`，把指定节点加入追赶候选，待其追平后再参与投票变更。

### 发起成员重配置

```sh
anydb witness begin-reconfig \
  --voter 1,2 --voter 3 \
  --candidate 4:127.0.0.1:19001 \
  --token-file /etc/anydb/token
```

调用 `POST /api/v1/witness/begin-reconfig`，目标投票成员通过可重复的 `--voter` 指定，支持逗号分隔；候选节点通过可重复的 `--candidate NODE_ID:ADDR` 指定。

重配置受追赶门槛约束，候选节点追平前不会进入投票集合。

纯见证节点若未部署对外管理 HTTP 服务，本地排障与初始化应在节点本机通过权限为 `0600` 的 `admin.sock` 完成，例如执行 `anydb init` 与 `anydb recover-root`，不要放宽套接字权限或额外暴露管理端口。

## 令牌生命周期管理

以下命令调用 `/api/v1/token` 接口，需要携带有效 `adb1` 令牌。

### 签发令牌

```sh
anydb token create \
  --label ci \
  --principal-id 2 \
  --engine-mask 5 \
  --cap-mask 7 \
  --resource-id 9 \
  --expires-ms 1767225600000 \
  --token-file /etc/anydb/token
```

调用 `POST /api/v1/token` 签发令牌。`--label`、`--principal-id`、`--engine-mask`、`--cap-mask`、`--resource-id` 与 `--expires-ms` 均可省略，省略时由服务端按调用方身份与权限范围补齐。

令牌明文只在签发响应中返回一次，请立即安全保存。

### 查询令牌元数据

```sh
anydb token list --principal-id 2 --token-file /etc/anydb/token
```

调用 `GET /api/v1/token`，可附带 `principal_id` 查询条件。响应只返回凭据标识、所属租户与主体、标签、权限范围、创建时间、过期时间、最近使用时间与启用状态，不返回令牌明文。

### 吊销令牌

```sh
anydb token revoke --credential-id 11 --token-file /etc/anydb/token
```

调用 `DELETE /api/v1/token`，请求体包含 `credential_id`，返回吊销结果。

吊销后该令牌立即失效，无需等待服务端重启。

## 下一步

- [控制面分工与令牌](./control.md)：了解数据库与 HTTP 接口分工以及统一令牌模型。
- [初始化与凭据管理](./init.md)：查看全引擎初始化与根凭据恢复流程。
- [配置文件参考](./config.md)：查看 `admin_listen`、`admin_uds` 等配置项。
