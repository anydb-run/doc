# anydb_index

anydb के द्वितीयक इंडेक्स, क्लस्टर्ड वैल्यू, वेक्टर इंडेक्स और ऑनलाइन बैकफिल।

की-वैल्यू एन्कोडिंग TiKV 9 के `IndexScanExecutor` के साथ सख्ती से संरेखित है: यूनीक क्लस्टर्ड इंडेक्स को `IndexValueForClusteredIndexVersion1` में लिखा जाता है, सामान्य इंडेक्स हैंडल को की के अंत में जोड़ते हैं, और PostgreSQL के `NULLS DISTINCT` तथा `NULLS NOT DISTINCT` दोनों का निश्चित अर्थ है। आंशिक इंडेक्स और एक्सप्रेशन इंडेक्स लिखने से पहले स्थानीय रूप से मूल्यांकित किए जाते हैं; `INCLUDE` कवरेज कॉलम के स्थानीय वैल्यू संग्रहीत किए जाते हैं, जिन्हें `KvScan` डिकोड करता है और TiKV पर पुशडाउन नहीं करता।

वेक्टर इंडेक्स KV एडजेसेंसी टेबल और `VectorFloat32` बाइनरी लेआउट प्रदान करता है, Mode A के अनुसार `[0x04, scope]` पार्टिशन में विभाजित, L2, कोसाइन और इनर प्रोडक्ट रिट्रीवल का समर्थन करता है। ऑनलाइन इंडेक्स निर्माण `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` स्टेट मशीन का उपयोग करता है; केवल `Public` ऑप्टिमाइज़र के लिए दृश्यमान है।

## उपयोग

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

  // की कॉलम, INCLUDE कॉलम और हैंडल की ओर वापस डिकोड करें, टेबल में वापस जाने की आवश्यकता नहीं।
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## इंटरफ़ेस

### की और वैल्यू

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`।
- `Handle`: `Int` के लिए निश्चित आठ बाइट; `Common` (सभी Mode A टेबल सहित) वर्ज़नयुक्त हेडर `tail_len | 125 | 1 | 127 | u16_be(len)` का उपयोग करता है।
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` के आधार पर तय करता है कि हैंडल और वैल्यू मार्कर जोड़ने हैं या नहीं; `IndexSpec::key_of` केवल की को एन्कोड करता है, जिसका पुन: उपयोग डिलीट और ओवरराइट इंडेक्स करते हैं।
- `IndexSpec` प्रथम उपयोग पर साझा की प्रीफ़िक्स को कैश करता है, जिससे बाद की एंट्री और डिकोडिंग में लेआउट की पुन: जाँच नहीं होती।
- `IndexSpec::decode`: की कॉलम, `INCLUDE` कॉलम और हैंडल को पुन: स्थापित करता है।
- `supports_tikv_index_pushdown`: `INCLUDE` कॉलम मौजूद होने पर `false` लौटाता है।

### आंशिक इंडेक्स और एक्सप्रेशन इंडेक्स

- `ExprPlan`: `compile_expr` द्वारा डायरेक्टरी में मौजूद बाइट्स से कंपाइल किया जाता है, `anydb_expr` के फ़्लैट IR इवैल्यूएशन का पुन: उपयोग करता है।
- `Maintainer::on_update`: जब प्रेडिकेट `false/NULL <-> true` के बीच बदलता है, तो केवल संबंधित एंट्री जोड़ी या हटाई जाती है।

### वेक्टर इंडेक्स

- `KvHnsw`: एडजेसेंसी रो, वेक्टर रो, टंबस्टोन रो और मर्ज-प्रतीक्षारत कतार के की इंटरवल; Mode A स्कोप स्वाभाविक रूप से अलग-अलग रहता है।
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: लिखना, मर्ज करना, टंबस्टोन लगाना और रिट्रीव करना; रिट्रीवल स्पार्स ग्राफ़ पर सीमित नेबरहुड से पूरा की जाता है, पूर्ण वेक्टर स्कैन में नहीं बदलता।
- `KvHnswIndex::with_logical_prefix`: कॉलर के लॉजिकल प्रीफ़िक्स से SQL फ़िज़िकल टेबल प्रीफ़िक्स को बदलता है, ताकि Valkey Search जैसे गैर-SQL इंजन स्वतंत्र संगठन और रिकवरी डोमेन में एक ही कार्यान्वयन साझा कर सकें।
- `KvHnswIndex::with_hnsw_params`: पहली बार कॉन्फ़िगरेशन रो लिखते समय उपयोग किए जाने वाले `M` और `EF_CONSTRUCTION` निर्दिष्ट करता है।
- `UpperLayerCache`: `BoundedLru` पर आधारित एडजेसेंसी रो का केवल-पढ़ने वाला कैश; हिट होने पर टंबस्टोन रो को अतिरिक्त नहीं पढ़ा जाता, मर्ज केवल संशोधित की को अमान्य करता है।

### ऑनलाइन बैकफिल

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`।
- `Maintainer::on_insert`, `on_delete`, `backfill`: अवस्था के अनुसार तय करते हैं कि लिखने और हटाने की कार्रवाइयों को बनाए रखना है या नहीं।
- `write_reorg_batch`: एक TiKV ट्रांज़ेक्शन में सीमित संख्या में ऐतिहासिक एंट्री लिखता है; एक-चरण कमिट जब `one_pc_commit_ts` लौटाता है तो सीधे समाप्त हो जाता है, कोई अतिरिक्त `Commit` नहीं भेजा जाता। द्वि-चरण कमिट `min_commit_ts` और `tso` में से बड़ा मान लेता है; कमिट विफल होने पर लॉक को यथासंभव रोलबैक करने का प्रयास किया जाता है। `NULLS DISTINCT` के डाउनग्रेड किए गए एंट्री में अब `Assertion::NotExist` संलग्न नहीं होता, इसलिए दोहराव बैकफिल में यूनीकनेस टकराव की गलत पहचान नहीं होती।
