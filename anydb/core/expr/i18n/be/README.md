# anydb_expr

Ядро вылічальных скалярных выражэнняў anydb.

Выражэнні кампілююцца ў плоскі слайс `ExprIr`; адзін і той жа IR адначасова кіруе аднарадковым вылічэннем без выдзялення памяці і калонным мікрапартычным вылічэннем на аснове `fearless_simd`. Убудаваныя функцыі ахопліваюць распаўсюджаныя скаляры PostgreSQL 19, пашыраныя цэлыя лікі і JSONB.

Не залежыць ад сінтаксічнага аналізатара, каталогаў і рухавіка захоўвання, можа працаваць у афлайн-рэжыме без злучэння з базай даных.

## Выкарыстанне

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Канстантнае выражэнне: 2 + 3, непасрэдна размяшчаецца ў толькі для чытання сегменце.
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

// Згортванне канстант завершаецца на этапе кампіляцыі.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Аднарадковае вылічэнне: значэнні слупкоў пастаўляюцца кантэкстам вылічэння.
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

// Калоннае вылічэнне: адзін і той жа IR фільтруе мікрапартыі і абнаўляе вектар выбару.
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

Поўны прыклад гл. у `examples/expr.rs`.

## Асаблівасці

Паводле змаўчання ніводная асаблівасць дыялекту не ўключана; кампілююцца толькі незалежныя ад дыялекту скалярныя ядры і семантыка PostgreSQL.

- `pg`: семантыка PostgreSQL і праверка вытеснення.
- `mariadb`: арыфметыка MariaDB, `ENUM`/`SET`, `YEAR`, пераўтварэнні вектарнага тэксту, JSON і модуль `MATCH AGAINST`.
- `oracle`: спецыяльныя функцыі Oracle, уключаючы `NVL`, `DECODE`, `TO_CHAR`, даты і рэгулярныя выразы.

Кожны вышэйшы crate ўключае толькі той дыялект, які ён фактычна вылічае, таму зборкі Valkey і кіравальнай плоскасці не кампілююць выражэнні SQL-дыялектаў.

## Інтерфейсы

- `ExprIr`, `ExprId`, `ExprNode`: плоскае дрэва выражэнняў, дзе вузлы і параметры захоўваюцца ў двух асобных слайсах; падтрымліваюцца канстанты `'static const` і згортванне на этапе кампіляцыі.
- `EvalCtx`, `eval_row`: аднарадковае вылічэнне з ітэратыўным выкананнем праз фіксаваныя стэкавыя кадры; арыфметыка і параўнанні не выдзяляюць памяць.
- `eval_batch`, `eval_batch_project`: калоннае мікрапартычнае вылічэнне, якое выкарыстоўвае SIMD для фільтрацыі і праекцыі з арыфметыкай `int4`, абнаўляе `SelVec`; вынік супадае з аднарадковым вылічэннем.
- `can_cast`, `type_class`: матрыца пераўтварэнняў на этапе кампіляцыі, якая адрознівае імпліцытныя, прысваення і яўныя пераўтварэнні.
- `FuncId`, `FUNC_BY_NAME`: рэестр убудаваных функцый з ідэальным хэшаваннем `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: праверка семантыкі вытеснення ў TiKV з мемарызацыяй агульных падвыражэнняў `ExprIr`; складанасць `O(V + E)`.
- `SchemaHint`, `ColumnHint`: статычныя тыпы слупкоў і параметраў, дакладнасць `numeric` і правілы сартавання тэксту.

## Убудаваныя функцыі

- Струны: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; пошук падрадкоў заснаваны на `memchr::memmem`.
- Рэгулярныя выразы: толькі карыстальніцкія рэгулярныя аперацыі і функцыі `regexp_*` выкарыстоўваюць `regex` і `fancy-regex`.
- Час і UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, а таксама `uuidv4`, `uuidv7`.
- JSONB: функцыі, адпаведныя `->`, `->>`, `#>`, `#>>`, `@>`, `?`, заснаваныя на `sonic-rs`.
- Матэматыка і хэшыраванне: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` і інш.
- Вектары: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; мікраядры сумяшчальныя з `VectorFloat32` у TiKV.
- Праверкі перапаўнення і дзялення на нуль для пашыраных цэлых лікаў ад `i8` да `u128` перадаюцца `anydb_int`.

## Вытесненне ў TiKV

- `ExactPushable`: аперацыі з цалкам эквівалентнай семантыкай, уключаючы трохзначную логіку, `IS NULL`, параўнанні цэлых лікаў і бінарных значэнняў фіксаванай даўжыні, `vec_l2_norm` і `vec_dims`.
- `GuardPushable`: вытесненне дазволена толькі пасля таго, як выканаўчы ўзровень пацвердзіць умовы. Для аперацый з звычайнымі злітасцямі аргументы і вынік павінны быць канечнымі; для дзялення цэлых лікаў дзельнік не павінен быць нулём, а частка — не перапаўняцца; для вектарных адлегласцяў назапашванне `f32` не павінна перапаўняцца; для касінусавай адлегласці таксама патрабуецца ненулявы вектар; для `numeric` дакладнасць не павінна перавышаць 38.
- `LocalOnly`: аперацыі, якія нельга ўзгадніць з TiKV, уключаючы пераўтварэнне звычайных злітасцей у цэлыя лікі, `numeric` без абмежавання даўжыні або з больш чым 38 разрадамі, рэгулярныя выразы `~`/`~*`, сартаванне не паводле правілаў C, `JSONB` і `INET`, а таксама літаралы `Int128`/`Uint128`/`Uuid` і незамененыя параметры, якія кампілятар TiPB не можа рэалізаваць.

## Семантыка

- Трохзначная логіка: кароткае замыканне для `AND` і `OR`; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` — у адпаведнасці з PostgreSQL.
- Перапаўненне вяртае `22003`, дзяленне на нуль — `22012`.
- Партычная фільтрацыя захоўвае толькі радкі з вынікам `TRUE`; наяўны вектар выбару абнаўляецца праз пабітае перасячэнне.
