# anydb_expr

anydb'ning sof hisoblash skalyar ifoda yadrosi.

Ifodalar `ExprIr` yassi kesimiga kompilyatsiya qilinadi; xuddi shu IR nol ajratishli yagona qator baholash va `fearless_simd` asosidagi ustunli mikro-batch baholashni boshqaradi. Ichki funksiyalar ommaviy PostgreSQL 19 skalyarlari, kengaytirilgan butun sonlar va JSONB'ni qamrab oladi.

U parser, katalog yoki saqlash dvigateli bilan bog'liq emas va ma'lumotlar bazasi ulanishisiz oflayn rejimda ishlaydi.

## Foydalanish

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanta ifoda: 2 + 3, o'qishga yopiq segmentda to'g'ridan-to'g'ri joylashgan.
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

// Konstanta qisqartirish kompilyatsiya vaqtida yakunlanadi.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Yagona qator baholash: ustun qiymatlari baholash konteksti orqali taqdim etiladi.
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

// Ustunli baholash: xuddi shu IR mikro-batchni filtrlab, tanlov vektorini yangilaydi.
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

`examples/expr.rs` faylida to'liq misolni ko'ring.

## Xususiyatlar

Standart holatda hech qanday dialekt xususiyatlari yoqilmagan; faqat dialektga bog'liq bo'lmagan skalyar yadro va PostgreSQL semantikasi kompilyatsiya qilinadi.

- `pg`: PostgreSQL semantikasi va pushdown aniqlash.
- `mariadb`: MariaDB arifmetikasi, `ENUM`/`SET`, `YEAR`, vektorli matn konversiyasi, JSON va `MATCH AGAINST` moduli.
- `oracle`: Oracle'ga xos funksiyalar, jumladan `NVL`, `DECODE`, `TO_CHAR`, sana va muntazam ifoda tarmoqlari.

Har bir yuqori oqimli crate faqat o‘zi haqiqatan baholaydigan dialektlarni faollashtiradi; shu sababli Valkey va boshqaruv tekisligi yig‘ilmalari SQL dialekt ifodalarini kompilyatsiya qilmaydi.

## Interfeyslar

- `ExprIr`, `ExprId`, `ExprNode`: tugunlar va argumentlar ikkita alohida massivda saqlanadigan tekis ifodalar daraxti; u `'static const` konstantalari va kompilyatsiya vaqtidagi yig‘ishni qo‘llab-quvvatlaydi.
- `EvalCtx`, `eval_row`: qat‘iy yig‘ma ramkada iterativ ravishda bajariladigan bitta qatorli baholash; arifmetik amallar va taqqoslashlar hech qanday alokatsiyani bajarmaydi.
- `eval_batch`, `eval_batch_project`: ustunli mikro-tovarli baholash; filtrlash va `int4` arifmetik proyeksiyalar SIMD’dan foydalanadi, `SelVec`’ni yangilaydi hamda bitta qatorli baholash natijalariga mos natijalarni beradi.
- `can_cast`, `type_class`: kompilyatsiya vaqtidagi ko‘chirish matritsasi bo‘lib, yashirin, topshirish va oshkora ko‘chirishlarni ajratib ko‘rsatadi.
- `FuncId`, `FUNC_BY_NAME`: `phf` mukammal xeshlashdan foydalanadigan o‘rnatilgan funksiyalar reyestri.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV’da pastga yuborish semantikasini aniqlash; `ExprIr`’dagi umumiy qismiy ifodalar bo‘yicha memoizatsiya qilingan va murakkabligi `O(V + E)`.
- `SchemaHint`, `ColumnHint`: ustunlar va parametrlar uchun statik tur, `numeric` aniqlik hamda matn kollatsiyasi.

## O‘rnatilgan funksiyalar

- Matnlar: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; qismiy matn qidiruvi `memchr::memmem` asosida amalga oshiriladi.
- Regulyar ifodalar: faqat foydalanuvchi belgilagan regex operatorlari va `regexp_*` funksiyalari `regex` hamda `fancy-regex`’dan foydalanadi.
- Vaqt va UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, shuningdek, `uuidv4` va `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` va `?` operatorlariga mos funksiyalar; ular `sonic-rs` asosida ishlaydi.
- Matematika va xeshlash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` va boshqalar.
- Vektorlar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-yadro TiKV’ning `VectorFloat32`’iga mos keladi.
- Kengaytirilgan butun sonlar (`i8` dan `u128` gacha) uchun oshib ketish va nolga bo‘lishni tekshirish `anydb_int`’ga topshiriladi.

## TiKV’da pastga yuborish

- `ExactPushable`: semantikasi TiKV’nikiga to‘liq mos keladigan operatorlar; ular uch qiymatli mantiq, `IS NULL`, butun sonlar va qat‘iy uzunlikdagi binar taqqoslashlar, `vec_l2_norm` hamda `vec_dims`’ni o‘z ichiga oladi.
- `GuardPushable`: faqat ijro qatlami talab etilgan shartlarni isbotlagandan keyin itarish mumkin. Uzlukli sonlar operatorlari operandlar va natijalar chekli bo'lishini talab qiladi; butun sonlarga bo'lish nolga teng bo'lmagan bo'luvchini va oshib ketmaydigan bo'linmani talab qiladi; vektor masofasi operatorlari `f32` yig'indisining oshib ketmasligini talab qiladi; kosinus masofasi qo'shimcha ravishda nolga teng bo'lmagan vektorlarni talab qiladi; `numeric` 38 xonadan oshmaydigan aniqlikni talab qiladi.
- `LocalOnly`: TiKV bilan izchillikni saqlab bo'lmaydigan operatorlar, masalan, uzlukli sondan butun songa o'tkazish, cheksiz yoki >38 xonali `numeric` qiymatlar, regex `~`/`~*`, C bo'lmagan kollatsiyalar, `JSONB` va `INET`, shuningdek, `Int128`/`Uint128`/`Uuid` literallari hamda TiPB kompilyatori chiqara olmaydigan almashtirilmagan parametrlar.

## Semantika

- Uch qiymatli mantiq: `AND` va `OR` qisqa tutashuvli; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` va `NULLIF` PostgreSQL semantikasiga amal qiladi.
- Oshib ketish `22003`ni qaytaradi; nolga bo'lish `22012`ni qaytaradi.
- Tomonlama filtratsiya faqat natijasi `TRUE` bo'lgan qatorlarni saqlab qoladi; mavjud tanlov vektori bitma-bit kesishma orqali qayta ishlanadi.
