# mcut

ไลบรารีตัดคำแบบ zero-copy หน่วยความจำต่ำ ทรูพุทสูง รองรับภาษาผสมหลายภาษา (ภาษาจีนตัวย่อ, ภาษาจีนตัวเต็ม, ภาษาญี่ปุ่น, ภาษาไทย ฯลฯ) ออกแบบสำหรับงานค้นหาเต็มข้อความ การระบุตำแหน่งไฮไลต์ และสถานการณ์ที่ทรัพยากรจำกัด

คำใหม่และคำฮิตโซเชียลร่วมสมัยสามารถตัดคำได้โดยธรรมชาติโดยไม่ต้องกำหนดกฎด้วยตนเอง (เช่น `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`) สำหรับคำเฉพาะทางข้ามสคริปต์อย่าง `C++`, `Rust语言`, `GPT-4o模型` สามารถล็อกคำทั้งคำโดยตรงผ่านพจนานุกรมผู้ใช้ `.mdict` ที่สร้างไว้ล่วงหน้า

เปิดให้ใช้งานเพียงอินเทอร์เฟซตรวจจับหลายภาษาแบบอัตโนมัติอันเดียว: ทั้งอินสแตนซ์ส่วนกลาง `MCUT` ที่พร้อมใช้งานทันทีและ `Cutter::builder()` ที่ปรับแต่งได้ ต่างก็รองรับ trait `Cut` แบบ static dispatch โดยไม่มีต้นทุนเพิ่มเติม crate ตรรกะหลัก `mcut` แยกออกจากแพ็กเกจโมเดลเสริมที่แบ่งตามภาษาอย่างสมบูรณ์ (ค่าเริ่มต้นจะฝังตารางคำขนาดใหญ่ แต่สามารถเลือกใช้ตารางคำขนาดเล็กหรือตัดโมเดลภายนอกทั้งหมดออกได้) โมเดลทั้งหมดแมปแบบ on-demand ผ่าน read-only slice `&'static [u8]` แบบ lazy page mapping ทำให้ไม่มีการจัดสรร heap ใน cold start การอนุมานใช้เส้นทางเร็วบน stack สำหรับอักษรจีนล้วนร่วมกับการตัดสินขอบเขตแบบเวกเตอร์ด้วย `fearless_simd` ในสภาวะปกติ `cut_each` ไม่มีการจัดสรร heap ทั้งไลบรารีใช้ `#![forbid(unsafe_code)]`

## การทดสอบประสิทธิภาพ

${ ./bench.md }

## การใช้งานและโหมดตัดคำ

ตัวอย่างด้านล่างมีตรรกะสอดคล้องกับ [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. อินสแตนซ์ global MCUT ที่พร้อมใช้งานทันที แสดงโหมด Precise, Full และ Search
  let text = "สะพานแยงซีแห่งเมืองหนานจิง";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. ระบุภาษาผสม, ภาษาจีนตัวเต็ม และตัวระบุภาษา/ตัวเลข/เวอร์ชันภาษาอังกฤษอัตโนมัติ
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85 รองรับ UTF-8 และ GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "ภาษาจีนตัวเต็มกับภาษาญี่ปุ่นテストและ Rust 1.85 เครื่องมือค้นหาแบบผสม";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. การสตรีมเอาต์พุตแบบ zero heap allocation พร้อมรักษา byte offset ของช่องว่างและเครื่องหมายวรรคตอน
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, โลก 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. การทับศัพท์จากพจนานุกรมผู้ใช้แบบ zero-copy ที่สร้างล่วงหน้าในรูปแบบ .mdict (รองรับคำเฉพาะข้ามสคริปต์ เช่น ภาษา Rust / โมเดล GPT-4o)
  let owned = OwnedUserDict::from_word_li(["ภาษา Rust", "โมเดล GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("ฉันชอบใช้ภาษา Rust ในการเรียกใช้โมเดล GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. เพิ่มภาษาใหม่ผ่าน LangCut พร้อมรักษาการ route ภาษาผสมแบบ built-in
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ เมืองหนานจิง!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. ดูข้อมูลสถิติของโมเดล empty แบบ zero-copy
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### โหมดตัดคำ

- `CutMode::Precise`: ตัดคำแบบ single-pass optimal โดยอิงคะแนน boundary แบบ point-wise รองรับทั้งการปกป้อง cluster พยางค์ TCC ของภาษาไทยและ hard boundary จากพจนานุกรมผู้ใช้
- `CutMode::Search`: บนพื้นฐานของคำแบบ precise จะเพิ่ม subword ขนาด 2/3 ตัวที่ match พจนานุกรมสำหรับคำยาวเกิน 2 ตัว; คำ out-of-vocabulary ยาวที่ไม่ได้ match พจนานุกรมจะ split ที่ weak boundary ตาม threshold เชลีย่อแล้ว output คำเดิม เพื่อเพิ่ม recall ของ inverted index ใน search engine
- `CutMode::Full`: Enumerate การ match prefix ทั้งหมดในดิกชันนารี (รวมถึงพจนานุกรมผู้ใช้ข้ามสคริปต์) เหมาะสำหรับการวิเคราะห์การ hit พจนานุกรม; ตัวอักษร CJK ที่ไม่ hit พจนานุกรมจะ fallback เป็นตัวอักษรเดียว, ภาษาญี่ปุ่น fallback เป็น script segment ละเอียด, ภาษาไทย fallback เป็น TCC cluster

ภาษาที่ไม่ใช้ช่องว่างแยกคำ (เกาหลี, อังกฤษ, รัสเซีย, อาหรับ, กรีก, ฮีบรู, เทวนีรี ฯลฯ) จะรักษา apostrophe, hyphen, underscore และการเชื่อม thousand separator/decimal point ภายในคำโดยอัตโนมัติในโหมด Precise และ Search (เช่น `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`) ตัวเลขถูก mark เป็น `TokenKind::Number` อย่างสม่ำเสมอ

### การแยกชั้นและแพ็กเกจดิกชันนารีและการตัดแต่ง feature

น้ำหนักโมเดลถูกแยกตาม "ภาษา × ขนาด" เป็น 6 crate ข้อมูลแบบ zero-dependency `#![no_std]` ดึงตามต้องการผ่าน `dep:` gate อย่างเข้มงวด; เมื่อ upgrade เฉพาะ algorithm crate ในอนาคตไม่จำเป็นต้องดาวน์โหลดข้อมูลดิกชันนารีใหม่ หาก feature ใหญ่/เล็กของภาษาเดียวกันถูกเปิดพร้อมกัน (เช่น `--all-features` หรือ dependencies หลายแหล่งผสมกัน) จะเลือกใช้ดิกชันนารีใหญ่โดย additive priority และ linker จะกำจัดดิกชันนารีเล็กด้วย dead code elimination:

| คุณสมบัติ / แพ็กเกจตารางคำ | ขนาดตารางคำ / สล็อต | ขนาดเดิม | ดาวน์โหลดแบบบีบอัด (`gz`) | ค่า `word_F1` ที่เก็บไว้เพื่อประเมิน |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, ค่าเริ่มต้น) | 158,000 คำ / 328,032 ช่อง | 4.15 MiB | 2.12 MiB | จีนตัวย่อ `0.9804` (ขอบเขต `0.9930`) · จีนตัวเต็ม `0.9591` |
| `mcut_ja` (`ja`, ค่าเริ่มต้น) | 60,000 คำ / 161,960 ช่อง | 2.09 MiB | 1.03 MiB | ภาษาญี่ปุ่น `0.9843` (ขอบเขต `0.9943`) |
| `mcut_th` (`th`, ค่าเริ่มต้น) | 35,000 คำ / 158,360 ช่อง | 1.99 MiB | 1.00 MiB | ภาษาไทย `0.9214` (ขอบเขต `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 คำ / 101,360 ช่อง | 1.35 MiB | 0.68 MiB | จีนตัวย่อ `0.9162` (ขอบเขต `0.9695`) · จีนตัวเต็ม `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 คำ / 60,328 ช่อง | 0.82 MiB | 0.39 MiB | ภาษาญี่ปุ่น `0.9816` (ขอบเขต `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 คำ / 108,576 ช่อง | 1.37 MiB | 0.68 MiB | ภาษาไทย `0.9015` (ขอบเขต `0.9629`) |

- ฟีเจอร์เริ่มต้น: `default = ["global", "lg"]` (เปิดใช้งาน `MCUT` ระดับโกลบอลและคลังคำขนาดใหญ่ `zh`/`ja`/`th` รวมสามภาษา `8.23 MiB` รูปแบบเดิม / ดาวน์โหลด `4.15 MiB` `gz`)。
- Edge build แบบเบา: `default-features = false, features = ["global", "sm"]` (ดิกชันนารีเล็กสามภาษารวม `3.54 MiB` raw / `1.76 MiB` ดาวน์โหลด `gz`)
- การตัดลดและผสมตามภาษา: รองรับเปิดเฉพาะ `zh` หรือผสมเช่น `["global", "zh", "ja-sm"]`
- External zero-embedding: `default-features = false` ไม่ฝังโมเดลและ `MCUT` เลย ทำงานคู่กับ `Model::from_slice` / `UserDict::from_slice` เพื่อ zero-copy mapping สไลซ์ `mmap` ตอน runtime; เมื่อ override ภาษาใดภาษาหนึ่งผ่าน `Cutter::builder().with_model(model)` เพจ `.rodata` built-in ที่สอดคล้องจะไม่ถูก access เลย

## ผลการตัดคำประโยคภาษาจีนทั่วไป

ผลลัพธ์ที่ได้จากการ run `mcut_bench -- --sample` สำหรับ `MCUT` กับประโยคภาษาจีนที่มี ambiguity, ประโยคตัวเต็ม และประโยคลมิกซ์หลายภาษา:

| ต้นฉบับ | โหมด Precise | โหมด Search |
|---|---|---|
| สะพานแยงซีแห่งเมืองหนานจิง | เมืองหนานจิง / สะพานแยงซี | หนานจิง / เมืองหนานจิง / แม่น้ำแยงซี / สะพานใหญ่ / สะพานแยงซี |
| คนที่แต่งงานแล้วกับคนที่ยังไม่แต่งงาน | แต่งงาน / ของ / และ / ยังไม่ / แต่งงาน / ของ | แต่งงาน / ของ / และ / ยังไม่ / แต่งงาน / ของ |
| ศึกษากำเนิดของชีวิต | ศึกษา / ชีวิต / ของ / กำเนิด | ศึกษา / ชีวิต / ของ / กำเนิด |
| การขายทอดตลาดลูกปิงปองเสร็จแล้ว | ลูกปิงปอง / ขายทอดตลาด / เสร็จแล้ว | ปิงปอง / ลูกปิงปอง / ขายทอดตลาด / เสร็จแล้ว |
| วันฝนตกมีแขกมา ฟ้ามา จะเก็บไว้หรือไม่ | วันฝนตก / เก็บ / แขก / ฟ้า / เก็บคน / ไม่เก็บ | ฝนตก / วันฝน / วันฝนตก / เก็บ / แขก / ฟ้า / เก็บคน / ไม่เก็บ |
| เจ้าหน้าที่สาวประจำแผนกสารสนเทศต้องเดินผ่านแผนกใต้บังคับบัญชาทุกเดือนแล้วสั่งการด้วยตนเองเรื่องงานติดตั้งอุปกรณ์ทางเทคนิคเช่นสวิตช์ 24 ปาก | งาน / สารสนเทศ / สาว / เจ้าหน้าที่ / ทุกเดือน / ผ่าน / ใต้บังคับ / แผนก / ทั้งหมด / ต้อง / ด้วยตนเอง / สั่งการ / 24 / ปาก / สวิตช์ / เป็นต้น / ทางเทคนิค / อุปกรณ์ / ของ / ติดตั้ง / งาน | งาน / สารสนเทศ / สาว / เจ้าหน้าที่ / ทุกเดือน / ผ่าน / ใต้บังคับ / แผนก / ทั้งหมด / ต้อง / ด้วยตนเอง / สั่งการ / 24 / ปาก / สลับ / สวิตช์ / เป็นต้น / เทคโนโลยี / ทางเทคนิค / อุปกรณ์ / ของ / ติดตั้ง / งาน |
| ธนาคารประชาชนจีนประกาศลดอัตราส่วนเงินสำรองบังคับของเงินฝาก | ธนาคารประชาชนจีน / ประกาศ / ลด / เงินฝาก / เงินสำรอง / อัตรา | จีน / ชาวจีน / ประชาชน / ธนาคาร / ชาวจีน / ธนาคารประชาชนจีน / ประกาศ / ลด / เงินฝาก / สำรอง / เงินสำรอง / อัตรา |
| Rust 1.85 รองรับ UTF-8, GPT-4o และ v1.20.3 เครื่องมือค้นหาเต็มข้อความประสิทธิภาพสูง | Rust / 1.85 / รองรับ / UTF-8 / GPT-4o / และ / v1.20.3 / ประสิทธิภาพสูง / เต็มข้อความ / ค้นหา | Rust / 1.85 / รองรับ / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / และ / v1.20.3 / v1 / 20 / 3 / ประสิทธิภาพ / ประสิทธิภาพสูง / เต็มข้อความ / ค้นหา |
| ฉันใช้ C++ และภาษา Rust ในการพัฒนาเครื่องมือค้นหา | ฉัน / ใช้ / C / และ / Rust / ภาษา / พัฒนา / เครื่องมือค้นหา | ฉัน / ใช้ / C / และ / Rust / ภาษา / พัฒนา / ค้นหา / ดัชนี / เครื่องมือ / เครื่องมือค้นหา |
| วันนี้ไปสะพานแยงซีแห่งเมืองหนานจิง วันพรุ่งนี้จะทดสอบที่โตเกียว | วันนี้ / ไป / เมืองหนานจิง / สะพานแยงซี / พรุ่งนี้ / は / โตเกียว / で / ทดสอบ / し / ます | วันนี้ / ไป / หนานจิง / เมืองหนานจิง / แม่น้ำแยงซี / สะพานใหญ่ / สะพานแยงซี / พรุ่งนี้ / は / โตเกียว / で / テス / スト / ทดสอบ / し / ます |
| เครื่องมือค้นหาภาษาจีนตัวเต็มกับระบบฐานข้อมูลปัญญาประดิษฐ์ | ตัวเต็ม / ภาษาจีน / ค้นหา / เครื่องมือ / และ / ปัญญาประดิษฐ์ / ฐานข้อมูล / ระบบ | ตัวเต็ม / ภาษาจีน / ค้นหา / เครื่องมือ / และ / ฝีมือมนุษย์ / ปัญญา / ปัญญาประดิษฐ์ / ข้อมูล / ฐานข้อมูล / ระบบ |
| รัฐบาลเทศบาลเมืองไทเปส่งเสริมรถไฟความเร็วสูงและเทคโนโลยีการประมวลผลภาษาธรรมชาติ | เมืองไทเป / รัฐบาล / ส่งเสริม / รถไฟความเร็วสูง / และ / ภาษาธรรมชาติ / ประมวลผล / เทคโนโลยี | ไทเป / เมืองไทเป / รัฐบาล / ส่งเสริม / ความเร็วสูง / รถไฟ / รถไฟความเร็วสูง / และ / ธรรมชาติ / ภาษา / ภาษาธรรมชาติ / ประมวลผล / เทคโนโลยี |
| ภาษาจีนตัวเต็มและภาษาญี่ปุ่นทดสอบและ Rust 1.85 เครื่องค้นหาคำผสม | ตัวเต็ม / จีน / และ / ญี่ปุ่น / ภาษา / ทดสอบ / และ / Rust / 1.85 / ผสม / ค้นหา / เครื่อง | ตัวเต็ม / จีน / และ / ญี่ปุ่น / ภาษา / เตส / โต / ทดสอบ / และ / Rust / 1.85 / ผสม / ค้นหา / เครื่อง |

คำใหม่และคำฮอตในโซเชียลมีเดียยุคปัจจุบันสามารถแบ่งคำได้โดยธรรมชาติโดยไม่ต้องพึ่งกฎเชิงมือ (เช่น `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`)。สำหรับคำเฉพาะทางข้ามสคริปต์เช่น `C++`, `Rust语言`, `GPT-4o模型` สามารถล็อกเป็นคำเต็มโดยตรงผ่านคลังคำผู้ใช้ `.mdict` ที่สร้างไว้ล่วงหน้า (ดูขั้นตอนที่ 4 ในหัวข้อก่อนหน้า)

## อัลกอริทึมและการออกแบบ

- การจำแนกเชิงเส้นแบบจุดด้วยเวกเตอร์บล็อก (PLC): นำแนวคิดจาก [Vaporetto](https://arxiv.org/abs/2406.17185) มาใช้ โดยจำลองการแบ่งคำเป็นการให้คะแนนเชิงเส้นที่ช่องว่างระหว่างอักษรแต่ละตัว ซึ่งตัดการใช้กริด Viterbi และอาร์เรย์ไดนามิกบน heap ออกไปอย่างสิ้นเชิง เส้นทางปกติใช้บัฟเฟอร์ stack ต่อเนื่องขนาด 128 สล็อตคงที่ร่วมกับการตัดสินขอบเขตแบบกลุ่มด้วย prefix pruning ของ `i16x8` จาก [fearless_simd](https://crates.io/crates/fearless_simd) สำหรับประโยคสั้นที่มีแต่อักษรจีน BMP ล้วน จะเข้าสู่เส้นทางเร็วบน stack แบบสุดแสนจะเรียบง่าย โดยถอดรหัสแบบก้าวละ 3 ไบต์โดยตรง ใช้ bias ประเภท `HAN4` ที่เตรียมไว้ล่วงหน้า และใช้คำสั่งเดียว `wrapping_add` ในการสะสมค่า ภายใต้เงื่อนไขที่พิสูจน์ทางคณิตศาสตร์แล้วว่าไม่เกิด overflow ของ `i16` โดยใช้หน่วยความจำทำงานเพิ่มเติมคงที่ $O(1)$ โหมด `Search` นำผลลัพธ์การจับคู่พจนานุกรม 2/3 คำที่บันทึกไว้ใน bitmask `u64`/`u128` ระหว่างขั้นตอนการให้คะแนนมาใช้ซ้ำ ช่วยตัดการค้นตารางคำสำหรับคำยาวเป็นครั้งที่สองออก
- ไม้หน้า (Prefix Tree) แบบรวม `FusedTrie` ขนาด 8 สล็อต SWAR SwissTable: ผสานน้ำหนักตัวอักษรเดี่ยว น้ำหนัก 2/3-gram และการจับคู่หน้าไม้พจนานุกรมสองระดับเข้าด้วยกันในโครงสร้างสถิตแบบ zero-copy เดียว พร้อมตรวจสอบด้วย slicing แบบตายตัวตามกลุ่มสล็อตในขั้นตอนโหลด เพื่อหลีกเลี่ยงค่าใช้จ่ายการแบ่งเซกเมนต์และหารบนทางด่วน (hot path) ตัวอักษรจีน BMP ในโซนร้อนแมปตรงเข้าสู่ ID อักขระกระชับ 14-bit ด้วยอาร์เรย์แบบ direct-indexing ในขั้นตอนเดียว; ตารางน้ำหนักตัวอักษรเดี่ยว 4 ไบต์ reside บน L1 cache ตลอด; สล็อตการเปลี่ยนผ่านที่ความลึก ≥ 2 ใช้การเปรียบเทียบแบบขนานของแท็ก 7-bit ด้วย `u64` SWAR แบบไม่มีการ carry ต่อกลุ่ม 8 สล็อต คำค้นที่ไม่เข้ากันประมาณ 95% จะยุติหลังโหลดไบต์ควบคุมตัวอักษรเดี่ยวทันที โดยไม่แตะตารางสล็อตหลัก; โหนดภายในยังมีตัวกรองบลุม (Bloom filter) สำหรับโหนดลูก 20-bit และบิตระดับความแข็ง/อ่อนของตารางคำ 2-bit ใช้ซอฟต์แวร์ prefetch ล่วงหน้า 4 ตัวอักษรเพื่อกลบความหน่วงของการเข้าถึงหน่วยความจำ
- การสแกนขอบเขตประโยคด้วย SIMD และการกำหนดเส้นทางข้ามสคริปต์: เอกสารที่ไม่มีคาตาคานะจะข้ามการตัดตามประโยคไปโดยตรงผ่านการประเมินรวดเดียวเร็วทั้งช่วงด้วย `u8x16` ของ `fearless_simd` ส่วนเครื่องหมายวรรคตอน CJK และสัญลักษณ์เต็มตัวจะเลี่ยงการค้นหาตาราง Unicode ที่ช้าผ่านเส้นทางเร็วแบบช่วงข้อมูล สำหรับเอกสารที่มีคาตาคานะจะใช้คาตาคานะร่วมกับอักษรจีน-ญี่ปุ่นที่ไม่ทับซ้อนกัน 515 ตัว (ค้น bitmap ขนาด `[u64; 328]` ในขั้นตอนคอมไพล์แบบ `O(1)`) เพื่อระบุเส้นทางตัดส่วนอัตโนมัติว่าเป็นภาษาจีน ภาษาญี่ปุ่น หรือการตัดส่วนแบบผสมภายในประโยค
- Trait abstraction แบบ zero-cost รวมศูนย์: `Cut` รวม entry point ของ `MCUT`, `Cutter`, `PlcSegmenter` เข้าด้วยกัน, `LangCut` และ `LangPack` เพิ่มภาษาใหม่ผ่าน compile-time generic chain `LangChain<L, E>` (หรือ slice/`Vec`), zero-size placeholder `NoLang::IS_EMPTY` กำจัด redundant branch ตอน compile-time
- `.mcut` และ `.mdict` binary format: `.mcut` (80-ไบต์ file header ประกอบด้วย two-level dictionary weight 30 ไบต์ + type table + `FusedTrie`) และ `.mdict` (32-ไบต์ file header + mixed-script marker + Daciuk minimal acyclic FST) ทั้งสองมี magic number, bounds check ตอน load และ `ihash::hash32` checksum, เมื่อผ่าน validation แล้วสามารถ reference แบบ zero-copy ได้ทันที

## การฝึกแบบ offline และพจนานุกรมที่สร้างไว้ล่วงหน้า

คลังคำที่สร้างไว้ล่วงหน้าได้รับการพัฒนาอย่างต่อเนื่อง และ corpus ได้รับการอัปเดตรวดเร็วกว่าคลังคำสถิติก่อน: นอกเหนือจาก corpus พื้นฐาน `Ultra-FineWeb-zh`, `FineWeb-2` และ Universal Dependencies แล้ว ยังเชื่อมต่อคำฮอตแบบเรียลไทม์จากโซเชียลมีเดียจริง [Bluesky](https://bsky.network/) ทำให้คำใหม่ในยุคปัจจุบันอย่าง `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` แบ่งคำได้ถูกต้องทันทีที่ใช้งาน

Corpus ครบชุด, web crawler และ training tools ถูก host แยกใน [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- การรวบรวมคลังข้อมูลโซเชียลโดยใช้ PageRank (`mcut_train crawl`): สร้างกราฟความสัมพันธ์การติดตามหลายภาษาโดยผสมผสานข้อมูลสตรีมสดและ seed ตามหัวข้อ จากนั้นใช้ Personalized PageRank ที่คำนึงถึงความเกี่ยวข้องกับหัวข้อเพื่อคัดกรองบัญชีที่ยังเคลื่อนไหว (ค่าเริ่มต้น `min_follower = 10` สำหรับภาษาจีนตัวย่อและจีนตัวเต็มจะไม่จำกัดจำนวน จะดึงทั้งหมดที่มี) หลังจากกรองบัญชีที่โพสต์น้อยและบัญชีปั่นยอดผู้ติดตามออกแล้ว จะจัดเก็บในไดเรกทอรีแยกตามภาษา `data/{zh,zh-TW,ja,th}` โดยแต่ละคนเป็นไฟล์ [NestedText](https://nestedtext.org/) (`.nt`) หนึ่งไฟล์ ก่อนเขียนข้อมูลจะกำจัดโพสต์ซ้ำภายในผู้เขียนคนเดียวกันและกำจัดข้อมูลซ้ำด้วย SimHash โดยอัตโนมัติ พร้อมรองรับการอัปเดตเพิ่มเติมแบบ resume ตาม `last_rkey`
- การกำจัดข้อมูลซ้ำด้วยแฮชเชิงความหมาย (`mcut_train dedup`): ใช้ Charikar SimHash ขนาด 64 บิตและ LSH 5 ช่วง (ตัดสินว่าคล้ายกันหาก hamming distance ไม่เกิน 4) เพื่อกำจัดโพสต์ซ้ำข้ามกระทู้และแบ่งประโยคอิสระออกจากกัน พร้อมกันนั้นจะส่งออกสตรีมข้อมูลที่ระบุผู้เขียนเพื่อวัดการกระจายตัวข้ามผู้เขียน
- การขุดคำใหม่แบบ unsupervised สองสาย (`mcut_train mine`): รวม multi-shard web corpus กับ social multi-author corpus stream, ใช้ Min-Split Pointwise Mutual Information (PMI), left/right branching entropy ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), adjacency type count ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) และ C-value substring absorption correction เพื่อ discover คำใหม่, แล้วผ่าน `filter/*.txt` และ manual vocabulary audit เพื่อ filter fragment และ noise
- AutoPhrase POS boundary + word-level MDL EM self-distillation (`mcut_train em-segment`): อิง [AutoPhrase](https://arxiv.org/abs/1702.04457) และ Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) เฉพาะคำใหม่ที่มี high coherence ผ่าน word-level MDL compression gain test เท่านั้นที่รวมเข้า wordlist, ทำงาน 3 รอบ EM Viterbi resegmentation แล้ว combine กับ OpenCC (`s2twp`/`s2hk`) และคำใหม่จริงจาก social ภาษาจีนตัวเต็ม เพื่อสร้าง two-level core/extended vocabulary
- L1-L2 Linear SVM และ influence pruning (`mcut_train train`): ใช้ coordinate descent แก้ L1-regularized L2-loss linear SVM, คัด n-gram ที่มี high payoff ตาม frequency-weighted influence $\sum |w| \cdot \sqrt{f}$ แล้ว quantize และ package เป็น `.mcut`

เมื่อต้องการ scrape social corpus ล่าสุดและ retrain เพื่อ update พจนานุกรม ทำตามขั้นตอนด้านล่าง:

```bash
# 1. Clone แยก corpus และ training repository
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank-based incremental scrape Bluesky corpus ล่าสุดไป data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantic hash dedup, dual-stream new word mining, EM resegmentation และ retrain 6 model tiers ไป mcut_dict
./script/train_all.sh

# 4. Audit OOV wordlist ใหม่และเปรียบเทียบตัดคำโมเดลเก่า-ใหม่ (นำ noise words ไป append ใน filter/zh.txt แล้ว re-run ได้เลย)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compile text dictionary เป็น .mdict binary dictionary แบบ zero-copy หรือดู model/dictionary statistics
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## รายละเอียดการทดสอบประสิทธิภาพ

${ ./bench/detail.md }
