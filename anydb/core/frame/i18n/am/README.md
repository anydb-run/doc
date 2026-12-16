# anydb_frame

አዳፕቲቭ የማጫኛ ፍሬሞች፣ ለመዝገቦች፣ ገጾች እና ስፒል ፋይሎች ከCRC32 የንጽህና ምርመራ ጋር የLZ4 ኢንኮዲንግን ያቀርባሉ።

አጭር ጭነቶችና ሊጫኑ የማይችሉ ጭነቶች እንደሆኑ ይቀመጣሉ፤ ፍሬም የሚጨመረው ማጫን በእርግጥ ጥቅም ሲያስገኝ ብቻ ነው። የፍሬሙ ሄደር የመጀመሪያውን ርዝመትና IEEE CRC-32 ይመዘግባል። በማጥራት ጊዜ፣ የማጂክ ቁጥሩ፣ ስሪቱ፣ ርዝመቱና ቼክሰም በሙሉ ይረጋገጣሉ፣ ይህም ቁራጭነትንና ጉዳትን ይለያል። ለተጫነው ውጤት የነባሪ ከፍተኛው መጠን 64 MiB ነው።

## አጠቃቀም

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

ለከፍተኛ-የድግግሦይት ጥሪዎች፣ ተመሳሳይ ቡፈርን እንደገና ይጠቀሙ፦

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## መስገጊያ

- `Frame::pack_adaptive`: አጭር ጭነቶችና ሊጫኑ የማይችሉ ጭነቶች እንደሆኑ ይመለሳሉ፤ በፍሬሙ ማጂክ ቁጥር የሚጀምሩ ጥሬ ጭነቶች ሁልጊዜ ፍሬም ይደረጋሉ፣ ይህም ሁለቱን ቅርጾች ለመለየት ያረጋግጣል።
- `Frame::pack_adaptive_into`: ወደ ተጠቃሚው ቡፈር ይጽፋል እና የማጫን ቡፈሩን በተለየ `scratch` አማካይነት እንደገና ይጠቀማል፤ ተመሳሳይ መጠን ያላቸውን በተደጋጋሚ ሲጫን፣ ቡፈሩን እንደገና ዜሮ አያደርግም።
- `Frame::unpack`: ፍሬም ያልተደረገውን ግብዓት በቀጥታ ይወስዳል፤ ፍሬም የተደረገውን ግብዓት ደግሞ ይጫናል እና እንደ የተቀበለ ባይቶች ይመልሳል።
