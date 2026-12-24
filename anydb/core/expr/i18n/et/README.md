# anydb_expr

anydb-i puhasarvutuslik skalaarväljendite tuum.

Avaldised kompileeritakse tasandatud `ExprIr`-lõigeks; sama vahesendus juhib nii nullalokatsioonilist üheridaste hindamist kui ka `fearless_simd`-il põhinevat veerulist mikropartiihindamist. Sisemised funktsioonid hõlmavad levinud PostgreSQL 19 skalaar-, laiendatud täisarvu- ja JSONB-funktsioone.

See ei sõltu parserist, kataloogist ega salvestusmootorist ning töötab võrguühenduseta ilma andmebaasiühenduseta.

## Kasutamine

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantne avaldus: 2 + 3, mis asub otse ainult-lugemisega segmendis.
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

// Konstantide kokkutõmbamine toimub kompileerimise ajal.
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

// Veuruline hindamine: sama vahesendus filtreerib mikropartii ja uuendab valikvektorit.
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

Täielik näide: vt `examples/expr.rs`.

## Omadused

Vaikimisi ei ole lubatud ükski dialektifunktsioon; kompileeritakse ainult dialektist sõltumatud skalaarntuumad ja PostgreSQL-i semantika.

- `pg`: PostgreSQL-i semantika ja allapoole lükkamise määramine.
- `mariadb`: MariaDB aritmeetika, `ENUM`/`SET`, `YEAR`, vektori tekstikonversioon, JSON ja `MATCH AGAINST` moodul.
- `oracle`: Oracle'i spetsiifilised funktsioonid, sealhulgas `NVL`, `DECODE`, `TO_CHAR`, kuupäevad ja regulaaravaldiste haru.

Iga ülemine crate lubab ainult seda dialekti, mida see tegelikult hindab; seetõttu ei kompileeri Valkey ega juhttasandi koostamine SQL-dialektide avaldisi.

## Liidesed

- `ExprIr`, `ExprId`, `ExprNode`: tasandatud avalduspuu, milles sõlmed ja parameetrid on salvestatud kahes eraldi lõigus ning mis toetab `'static const` konstante ja kompileerimisaegset kokkutõmbamist.
- `EvalCtx`, `eval_row`: üheridaste hindamine, mis täidetakse iteratiivselt fikseeritud virna raami peal; aritmeetika- ja võrdlusoperatsioonid ei eralda mälu.
- `eval_batch`, `eval_batch_project`: veeruline mikropartiihindamine; filtreerimine ja `int4` aritmeetiline projekteerimine kasutavad SIMD-d, uuendavad `SelVec`-i ning genereerivad üheridastele hindamisele vastavaid tulemusi.
- `can_cast`, `type_class`: kompileerimisaegne teisendusmaatriks, mis eristab vaiketeisendusi, omistamisteisendusi ja ekspliitsseid teisendusi.
- `FuncId`, `FUNC_BY_NAME`: sisemiste funktsioonide registreerimisloend, mis kasutab `phf` täiuslikku hästitamist.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV allapoole lükkamise semantika kontrollijad, mis mehitavad `ExprIr`-i ühiseid alamavaldisi; keerukus on `O(V + E)`.
- `SchemaHint`, `ColumnHint`: veergude ja parameetrite staatilised tüübid, `numeric` täpsus ning teksti sorteerimisreeglid.

## Sisseehitatud funktsioonid

- Strengid: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alamstringi otsimist toetab `memchr::memmem`.
- Regulaaravaldised: ainult kasutaja määratletud regex-operaatorid ja `regexp_*` funktsioonid kasutavad `regex`-i ja `fancy-regex`-i.
- Aeg ja UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samuti `uuidv4` ja `uuidv7`.
- JSONB: funktsioonid, mis vastavad `->`, `->>`, `#>`, `#>>`, `@>` ja `?`, ning mida toetab `sonic-rs`.
- Matemaatika ja hästitamine: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` jne.
- Vektorid: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrotuum on kooskõlas TiKV `VectorFloat32`-ga.
- Laiendatud täisarvude (`i8` kuni `u128`) ülevoolu ja nulliga jagamise kontroll on delegeeritud `anydb_int`-ile.

## TiKV pushdown

- `ExactPushable`: operaatorid, mille semantika on TiKV-iga täiesti samaväärne, sealhulgas kolmeväärtuslik loogika, `IS NULL`, täisarvude ja fikseeritud pikkusega binaarväärtuste võrdlus, `vec_l2_norm` ning `vec_dims`.
- `GuardPushable`: saab allapoole lükkada ainult siis, kui täitmistasandil on tõestatud, et nõutavad tingimused on täidetud. Kõikumisarvude operaatorid nõuavad, et nii operandid kui ka tulemus oleksid lõplikud; täisarvuline jagamine nõuab, et jagaja ei oleks null ja jagatis ei ületaks ülepiiri; vektorite kauguse operaatorid nõuavad, et `f32`-de liitmine ei ületaks ülepiiri; kosinuskauuse operaator nõuab lisaks, et vektor ei oleks null; `numeric` nõuab, et täpsus ei ületaks 38 kohta.
- `LocalOnly`: operaatorid, mille semantikat ei saa TiKV-iga kooskõlla viia, näiteks kõikumisarvude teisendamine täisarvudeks, piiramatud või üle 38 koha `numeric` väärtused, regulaaravaldiste `~`/`~*`, muud kui C sorteerimisreeglid, `JSONB` ja `INET`, samuti TiPB-i kompileerija jaoks genereerimatud `Int128`/`Uint128`/`Uuid` literaalid ja asendamata parameetrid.

## Semantika

- Kolmeväärtuslik loogika: `AND` ja `OR` toetavad lühendatud hindamist; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ja `NULLIF` järgivad PostgreSQL-i semantikat.
- Ülevool tagastab `22003`; nulliga jagamine tagastab `22012`.
- Partiihindamine jätab alles ainult read, mille tulemus on `TRUE`; olemasolev valikvektor tehakse bititi AND-opereerimisega.
