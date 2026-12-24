# anydb_fts

多个协议共用同一套分片倒排索引。写入时追加变更，查询时合并已压缩的分片和未压缩的变更，后台按页整理。计算节点只需持有索引键空间和分词配置。

## 查询示例

在仓库根目录执行 `cargo run -p anydb_fts --example posting`。示例匹配同时含有单词 `rust` 和以 `dat` 开头的词元的文档，并打印前缀查询读取的两个键范围。

```rust
use std::{
  error::Error,
  io::{Write, stdout},
};

use anydb_base::IndexId;
use anydb_fts::{gin::ShardedGin, key::GinConfig};
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

fn main() -> Result<(), Box<dyn Error>> {
  let gin = ShardedGin::new(GinConfig::new(1024, IndexId::new(7)))?;
  let query = TsQuery::lexeme("rust") & TsQuery::prefix("dat");
  let vector = TsVector::from_text("Rust database", TsConfig::Simple);
  assert!(query.matches(&vector));

  let key = gin.key();
  let mut out = stdout().lock();
  writeln!(out, "{:?}", key.chunk_prefix_span("dat"))?;
  writeln!(out, "{:?}", key.delta_prefix_span("dat"))?;
  Ok(())
}
```

已有事务可用 `store::KvGinStore::new(&mut txn)` 接入索引。`ShardedGin::search` 按文档编号升序返回结果。`search_handle_li` 只为最终命中的文档读取主键句柄。短语和带权查询先筛选候选文档，再按页读取词元位置和权重进行核对。

## 多词求交

同一分片覆盖连续的 65536 个文档编号。精确词元求交时，先读取首个词元的分片，再按页批量读取其余词元仍可能命中的分片。若交集已空，跳过当前合取中剩余的前缀和排除条件，外层的其他分支照常执行。

稀疏分片可用 [Elias–Fano 编码](https://crates.io/crates/eliasfano)。读取时校验完整载荷和偏移上界，直接在借用的字节上求交。候选很少时跳到下一个可能命中的偏移，数量相近时按顺序合并。候选更多时遍历倒排项并查询候选位图。其他分片使用 [Roaring 位图](https://crates.io/crates/roaring)。

## 前缀与增量

压缩分片和增量记录各按键顺序扫描一次。两边用带分隔符的转义词元对齐，只保留当前词元的增量和各自的读取页。一个词元的删除记录不会抹去另一个词元对同一文档的命中。

`insert_text` 按索引配置分词，`insert` 接收已生成的 `TsVector`。`delete_at` 写入删除记录。相同文档偏移按代次应用变更，最新一次操作生效。`compact_page_li` 只合并已结束的代次。扫描到范围末尾时仍可能存在活跃代次的变更。

## 存储接口

自定义存储实现 `store::GinStore`。范围扫描按键升序返回。批量读取按输入顺序逐项返回，缺失项保留 `None`。数量不一致会报错，避免将后续结果关联到错误的分片。

`key::GinConfig` 指定物理表和索引编号。非 SQL 引擎可用 `ShardedGin::with_prefix` 指定自己的逻辑键前缀。词元中的零字节和分隔符使用转义编码，损坏的词元、分片或增量记录会中止本次读取。
