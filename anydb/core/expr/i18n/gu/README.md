# anydb_expr

anydbનું શુદ્ધ-ગણના સ્કેલર એક્સપ્રેશન કર્નેલ.

અભિવ્યક્તિઓને `ExprIr` ના સપાટ સ્લાઇસમાં કમ્પાઇલ કરવામાં આવે છે; એ જ મધ્યવર્તી રજૂઆત એકરખાવ વિનાના એક-રોજ મૂલ્યાંકનને પણ અને `fearless_simd` પર આધારિત કૉલમ-આધારિત માઇક્રો-બેચ મૂલ્યાંકનને પણ સંચાલિત કરે છે. અંતર્નિહિત ફંક્શનોમાં સામાન્ય PostgreSQL 19 સ્કેલર, વિસ્તૃત પૂર્ણાંકો અને JSONB સામેલ છે.

તે પાર્સર, ડિરેક્ટરી અથવા સ્ટોરેજ એન્જિન પર નિર્ભર નથી અને ડેટાબેસ કનેક્શન વિના ઑફલાઇન ચાલી શકે છે.

## ઉપયોગ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// સ્થિર અભિવ્યક્તિ: 2 + 3, જે સીધી જ રીડ-ઓનલી સેક્શનમાં રહે છે.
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

// સ્થિર-મૂલ્ય ફોલ્ડિંગ કમ્પાઇલ સમયે પૂર્ણ થાય છે.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// એક-પંક્તિ મૂલ્યાંકન: કોલમ મૂલ્યો મૂલ્યાંકન સંદર્ભ દ્વારા પૂરા પાડવામાં આવે છે.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode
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

// કૉલમ-આધારિત મૂલ્યાંકન: એ જ મધ્યવર્તી રજૂઆત માઇક્રો-બેચને ફિલ્ટર કરે છે અને સિલેક્શન વેક્ટરને અપડેટ કરે છે.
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

સંપૂર્ણ ઉદાહરણ માટે `examples/expr.rs` જુઓ.

## સુવિધાઓ

ડિફૉલ્ટ રીતે કોઈપણ ડાયલેક્ટ સુવિધા સક્રિય નથી; માત્ર ડાયલેક્ટથી સ્વતંત્ર સ્કેલર કર્નેલ અને PostgreSQL અર્થવિજ્ઞાન જ કમ્પાઇલ થાય છે.

- `pg`: PostgreSQL અર્થવિજ્ઞાન અને પુશડાઉન નિર્ણય.
- `mariadb`: MariaDB અંકગણિત, `ENUM`/`SET`, `YEAR`, વેક્ટર-ટેક્સ્ટ રૂપાંતરણ, JSON અને `MATCH AGAINST` મોડ્યુલ.
- `oracle`: Oracle માટે વિશિષ્ટ ફંક્શનો, જેમાં `NVL`, `DECODE`, `TO_CHAR`, તારીખો અને રેગ્યુલર એક્સપ્રેશન શાખાઓ સામેલ છે.

દરેક અપસ્ટ્રીમ crate માત્ર પોતાના વાસ્તવિક મૂલ્યાંકન માટે જરૂરી ડાયલેક્ટ સક્રિય કરે છે; તેથી Valkey અને કન્ટ્રોલ પ્લેન બિલ્ડ SQL ડાયલેક્ટ અભિવ્યક્તિઓ કમ્પાઇલ કરતા નથી.

## ઇન્ટરફેસ

- `ExprIr`, `ExprId`, `ExprNode`: સપાટ અભિવ્યક્તિ-વૃક્ષ, જેમાં નોડ્સ અને પેરામીટર બે અલગ સ્લાઇસમાં સંગ્રહિત હોય છે અને જે `'static const` સ્થિરાંકો તથા કમ્પાઇલ-ટાઇમ ફોલ્ડિંગને સપોર્ટ કરે છે.
- `EvalCtx`, `eval_row`: નિશ્ચિત સ્ટૅક ફ્રેમ પર પુનરાવર્તિત રીતે નિષ્પાદિત થતું એક-રોજ મૂલ્યાંકન; અંકગણિત અને તુલના સંચાલન માટે કોઈ મેમરી એલોકેશન થતી નથી.
- `eval_batch`, `eval_batch_project`: કૉલમ-આધારિત માઇક્રો-બેચ મૂલ્યાંકન; ફિલ્ટરિંગ અને `int4` અંકગણિત પ્રોજેક્શન માટે SIMD નો ઉપયોગ થાય છે, `SelVec` અપડેટ થાય છે અને એક-રોજ મૂલ્યાંકન સાથે સુસંગત પરિણામો ઉત્પન્ન થાય છે.
- `can_cast`, `type_class`: કમ્પાઇલ-ટાઇમ રૂપાંતરણ મેટ્રિક્સ, જે અંતર્નિહિત રૂપાંતરણો, એસાઇનમેન્ટ રૂપાંતરણો અને સ્પષ્ટ રૂપાંતરણો વચ્ચે ભેદ કરે છે.
- `FuncId`, `FUNC_BY_NAME`: `phf` પરફેક્ટ હેશનો ઉપયોગ કરતી અંતર્નિહિત ફંક્શન રજિસ્ટ્રી.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV પુશડાઉન અર્થવિજ્ઞાનના નિર્ણાયકો, જે `ExprIr` માંના સામાન્ય ઉપ-અભિવ્યક્તિઓ માટે મેમોઇઝેશન કરે છે અને જેમની જટિલતા `O(V + E)` છે.
- `SchemaHint`, `ColumnHint`: કૉલમો અને પેરામીટરોના સ્થિર પ્રકારો, `numeric` સંખ્યાત્મકતા તથા ટેક્સ્ટ સોર્ટિંગ નિયમો.

## અંતર્નિહિત ફંક્શન્સ

- સ્ટ્રિંગ્સ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; સબસ્ટ્રિંગ શોધ `memchr::memmem` દ્વારા સંચાલિત છે.
- રેગ્યુલર એક્સપ્રેશન્સ: માત્ર વપરાશકર્તા-નિર્ધારિત regex ઓપરેટરો અને `regexp_*` ફંક્શનો `regex` તથા `fancy-regex` નો ઉપયોગ કરે છે.
- સમય અને UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, તેમજ `uuidv4` અને `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` અને `?` સાથે સંબંધિત ફંક્શનો, જે `sonic-rs` દ્વારા સંચાલિત છે.
- ગણિત અને હેશ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` વગેરે.
- વેક્ટર્સ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; માઇક્રો-કર્નેલ TiKV ના `VectorFloat32` સાથે સુસંગત છે.
- `i8` થી `u128` સુધીના વિસ્તૃત પૂર્ણાંકો માટે ઓવરફ્લો અને શૂન્યથી ભાગવાની તપાસ `anydb_int` ને સોંપવામાં આવે છે.

## TiKV પુશડાઉન

- `ExactPushable`: TiKV સાથે સંપૂર્ણપણે સમતુલ્ય અર્થવિજ્ઞાન ધરાવતા ઓપરેટરો, જેમાં ત્રણ-મૂલ્ય તર્ક, `IS NULL`, પૂર્ણાંક અને નિશ્ચિત-લંબાઈના બાઇનરી તુલનાઓ, `vec_l2_norm` તથા `vec_dims` સામેલ છે.
- `GuardPushable`: માત્ર એક્ઝિક્યુશન સ્તરે જરૂરી શરતો પૂરી થાય છે તેની પુષ્ટિ થયા પછી જ પુશડાઉન કરી શકાય છે. ફ્લોટિંગ-પોઇન્ટ ઓપરેટરો માટે ઑપરેન્ડ્સ અને પરિણામ સીમિત હોવું જરૂરી છે; પૂર્ણાંક ભાગાકાર માટે ભાજક શૂન્ય ન હોવો જોઈએ અને ભાગફળ ઓવરફ્લો ન થવું જોઈએ; વેક્ટર-દૂરી ઓપરેટરો માટે `f32` એક્યુમ્યુલેશન ઓવરફ્લો ન થવી જોઈએ; કોસાઇન-દૂરી માટે વેક્ટર શૂન્ય ન હોવું પણ જરૂરી છે; `numeric` માટે સંખ્યાત્મકતા 38 અંકોથી વધુ ન હોવી જોઈએ.
- `LocalOnly`: TiKV સાથે સુસંગત અર્થવિજ્ઞાન જાળવી ન શકાય તેવા ઓપરેટરો, જેમાં ફ્લોટિંગ-પોઇન્ટથી પૂર્ણાંકમાં રૂપાંતરણ, અસીમિત અથવા 38 અંકોથી વધુના `numeric` મૂલ્યો, રેગ્યુલર એક્સપ્રેશન `~`/`~*`, C સિવાયના સોર્ટિંગ નિયમો, `JSONB` અને `INET`, તેમજ TiPB કમ્પાઇલર ઉત્પન્ન ન કરી શકે તેવા `Int128`/`Uint128`/`Uuid` લિટરલ્સ અને અનરેપ્લેસ્ડ પેરામીટરો સામેલ છે.

## અર્થવિજ્ઞાન

- ત્રણ-મૂલ્ય તર્ક: `AND` અને `OR` શોર્ટ-સર્કિટ મૂલ્યાંકનને સપોર્ટ કરે છે; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` અને `NULLIF` PostgreSQL અર્થવિજ્ઞાનને અનુસરે છે.
- ઓવરફ્લો `22003` પરત કરે છે; શૂન્યથી ભાગવાના કિસ્સામાં `22012` પરત કરે છે.
- બેચ ફિલ્ટરિંગ માત્ર `TRUE` પરિણામ ધરાવતી હરોફ જ રાખે છે; અગાઉથી અસ્તિત્વમાં રહેલા સિલેક્શન વેક્ટર સાથે બિટવાઇઝ AND સંચાલન કરવામાં આવે છે.
