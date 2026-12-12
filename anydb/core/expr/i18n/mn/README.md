# anydb_expr

anydb-ийн цэвэр тооцоололтын скаляр илэрхийллийн цөм.

Илэрхийллийг `ExprIr` хавтгай хайрцаг болгон компайллана; нэг ижил IR нь тэг хуваарилалттай нэг мөрний тооцооллоо болон `fearless_simd`-д суурилсан багцлагдсан микро-багцын тооцооллыг хоёуланг нь хөдөлгөнө. Дотоод функцүүд PostgreSQL 19-ийн түгээмэл скаляр функц, өргөтгөсөн бүхэл тоо болон JSONB-ийг хамарна.

Парсер, каталог болон хадгалалтын хөдөлгүүрээс хамаарахгүй, өгөгдлийн сангийн холболтоос салсан бөгөөд офлайн горимд ажиллах боломжтой.

## Хэрэглээ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Тогтмол илэрхийлэл: 2 + 3, шууд зөвхөн унших сегментэд байрлана.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// Тогтмол нэгтгэлт компиляцийн үед дуустай.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Нэг мөрөөр үнэлэх: баганын утгыг үнэлэх контекст хангана.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// Баганаар үнэлэх: нэг IR-ээр микро-пичийг шүүж, сонголтын векторыг шинэчилнэ.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

Бүрэн жишээг `examples/expr.rs`-д үзнэ үү.

## Онцлогууд

Тогтолцоогоор ямар ч диалектын онцлог идэвхжүүлэхгүй, зөвхөн диалектээс үл хамаарах скаляр цөм болон PostgreSQL-ийн семантикийг компиляцлах.

- `pg`: PostgreSQL-ийн семантик болон доошлуулах шийдэгдэл.
- `mariadb`: MariaDB-ийн арифметик, `ENUM`/`SET`, `YEAR`, вектор-текст хувиргалт, JSON болон `MATCH AGAINST` модулиуд.
- `oracle`: Oracle-д зориулсан функцууд, `NVL`, `DECODE`, `TO_CHAR`, огноо болон регуляр илэрхийллийн салбаруудыг агуулна.

Дээд давхаргын crate бүр зөвхөн өөрөө үнэлдэг диалектаа идэвхжүүлэх тул Valkey болон хяналтын талбайн компиляц SQL диалектын илэрхийллийг компиляцлахгүй.

## Интерфейс

- `ExprIr`, `ExprId`, `ExprNode`: хавтгай илэрхийллийн мод, зангилаа болон параметрийг хоёр слайс дахь тусдаа хадгалж, `'static const` тогтмол болон компиляцийн үеийн нэгтгэлтийг дэмжинэ.
- `EvalCtx`, `eval_row`: нэг мөрөөр үнэлэх, тогтмол стек-ийн хүрээгээр итерацийн аргаар гүйцэтгэж, арифметик болон харьцуулалт зай хуваарилахгүй.
- `eval_batch`, `eval_batch_project`: баганаар микро-пич үнэлэх, шүүлт болон `int4` арифметик проекцыг SIMD-ээр гүйцэтгэж, `SelVec`-ийг шинэчилнэ, үр дүн нь нэг мөрөөр үнэлэхтэй ижил.
- `can_cast`, `type_class`: компиляцийн үеийн хувиргалтын матриц, далд, тогтоол болон ил хувиргалтыг ялгана.
- `FuncId`, `FUNC_BY_NAME`: `phf` төгс хаштай уурт функцуудийн бүртгэл.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-ийн доошлуулах семантикийг тодорхойлох, `ExprIr` нийтлэг дэд илэрхийлээр меморизаци хийх, төвөгшилэл `O(V + E)`.
- `SchemaHint`, `ColumnHint`: багана болон параметрийн статик төрөл, `numeric` нарийвчлал болон текстийн эрэмбэлэх дүрэм.

## Уурт функцууд

- Тэмдэгтийн хувь: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; дэд тэмдэгтийн хайлт `memchr::memmem`-д тулгуурлана.
- Регуляр илэрхийлэл: зөвхөн хэрэглэгчийн регуляр оператор болон `regexp_*` функцууд `regex` болон `fancy-regex` ашиглана.
- Цаг хугацаа болон UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, мөн `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` тэмдэгтүүдэд харгалзах функцууд, `sonic-rs`-д тулгуурлана.
- Математик болон хаш: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` гэх мэт.
- Вектор: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микроцөм TiKV `VectorFloat32`-тай нийцнэ.
- Өргөтгөсөн бүхэл тоо `i8`-аас `u128` хүртэлх хэтэрсэн болон тэгээр хуваах шалгалтыг `anydb_int`-д даатгана.

## TiKV-д доошлуулах

- `ExactPushable`: гурван утгат логик, `IS NULL`, бүхэл тоо болон тогтмол уртын хоёртын харьцуулалт, `vec_l2_norm` болон `vec_dims` зэрэг семантикийн хувьд бүрэн эквивалент операторууд.
- `GuardPushable`: гүйцэтгэх давхаргаас нөхцөлийг баталсны дараа л доошлуулах боломжтой. Хувьсах цэгний операторууд аргумент болон үр дүн нь хязгаартай байхыг шаардана; бүхэл тооны хуваалт хуваагч тэг биш, үр дүн хэтэрч болохгүй; векторын зай `f32` нийлбэрлэлт хэтэрч болохгүй; косинусын зай тэг биш векторыг шаардана; `numeric` нарийвчлал 38-аас хэтрэхгүй байх ёстой.
- `LocalOnly`: хувьсах цэгийг бүхэл тоонд хувиргах, хязгааргүй эсвэл 38-аас их оронтой `numeric`, регуляр илэрхийлэл `~`/`~*`, C-ээс өөр эрэмбэлэх дүрэм, `JSONB` болон `INET` зэрэг TiKV-тэй нийцүүлэх боломжгүй операторууд; мөн TiPB компилятор хэрэгжүүлж чадахгүй `Int128`/`Uint128`/`Uuid` литералууд болон орлуулалгүй параметрүүд.

## Семантик

- Гурван утгат логик: `AND`, `OR` богино холболт; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL-тэй ижил.
- Хэтэрсэн тохиолдолд `22003`, тэгээр хуваасан тохиолдолд `22012` буцаана.
- Пичийн шүүлт зөвхөн үр дүн нь `TRUE` байгаа мөрүүдийг үлдээж, угаасан сонголтын векторыг битээр огтлолцуулна.
