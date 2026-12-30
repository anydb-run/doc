# anydb_index

anydb ના સેકન્ડરી ઇન્ડેક્સ, ક્લસ્ટર્ડ વેલ્યૂ, વેક્ટર ઇન્ડેક્સ અને ઑનલાઇન રીબેકફિલ.

કી-વેલ્યૂ એન્કોડિંગ TiKV 9 ના `IndexScanExecutor` સાથે સખત રીતે અનુરૂપ છે: અનન્ય ક્લસ્ટર્ડ ઇન્ડેક્સ `IndexValueForClusteredIndexVersion1` માં લખાય છે, સામાન્ય ઇન્ડેક્સ હેન્ડલને કીના અંતે ઉમેરે છે, PostgreSQL ના `NULLS DISTINCT` અને `NULLS NOT DISTINCT` બંનેના નિશ્ચિત અર્થ છે. આંશિક ઇન્ડેક્સ અને એક્સપ્રેશન ઇન્ડેક્સ લખાતાં પહેલાં સ્થાનિક રીતે મૂલ્યાંકિત થાય છે, `INCLUDE` કવરેજ કૉલમના સ્થાનિક મૂલ્યો સંગ્રહિત થાય છે અને `KvScan` દ્વારા ડિકોડ થાય છે, TiKV સુધી પુશડાઉન થતાં નથી.

વેક્ટર ઇન્ડેક્સ KV નેબરહુડ ટેબલ અને `VectorFloat32` બાઇનરી લેઆઉટ પૂરા પાડે છે, Mode A ના `[0x04, scope]` પ્રમાણે પાર્ટિશન કરે છે, અને L2, કોસાઇન તથા ઇનર પ્રોડક્ટ રિટ્રિવલને સપોર્ટ કરે છે. ઑનલાઇન ઇન્ડેક્સ બનાવવા માટે `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` સ્ટેટ મશીનનો ઉપયોગ થાય છે; માત્ર `Public` ઑપ્ટિમાઇઝર માટે દૃશ્યમાન છે.

## ઉપયોગ

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // કી કૉલમ, INCLUDE કૉલમ અને હેન્ડલ ડિકોડ કરો; ટેબલ પર પાછા જવાની જરૂર નથી.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ઇન્ટરફેસ

### કી અને વેલ્યૂ

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` ના નિશ્ચિત આઠ બાઇટ; `Common` (બધા Mode A ટેબલ સામેલ) વર્ઝનવાળો હેડર `tail_len | 125 | 1 | 127 | u16_be(len)` ઉપયોગ કરે છે.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` પ્રમાણે હેન્ડલ અને વેલ્યૂ માર્કર ઉમેરવાનો નિર્ણય કરે છે; `IndexSpec::key_of` માત્ર કી એન્કોડ કરે છે, જેનો ઉપયોગ ડિલીશન અને કવરિંગ ઇન્ડેક્સ માટે ફરી થાય છે.
- `IndexSpec` પહેલી વાર ઉપયોગમાં આવે ત્યારે સાંભરેલો કી પ્રીફિક્સ કૅશ કરે છે; ત્યાર પછીના એન્ટ્રી અને ડિકોડિંગમાં લેઆઉટનું પુનઃપરીક્ષણ થતું નથી.
- `IndexSpec::decode`: કી કૉલમ, `INCLUDE` કૉલમ અને હેન્ડલ પુનઃસ્થાપિત કરે છે.
- `supports_tikv_index_pushdown`: `INCLUDE` કૉલમ હાજર હોય ત્યારે `false` પાછું આપે છે.

### આંશિક ઇન્ડેક્સ અને એક્સપ્રેશન ઇન્ડેક્સ

- `ExprPlan`: `compile_expr` દ્વારા ડિરેક્ટરીમાં રહેલા બાઇટ્સમાંથી કમ્પાઇલ થાય છે અને `anydb_expr` ના ફ્લેટ IR મૂલ્યાંકનનો ફરી ઉપયોગ કરે છે.
- `Maintainer::on_update`: પ્રેડિકેટ `false/NULL <-> true` વચ્ચે બદલાય ત્યારે માત્ર અનુરૂપ એન્ટ્રી ઉમેરે અથવા દૂર કરે છે.

### વેક્ટર ઇન્ડેક્સ

- `KvHnsw`: નેબરહુડ રો, વેક્ટર રો, ટોમ્બસ્ટોન રો અને મર્જ થવાની રાહ જોતી ક્યૂના કી અંતરાલ; Mode A નો સ્કોપ સ્વાભાવિક રીતે અલગ રાખે છે.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: લખાણ, મર્જિંગ, ટોમ્બસ્ટોન અને રિટ્રિવલ; રિટ્રિવલ વિરલ ગ્રાફ પર સીમિત નેબરહુડના પૂરક સાથે થાય છે અને સંપૂર્ણ વેક્ટર સ્કેનમાં ઘટતું નથી.
- `KvHnswIndex::with_logical_prefix`: કૉલરના લૉજિકલ પ્રીફિક્સથી SQL ના ફિઝિકલ ટેબલ પ્રીફિક્સને બદલે છે, જેથી Valkey Search જેવા બિન-SQL એન્જિન અલગ સંગઠન અને રિસાયક્લિંગ ડોમેનમાં એક જ અમલીકરણ સાંભાળી શકે.
- `KvHnswIndex::with_hnsw_params`: પહેલી વાર કૉન્ફિગરેશન રો લખતી વખતે ઉપયોગમાં લેવાતા `M` અને `EF_CONSTRUCTION` નિર્દિષ્ટ કરે છે.
- `UpperLayerCache`: `BoundedLru` પર આધારિત નેબરહુડ રોનો માત્ર-વાંચવાનો કૅશ; હિટ થાય ત્યારે ટોમ્બસ્ટોન રો વધારામાં વાંચાતાં નથી અને મર્જિંગમાં માત્ર બદલાયેલી કી જ અમાન્ય થાય છે.

### ઑનલાઇન રીબેકફિલ

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: સ્ટેટ પ્રમાણે લખાણ અને ડિલીશન જાળવવાનો નિર્ણય કરે છે.
- `write_reorg_batch`: એક TiKV ટ્રાન્ઝેક્શનમાં સીમિત સંખ્યામાં ઇતિહાસિક એન્ટ્રી લખે છે; પહેલાં તબક્કાના કમિટમાં `one_pc_commit_ts` પાછું આવે તો સીધું સમાપ્ત થાય છે અને વધારાનું `Commit` મોકલાતું નથી. બે-તબક્કાના કમિટમાં `min_commit_ts` અને `tso` માંથી મોટું મૂલ્ય લેવામાં આવે છે; કમિટ નિષ્ફળ જાય તો લૉક શક્ય તેટલું રોલબૅક કરવામાં આવે છે. `NULLS DISTINCT` ડિગ્રેડ એન્ટ્રી પર હવે `Assertion::NotExist` જોડાતું નથી અને પુનરાવર્તિત રીબેકફિલ અનન્યતા સંઘર્ષનો ખોટો નિર્ણય કરતું નથી.
