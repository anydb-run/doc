# 触发器调用函数

AnyDB 支持在数据库表发生变更时异步调用无服务器函数。

触发写入与业务 SQL 位于同一个事务中：业务提交成功后事件才会投递，业务回滚则不会产生误调用。

## 方式一：SQL 触发器直接调用

使用 `CREATE TRIGGER ... EXECUTE FUNCTION anydb.invoke('/<函数名>/<子路径>')` 即可在表变更后把事件写入事务发件箱（Outbox），由运行时异步派发给目标函数。

```sql
-- 表有新行插入时调用函数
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
- 非根租户会被限制在自己的函数命名空间内，无法跨租户触发其他租户的函数。
- 未挂载触发器的表不会产生任何发件箱写入开销。

## 传递给函数的事件载荷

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

函数收到截断事件后，可结合事件信封中的 `source_path` 与 `locator` 通过进程内 SQL 按主键回查完整行数据。

## 函数端接收与重试

函数导出 `trigger(ev, env)` 入口接收事件，返回值控制确认或退避重试：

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

完整的生产示例可参考证书自动化函数（`proto/cert/sql/40_trigger.sql` 与 `proto/cert/package/worker/src/index.js`）。

## 方式二：事件订阅规则表

除了表级 SQL 触发器，还可以通过 `anydb.trigger_rule_set` 创建或更新事件订阅规则，订阅跨引擎与控制面事件（例如对象存储变更或证书生命周期事件 `sys/cert/<域名>`）：

- `scope`：`0` 仅匹配本租户，`1` 匹配子树租户（控制面事件）。
- `engine_mask` 与 `event_mask`：指定订阅的引擎与事件类型位图。
- `source_prefix`：事件源路径前缀（如 `sys/cert/`）。
- `target_path`：目标函数路径。
- `max_depth`、`timeout_ms`、`max_attempts`、`base_backoff_ms`：控制防环深度、超时与重试退避。
- `is_alert_rule`：标记告警规则，避免终端失败再次递归产生错误记录。

触发器规则统一通过 SQL 控制面函数管理：`anydb.trigger_rule_set` 幂等写入或更新规则，`anydb.trigger_rule_rm` 删除当前租户内的规则；测试发送与失败重放分别使用 `anydb.trigger_emit` 与 `anydb.trigger_replay`。`anydb.trigger_rule` 系统表对 SQL 严格只读，仅支持 `SELECT` 查询，管理端口不再提供重复的触发器管理路由（详见 [控制面分工与令牌](../deploy/control.md)）。

## 防环保护与错误排查

每次触发调用都会沿会话传递因果上下文 `TriggerCtx`（包含追踪标识与跳数深度）。

- 默认最大跳数深度为 `4`；如果函数处理事件时又写入了带触发器的表并超过最大深度，系统会自动熔断，不会无限循环。
- 熔断和投递失败都会写入只读系统表 `anydb.trigger_error`，可通过 SQL 直接排查：

```sql
SELECT error_id, rule_id, event_id, hop_depth, code, message, occurred_ms
FROM anydb.trigger_error
ORDER BY occurred_ms DESC
LIMIT 20;
```

熔断记录的错误消息为 `LOOP_DEPTH_EXCEEDED`。

## 下一步

- [开通与部署](./provision.md)：部署函数、配置定时表达式与管理密钥。
- [访问数据库与对象存储](./binding.md)：了解函数内的同进程绑定用法。
- [控制面分工与令牌](../deploy/control.md)：了解触发器 SQL 控制面函数与统一令牌模型。
