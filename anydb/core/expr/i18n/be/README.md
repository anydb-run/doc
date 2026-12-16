# anydb_expr

Ядро скалярных выразжэнняў для чыстых вылічэнняў у anydb.

Выразжэнні кампілююцца ў плоскі слайс `ExprIr`; адзін і той жа IR выкарыстоўваецца як для ацэнкі аднаго радка без выдзялення памяці, так і для слупковай ацэнкі мікрапакетаў на аснове `fearless_simd`. Убудаваныя функцыі ахопліваюць распаўсюджаныя скаляры PostgreSQL 19, пашыраныя цэлыя лікі і JSONB.

Яно не залежыць ад парсера, каталогу ці рухавіка захоўвання і можа працаваць афлайн без падключэння да базы даных.

## Выкарыстанне

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Канстантнае выразжэнне: 2 + 3, размешчана непасрэдна ў сегменце толькі для чытання.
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

// Згортванне канстант выконваецца на этапе кампіляцыі.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Ацэнка аднаго радка: значэнні слупкоў пастаўляюцца кантэкстам ацэнкі.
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

// Слупковая ацэнка: той жа IR фільтруе мікрапакет і абнаўляе вектар выбаркі.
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

## Функцыі

Па змаўчанні ніводная функцыя дыялекту не ўключана; кампілююцца толькі незалежнае ад дыялекту скалярнае ядро і семантыка PostgreSQL.

- `pg`: семантыка PostgreSQL і вызначэнне магчымасці прасоўвання умоў.
- `mariadb`: арыфметыка MariaDB, `ENUM`/`SET`, `YEAR`, пераўтварэнне вектарнага тэксту, JSON і модуль `MATCH AGAINST`.
- `oracle`: функцыі, спецыфічныя для Oracle, у тым ліку `NVL`, `DECODE`, `TO_CHAR`, а таксама разгалінаванні для дат і рэгулярных выразжэнняў.

Кожны upstream-крэйту ўключае толькі тыя дыялекты, якія ён фактычна ацэньвае; зборкі Valkey і кіруючай плоскасці таму не кампілююць выразы SQL-дыялектаў.

## Інтэрфейсы

- `ExprIr`, `ExprId`, `ExprNode`: плоскае дрэва выразў, у якім вузлы і аргументы захоўваюцца ў двух асобных слайсах, з падтрымкай канстант `'static const` і кампіляцыйным скарачэннем.
- `EvalCtx`, `eval_row`: ацэньванне аднаго радка, якое выконваецца ітэратыўна на фіксаваным стэкавым аснове; арыфметыка і параўнанні не выконваюць алікацый.
- `eval_batch`, `eval_batch_project`: калоннае мікрапартыянае ацэньванне; фільтрацыя і арыфметычныя праекцыі `int4` выкарыстоўваюць SIMD, абнаўляюць `SelVec` і даюць вынікі, сумяшчальныя з ацэньваннем аднаго радка.
- `can_cast`, `type_class`: кампіляцыйная матрыца пераўтварэнняў, якая адрознівае імпліцытныя, прысвойвальныя і яўныя касты.
- `FuncId`, `FUNC_BY_NAME`: убудаваны рэестр функцый з выкарыстаннем ідэальнага хэшыравання `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: вызначэнне семантыкі pushdown для TiKV, мэмэізаваное па агульных падвыразах у `ExprIr` са складанасцю `O(V + E)`.
- `SchemaHint`, `ColumnHint`: статычныя тыпы, дакладнасць `numeric` і каляцыя тэксту для слупкоў і параметраў.

## Убудаваныя функцыі

- Струны: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; пошук падстрычкі абапіраецца на `memchr::memmem`.
- Рэгулярныя выразы: толькі вызначаныя карыстальнікам аператары рэгулярных выразў і функцыі `regexp_*` выкарыстоўваюць `regex` і `fancy-regex`.
- Час і UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, а таксама `uuidv4` і `uuidv7`.
- JSONB: функцыі, якія адпавядаюць `->`, `->>`, `#>`, `#>>`, `@>` і `?`, абапіраюцца на `sonic-rs`.
- Матэматыка і хэшыраванне: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` і інш.
- Вектары: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; мікраядро сумяшчальнае з `VectorFloat32` у TiKV.
- Праверкі перапаўнення і дзялення на нуль для пашыраных цэлых лікаў (`i8` — `u128`) перадаюцца ў `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: аператары, семантыка якіх цалкам эквівалентная TiKV, уключаючы трохзначную логіку, `IS NULL`, параўнанні цэлых лікаў і бінарных значэнняў фіксаванай даўжыні, `vec_l2_norm` і `vec_dims`.
- `GuardPushable`: магчымасць push-аперацыі ўзнікае толькі пасля таго, як выканаўчы слой пацвердзіць неабходныя ўмовы. Аператары з плаваючай коскай патрабуюць, каб аргументы і вынікі былі канечнымі; цэлалікавае дзяленне патрабуе ненулявога дзельніка і часткі, якая не перавышае межы перапоўнення; аператары вылічэння вектарнай адлегласці патрабуюць, каб назапашванне `f32` не прыводзіла да перапоўнення; касінусная адлегласць дадаткова патрабуе ненулявых вектараў; `numeric` патрабуе дакладнасці, якая не перавышае 38 знакаў.
- `LocalOnly`: аператары, якія нельга ўтрымліваць у адпаведнасці з TiKV, такія як пераўтварэнне з плаваючай коскай у цэлы лік, неабмежаваныя або большыя за 38 знакаў значэнні `numeric`, рэгулярныя выразы `~`/`~*`, не-C-каляцыі, `JSONB` і `INET`, а таксама літаралі `Int128`/`Uint128`/`Uuid` і незамененыя параметры, якія кампілятар TiPB не можа сгенераваць.

## Семантыка

- Трызначная логіка: `AND` і `OR` выконваюць кароткае замыканне; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` і `NULLIF` прытрымліваюцца семантыкі PostgreSQL.
- Перапоўненне вяртае `22003`; дзяленне на нуль вяртае `22012`.
- Пакетная фільтрацыя захоўвае толькі радкі, вынік якіх роўны `TRUE`; наяўны вектар выбаркі перасякаецца пабітава.
