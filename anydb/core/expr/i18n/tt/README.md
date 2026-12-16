# anydb_expr

anydb-ның саф исәпләү скаляр экспрессияләре ядросы.

Экспрессияләр `ExprIr`-ның яссы слайсына компиляцияләнә; шул ук IR нульле бүленешле бер юллы бәяләүне дә, `fearless_simd` нигезендәге багана микро-пакетлы бәяләүне дә тәэмин итә. Эчке функцияләр PostgreSQL 19-ның киң таралган скалярларын, киңәйтелгән бөтен саннарны һәм JSONB-ны колачлый.

Ул парсерга, каталогка яки саклау механизмына бәйле түгел һәм база белән бәйләнешсез офлайн режимда эшли ала.

## Куллану

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Даими экспрессия: 2 + 3, ул турыдан-туры укыла торган сегментта урнаша.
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

// Даими кыйммәтләрне җыеп исәпләү компиляция вакытында тәмамлана.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Бер юллы бәяләү: багана кыйммәтләре бәяләү контексты тарафыннан бирелә.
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

// Багана бәяләве: шул ук IR микро-пакетны фильтрлый һәм сайлау векторын яңарта.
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

Тулы мисал өчен `examples/expr.rs` файлын карагыз.

## Мөмкинлекләр

Баштагы халәттә бернинди диалект мөмкинлеге дә кабызылмаган; диалекттан бәйсез скаляр ядросы һәм PostgreSQL семантикасы гына компиляцияләнә.

- `pg`: PostgreSQL семантикасы һәм аска этәрү мөмкинлеген билгеләү.
- `mariadb`: MariaDB арифметикасы, `ENUM`/`SET`, `YEAR`, вектор текстларын конвертацияләү, JSON һәм `MATCH AGAINST` модуле.
- `oracle`: Oracle-га хас функцияләр, шул исәптән `NVL`, `DECODE`, `TO_CHAR`, дата һәм регуляр экспрессияләр белән бәйле тармаклар.

Һәр бер upstream-crate үзе чынлыкта бәяли торган диалектларны гына кабыза; шуңа күрә Valkey һәм control-plane җыелмалары SQL диалекты белдерешләрен компиляцияләми.

## Интерфейслар

- `ExprIr`, `ExprId`, `ExprNode`: төеннәр һәм аргументлар ике аерым слайска урнаштырылган яссы белдереш агачы; ул `'static const` константаларын һәм компиляция вакытында җыеп исәпләүне хуплый.
- `EvalCtx`, `eval_row`: беркатлы бәяләү, ул бер үк стек фреймында итератив рәвештә башкарыла; арифметика һәм чагыштырулар бернинди аллокация дә ясамый.
- `eval_batch`, `eval_batch_project`: баганалы микро-пакетлы бәяләү; фильтрлау һәм `int4` арифметик проекцияләре SIMD куллана, `SelVec`-ны яңарта һәм беркатлы бәяләү белән ярашлы нәтиҗәләр бирә.
- `can_cast`, `type_class`: компиляция вакытындагы типкә күчерү матрицасы, ул ирекле, тапшыру һәм ачык күчерүләрне аера.
- `FuncId`, `FUNC_BY_NAME`: `phf` камил хэшлауын кулланган эчке функцияләр реестры.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-ка төшерү семантикасын билгеләү; ул `ExprIr`-дагы уртак асбелдерешләр буенча меморизацияләнә һәм `O(V + E)` катлаулылыгына ия.
- `SchemaHint`, `ColumnHint`: баганалар һәм параметрлар өчен статик тип, `numeric` төгәллеген һәм текст коллациясен билгеләү.

## Эчке функцияләр

- Юллар: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ас-юл эзләү `memchr::memmem` ярдәмендә башкарыла.
- Дөрес аңлатмалар: кулланучы билгеләгән regex операторлары һәм `regexp_*` функцияләре генә `regex` һәм `fancy-regex` куллана.
- Вакыт һәм UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, шулай ук `uuidv4` һәм `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` операцияләренә туры килгән функцияләр; алар `sonic-rs` ярдәмендә эшли.
- Математика һәм хэшлау: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` һәм башкалар.
- Векторлар: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микро-ядро TiKV-ның `VectorFloat32` тибы белән ярашлы.
- Киңәйтелгән бөтен саннар өчен (`i8`-дән `u128`-гә кадәр) артык тулу һәм нульгә бүлү тикшерүләре `anydb_int`-ка тапшырыла.

## TiKV-ка төшерү

- `ExactPushable`: семантикасы TiKV-ныкы белән тулысынча бертигез булган операторлар; аларга өч кыйммәтле логика, `IS NULL`, бөтен саннарны һәм даими озынлыктагы бинар мәгълүматларны чагыштыру, `vec_l2_norm` һәм `vec_dims` керә.
- `GuardPushable`: башкару катламы таләп ителгән шартларны раслаганнан соң гына этеп җибәрелә ала. Койма нокталы операторлар операндларның һәм нәтиҗәләрнең чикле булуын таләп итә; бөтен саннарга бүлү нульдән аерым бүлүчене һәм артыкка чыкмаган бүлендене таләп итә; вектор-ара ераклык операторлары `f32` тупланмасының артыкка чыкмавын таләп итә; косинус ераклыгы өстәмә рәвештә нульдән аерым векторларны таләп итә; `numeric` 38 цифрдан артмый торган төгәллекне таләп итә.
- `LocalOnly`: TiKV белән ярашлылыкны саклап булмый торган операторлар, мәсәлән, койма нокталы санны бөтен санга әйләндерү, чиксез яки 38 цифрдан артык `numeric` кыйммәтләр, `~`/`~*` регуляр экспрессияләре, C булмаган коллацияләр, `JSONB` һәм `INET`, шулай ук `Int128`/`Uint128`/`Uuid` литераллары һәм TiPB компиляторы чыгара алмаган алмаштырылмаган параметрлар.

## Семантика

- Өч кыйммәтле логика: `AND` һәм `OR` кыска юл белән эшли; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` һәм `NULLIF` PostgreSQL семантикасына иярә.
- Артыкка чыгу `22003` хатасын кайтара; нульгә бүлү `22012` хатасын кайтара.
- Пакетлы фильтрлау нәтиҗәсе `TRUE` булган юлларны гына саклый; барлыкка килгән сайлау векторы битәрләр буйынча кисештерелә.
