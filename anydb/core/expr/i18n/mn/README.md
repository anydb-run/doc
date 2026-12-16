# anydb_expr

anydb-ийн цэвэр тооцоололтой скаляр илэрхийллийн цөм.

Илэрхийллүүдийг `ExprIr`-ийн хавтгай цуваа болгон компайллана; ижил IR нь тэг зай авдаг нэг мөрөн үнэлгээ болон `fearless_simd`-д суурилсан баганадсан микро-пакет үнэлгээг хоёуланг нь хөтөлдөг. Суурь функцүүд нь PostgreSQL 19-ийн түгээмэл скалярууд, өргөтгөсөн бүхэл тоонууд болон JSONB-ийг хамарна.

Тэр нь парсер, каталог эсвэл хадгалах хөдөлгүүрээс хамааралгүй бөгөөд өгөгдлийн сан холболтгүйгээр офлайн горимд ажиллаж чадна.

## Хэрэглээ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Тогтмол илэрхийлэл: 2 + 3, уншихад зориулсан сегментэд шууд хадгалагдана.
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

// Тогтмолуудыг нэгтгэх ажиллагаа компайллын үед дуусна.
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

// Баганадсан үнэлгээ: ижил IR нь микро-пакетыг шүүж, сонголтын векторыг шинэчилнэ.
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

Бүрэн жишээг `examples/expr.rs`-ээс үзнэ үү.

## Онцлогүүд

Анхнаар ямар ч диалектийн онцлог идэвхжээгүй; зөвхөн диалектээс үл хамаарах скаляр цөм болон PostgreSQL-ийн семантик компайллагдана.

- `pg`: PostgreSQL-ийн семантик болон буцаан шахалтын шийдвэрлэлт.
- `mariadb`: MariaDB-ийн арифметик, `ENUM`/`SET`, `YEAR`, вектор текстийн хөрвөлт, JSON болон `MATCH AGAINST` модуль.
- `oracle`: Oracle-д тусгай функцүүд, түүнчлэн `NVL`, `DECODE`, `TO_CHAR`, огноо болон регуляр илэрхийллийн салаанууд.

Дээд зиндааны бүрэлдэхүүн хэсэг бүр үнэн хэрэгтэйгээр үнэлдэг диалектүүдийг л идэвхжүүлдэг; иймээс Valkey болон хяналтын тавцангийн барилгууд SQL диалектийн илэрхийлэлүүдийг компайл хийдэггүй.

## Интерфейсүүд

- `ExprIr`, `ExprId`, `ExprNode`: зангилаа болон аргументуудыг хоёр тусдаа цуваанд хадгалдаг хавтгай илэрхийллийн мод; `'static const` константууд болон компайл үеийн хураах үйлдлийг дэмждэг.
- `EvalCtx`, `eval_row`: тогтмол стекний хүрээнд итератив байдлаар гүйцэтгэгддэг нэг мөрөн үнэлгээ; арифметик болон харьцуулалтын үйлдлүүд ямар ч аллокац хийдэггүй.
- `eval_batch`, `eval_batch_project`: баганадсан микро-багцын үнэлгээ; шүүлт болон `int4` арифметикийн проекцууд SIMD ашиглан `SelVec`-ийг шинэчилж, нэг мөрөн үнэлгээтэй нийцтэй үр дүн гаргадаг.
- `can_cast`, `type_class`: далд, тодорхойлолтын болон ил тод хувиргалтыг ялгадаг компайл үеийн хувиргалтын матриц.
- `FuncId`, `FUNC_BY_NAME`: `phf` төгс хэшлэгийг ашигладаг суурь функцийн бүртгэл.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-ийн pushdown семантикийг тодорхойлох систем; `ExprIr` дэх нийтлэг дэд илэрхийлэлүүдээр мнемчлэгдсэн бөгөөд `O(V + E)` төвөгтэй.
- `SchemaHint`, `ColumnHint`: багана болон параметрүүдийн статик төрөл, `numeric` нарийвчлал, мөн текстийн коллейшн.

## Суурь функцууд

- Строки: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; дэд строкийн хайлт `memchr::memmem`-ээр хэрэгжинэ.
- Регуляр илэрхийлэлүүд: зөвхөн хэрэглэгчийн тодорхойлсон regex операторууд болон `regexp_*` функцууд `regex` болон `fancy-regex` ашиглана.
- Цаг хугацаа болон UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, мөн `uuidv4` болон `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` операторуудтай харгалзах функцууд; `sonic-rs`-ээр хэрэгжинэ.
- Математик болон хэшлэлт: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` болон бусад.
- Векторууд: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микро-ядро нь TiKV-ийн `VectorFloat32`-тай нийцтэй.
- Өргөтгөсөн бүхэл тоонуудын (`i8`-аас `u128` хүртэл) хэтэрсэн утга болон тэгээр хуваах алдааны шалгалтыг `anydb_int`-д шилжүүлнэ.

## TiKV pushdown

- `ExactPushable`: семантик нь TiKV-тэй бүрэн адил операторууд; гурван утгат логик, `IS NULL`, бүхэл тоо болон тогтмол урттай бинарын харьцуулалт, `vec_l2_norm`, `vec_dims`-ийг багтаана.
- `GuardPushable`: гүйцэтгэлийн давхарга шаардлагатай нөхцөлүүдийг баталсны дараа л түлхэж болно. Бодит тооны операторууд операндууд болон үр дүн нь төгсгөлөг байхыг шаарддаг; бүхэл тооны хуваалтад хуваагч нь тэгээс ялгаатай, хараахан хэтрээгүй хараах тоо байх ёстой; векторын зайн операторууд `f32` нийлбэр хэтрэхгүй байхыг шаарддаг; косинусын зай нь түүнчлэн тэгээс ялгаатай векторуудыг шаарддаг; `numeric` нь 38 оронгоос хэтрэхгүй нарийвчлалтай байхыг шаарддаг.
- `LocalOnly`: TiKV-тэй нийцэлтэй байдал хадгалах боломжгүй операторууд, тухайлбал бодит тооноос бүхэл тоонд хувилах үйлдэл, хязгааргүй эсвэл 38 ороноос их `numeric` утгууд, regex-ийн `~`/`~*`, C-ээс өөр collation-ууд, `JSONB` болон `INET`, мөн TiPB компилятор гаргаж чадахгүй `Int128`/`Uint128`/`Uuid` литералууд болон орлуулалгүй үлдсэн параметрүүд.

## Утга зүй

- Гурван утгат логик: `AND` болон `OR` богино холбоотой; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` болон `NULLIF` нь PostgreSQL-ийн утга зүйг дагана.
- Хэтрэлт нь `22003` буцаана; тэгээр хуваах нь `22012` буцаана.
- Багц шүүлт нь зөвхөн үр дүн нь `TRUE` байх мөрүүдийг хадгална; одоо байгаа сонголтын вектортой битээр огтлолцоно.
