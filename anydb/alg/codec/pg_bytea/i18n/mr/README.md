# द्विअंकी क्षेत्रांचे पाठ संचयन-असंचयन

PostgreSQL च्या द्विअंकी क्षेत्रांच्या सैक्सैडेसिमल पाठ आणि जुन्या escape पाठ वाचते. साध्या इनपुटमध्ये मुळाव्या slice चा थेट वापर होतो; escape इनपुटमध्ये caller च्या buffer चा पुनर्वापर होतो. द्विअंकी protocol व्हॅल्यू पाठवताना मुळाव्या bytes थेट पाठवता येतात.

## वापर

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` सध्याच्या buffer मध्ये `\x` prefix असलेला लघु-अक्षरांचा सैक्सैडेसिमल पाठ जोडतो. `encode` नवीन string परतावतो. prefix नको असल्यास `write_hex` किंवा `encode_hex` वापरता येते. सध्याच्या string मध्ये prefix नसलेले अक्षर जोडायचे असल्यास `append_hex` वापरा.

`decode` हे `\x` किंवा `\X` prefix स्वीकारते; प्रत्येक byte साठी सलग दोन सैक्सैडेसिमल अक्षर आवश्यक, whitespace skip करत नाही. prefix नसल्यास दुहेरी backslash म्हणजे एक backslash, तीन-अंकी octal escape फक्त `\000` ते `\377` मध्ये. त्रुटी आल्यास interim content साफ होते आणि capacity जपले जाते.

निकाल स्वतंत्रपणे धरण्यासाठी `decode_owned` वापरा. Prefix नसलेले सैक्सैडेसिमल अक्षर वेगळे process करायचे असल्यास `decode_hex` वापरा. Arrays आणि import files मध्ये बाह्य escaping आधीच process केली असू शकते; caller ला आधी क्षेत्र कोणत्या encoding स्तरावर आहे ते ठरवायला हवे.

फाइल किंवा terminal मध्ये prefix नसलेला सैक्सैडेसिमल पाठ output करताना, `write_hex_to` stack वर batch-आत encode करते, दर वेळी जास्तीत जास्त 512 bytes लिहितात, write त्रुटी आल्यास त्वरित परतणारे. फक्त एक किंवा दोन सैक्सैडेसिमल अक्षर accept करणारा escape parse करताना, `hex_digit` ने एक character वाचायचा; upper/lower case दोन्ही ठीक.
