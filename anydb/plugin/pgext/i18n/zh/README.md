# PostgreSQL 定宽整数与向量扩展

PostgreSQL 缺少单字节整数，也没有无符号整数。本扩展补齐七个定长类型：

- `i8`：有符号 8 位，`-128` 到 `127`
- `u8`：无符号 8 位，`0` 到 `255`
- `u16`：无符号 16 位，`0` 到 `65535`
- `u32`：无符号 32 位，`0` 到 `4294967295`
- `u64`：无符号 64 位，`0` 到 `18446744073709551615`
- `i128`：有符号 128 位
- `u128`：无符号 128 位

前五种按值传递；`i128` 与 `u128` 是 16 字节定长类型，按引用传递。全部运算委托 `anydb_int`，与 anydb 引擎共用同一份检查算术、十进制解析与大端字节实现。

`vector` 类型提供与 pgvector 和 `anydb_tuple::VectorFloat32` 兼容的稠密向量，文本与二进制收发、距离算子、比较算子与索引齐备。

## 安装

将扩展安装到 PostgreSQL 19 后，在每个需要使用它的数据库中执行以下语句。

```sql
CREATE EXTENSION anydb_pgext;
```

## 使用

```sql
CREATE TABLE counter (
  id u32 PRIMARY KEY,
  delta i8 NOT NULL DEFAULT 1,
  total u64 NOT NULL DEFAULT 0::u64
);

INSERT INTO counter VALUES (1::u32, 3, 7::u64), (2::u32, -2, 9::u64);

SELECT id, total + delta FROM counter ORDER BY id;
SELECT sum(total), avg(total), min(total), max(total) FROM counter;
SELECT bit_and(total), bit_or(total), bit_xor(total) FROM counter;
```

七个类型之间，以及它们与 `int2`、`int4`、`int8` 之间有四则、位、比较算子；与 `real`、`double precision`、`numeric` 之间有四则与比较算子。另含一元 `-` 与 `~`，以及整型的 `<<` 与 `>>`。

算术全程检查：结果越界报 `22003`，除零报 `22012`，负数或超宽移位报 `22023`，文本非法报 `22P02`。混合符号的窄整型运算在 `i128` 域求值；含 `u128` 时在 `u128` 域求值，负的有符号操作数报 `22003`。

## 转换

- 无损加宽为隐式转换，例如 `u8` 到 `int4`、`u64` 到 `i128`。
- 同符号收窄为赋值转换，例如 `u32` 到 `u16`、`i128` 到 `i8`。
- 跨符号或可能越界为显式转换，例如 `u8` 到 `i8`、`u128` 到 `i128`。
- 扩展到 `numeric` 为隐式转换（精确），反向为赋值转换；与浮点的双向转换均为赋值（有损）。

所有收窄转换在运行期检查目标范围，不会截断。

## 索引与聚合

每种类型提供默认 `btree` 与 `hash` 操作符类，并加入 `integer_ops` 家族以支持跨类型比较。聚合函数包含 `sum`、`avg`、`min`、`max`、`bit_and`、`bit_or`、`bit_xor`。`avg` 用 `numeric` 累加，任意位宽都不丢精度。

## 向量

`vector` 存储 1 到 16000 个有限 `float4`。文本写作 `[1,2.5,-3]`，方括号内外可有空格。空向量、`NaN` 与无穷报 `22000`，文本语法错误报 `22P02`。

```sql
CREATE TABLE embedding (
  id u64 PRIMARY KEY,
  value vector NOT NULL
);

INSERT INTO embedding VALUES ('1'::u64, '[1.0, 2.5, -3]');

SELECT id, l2_distance(value, '[1,2,3]'::vector) AS d
FROM embedding ORDER BY d LIMIT 10;
```

- `<->` 与 `l2_distance`：欧氏距离。
- `<=>` 与 `cosine_distance`：余弦距离；零向量得 `NaN`。
- `<#>`：内积的相反数，与 pgvector 一致；内积本身用 `inner_product`。
- `l1_distance`：曼哈顿距离。
- `vector_dims`：维度。

距离在 `float4` 上累加，开方在 `float8` 上完成，与 pgvector 及 `vec_dist` SIMD 内核一致。维度不同的两个向量报 `22000`。

比较算子 `=`、`<>`、`<`、`<=`、`>`、`>=` 先按元素、再按维度字典序比较，与 PostgreSQL 数组一致，配有默认的 `btree` 与 `hash` 操作符类。主键、唯一约束、`ORDER BY`、哈希与归并连接都可直接使用。

二进制格式为 2 字节大端维度、2 字节保留字段（恒为 0）与若干 4 字节大端浮点，与 pgvector 一致，二进制 `COPY` 与逻辑复制可无损往返。

暂不支持 `vector(n)` 列级维度修饰符，维度在输入时检查。

## 向量转换

- `real[]` 到 `vector` 为赋值转换，反向为隐式转换；数组为空、非一维报 `22000`，含 `NULL` 元素报 `22004`。
- `text` 到 `vector` 为赋值转换，走类型输入函数。

## 构建

本目录是独立 Cargo 工作空间，不属于根工作空间。根 `.cargo/config.toml` 的 `build-std = ["std", "panic_abort"]` 会与 pgrx 要求的 `panic = "unwind"` 冲突，因此统一经 `./build.sh` 在仓库外的工作目录执行：

```bash
./build.sh test
./build.sh clippy
```

修改运算符矩阵时编辑 `tool/genMatrix.js`，执行 `./build.sh gen` 重新生成 Rust 分片和 SQL。

构建镜像时保留 `plugin/pgext/` 与 `core/int/` 的相对路径，并复制仓库根目录的 Cargo 清单和锁文件。执行 `./build.sh package` 生成扩展安装包。
