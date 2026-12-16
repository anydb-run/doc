# anydb_expr

anydb'нин таза эсептөө скалярдык ифадасынын өзөгү.

Ифадалар `ExprIr` түз кесимине компиляцияланат; ошол эле IR нөл бөлүштүрүү менен бир саптык баалоону жана `fearless_simd` негизиндеги столдук микро-пакеттик баалоону иштетет. Ички функциялар PostgreSQL 19'дун кеңири колдонулган скалярларын, кеңейтилген бүтүн сандарды жана JSONB'ни камтыйт.

Ал парсерге, каталогго же сактоочу кыймылга көз каранды эмес жана маалыматтар базасына байланышсыз офлайн иштей алат.

## Колдонуу

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Туруктуу ифада: 2 + 3, окуу гана мүмкүн болгон сегментте түздөн-түз жайгашат.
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

// Туруктуу ифада кыскартуу компиляция убактысында аяктайт.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Бир саптык баалоо: баганалардын маанилери баалоо контексти аркылуу берилет.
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

// Столдук баалоо: ошол эле IR микро-пакетти чыпкалап, тандоо векторун жаңыртат.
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

Толук мисал үчүн `examples/expr.rs` файлын караңыз.

## Мүмкүнчүлүктөр

Баштапкы абалда эч бир диалект функциялары активдештирилбейт; диалектке көз каранды эмес скалярдык өзөк жана PostgreSQL семантикасы гана компиляцияланат.

- `pg`: PostgreSQL семантикасы жана pushdown аныктоо.
- `mariadb`: MariaDB арифметикасы, `ENUM`/`SET`, `YEAR`, вектордук текст конвертациясы, JSON жана `MATCH AGAINST` модулу.
- `oracle`: Oracle'го таандык функциялар, анын ичинде `NVL`, `DECODE`, `TO_CHAR`, дата жана регулярдык туюнтма тармактары.

Ар бир үстүңкү crate чындап баалаган диалекттерин гана иштетет; ошондуктан Valkey жана control-plane курулуштары SQL диалекттик туюнтмаларды компиляциялабайт.

## Интерфейстер

- `ExprIr`, `ExprId`, `ExprNode`: түйүндөр менен аргументтер эки бөлөк срезде сакталуучу жалпак туюнтма даракы; `'static const` туруктууларды жана компиляция убактысындагы бүктөөнү колдойт.
- `EvalCtx`, `eval_row`: туруктуу стек фрейминде итеративдүү аткарылуучу бир саптык баалоо; арифметикалык операциялар жана салыштыруулар эч кандай аллокация жасабайт.
- `eval_batch`, `eval_batch_project`: багана боюнча микро-пакеттик баалоо; чыпкалоо жана `int4` арифметикалык проекциялары SIMDди колдонуп, `SelVec`ти жаңыртып, бир саптык баалоого шайкеш натыйжаларды чыгарат.
- `can_cast`, `type_class`: компиляция убактысындагы кастоо матрицасы; ал имплициттүү, тапшыруу жана ачык кастоолорду айырмалайт.
- `FuncId`, `FUNC_BY_NAME`: `phf` толук хештөөнү колдонгон ички функциялардын реестри.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown семантикасын аныктоо; `ExprIr` ичиндеги жалпы субуюнтмалар боюнча меморизацияланган, татаалдыгы `O(V + E)`.
- `SchemaHint`, `ColumnHint`: багандар жана параметрлер үчүн статикалык тип, `numeric` тактыгы жана текстти коллокациялоо.

## Ички функциялар

- Стрингдер: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; сабстринг издөө `memchr::memmem` аркылуу камсыздалат.
- Регулярдуу туюнтмалар: колдонуучу аныктаган regex операторлору жана `regexp_*` функциялары гана `regex` жана `fancy-regex`ти колдонот.
- Убакыт жана UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ошондой эле `uuidv4` жана `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` жана `?` операцияларына туура келген функциялар; `sonic-rs` аркылуу камсыздалат.
- Математика жана хештөө: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` жана башкалар.
- Векторлор: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микро-ядро TiKV'дун `VectorFloat32` түрүнө шайкеш.
- Кеңейтилген бүтүн сандар үчүн ашыкча өсүү жана нөлгө бөлүү текшерүүлөрү (`i8`дөн `u128`ге чейин) `anydb_int`ке тапшырылат.

## TiKV pushdown

- `ExactPushable`: семантикасы TiKV'дуга толук дал келген операторлор; үч маанилүү логика, `IS NULL`, бүтүн сандарды жана туруктуу узундуктагы бинардык маанилерди салыштыруу, `vec_l2_norm` жана `vec_dims` кирет.
- `GuardPushable`: аткаруу катмары талап кылынган шарттарды далилдегенден кийин гана түртүүгө мүмкүн. Кашаантуу операторлор операнддардын жана натыйжалардын чектүү болушун талап кылат; бүтүн сандарды бөлүү нөлдөн айырмалуу бөлүүчүнү жана ашып кетпеген бөлүндүнү талап кылат; векторлордун аралыгын эсептөөчү операторлор `f32` топтошунун ашып кетпешин талап кылат; косинустук аралык кошумча түрдө нөлдөн айырмалуу векторлорду талап кылат; `numeric` 38 цифрадан ашпаган тактыкты талап кылат.
- `LocalOnly`: TiKV менен туруктуулугун сактай албаган операторлор, мисалы, кашаантуудан бүтүн санга айландыруу, чексиз же 38 цифрадан ашкан `numeric` маанилери, regex `~`/`~*`, C эмес коллокациялар, `JSONB` жана `INET`, ошондой эле `Int128`/`Uint128`/`Uuid` литералдары жана TiPB компиляторы чыгарбаган алмаштырылбаган параметрлер.

## Семантика

- Үч маанилүү логика: `AND` жана `OR` кыска жол менен иштейт; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` жана `NULLIF` PostgreSQL семантикасын ээрчийт.
- Ашып кетүү `22003` кайтарат; нөлгө бөлүү `22012` кайтарат.
- Топтомдук чыпкалоо натыйжасы `TRUE` болгон саптарды гана калтырат; мурдагы тандоо вектору биттик жол менен кесилишет.
