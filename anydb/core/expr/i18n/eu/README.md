# anydb_expr

Anydbren kalkulu-puruko adierazpen eskalarren nukleoa.

Adierazpenak `ExprIr`-ren zati lauan konpilatzen dira; IR bera erabiltzen da bai zer-alkatu beharreko errenkada bakarreko ebaluaziorako, bai `fearless_simd`-n oinarritutako zutabeen mikro-lasterketa ebaluaziorako. Sarbideko funtzioek PostgreSQL 19ko eskalarrak ohikoak, luzatutako zenbaki osoak eta JSONB hartzen dituzte barne.

Ez du inolako mendekotasunik analisatzaile, katalogo edo biltegiratze-motorren gainean, eta datu-baseko konexiorik gabe, lineaz kanpo, exekuta daiteke.

## Erabilera

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Adierazpen konstantea: 2 + 3; irakurketa soilikuko segmentuan berau dago.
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

// Konstanteen tolestura konpilazioan amaitzen da.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Errenkada bakarreko ebaluazioa: zutabeen balioak ebaluazio-testuinguruak ematen ditu.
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

// Zutabeen ebaluazioa: IR berak mikro-lasterketa iragazten du eta hautaketa-bektorea eguneratzen du.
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

Ikusi `examples/expr.rs` adibide oso baterako.

## Ezaugarriak

Lehenetsiz, ez dago dialektoetako ezaugarririk aktibatuta; dialektoetatik independente den eskalarraren nukleoa eta PostgreSQLren semantika baino ez dira konpilatzen.

- `pg`: PostgreSQLren semantika eta beheraketa-erabakiak.
- `mariadb`: MariaDBren aritmetika, `ENUM`/`SET`, `YEAR`, testuaren bektore-eraldaketa, JSON eta `MATCH AGAINST` modula.
- `oracle`: Oracle-rako funtzio espezifikoak, besteak beste `NVL`, `DECODE`, `TO_CHAR`, dataren eta adierazpen erregularren adarrak.

Goazeneko crate bakoitzak benetan ebaluatzen dituen dialektuak baino ez ditu aktibatzen; beraz, Valkeyren eta kontrol-planoaren konpilazioek ez dute SQL dialektoetako adierazpenak konpilatzen.

## Interfazeak

- `ExprIr`, `ExprId`, `ExprNode`: adierazpenen zuhaitz laua, non nodoak eta argumentuak bi slice bereizitan gordetzen diren, eta `'static const` konstanteak eta konpilazio-uneko malkarketa onartzen dituen.
- `EvalCtx`, `eval_row`: errenkada bakarreko ebaluazioa, stack-frame finko batean iteratiboki exekutatzen dena; aritmetika eta konparazioek ez dute inolako esleipenik egiten.
- `eval_batch`, `eval_batch_project`: zutabeetako mikro-batx ebaluazioa; iragazketa eta `int4` aritmetikako proiektzioek SIMD erabiltzen dute, `SelVec` eguneratzen dute, eta errenkada bakarreko ebaluazioarekin koherenteak diren emaitzak sortzen dituzte.
- `can_cast`, `type_class`: konpilazio-uneko cast matrizea, cast inplizituak, esleipenekoak eta esplizituak bereizten dituena.
- `FuncId`, `FUNC_BY_NAME`: `phf` hashing perfektua erabiltzen duen funtzio integratuen erregistroa.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKVren pushdown semantikaren zehaztapena, `ExprIr`-ko azpiadierazpen komunetan memoizatua, `O(V + E)` konplexutasunarekin.
- `SchemaHint`, `ColumnHint`: zutabeen eta parametroen tipo estatikoa, `numeric`-ren zehaztasuna eta testuaren konparazio-araua.

## Funtzio integratuak

- Kateak: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; azpikateen bilaketa `memchr::memmem`-en oinarrituta dago.
- Erregular adierazpenak: erabiltzaileak definitutako regex operadoreek eta `regexp_*` funtzioek baino ez dute `regex` eta `fancy-regex` erabiltzen.
- Denbora eta UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, baita `uuidv4` eta `uuidv7` ere.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, eta `?` operadoreei dagozkien funtzioak, `sonic-rs`-en oinarrituta.
- Matematika eta hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, eta abar.
- Bektoreak: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-kernelea TiKVren `VectorFloat32`-rekin koherentea da.
- Osagai zabalduetarako (`i8`-tik `u128`-ra) gaindizketaren eta zerorengandik zatitzearen kontrolak `anydb_int`-ri esleitzen zaizkio.

## TiKV pushdown

- `ExactPushable`: semantika TiKVrenaren guztiz baliokidea duten operadoreak, hiru balioetako logika, `IS NULL`, osagaien eta luzera finkoko binarioen konparazioak, `vec_l2_norm` eta `vec_dims` barne.
- `GuardPushable`: exekuzio-geruzak behar diren baldintzak betetzen dituela frogatu ondoren bakarrik bultzatzeko modukoa. Koma mugikorreko operadoreek operandoak eta emaitzak finituak izatea eskatzen dute; zenbaki osoen zatidurak zero ez den zatitzaile bat eta gaindiztaketarik gabe geratzen den kosieta bat eskatzen dute; bektoreen distantziako operadoreek `f32` akumulazioa gaindiztaketarik gabe geratzea eskatzen dute; kosinuen distantziak, gainera, zero ez diren bektoreak eskatzen ditu; `numeric`-ek 38 digitotik ez gehiagoko zehaztasuna eskatzen du.
- `LocalOnly`: TiKV-rekin koherente mantendu ezin diren operadoreak, hala nola koma mugikorreratik zenbaki osora bihurtzea, mugarik gabeko edo >38 digitoko `numeric` balioak, regex `~`/`~*`, C kolazioa ez diren kolazioak, `JSONB` eta `INET`, baita `Int128`/`Uint128`/`Uuid` literalak eta TiPB konpiladoreak sor ezin dituen ordezkatu gabeko parametroak ere.

## Semantika

- Hiru balioko logika: `AND` eta `OR` operadoreek zirkuitu laburra egiten dute; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` eta `NULLIF` operadoreek PostgreSQL-ren semantika jarraitzen dute.
- Gaindiztaketak `22003` itzultzen du; zerorengandik zatidurak `22012` itzultzen du.
- Mahai-boladako iragazketak `TRUE` emaitza duten errenkadak bakarrik gordetzen ditu; dagoen hautapen-bektorea bitzeka ebakitzen da.
