# anydb_expr

anydb ning sof hisoblash skalyar ifoda yadrosi.

Ifodalar tekis `ExprIr` kesimalariga kompilyatsiya qilinadi; bir xil IR bir vaqtning o'zida nol ajratishli bir qatorli hisoblashni hamda `fearless_simd` asosidagi ustunli mikro-batch hisoblashni boshqaradi. Ichki funksiyalar PostgreSQL 19 ning keng qo'llaniladigan skalyar funksiyalari, kengaytirilgan butun sonlar va JSONB ni qamrab oladi.

Tahlilchi, katalog va saqlash mexanizmlariga bog'liq emas; ma'lumotlar bazasi ulanishisiz oflayn rejimda ishlash mumkin.

## Ishlatish

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanta ifoda: 2 + 3, bevosita faqat o'qiladigan segmentda joylashadi.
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

// Konstanta qisqartirish kompilyatsiya bosqichida yakunlanadi.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Bir q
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

// Ustun asosida hisoblash: bir xil IR mikro-bataremalarni filtrlash va tanlov vektorini yangilash.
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

To'liq namuna `examples/expr.rs` da ko'rsatilgan.

## Xususiyatlar

Standart holatda hech qanday diyalekt xususiyati yoqilmaydi, faqat diyalektdan mustaqil skalyar yadro va PostgreSQL semantikasi kompilyatsiya qilinadi.

- `pg`: PostgreSQL semantikasi va pushdown qarori.
- `mariadb`: MariaDB arifmetikasi, `ENUM`/`SET`, `YEAR`, vektor-matn konversiyasi, JSON va `MATCH AGAINST` modullari.
- `oracle`: Oracle'ga xos funksiyyalar, jumladan `NVL`, `DECODE`, `TO_CHAR`, sana va regex tarmoqlari.

Har bir yuqori darajadagi crate faqat o'z haqiqiy hisoblashlarida ishlatiladigan diyalekti yoqadi, shuning uchun Valkey va boshqaruv qismi build qilishda SQL diyalekt ifodalar kompilyatsiya qilinmaydi.

## Interfeys

- `ExprIr`, `ExprId`, `ExprNode`: tekis ifoda daraxti, tugunlar va parametrlar ikki alohida slice'da saqlanadi, `'static const` doimiy qiymatlar va kompilyatsiya davridagi bukilishni qo'llab-quvvatlaydi.
- `EvalCtx`, `eval_row`: yagona qator baholash, o'zgaruvchisiz stek kadrasi bilan iterativ ijro etish, arifmetika va solishtirish ajratma ajratmaydi.
- `eval_batch`, `eval_batch_project`: ustunli mikrobatch baholash, filtratsiya va `int4` arifmetik proeksiya SIMD orqali amalga oshiriladi, `SelVec` yangilanadi, natija yagona qator baholash bilan mos keladi.
- `can_cast`, `type_class`: kompilyatsiya davridagi konversiya matritsasi, implisit, atama va eksplisitni ajratadi.
- `FuncId`, `FUNC_BY_NAME`: `phf` mukammal sochilish asosidagi ichki funksiyalar ro'yxati.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown semantika aniqlash, `ExprIr` umumiy ifoda fragmentlari bo'yicha memorizatsiya, murakkablik `O(V + E)`.
- `SchemaHint`, `ColumnHint`: ustunlar va parametrlarning statik turlari, `numeric` aniqligi va matn tartiblash qoidalari.

## Ichki funksiyalar

- Matn: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`, qismmatn qidiruvi `memchr::memmem` asosida.
- Regulyar ifodalar: faqat foydalanuvchi regulyar ifoda operatorlari va `regexp_*` funksiyalar `regex` va `fancy-regex` dan foydalanadi.
- Vaqt va UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, shuningdek `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` mos tushadigan funksiyalar, `sonic-rs` asosida.
- Matematika va hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` va boshqalar.
- Vektorlar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`, mikroyadro TiKV `VectorFloat32` bilan mos.
- Kengaytirilgan butun son `i8` dan `u128` gacha toshib ketish va nolga bo'lish tekshiruvi `anydb_int` ga havola qilinadi.

## TiKV pushdown

- `ExactPushable`: uch qiymatli mantiq, `IS NULL`, butun son va o'lchami berilgan ikkinli solishtirish, `vec_l2_norm` va `vec_dims` kabi semantikasi to'liq ekvivalent operatorlar.
- `GuardPushable`: bajarish qatlamida shart isboti talab qilinadi, shundan so'ng pushdown mumkin. Float operatorlari operandlar va natijaning chekli bo'lishini talab qiladi; butun son bo'lishda bo'luvchi nol bo'lmasligi va natija toshib ketmasligi talab qilinadi; vektor masofasi `f32` to'plash toshib ketmasligini talab qiladi; kosinus masofasi nolga teng bo'lmasligini talab qiladi; `numeric` aniqligi 38 dan oshmashligi talab qilinadi.
- `LocalOnly`: floatdan butun songa o'tkazish, chegarasiz yoki 38 bitdan oshgan `numeric`, regulyar ifoda `~`/`~*`, C tartiblanish qoidasidan boshqasi, `JSONB` va `INET` kabi TiKV bilan mosligi saqlanmaydigan operatorlar, shuningdek TiPB kompilyatori amalga oshira olmaydigan `Int128`/`Uint128`/`Uuid` literal va almashtirilmagan parametrlar.

## Semantika

- Uch qiymatli mantiq: `AND`, `OR` qisqa yo'l; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL bilan mos.
- Toshib ketish `22003` qaytaradi, nolga bo'lish `22012` qaytaradi.
- Batch filtratsiya faqat natijasi `TRUE` bo'lgan qatorlarni saqlaydi, mavjud tanlov vektorlari bitma-bit kesishma olinadi.
