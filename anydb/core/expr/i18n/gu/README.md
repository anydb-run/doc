# anydb_expr

anydbનું શુદ્ધ-ગણના સ્કેલર એક્સપ્રેશન કર્નેલ.

એક્સપ્રેશનોને `ExprIr`ના એક ફ્લેટ સ્લાઇસમાં કમ્પાઇલ કરવામાં આવે છે; એ જ IR શૂન્ય-આલોકન એક-પંક્તિ મૂલ્યાંકન અને `fearless_simd`-આધારિત સ્તંભીય માઇક્રો-બેચ મૂલ્યાંકન બંનેને સંચાલિત કરે છે. અંતર્નિહિત ફંક્શનો સામાન્ય PostgreSQL 19 સ્કેલર્સ, વિસ્તૃત પૂર્ણાંકો અને JSONBને આવરી લે છે.

તેમાં પાર્સર, કેટલૉગ અથવા સ્ટોરેજ એન્જિન પર કોઈ નિર્ભરતા નથી, અને તે ડેટાબેઝ કનેક્શન વગર ઓફલાઇન ચાલી શકે છે.

## વપરાશ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// સ્થિર એક્સપ્રેશન: 2 + 3, રીડ-ઓનલી સેગમેન્ટમાં સીધું જ રહે છે.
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

// સ્થિર ફોલ્ડિંગ કમ્પાઇલ સમયે પૂર્ણ થાય છે.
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

// સ્તંભાકાર મૂલ્યાંકન: સમાન IR માઇક્રો-બેચને ફિલ્ટર કરે છે અને પસંદગી વેક્ટરને અપડેટ કરે છે.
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

ડિફૉલ્ટ રીતે, કોઈ ડાયલેક્ટ સુવિધાઓ સક્રિય નથી; માત્ર ડાયલેક્ટથી સ્વતંત્ર સ્કેલર કર્નલ અને PostgreSQL અર્થસિદ્ધાંત જ કમ્પાઇલ થાય છે.

- `pg`: PostgreSQL અર્થસિદ્ધાંત અને પુશડાઉન નિર્ધારણ.
- `mariadb`: MariaDB અંકગણિત, `ENUM`/`SET`, `YEAR`, વેક્ટર ટેક્સ્ટ રૂપાંતરણ, JSON, અને `MATCH AGAINST` મોડ્યુલ.
- `oracle`: Oracle-વિશિષ્ટ ફંક્શન, જેમાં `NVL`, `DECODE`, `TO_CHAR`, તારીખ અને નિયમિત-અભિવ્યક્તિ શાખાઓ સામેલ છે.

પ્રત્યેક અપસ્ટ્રીમ ક્રેટ માત્ર એ જ ડાયલેક્ટ્સને સક્રિય કરે છે જેનું તે ખરેખર મૂલ્યાંકન કરે છે; તેથી Valkey અને કંટ્રોલ-પ્લેન બિલ્ડ્સમાં SQL ડાયલેક્ટ એક્સપ્રેશન્સ કમ્પાઇલ થતા નથી.

## ઇન્ટરફેસ

- `ExprIr`, `ExprId`, `ExprNode`: સપાટ એક્સપ્રેશન ટ્રી, જ્યાં નોડ્સ અને આર્ગ્યુમેન્ટ્સ બે અલગ સ્લાઇસમાં સંગ્રહિત હોય છે; આ `'static const` કોન્સ્ટન્ટ્સ અને કમ્પાઇલ-ટાઇમ ફોલ્ડિંગને સપોર્ટ કરે છે.
- `EvalCtx`, `eval_row`: સ્થિર સ્ટેક ફ્રેમ પર પુનરાવર્તી રીતે અમલમાં મૂકાતું એકલ-રો મૂલ્યાંકન; અંકગણિત અને તુલનાઓ કોઈ એલોકેશન કરતી નથી.
- `eval_batch`, `eval_batch_project`: કોલમર માઇક્રો-બેચ મૂલ્યાંકન; ફિલ્ટરિંગ અને `int4` અંકગણિત પ્રોજેક્શન્સ SIMDનો ઉપયોગ કરે છે, `SelVec`ને અપડેટ કરે છે અને એકલ-રો મૂલ્યાંકન સાથે સુસંગત પરિણામો ઉત્પન્ન કરે છે.
- `can_cast`, `type_class`: કમ્પાઇલ-ટાઇમ કાસ્ટ મેટ્રિક્સ, જે અન્તર્નિહિત, એસાઇનમેન્ટ અને સ્પષ્ટ કાસ્ટ્સ વચ્ચે ભેદ કરે છે.
- `FuncId`, `FUNC_BY_NAME`: `phf` પરફેક્ટ હેશિંગનો ઉપયોગ કરતું અંતર્નિહિત ફંક્શન રજિસ્ટ્રી.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV પુશડાઉન સેમેન્ટિક્સનું નિર્ધારણ, જે `ExprIr`માં સામાન્ય સબએક્સપ્રેશન્સ પર મેમોઇઝ કરાયેલું છે અને `O(V + E)` કોમ્પ્લેક્સિટી ધરાવે છે.
- `SchemaHint`, `ColumnHint`: કોલમ્સ અને પેરામીટર્સ માટે સ્થિર ટાઇપ, `numeric` પ્રિસિઝન અને ટેક્સ્ટ કોલેશન.

## અંતર્નિહિત ફંક્શન્સ

- સ્ટ્રિંગ્સ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; સબસ્ટ્રિંગ શોધ `memchr::memmem` દ્વારા સંચાલિત છે.
- રેગ્યુલર એક્સપ્રેશન્સ: માત્ર યુઝર-ડિફાઇન્ડ regex ઓપરેટર્સ અને `regexp_*` ફંક્શન્સ જ `regex` અને `fancy-regex`નો ઉપયોગ કરે છે.
- સમય અને UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, તેમજ `uuidv4` અને `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, અને `?`ને અનુરૂપ ફંક્શન્સ, જે `sonic-rs` દ્વારા સંચાલિત છે.
- ગણિત અને હેશિંગ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, અને વધુ.
- વેક્ટર્સ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; માઇક્રો-કર્નેલ TiKVના `VectorFloat32` સાથે સુસંગત છે.
- વિસ્તૃત ઇન્ટિજર્સ (`i8`થી `u128` સુધી) માટે ઓવરફ્લો અને શૂન્યથી ભાગવાની ચકાસણીઓ `anydb_int`ને સોંપવામાં આવે છે.

## TiKV પુશડાઉન

- `ExactPushable`: એવા ઓપરેટર્સ જેમની સેમેન્ટિક્સ TiKV સાથે સંપૂર્ણપણે સમકક્ષ છે, જેમાં ત્રણ-મૂલ્યવાળી લોજિક, `IS NULL`, ઇન્ટિજર અને નિશ્ચિત-લંબાઈના બાઇનરી તુલનાઓ, `vec_l2_norm`, અને `vec_dims` સામેલ છે.
- `GuardPushable`: અમલીકરણ સ્તરે આવશ્યક શરતો સાબિત કર્યા પછી જ પુશ કરી શકાય છે. ફ્લોટિંગ-પોઇન્ટ ઓપરેટરો માટે ઓપરેન્ડ્સ અને પરિણામો સીમિત હોવા જરૂરી છે; પૂર્ણાંક ભાગાકાર માટે શૂન્યેતર ભાજક અને ઓવરફ્લો ન થતું ભાગફળ હોવું જરૂરી છે; વેક્ટર-દૂરતા ઓપરેટરો માટે `f32` સંચય ઓવરફ્લો ન થવું જરૂરી છે; કોસાઇન દૂરતા માટે વધારેવામાં શૂન્યેતર વેક્ટરો જરૂરી છે; `numeric` માટે 38 અંકોથી વધુ ચોકસાઈ ન હોવી જરૂરી છે.
- `LocalOnly`: એવા ઓપરેટરો જે TiKV સાથે સુસંગત રાખી શકાતા નથી, જેમ કે ફ્લોટ-થી-પૂર્ણાંક રૂપાંતરણ, અસીમિત અથવા 38 અંકોથી વધુ `numeric` મૂલ્યો, રેગેક્સ `~`/`~*`, બિન-C કોલેશન્સ, `JSONB` અને `INET`, તેમજ `Int128`/`Uint128`/`Uuid` લિટરલ્સ અને TiPB કંપાઈલર દ્વારા ઉત્સર્જિત કરી શકાય નહીં એવા અપ્રતિસ્થાપિત પેરામીટર્સ.

## અર્થવિજ્ઞાન

- ત્રિ-મૂલ્ય તર્ક: `AND` અને `OR` શોર્ટ-સર્કિટ કરે છે; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` અને `NULLIF` PostgreSQL અર્થવિજ્ઞાનનું પાલન કરે છે.
- ઓવરફ્લો `22003` પરત કરે છે; શૂન્યથી ભાગાકાર `22012` પરત કરે છે.
- બેચ ફિલ્ટરિંગ માત્ર એવી હરોળો જ સચાવે છે જેમનું પરિણામ `TRUE` હોય; અસ્તિત્વમાં રહેલો સિલેક્શન વેક્ટર બિટવાઇઝ ઇન્ટરસેક્ટ કરવામાં આવે છે.
