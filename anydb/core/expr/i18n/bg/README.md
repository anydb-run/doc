# anydb_expr

Ядро за чисто изчислителни скаларни изрази на anydb.

Изразите се компилират в плосък слайс `ExprIr`, като един и същ IR едновременно управлява еднолинейно оценяване без аллокации и колово микропакетно оценяване на базата на `fearless_simd`. Вградените функции покриват често използваните скаларни функции на PostgreSQL 19, разширените цели числа и JSONB.

Не зависи от парсера, каталога или механизма за съхранение и може да се изпълнява офлайн, без връзка с база данни.

## Използване

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Константен израз: 2 + 3, директно се помещава в сегмент само за четене.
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

// Константното свиване се извършва по време на компилация.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Еднолинейно оценяване: стойностите на колоните се предоставят от контекста за оценяване.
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

// Колово оценяване: един и същ IR филтрира микропакетите и актуализира вектора на селекцията.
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

Пълен пример е наличен в `examples/expr.rs`.

## Характеристики

По подразбиране не се активира никаква диалектна характеристика; компилират се само независимите от диалекта скаларни ядра и семантиката на PostgreSQL.

- `pg`: Семантиката на PostgreSQL и определянето на спускане надолу.
- `mariadb`: Аритметиката на MariaDB, `ENUM`/`SET`, `YEAR`, векторни текстови преобразования, JSON и модулът `MATCH AGAINST`.
- `oracle`: Специфични за Oracle функции, включително `NVL`, `DECODE`, `TO_CHAR`, дати и разклонения с редовни изрази.

Всеки по-горен crate активира само диалекта, който действително оценява; поради това Valkey и системата

## Интерфейс

- `ExprIr`、`ExprId`、`ExprNode`: плоска дървовидна структура на изрази; възлите и параметрите се съхраняват в два отделни среза; поддържа се `'static const` и свиване по време на компилация.
- `EvalCtx`、`eval_row`: изчисляване на един ред; итеративно изпълнение с фиксиран стек; аритметиката и сравненията не аллокират памет.
- `eval_batch`、`eval_batch_project`: колоно-ориентирано микропакетно изчисляване; филтрирането и аритметичните проекции на `int4` се извършват със SIMD, обновява се `SelVec`, резултатите са еднакви с тези при изчисляване на един ред.
- `can_cast`、`type_class`: матрица на преобразуванията по време на компилация, разграничаваща имплицитни, присвояващи и явни преобразувания.
- `FuncId`、`FUNC_BY_NAME`: регистър на вградените функции с перфектно хеширане през `phf`.
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`: определяне на семантиката за изтласкване към TiKV; мемоизиране по общи подизрази в `ExprIr`, сложност `O(V + E)`.
- `SchemaHint`、`ColumnHint`: статични типове на колони и параметри, точност на `numeric` и правила за сортиране на текст.

## Вградени функции

- Строки: `lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`; търсенето на подстринги се основава на `memchr::memmem`.
- Регулярни изрази: само операторите за потребителски регулярни изрази и функциите `regexp_*` използват `regex` и `fancy-regex`.
- Време и UUID: `now`、`date_trunc`、`extract`、`age`、`timezone`, както и `uuidv4`、`uuidv7`.
- JSONB: функциите, съответстващи на `->`、`->>`、`#>`、`#>>`、`@>`、`?`, базирани на `sonic-rs`.
- Математика и хеширане: `abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` и др.
- Вектори: `vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`; микрокернитата са съвместими с `VectorFloat32` на TiKV.
- Проверките за преливане и деление на нула при разширените цели числа от `i8` до `u128` се възлагат на `anydb_int`.

## Изтласкване към TiKV

- `ExactPushable`: оператори, чиито семантики са напълно еквивалентни — тризначна логика, `IS NULL`, сравнения на цели числа и двучинов двоични данни, `vec_l2_norm` и `vec_dims`.
- `GuardPushable`: могат да се изтласкат едва след като изпълнителният слой докаже съответните условия. За оператори с плаваща запетая операндите и резултатът трябва да са крайни; при делението на цели числа делителят не трябва да е нула, а частното да не прелива; при векторните разстояния сумирането на `f32` не трябва да прелива; при косинусово разстояние се изисква ненулев вектор; за `numeric` точността не трябва да надвишава 38.
- `LocalOnly`: оператори, които не могат да се синхронизират с TiKV — преобразуване от плаваща запетая в цяло число, неограничени или над 38-битови стойности `numeric`, регулярни изрази `~`/`~*`, сортиране извън C, `JSONB` и `INET`, както и литерали от тип `Int128`/`Uint128`/`Uuid` и неизменени параметри, които компилаторът на TiPB не може да реализира.

## Семантика

- Тризначна логика: `AND` и `OR` използват късо съединение; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` са съвместими с PostgreSQL.
- При преливане се връща `22003`, при деление на нула — `22012`.
- Филтрирането при пакетна обработка запазва само редовете, чиито резултат е `TRUE`; съществуващият вектор на избор се пресича побитово.
