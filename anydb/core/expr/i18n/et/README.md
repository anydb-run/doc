# anydb_expr

anydb-i puhasarvutuslik skalaarväljendite tuum.

Väljendid kompileeritakse `ExprIr`i tasaseks lõikuks; sama IR juhatab nii null-eralduseta ühe rea hindamist kui ka `fearless_simd`-põhist veergude mikropartii hindamist. Sisseehitatud funktsioonid hõlmavad tavalisi PostgreSQL 19 skalaare, laiendatud täisarve ja JSONB-d.

Selles pole sõltuvust parserist, kataloogist ega salvestusmootorist ning see töötab offline-režiimis ilma andmebaasiühenduseta.

## Kasutamine

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantne väljend: 2 + 3, asub otse lugemisainetes segmendis.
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

// Konstantide kokkuklapimine toimub kompileerimise ajal.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Ühe rea hindamine: veergude väärtused antakse hindamiskonteksti kaudu.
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

// Veergude hindamine: sama IR filtreerib mikropartii ja uuendab valikvektorit.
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

Täieliku näite jaoks vaata `examples/expr.rs`-i.

## Omadused

Vaikevalikus pole ühtegi dialekti omadust lubatud; kompileeritakse ainult dialektisõltumatu skalaar-tuum ja PostgreSQL semantika.

- `pg`: PostgreSQL semantika ja pushdowni määramine.
- `mariadb`: MariaDB aritmeetika, `ENUM`/`SET`, `YEAR`, vektori teksti teisendus, JSON ja `MATCH AGAINST` moodul.
- `oracle`: Oracle'ile omased funktsioonid, sealhulgas `NVL`, `DECODE`, `TO_CHAR`, kuupäeva- ja regulaaravaldiste harud.

Iga ülesvoopoolne kraan võimaldab ainult neid dialekke, mida see tegelikult hindab; seetõttu ei kompileeri Valkey ega juhttasandi ehitised SQL-dialekti väljendeid.

## Liidesed

- `ExprIr`, `ExprId`, `ExprNode`: tasane väljendipuu, milles sõlmed ja argumendid on salvestatud kahes eraldi viilus, toetades `'static const` konstante ja kompilatsiooniaegset konstantide foldimist.
- `EvalCtx`, `eval_row`: üheridaalne hindamine, mida täidetakse iteratiivselt fikseeritud virna raamis; aritmeetika ja võrdlused ei teosta ühtegi mäluallotust.
- `eval_batch`, `eval_batch_project`: veergude mikroparti hindamine; filtreerimine ja `int4` aritmeetilised projekteerimised kasutavad SIMD-d, uuendavad `SelVec`-i ning toodavad üheridaalsele hindamisele vastavaid tulemusi.
- `can_cast`, `type_class`: kompilatsiooniaegne teisendusmaatriks, mis eristab implitsiitseid, omistamis- ja eksplitsiitseid teisendusi.
- `FuncId`, `FUNC_BY_NAME`: sisseehitatud funktsioonide reistrituur, mis kasutab `phf` täiuslikku rööbitamist.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown-semantika määramine, mis on memoiseeritud `ExprIr` ühiste alamväljendite kohaselt ja mille keerukus on `O(V + E)`.
- `SchemaHint`, `ColumnHint`: veergude ja parameetrite staatilised tüübid, `numeric` täpsus ning teksti kollatsioon.

## Sisseehitatud funktsioonid

- Sõned: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alamstringi otsing põhineb `memchr::memmem`-il.
- Regulaaravaldised: ainult kasutaja määratletud regulaaravaldiste operaatorid ja `regexp_*` funktsioonid kasutavad `regex`-i ja `fancy-regex`-i.
- Aeg ja UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samuti `uuidv4` ja `uuidv7`.
- JSONB: funktsioonid, mis vastavad `->`, `->>`, `#>`, `#>>`, `@>` ja `?` operatsioonidele ning põhinevad `sonic-rs`-il.
- Matemaatika ja rööbitamine: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ja palju muud.
- Vektorid: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrotuum on kooskõlas TiKV `VectorFloat32`-ga.
- Ülevoolu ja nulliga jagamise kontrollid laiendatud täisarvude (`i8` kuni `u128`) jaoks on delegeeritud `anydb_int`-ile.

## TiKV pushdown

- `ExactPushable`: operaatorid, mille semantika on TiKV omaga täielikult samaväärne, sealhulgas kolmeväärtuslik loogika, `IS NULL`, täisarvulised ja fikse pikkusega binaarsed võrdlused, `vec_l2_norm` ning `vec_dims`.
- `GuardPushable`: lükatav alles pärast seda, kui täitmiskiht on tõendanud nõutud tingimuste täitmist. Uurukomaoperaatorid nõuavad, et operandid ja tulemused oleksid lõplikud; täisarvuline jagamine nõuab nullist erinevat jagajat ja jagu, mis ei tohi ületada; vektorite kauguse operaatorid nõuavad, et `f32` kogumine ei ületaks; kosiinikaugus nõuab lisaks nullist erinevaid vektoreid; `numeric` nõuab täpsust, mis ei ületa 38 kohta.
- `LocalOnly`: operaatorid, mida ei saa TiKV-ga kooskõlas hoida, näiteks uurukoma teisendamine täisarvuks, piiramatud või üle 38-kohalised `numeric`-väärtused, regulaaravaldised `~`/`~*`, mitte-C-kollatsioonid, `JSONB` ja `INET`, samuti `Int128`/`Uint128`/`Uuid` liitrid ning asendamata parameetrid, mida TiPB-i kompilaator ei suuda väljastada.

## Semantika

- Kolmeväärtuslik loogika: `AND` ja `OR` lühitarvestavad; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ja `NULLIF` järgivad PostgreSQLi semantikat.
- Ülevool tagastab `22003`; nulliga jagamine tagastab `22012`.
- Partiidne filtreerimine jätab alles ainult read, mille tulemus on `TRUE`; olemasolev valikvektor lõigatakse bititi.
