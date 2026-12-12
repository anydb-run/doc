# anydb_expr

anydb-ren kalkulu-puntu-espresioen nukleo hutsa.

Espresioak `ExprIr` mozketa laura konpilatzen dira; IR bera aldi berean erabiltzen da zero-eskaintzako errenkada bakarreko ebaluaziorako eta `fearless_simd`-an oinarritutako zutabe-mikrotaupadako ebaluaziorako. Barne-funtzioek PostgreSQL 19-ko puntu-funtzio ohien, zenbaki oso gehigarrien eta JSONB-ren funtzionalitatea hartzen dute barne.

Ez du analisagailu, direktorio edo biltegiratze-motorren mende; datu-baseko konexiorik gabe, lineaz kanpo exekuta daiteke.

## Erabilera

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstante-espresioa: 2 + 3; zuzenean kokatzen da irakurketa bakarreko atalean.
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

// Konstanteen malkarketa konpilazioan amaitzen da.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Errenkada bakarreko ebaluazioa: zutabe-balioak ebaluazio-testuinguruak ematen ditu.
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

// Zutabe-bidezko ebaluazioa: IR bera mikrotaupadak iragazteko eta hautaketa-bektorea eguneratzeko erabiltzen da.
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

Adibide osoa `examples/expr.rs` fitxategian dago.

## Ezaugarriak

Lehenetsiz, ez da dialekto-ezaugarririk aktibatzen; dialektoetatik independenteak diren puntu-nukleoak eta PostgreSQL-ren semantika bakarrik konpilatzen dira.

- `pg`: PostgreSQL-ren semantika eta beheraketa-ebaluazioa.
- `mariadb`: MariaDB-ren aritmetika, `ENUM`/`SET`, `YEAR`, bektore-testuaren bihurketa, JSON eta `MATCH AGAINST` modulua.
- `oracle`: Oracle-rako funtzio bereziak, besteak beste `NVL`, `DECODE`, `TO_CHAR`, data- eta adar erregularreko funtzioak.

Goiko crate bakoitzak benetan ebaluatzen duen dialektoa bakarrik aktibatzen du; horregatik, Valkey eta kontrol-geruzaren konpilazioek ez dituzte SQL dialektoetako espressionak konpilatzen.

## Interfazeak

- `ExprIr`, `ExprId` eta `ExprNode`: espressionen zuhaitz laua; nodoak eta parametroak bi mozketa bereizitan gordetzen dira, eta `'static const` konstanteak nahiz konpilazio-aldiko malkarketa onartzen dituzte.
- `EvalCtx` eta `eval_row`: errenkada bakarreko ebaluazioa; stack-frame finko baten bidez iteratuz exekutatzen da, eta aritmetikak nahiz konparazioek ez dute eskaintzarik egiten.
- `eval_batch` eta `eval_batch_project`: zutabe-mikrotaupadako ebaluazioa; iragazketa eta `int4` aritmetikako proiektzioak SIMD bidez egiten dira, `SelVec` eguneratzen da, eta emaitza errenkada bakarreko ebaluazioaren berdina da.
- `can_cast` eta `type_class`: konbertsio-matrizea konpilazioan, konbertsio inplizituak, esleipenak eta esplizituak bereiziz.
- `FuncId` eta `FUNC_BY_NAME`: barne-funtzioen erregistroa, `phf`-ren hashe perfektuarekin.
- `is_tikv_pushable`, `TiKvPushdownPolicy` eta `PushdownGuard`: TiKV-ko beheraketa-semantikaren ebaluazioa; `ExprIr`-ko azpiespresio komunen memorizazioan oinarritzen da, `O(V + E)` konplexutasunarekin.
- `SchemaHint` eta `ColumnHint`: zutabeen eta parametroen tipo estatikoak, `numeric`-ren zehaztasuna eta testuaren ordenatze-arauak.

## Barne-funtzioak

- Kateak: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike` eta `format`; azpikateen bilaketa `memchr::memmem`-n oinarritzen da.
- Erregularrak: erabiltzailearen erregular-operadoreek eta `regexp_*` funtzioek bakarrik erabiltzen dute `regex` eta `fancy-regex`.
- Data eta UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, baita `uuidv4` eta `uuidv7` ere.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` eta `?`-ri dagozkion funtzioak; `sonic-rs`-n oinarrituta.
- Matematika eta hasheak: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` eta abar.
- Bektoreak: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm` eta `vec_dims`; mikro-nukleoak TiKV-ko `VectorFloat32`-rekin bat datoz.
- `i8`-tik `u128`-ra bitarteko zenbaki oso gehigarrien gaindilatze- eta zeroz zatitzearen egiaztapenak `anydb_int`-ri esleitzen zaizkio.

## TiKV-ko beheraketa

- `ExactPushable`: hiru-balioeko logikako, `IS NULL`, zenbaki oso eta luzera finkoko binarioetako konparazioetako, `vec_l2_norm` eta `vec_dims`-ko eta antzeko operadoreetako semantika TiKV-rekin guztiz baliokideak diren operadoreak.
- `GuardPushable`: beheratzeko, exekuzio-geruzak baldintzak frogatu behar ditu. Hau da: flotagorriko operadoreek operandoak eta emaitza finituak izan behar dituzte; zenbaki osoen zatiketak zatitzailea zero ez eta zatidura gaindilatze gabekoak izan behar dituzte; bektore-distantziek `f32`-ko metaketa gaindilatze gabekoa izan behar dute; kosinus-distantziek bektore ez-zeroak ere eskatzen dituzte; eta `numeric`-ek 38 bitetik gorako zehaztasunik ez izan behar du.
- `LocalOnly`: zenbaki flotagarriak zenbaki osotara bihurtzeko operadoreak, mugarik gabeko edo 38 bitetik gorako `numeric`-ak, erregularren `~`/`~*` operadoreak, C ordenamendu-arauetakoak ez diren ordenamendu-arauak, `JSONB` eta `INET`-rekin TiKV-ren bat ezin datozten operadoreak, eta TiPB konpiladoreak ezin dituen `Int128`/`Uint128`/`Uuid` literalak nahiz ordezkatu gabeko parametroak.

## Semantika

- Hiru-balioeko logika: `AND` eta `OR` laburtzen dira; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` eta PostgreSQL-ren semantika berbera dute.
- Gaindilatzeak `22003` itzultzen du; zeroz zatitzeak `22012` itzultzen du.
- Taupada-bidezko iragazketak `TRUE` emaitza duten errenkadak bakarrik gordetzen ditu; dagoeneko existitzen den hautaketa-bektorearekin bit bitako ebakidura egiten da.
