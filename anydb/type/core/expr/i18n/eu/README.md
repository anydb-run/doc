# anydb_expr

Anydbren kalkulu-puruko adierazpen eskalarren nukleoa.

Adierazpena `ExprIr`-ren plakako slice batean konpilatzen da; errepresentazio bitarteko bera baliatzen da bai zer-eskudirutan eta lerro bakarrean ebaluatzeko, bai `fearless_simd`-n oinarritutako zutabeetako mikro-lasterketetan ebaluatzeko. Barne-funtzioek PostgreSQL 19ko funtzio eskalar ohikoak, luzapeneko zenbaki osoak eta JSONB hartzen dituzte barne.

Ez du analisagailu, katalogo edo biltegiratze-motorren mende; datu-baseko konexiorik gabe, lineaz kanpo exekuta daiteke.

## Erabilera

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstante-adierazpena: 2 + 3; zuzenean geratzen da irakurketa-soileko atalean.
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

// Konstanteen malkartzea konpilazioan egiten da.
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

// Zutabeetako ebaluazioa: errepresentazio bitarteko bera mikro-lasterketak iragazteko eta hautaketa-bektorea eguneratzeko erabiltzen da.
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

Adibide osoa `examples/expr.rs` fitxategian ikus daiteke.

## Ezaugarriak

Lehenetsiz, ez da dialekto-ezaugarririk aktibatzen; dialektoarekiko independenteak diren funtzio eskalarren nukleoak eta PostgreSQLren semantika baino ez dira konpilatzen.

- `pg`: PostgreSQLren semantika eta beheraketa-ebaluazioa.
- `mariadb`: MariaDBren aritmetika, `ENUM`/`SET`, `YEAR`, testuaren bektore-eraldaketak, JSON eta `MATCH AGAINST` modulua.
- `oracle`: Oracle-rako funtzio bereziak, besteak beste `NVL`, `DECODE`, `TO_CHAR`, data- eta adierazpen erregularreko adarkatzeak.

Goiko crate bakoitzak benetan ebaluatzen duen dialektoa baino ez du aktibatzen; horregatik, Valkeyren eta kontrol-plataformaren konpilazioek ez dituzte SQL dialektoetako adierazpenak konpilatzen.

## Interfazeak

- `ExprIr`, `ExprId`, `ExprNode`: adierazpenen zuhaitz plakakoa, non nodoak eta parametroak bi slice bereizitan gordetzen diren; `'static const` konstanteak eta konpilazio-aldiko malkartzea onartzen ditu.
- `EvalCtx`, `eval_row`: lerro bakarreko ebaluazioa, stack-frame finko batean iteratiboki exekutatzen dena; aritmetika- eta konparazio-operazioek ez dute memoria eskeinitzen.
- `eval_batch`, `eval_batch_project`: zutabeetako mikro-lasterketetako ebaluazioa; iragazketa eta `int4` aritmetikako proiektioek SIMD erabiltzen dute, `SelVec` eguneratzen dute eta lerro bakarreko ebaluazioaren emaitza bera sortzen dute.
- `can_cast`, `type_class`: konpilazio-aldiko eraldaketa-matrizea, eraldaketa inplizituak, esleipen-eraldaketak eta eraldaketa esplizituak bereizteko.
- `FuncId`, `FUNC_BY_NAME`: barne-funtzioen erregistroa, `phf`-ren hashtxe perfektua erabiliz.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKVren beheraketa-semantika ebaluatzen duten egiaztapenak; `ExprIr`-ko azpiadierazpen komunak memorizatzen dituzte, `O(V + E)` konplexutasunez.
- `SchemaHint`, `ColumnHint`: zutabeen eta parametroen mota estatikoak, `numeric`-ren zehaztasuna eta testuaren ordenatze-arauak.

## Funtzio integratuak

- Kateak: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; azpikateen bilaketa `memchr::memmem`-en bidez egiten da.
- Adierazpen erregularrak: erabiltzaileak definitutako regex operadoreak eta `regexp_*` funtzioak baino ez dira `regex` eta `fancy-regex` erabiliz.
- Data eta UUIDak: `now`, `date_trunc`, `extract`, `age`, `timezone`, baita `uuidv4` eta `uuidv7` ere.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` eta `?` operadoreei dagozkien funtzioak; `sonic-rs`-en bidez egiten dira.
- Matematika eta hashtxeak: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` eta abar.
- Bektoreak: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-nukleoak TiKVko `VectorFloat32`-rekin bat egiten du.
- `i8`-tik `u128`-ra bitarteko luzapeneko zenbaki osoen gainjiratze- eta zeroz zatitzearen egiaztapenak `anydb_int`-ri esleitzen zaizkio.

## TiKV pushdown

- `ExactPushable`: TiKVrekin semantika guztiz baliokide duten operadoreak, besteak beste, hiru balioetako logikak, `IS NULL`, zenbaki osoen eta luzera finkoko binarioen konparazioak, `vec_l2_norm` eta `vec_dims`.
- `GuardPushable`: behera eraman ahal izateko, exekuzio-geruzak bete beharreko baldintzak betetzen direla frogatu behar du. Hau da: flotagorriko operadoreek eragileak eta emaitza finituak izatea eskatzen dute; zenbaki osoen zatidurak ez-zeroa den zatitzailea eta gainjiratzerik gabeko zatidura eskatzen dituzte; bektore-distantzien operadoreek `f32`-ren metaketak ez gainjiratzea eskatzen dute; kosinus-distantziak, gainera, bektorea ez-zeroa izatea eskatzen du; `numeric`-ek 38 bitetik gorako zehaztasunik ez izatea eskatzen du.
- `LocalOnly`: TiKVrekin semantika koherentea mantendu ezin duten operadoreak, hala nola flotagorriko zenbakiak oso zenbakietara bihurtzekoak, mugarik gabeko edo 38 bitetik gorako `numeric` balioak, `~`/`~*` adierazpen erregularren operadoreak, C ordenatze-arauak ez direnak, `JSONB` eta `INET`, baita TiPB konpiladoreak sortu ezin dituen `Int128`/`Uint128`/`Uuid` literalak eta ordezkatu gabeko parametroak ere.

## Semantika

- Hiru balioetako logika: `AND` eta `OR`-ek laburketa-ebaluazioa onartzen dute; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` eta `NULLIF` PostgreSQLren semantikari jarraitzen diote.
- Gainjiratzeak `22003` itzultzen du; zeroz zatitzeak `22012` itzultzen du.
- Lasterketetako iragazketak `TRUE` emaitza duten lerroak baino ez ditu gordetzen; dagoeneko existitzen den hautaketa-bektorearekin bit bitako AND bat egiten da.
