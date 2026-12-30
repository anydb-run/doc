# anydb_partition

anydb को घोषणात्मक पार्टिशन स्तर।

`RANGE`、`LIST`、`HASH` र बहुस्तरीय उपपार्टिशनहरूले एउटै पार्टिशन डायरेक्टरी साझा गर्छन्। प्रत्येक पार्टिशनको आफ्नै `phys_table_id` हुन्छ; `DROP PARTITION` ले केवल एउटा भौतिक अन्तराल नष्ट गर्छ, त्यसैले यसमा लाग्ने समय इतिहासका पङ्क्ति सङ्ख्यासँग सम्बन्धित हुँदैन।

पार्टिशन क्रिपिङले TiKV मा अझै कार्यान्वयन नभएको `TypePartitionTableScan` मा निर्भर रहँदैन: प्लानरले पहिले प्रेडिकेटअनुसार क्रिप गर्छ, त्यसपछि मिलेका पार्टिशनहरूलाई सीमित समान्तरता भएका `Append` मा विस्तार गर्छ। रेन्ज रूटिङ निरन्तर सीमाहरूमा द्विआधारी खोज हो, लिस्ट रूटिङ एकपटकको सामान्यीकृत टपल खोज हो

क्रस-पार्टिसन `UPDATE` मा स्रोत र लक्ष्य भौतिक तालिका फरक हुँदा एक-चरण सबमिसन निषेधित हुन्छ र सबै एउटै Percolator कार्यान्वयनबाट हुन्छ। मटेरियलाइज्ड भ्यु रिफ्रेस र CDC इन्क्रिमेन्टल उपरिधिकरणका लागि `anydb_ddl` हेर्नुहोस्।

## प्रयोग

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
  // एउटा पार्टिसन मिल्दा एकपटक मात्र स्क्यान पठाइन्छ; दस हजारभन्दा बढी पार्टिसन मिल्दा पनि विन्डो बजेट नाघ्दैन।
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## इन्टरफेस

### पार्टिसन डाइरेक्टरी

- `SchemeCfg`, `PartitionScheme::new`: पार्टिसन कुञ्जी, रणनीति र रूट तालिकाको पहिचान घोषणा गर्छ; निर्माणमा सीमाको चौडाइ, प्रकार र ओभरल्याप जाँच गर्छ।
- `PartitionMeta`: पार्टिसनको नाम, लोजिकल तालिका नम्बर, भौतिक तालिका नम्बर, वैकल्पिक `TierPolicy` ओभरराइड र जीवनचक्र अवस्था।
- `PartitionDirectory::route`: प्रत्येक तहको पार्टिसन कुञ्जीअनुसार लिफ पार्टिसनसम्म राउट गर्छ, `INSERT`/`UPDATE` ले प्रयोग गर्छ।
- `PartitionDirectory::prune`: `PartPred` अनुसार काटेर दायरको क्रममा व्यवस्थित लिफ सूची फिर्ता गर्छ; `Detached` पार्टिसन स्वतः बाहिर राखिन्छ।
- `PartitionDirectory::attach`, `create_default`: नयाँ पार्टिसन थप्नुअघि `DEFAULT` पार्टिसनका मौज्दात पङ्क्तिहरू स्क्यान गर्छ; नयाँ सीमा वा स्पष्ट पार्टिसनमा मिल्दा अस्वीकार गर्छ।
- `PartitionDirectory::set_tier_policy`: पार्टिसनअनुसार तालिका-स्तरीय नीति ओभरराइड गर्छ; `Hash` पार्टिसनले दायरा-आधारित स्वचालित टियरिङ अस्वीकार गर्छ।
- `begin_detach`, `poll_detach`, `drop_partition`: दुई-चरण डिटेचमेन्ट; पहिले नयाँ लेखन अस्वीकार गरी उक्त पार्टिसन र त्यसको उप-ट्रीका प्रत्येक लिफ भौतिक तालिकाका पुराना कार्यान्वयन खाली हुनेसम्म पर्खाइ गर्छ, त्यसपछि ती भौतिक तालिका मेटाउँछ; असफल भएमा पुनः कल गर्न सकिन्छ।
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` सत्य हुँदा लोजिकल तालिका नम्बर रूट तालिका लिन्छ, भौतिक तालिका नम्बर सधैं लिफ पार्टिसनतिर सङ्केत गर्छ।

### फ्यानआउट र क्रमबद्ध प्रारम्भिक बन्द

- `FanoutBudget`: `kv/flow` लाई प्याक गर्ने अनुकूली विन्डो; `max_in_flight` ले एउटा विन्डोको अधिकतम समानान्तरता निर्धारण गर्छ।
- `AppendPlan::execute`: विन्डोअनुसार स्क्यान सबमिट गर्छ; होस्टले विन्डोभित्र समानान्तर निष्पादन गर्छ, विन्डो सङ्ख्या पार्टिसन सङ्ख्यासँगै रैखिक रूपमा बढ्छ, र एकै समयमा चलिरहेका स्क्यानहरूको सङ्ख्या सीमित रहन्छ।
- `AppendPlan::execute_stream`: हरेक पृष्ठ पूरा हुनासाथ कलरलाई उपभोगका लागि हस्तान्तरण गर्छ, पुराना पार्टिसनका पङ्क्तिहरू राख्दैन; कलब्याकले `ControlFlow::Break` फिर्ता गर्दा तुरुन्तै रोकिन्छ, पछिका पार्टिसन स्क्यान गर्दैन, र हरेक विन्डो सुरु हुँदा कथन बजेट जाँच गर्छ।
- `OrderedAppendPlan`: `ORDER BY` ले पूर्ण दायरा पार्टिसन कुञ्जीदेखि सुरु हुन्छ र कुनै अवशिष्ट फिल्टर प्रेडिकेट छैन भने, पार्टिसन क्रमअनुसार स्क्यान गरी अगाडि बन्द गर्छ; डिफल्ट पार्टिसन, गैर-दायरा रणनीति वा असंरेखित क्रममा स्वतः सामान्य `Append` मा फर्किन्छ। छोटो पृष्ठ पूर्ण रूपमा प्रयोग नभए होस्टको उल्लङ्घन मानिन्छ।

### पार्टिसन-पार पङ्क्ति स्थानान्तरण

- `MovePlan`: स्रोत/लक्ष्य पथ, दुई तहका पार्टिसन कुञ्जीहरू, पुराना र नयाँ पङ्क्ति तथा तिनका इन्डेक्स आइटम, र पुनःजाँच गर्नुपर्दा अद्वितीयता प्रतिबन्धहरू।
- `move_row`: पुरानो पङ्क्तिलाई लक गरी त्यसका मान योजनामा उल्लिखित पुरानो पङ्क्तिसँग मेल खान्छन् भनी जाँच गर्छ, पुरानो पङ्क्ति र इन्डेक्स मेटाउँछ, लक्ष्य सीमा र अद्वितीयता प्रतिबन्ध जाँच गर्छ, नयाँ पङ्क्ति र इन्डेक्स समावेश गर्छ, र PostgreSQL को क्रमअनुसार `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` तथा `RETURNING` ट्रिगर गर्छ; `BEFORE UPDATE` घटनाले OLD र NEW दुवै मान बोक्छ। लक गरिएको मान मेल नखाने अवस्थामा `40001` फिर्ता गरी समानान्तर संशोधन भइसकेका पङ्क्ति स्थानान्तरण हुनबाट रोकिन्छ।
- स्रोत र लक्ष्य भौतिक तालिका फरक हुँदा `MoveTxnReq::forbid_one_pc` सधैँ सत्य हुन्छ; ब्याकएन्डले तैपनि एक-चरणीय कमिटमा त्रुटि फिर्ता गर्छ।
- `MoveHost`: ट्रान्जेक्सनभित्र लकिङ, पङ्क्ति र इन्डेक्सको पढाइ-लेखाइ, अद्वितीयता पत्ता लगाउने कार्य, र ट्रिगरका लागि `!Send` होस्ट भूमिका।
