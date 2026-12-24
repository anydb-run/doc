# anydb_expr

La skalar-ekspresia kernelo de pura komputado de anydb.

La esprimo estas kompilita al plata tranĉaĵo de `ExprIr`; la sama meza reprezentado antaŭenigas kaj senalokigan unu-linian taksadon kaj kolumnan mikropaketan taksadon bazitan sur `fearless_simd`. La enkonstruitaj funkcioj kovras oftajn skalarajn funkciojn de PostgreSQL 19, vastigitajn entjerojn kaj JSONB.

Ĝi ne dependas de analizilo, katalogo aŭ stokmaŝino, kaj povas funkcii senrete sen datumbaza konekto.

## Uzo

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanta esprimo: 2 + 3, rekte loĝanta en nur-lega sekcio.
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

// Konstanta faldo estas farata dum kompilado.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Unu-vica taksaĵo: la kolumnaj valoroj liveras la taksaĵkunteksto.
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

// Kolumna taksado: la sama meza reprezentado filtras mikropaketojn kaj ĝisdatigas la elektovektoron.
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

Por kompleta ekzemplo, vidu `examples/expr.rs`.

## Trajtoj

Defaŭte neniu dialekta trairo estas aktivigita; nur dialektomsendependaj skalaraj kernoj kaj la semantiko de PostgreSQL estas kompilitaj.

- `pg`: la semantiko de PostgreSQL kaj la decido pri subpuŝado.
- `mariadb`: aritmetiko de MariaDB, `ENUM`/`SET`, `YEAR`, vektoraj tekstilligoj, JSON kaj la modulo `MATCH AGAINST`.
- `oracle`: Oracle-specifaj funkcioj, inkluzive de `NVL`, `DECODE`, `TO_CHAR`, datumoj kaj regularaj esprimoj.

Ĉiu supra crate aktivigas nur la dialekton, kiun ĝi efektive taksas; tial Valkey kaj la konstruoj de la kontrola tavolo ne kompilas SQL-dialektajn esprimojn.

## Interfacoj

- `ExprIr`, `ExprId`, `ExprNode`: plata esprima arbo, en kiu nodoj kaj parametroj estas konservataj en du apartaj tranĉaĵoj, subtenante `'static const`-konstantojn kaj kompiladan faladon.
- `EvalCtx`, `eval_row`: unu-linia taksado iteracie plenumata sur fiksa stakkuadro; aritmetikaj kaj komparaj operacioj ne alokas memoron.
- `eval_batch`, `eval_batch_project`: kolumna mikropaketa taksado; filtrado kaj `int4`-aritmetika projekciado uzas SIMD, ĝisdatigas `SelVec` kaj generas rezultojn kongruajn kun unu-linia taksado.
- `can_cast`, `type_class`: kompilada transformmatrico por distingi inter implicitaj, asignaj kaj eksplicitaj transformoj.
- `FuncId`, `FUNC_BY_NAME`: registro de enkonstruitaj funkcioj uzanta perfektan hashadon de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: decidiloj por la subpuŝa semantiko de TiKV, kiuj memorigas komunajn subesprimojn en `ExprIr` kun komplekseco `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statikaj tipoj de kolumnoj kaj parametroj, precizeco de `numeric` kaj ordigreguloj por teksto.

## Enkonstruitaj funkcioj

- Ŝnuroj: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; subŝnura serĉado estas subtenata de `memchr::memmem`.
- Regularaj esprimoj: nur uzant-difinitaj regex-operacioj kaj funkcioj `regexp_*` uzas `regex` kaj `fancy-regex`.
- Dato kaj UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kaj `uuidv4` kaj `uuidv7`.
- JSONB: funkcioj respondaj al `->`, `->>`, `#>`, `#>>`, `@>` kaj `?`, subtenataj de `sonic-rs`.
- Matematiko kaj hasado: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ktp.
- Vektoroj: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; la mikrokerno kongruas kun `VectorFloat32` de TiKV.
- Kontroloj pri superfluo kaj divido per nulo por vastigitaj entjeroj (de `i8` ĝis `u128`) estas transdonitaj al `anydb_int`.

## Puŝsubigo al TiKV

- `ExactPushable`: operacioj semantike tute ekvivalentaj al TiKV, inkluzive de tri-valora logiko, `IS NULL`, komparoj de entjeroj kaj binaroj kun fiksa longo, `vec_l2_norm` kaj `vec_dims`.
- `GuardPushable`: povas esti subpuŝata nur post kiam la plenuma tavolo pruvas, ke la bezonataj kondiĉoj estas plenumitaj. Floskomparaj operacioj postulas, ke operandoj kaj rezultoj estu finiaj; entjera divido postulas, ke la dividanto ne estu nulo kaj la kvociento ne superfluu; vektoraj distancoperacioj postulas, ke la sumado de `f32` ne superfluu; la kosinusa distanco ankaŭ postulas, ke la vektoro ne estu nula; `numeric` postulas, ke la precizeco ne superu 38 ciferojn.
- `LocalOnly`: operacioj, kiuj ne povas konservi semantikan kongruecon kun TiKV, kiel transformoj de flosnumeroj al entjeroj, `numeric`-valoroj sen limo aŭ super 38 ciferoj, regularaj esprimoj `~`/`~*`, ordigreguloj ne bazitaj sur C, `JSONB` kaj `INET`, kaj `Int128`/`Uint128`/`Uuid`-konstantoj kaj neanstataŭigitaj parametroj, kiujn la kompililo de TiPB ne povas generi.

## Semantiko

- Tri-valora logiko: `AND` kaj `OR` subtenas mallongan taksadon; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` kaj `NULLIF` sekvas la semantikon de PostgreSQL.
- Superfluo revenigas `22003`; divido per nulo revenigas `22012`.
- Plataĵa filtrado konservas nur la vicojn, kies rezulto estas `TRUE`; la ekzistanta elektovektoro estas bitve kaj-operaciata.
