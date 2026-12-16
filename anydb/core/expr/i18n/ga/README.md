# anydb_expr

Croíl ríomhaireachta ghlan na dcomhartha scailiúla de anydb.

Díorthaítear comharthaí ina slis fhuadach de `ExprIr`; is é an IR céanna a threasaíonn athbhreithniú aon-rlíne gan aon alocáil agus athbhreithniú micreabháite colúnach bunaithe ar `fearless_simd`. Cuimsíonn na feidhmeanna suiteacha scaláir coitianta PostgreSQL 19, slánuimhriúí leathnaithe, agus JSONB.

Níl spleoche aige le parser, catalóg, nó innil stórála, agus is féidir léi rith as líne gan ceangal le bunadán.

## Úsáid

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Comhartha tairiseach: 2 + 3, suite díreach sa gceannach amháin-léamh.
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

// Déantar an fhuilseáil tairiseach ag am díorthaithe.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Athbhreithniú aon-rlíne: soláthraítear luachanna colúin ag comhthéacs athbhreithnithe.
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

// Athbhreithniú colúnach: scagann an IR céanna micreabháit agus nuashocraíonn sé an veictear rogha.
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

Féach `examples/expr.rs` do shampla iomlán.

## Gnéithe

De ghnáth, níl aon ghné theangaíneacha gníomhaithe; díorthaítear an croíl scailiúil neamh-theangaíneach agus céimithe PostgreSQL amháin.

- `pg`: Céimithe PostgreSQL agus cinntí brú síos.
- `mariadb`: Airmiacaíocht MariaDB, `ENUM`/`SET`, `YEAR`, claoiú téacs veicteara, JSON, agus an t-aonad `MATCH AGAINST`.
- `oracle`: Feidhmeanna ar leith do Oracle, lena n-áirítear `NVL`, `DECODE`, `TO_CHAR`, bealaí dáta agus slonn rialta.

Ní chumasaíonn gach crithe aníos ach na dialaigh a mhéadaíonn sé go díreach; ní chomhchláraíonn tógáil Valkey agus tógáil an phláin chearthach sloinn dialaí SQL mar sin.

## Comhéadain

- `ExprIr`, `ExprId`, `ExprNode`: crann sloinn cothrom ina bhfuil nóid agus argóintí stóráilte in dhá shliosán ar leith, ag tacaíocht do thairisigh `'static const` agus do fhillte ag am comhchlárúcháin.
- `EvalCtx`, `eval_row`: meastóireacht aon-róigh a dhéantar go hailtreach ar fhráma seasta stack; ní dhéanann arithmeitic ná comparáidí aon leithdháileadh.
- `eval_batch`, `eval_batch_project`: meastóireacht mhicre-bhata cothrománach; úsáideann scagadh agus teilgin arithmeice `int4` SIMD, nuashonraíonn siad an `SelVec`, agus táirgeann siad torthaí atá comhsheasmhach le meastóireacht aon-róigh.
- `can_cast`, `type_class`: maitrís chomhchlárúcháin ag am comhchlárúcháin a dhéanann idirdhealú idir castaí neamhshoiléire, castaí comhordaithe, agus castaí follasacha.
- `FuncId`, `FUNC_BY_NAME`: clár feidhmeanna ionsuithe a úsáideann hashtáil foirfe `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: cinntiú sémantacha TiKV pushdown, méamaithe thar fho-sloinn choitianta in `ExprIr` le castacht `O(V + E)`.
- `SchemaHint`, `ColumnHint`: cineál statach, cruinneas `numeric`, agus comhordú téacs do cholúin agus do pharaiméadair.

## Feidhmeanna ionsuithe

- Teachtaí: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; tá cuardach fotheachtaí bunaithe ar `memchr::memmem`.
- Slite rialta: ní úsáideann ach oibreoirí regex sainithe ag an úsáideoir agus feidhmeanna `regexp_*` na crithe `regex` agus `fancy-regex`.
- Am agus UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, chomh maith le `uuidv4` agus `uuidv7`.
- JSONB: feidhmeanna a fhreagraíonn do `->`, `->>`, `#>`, `#>>`, `@>`, agus `?`, bunaithe ar `sonic-rs`.
- Matamaitic agus hashtáil: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, agus níos mó.
- Veicteoirí: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; tá an micre-thráin chomhsheasmhach le `VectorFloat32` TiKV.
- Deileactaítear seiceálacha rósháraithe agus roinnte le nialas do shlánuimhreacha leathnaithe (`i8` go `u128`) do `anydb_int`.

## TiKV pushdown

- `ExactPushable`: oibreoirí a bhfuil a sémantach go hiomlán coibhéis le TiKV, lena n-áirítear loighic thríluach, `IS NULL`, comparáidí slánuimhreacha agus binéid fadseasta, `vec_l2_norm`, agus `vec_dims`.
- `GuardPushable`: ní féidir a bhrú ach tar éis don sraith feidhmithe na coinníollacha riachtanacha a chruthú. Teastaíonn ó oibreoirí pointe-flotach go mbeidh na hionchuir agus na torthaí teoranta; teastaíonn ó roinnt slánuimhreacha go mbeidh an t-idirghabhálaí neamh-nialasach agus nach sáraíonn an comhráth; teastaíonn ó oibreoirí fad-veicteora nach sáraíonn carnadh `f32`; teastaíonn ó dháileadh cosain, ina theagmháil, veicteoirí neamh-nialasacha; teastaíonn ó `numeric` nach sáraíonn cruinneas 38 shiffre.
- `LocalOnly`: oibreoirí nach féidir a choinneáil comhsheasmhach le TiKV, amhail tiontú ó phointe-flotach go slánuimhir, luachanna `numeric` gan theorainn nó níos mó ná 38 shiffre, regex `~`/`~*`, collation nach bhfuil C, `JSONB`, agus `INET`, chomh maith le litirigh `Int128`/`Uint128`/`Uuid` agus paraiméadair neamhsholáthraithe nach féidir le compiléir TiPB a eisiúint.

## Semantach

- Loighic tríluach: gearrchiorcaíonn `AND` agus `OR`; leanann `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, agus `NULLIF` semantach PostgreSQL.
- Ar ais `22003` i gcás rósháraithe; ar ais `22012` i gcás roinnt le nialas.
- Coinníonn scagadh buidhne na rónna amháin a bhfuil `TRUE` mar thoradh orthu; déantar an fhearainn roghnaithe atá ann cheana a thrasnú go bitwise.
