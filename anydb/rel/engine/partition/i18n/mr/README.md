# anydb_partition

anydb चा विवरणमय विभाजन स्तर.

`RANGE`, `LIST`, `HASH` आणि बहुस्तरीय उपविभाजन हे सर्व एकाच विभाजन निर्देशिकेचा वापर करतात. प्रत्येक विभाजनाला स्वतंत्र `phys_table_id` असतो; `DROP PARTITION` केवळ एका भौतिक अंतराचा नैष्ठ करतो, आणि लागणारा काळ आधीच्या पट्टी संख्येशी जोडलेला नाही.

विभाजन छाननी TiKV मध्ये अद्याप अंमलबजावणी न झालेल्या `TypePartitionTableScan` वर अवलंबून नाही: नियोजक प्रथम संकेतानुसार छाननी करतो, मग जुळणाऱ्या विभाजनांचा मर्यादित समांतर `Append` मध्ये विस्तार करतो. श्रेणी मार्गदर्शन ही सलग मर्यादांवरील द्विभाजी शोध आहे, यादी मार्गदर्शन ही एकदा सांगीतीक टपल शोध आहे, हॅश मार्गदर्शन ही एकदा मॉड्युलो शोध आहे.

विभाजनांमधला `UPDATE` जेव्हा स्रोत आणि लक्ष्य भौतिक तालिका वेगळी असते तेव्हा एक-अवस्था सबमिशन बंदी आहे; सर्व एकाच Percolator व्यवहारातून जातात. भौतिक दृश्य रीफ्रेश आणि CDC वाढीव देखभाल `anydb_ddl` मध्ये पाहा.

## वापर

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
  // एका विभाजनाशी जुळले तेव्हा फक्त एकदा स्कॅन पाठवला जातो; हजारो विभाजनांशी जुळले तरी विंडोज बजेटातून बाहेर जात नाही.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## इंटरफेस

### विभाजन निर्देशिका

- `SchemeCfg`, `PartitionScheme::new`: विभाजन की, धोरण आणि मूळ तालिका ओळख घोषित करतो; रचना करताना मर्यादा रुंदी, प्रकार आणि ओव्हरलॅप तपासतो.
- `PartitionMeta`: विभाजन नाव, लॉजिकल तालिका क्रमांक, भौतिक तालिका क्रमांक, पर्यायी `TierPolicy` override आणि लائفसायकल स्थिती.
- `PartitionDirectory::route`: प्रत्येक स्तराच्या विभाजन कीनुसार पान-विभाजनाकडे मार्गदर्शन, `INSERT`/`UPDATE` साठी वापरले जाते.
- `PartitionDirectory::prune`: `PartPred` नुसार छाननी करून श्रेणी-क्रमानुसार पान यादी परत करते; `Detached` विभाजन स्वयंचलितपणे वगळले जाते.
- `PartitionDirectory::attach`, `create_default`: नवीन विभाजन जोडण्यापूर्वी `DEFAULT` विभाजनातील प्रस्थितीतील पट्ट्यांचा स्कॅन करतो; नवीन मर्यादा किंवा स्पष्ट विभाजनाशी जुळले तेव्हा ठरवतो.
- `PartitionDirectory::set_tier_policy`: विभाजननुसार तालिका-स्तर धोरणावरील override; `Hash` विभाजन श्रेणी-आधारित स्वयंचलित टियरिंग नाकारते.
- `begin_detach`, `poll_detach`, `drop_partition`: दोन-अवस्था विलगन; प्रथम नवीन लेखन नाकारून त्या विभाजन आणि त्याच्या उप-झाडखान्यातील प्रत्येक पान भौतिक तालिकेतील जुन्या व्यवहारांची पूर्तता करण्याची वाट पाहतो, मग त्या भौतिक तालिका नष्ट करतो, अपयशी झाल्यास पुन्हा हाताळता येते.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` खरे असताना लॉजिकल तालिका क्रमांक मुळाच्या तालिकेतून घेतला जातो, भौतिक तालिका क्रमांक नेहमी पान-विभाजनाकडे संदर्भित असतो.

### फैनाउट आणि क्रमित प्रारंभिक रोकडा

- `FanoutBudget`: `kv/flow` चे अनुकूलनशील विंडोज संयोजन, `max_in_flight` एका विंडोजच्या समांतर मर्यादा ठरवतो.
- `AppendPlan::execute`: विंडोजनुसार स्कॅन सबमिट करतो, हॉस्ट विंडोजात समांतरपणे चालवतो, विंडोज संख्या विभाजन संख्येशी रेषीय वाढते, आणि एकूण प्रगतींमधील स्कॅन संख्या मर्यादित राहते.
- `AppendPlan::execute_stream`: प्रत्येक पान पूर्ण होताच ते कॉलरला खपवण्यास देतो, इतिहास विभाजन पट्ट्यांचा साठा न ठेवता; कॉलबॅक `ControlFlow::Break` परत केल्यास त्वरित थांबतो, पुढील विभाजन स्कॅन करत नाही, आणि प्रत्येक विंडोज-सपाखडीच्या सुरुवातीला विधान बजेट तपासतो.
- `OrderedAppendPlan`: जेव्हा `ORDER BY` पूर्ण श्रेणी-विभाजन कीने सुरुवात करतो आणि उरलेले फिल्टर संकेत नाहीत, तेव्हा विभाजन-क्रमानुसार स्कॅन करून प्रारंभिक रोकड करता; डिफॉल्ट विभाजन, गैर-श्रेणी धोरण किंवा अनलigned रीतरांग स्वयंचलितपणे साधारण `Append` मध्ये परतते. छोट्या पानांचा साठा न वापरल्यास हॉस्ट करार भंग समजले जाते.

### विभाजनांमधला पट्टी हलवणे

- `MovePlan`: स्रोत/लक्ष्य पथ, दोन-स्तरीय विभाजन की, जुनी पट्टी आणि नवीन पट्टी तसेच त्यांचे इंडेक्स प्रविष्टी, पुनर्रिक्रिया आवश्यक एकमिता मर्यादा.
- `move_row`: जुनी पट्टी बंद करून तिचे मूल्य योजनेतील जुनी पट्टीशी जुळणार आहे का ते तपासतो, जुनी पट्टी आणि इंडेक्स काढतो, लक्ष्य मर्यादा आणि एकमिता मर्यादा तपासतो, नवीन पट्टी आणि इंडेक्स टाकतो, PostgreSQL क्रमानुसार `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` आणि `RETURNING` घटना सुरू करते; `BEFORE UPDATE` घटना OLD आणि NEW दोन्ही मूल्ये वाहून नेते. बंद मूल्य जुळले नाहीत असल्यास `40001` परत करते, समांतरपणे बदललेली पट्टी हलवण्यापासून टाळते.
- स्रोत आणि लक्ष्य भौतिक तालिका वेगळ्या असताना `MoveTxnReq::forbid_one_pc` नेहमी खरे असते; बॅकएंडने अजूनही एक-अवस्था सबमिशन परत केल्यास त्रुटी दाखवतो.
- `MoveHost`: व्यवहारात बंद, पट्टी आणि इंडेक्स वाचन/लेखन, एकमिता शोध, ट्रिगरांचे `!Send` हॉस्ट वर्ग.
