# anydb_expr

Croí sloinnithe scálacha ríofa do anydb.

Comhchlódaítear sloinnithe ina ngearrthóga cothrom `ExprIr`; stiúraíonn an IR céanna luacháil aonráite gan leithdháileadh agus luacháil mhicribhacain cholúin ar bhonn `fearless_simd`. Clúdaíonn feidhmeanna ionsúite na scálacha coitianta, na slánuimhreacha leathnaithe agus JSONB i bPostgreSQL 19.

Ní bhraitheann sé ar bhréamhaire, ar chlárlár ná ar inneall stórála; is féidir é a rith as líne gan nasc le bunachar sonraí.

## Úsáid

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Sloinnithe tairiseacha: 2 + 3, á gcoinneáil go díreach i ngnáth amháin-léamh.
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

// Déantar fillte tairiseach ag an am comhchlódaithe.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Luacháil aonráite: soláthraítear luachanna na gcolún ón gcomhthéacs luachála.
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

// Luacháil cholúin: scagann an IR céanna micribhacain agus nuashonraíonn sé an veicteoir roghnúcháin.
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

Feictear sampla iomlán in `examples/expr.rs`.

## Gnéithe

Ar bhonn réamhshocraithe, níl aon ghné theangaíochta ar chumas; ní chomhchlódaítear ach an croí scálach neamhspleách ar theangaíocht agus chiall PostgreSQL.

- `pg`: Ciall PostgreSQL agus cinneadh faoi phutáil síos.
- `mariadb`: Aritiméitic MariaDB, `ENUM`/`SET`, `YEAR`, aistriúcháin theicstí veicteora, JSON agus modúl `MATCH AGAINST`.
- `oracle`: Feidhmeanna ar leith d'Oracle, lena n-áirítear `NVL`, `DECODE`, `TO_CHAR`, roinn dháta agus roinn rialta.

Ní chuireann crateanna uachtair ar chumas ach an teangaíocht a úsáideann siad i ndáiríre le haghaidh luachála; mar sin, ní chomhchlódaítear sloinnithe teangaíochta SQL i Valkey ná i dtógálacha an aghaidh rialaithe.

## Eangair

- `ExprIr`, `ExprId`, `ExprNode`: Crann sloinnithe cothrom ina bhfuil na nóid agus na paraiméadair stóráilte i ngearrthóga ar leith; tacaíonn sé le tairisigh `const` `'static` agus le fillte ag an am comhchlódaithe.
- `EvalCtx`, `eval_row`: Luacháil aonráite a fheidhmíonn trí itearacht le fráma staca seasta; ní dhéantar aon leithdháileadh ar aritiméitic ná ar chomparáidí.
- `eval_batch`, `eval_batch_project`: Luacháil mhicribhacain cholúin; scagadh agus próiseáil aritiméiteach `int4` trí SIMD, nuashonrú `SelVec`, toradh comhsheasmhach le luacháil aonráite.
- `can_cast`, `type_class`: Maitrís aistrithe ag an am comhchlódaithe a dhéanann idirdhealú idir aistrithe docht, aistrithe leabhairt agus aistrithe follasacha.
- `FuncId`, `FUNC_BY_NAME`: Clár feidhmeanna ionsúite le haslannadh foirfe `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Cinneadh ciall putála síos TiKV; déantar cuimhneamh ar fho-shloinnithe coiteanna `ExprIr`, castacht `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Cineál statach colún agus paraiméadair, cruinneas `numeric` agus rialacha ordaithe teicst.

## Feidhmeanna ionsúite

- Teicst: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; cuardach fo-theicstí bunaithe ar `memchr::memmem`.
- Rialta rialta: Ní úsáideann ach oibreoirí rialta rialta an úsáideora agus feidhmeanna `regexp_*` an `regex` agus `fancy-regex`.
- Am agus UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ina theannta sin `uuidv4` agus `uuidv7`.
- JSONB: Feidhmeanna a fhreagraíonn do `->`, `->>`, `#>`, `#>>`, `@>`, `?`, bunaithe ar `sonic-rs`.
- Matamaitic agus haslannadh: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` agus eile.
- Veicteoirí: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; tá an micrúchroí comhsheasmhach le `VectorFloat32` TiKV.
- Fógarthar `anydb_int` a dhéanann seiceálacha rósháraithe agus roinnte le nialas do na slánuimhreacha leathnaithe ó `i8` go `u128`.

## Putáil síos TiKV

- `ExactPushable`: Oibreoirí a bhfuil a gciall go hiomlán coibhéiseach le loighic thríluach, `IS NULL`, comparáidí slánuimhreacha agus bhinéideacha fadseasta, `vec_l2_norm` agus `vec_dims`.
- `GuardPushable`: Ní féidir iad a phutáil síos go dtí go gcruthófar coinníollacha ag an leibhéal feidhmiúcháin. Maidir le hoibreoirí fhlótacha, ní mór na n-oiríon agus an toradh a bheith teoranta; maidir le roinnt slánuimhreacha, ní mór an t-idivisor a bheith neamhnialasach agus an cuos gan rósháruithe; maidir le fad veicteora, ní mór nach n-éireoidh leasachán `f32` thar a bhfeidhm; maidir le fad cosainéasach, ní mór veicteoir neamhnialasach freisin; maidir le `numeric`, ní mór cruinneas nach sáróidh 38.
- `LocalOnly`: Oibreoirí nach féidir a choinneáil comhsheasmhach le TiKV: aistriú fhlótach go slánuimhir, `numeric` gan theorainn nó thar 38 shuíl, oibreoirí rialta `~`/`~*`, rialacha ordaithe nach C iad, `JSONB` agus `INET`; ina theannta sin, litearaigh `Int128`/`Uint128`/`Uuid` agus paraiméadair neamh-sholáthraithe nach féidir le comhéadan TiPB a chur i bhfeidhm.

## Ciall

- Loighic thríluach: gearrshnáithín ag `AND` agus `OR`; tá `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` comhsheasmhach le PostgreSQL.
- Artais `22003` i gcás rósháraithe agus `22012` i gcás roinnte le nialas.
- Le linn scagadh bhaitsithe, ní choinnítear ach na línte a bhfuil toradh `TRUE` acu; déantar comhtharlú bitbit ar na veicteoirí roghnúcháin atá ann cheana.
