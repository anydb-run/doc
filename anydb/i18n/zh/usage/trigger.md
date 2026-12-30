# 触发器调用 Worker

AnyDB 支持在数据库表发生变更时异步调用无服务器 Worker。

触发写入与业务 SQL 位于同一个事务中：业务提交成功后事件才会投递，业务回滚则不会产生误调用。

## 方式一：SQL 触发器直接调用

使用 `CREATE TRIGGER ... EXECUTE FUNCTION anydb.invoke('/<worker>/<sub_path>')` 即可在表变更后把事件写入事务发件箱（Outbox），由运行时异步派发给目标 Worker。

```sql
-- 表有新行插入时调用 Worker
CREATE TRIGGER trg_order_created
AFTER INSERT ON orders
FOR EACH ROW
EXECUTE FUNCTION anydb.invoke('/order-hook/created');

-- 支持结合 UPDATE OF 与 WHEN 条件过滤
CREATE OR REPLACE TRIGGER trg_cert_wake
AFTER INSERT OR UPDATE OF crt, update_ts ON cert.cert
FOR EACH ROW
EXECUTE FUNCTION anydb.invoke('/cert/scan');

CREATE OR REPLACE TRIGGER trg_push_wake
AFTER INSERT OR UPDATE OF active ON cert.push_target
FOR EACH ROW WHEN (NEW.active)
EXECUTE FUNCTION anydb.invoke('/cert/push');
```

`anydb.invoke` 在建表和运行时有以下约束：

- 只支持 `AFTER` 触发器，不支持 `BEFORE` 触发器，也不支持 `CONSTRAINT TRIGGER`。
- 路径必须以 `/` 开头，不能包含空路径段，也不能包含 `:`、`?`、`#`、`@`、`%` 或空白字符。
- 非根租户会被限制在自己的 Worker 命名空间内，无法跨租户触发其他租户的 Worker。
- 未挂载触发器的表不会产生任何发件箱写入开销。

## 传递给 Worker 的事件载荷

`anydb.invoke` 会把变更上下文序列化为紧凑 JSON 作为事件载荷：

```json
{
  "schema": "public",
  "table": "orders",
  "trigger": "trg_order_created",
  "op": "INSERT",
  "old": null,
  "new": {
    "id": 1001,
    "status": "paid"
  }
}
```

其中字段含义如下：

- `schema`、`table`、`trigger`：来源模式、表名与触发器名称。
- `op`：变更类型，取值为 `INSERT`、`UPDATE`、`DELETE` 或 `TRUNCATE`。
- `old`、`new`：变更前后的行快照（不存在时为 `null`）。

当单条 `anydb.invoke` 内联载荷超过 `16 KiB` 时，事务不会失败，系统会自动切换为截断定位模式：

- 置 `truncated = true`，清空 `inline_payload`。
- 在 `locator` 中写入紧凑的主键定位 JSON（例如 `{"pk":{"id":1001}}`；无主键表或语句级触发器为 `{"pk":null}`）。
- 仅当主键定位信息本身超过 `16 KiB` 时，写入事务才会返回 `SQLSTATE 54000`。

Worker 收到截断事件后，可结合事件信封中的 `source_path` 与 `locator` 通过进程内 SQL 按主键回查完整行数据。

## Worker 端接收与重试

Worker 导出 `trigger(ev, env)` 入口函数接收事件，返回值控制确认或退避重试：

```js
export default {
  async trigger(ev, env) {
    try {
      // ev 包含 source_path、target_sub_path、path 等路由信息
      const path = String(ev?.target_sub_path || ev?.path || '')
      if (path.includes('/order-hook/created')) {
        // 处理订单创建事件
      }
      return { status: 'ack' }
    } catch (err) {
      return {
        status: 'retry',
        code: 'WORKER_ERR',
        msg: String(err?.message ?? err)
      }
    }
  }
}
```

- 返回 `{ status: 'ack' }` 表示事件处理成功。
- 返回 `{ status: 'retry', code, msg }` 表示暂未完成，调度器会按规则重试。

完整的生产示例可参考证书自动化 Worker（`proto/cert/sql/40_trigger.sql` 与 `proto/cert/package/worker/src/index.js`）。

## 方式二：事件订阅规则表

除了表级 SQL 触发器，还可以通过系统表 `anydb.trigger_rule` 订阅跨引擎与控制面事件（例如对象存储变更或证书生命周期事件 `sys/cert/<域名>`）：

- `scope`：`0` 仅匹配本租户，`1` 匹配子树租户（控制面事件）。
- `engine_mask` 与 `event_mask`：指定订阅的引擎与事件类型位图。
- `source_prefix`：事件源路径前缀（如 `sys/cert/`）。
- `target_path`：目标 Worker 路径。
- `max_depth`、`timeout_ms`、`max_attempts`、`base_backoff_ms`：控制防环深度、超时与重试退避。
- `is_alert_rule`：标记告警规则，避免终端失败再次递归产生错误记录。

`anydb.trigger_rule` 支持在当前租户作用域内直接通过 SQL 管理，也可以走管理端口 `/api/v1/trigger/rule`（详见 [控制面分工与令牌](./control.md)）。

## 防环保护与错误排查

每次触发调用都会沿会话传递因果上下文 `TriggerCtx`（包含追踪标识与跳数深度）。

- 默认最大跳数深度为 `4`；如果 Worker 处理事件时又写入了带触发器的表并超过最大深度，系统会自动熔断，不会无限循环。
- 熔断和投递失败都会写入只读系统表 `anydb.trigger_error`，可通过 SQL 直接排查：

```sql
SELECT error_id, rule_id, event_id, hop_depth, code, message, occurred_ms
FROM anydb.trigger_error
ORDER BY occurred_ms DESC
LIMIT 20;
```

熔断记录的错误消息为 `LOOP_DEPTH_EXCEEDED`。

## 下一步

- [控制面分工与令牌](./control.md)：了解 Worker 部署接口、触发器管理接口与统一令牌模型。
- [PostgreSQL 使用指南](./pg.md)：查看建表、定时任务与内置扩展用法。
- [架构总览](../arch/overview.md)：了解 Worker 与数据库同进程直连调用的整体结构。
