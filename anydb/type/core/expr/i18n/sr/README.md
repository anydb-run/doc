# anydb_expr

Језгро скаларних израза за чисто израчунавање у anydb-у.

Изрази се компајлирају у равно сечив тип `ExprIr`; исти међуформат покреће и вредновање по један ред без алокација, као и колонасто вредновање микропакета засновано на `fearless_simd`. Уграђене функције обухватају уобичајене скаларне функције PostgreSQL-а 19, проширене целобројне типове и JSONB.

Не зависи од парсера, каталога нити механизма за складиштење, па може да ради ван мреже без везе са базом података.

## Употреба

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Константни израз: 2 + 3, директно смештен у одељак само за читање.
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

// Константно сводње обавља се при компајлирању.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Евалуација једног реда: вредности колона обезбеђује контекст евалуације.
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

// Колонасто вредновање: исти међуформат филтрира микропакете и ажу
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

Потпун пример је доступан у `examples/expr.rs`.

## Карактеристике

Подразумевано ниједна дијалектна функција није омогућена; компилирају се само скаларна језгра независна од дијалекта и семантика PostgreSQL-а.

- `pg`:Семантика PostgreSQL-а и одређивање спуштања.
- `mariadb`:Аритметика MariaDB-а, `ENUM`/`SET`, `YEAR`, конверзија векторског текста, JSON и модул `MATCH AGAINST`.
- `oracle`:Oracle-ове специфичне функције, укључујући `NVL`, `DECODE`, `TO_CHAR`, датуме и гране регуларних израза.

Сваки надређени crate омогућава само дијалект који заиста користи за израчунавање; стога Valkey и контролна раван приликом компилације не израчунавају изразе SQL дијалеката.

## Interfejsi

- `ExprIr`, `ExprId`, `ExprNode`:Плоснато стабло израза у којем су чворови и параметри одвојено чувају у два засебна сечишта, уз подршку за константе `'static const` и компилацијско свитање.
- `EvalCtx`, `eval_row`:Израчунавање једног реда путем итеративног извршавања на фиксном стековном оквиру; аритметичке и поређења не додељују меморију.
- `eval_batch`, `eval_batch_project`:Колонско израчунавање у микропакетима; филтрирање и пројекција аритметике `int4` користе SIMD, ажурирају `SelVec` и генеришу резултате усклађене са израчунавањем једног реда.
- `can_cast`, `type_class`:Матрица конверзија израчуната при компилацији, која разликује имплицитне конверзије, конверзије додељивања и експлицитне конверзије.
- `FuncId`, `FUNC_BY_NAME`:Регистар уграђених функција који користи идеално хашовање `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`:Одређивачи семантике спуштања за TiKV, који меморишу заједничке подизразе у `ExprIr` са сложености `O(V + E)`.
- `SchemaHint`, `ColumnHint`:Статички типови колона и параметара, прецизност `numeric`-а и правила за сортирање текста.

## Ugrađene funkcije

- Струнице: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; претрагу подструница обавља `memchr::memmem`.
- Регуларни изрази:Само кориснички дефинисани оператори regex и функције `regexp_*` користе `regex` и `fancy-regex`.
- Време и UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, као и `uuidv4` и `uuidv7`.
- JSONB:Функције које одговарају операторима `->`, `->>`, `#>`, `#>>`, `@>` и `?`, уз подршку библиотеке `sonic-rs`.
- Математика и хаш: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` и слично.
- Вектори: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микроядро је усклађено са `VectorFloat32` у TiKV-у.
- Провере преливања и дељења нулом за проширене целе бројеве (од `i8` до `u128`) поверене су библиотеци `anydb_int`.

## TiKV pushdown

- `ExactPushable`:Оператори чија је семантика потпуно еквивалентна TiKV-у, укључујући тровредну логику, `IS NULL`, поређења целих бројева и бинарних података фиксне дужине, `vec_l2_norm` и `vec_dims`.
- `GuardPushable`:Могу се спустити тек након што се на нивоу извршавања докаже да су испуњени захтевани услови. Оператори са покретним зарезом захтевају да операнди и резултат буду коначне вредности; дељење целих бројева захтева да делитељ буде различит од нуле и да количник не дође до преливања; оператори растојања вектора захтевају да сабирање `f32` не дође до преливања; косинусно растојање такође захтева да вектор буде ненулти; `numeric` захтева да прецизност не прелази 38 цифара.
- `LocalOnly`:Оператори чија семантика не може бити усклађена са TiKV-ом, као што су конверзија покретног зареза у цели број, `numeric` вредности без ограничења или са више од 38 цифара, регуларни изрази `~`/`~*`, правила сортирања која нису C, `JSONB` и `INET`, као и литерали `Int128`/`Uint128`/`Uuid` и незаменјени параметри које TiPB компајлер не може да генерише.

## Semantika

- Тровредна логика: `AND` и `OR` подржавају скраћено израчунавање; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` и `NULLIF` прате семантику PostgreSQL-а.
- Преливање враћа `22003`; дељење нулом враћа `22012`.
- Филтрирање у пакету задржава само редове чији је резултат `TRUE`; постојећи вектор избора обавиће се битовско И.
