# nt_syntax

[NestedText](https://nestedtext.org) पार्स करताना लेक्सिकल विभाजन, इंडेंटेशन पडताळणी आणि व्हॅल्यू-ट्री बांधणी अनेक फेऱ्यांच्या स्कॅनमध्ये विभागल्यास अनेक वेळा हीप वाटप व कॉपी होते.

`nt_syntax` एकाच स्कॅनमध्ये व्याकरण पडताळणी, शून्य-कॉपी व्हॅल्यू-ट्री पार्सिंग, ओळ-स्तरीय स्ट्रीमिंग स्कॅन आणि आंतरराष्ट्रीयीकरण उपसंच काढणी पूर्ण करते.

एका ओळीतील की आणि व्हॅल्यू दोन्ही थेट इनपुट स्लाइस बॉरो करतात.

वरच्या स्तरावरील [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) आणि [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) हे सर्व याच सिंटॅक्स स्तरावर आधारित आहेत.

## वापर

प्रात्यक्षिक कोड [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) मध्ये दिला आहे.

चालवण्याची आज्ञा:`cargo run -p nt_syntax --example parse`

```rust
//! NestedText ची पडताळणी करून पार्स करा आणि ओळ क्रमांकांसह i18n उपसंच ट्री काढा

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("रिक्त नसलेला दस्तऐवज");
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

## इंटरफेस

### check

`pub fn check(src: &str) -> Result<()>`

एका पासात व्याकरण पडताळते आणि ओळीत नग्न CR अतिरिक्तपणे नाकारते, जेणेकरून ओळीनुसार परत लिहिताना स्थानभ्रंश होणार नाही.

व्याकरण त्रुटी उपसंच मर्यादा त्रुटीपेक्षा आधी येते; इनपुट अयोग्य असताना चुकून नग्न CR मर्यादा म्हणून त्रुटी नोंदवली जात नाही.

### validate

`pub fn validate(src: &str) -> Result<()>`

फक्त दस्तऐवजाचे व्याकरण पडताळते, कंटेनर बांधत नाही आणि बहु-ओळी स्ट्रिंगही जोडत नाही.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

दस्तऐवज `Value` मध्ये पार्स करते; रिक्त दस्तऐवज किंवा फक्त टिप्पण्या व रिकाम्या ओळी असलेले इनपुट `None` परत करते.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

आंतरराष्ट्रीयीकरण उपसंच ट्री पार्स करते आणि 1 पासून सुरू होणाऱ्या ओळ क्रमांकांसह `Entry` सूची परत करते.

मूळ शब्दकोश, नेस्टेड शब्दकोश, एक-ओळी किंवा बहु-ओळी स्ट्रिंग आणि केवळ स्ट्रिंगची सूची यांना समर्थन देते.

उपसंचाबाहेरील रचना (शीर्षस्तरावर शब्दकोश नसणे, ओळीतले संच, बहु-ओळी की, सूची नेस्टिंग, ओळीत नग्न CR) असल्यास आधी संपूर्ण व्याकरण पडताळणी चालते.

त्यानंतर `SyntaxError::Unsupported` नोंदवले जाते.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

प्रथम `check` चालवते, नंतर भाषांतरयोग्य व्हॅल्यू विभाग स्कॅन करते आणि बाइट श्रेणी, इंडेंटेशन, ओळ रचना व मजकूर परत करते; रिकामी व्हॅल्यू नोंद निर्माण करत नाही.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

एका ओळीतील `[...]` किंवा `{...}` इनलाइन संचाचे शून्य-कॉपी पार्सिंग `Value` मध्ये करते.

### line_iter आणि Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

रिक्त नसलेल्या आणि टिप्पणी नसलेल्या `Line` चे स्ट्रीमिंग उत्पादन करते:

- `line_no`:ओळ क्रमांक
- `start` / `end` / `after`:सध्याच्या ओळीचे सुरुवात/शेवट ऑफसेट आणि पुढील ओळीचा सुरुवातीचा बाइट ऑफसेट
- `depth` / `rest`:इंडेंटेशन स्पेसची संख्या आणि इंडेंटेशन काढलेला मुख्य मजकूर

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` आणि `into_owned` पद्धती प्रदान करते.

### Entry आणि Node

`Entry<'a>` शब्दकोश की `key`, ओळ क्रमांक `line_no` आणि व्हॅल्यू नोड `node` नोंदवते.

`Node<'a>` `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` आणि `Dict(Vec<Entry<'a>>)` यांमध्ये फरक करते.

### Item आणि Kind

`Item<'a>` बाइट श्रेणी `span`, इंडेंटेशन स्पेस संख्या `indent`, ओळ रचना `kind` आणि मजकूर `text` साठवते.

`Kind<'a>` `Block` (`>` बहु-ओळी खंड), `List` (`-` सूची घटक) आणि `Dict(&'a str)` (कोलनसह शब्दकोश टॅग) यांमध्ये फरक करते.

### render_inline、render_block आणि push_indent

परत लिहिण्याच्या प्रिमिटिव्ह:

- `render_inline(out, indent, tag, text)`:एक-ओळी टॅग आणि व्हॅल्यू लिहिते; `text` मध्ये नवीन ओळ असेल किंवा सूची घटक `key: val` सारखा असेल तर `>` खंडात रूपांतरित करते
- `render_block(out, indent, text)`:बहु-ओळी `>` खंडानुसार लिहिते आणि `\r\n` व `\r` यांना `\n` मध्ये एकरूप करते
- `push_indent(out, indent)`:आघाडीच्या इंडेंटेशन स्पेस एकत्र लिहिते

### SyntaxError आणि Result

`SyntaxError` चे व्याकरण त्रुटी `Line { line_no, msg }` आणि उपसंच मर्यादा `Unsupported { line_no, msg }` असे विभाजन होते.

`line`, `unsupported`, `is_unsupported` आणि `dup_key` पद्धती प्रदान करते.

`Result<T>` हे `Result<T, SyntaxError>` चे उपनाम आहे.

## सिमॅंटिक्स

- स्टेट मशीन एकाच पासात ओळ वर्गीकरण, इंडेंटेशन पडताळणी, डुप्लिकेट की तपासणी आणि ट्री बांधणी पूर्ण करते; `validate` त्याच स्टेट मशीनमधून जाते पण कंटेनर वाटप करत नाही
- एक-ओळी की आणि एक-ओळी व्हॅल्यू इनपुट स्लाइस बॉरो करतात; केवळ बहु-ओळी `>` खंड एकत्र करताना स्ट्रिंग वाटप होते
- अधिकृत NestedText चाचणी संचातील 148 प्रकरणे सर्व उत्तीर्ण; 66 UTF-8 प्रकरणांमध्ये मजकूर आणि ओळ क्रमांक प्रत्येकी तपासले; उर्वरित 2 गैर-UTF-8 प्रकरणे डिकोडिंग स्तरावर नाकारली
- नेस्टिंग खोलीची कमाल मर्यादा 256 आहे; ती ओलांडल्यास त्रुटी परत येते आणि कॉलिंग थ्रेड स्टॅक ओव्हरफ्लो होत नाही
- रिकाम्या ओळी व टिप्पण्या काढल्यानंतर, समान इंडेंटेशनच्या शेजारील `>` ओळी एका व्हॅल्यूमध्ये विलीन होतात; `scan` चा `span` संपूर्ण बहु-ओळी खंड व्यापतो
- विस्तार म्हणून `- <key>: <value>` सूची-इनलाइन मॅपिंगला समर्थन देते (की फक्त ASCII अक्षरे, अंक आणि `_`/`-`/`.` पर्यंत मर्यादित); `parse_tree` आणि `scan` ही लेखनपद्धती नाकारतात
