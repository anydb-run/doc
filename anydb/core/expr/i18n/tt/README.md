# anydb_expr

anydb-ның саф исәпләү скаляр экспрессияләре өчен төп ядросы.

Экспрессияләр яссы `ExprIr` слайсына компиляцияләнә; шул ук IR нуль бүленешле бер юллы исәпләүне дә, `fearless_simd` нигезендәге баганалы микропартияле исәпләүне дә идарә итә. Эчке функцияләр PostgreSQL 19-да еш кулланыла торган скалярларны, киңәйтелгән бөтен саннарны һәм JSONB-ны колачлый.

Парсерга, каталогка һәм саклау механизмына бәйле түгел, шуңа күрә база белән тоташмыйча офлайн режимда эшли ала.

## Куллану

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Константалы экспрессия: 2 + 3, турыдан-туры укыла торган өлештә урнаша.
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

// Константаларны кысу компиляция вакытында башкарыла.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Бер юллы исәпләү: баганалар кыйммәтләре исәпләү контексты тарафыннан бирелә.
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

// Баганалы исәпләү: шул ук IR микропартияләрне фильтрлый һәм сайлау векторын яңарта.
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

Тулы мисал `examples/expr.rs` файлында.

## Үзенчәлекләр

Дәүләт буенча бернинди диалект үзенчәлеге дә кабызылмый; диалекттан бәйсез скаляр ядро һәм PostgreSQL семантикасы гына компиляцияләнә.

- `pg`: PostgreSQL семантикасы һәм аска төшерү мөмкинлеген билгеләү.
- `mariadb`: MariaDB арифметикасы, `ENUM`/`SET`, `YEAR`, векторлы текст үзгәртүе, JSON һәм `MATCH AGAINST` модуле.
- `oracle`: Oracle-га хас функцияләр, шул исәптән `NVL`, `DECODE`, `TO_CHAR`, дата һәм регуляр аерымланулар.

Һәр өске crate үзе чынлыкта исәпли торган диалектны гына кабыза; шуңа күрә Valkey һәм идарә катламы SQL диалекты экспрессияләрен компиляцияләми.

## Интерфейслар

- `ExprIr`, `ExprId`, `ExprNode`: яссы экспрессия агачы; төеннәр белән параметрлар ике аерым слайска саклана, `'static const` константаларын һәм компиляция вакытында кысуны хуплый.
- `EvalCtx`, `eval_row`: бер юллы исәпләү; фиксацияләнгән стек кадры белән итератив башкарыла, арифметика һәм чагыштырулар өчен бүленеш булмый.
- `eval_batch`, `eval_batch_project`: баганалы микропартияле исәпләү; фильтрлау һәм `int4` арифметикалы проекция SIMD аша башкарыла, `SelVec` яңартыла, нәтиҗә бер юллы исәпләүнекенә туры килә.
- `can_cast`, `type_class`: компиляция вакытындагы үзгәртү матрицасы; яшерен, йөкләү һәм ачык үзгәртүләрне аера.
- `FuncId`, `FUNC_BY_NAME`: `phf` камил хэшлы эчке функцияләр теркәлмәсе.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-ка аска төшерү семантикасын билгеләү; `ExprIr`-ның уртак асэкспрессияләре хәтерләндерелә, катлаулылыгы `O(V + E)`.
- `SchemaHint`, `ColumnHint`: баганалар һәм параметрларның статик типлары, `numeric` төгәллеге һәм текстны тәртипкә салу кагыйдәләре.

## Эчке функцияләр

- Строкалар: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; асстроканы эзләү `memchr::memmem` нигезендә.
- Регуляр экспрессияләр: кулланучы регуляр операторлары һәм `regexp_*` функцияләре генә `regex` һәм `fancy-regex` куллана.
- Вакыт һәм UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, шулай ук `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` белән бәйле функцияләр; `sonic-rs` нигезендә.
- Математика һәм хэш: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` һ.б.
- Векторлар: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микроәгъзалар TiKV-ның `VectorFloat32` тибына туры килә.
- `i8`-дән `u128`-гә кадәр киңәйтелгән бөтен саннарда артык тулуны һәм нульгә бүленүне тикшерү `anydb_int`-ка тапшырыла.

## TiKV-ка аска төшерү

- `ExactPushable`: өч кыйммәтле логика, `IS NULL`, бөтен саннар һәм даими озынлыктагы бинар чагыштырулар, `vec_l2_norm` һәм `vec_dims` кебек семантикасы тулысынча эквивалент операторлар.
- `GuardPushable`: аска төшерү башкарылганчы башкару катламы шартларны расларга тиеш. Көечле нокталы операторлар өчен операндлар һәм нәтиҗә чикле булырга тиеш; бөтен саннарга бүлүдә бүлүче нульдән аерым булырга, ә бүленмә артык тулмаска тиеш; вектор ераклыклары өчен `f32` суммасы артык тулмаска тиеш; косинус ераклыгы өчен вектор нульдән аерым булырга тиеш; `numeric` өчен төгәллек 38дән артмаска тиеш.
- `LocalOnly`: көечле нокталы саннарны бөтен саннарга үзгәртү, чиксез яки 38 биттан зуррак `numeric`, регуляр экспрессияләрнең `~`/`~*` операторлары, C тәртибенә туры килмәгән тәртипкә салу кагыйдәләре, TiKV белән ярашлы булдырып булмый торган `JSONB` һәм `INET`, шулай ук TiPB компиляторы эшкәртеп бетерә алмаган `Int128`/`Uint128`/`Uuid` литераллары һәм алмаштырылмаган параметрлар.

## Семантика

- Өч кыйммәтле логика: `AND`, `OR` кыска юллы башкарыла; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL белән бер үк.
- Артык тулу `22003` хатасын, нульгә бүленү `22012` хатасын кайтара.
- Партияле фильтрлау нәтиҗәсе `TRUE` булган юлларны гына калдыра; алдан булган сайлау векторлары битләп киҫештерелә.
