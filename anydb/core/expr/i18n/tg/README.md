# anydb_expr

Ядрои ифодаҳои скалярии ҳисобии холиси anydb.

Ифодаҳо ба слайси ҳамвори `ExprIr` компилатсия мешаванд; ҳамин IR ҳам арзёбии яксатраи бетақсимоти хотира ва ҳам арзёбии микробатчагии сутунии асосёбаи `fearless_simd`-ро идора мекунад. Функсияҳои сохташуда скалярҳои маъмулии PostgreSQL 19, ададҳои бутуни тавсеаёфта ва JSONB-ро фаро мегиранд.

Ба парсер, каталог ва муҳаррики захира такя намекунад ва метавонад бе пайвасти ба пойгоҳи додаҳо офлайн иҷро шавад.

## Истифода

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Ифодаи доимӣ: 2 + 3, мустақиман дар қисми фақат-хонанда ҷойгир мешавад.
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

// Таҳвили доимӣ дар марҳилаи компилатсия анҷом меёбад.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Арзёбии яксатра: қиматҳои сутунҳо аз контексти арзёбӣ таъмин карда мешаванд.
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

// Арзёбии сутунӣ: ҳамин IR микробатчаро филтр карда, вектори интихобро навсозӣ мекунад.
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

Намунаи пурра дар `examples/expr.rs` оварда шудааст.

## Хусусиятҳо

Дар ҳолати пешфарз ҳеҷ як хусусияти диалект фаъол карда намешавад; танҳо ядрои скалярии мустақил аз диалект ва семантикаи PostgreSQL компилатсия мешаванд.

- `pg`: семантикаи PostgreSQL ва муайянкунии pushdown.
- `mariadb`: амалҳои ҳисобии MariaDB, `ENUM`/`SET`, `YEAR`, табдилёбии матнии векторӣ, JSON ва модули `MATCH AGAINST`.
- `oracle`: функсияҳои махсуси Oracle, аз ҷумла `NVL`, `DECODE`, `TO_CHAR`, кор бо санаҳо ва шохаҳои regex.

Ҳар як crate-и қабати болоӣ танҳо диалекти арзёбии воқеии худро фаъол мекунад; аз ин рӯ Valkey ва сохтори control-plane ифодаҳои диалектии SQL-ро компилатсия намекунанд.

## Интерфейс

- `ExprIr`, `ExprId`, `ExprNode`: дарахти ҳамвори ифодаҳо; гиреҳҳо ва аргументҳо дар ду слайси алоҳида нигоҳ дошта мешаванд; `const`-ҳои `'static` ва таҳвили доимиро дар марҳилаи компилатсия дастгирӣ мекунад.
- `EvalCtx`, `eval_row`: арзёбии яксатра бо иҷрои такрорӣ дар дохили чаҳорчӯбаи собити тӯда; амалҳои ҳисобӣ ва муқоисавӣ тақсимоти хотира надоранд.
- `eval_batch`, `eval_batch_project`: арзёбии микробатчагии сутунӣ; филтр ва проексияи ҳисобии `int4` аз SIMD мегузаранд, `SelVec`-ро навсозӣ мекунанд ва натиҷа бо арзёбии яксатра мувофиқ аст.
- `can_cast`, `type_class`: матритсаи табдилёбии марҳилаи компилатсия, ки табдилҳои ғайриэътиборӣ, таъйиншаванда ва ошкораро фарқ мекунад.
- `FuncId`, `FUNC_BY_NAME`: рӯйхати сабти функсияҳои сохташуда бо хешаки комилан бебархӯрди `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: муайянкунии семантикаи pushdown барои TiKV бо хотирасозии зерифодаҳои умумии `ExprIr`; мураккабии `O(V + E)`.
- `SchemaHint`, `ColumnHint`: навъҳои статикӣ, дақиқии `numeric` ва қоидаҳои тартибдиҳии матни сутунҳо ва аргументҳо.

## Функсияҳои сохташуда

- Матн: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ҷустуҷӯи зерматн бар `memchr::memmem` асос ёфтааст.
- Ифодаҳои regex: танҳо операторҳои регулярии корбар ва функсияҳои `regexp_*` аз `regex` ва `fancy-regex` истифода мебаранд.
- Вақт ва UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, инчунин `uuidv4`, `uuidv7`.
- JSONB: функсияҳои мувофиқи `->`, `->>`, `#>`, `#>>`, `@>`, `?`, бар асоси `sonic-rs`.
- Математика ва хешак: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ва ғайра.
- Векторҳо: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; микроядро бо `VectorFloat32`-и TiKV мувофиқ аст.
- Санҷиши аз ҳад гузаштан ва тақсим ба сифр барои ададҳои бутуни тавсеаёфтаи `i8` то `u128` ба `anydb_int` супурда мешавад.

## Pushdown ба TiKV

- `ExactPushable`: операторҳое, ки семантикаи онҳо комилан баробар аст: мантиқи сеқиматӣ, `IS NULL`, муқоисаи ададҳои бутун ва байтҳои дарозии доимӣ, `vec_l2_norm` ва `vec_dims`.
- `GuardPushable`: pushdown танҳо пас аз исботи шартҳо дар қабати иҷроӣ имконпазир аст. Операторҳои нуқтаи шинокунанда талаб мекунанд, ки операндҳо ва натиҷа ниҳоӣ бошанд; тақсими ададҳои бутун талаб мекунад, ки тақсимкунанда сифр набошад ва қисмат аз ҳад нагузарад; масофаҳои векторӣ талаб мекунанд, ки ҷамъкунии `f32` аз ҳад нагузарад; масофаи косинусӣ инчунин вектори ғайрисифрро талаб мекунад; `numeric` талаб мекунад, ки дақиқӣ аз 38 зиёд набошад.
- `LocalOnly`: операторҳое, ки бо TiKV мувофиқат карда наметавонанд: табдили нуқтаи шинокунанда ба адади бутун, `numeric`-и бемаҳдуд ё беш аз 38 бит, операторҳои regex `~`/`~*`, қоидаи тартибдиҳии ғайри-C, `JSONB` ва `INET`, инчунин литералҳои `Int128`/`Uint128`/`Uuid` ва параметрҳои ивазнашудае, ки компиллятори TiPB иҷро карда наметавонад.

## Семантика

- Мантиқи сеқиматӣ: `AND`, `OR` бо қатъи пешмарра кор мекунанд; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` бо PostgreSQL мувофиқанд.
- Аз ҳад гузаштан `22003` ва тақсим ба сифр `22012`-ро бармегардонад.
- Филтри коркарди дастагӣ танҳо сатрҳое бо натиҷаи `TRUE`-ро нигоҳ медорад; вектори интихоби мавҷуда бо он таври битӣ буриш карда мешавад.
