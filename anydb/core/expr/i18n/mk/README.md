# anydb_expr

Језгро за чисто пресметување скаларни изрази во anydb.

Изразите се компајлираат во рамен срез `ExprIr`; истото IR истовремено управува со евалуација во еден ред без алокации и со коломен микробачк пресметување засновано на `fearless_simd`. Вградените функции ги опфаќаат вообичаените скаларни функции од PostgreSQL 19, проширените цели броеви и JSONB.

Не зависи од парсер, директориум или механизам за складирање и може да се извршува офлајн, без поврзување со база на податоци.

## Употреба

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Константен израз: 2 + 3, директно сместен во сегментот за читање.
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

// Константното свиткување се извршува за време на компајлирањето.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Евалуација во еден ред: вредностите на колоните се обезбедуваат од контекстот за евалуација.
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

// Коломен пресмет: истото IR ги филтрира микробачковите и го ажурира векторот на избор.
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

Полниот пример се наоѓа во `examples/expr.rs`.

## Карактеристики

По подразбирање не се активираат карактеристики за ниту еден дијалект; се компајлираат само скаларните језгри независни од дијалектот и семантиката на PostgreSQL.

- `pg`: Семантика на PostgreSQL и одредување на преносот надолу.
- `mariadb`: Аритметика на MariaDB, `ENUM`/`SET`, `YEAR`, векторски претвори на текст, JSON и модулот `MATCH AGAINST`.
- `oracle`: Функции специфични за Oracle, вклучувајќи ги `NVL`, `DECODE`, `TO_CHAR`, датумите и регуларните изрази.

Секој повисок crate ги активира само дијалектите што навистина ги користи за евалуација, па Valkey и контролната површина не компајлираат изрази во SQL-дијалекти.

## Интерфејси

- `ExprIr`, `ExprId`, `ExprNode`: Рамено дрво на изрази; јазлите и параметрите се чуваат во два засебни среза; поддржани се константи со `'static const` и свиткување за време на компајлирањето.
- `EvalCtx`, `eval_row`: Евалуација во еден ред, која користи фиксна стековна рамка за итеративно извршување; аритметиката и споредувањата не вршат алокации.
- `eval_batch`, `eval_batch_project`: Коломен микробачк пресмет; филтрирањето и проекцијата со аритметика на `int4` го користат SIMD, го ажурираат `SelVec`, а резултатот е ист како кај евалуацијата во еден ред.
- `can_cast`, `type_class`: Матрица на претвори за време на компајлирањето, со разликување меѓу имплицитни, доделувања и експлицитни.
- `FuncId`, `FUNC_BY_NAME`: Регистар на вградени функции со совршено хеширање преку `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Одредување на семантиката за пренос надолу во TiKV, со меморизирање на заедничките потизрази во `ExprIr`, сложеност `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Статички типови на колоните и параметрите, прецизноста на `numeric` и правилата за сортирање на текстот.

## Вградени функции

- Струки: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; пребарувањето потструки се заснова на `memchr::memmem`.
- Регуларни изрази: Само корисничките оператори за регуларни изрази и функциите `regexp_*` ги користат `regex` и `fancy-regex`.
- Време и UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, како и `uuidv4` и `uuidv7`.
- JSONB: Функциите што соодветствуваат на `->`, `->>`, `#>`, `#>>`, `@>` и `?`, засновани на `sonic-rs`.
- Математика и хеширање: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` и други.
- Вектори: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микроядрото е усогласено со `VectorFloat32` во TiKV.
- Проверките за прелевање и делење со нула за проширените цели броеви од `i8` до `u128` се препуштаат на `anydb_int`.

## Пренос надолу во TiKV

- `ExactPushable`: Оператори со целосно еквивалентна семантика: тризначна логика, `IS NULL`, споредувања на цели броеви и фикснодолги бинарни вредности, `vec_l2_norm` и `vec_dims`.
- `GuardPushable`: Мора да се докажат условите на слојот за извршување пред да може да се пренесат надолу. Операторите со плуштачки броеви бараат операндите и резултатот да бидат конечни; целобројното делење бара делителот да не е нула и количникот да не прелее; векторските растојанија бараат акумулирањето на `f32` да не прелее; косинусното растојание, исто така, бара ненула вектори; `numeric` бара прецизноста да не надминува 38.
- `LocalOnly`: Оператори што не можат да се усогласат со TiKV: претворањето на плуштачки броеви во цели, неограничени или повеќе од 38-бита `numeric`, регуларните изрази `~`/`~*`, сортирањето што не е според C, `JSONB` и `INET`, како и литералите `Int128`/`Uint128`/`Uuid` и незаменетите параметри што TiPB не може да ги реализира.

## Семантика

- Тризначна логика: `AND` и `OR` користат кратко исклучување; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` се усогласени со PostgreSQL.
- Прелевањето враќа `22003`, а делењето со нула враќа `22012`.
- Филтрирањето во бачк ги задржува само редовите со резултат `TRUE`; постојниот вектор на избор се пресечува бит по бит.
