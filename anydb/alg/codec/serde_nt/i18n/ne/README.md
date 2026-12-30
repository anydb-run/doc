# serde_nt

[NestedText](https://nestedtext.org) कन्फिगरेसन फाइल र मानव-सम्पादित पाठका लागि।

[serde](https://serde.rs) इकोसिस्टमसँग जोड्दा पहिले मध्यवर्ती रूख निर्माण गरेर पछि रूपान्तरण गर्दा हिप एलोकेसन र प्रतिलिपि ओभरहेड बढ्छ।

`serde_nt` ले [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) मा आधारित स्ट्रिमिङ डि-सिरियलाइजेसन र सिरियलाइजेसन प्रदान गर्छ।

डिसेरियलाइजेसनले शून्य-प्रतिलिपि उधारो `&str` र `Cow<str>` समर्थन गर्छ, पाता मानहरूलाई स्ट्रिङका आधारमा संख्या, बुलियन, क्यारेक्टर र इनुममा म्याप गर्छ।

## प्रयोग

प्रदर्शन कोडका लागि [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) हेर्नुहोस्।

चलाउने आदेश：`cargo run -p serde_nt --example conf`

```rust
//! NestedText लाई स्ट्रक्टमा डिसेरियलाइज गरेर पुनः पाठमा सिरियलाइज गर्नु

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## इन्टरफेस

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

एकल पास स्ट्रिमिङमा NestedText पाठलाई `T` मा डिसेरियलाइज गर्छ, मध्यवर्ती रूख निर्माण गर्दैन, सिधै `&str` वा `Cow<'_, str>` उधारो लिन सक्छ।

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

पहिले पार्स गरिएको `nt_syntax::Value` मान रूखबाट `T` मा डिसेरियलाइज गर्छ।

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

एकल पास स्ट्रिमिङमा NestedText पाठमा सिरियलाइज गर्छ, मध्यवर्ती `Value` रूख एलोकेट गर्दैन, आउटपुटको अन्त्यमा नयाँ लाइन हुन्छ।

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` लाई स्वामित्व भएको `nt_syntax::Value<'static>` मा सिरियलाइज गर्छ।

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` मान रूखलाई पाठमा फर्काएर लेख्छ, ढाँचा नियम `to_string` सँग मिल्छ।

### Error र Result

`Error` मा `Syntax(nt_syntax::SyntaxError)` र `Msg(String)` हुन्छन्, `Error::msg` ले अर्थगत त्रुटि निर्माण गर्न दिन्छ।

`Result<T>` `Result<T, Error>` को उपनाम हो।

## प्रकार म्यापिङ

- स्ट्रिङ जस्ताको तस्तै म्याप हुन्छ；संख्या, बुलियन（`true`/`yes` र `false`/`no`, केस-असंवेदनशील）, `char` र `FromStr` प्रकारहरू स्ट्रिङका आधारमा पार्स हुन्छन्
- `Option<T>`：खाली मान `None` सँग मेल खान्छ, खाली नभएको मान `Some` सँग मेल खान्छ
- सूची, ट्युपल, म्याप र स्ट्रक्ट NestedText सूची र शब्दकोशसँग मेल खान्छन्
- इनुम स्ट्रिङ वा एक-कुञ्जी शब्दकोशसँग मेल खान्छ, युनिट भेरियन्ट र डेटा भएका भेरियन्ट समर्थन गर्छ
- `#[serde(untagged)]` र `#[serde(borrow)]` समर्थन गर्छ；उधारो डिसेरियलाइजेसन शून्य-प्रतिलिपि हुन्छ

## राइट-ब्याक नियम

- इन्डेन्टेसन सधैं 2 स्पेस；नयाँ लाइन वा सुरु/अन्त्यमा खाली ठाउँ भएको स्ट्रिङलाई `>` बहु-लाइन ब्लकको रूपमा लेखिन्छ
- एकल लाइनमा लेख्न नसकिने कुञ्जी（`: `, सुरु/अन्त्यमा खाली ठाउँ, नयाँ लाइन, वा सिन्ट्याक्स लिडरबाट सुरु हुने）लाई `: ` बहु-लाइन कुञ्जीमा परिवर्तन गरिन्छ
- खाली सूची `[]` लेखिन्छ, खाली शब्दकोश `{}` लेखिन्छ, खाली स्ट्रिङ `key:` को रूपमा लेखिन्छ
- `\r\n` र एक्लो `\r` लाई एकै रूपमा `\n` लेखिन्छ

## त्रुटि

NestedText मा स्किमा बाधा हुँदैन, सिन्ट्याक्स त्रुटि लाइनअनुसार रिपोर्ट गरिन्छ।

सन्देशहरू आधिकारिक कार्यान्वयनसँग शब्दशः मिल्छन्, जस्तै `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`।

`from_str` र `from_value` को प्रकार मेल नखाने अवस्था `Error::Msg` मा वर्गीकृत गरिन्छ, लाइन नम्बर राखिँदैन।

## कार्यसम्पादन

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) को वास्तविक परीक्षण: 200 वटा नेस्टेड डिक्सनरी, `aarch64`, `--profile bench`, प्रत्येक अपरेसनमा लाग्ने समय र हिप एलोकेसनको सङ्ख्या।

| सञ्चालन                    | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | आवंटन संख्या    |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| सिंट्याक्स प्रमाणीकरण      | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| मानवृक्षमा विश्लेषण        | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| डीसिरीलाइजेसन（स्वामित्व） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| डीसिरीलाइजेसन（बर्रो）     | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| सीरीलाइजेसन                | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## सीमाहरू

- बाइट एरे समर्थित छैन, NestedText मा बाइनरी प्रकार हुँदैन
- शब्दकोशको कुञ्जी स्ट्रिङमा सिरियलाइज हुनुपर्छ, सूची वा शब्दकोशलाई कुञ्जी बनाए त्रुटि दिन्छ

अनुरूपता परीक्षणले आधिकारिक परीक्षण सेटका 148 केस समेट्छ, वैध डकुमेन्ट फर्काएर लेखेपछि पुनः पार्स गर्दा मान रूख अपरिवर्तित रहन्छ।

त्रुटि सन्देश र लाइन नम्बरको शब्दशः तुलना `nt_syntax` परीक्षणमा हेर्नुहोस्।
