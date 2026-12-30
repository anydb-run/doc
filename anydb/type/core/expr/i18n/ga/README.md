# anydb_expr

Croíl ríomhaireachta ghlan na dcomhartha scailiúla de anydb.

Déantar slonnanna a chomhlánú i sliseadh cothrom d’`ExprIr`; cuireann an léiriú idirmheánach céanna an luacháil aon-línne gan alocáil chun cinn, agus an luacháil mhicreabhaisc cholúin atá bunaithe ar `fearless_simd` freisin. Clúdaíonn na feidhmeanna ionsuithe na scálacha PostgreSQL 19 coitianta, na slánuimhreacha leathnaithe agus JSONB.

Ní bhraitheann sé ar ghearthaire, ar chatalog nó ar inniúl stórála, agus féadfaidh sé rith as líne gan nasc bunachair sonraí.

## Úsáid

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Slonn tairiseach: 2 + 3, atá suite go díreach i rannán inléite-amháin.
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

// Déantar pléascadh tairiseach ag an am comhlánaigh.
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

// Luacháil cholúin: déanann an léiriú idirmheánach céanna micreabhaisc a scagadh agus an veicteoir roghnúcháin a nuashonrú.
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

Féach `examples/expr.rs` le haghaidh sampla iomláin.

## Gnéithe

Ní ghníomhachtar aon ghné deasghnátha go réamhshocraithe; ní chomhlánaítear ach na croíthe scálacha neamhspleácha ar dheasghnath agus ciall PostgreSQL.

- `pg`: ciall PostgreSQL agus cinneadh faoi phutáil síos.
- `mariadb`: airímhéadacht MariaDB, `ENUM`/`SET`, `YEAR`, aistriúcháin téacs veicteora, JSON agus an modúl `MATCH AGAINST`.
- `oracle`: feidhmeanna ar leith d’Oracle, lena n-áirítear `NVL`, `DECODE`, `TO_CHAR`, dátaí agus ciseal na n-imoibrithe rialtacha.

Ní ghníomhachtann gach crate suasghuaileach ach an deasghnath a úsáideann sé i ndáiríre le luacháil; mar sin, ní chomhlánóidh tógálacha Valkey agus an phláinéid rialaithe slonna deasghnátha SQL.

## Comhéadain

- `ExprIr`, `ExprId`, `ExprNode`: crann slonna cothrom ina bhfuil na nóid agus na paraiméadair stóráilte i dhá shliseadh ar leith, agus a thacaíonn le tairisigh `'static const` agus le pléascadh ag an am comhlánaigh.
- `EvalCtx`, `eval_row`: luacháil aon-línne a fheidhmithear go heitearach ar fhramma staca seasta; ní dhéanann oibríochtaí airímhéadaigh ná comparáide aon alocáil chuimhne.
- `eval_batch`, `eval_batch_project`: luacháil mhicreabhaisc cholúin; úsáideann scagadh agus teilgin airímhéadaigh `int4` SIMD, nuashonraíonn siad `SelVec`, agus gineann siad torthaí ar aon dul le luacháil aon-línne.
- `can_cast`, `type_class`: maitrís aistrithe ag an am comhlánaigh chun idirdhealú a dhéanamh idir aistrithe folaite, aistrithe leithdháilte agus aistrithe follasacha.
- `FuncId`, `FUNC_BY_NAME`: clár feidhmeanna ionsuithe a úsáideann mhaighnéad foirfe `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: cinntitheoirí do chiall putála síos TiKV, a dhéanann cuimhneamh ar fho-slonna choiteanna in `ExprIr`, le castacht `O(V + E)`.
- `SchemaHint`, `ColumnHint`: cineálacha statacha colún agus paraiméadar, cruinneas `numeric` agus rialacha ordaithe téacs.

## Feidhmeanna ionsuithe

- Teachtaireachtaí: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; soláthraíonn `memchr::memmem` tacaíocht do lorg fo-theachtaire.
- Imoibrithe rialtacha: ní úsáideann ach oibreoirí regex a shainíonn an t-úsáideoir agus na feidhmeanna `regexp_*` na leabharlanna `regex` agus `fancy-regex`.
- Am agus UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, chomh maith le `uuidv4` agus `uuidv7`.
- JSONB: feidhmeanna a fhreagraíonn do `->`, `->>`, `#>`, `#>>`, `@>` agus `?`, a bhfuil tacaíocht ag baint leo ó `sonic-rs`.
- Matamaitic agus hasaing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` agus eile.
- Veicteoirí: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; tá an micreacróinn comhsheasmhach le `VectorFloat32` TiKV.
- Seoltaítear seiceálacha rósháraithe agus roinnte le nialas do shlánuimhreacha leathnaithe (`i8` go `u128`) do `anydb_int`.

## TiKV pushdown

- `ExactPushable`: oibreoirí atá go hiomlán coibhéiseach ó thaobh chiall de le TiKV, lena n-áirítear loighic thríluach, `IS NULL`, comparáidí slánuimhreacha agus bhinéid fadseasta, `vec_l2_norm` agus `vec_dims`.
- `GuardPushable`: ní féidir iad a phutáil síos ach tar éis don leibhéal feidhmiúcháin cruthú go gcomhlíontar na coinníollacha riachtanacha. I gcás oibreoirí slonnra, caithfidh an comhroinn, an fractán agus an toradh a bheith teoranta; i gcás roinnte slánuimhreacha, caithfidh an roinnteoir a bheith neamh-nialasach agus caithfidh an cóimheas gan rósháruithe; i gcás oibreoirí fad veicteora, caithfidh achiphearsa `f32` gan rósháruithe; i gcás fad chosaine, caithfidh an veicteoir a bheith neamh-nialasach freisin; agus i gcás `numeric`, caithfidh an cruinneas a bheith 38 shúil nó níos lú.
- `LocalOnly`: oibreoirí nach féidir a choinneáil comhsheasmhach ó thaobh chiall de le TiKV, amhail aistriú ó shlonnra go slánuimhir, luachanna `numeric` gan teorainn nó os cionn 38 shúil, na himoibrithe rialtacha `~`/`~*`, rialacha ordaithe nach C iad, `JSONB` agus `INET`, chomh maith le litreacha `Int128`/`Uint128`/`Uuid` agus paraiméadair neamhshubstitiúite nach féidir le comhlánaí TiPB a ghiniúint.

## Semantach

- Loighic thríluach: tacaíonn `AND` agus `OR` le luacháil ghearrchiorcaigh; leanann `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` agus `NULLIF` chiall PostgreSQL.
- Filíonn `22003` i gcás rósháraithe; filíonn `22012` i gcás roinnte le nialas.
- Le linn scagadh mórthimthriallach, ní choinnítear ach na hordoí a bhfuil a dtorthaí `TRUE`; déantar AND bit ar an veicteoir roghnúcháin atá ann cheana.
