# anydb_frame

የራራውን የሚስብ ማጭበርበሪያ ፍሬሞች፤ ለመዝገቦች፣ ገጾች እና ከመጠን በላይ የሚጻፉ ፋይሎች ከ CRC32 የሙሉነት ማረጋገጫ ጋር የተገናኘ LZ4 ኢንኮዲንግ ይሰጣሉ።

አጭር ጭነቶች እና ሊጫበሩ የማይችሉ ጭነቶች እንደሆኑ ይቀማሉ፤ ፍሬም የሚጨመረው ማጭበርበሩ በእርግጥ ጥቅም ሲያመጣ ብቻ ነው። የፍሬም ራስ የመጀመሪያውን ርዝመት እና IEEE CRC-32 ይመዘግባል፤ በመልቀቅ ጊዜ የማጭበርበሪያ ቁጥርን፣ ስሪትን፣ ርዝመትን እና የማረጋገጫ ውጤትን በአንድነት ይፈትሻል፣ ለረገጥ ከመሆኑ ወይም ከተበላሸ መረጃ መለያት ይችላል። የተገለባበጠው ውጤት በነባሪ የላይዳ ገደብ 64 MiB ነው።

## አጠቃቀም

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("ማጭበርበር");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("መልቀቅ") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("ሊጫበር የሚችሉ ጭነቶች ፍሬም ይጨመራሉ"),
}
```

በከፍተኛ ድግግሞሽ ሲጠራ ተመሳሳይ ቡፈርን መልሶ መጠቀም ይቻላል፦

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("ማጭበርበር");
```

## መገናኛዎች

- `Frame::pack_adaptive`፦ አጭር ጭነቶችን እና ሊጫበሩ የማይችሉ ጭነቶችን እንደሆኑ ይመልሳል፤ በፍሬም የማጭበርበሪያ ቁጥር የሚጀምሩ የመጀመሪያ ጭነቶች ሁልጊዜ ፍሬም ይጨመራሉ፣ በዚህም ሁለቱ ቅርጾች በቀላሉ እንዲለዩ ያረጋግጣል።
- `Frame::pack_adaptive_into`፦ ወደ ጠራሚው
- `Frame::unpack`፦ ፍሬም ያልተጨመረበት መግባት በቀጥታ የቆራ ይሆናል፤ ፍሬም ያለው መግባት ግን ከተፈታ በኋላ የራሱን ባይቶች ይመልሳል።
