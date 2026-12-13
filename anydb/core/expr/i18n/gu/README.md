# anydb_expr

anydb નું શુદ્ધ ગણનાત્મક સ્કેલર એક્સપ્રેશન કર્નેલ.

એક્સપ્રેશન સપાટ સ્લાઇસ `ExprIr` તરીકે કમ્પાઇલ થાય છે; એ જ IR શૂન્ય-આલોકનવાળા એક-રોજ મૂલ્યાંકન અને `fearless_simd` પર આધારિત કૉલમ-વાઇઝ માઇક્રો-બેચ મૂલ્યાંકન — બંનેને સંચાલિત કરે છે. અંતર્નિહિત ફંક્શનો PostgreSQL 19 માં સામાન્ય રીતે ઉપયોગમાં લેવાતા સ્કેલર, વિસ્તૃત પૂર્ણાંકો અને JSONB ને આવરી લે છે.

પાર્સર, ડિરેક્ટરી અને સ્ટોરેજ એન્જિન પર નિર્ભર ન હોવાથી તે ડેટાબેસ કનેક્શન વિના ઑફલાઇન ચાલી શકે છે.

## ઉપયોગ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// સ્થિર એક્સપ્રેશન: 2 + 3, સીધું જ રીડ-ઓનલી સેગમેન્ટમાં રહે છે.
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

// એક-રોજ મૂલ્યાંકન: કૉલમનાં મૂલ્યો મૂલ્યાંકન સંદર્ભ દ્વારા પૂરાં પાડવામાં આવે છે.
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

// કૉલમ-વાઇઝ મૂલ્યાંકન: એ જ IR માઇક્રો-બેચને ફિલ્ટર કરે છે અને સિલેક્શન વેક્ટર અપડેટ કરે છે.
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

ડિફૉલ્ટ રીતે કોઈપણ ડાયલેક્ટ સુવિધા સક્રિય નથી; માત્ર ડાયલેક્ટથી સ્વતંત્ર સ્કેલર કર્નેલ અને PostgreSQL સિમેન્ટિક્સ જ કમ્પાઇલ થાય છે.

- `pg`: PostgreSQL સિમેન્ટિક્સ અને પુશડાઉન નિર્ણય.
- `mariadb`: MariaDB અંકગણિત, `ENUM`/`SET`, `YEAR`, વેક્ટર-ટેક્સ્ટ રૂપાંતરણ, JSON અને `MATCH AGAINST` મોડ્યુલ.
- `oracle`: Oracle-વિશિષ્ટ ફંક્શનો, જેમાં `NVL`, `DECODE`, `TO_CHAR`, તારીખો અને રેગ્યુલર એક્સપ્રેશન શાખાઓ સામેલ છે.

દરેક ઉચ્ચ-સ્તરીય crate માત્ર પોતાના વાસ્તવિક મૂલ્યાંકન માટે જરૂરી ડાયલેક્ટ સક્રિય કરે છે; તેથી Valkey અને કન્ટ્રોલ-પ્લેન બિલ્ડ SQL ડાયલેક્ટ એક્સપ્રેશન કમ્પાઇલ કરતા નથી.

## ઇન્ટરફેસ

- `ExprIr`, `ExprId`, `ExprNode`: સપાટ એક્સપ્રેશન ટ્રી; નોડ્સ અને પેરામીટર અલગ-અલગ બે સ્લાઇસમાં સંગ્રહિત હોય છે, અને તે `'static const` સ્થિર મૂલ્યો તથા કમ્પાઇલ-સમયના ફોલ્ડિંગને સપોર્ટ કરે છે.
- `EvalCtx`, `eval_row`: એક-રોજ મૂલ્યાંકન; સ્થિર સ્ટેક ફ્રેમનો ઉપયોગ કરીને પુનરાવર્તી રીતે નિષ્પાદન થાય છે અને અંકગણિત તથા તુલનાઓ માટે કોઈ આલોકન થતું નથી.
- `eval_batch`, `eval_batch_project`: કૉલમ-વાઇઝ માઇક્રો-બેચ મૂલ્યાંકન; ફિલ્ટરિંગ અને `int4` અંકગણિત પ્રોજેક્શન SIMDનો ઉપયોગ કરે છે, `SelVec` અપડેટ કરે છે અને પરિણામ એક-રોજ મૂલ્યાંકન સાથે સુસંગત રહે છે.
- `can_cast`, `type_class`: કમ્પાઇલ-સમયનું રૂપાંતરણ મેટ્રિક્સ, જે અંતર્નિહિત, એસાઇનમેન્ટ અને સ્પષ્ટ રૂપાંતરણોમાં ભેદ કરે છે.
- `FuncId`, `FUNC_BY_NAME`: `phf` પરફેક્ટ હેશિંગવાળું અંતર્નિહિત ફંક્શન રજિસ્ટ્રી.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV પુશડાઉન સિમેન્ટિક્સના નિર્ણય; `ExprIr`ના સામાન્ય ઉપ-એક્સપ્રેશનને મેમોરાઇઝ કરીને જટિલતા `O(V + E)` રાખે છે.
- `SchemaHint`, `ColumnHint`: કૉલમો અને પેરામીટરોના સ્થિર પ્રકારો, `numeric`ની ચોકસાઈ અને ટેક્સ્ટ સોર્ટિંગ નિયમો.

## અંતર્નિહિત ફંક્શનો

- સ્ટ્રિંગ્સ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; સબસ્ટ્રિંગ શોધ `memchr::memmem` પર આધારિત છે.
- રેગ્યુલર એક્સપ્રેશન્સ: માત્ર યુઝર-પરિભાષિત રેગ્યુલર ઓપરેટરો અને `regexp_*` ફંક્શનો જ `regex` તથા `fancy-regex`નો ઉપયોગ કરે છે.
- સમય અને UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, તેમજ `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` સાથે સંબંધિત ફંક્શનો; `sonic-rs` પર આધારિત.
- ગણિત અને હેશ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` વગેરે.
- વેક્ટર્સ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; માઇક્રોકોર TiKVના `VectorFloat32` સાથે સુસંગત છે.
- `i8`થી `u128` સુધીના વિસ્તૃત પૂર્ણાંકો માટે ઓવરફ્લો અને શૂન્યથી ભાગવાની ચકાસણી `anydb_int`ને સોંપવામાં આવે છે.

## TiKV પુશડાઉન

- `ExactPushable`: ત્રણ-મૂલ્ય તર્ક, `IS NULL`, પૂર્ણાંક અને સ્થિર-લંબાઈના બાઇનરી તુલનાઓ, `vec_l2_norm` અને `vec_dims` જેવા સંપૂર્ણપણે સમતુલ્ય સિમેન્ટિક ઓપરેટરો.
- `GuardPushable`: પુશડાઉન કરી શકાય તે પહેલાં એક્ઝિક્યુશન સ્તરે શરતોનું પ્રમાણીકરણ જરૂરી છે. ફ્લોટિંગ-પોઇન્ટ ઓપરેટરો માટે ઑપરેન્ડ્સ અને પરિણામ મર્યાદિત હોવા જોઈએ; પૂર્ણાંક ભાગવાળા ઓપરેટરો માટે ભાજક શૂન્ય ન હોવો જોઈએ અને ભાગફળ ઓવરફ્લો ન થવું જોઈએ; વેક્ટર અંતર માટે `f32` એક્યુમ્યુલેશન ઓવરફ્લો ન થવું જોઈએ; કોસાઇન અંતર માટે વેક્ટર શૂન્ય ન હોવું જોઈએ; `numeric` માટે ચોકસાઈ 38થી વધુ ન હોવી જોઈએ.
- `LocalOnly`: ફ્લોટિંગ-પોઇન્ટને પૂર્ણાંકમાં રૂપાંતરિત કરવા, અમર્યાદિત અથવા 38થી વધુ બિટના `numeric`, રેગ્યુલર એક્સપ્રેશન `~`/`~*`, C સિવાયના સોર્ટિંગ નિયમો, `JSONB` અને `INET` જેવા TiKV સાથે સુસંગત રાખી શકાય નહીં તેવા ઓપરેટરો, તેમજ TiPB કમ્પાઇલર અમલમાં મૂકી ન શકે તેવા `Int128`/`Uint128`/`Uuid` લિટરલ્સ અને અપ્રતિસ્થાપિત પેરામીટરો.

## સિમેન્ટિક્સ

- ત્રણ-મૂલ્ય તર્ક: `AND` અને `OR` શોર્ટ-સર્કિટ કરે છે; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` અને PostgreSQL સાથે સુસંગત છે.
- ઓવરફ્લો પર `22003` અને શૂન્યથી ભાગવા પર `22012` પાછા કરે છે.
- બેચ ફિલ્ટરિંગ માત્ર `TRUE` પરિણામવાળી હરોળો જ રાખે છે અને અસ્તિત્વમાં રહેલા સિલેક્શન વેક્ટરનું બિટવાઇઝ ઇન્ટરસેક્શન કરે છે.
