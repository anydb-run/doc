# anydb_expr

anydb'ning sof hisoblash skalyar ifoda yadrosi.

Ифода `ExprIr` шаклидаги яassi слайсга компиляция қилинади; шу ортақи ифода ҳам нол ажратилишга эга бир қаторли баҳолашни, ҳам `fearless_simd` асосидаги устунали микро-партияли баҳолашни бошқаради. Ўрнатилган функциялар кенг тарқалган PostgreSQL 19 скалярлари, кенгайтирилган бутун сонлар ва JSONB’ни қамраб олади.

У парсер, каталог ёки сақлаш движокларига боғлиқ эмас ва маълумотлар базасига уланишсиз офлайн ишлай олади.

## Қўлланилиши

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Доимий ифода: 2 + 3, тўғридан-тўғри фақат ўқиладиган сегментда сақланади.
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

// Доимийларни қисқартириш компиляция вақтида бажарилади.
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

// Устунали баҳолаш: шу ортақи ифода микро-партияларни филтрлайди ва танлов векторини янгилайди.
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

Тўлиқ мисол учун `examples/expr.rs` файлига қаранг.

## Xususiyatlar

Демак, ҳеч қандай диалект хусусияти ёқилмайди; фақат диалектга боғлиқ бўлмаган скаляр ядролар ва PostgreSQL семантикаси компиляция қилинади.

- `pg`: PostgreSQL семантикаси ва пушдаун қилиш мумкинлигини аниқлаш.
- `mariadb`: MariaDB арифметикаси, `ENUM`/`SET`, `YEAR`, векторли матн конвертацияси, JSON ва `MATCH AGAINST` модули.
- `oracle`: Oracle’га хос функциялар, жумладан `NVL`, `DECODE`, `TO_CHAR`, сана ва регуляр ифода тармоқлари.

Ҳар бир юқори оқимли crate фақат ўзи амалда баҳолайдиган диалектни ёқади; шунинг учун Valkey ва бошқарув текислиги билдирувлари SQL диалект ифодаларини компиляция қилмайди.

## Interfeyslar

- `ExprIr`, `ExprId`, `ExprNode`: тугунлар ва параметрлар иккита алоҳида слайсда сақланадиган яassi ифода дарахти; у `'static const` доимийларини ва компиляция вақтидаги қисқартиришни қўллаб-қувватлайди.
- `EvalCtx`, `eval_row`: қатъий белгиланган стек рамкасида итератив бажариладиган бир қаторли баҳолаш; арифметика ва таққослаш операциялари хотира ажратмайди.
- `eval_batch`, `eval_batch_project`: устунали микро-партияли баҳолаш; филтрлаш ва `int4` арифметика проекциясида SIMD ишлатилади, `SelVec` янгиланади ҳамда бир қаторли баҳолаш билан мос натижа ҳосил қилинади.
- `can_cast`, `type_class`: яширин конвертациялар, таъйинлаш конвертациялари ва очиқ конвертацияларни фарқлаш учун компиляция вақтидаги конвертация матрицаси.
- `FuncId`, `FUNC_BY_NAME`: `phf` мукаммал хэшидан фойдаланадиган ўрнатилган функциялар рўйхати.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV пушдаун семантикасини аниқловчи воситалар; улар `ExprIr` ичидаги умумий қисм ифодаларни хотиралайди, мураккаблиги `O(V + E)` бўлади.
- `SchemaHint`, `ColumnHint`: устунлар ва параметрларнинг статик турлари, `numeric` аниқлиги ҳамда матнни саралаш қоидалари.

## O‘rnatilgan funksiyalar

- Стринглар: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; қисм қидирув `memchr::memmem` орқали таъминланади.
- Регуляр ифодалар: фақат фойдаланувчи белгилаган regex операторлари ва `regexp_*` функциялари `regex` ҳамда `fancy-regex`дан фойдаланади.
- Вақт ва UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, шунингдек `uuidv4` ва `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` ва `?` операторларига мос функциялар `sonic-rs` орқали таъминланади.
- Математика ва хэш: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ва бошқалар.
- Векторлар: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микро-ядро TiKV `VectorFloat32` формати билан мос.
- `i8` дан `u128` гача бўлган кенгайтирилган бутун сонларда ортиқча тўлиниш ва нолга бўлиш текширувлари `anydb_int`га топширилади.

## TiKV’da pastga yuborish

- `ExactPushable`: семантикаси TiKV билан тўлиқ мос операторлар, жумладан уч қийматли мантиқ, `IS NULL`, бутун сонлар ва қатъий узунликли иккилик таққослашлар, `vec_l2_norm` ҳамда `vec_dims`.
- `GuardPushable`: фақат ижро қатлами талаб этилган шартлар бажарилганини исботлагандан кейингина пушдаун қилиш мумкин. Сузиб юрувчи нуқтали операторлар учун операндлар ва натижа чекли қийматлар бўлиши керак; бутун сонларни бўлишда бўлувчи нолга тенг бўлмаслиги ва қолдиқ ортиқча тўлиниши мумкин эмас; вектор масофаси операторлари учун `f32` йиғиндисининг ортиқча тўлиниши мумкин эмас; косинус масофаси учун вектор нолга тенг бўлмаслиги керак; `numeric` учун аниқлик 38 хонадан ошмаслиги лозим.
- `LocalOnly`: TiKV билан семантик мосликни сақлай олмайдиган операторлар, масалан, сузиб юрувчи сонларни бутун сонларга айлантириш, чегарасиз ёки 38 хонадан ошадиган `numeric` қийматлар, `~`/`~*` регуляр ифода операторлари, C саралаш қоидаларига мансуб бўлмаган қоидалар, `JSONB` ва `INET`, шунингдек TiPB компилятори ҳосил қила олмайдиган `Int128`/`Uint128`/`Uuid` литераллари ва алмаштирилмаган параметрлар.

## Semantika

- Уч қийматли мантиқ: `AND` ва `OR` қисқартириб баҳолашни қўллаб-қувватлайди; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ва `NULLIF` PostgreSQL семантикаси бўйича ишлайди.
- Ортиқча тўлиниш `22003`ни қайтаради; нолга бўлиш эса `22012`ни қайтаради.
- Партияли филтрлаш фақат натижаси `TRUE` бўлган қаторларни сақлайди; мавжуд танлов вектори битма-бит AND операциясига учрайди.
