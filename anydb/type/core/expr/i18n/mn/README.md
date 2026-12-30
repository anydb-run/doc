# anydb_expr

anydb-ийн цэвэр тооцоололтой скаляр илэрхийллийн цөм.

Илэрхийллийг `ExprIr` хавтгай хэлхээ болгон компайллана; нэг завсрын төлөвлөгөө нь тэг хуваарилалттай нэг мөр тооцоолол болон `fearless_simd`-д суурилсан багцлан микро багц тооцооллыг хөтлөнө. Дотоод функцүүд нь түгээмэл PostgreSQL 19 скаляр, өргөтгөсөн бүхэл тоо, JSONB-ийг хамарна.

Үү нь parser, каталог эсвэл хадгалах хөдөлгүүрээс хамаардаггүй бөгөөд өгөгдлийн сан холбоогүйгээр офлайн ажиллана.

## Хэрэглээ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Тогтмол илэрхийлэл: 2 + 3, унших л болох хэсэгт шууд байрлана.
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

// Тогтмол хураалт компайллын үед явагдана.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Нэг мөрөн үнэлгээ: баганын утгуудыг үнэлгээний контекст өгнө.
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

// Багцлан тооцоолол: нэг завсрын төлөвлөгөө микро багцдыг шүүж, сонголтын векторыг шинэчилнэ.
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

Бүрэн жишээг `examples/expr.rs`-д харна уу.

## Онцлогүүд

Анхдагчаар ямар ч диалектын онцлогийг идэвхжүүлэхгүй; зөвхөн диалектаас үл хамаарах скаляр цөмүүд болон PostgreSQL-ийн семантикийг компайллана.

- `pg`: PostgreSQL-ийн семантик болон доошлуулалтын дүгнэлт.
- `mariadb`: MariaDB-ийн арифметик, `ENUM`/`SET`, `YEAR`, вектор-текст хөрвүүлэлт, JSON болон `MATCH AGAINST` модуль.
- `oracle`: Oracle-д зориулсан функцүүд; `NVL`, `DECODE`, `TO_CHAR`, огноо болон регуляр илэрхийллийн салааг багтаасан.

Дээд талын crate бүр бодитоор тооцоолох диалектаа л идэвхжүүлнэ; иймээс Valkey болон хяналтын тавцангийн бүтээгдэхүүн SQL диалектын илэрхийллийг компайллахгүй.

## Интерфейсүүд

- `ExprIr`, `ExprId`, `ExprNode`: хавтгай илэрхийллийн мод; модон болон параметрүүд нь хоёр тусдаа хэлхээнд хадгалагддаг; `'static const` тогтмол болон компайллын үеийн хураалтыг дэмждэг.
- `EvalCtx`, `eval_row`: тогтмол стекийн хүрээнд давтан гүйцэтгэгддэг нэг мөр тооцоолол; арифметик болон харьцуулалтын үйлдэл хуваарилалт хийхгүй.
- `eval_batch`, `eval_batch_project`: багцлан микро багц тооцоолол; шүүлт болон `int4` арифметик проекцонд SIMD ашиглан `SelVec`-ийг шинэчилж, нэг мөр тооцоолотой нийцсэн үр дүн гаргана.
- `can_cast`, `type_class`: нууц, тодорхойлолтын болон ил хөрвөлтийг ялгахад зориулсан компайллын үеийн хөрвөлтийн матриц.
- `FuncId`, `FUNC_BY_NAME`: `phf` төгс хэш ашигласан дотоод функцийн бүртгэлийн сан.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-ийн доошлуулалтын семантикийг дүгнэх чиглэгчид; `ExprIr`-ийн нийтлэг дэд илэрхийлэлд хайрцаглан санаж, төвөгтэй байдал нь `O(V + E)`.
- `SchemaHint`, `ColumnHint`: багц болон параметрийн статик төрөл, `numeric` нарийвчлал, текстийн эрэмбэлэх дүрэм.

## Суурь функцууд

- Текст: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; дэд тэмдэгтийн хайлтыг `memchr::memmem` дэмжинэ.
- Регуляр илэрхийлэл: зөвхөн хэрэглэгчийн тодорхойлсон regex оператор болон `regexp_*` функцүүд `regex` ба `fancy-regex` ашиглана.
- Цаг хугацаа болон UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, мөн `uuidv4` ба `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` операторуудтай харгалзах функцүүд; `sonic-rs` дэмжинэ.
- Математик болон хэш: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` зэрэг.
- Вектор: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микро цөм нь TiKV-ийн `VectorFloat32`-тай нийцнэ.
- Өргөтгөсөн бүхэл тооны (`i8`-аас `u128` хүртэл) хэтэрсэн утга болон тэгээр хуваах шалгалтыг `anydb_int`-д даатгана.

## TiKV pushdown

- `ExactPushable`: TiKV-тэй семантикийн хувьд бүрэн эквивалент операторууд; гурвалын логик, `IS NULL`, бүхэл тоо болон тогтмол урттай хоёртын харьцуулалт, `vec_l2_norm`, `vec_dims`-ийг хамарна.
- `GuardPushable`: зөвхөн гүйцэтгэх түвшинд шаардлагатай нөхцөлүүд биелснийг нотолсны дараа л доошлуулна. Хөвөгч цэгийн операторууд нь операнд болон үр дүн хоёулаа хязгаарлагдмал утгатай байхыг шаардна; бүхэл тооны хуваалт нь хуваагч тэгээс ялгаатай, хариу нь хэтэрсэн бус байхыг шаардна; векторын зайн операторууд нь `f32` нийлбэр хэтэрч болохгүйг шаардна; косинусын зай нь мөн вектор тэгээс ялгаатай байхыг шаардна; `numeric` нь нарийвчлал 38 ороноос хэтрэхгүйг шаардна.
- `LocalOnly`: TiKV-тэй семантикийн хувьд нийцэж чадахгүй операторууд, жишээ нь хөвөгч цэгийг бүхэл тоонд хөрвүүлэх, хязгааргүй эсвэл 38 ороноос хэтэрсэн `numeric` утга, регуляр илэрхийллийн `~`/`~*`, C-ээс өөр эрэмбэлэх дүрэм, `JSONB` болон `INET`, мөн TiPB компайлер үүсгэж чадахгүй `Int128`/`Uint128`/`Uuid` литерал болон орлуулалгүй параметрүүд.

## Утга зүй

- Гурвалын логик: `AND` болон `OR` богино холбоотой тооцооллыг дэмжинэ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` нь PostgreSQL-ийн семантикийг дагана.
- Хэтэрсэн утга нь `22003` буцаана; тэгээр хуваах нь `22012` буцаана.
- Багц шүүлт нь зөвхөн үр дүн нь `TRUE` байгаа мөрнүүдийг л үлдэнэ; урьдчилсан сонголтын вектортой битээр AND хийхнэ.
