# anydb_partition

anydb की घोषणात्मक पार्टिशन परत।

`RANGE`, `LIST`, `HASH` और बहु-स्तरीय उप-पार्टिशन एक ही पार्टिशन डायरेक्टरी साझा करते हैं। प्रत्येक पार्टिशन का एक स्वतंत्र `phys_table_id` होता है; `DROP PARTITION` को केवल एक भौतिक अंतराल नष्ट करना पड़ता है, जिसमें लगने वाला समय ऐतिहासिक पंक्तियों की संख्या से स्वतंत्र होता है।

पार्टिशन प्रूनिंग TiKV में अभी तक लागू न किए गए `TypePartitionTableScan` पर निर्भर नहीं करती: प्लानर पहले प्रेडिकेट के आधार पर प्रूनिंग करता है, फिर मेल खाने वाले पार्टिशन को सीमित समवर्ती `Append` में विस्तारित करता है। रेंज रूटिंग निरंतर सीमाओं पर बाइनरी खोज है, लिस्ट रूटिंग एक बार सामान्यीकृत टपल खोज है, और हैश रूटिंग एक बार मॉड्यूलो खोज है।

क्रॉस-पार्टिशन `UPDATE` में, जब स्रोत और लक्ष्य भौतिक तालिकाएँ अलग होती हैं, तो एक-चरण सबमिशन निषिद्ध होता है; सभी एक ही Percolator ट्रांज़ैक्शन से गुजरते हैं। मैटरलाइज़्ड व्यू रीफ्रेश और CDC इंक्रीमेंटल मेंटेनेंस के लिए `anydb_ddl` देखें।

## उपयोग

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
  // एक पार्टिशन मिलने पर केवल एक बार स्कैन भेजा जाता है; दस हज़ारों पार्टिशन मिलने पर भी विंडो बजट से परे नहीं जाती।
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## इंटरफ़ेस

### पार्टिशन डायरेक्टरी

- `SchemeCfg`, `PartitionScheme::new`: पार्टिशन कुंजी, रणनीति और रूट टेबल की पहचान घोषित करते हैं; निर्माण पर सीमा की चौड़ाई, प्रकार और ओवरलैप की जाँच करते हैं।
- `PartitionMeta`: पार्टिशन का नाम, लॉजिकल टेबल नंबर, भौतिक टेबल नंबर, वैकल्पिक `TierPolicy` ओवरराइड और लाइफ़साइकल स्थिति।
- `PartitionDirectory::route`: प्रत्येक स्तर की पार्टिशन कुंजी के आधार पर लीफ़ पार्टिशन तक रूट करता है, जिसका उपयोग `INSERT`/`UPDATE` में होता है।
- `PartitionDirectory::prune`: `PartPred` के आधार पर प्रूनिंग करता है और रेंज के क्रम में व्यवस्थित लीफ़ सूची लौटाता है; `Detached` पार्टिशन स्वतः बाहर रखे जाते हैं।
- `PartitionDirectory::attach`, `create_default`: नया पार्टिशन जोड़ने से पहले `DEFAULT` पार्टिशन की मौजूदा पंक्तियों को स्कैन करता है; नई सीमा या स्पष्ट पार्टिशन से मेल खाने पर अस्वीकार कर देता है।
- `PartitionDirectory::set_tier_policy`: पार्टिशन के अनुसार टेबल-स्तरीय नीति को ओवरराइड करता है; `Hash` पार्टिशन रेंज-आधारित स्वचालित टियरिंग को अस्वीकार करते हैं।
- `begin_detach`, `poll_detach`, `drop_partition`: द्वि-चरण डिटाचमेंट; पहले नई लिखाई से इंकार करता है और इस पार्टिशन तथा उसके सब-ट्री के प्रत्येक लीफ़ भौतिक टेबल के पुराने ट्रांज़ैक्शन खाली होने की प्रतीक्षा करता है, फिर इन भौतिक टेबलों को नष्ट करता है; विफलता के बाद दोबारा कॉल किया जा सकता है।
- `PartitionDirectory::publication_identity`: जब `publish_via_partition_root` सत्य हो, तो लॉजिकल टेबल नंबर रूट टेबल से लिया जाता है; भौतिक टेबल नंबर हमेशा लीफ़ पार्टिशन की ओर इंगित करता है।

### फैनआउट और क्रमबद्ध प्रारंभिक समाप्ति

- `FanoutBudget`: `kv/flow` का अनुकूली विंडो लपेटता है; `max_in_flight` प्रति-विंडो समवर्ती सीमा निर्धारित करता है।
- `AppendPlan::execute`: विंडो के अनुसार स्कैन सबमिट करता है; होस्ट विंडो के भीतर समवर्ती रूप से निष्पादित करता है; विंडो की संख्या पार्टिशन की संख्या के साथ रैखिक रूप से बढ़ती है, और साथ ही चल रहे स्कैन की संख्या सीमित रहती है।
- `AppendPlan::execute_stream`: प्रत्येक पेज पूरा होते ही उसे कॉलर को उपभोग के लिए सौंपता है, ऐतिहासिक पार्टिशन पंक्तियों को नहीं रखता; यदि कॉलबैक `ControlFlow::Break` लौटाता है, तो तुरंत रुक जाता है, आगे के पार्टिशन नहीं स्कैन करता, और प्रत्येक विंडो की शुरुआत में स्टेटमेंट बजट की जाँच करता है।
- `OrderedAppendPlan`: जब `ORDER BY` पूर्ण रेंज पार्टिशन कुंजी से शुरू हो और कोई अवशिष्ट फ़िल्टरिंग प्रेडिकेट न हो, तो पार्टिशन के क्रम में स्कैन करता है और समय से पहले समाप्त कर देता है; डिफ़ॉल्ट पार्टिशन, गैर-रेंज रणनीति या गैर-संरेखित सॉर्टिंग होने पर स्वतः सामान्य `Append` पर वापस आ जाता है। यदि छोटा पेज पूरी तरह उपयोग नहीं हुआ, तो उसे होस्ट का उल्लंघन माना जाता है।

### क्रॉस-पार्टिशन पंक्ति स्थानांतरण

- `MovePlan`: स्रोत/लक्ष्य पथ, द्वि-स्तरीय पार्टिशन कुंजी, पुरानी और नई पंक्तियाँ तथा उनके इंडेक्स आइटम, और पुनः जाँच आवश्यक अद्वितीय बाधाएँ।
- `move_row`: पुरानी पंक्ति को लॉक करता है और सत्यापित करता है कि उसके मान प्लान में दी गई पुरानी पंक्ति से मेल खाते हैं, पुरानी पंक्ति और इंडेक्स हटाता है, लक्ष्य सीमा और अद्वितीय बाधाओं को सत्यापित करता है, नई पंक्ति और इंडेक्स डालता है, और PostgreSQL के क्रम में `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` तथा `RETURNING` ट्रिगर करता है; `BEFORE UPDATE` इवेंट में OLD और NEW दोनों मान शामिल होते हैं। लॉक किए गए मान असंगत होने पर `40001` लौटाता है, ताकि समवर्ती रूप से संशोधित पंक्तियों का स्थानांतरण न हो।
- जब स्रोत और लक्ष्य भौतिक टेबलाएँ अलग हों, तो `MoveTxnReq::forbid_one_pc` हमेशा सत्य रहता है; बैकएंड एक-चरण सबमिशन पर त्रुटि लौटाता है।
- `MoveHost`: ट्रांज़ैक्शन के भीतर लॉकिंग, पंक्तियों और इंडेक्स का पठन-लेखन, अद्वितीयता का पता, और ट्रिगर्स के लिए `!Send` होस्ट भूमिका।
