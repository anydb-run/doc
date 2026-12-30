# 开通与部署

AnyDB 内置集成 Cloudflare 开源引擎的函数运行时，与数据库、对象存储运行在同一进程内。

函数代码部署属于制品上传，不通过数据库 SQL 执行，而是通过管理端口的 HTTP 接口发布（供网站控制台、部署脚本或持续集成流水线调用）。

## 启用函数运行时

在配置目录（默认 `/etc/anydb`）下确保存在 `worker.nt` 并启用模块：

```nt
enabled: true
```

同时确保编译产物已开启对应函数运行时特性（默认服务端镜像与发行包均已内置）。详细字段见 [配置文件参考](../deploy/config.md)。

## 部署函数

向管理端口发送 `POST /api/v1/worker/deploy`，请求头携带租户部署凭据 `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`，需要目标租户且具备 `CAP_TENANT_ADMIN` 权限的 `adb1` 令牌（详见 [控制面分工与令牌](../deploy/control.md)）。

请求体为 JSON，包含三个顶层字段：

- `manifest`：函数清单，描述名称、入口文件、分片列表与进程内绑定：
  - `schema_ver`：清单版本号（当前为 `1`）。
  - `tenant_id`：所属租户编号。
  - `name`：函数名称。
  - `entry`：入口模块文件名（如 `index.js`）。
  - `chunk_li`：分片描述列表，每项含 `path`、`kind`（`esm`）、`size`、`crc32`。
  - `binding_li`：数据库绑定列表，每项含 `binding`（注入 `env` 的变量名）、`db_name`、`read_only`。
  - `bucket_li`：对象存储绑定列表，每项含 `binding`、`prefix`、`read_only`。
  - `cron_li`：可选定时表达式列表（与函数导出 `scheduled(ctrl, env)` 对应）。
  - `compat_date` 与 `compat_flag_li`：运行时兼容日期与特性开关（如 `["nodejs_compat"]`）。
- `chunk_li`：模块字节内容列表，每项含 `path` 与 `data_b64`（Base64 编码）。
- `sql_li`：可选的随部署幂等执行 SQL 列表（用于同步创建配套表结构或触发器）。

发布成功后返回：

```json
{
  "ok": true,
  "etag": "..."
}
```

## 管理函数密钥

函数运行所需的第三方 API 密钥或私钥不要写死在代码包中，应通过信封加密存储在 `anydb.worker_secret` 中，由运行时安全注入 `env`。

`anydb.worker_secret` 对标 Cloudflare Workers 的环境密钥注入，不提供 SQL 管理函数，系统表对 SQL 严格只读；密钥管理统一通过管理接口与命令行完成：

- `POST /api/v1/worker/secret`：加密写入或更新指定函数的密钥。
- `GET /api/v1/worker/secret`：列出密钥名称与版本元数据（不返回明文或密文）。
- `DELETE /api/v1/worker/secret`：删除指定密钥。
- 命令行入口为 `anydb worker secret {set,ls,rm}`，密钥值仅允许通过 `--value-stdin` 或 `0600` 的 `--value-file` 提供，具体用法见 [运维命令行与接口说明](../deploy/ops.md)。

## 定时触发函数

除了接收 HTTP 请求（`fetch`）与数据库触发器事件（`trigger`）外，只要在 `manifest.cron_li` 中声明定时表达式，并在函数入口导出 `scheduled(ctrl, env)`，调度器即可按计划唤醒函数：

```js
export default {
  async scheduled(ctrl, env) {
    // 执行周期任务
  },
  async fetch(req, env) {
    return new Response('ok')
  }
}
```

## 下一步

- [触发器调用函数](./trigger.md)：通过 SQL 触发器或事件规则异步调用函数。
- [访问数据库与对象存储](./binding.md)：了解进程内直连绑定与新用户开户流程。
- [控制面分工与令牌](../deploy/control.md)：了解租户部署凭据与统一命令行工具。
