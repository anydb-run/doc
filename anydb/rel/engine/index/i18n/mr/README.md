# anydb_index

anydb चे द्वितीय-स्तरीय निर्देशांक, क्लस्टर केलेले मूल्य, वेक्टर निर्देशांक आणि ऑनलाइन बॅकफिल.

की-व्हॅल्यू एन्कोडिंग TiKV 9 च्या `IndexScanExecutor` शी काटेकोरपणे जुळते: अद्वितीय क्लस्टर केलेल्या निर्देशांकासाठी `IndexValueForClusteredIndexVersion1` मध्ये लिहिले जाते; सामान्य निर्देशांकांमध्ये हँडल कीच्या शेवटी जोडले जाते; PostgreSQL मधील `NULLS DISTINCT` आणि `NULLS NOT DISTINCT` या दोन्हींचा निश्चित अर्थ असतो. काही निर्देशांक आणि अभिव्यक्ती निर्देशांक लिहिण्यापूर्वी स्थानिकरीत्या मूल्यांकित केले जातात; `INCLUDE` कव्हरेज कॉलमचे स्थानिक मूल्य संग्रहित केले जाते आणि ते `KvScan` द्वारे डिकोड केले जाते, TiKV कडे पुढे पाठवले जात नाही.

वेक्टर निर्देशांक KV एडजॅसेन्सी टेबल आणि `VectorFloat32` बाइनरी लेआउट प्रदान करतो; Mode A च्या `[0x04, scope]` नुसार विभाजन केले जाते आणि L2, कोसाइन तसेच अंतर्गत गुणाकार शोधनास समर्थन दिले जाते. ऑनलाइन निर्देशांक निर्मितीसाठी `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` स्थिती-यंत्र वापरले जाते; केवळ `Public` ऑप्टिमायझरला दृश्यमान असते.

## वापर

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

  // की कॉलम, INCLUDE कॉलम आणि हँडल डिकोड करून पुन्हा टेबलमध्ये जाण्याची गरज नाही.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## इंटरफेस

### की आणि व्हॅल्यू

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` निश्चित आठ बाइट्स; `Common` (सर्व Mode A टेबलांसह) आवृत्तीयुक्त हेडर `tail_len | 125 | 1 | 127 | u16_be(len)` वापरते.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` नुसार हँडल आणि व्हॅल्यू मार्कर जोडायचे की नाही ते निर्धारित करते; `IndexSpec::key_of` फक्त की एन्कोड करते, हटवण्यासाठी आणि कव्हिंग इंडेक्समध्ये पुनर्वापरासाठी.
- `IndexSpec` पहिल्यांदा वापरल्यावर सामायिक की-प्रिफिक्स कॅश केले जाते; त्यानंतरच्या प्रविष्टी आणि डिकोडिंगमध्ये लेआउटची पुन्हा तपासणी करावी लागत नाही.
- `IndexSpec::decode`: की कॉलम, `INCLUDE` कॉलम आणि हँडल पुनर्स्थापित करते.
- `supports_tikv_index_pushdown`: `INCLUDE` कॉलम असल्यास `false` परत करते.

### पार्शियल इंडेक्स आणि एक्सप्रेशन इंडेक्स

- `ExprPlan`: `compile_expr` द्वारे डायरेक्टरीतील बाइट्सपासून संकलित केले जाते आणि `anydb_expr` च्या फ्लॅट IR मूल्यांकनाचा पुनर्वापर करतो.
- `Maintainer::on_update`: प्रेडिकेट `false/NULL <-> true` यांच्यामध्ये बदलल्यास, फक्त संबंधित प्रविष्टी जोडली किंवा हटवली जाते.

### वेक्टर निर्देशांक

- `KvHnsw`: एडजॅसेन्सी रांग, वेक्टर रांग, टॉम्बस्टोन रांग आणि विलीनीकरणार्थ रांगेच्या की-अंतराले; Mode A चा स्कोप नैसर्गिकरित्या विलगीकरण केलेला असतो.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: लिहिणे, विलीनीकरण, टॉम्बस्टोन आणि शोधन; शोधन विरळ ग्राफमध्ये सीमित नडबोडीद्वारे पूर्ण केले जाते, त्यामुळे संपूर्ण वेक्टर स्कॅनमध्ये बदलत नाही.
- `KvHnswIndex::with_logical_prefix`: SQL भौतिक टेबल-प्रिफिक्सऐवजी कॉलरचा तार्किक प्रिफिक्स वापरतो; त्यामुळे Valkey Search सारखे नॉन-SQL इंजिन स्वतंत्र संघटना आणि रीसائकलिंग डोमेनमध्येही एकच अंमलबजावणी वापरू शकतात.
- `KvHnswIndex::with_hnsw_params`: पहिल्यांदा कॉन्फिग रांग लिहिताना वापरावेला `M` आणि `EF_CONSTRUCTION` निर्दिष्ट करते.
- `UpperLayerCache`: `BoundedLru` वर आधारित एडजॅसेन्सी रांगचे केवळ-वाचन कॅश; हिट झाल्यास टॉम्बस्टोन रांग अतिरिक्तपणे वाचली जात नाही, आणि विलीनीकरण फक्त बदललेल्या कींमुळे कॅश अमान्य करते.

### ऑनलाइन बॅकफिल

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: स्थितीनुसार लिहिण्याचे आणि हटवण्याचे रखण काम करायचे की नाही ते ठरवते.
- `write_reorg_batch`: एका TiKV व्यवहारात मर्यादित संख्येच्या ऐतिहासिक प्रविष्टी लिहिणे; एक-फेज कमिटमध्ये `one_pc_commit_ts` परत आल्यास प्रक्रिया थेट संपते आणि `Commit` पुन्हा पाठवले जात नाही. दोन-फेज कमिटमध्ये `min_commit_ts` आणि `tso` पैकी मोठे मूल्य घेते; कमिट अपयशी झाल्यास लॉक शक्य तितके रोलबॅक केले जाते. `NULLS DISTINCT` डीग्रेड केलेल्या प्रविष्टींमध्ये आता `Assertion::NotExist` जोडले जात नाही, त्यामुळे पुनरावृत्ती बॅकफिलमध्ये अद्वितीयता-संघर्षाची चुकीची ओळख होत नाही.
