# anydb_partition

anydb નું ડેક્લેરેટિવ પાર્ટિશનિંગ સ્તર.

`RANGE`、`LIST`、`HASH` અને બહુસ્તર સબપાર્ટિશન એક જ પાર્ટિશન ડિરેક્ટરી વહેંચે છે. દરેક પાર્ટિશન પાસે સ્વતંત્ર `phys_table_id` છે, `DROP PARTITION` માં માત્ર એક ભૌતિક અંતરવોહનો નાશ થાય છે, જેનો સમય ઇતિહાસ પંજોની સંખ્યા સાથે સંબંધિત નથી.

પાર્ટિશન ક્રિપિંગ TiKV માં હજી અપ્લમ્પલ `TypePartitionTableScan` પર આધારિત નથી: પ્લાનર પહેલા પિયેદિક્ષ મુજબ ક્રિપ કરે છે, પછી મેચ થયેલા પાર્ટિશનને સીમિત સમાંક્રમિક `Append` માં વિસ્તૃત કરે છે. રેન્જ રાઉટિંગ સતત બોર્ડર પર બાઇનરી સર્ચ છે, લિસ્ટ રાઉટિંગ એક નોર્મલાઇઝ્ડ ટ્યુપલ લૂકઅપ છે, હેશ રાઉટિંગ એક મોડ્યુલો લૂકઅપ છે.

ક્રોસ-પાર્ટિશન `UPDATE` માં સોર્સ અને ટાર્ગેટ ભૌતિક ટેબલ અલગ હોય ત્યારે એક-ફેઝ કમિટ નિષેધિત છે, અને એક જ Percolator ટ્રાન્ઝેક્શન વાપરવામાં આવે છે. મટિરાલાઇઝ્ડ વ્યૂ રિફ્રેશ અને CDC ઇન્ક્રિમેન્ટલ મેન્ટેનન્સ માટે `anydb_ddl` જુઓ.

## ઉપયોગ

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // એક પાર્ટિશન મેચ થાય ત્યારે માત્ર એક સ્કૅન મોકલાય છે; દસ હજાર પાર્ટિશન મેચ થાય ત્યારે પણ વિંડો બજેટ વટાવી નથી.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ઇન્ટરફેસ

### પાર્ટિશન ડિરેક્ટરી

- `SchemeCfg`, `PartitionScheme::new`: પાર્ટિશન કી, પોલિસી અને રૂટ ટેબલ ઓળખ ઘોષિત કરે; કન્સ્ટ્રક્શન દરમિયાન બોર્ડર પહોળાઈ, ટાઈપ અને ઓવરલેપનું સત્તાપ્રમાણીકરણ કરે.
- `PartitionMeta`: પાર્ટિશન નામ, લોજિકલ ટેબલ નંબર, ભૌતિક ટેબલ નંબર, વૈકલ્પિક `TierPolicy` ઓવરરાઇડ અને લાઇફસિક્સ્ટીમ સ્ટેટસ.
- `PartitionDirectory::route`: દરેક સ્તરના પાર્ટિશન કી મુજબ લીફ પાર્ટિશન પર રાઉટ કરે, જે `INSERT`/`UPDATE` માટે વપરાય છે.
- `PartitionDirectory::prune`: `PartPred` મુજબ ક્રિપ કરે, રેન્જ ક્રમમાં ગોઠવેલી લીફ લિસ્ટ પાછી આપે; `Detached` પાર્ટિશન સ્વયંભૂ બાદ કરાય છે.
- `PartitionDirectory::attach`, `create_default`: નવો પાર્ટિશન ઉમેરવા પહેલાં `DEFAULT` પાર્ટિશનના હાજર પંજો સ્કૅન કરે, નવી બોર્ડર અથવા સ્પષ્ટ પાર્ટિશન મેચ થાય ત્યારે નકારી દે.
- `PartitionDirectory::set_tier_policy`: પાર્ટિશન પ્રમાણે ટેબલ-સ્તર પોલિસી ઓવરરાઇડ કરે; `Hash` પાર્ટિશન રેન્જ-આધારિત ઓટોમેટિક ટિયરિંગ નકારે છે.
- `begin_detach`, `poll_detach`, `drop_partition`: દ્વિ-ફેઝ ડિટેચમેન્ટ; પહેલા નવા લેખનો નકારે અને તે પાર્ટિશન અને તેની સબટ્રીમાં દરેક લીફ ભૌતિક ટેબલના જૂના ટ્રાન્ઝેક્શન ખાલી થવાની અપેક્ષા રાખે, પછી તે ભૌતિક ટેબલનો નાશ કરે, નિષ્ફળતા પછી ફરીથી કૉલ કરી શકાય.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` સાચું હોય ત્યારે લોજિકલ ટેબલ નંબર રૂટ ટેબલ ધરાવે છે, ભૌતિક ટેબલ નંબર હંમેશા લીફ પાર્ટિશન તરફ સૂચવે છે.

### ફાનઆઉટ અને ક્રમબદ્ધ પ્રારંભિક રોક

- `FanoutBudget`: `kv/flow` ની આદાપ્ટિવ વિંડોને લપસે, `max_in_flight` એકલી વિંડોની સમાંક્રમિકતાની ઉપરલી મર્યાદા નક્કી કરે છે.
- `AppendPlan::execute`: વિંડો પ્રમાણે સ્કૅન સબમિટ કરે, હોસ્ટ વિંડોની અંદર સમાંક્રમિક રીતે ચલાવે, વિંડોની સંખ્યા પાર્ટિશન સંખ્યા સાથે રેખીય રીતે વધે છે, સમાંક્રમિક સ્કૅનની સંખ્યા સીમિત રહે છે.
- `AppendPlan::execute_stream`: દરેક પેજ પૂર્ણ થાય એટલે તે કૉલરને આપવામાં આવે છે, ઇતિહાસ પાર્ટિશન પંજો રાખવામાં નથી આવતા; કૉલબેક `ControlFlow::Break` પરત કરે ત્યારે તુરંત રોકાય છે, પછીના પાર્ટિશન સ્કૅન થતા નથી, અને દરેક વિંડો રાઉન્ડની શરૂઆતે સ્ટેટમેન્ટ બજેટ તપાસાય છે.
- `OrderedAppendPlan`: જ્યારે `ORDER BY` સંપૂર્ણ રેન્જ પાર્ટિશન કીથી શરૂ થાય છે અને કોઈ શેષ ફિલ્ટરિંગ પિયેદિક્ષ ન હોય, ત્યારે પાર્ટિશન ક્રમમાં સ્કૅન કરી અગ્રેસીમેન્ટ કરે; ડિફૉલ્ટ પાર્ટિશન, non-range પોલિસી અથવા non-aligned સોર્ટિંગ સ્વયંભૂ સામાન્ય `Append` પર પાછું ફેરવાય. ટૂંકું પેજ ન ખલાસ થાય તો તેને હોસ્ટનું ચુકવરૂપ ધરાવવામાં આવે.

### ક્રોસ-પાર્ટિશન પંજ સ્થાનાંતરણ

- `MovePlan`: સોર્સ/ટેર્ગેટ પાથ, બે સ્તરના પાર્ટિશન કી, જૂનો પંજ અને નવો પંજ તેમની ઇન્ડેક્સ ઇન્ટ્રી, અને ફરી ચકાસવું પડતું યુનિક કન્સ્ટ્રેન્ટ.
- `move_row`: જૂનો પંજ લૉક કરી તેની કિંમતો યોજનામાંના જૂના પંજ સાથે મિલન થાય તે ચકાસે, જૂનો પંજ અને ઇન્ડેક્સ કાઢે, ટાર્ગેટ બોર્ડર અને યુનિક કન્સ્ટ્રેન્ટ ચકાસે, નવો પંજ અને ઇન્ડેક્સ મૂકે, PostgreSQL ક્રમ મુજબ `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` અને `RETURNING` ફાયર કરે; `BEFORE UPDATE` ઇવેન્ટ એકસાથે OLD અને NEW કિંમતો ધરાવે છે. લૉક કરેલી કિંમતો મિલન ન થાય ત્યારે `40001` પરત કરે, જેથી સમાંક્રમિક રીતે બદલાયેલા પંજ સ્થાનાંતરિત ન થાય.
- સોર્સ અને ટાર્ગેટ ભૌતિક ટેબલ અલગ હોય ત્યારે `MoveTxnReq::forbid_one_pc` હંમેશા સાચું હોય છે; બેકએન્ડ હજી પણ એક-ફેઝ કમિટ પરત કરે ત્યારે ભૂલ દર્શાવાય છે.
- `MoveHost`: ટ્રાન્ઝેક્શનની અંદર લૉક, પંજ અને ઇન્ડેક્સની વાંચ/લેખ, યુનિકિસ પ્રોબ, ટ્રિગરના `!Send` હોસ્ટ રોલ.
