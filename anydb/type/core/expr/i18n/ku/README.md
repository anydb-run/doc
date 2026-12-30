# anydb_expr

Navenda derbirînên skaler a hesabkirina paqij a anydb.

Ekspresyon wekî qateke valahî ya `ExprIr` tê kompîlkirin; heman temsîla navîn hem nirxandina yek-rêzî ya bê-alokirinê dixe kar û hem jî nirxandina mîkro-batcha stûnî ya li ser `fearless_simd`. Fonksiyonên hundurîn skalerên hevpar ên PostgreSQL 19, hejmarên fire

Ew ne bi analîzer, katalog an jî motora depokirinê ve girêdayî ye; dikare bêyî girêdana bingeha daneyan bi awayê offline bixebite.

## Awayê bikaranînê

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Derbirîna sabît: 2 + 3, rasterast di beşa tenê-xwendinê de dimîne.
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

// Kêmkirina sabîtan di dema kompîlasyonê de tê temamkirin.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Nirxandina yek-rêzî: nirxên stûnan ji aliyê konteksta nirxandinê ve tên dabînkirin.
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

// Nirxandina stûnî: heman temsîla navîn mîkro-komikan parzûn dike û vektora hilbijartinê nûve dike.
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

Ji bo nimûneyeke temam, binêre `examples/expr.rs`.

## Taybetmendî

Bi xweber tu taybetmendiya dialektê nayê çalak kirin; tenê navokên skaler ên bê girêdayî dialektê û semantîka PostgreSQL tên kompîl kirin.

- `pg`: Semantîka PostgreSQL û nirxandina daxistina jêrîn.
- `mariadb`: Hesabkirina MariaDB, `ENUM`/`SET`, `YEAR`, veguherandina vektorî bo metnê, JSON û modûla `MATCH AGAINST`.
- `oracle`: Fonksiyonên taybet ên Oracle, di nav de `NVL`, `DECODE`, `TO_CHAR`, şaxên dîrokê û rêgezên normal.

Her crate-a jorîn tenê dialektê ku bi rastî tê nirxandin çalak dike; ji ber vê yekê Valkey û avakirina rûyê kontrolê derbirînên dialektê yên SQL nekompîl dikin.

## Navbir

- `ExprIr`, `ExprId`, `ExprNode`: Dareke derbirînan a rast û sade, ku tê de girêk û parametre di du parçeyên cuda de tên hilanîn; piştgiriya sabîtên `'static const` û kêmkirina di dema kompîlasyonê de dike.
- `EvalCtx`, `eval_row`: Nirxandina yek-rêzê ku li ser çarçoveya stakê ya sabît bi awayê dubare tê pêkanîn; operasyonên hesabkirinê û berawirdkirinê bîranînê veqetandî nake.
- `eval_batch`, `eval_batch_project`: Nirxandina mîkro-komikan bi awayê stûnî; parzûnkirin û projeksiyona hesabkirina `int4` SIMD bi kar tînin, `SelVec` nûve dikin û encamên lihevhatî bi nirxandina yek-rêzê çêdikin.
- `can_cast`, `type_class`: Matrîseke veguherandinê ya di dema kompîlasyonê de, ji bo cudakirina veguherandinên veşartî, veguherandinên tayînkirinê û veguherandinên eşkere.
- `FuncId`, `FUNC_BY_NAME`: Tomara fonksiyonên hundirîn ku hash-a bêkêmasî ya `phf` bi kar tîne.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Nirxînerên semantîka daxistina TiKV, ku ji bo bin-derbirînên hevpar di `ExprIr` de bîranînê dikin; aloziya wan `O(V + E)` e.
- `SchemaHint`, `ColumnHint`: Tîpên statîk ên stûn û parametreyan, hûrbîna `numeric` û rêzikên rêzkirina metnî.

## Fonksiyonên hundirîn

- Metn: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; lêgerîna binmetnê bi `memchr::memmem` tê piştgirîkirin.
- Rêgezên normal: Tenê operatorên regex ên bikarhêner-pênasekirî û fonksiyonên `regexp_*` ji `regex` û `fancy-regex` sûd werdigirin.
- Dem û UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, herwiha `uuidv4` û `uuidv7`.
- JSONB: Fonksiyonên lihevhatî bi `->`, `->>`, `#>`, `#>>`, `@>` û `?` re, ku ji aliyê `sonic-rs` ve tên piştgirîkirin.
- Hesabkirin û hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` û hwd.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mîkro-navok bi `VectorFloat32` ya TiKV re lihevhatî ne.
- Kontrolên zêdebûnê û parvekirina bi sifirê ji bo hejmarên berfirehkirî (`i8` heta `u128`) tên spartin `anydb_int`.

## Pushdownê TiKV

- `ExactPushable`: Operatorên ku semantîka wan bi TiKV re bi temamî hevaheng in, di nav de mantiqa sê-nirxî, `IS NULL`, berawirdkirina hejmarên tam û bînarên bi dirêjahiya sabît, `vec_l2_norm` û `vec_dims`.
- `GuardPushable`: Tenê piştî ku qata pêkanînê îspat dike ku şertên pêwîst hatine bicihanîn, dikare were daxistin. Operatorên xal-veqetandî daxwaz dikin ku hem operand û hem jî encam nirxên sînordar bin; parvekirina hejmarên tam daxwaz dike ku parvekar ne sifir be û parve ne zêde bibe; operatorên dûrahiya vektorî daxwaz dikin ku berhevkirina `f32` ne zêde bibe; dûrahiya kosînusê herwiha daxwaz dike ku vektor ne sifir be; `numeric` daxwaz dike ku hûrbîn ji 38 hîjeyan zêdetir nebe.
- `LocalOnly`: Operatorên ku nikarin semantîka xwe bi TiKV re hevaheng bigirin, wek veguherandina xal-veqetandî bo hejmarên tam, nirxên `numeric` ên bê sînor an ji 38 hîjeyan zêdetir, rêgezên normal `~`/`~*`, rêzikên rêzkirinê yên ne-C, `JSONB` û `INET`, herwiha literalên `Int128`/`Uint128`/`Uuid` û parametreyên nehatine şûngirtin ku kompîlera TiPB nikare wan çêbike.

## Semantîk

- Mantiqa sê-nirxî: `AND` û `OR` piştgirî didin nirxandina kurtkirî; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` û `NULLIF` semantîka PostgreSQL dişopînin.
- Zêdebûn `22003` vedigere; parvekirina bi sifirê `22012` vedigere.
- Parzûnkirina komî tenê rêzên ku encama wan `TRUE` e dihêle; vektorên hilbijartinê yên heyî bi operasyona AND-a bitî tên veguherandin.
