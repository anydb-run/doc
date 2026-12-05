# anydb_fory

纯 Rust 实现的 Apache Fory Xlang 编解码器，运行时零 `fory` 依赖。

它直接衔接 `anydb_base::Datum` 与 `RowSlice`，面向数据库行存储提供三项能力：表级 `TypeDef` 共享，行内不再重复字段名；按 Tag ID 裁剪列，未选中的值只按线类型跳过，不分配字段；超过 80KB 的值自动分片，并在压缩确有收益时启用带 CRC32 的 LZ4 帧。

自描述帧与官方 Apache Fory 客户端逐字节互通，`codec/fory/tests/` 用官方 crate 做双向交叉验证。

## 使用

```rust
use anydb_base::{ColId, Datum, RowSlice};
use anydb_fory::{
  FieldDef, ForyType, Frame, Projection, SplitHelper, TableCodec, TypeCatalog, TypeDef,
  decode_payload, encode_payload, encode_shared,
};

fn field(tag: u32, name: &str, ty: ForyType, nullable: bool) -> FieldDef {
  FieldDef::new(ColId::new(tag), name, ty, nullable).expect("合法字段")
}

fn row_by_tag<'a>(schema: &TypeDef, value_li: &[(u32, Datum<'a>)]) -> RowSlice<'a> {
  let mut row = RowSlice::new();
  for field in &schema.field_li {
    let tag = field.tag_id().expect("表字段使用 Tag ID");
    // 行值按 TypeDef 的规范顺序排列，未给出的字段先填 NULL。
    let datum = value_li
      .iter()
      .find(|(item, _)| *item == tag)
      .map_or(Datum::Null, |(_, datum)| *datum);
    row.push(datum);
  }
  row
}

fn main() {
  let schema = TypeDef::new(
    1,
    "User",
    vec![
      field(0, "id", ForyType::I64, false),
      field(1, "name", ForyType::Text, false),
      field(2, "rank", ForyType::I32, true),
    ],
  )
  .expect("合法模式");
  let catalog = TypeCatalog::new();
  let row = row_by_tag(
    &schema,
    &[
      (0, Datum::Int8(7)),
      (1, Datum::Text("Alice")),
      (2, Datum::Int4(3)),
    ],
  );

  // 自描述帧：首次出现时内联完整 TypeDef，可与官方 Fory 互通。
  let payload = encode_payload(&row, &schema, &catalog).expect("编码自描述帧");
  let tag_li = [ColId::new(1), ColId::new(0)];
  let mut numeric_li = Vec::new();
  let projected = decode_payload(
    &payload,
    &schema,
    Projection::TagList(&tag_li),
    Datum::Null,
    &mut numeric_li,
  )
  .expect("按列裁剪解码");
  assert_eq!(projected.get(0), Some(Datum::Text("Alice")));
  assert_eq!(projected.get(1), Some(Datum::Int8(7)));

  // 表行模式：TypeDef 已由目录共享，行内只写数据体。
  let shared = encode_shared(&row, &schema, &catalog).expect("编码共享行");
  let mut shared_numeric_li = Vec::new();
  let decoded = TableCodec::new(&schema, &catalog)
    .decode(&shared, Projection::All, Datum::Null, &mut shared_numeric_li)
    .expect("解码共享行");
  assert_eq!(decoded.get(0), Some(Datum::Int8(7)));
  assert_eq!(decoded.get(1), Some(Datum::Int4(3)));
  assert_eq!(decoded.get(2), Some(Datum::Text("Alice")));

  // 大值自动选择压缩帧，再按 80KB 阈值切分为有序分片。
  let framed = Frame::pack_adaptive(&payload).expect("压缩帧");
  let part_li = SplitHelper::split(b"user/7", &framed).expect("切分");
  let joined = SplitHelper::join(part_li).expect("重组");
  assert_eq!(joined.value, framed);
}
```

完整示例见 [examples/row_codec.rs](https://atomgit.com/anydb/anydb/blob/main/codec/fory/examples/row_codec.rs)。

## 自描述编码

`ForyEncode`、`ForyDecode`、`ForyTypeDef` 供代码生成的模型直接实现，无需过程宏。`ForyTypeDef::type_def` 返回 `Result<TypeDef>`，生成代码不再用 `expect` 吞掉模式错误。

- `EncodeContext::write_root` 写出头字节、引用标记与内联 `TypeDef`，随后写结构体数据。
- `DecodeContext::read_root` 读取同一帧；嵌套结构用 `read_struct_field`，可选结构用 `read_opt_struct_field`。
- `encode_payload` / `decode_payload` 面向动态 `RowSlice`，不需要编译期模型。

集合按官方 LIST/MAP 头写出：结构体元素只内联一次 TypeDef，可空元素带 `HAS_NULL` 标记，Map 的值可为结构体或 `Option`。

标量、`Option`、`Vec`、`BTreeMap`、`ihash::HashMap`、`uuid::Uuid`、`jiff::Timestamp`、`PgNumeric` 与 `sonic_rs::Value` 均已实现这三个 trait。`PgNumeric` 的 `NaN` 与正负无穷使用官方范围外的 scale 标记，有限值保持与官方 `DECIMAL` 相同的字节。

`Timestamp` 按 Xlang 的无符号纳秒约定编码：1970 年以前的瞬时借位一秒，写出的纳秒始终落在 `0..1_000_000_000`。

## 表行模式

`TypeDef` 由 `FieldDef` 组成，字段用 `ColId` 作为 Tag ID，构造时按 Fory 的跨语言顺序排序：非空原生标量、可空原生标量、其余字段按 Tag ID。

`TypeCatalog` 以 `(table_id, schema_ver)` 保存模式版本，并通过类型 ID 保存嵌套结构；`codec` 返回绑定该版本的 `TableCodec`。`encode_shared` / `decode_shared` 写出的行只包含数据体，字段顺序与空值标记由共享模式确定。

解码支持四种演进：

- 请求 `Projection::TagList` 或 `Projection::Mask` 时只读取选中列，其余列按线类型跳过。
- 本地缺少的字段用 `DecodeSpec::missing` 回填。
- 已删除的 Tag ID 静默跳过，不进入结果行。
- 远端位宽窄于本地时按数值读入并拓宽到本地 `Datum` 变体。

嵌套结构、`List`、`Map` 在行内以原始 Fory 数据体的 `Datum::Bytea` 暴露；需要展开时用对应 `ForyDecode` 模型读取。

## 兼容范围

- 自描述帧覆盖数值类型 ID 注册的 compatible struct、enum、List、Map、`DECIMAL`、`TIMESTAMP` 与 `BINARY`。
- 字符串按 UTF-8 编解码；UTF-16、非 ASCII Latin-1、压缩元数据与引用跟踪不在运行时路径内。
- `PgNumeric` 的 `NaN` 与正负无穷使用扩展 scale，只在本实现之间往返。

## 分片与压缩

- `SplitHelper::split`：值不超过 `SPLIT_RECORD_SIZE`（80KB）时写入 `tuple_int(0)`；超过时按块写入 `tuple_int(1)`、`tuple_int(2)`……，键保持字典序。
- `SplitHelper::join` / `SplitJoiner`：按后缀重组，拒绝重复、缺块和混用布局；版本记录位于 `tuple_int(-1)`。
- `Frame::pack_adaptive`：小于 `COMPRESS_MIN` 的值原样返回；更大值仅在 LZ4 压缩体小于原值时加帧。
- `Frame::unpack`：校验魔数、版本、原始长度与 CRC32，未加帧的输入直接借用；解压后的大小默认上限为 `FRAME_RAW_MAX`（64 MiB），确需更大负载时用 `Frame::unpack_with_max` 显式放宽。
