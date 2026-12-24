# anydb_index

anydb का द्वितीयक इंडेक्स, क्लस्टरड भ्यालु, भेक्टर इंडेक्स र अनलाइन ब्याकफिल।

किंभ्यालु एन्कोडिङ TiKV 9 `IndexScanExecutor` सँग कडाईका साथ मिल्दछ: एक्सापसियल क्लस्टरड इंडेक्सले `IndexValueForClusteredIndexVersion1` मा लेख्छ, साधारण इंडेक्सले हैन्डल किंको अन्त्यमा जोड्छ, PostgreSQL को `NULLS DISTINCT` र `NULLS NOT DISTINCT` दुवैमा निश्चित अर्थ हुन्छ। आंशिक इंडेक्स र अभिव्यक्ति इंडेक्स लेख्न अघि स्थानीय रूपमा मूल्याङ्कन गरिन्छ, `INCLUDE` ओभरराइड कलम स्थानीय भ्यालुमा भण्डारण हुन्छ, र `KvScan` ले डिकोड गर्छ—TiKV मा पुसडाउन हुँदैन।

भेक्टर इंडेक्सले KV एडजेसन्सी टेबल र `VectorFloat32` बाइनरी लेआउट प्रदान गर्छ, Mode A को `[0x04, scope]` अनुसार विभाजित, L2, कोसाइन र इनर प्रोडक्ट खोजको समर्थन गर्छ। अनलाइन इंडेक्स निर्माणले `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` स्तिति मेसिन प्रयोग गर्छ, केवल `Public` एक्सिमिजर्सको लागि दृश्य हुन्छ।

## प्रयोग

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

  // किं कलम, INCLUDE कलम र हैन्डलको डिकोडिङ, टेबलमा फर्कन आवश्यक छैन।
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## इन्टरफेस

### किं र भ्यालु

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`।
- `Handle`: `Int` स्थिर 8 बाइट; `Common` (सबै Mode A तालिका समावेश) भर्सनमाथी हेड `tail_len | 125 | 1 | 127 | u16_be(len)` प्रयोग गर्छ।
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` को आधारमा हैन्डल र भ्यालु मार्कर जोड्ने कुरा निर्धारण गर्छ; `IndexSpec::key_of` केवल किं एन्कोड गर्छ, मेट्ने र ओभरराइड इंडेक्सको पुनः प्रयोगका लागि।
- `IndexSpec` पहिलो पटक प्रयोग हुँदा साझा किं प्रिफिक्स क्याश गर्छ, पछिका प्रविष्टि र डिकोडिङ मा लेआउट पुनः परीक्षण गरिँदैन।
- `IndexSpec::decode`: किं कलम, `INCLUDE` कलम र हैन्डल पुनर्स्थापना गर्छ।
- `supports_tikv_index_pushdown`: `INCLUDE` कलम हुँदा `false` फर्काउँछ।

### आंशिक इंडेक्स र अभिव्यक्ति इंडेक्स

- `ExprPlan`: `compile_expr` ले क्याटालागका बाइट संकलन गर्छ, `anydb_expr` को चपटा IR मूल्याङ्कन पुनः प्रयोग गर्छ।
- `Maintainer::on_update`: प्रिडिकेट `false/NULL <-> true` मा परिवर्तन हुँदा, केवल संगत प्रविष्टि थप्ने वा मेट्ने गर्छ।

### भेक्टर इंडेक्स

- `KvHnsw`: एडजेसन्सी पङ्क्ति, भेक्टर पङ्क्ति, टम्बस्टोन पङ्क्ति र मर्ज कर्नाल को किं अन्तराल, Mode A स्कोप स्वतः पृथक हुन्छ।
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: लेखन, मर्ज, टम्बस्टोन र खोज; खोज विरल ग्राफमा सीमित नबरहोडमा पुर्छ, पूर्ण भेक्टर स्क्यानमा ह्रासदैन।
- `KvHnswIndex::with_logical_prefix`: कलकर्ताको लजिकल प्रिफिक्सले SQL भौतिक तालिका प्रिफिक्स सट्टा गर्छ, Valkey Search जस्ता non-SQL इन्जिनमा स्वतन्त्र संगठन र रिकोभरी डोमेनमा एउटै इम्प्लीमेन्ट साझा गर्न।
- `KvHnswIndex::with_hnsw_params`: पहिलो लेखन कनफिगर पङ्क्तिमा प्रयोग हुने `M` र `EF_CONSTRUCTION` निर्दिष्ट गर्छ।
- `UpperLayerCache`: `BoundedLru` मा आधारित एडजेसन्सी पङ्क्ति रीड-अनली क्याश; हिट हुँदा टम्बस्टोन पङ्क्ति अतिरिक्त पढिँदैन, मर्जले केवल लेखिएको किं अमान्य बनाउँछ।

### अनलाइन ब्याकफिल

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`।
- `Maintainer::on_insert`, `on_delete`, `backfill`: स्तितिको आधारमा लेखन र मेटाउन निर्धारण गर्छ।
- `write_reorg_batch`: एउटा TiKV ट्रान्जेक्सनमा सीमित मात्रा ऐतिहासिक प्रविष्टि लेख्छ; एक-चरण कम्मिट `one_pc_commit_ts` फर्काँदा सिधै समापन, `Commit` पुनः पठाइँदैन। दुई-चरण कम्मिट `min_commit_ts` र `tso` को बृहत्तर मान लिन्छ, कम्मिट असफल हुँदा लग रोलब्याक गर्ने प्रयास गरिन्छ। `NULLS DISTINCT` डाउनग्रेड प्रविष्टिमा `Assertion::NotExist` पुनः जोडिँदैन, दोहोरो ब्याकफिलले विशिष्ट टक्कर अमान्य रूपमा निर्धारण गर्दैन।
