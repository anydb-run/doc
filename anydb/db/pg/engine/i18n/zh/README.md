# anydb_pg_engine

嵌入式 PostgreSQL 19 引擎。它将目录、会话、DDL、DML、例程、二级状态和逻辑复制整合为一个由线协议服务器驱动的静态模块。

## 按连接控制外键

AnyDB 的 PG 协议连接和 Worker 内置 PG 对象默认都关闭外键检查。通过 PG 协议连接时，可以在连接串中显式开启检查。

```text
postgresql://alice@localhost/app?options=-c%20anydb.foreign_key_checks%3Don
```

```sql
SHOW anydb.foreign_key_checks;
SELECT conname, pg_get_constraintdef(oid)
FROM pg_constraint WHERE contype = 'f';
```

同一数据库可以同时有开启和关闭检查的连接。设置固定在物理连接上。连接池应按设置分池，修改连接串后需要重连。

Worker 通过进程内绑定执行 SQL，不读取连接串。单条语句、批量操作和显式事务共用同一默认值。直接使用 Rust 接口 `SessionHandle::new` 创建的普通嵌入式会话仍默认开启检查。

- 建表、加列和加约束时始终解析引用的表和列，检查候选键、类型与表级 `REFERENCES` 权限。关闭检查仅跳过数据探测。
- 写入子表时，关闭检查允许缺少父记录。开启后按声明校验父键。
- 更新或删除父键时，关闭检查会跳过反向检查和自动级联。开启后执行声明的限制、级联、置空或设默认值。
- 用 `ALTER TABLE` 添加外键时，关闭检查会保存声明并标为尚未验证。开启后默认验证已有数据，也可显式指定 `NOT VALID`。
- 关闭检查后，外键不会阻止 `TRUNCATE`。显式 `TRUNCATE ... CASCADE` 仍会清空依赖表。

主键、唯一性、非空、CHECK、普通触发器和访问权限不受开关影响。重新连接并开启检查只约束后续写入。要确认现有数据一致，先停止未检查的写入，再执行 `ALTER TABLE child VALIDATE CONSTRAINT child_fk`。即使上次验证成功，本次也会重新检查外键。任何能自行建立未检查连接的写入者都能跳过检查，因此不能用这个选项强制跨连接的数据完整性。

### 目录与验证

引用按表和列的内部编号绑定。修改名称或切换搜索路径后，原约束仍指向同一个对象。分区继承的约束由 `pg_constraint.conparentid` 指向直接父约束，分离后成为本地约束。

```sql
SELECT conname, conrelid, confrelid, conparentid, convalidated
FROM pg_constraint WHERE contype = 'f';
ALTER TABLE child VALIDATE CONSTRAINT child_fk;
```

验证按行宽调整每批读取的行数，仅解码子表的外键列。每批合并相同的父键，跨批复用的查询结果有容量上限。遇到缺失的父键会报告 `23503`，失败不会将约束标成已验证。当前写入按行检查，不能依赖 `DEFERRABLE` 将检查推迟到提交时。

把已有普通表挂接到带外键的分区表时，需要拥有这两张表。系统按列名映射，复用定义等价的本地外键，保留它的名称与编号。启用检查时，挂接会重新校验父表已验证的外键，复用分区范围检查读出的历史行。父外键标为 `NOT VALID` 时只检查后续写入。关闭检查并挂接非空表后，需显式验证父外键。

以下挂接会返回 `0A000`。候选表本身是分区树，非空候选表需要在挂接前校验指向本分区树祖先或根表的外键，或关闭检查后需要同时把更上层的外键改为未验证。

### 外键检查的用量

外键复用提交事务的行数和字节计量，不单独收取每条外键的固定费用。缓存命中、没有结果的点查和仅在当前事务中取得的值不计额外存储读取。二级索引命中计键值字节，回表再计用户行和字节。没有合适索引时，扫描页内未匹配的行也计入读取。回滚的增量不进入提交账本。

给子表的外键列加索引可以减少删除或更新父键时的扫描。例如 `CREATE INDEX child_pid ON child(pid)`。维护索引需要额外写入和存储。索引不能省去必须级联处理的子行。

## 更新统计

`ANALYZE` 按物理表采样，优化器按逻辑表查找统计。列级采样可以单独更新，删除或截断表时按旧物理表前缀清理。

加载器批量读取未命中缓存的表，再批量补齐缺失列。两个批次都按请求顺序关联返回值，条数不符、记录损坏或快照关闭失败时返回错误。补列时还会核对物理表编号和请求的列编号。只有整批解析成功且读取期间缓存未失效，才写入缓存。若缓存已失效，本次查询仍使用自己的快照，后续查询重新读取。

`SYS_STATS` 只接受 `PST0` 第五版。升级已有数据库时，先清除旧表级与列级统计和缓存，再对整表执行 `ANALYZE`。旧格式或损坏记录会使计划生成失败，仅重采部分列可能遗留旧记录。

统计缓存用 `wsieve` 同时限制条目数和总字节数。按组织、数据库和物理表编号查找，命中时无需构造存储键。单表失效直接删除对应项。

缓存用量同时计入原始载荷和恢复后的列数据。稀疏存储的数值计数表恢复后每列占用 32 KiB。超过整核缓存预算的单表统计只服务当前查询。可在统计失效后执行 `EXPLAIN`，比较高频表之外的等值、前缀和范围条件的估计行数与真实行数。

## 解决的问题

PostgreSQL 的执行栈远比线协议本身庞大。将引擎与协议服务器混入同一个应用层 crate，会迫使其他引擎也必须链接此解析器和执行器，导致应用层不断膨胀、难以审计。

本 crate 仅保留 PostgreSQL 引擎部分：

- 目录持久化、组织目录与描述符缓存
- 会话执行：完整的 `parser -> plan -> exec -> sysview -> gen` 流水线
- DDL、DML、分区、索引、触发器及 PL/pgSQL 例程
- 二级状态（HNSW、GIN、全文搜索、溢写）
- 双向逻辑复制与插件扩展宿主

协议无关的目录、CDC、GC 与配置类型来自 `engine/*` 系列 crate 与 `anydb_spi_*` 契约；本 crate 保留自身有顺序的 CDC 流（`cdc_feed`），线协议服务器类型来自 `anydb_pg_server`。

## 用法

```rust
use anydb_pg_engine::PgModule;
use anydb_spi_proto::ServerModule;
use anydb_spi_type::EngineId;

assert_eq!(PgModule::ENGINE, EngineId::PG);
assert_eq!(PgModule::NAME, "pg");
assert_eq!(PgModule::DEFAULT_PORT, 5432);
```

`PgModule` 通过 `ServerModule` 注册引擎标识、默认端口和系统表。应用组装 `EngineCtx<B, P>` 时传入存储和实现 `TenantPlaneSpi` 的租户服务。登录适配器 `PgOrgAuth` 从当前引擎取得租户服务，认证和连接租约始终使用同一实例。

租户准备销毁后，按名称或编号登录均返回 `GateBlocked`。完成销毁后，旧名称在重新分配前返回 `NotFound`，原编号仍返回 `GateBlocked`。

## 特性

- `default`：启用 `builtin_all`
- `cron`：启用 pg_cron 作业支持
- `pg_abi`：链接原生 C 扩展宿主
- `builtin_all` 及各独立扩展特性（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`、`pgext`）：启用内置扩展

## 按注册编号开通数据库

控制面先在租户内预留资源和所有者，再调用 `EngineCtx::ensure_database_with_id`。数据库编号直接使用资源编号 `resource_id`。库名保留大小写，超过 63 字节会报错。普通 `CREATE DATABASE` 仍由引擎分配编号。

引擎把数据库、`public` 模式和权限标记一起写入目录，再写入 `database_ext`。若第二步失败，用原租户、编号、名称和所有者重试即可补齐记录。若编号或名称已被其他数据库占用，或原数据库已删除，引擎拒绝接管。

发布后，已启用登录的所有者可以指定库名连接该库。访问其他数据库需要另行授权。

## 按数据库分配角色

每条授权有独立的 `grant_id`。`resource_id` 为空时表示租户级权限，指定数据库时仅适用于该库。修改登录角色不会合并该用户在不同数据库的授权。

在租户内为每个数据库建立独立的只读组和读写组。`CONNECT` 决定是否允许连接，成员关系中的 `INHERIT` 允许自动继承对象权限，`SET` 允许切换角色。多级关系中，每一步都要允许相应操作。

假设 `blog` 库已有只读组 `blog_read`，登录账号 `bob` 可按以下方式使用它。

```sql
GRANT CONNECT ON DATABASE blog TO bob;
GRANT blog_read TO bob WITH INHERIT FALSE, SET TRUE;
ALTER ROLE bob IN DATABASE blog SET role TO blog_read;
```

连接 `blog` 时自动切到 `blog_read`。执行 `RESET ROLE` 后恢复登录账号，不能再隐式使用该组的权限。将 `SET` 设为 `FALSE` 会禁止通过这条成员关系切换角色。

账号的 `INHERIT` 属性只为新成员关系提供默认值。修改已有授权时，未指定的选项保持原值。`WITH ADMIN OPTION` 尚不支持。

AnyDB 新建数据库默认不向 `PUBLIC` 授予 `CONNECT` 或 `TEMPORARY`。读写组需要创建临时表时，显式执行 `GRANT TEMPORARY ON DATABASE blog TO blog_write`。

撤销 `blog` 的访问时，删除组成员关系、连接权限和该库的默认角色。其他数据库的授权仍然有效。

```sql
REVOKE blog_read FROM bob;
REVOKE CONNECT ON DATABASE blog FROM bob;
ALTER ROLE bob IN DATABASE blog RESET role;
```

## 按模式分配角色

同一数据库里的站点可以各用一个模式。以下命令让 `alice` 读取 `app` 库的 `site_1`，包括执行授权的角色今后在该模式创建的表。

```sql
CREATE ROLE site_1_read NOLOGIN;
GRANT CONNECT ON DATABASE app TO alice;
GRANT USAGE ON SCHEMA site_1 TO site_1_read;
GRANT SELECT ON ALL TABLES IN SCHEMA site_1 TO site_1_read;
ALTER DEFAULT PRIVILEGES IN SCHEMA site_1 GRANT SELECT ON TABLES TO site_1_read;
GRANT site_1_read TO alice;
ALTER ROLE alice IN DATABASE app SET search_path TO site_1, public;
```

`search_path` 决定省略模式名时的查找顺序。隔离依靠模式和表的权限。读写组可把两处 `SELECT` 换成 `SELECT, INSERT, UPDATE, DELETE`，无需授予建表或创建触发器的权限。

角色的数据库级设置优先于该角色的全局设置。修改后重新连接生效。`ALTER ROLE alice IN DATABASE app RESET search_path` 只删除该库的搜索路径设置，保留默认角色。会话内的 `RESET search_path` 恢复本次登录时的路径。

`ALTER ROLE alice IN DATABASE app RESET ALL` 清除该库的默认角色和搜索路径，重新登录后沿用全局设置。按库设置或重置单项超时会返回 `0A000`。

## 授权创建触发器

创建触发器需要目标表或视图的 `TRIGGER` 权限、触发函数的 `EXECUTE` 权限和对应模式的 `USAGE` 权限。约束触发器若指定 `FROM`，还需要引用表的 `TRIGGER` 权限。上述权限可以从角色组继承。

撤权会阻止再次创建，不会停用已有触发器。改名、停用和删除仍要求表所有者权限。内置的 `anydb.invoke` 调用也仅允许表所有者安装。

## 语句超时

扩展查询在同一批次内用 `set_config('statement_timeout', '35', true)` 设置局部超时后，后续的 `SELECT pg_sleep(0.25)` 会在超时时返回 `57014`。隐式事务收到 `Sync` 后恢复原设置，显式事务则在提交或回滚后恢复。

## 在事务中修改列类型

将 `integer` 加宽为 `bigint` 或将 `float4` 加宽为 `float8` 后，当前事务的读写、索引查找和存储过程立即使用新类型。其他会话在提交前查询系统目录仍看到原表定义。直接读写该表要等待排他锁释放，使用 `LOCK TABLE … NOWAIT` 会收到 `55P03`。

`COMMIT` 一起提交新表定义、改写的旧行和事务内的写入。`ROLLBACK` 撤销这些变更。若改列或提交时因快照过旧收到 `40001`，请重试整个事务。

### 用保存点撤销改列

下面的事务先建索引，再试写超出 `integer` 范围的读数。回滚到保存点后，读数列恢复为 `integer`，试写的行被撤销，保存点之前创建的索引仍可提交。

```sql
CREATE TABLE readings (id bigint PRIMARY KEY, reading integer, site integer);
INSERT INTO readings VALUES (1, -3, 5);

BEGIN;
CREATE INDEX readings_site ON readings (site);
SAVEPOINT before_type;
ALTER TABLE readings ALTER COLUMN reading TYPE bigint;
INSERT INTO readings VALUES (2, 4294967297, 7);
SELECT reading FROM readings WHERE site = 7;
ROLLBACK TO SAVEPOINT before_type;
RELEASE SAVEPOINT before_type;
COMMIT;
```

### 同时修改表结构

沿用上表，可以在加宽列的同一条语句中添加带常量默认值的列。下面的查询中，旧行和新行的 `quality` 都为 `17`。

```sql
BEGIN;
ALTER TABLE readings
  ALTER COLUMN reading TYPE bigint,
  ADD COLUMN quality integer DEFAULT 17;
INSERT INTO readings (id, reading, site) VALUES (2, 4294967297, 7);
SELECT reading, site, quality FROM readings ORDER BY id;
COMMIT;
```

加宽列还可以与 `ALTER COLUMN … SET NOT NULL` 或 `ENABLE ROW LEVEL SECURITY` 一起执行。直接执行或在存储过程中执行 `ADD COLUMN IF NOT EXISTS` 时，若列已存在，仅跳过该动作，其他变更仍按原有事务边界提交。

以下组合会返回 `0A000`。如需拆成不同事务，请先确认可以接受部分操作先提交，后续事务无法将它们一起回滚。

- 修改列类型时，在同一条 `ALTER TABLE` 中删除另一列，或新增带 `UNIQUE` 约束的列或需要逐行回填的列（如 `DEFAULT nextval('reading_seq')`）。调换动作顺序也不支持。
- 同一张表的类型变更尚未提交时，再改表名、迁移到其他模式、删列、添加带 `UNIQUE` 约束的列或添加需要逐行回填的列。新建索引尚未提交时也不能改表名。

### 行改写

`USING` 对每一行的原始值求值，即使列类型保持不变。表达式可以引用同一行中的其他列。以下示例先转为大写，再显式截取前两个字符。

```sql
CREATE TABLE site (id bigint PRIMARY KEY, code varchar(8));
INSERT INTO site VALUES (1, 'abc');
ALTER TABLE site ALTER COLUMN code TYPE varchar(2) USING upper(code)::varchar(2);
SELECT code FROM site;
```

结果为 `AB`。省去显式转换、只写 `USING upper(code)` 会因结果超长返回 `22001`，整条语句回滚。旧行缺失的列按当时的默认值读取，新插入的行仍按列定义取默认值。

当前支持在独立的改列动作中使用确定性的标量表达式。分区表、分区、枚举目标、标识列，以及需要同步重建索引或约束的列会返回 `0A000`。

查询 `char(n)` 列时保留补齐的空格。修改宽度时按新长度补空格，缩短时只允许省去多余的空格。改为 `text` 或 `varchar` 时会去掉末尾空格，数组列对每个元素执行同样的转换。

省略 `USING` 且表中仍有行时，即使目标列全为 `NULL`，将 `bigint` 缩为 `integer` 或改为 `text` 也会返回 `0A000`。事务中删空表后可以改列，回滚会恢复原有数据和表定义。

密集行的空值也占用定长槽位。在线加列回填产生的稀疏行中，非空浮点值仍有固定字节宽度。改写时保留行的原始事务标识。

## 按名称删除列和约束

删除列或约束时，未加引号的英文字母会转为小写，双引号内的名称保留大小写。若 `b` 和 `"B"` 同时存在，`DROP COLUMN B` 只删除 `b`，`DROP COLUMN "B"` 只删除 `"B"`。

`IF EXISTS` 仅在找不到目标时跳过该动作。下面的表只有大写列 `"B"`，查询仍返回 `42`。

```sql
CREATE TABLE t(id int PRIMARY KEY, "B" int);
INSERT INTO t VALUES (1,42);
ALTER TABLE t DROP COLUMN IF EXISTS b;
SELECT "B" FROM t;
```

同理，`DROP CONSTRAINT IF EXISTS UQ` 会保留名为 `"Uq"` 的唯一约束。要删除它，使用 `DROP CONSTRAINT "Uq"`。省略 `IF EXISTS` 时，找不到列返回 `42703`，找不到约束返回 `42704`。

## 插件扩展的配置参数

扩展声明的参数在赋值时立即校验。会话内的 `SET`、`set_config` 与 `ALTER ROLE ... SET` 都先调用插件自带的检查函数，越界或不合法返回 `22023`；参数前缀属于已安装扩展但键名未声明时返回 `42704`。会话值只保存在本会话，不同组织与数据库互不可见，写入与回滚都同步到本会话的 ABI 作用域。

`SET LOCAL` 的撤销、保存点回滚与 `RESET` 会把插件参数恢复成旧值或声明默认值，并同步回 ABI 侧。标量插件调用缓存以作用域、函数名与绑定器选定的参数类型为键，参数不超过 8 个时签名存放在缓存键内，不产生堆分配；任何 GUC 变更都会推高版本号，使读取参数的调用缓存立即失效，只读 SPI 内的 `set_config` 同样生效。

## 同步内部 SQL 宿主

内置扩展与原生扩展共用同步内部 SQL 宿主 `SpiCache` 取会话与目录信息。该宿主支持实体表扫描与系统视图扫描，并在求值前先执行非关联的 `EXISTS` 与标量子查询：`EXISTS` 依结果是否为空返回布尔值，标量子查询零行返回 `NULL`、单行单列取该值、多行报 `21000`。关联子查询返回 `XX000` 并在消息中说明 SPI 求值不支持关联子查询，其他未支持的子查询形式返回 `0A000`，不再落入 `NULL` 占位。

## 向量近邻检索与索引访问方法

建索引的访问方法按白名单识别：`btree`、`gin` 与 `hnsw`。`ivfflat` 与其他未知访问方法返回 `0A000`，不会静默建成本地 B-tree。`hnsw` 只接受 `vector_l2_ops`（也是默认）、`vector_cosine_ops` 与 `vector_ip_ops`，`vector_l1_ops` 与其他操作符类同样返回 `0A000`。`WITH (m = ..., ef_construction = ...)` 按上游范围校验，`m` 为 2 到 100（默认 16），`ef_construction` 为 4 到 1000（默认 64），越界、未知选项、裸键或非整数取值返回 `22023`，通过后随索引描述一起持久化。

计划层识别 `SELECT ... FROM t [WHERE ...] ORDER BY col <op> <常量向量> LIMIT k` 的形状，`<op>` 为 `<->`、`<=>` 或 `<#>`，要求列上已发布同度量的 HNSW 索引；命中后改写为 HNSW 索引扫描，回表按事务可见性与剩余 `WHERE` 条件精确复核，再按精确距离截断 `LIMIT`。没有 `LIMIT`、多排序键、`NULLS FIRST`、降序排序、带行锁、索引未就绪、度量不匹配或查询向量含非有限值时退回顺序扫描加排序。

检索读取 `hnsw.ef_search`（默认 40，截断在 1 到 1000）、`hnsw.iterative_scan`（默认 `strict_order`）、`hnsw.max_scan_tuples`（默认 20000）与 `hnsw.scan_mem_multiplier`（默认 1），后者与 `work_mem` 一起折算本查询可用的候选条数上限。命中与回表数量计入 HNSW 索引使用统计。

## 对照验证字符类型和改列

在仓库根目录运行以下命令。将容器名设为开发环境中的 PostgreSQL 容器名。

```sh
ANYDB_PG_CONTAINER=anydb-srv-pg-1 ./test.sh --module db/pg -p anydb_pg_engine --test character_parity
```

测试让内嵌引擎与容器内的 PostgreSQL 执行同一组语句，逐条核对返回值、尾空格和 SQLSTATE。对照库在会话专用的 `pg_temp` 模式建表，断开后自动清理。不设环境变量时，内嵌引擎使用已记录的 PostgreSQL 结果验证。
