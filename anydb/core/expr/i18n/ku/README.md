# anydb_expr

Navenda derbirînên skaler a hesabkirina paqij a anydb.

Derbirîn tên kompîlekirin bo parçeyeke rast a `ExprIr`; heman IR hem nirxandina yek-rêzî ya bê veqetandina bîranînê û hem jî nirxandina mîkro-komên stûnî ya li ser `fearless_simd` dimeşîne. Fonksiyonên hundirîn skalerên hevpar ên PostgreSQL 19, hejmarên berfirehkirî û JSONB dihewînin.

Ew tu girêdayîbûnek bi parser, katalog an jî motora depokirinê re nîne û dikare bêyî girêdana bingehdaneyê ji derve bixe ka.

## Bikaranîn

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

// Nirxandina stûnî: heman IR mîkro-komekê parzûn dike û vektora hilbijartinê nû dike.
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

Bo nimûneyeke temam, binêre `examples/expr.rs`.

## Taybetmendî

Bi awayê bingehîn, tu taybetmendiyên dialektan nayên çalak kirin; tenê navenda skaler a bê girêdayîbûna dialektê û semantîka PostgreSQL tên kompîlekirin.

- `pg`: Semantîka PostgreSQL û diyarkirina pushdown.
- `mariadb`: Hesabkirina MariaDB, `ENUM`/`SET`, `YEAR`, veguherandina metna vektorî, JSON û modula `MATCH AGAINST`.
- `oracle`: Fonksiyonên taybet ên Oracle, di nav de `NVL`, `DECODE`, `TO_CHAR`, û şaxên dîrok û îfadeyên asayî.

Her crateya jorve tenê ew dialektên ku bi rastî dinirxîne çalak dike; ji ber vê yekê, avakirinên Valkey û planea kontrolê derbirînên dialektên SQLê kompile nakin.

## Navbir

- `ExprIr`, `ExprId`, `ExprNode`: darikeke ekspresyonê ya rast ku tê de girêk û arguman di du sliceyên cuda de tên hilanîn; ew sabîteyên `'static const` û komkirina di dema kompilasyonê de piştgirî dike.
- `EvalCtx`, `eval_row`: nirxandina yek-rêzî ku bi awayekî dubareker li ser frameyeke stackê ya sabît tê pêkanîn; hesabkirin û berawirdkirin tu veqetandin çênakin.
- `eval_batch`, `eval_batch_project`: nirxandina mîkro-batçê ya stûnî; parzûnkirin û projeksiyonên hesabkirinê yên `int4` SIMDê bi kar tînin, `SelVec` nû dikin û encamên lihevhatî bi nirxandina yek-rêzî re hilberînin.
- `can_cast`, `type_class`: matrîseke veguherandinê ya dema kompilasyonê ku veguherandinên veşartî, taybetmendî û eşkere ji hev cuda dike.
- `FuncId`, `FUNC_BY_NAME`: tomarahiya fonksiyonên hundirîn ku hashinga bêkêmasî ya `phf` bi kar tîne.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: diyarkirina semantîka pushdownê ya TiKV, ku li ser bin-ekspresyonên hevpar di `ExprIr` de bi alozbûna `O(V + E)` tê memoizekirin.
- `SchemaHint`, `ColumnHint`: cureya statîk, rastbûna `numeric` û hevgirtina nivîsê ji bo stûn û parametran.

## Fonksiyonên hundirîn

- Strîng: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; lêgerîna binstrîngê bi `memchr::memmem` tê piştgirîkirin.
- Rêjûlên normal: tenê operatorên regexê yên ji aliyê bikarhêner ve hatine diyarkirin û fonksiyonên `regexp_*` `regex` û `fancy-regex` bi kar tînin.
- Dem û UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, herwiha `uuidv4` û `uuidv7`.
- JSONB: fonksiyonên lihevhatî bi `->`, `->>`, `#>`, `#>>`, `@>`, û `?` re, ku bi `sonic-rs` tên piştgirîkirin.
- Matematîk û hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, û hîn zêdetir.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mîkro-kernê bi `VectorFloat32` ya TiKV re lihevhatî ye.
- Kontrolên zêdebûnê û parvekirina bi sifirê ji bo hejmarên berfirehkirî (`i8` heta `u128`) tên spartin `anydb_int`.

## Pushdownê TiKV

- `ExactPushable`: operatorên ku semantîka wan bi TiKV re bi tevahî wekhev e, di nav de mantiqa sê-nirxî, `IS NULL`, berawirdkirinên hejmarî û binaryên bi dirêjahiya sabît, `vec_l2_norm`, û `vec_dims`.
- `GuardPushable`: tenê piştî ku qata çalakirinê şertên pêwîst îspat dike, dikare were şandin. Operatorên hejmarên xwedî nokta divê operand û encamên wan dawîdar bin; dabeşkirina hejmarên tam divê dabeşkerê ne-sifir û qismeteke ku zêde dernekeve hebe; operatorên dûrahiya vektoran divê komkirina `f32` zêde dernekeve; dûrahiya kosînusê herwiha vektorên ne-sifir dixwaze; divê rastbûna `numeric` ji 38 xaneyan zêdetir nebe.
- `LocalOnly`: operatorên ku nikarin bi TiKV re hevaheng bimînin, wek veguherandina xwedî-nokta bo hejmarên tam, nirxên `numeric` ên bê sînor an ji 38 xaneyan zêdetir, regex `~`/`~*`, collationên ne-C, `JSONB` û `INET`, herwiha literalên `Int128`/`Uint128`/`Uuid` û parametreyên ne-guherandî ku kompîlatora TiPB nikare wan derxe.

## Semantîk

- Lojîka sê-nirxî: `AND` û `OR` kurt-dorpêç dikin; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` û `NULLIF` li gorî semantîka PostgreSQL dixebitin.
- Zêde derketin `22003` vedigere; dabeşkirina bi sifir re `22012` vedigere.
- Fîlterkirina komî tenê rêzên ku encama wan `TRUE` e diparêze; vektoreke hilbijartinê ya heyî bi awayê bitî tê perçiqandin.
