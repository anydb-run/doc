# 字符列的类型与长度

`varchar(n)` 的长度属于列定义。同一个字符串值可以写入不同长度的列，每次写入都按目标列检查。有长度上限的列和无长度上限的列使用相同的文本编码。

```sql
CREATE TABLE label (
  id u64 PRIMARY KEY,
  name varchar(255) NOT NULL,
  note varchar
);
```

`name` 最多存 255 个 Unicode 码点。`note` 没有声明长度上限。列目录用 `typmod` 记录长度，带上限的字符列存储字符数加 4，无上限时为 -1。`CharacterWidth` 负责校验、编码和解码，允许声明 1 至 10485760。

## 静态表声明

使用 `RelTable` 派生宏时，给字符串字段加列属性即可。

```rust
#[rel_col(varchar = 255)]
pub name: String,
#[rel_col(ty = "Varchar")]
pub note: Option<String>,
```

手写列定义时，使用 `ColSchema::new` 创建无修饰的列，使用 `ColSchema::varchar` 创建有长度限制的列。直接构造 `ColSchema` 要设置 `typmod`。从上一版切换时删除表级的 `varchar_li`。

```rust
use anydb_spi_type::{CharacterWidth, ColId, ColSchema};

const WIDTH: CharacterWidth = CharacterWidth::new(255).unwrap();
const NAME: ColSchema = ColSchema::varchar(ColId::new(1), "name", WIDTH, true);
```

## 写入规则

- SQL 赋值时，超出长度的部分全部为普通空格才可省略。超出的内容含其他字符时返回 `22001`。显式类型转换按转换规则截短。
- 静态表写入和带列定义的行编码都检查列宽。底层拒绝超长原值，避免在索引键已经构造后再改写内容。手写静态行编码时用 `RowBuilder::start_schema` 传入列定义。
- `varchar` 与 `text` 的值都使用 `Datum::Text`。读取时从列定义获取 SQL 类型和长度，行数据中不重复保存长度限制。

## 改变列宽

`varchar(n)[]` 将长度上限应用到每个非空元素，保留数组形状和空值。缩小列宽时，已有值超过上限会导致整条语句失败。若仅多出普通空格，普通列可裁剪后写回。

当裁剪需要同步修改键、索引或其他依赖对象时，当前实现返回 `0A000`。检查范围包括引用目标列的表达式索引、检查约束和生成列。只改变声明且所有值都能放下时无需裁剪。

## 验证

在仓库根目录运行相关测试。

```sh
./test.sh -p anydb_spi_type -p anydb_spi_rel
./test.sh --module rel -p anydb_rel_sys --test varchar
./test.sh --module db/pg -p anydb_pg_engine --test df1_38_dml_type_validation_test
```
