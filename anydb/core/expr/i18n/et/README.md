# anydb_expr

anydb puhtalt arvutuslik skalarväljendite tuum.

Väljendid kompileeritakse lamedaks viiluks `ExprIr`; sama IR juhib üheaegselt nii null-eraldusega üheridaalist hindamist kui ka `fearless_simd`-põhist veerulist mikropartiihindamist. Sisemised funktsioonid hõlmavad PostgreSQL 19 levinud skalarfunktsioone, laiendatud täisarve ja JSONB-d.

Ei sõltu parserist, kataloogist ega salvestusmootorist; töötab ka väljaspool andmebaasiühendust.

## Kasutamine

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantne väljend: 2 + 3, paigutatakse otse ainult-lugemissegmendi.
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

// Konstantide kokkutõmbamine toimub kompileerimisaeg.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Üheridaalne hindamine: veeruväärtused annab ette hindamiskontekst.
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

// Veeruline hindamine: sama IR filtreerib mikropartii ja uuendab valikvektorit.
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

Täielik näide on failis `examples/expr.rs`.

## Omadused

Vaikimisi ei aktiveerita ühtegi dialektiomadust; kompileeritakse ainult dialektisõltumatud skalar-tuumad ja PostgreSQL-i semantika.

- `pg`: PostgreSQL-i semantika ja allapoole suunamise kontroll.
- `mariadb`: MariaDB aritmeetika, `ENUM`/`SET`, `YEAR`, vektori tekstikonversioon, JSON ja `MATCH AGAINST` moodul.
- `oracle`: Oracle'i spetsiaalsed funktsioonid, sealhulgas `NVL`, `DECODE`, `TO_CHAR`, kuupäevad ja regulaaravaldiste harud.

Iga ülempiiri crate aktiveerib ainult need diale

## Liides

- `ExprIr`, `ExprId`, `ExprNode`: loomuline avalduspuu, kus sõlmid ja parameetrid on salvestatud eraldiseisvates lõigudes; toetab `'static const` konstante ja kordistajaaja kokkupakkumist.
- `EvalCtx`, `eval_row`: ühe rea väärtustamine, täidab fikseeritud stackiraami iteraatiivselt; aritmeetika ja võrdlused ei eralda mälumaakreid.
- `eval_batch`, `eval_batch_project`: veergu baasenev mikrosaadete väärtustamine; filtreerimine ja `int4` aritmeetiline projekteerimine kasutavad SIMD-i, uuendavad `SelVec`-i; tulemused vastavad ühe rea väärtustamisele.
- `can_cast`, `type_class`: kordistajaaja teisendusmaatriks, eristab implitsiitset, määramis- ja silpsitset teisendust.
- `FuncId`, `FUNC_BY_NAME`: sisseehitatud funktsioonide registr `phf` täiusliku hajutamise baasil.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV allajumise semantika määramine; memoiseerimine `ExprIr` ühiste alamavalduste järgi, keerukus `O(V + E)`.
- `SchemaHint`, `ColumnHint`: veergude ja parameetrite staatiline tüüp, `numeric` täpsus ja teksti sortimisreegel.

## Sisseehitatud funktsioonid

- Tingemärgid: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alamtringkiritta otsing põhineb `memchr::memmem`-il.
- Regulaaravaldused: ainult kasutaja regulaaravalduse operaatorid ja `regexp_*` funktsioonid kasutavad `regex`-i ja `fancy-regex`-i.
- Aeg ja UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` ning `uuidv4`, `uuidv7`.
- JSONB: funktsioonid, mis vastavad operaatoritele `->`, `->>`, `#>`, `#>>`, `@>`, `?`, põhineb `sonic-rs`-il.
- Matemaatika ja hajutamine: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` jne.
- Vektorid: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrotuum vastab TiKV `VectorFloat32`-le.
- Laiendatud täisarvude `i8` kuni `u128` ületus- ja nulliga jagamise kontroll on delegitud `anydb_int`-ile.

## TiKV allajumiss

- `ExactPushable`: operaatorid, mille semantika on täielikult ekvivalentne – kolmväärtuslik loogika, `IS NULL`, täisarvude ja fikse pikkusega binaarse võrdlemine, `vec_l2_norm` ja `vec_dims`.
- `GuardPushable`: allajumiss on lubatud alles pärast täitekihi poolt tingimuste tõestamist. Hävivajalised operaatorid nõuavad, et operaandid ja tulemus oleksid lõplikud; täisarvu jagamine nõuab mittenull jagajat ja et jagu ei üle; vektori kaugus nõuab, et `f32` kogumine ei üle; siinusekaugus nõuab lisaks mittenull vektorit; `numeric` nõuab täpsust, mis ei ületa 38.
- `LocalOnly`: operaatorid, mida TiKV-ga sünkroonis hoida ei saa – hävivajaliste täisarvudeks teisendamine, piiramata või 38+ bitine `numeric`, regulaaravaldused `~`/`~*`, mitte-C sortimisreegel, `JSONB` ja `INET` –, samuti TiPB kordistaja jaoks rakendamatud `Int128`/`Uint128`/`Uuid` konstandid ja asendamata parameetrid.

## Semantika

- Kolmväärtuslik loogika: `AND` ja `OR` lühisüntaksiga; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` vastavad PostgreSQL-ile.
- Ületus tagastab `22003`, nulliga jagamine tagastab `22012`.
- Partitsioneeritud filtreerimine hoiab ainult reaid, mille tulemus on `TRUE`; olemasolev valikvektor tehakse bitikaupa lõike.
