# nt_syntax

[NestedText](https://nestedtext.org) पार्स गर्दा, लेक्सिकल विभाजन, इन्डेन्टेसन प्रमाणीकरण र भ्यालु ट्री निर्माणलाई धेरै पास स्क्यानमा बाँड्दा धेरै पटक हिप एलोकेसन र प्रतिलिपि हुन्छ।

`nt_syntax` ले एकै पास स्क्यानमा सिन्ट्याक्स प्रमाणीकरण, शून्य-प्रतिलिपि भ्यालु ट्री पार्सिङ, लाइन-स्तरीय स्ट्रिमिङ स्क्यान र i18n उपसमूह निकास पूरा गर्छ।

एकल-लाइन कुञ्जी र मान दुवैले सिधै इनपुट स्लाइस बोरो गर्छन्।

माथिल्लो तहका [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) र [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) सबै यसै सिंट्याक्स तहमा आधारित छन्।

## प्रयोग

प्रदर्शनात्मक कोडका लागि [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) हेर्नुहोस्।

चलाउने आदेश：`cargo run -p nt_syntax --example parse`

```rust
//! NestedText प्रमाणीकरण र पार्स गर्ने, लाइन नम्बर सहितको i18n सबसेट ट्री निकाल्ने

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("गैर-खाली कागजात");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## इन्टरफेस

### check

`pub fn check(src: &str) -> Result<()>`

एकै पासमा सिन्ट्याक्स प्रमाणीकरण गर्छ, र थप रूपमा लाइनभित्रको नाङ्गो CR अस्वीकार गर्छ, जसले लाइन-उन्मुख राइट-ब्याकमा बेमेल हुनबाट रोक्छ।

सिन्ट्याक्स त्रुटिलाई उपसमूह प्रतिबन्ध त्रुटिभन्दा प्राथमिकता दिइन्छ, इनपुट अमान्य हुँदा नाङ्गो CR प्रतिबन्धको रूपमा गलत रिपोर्ट गरिँदैन।

### validate

`pub fn validate(src: &str) -> Result<()>`

कागजातको सिन्ट्याक्स मात्र प्रमाणीकरण गर्छ, कन्टेनर बनाउँदैन, र बहु-लाइन स्ट्रिङ जोड्दैन।

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

कागजातलाई `Value` मा पार्स गर्छ; खाली कागजात वा केवल टिप्पणी र खाली लाइन भएको इनपुटले `None` फर्काउँछ।

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

i18n उपसमूह ट्री पार्स गर्छ, 1 बाट सुरु हुने लाइन नम्बर सहितको `Entry` सूची फर्काउँछ।

मूल डिक्सनरी, नेस्टेड डिक्सनरी, एकल वा बहु-लाइन स्ट्रिङ, र शुद्ध स्ट्रिङ सूची समर्थन गर्छ।

उपसमूहभन्दा बाहिरका लेखाइ (टप-लेवल गैर-डिक्सनरी, इनलाइन संग्रह, बहु-लाइन कुञ्जी, सूची नेस्टिङ, लाइनभित्र नाङ्गो CR) ले पहिले सिन्ट्याक्स प्रमाणीकरण पूरा गर्छ।

त्यसपछि मात्र `SyntaxError::Unsupported` रिपोर्ट गर्छ।

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

पहिले `check` चलाउँछ, त्यसपछि अनुवादयोग्य मान खण्ड स्क्यान गर्छ, बाइट दायरा, इन्डेन्ट, लाइन संरचना र पाठ फर्काउँछ; खाली मानले प्रविष्टि उत्पादन गर्दैन।

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

शून्य-प्रतिलिपि सहित एकल-लाइन `[...]` वा `{...}` इनलाइन संग्रहलाई `Value` मा पार्स गर्छ।

### line_iter र Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

स्ट्रिमिङ रूपमा खाली नभएका र टिप्पणी नभएका `Line` उत्पादन गर्छ：

- `line_no`：लाइन नम्बर
- `start` / `end` / `after`：हालको लाइनको सुरु/अन्त्य अफसेट र अर्को लाइनको सुरु बाइट अफसेट
- `depth` / `rest`：इन्डेन्ट स्पेस संख्या र इन्डेन्ट हटाइएको मुख्य पाठ

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` र `into_owned` विधिहरू प्रदान गर्छ।

### Entry र Node

`Entry<'a>` ले डिक्सनरी कुञ्जी `key`, लाइन नम्बर `line_no` र मान नोड `node` रेकर्ड गर्छ।

`Node<'a>` ले `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` र `Dict(Vec<Entry<'a>>)` छुट्याउँछ।

### Item र Kind

`Item<'a>` ले बाइट दायरा `span`, इन्डेन्ट स्पेस संख्या `indent`, लाइन संरचना `kind` र पाठ `text` भण्डारण गर्छ।

`Kind<'a>` ले `Block` (`>` बहु-लाइन ब्लक), `List` (`-` सूची आइटम) र `Dict(&'a str)` (कोलन सहितको डिक्सनरी ट्याग) छुट्याउँछ।

### render_inline, render_block र push_indent

राइट-ब्याक प्रिमिटिभहरू：

- `render_inline(out, indent, tag, text)`：एकल-लाइन ट्याग र मान लेख्छ；`text` मा नयाँ लाइन छ वा सूची आइटम `key: val` जस्तो छ भने `>` ब्लकमा परिणत गर्छ
- `render_block(out, indent, text)`：बहु-लाइन `>` ब्लकको रूपमा लेख्छ, `\r\n` र `\r` लाई `\n` मा एकरूप गर्छ
- `push_indent(out, indent)`：अग्र इन्डेन्ट स्पेसहरू ब्याचमा लेख्छ

### SyntaxError र Result

`SyntaxError` लाई सिन्ट्याक्स त्रुटि `Line { line_no, msg }` र उपसमूह प्रतिबन्ध `Unsupported { line_no, msg }` मा विभाजन गरिन्छ।

`line`, `unsupported`, `is_unsupported` र `dup_key` विधिहरू प्रदान गर्छ।

`Result<T>` `Result<T, SyntaxError>` को उपनाम हो।

## सेमान्टिक्स

- स्टेट मेसिनले एकै पास ट्राभर्सलमा लाइन वर्गीकरण, इन्डेन्ट प्रमाणीकरण, दोहोरो कुञ्जी जाँच र ट्री निर्माण गर्छ; `validate` एउटै स्टेट मेसिन प्रयोग गर्छ तर कन्टेनर एलोकेट गर्दैन
- एकल-लाइन कुञ्जी र एकल-लाइन मानले इनपुट स्लाइस बोरो गर्छन्, बहु-लाइन `>` ब्लक मर्ज गर्दा मात्र स्ट्रिङ एलोकेट गर्छ
- आधिकारिक NestedText टेस्ट सेटका 148 वटा केस सबै पास भए; 66 वटा UTF-8 केसको पाठ र लाइन नम्बर एक-एक गरी तुलना गरियो, अनि 2 वटा गैर-UTF-8 केस डिकोड तहमा अस्वीकार गरिए
- नेस्टिङ गहिराइको सीमा 256 छ; नाघेमा त्रुटि फर्काउँछ, कल गर्ने थ्रेड स्ट्याक ओभरफ्लो हुँदैन
- खाली लाइन र टिप्पणी हटाएपछि, एउटै इन्डेन्टका छेउछाउका `>` लाइनहरू एउटै मानमा मर्ज हुन्छन्; `scan` को `span` ले पूरै बहु-लाइन ब्लक समेट्छ
- विस्तारित रूपमा `- <key>: <value>` सूची इनलाइन म्यापिङ समर्थन गर्छ (कुञ्जीमा ASCII अक्षर, अंक र `_`/`-`/`.` मात्र); `parse_tree` र `scan` ले यो लेखाइ अस्वीकार गर्छन्
