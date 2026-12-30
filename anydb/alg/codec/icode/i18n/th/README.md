# icode

ไลบรารีซีเรียไลเซชันไบนารีแบบคอลัมน์สำหรับ Rust และ JavaScript

ฝั่ง Rust ไม่จำเป็นต้องพึ่งพา `serde` โดยสร้างการเข้ารหัส/ถอดรหัสผ่านการสืบทอด `icode::Encode` และ `icode::Decode` ส่วนฝั่ง JavaScript ใช้ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ให้บริการเข้ารหัส/ถอดรหัสและการสร้างโค้ดแบบสแตติก ทำงานร่วมกับรูปแบบข้อมูลระดับสายของฝั่ง Rust ได้

ผลลัพธ์ใช้รูปแบบการเข้ารหัส little-endian ที่กำหนดค่าไว้อย่างแน่นอน ทำให้เครื่องที่มีสถาปัตยกรรมและลำดับไบต์ต่างกันสร้างสตรีมไบต์เดียวกันได้

ในเฟรมรูปแบบเดียวกัน เมื่อเพิ่มฟิลด์ที่มีค่าเริ่มต้นเข้าไปที่ส่วนท้ายของ struct ทั้ง struct รุ่นเก่าและรุ่นใหม่จะอ่านซึ่งกันและกันได้ Rust รองรับการ borrow สตริงในอินพุตด้วย `&str`

เมื่ออัปเกรดจากรูปแบบเฟรมเก่า ให้ใช้ดีโค้ดเดอร์รุ่นเก่าอ่านข้อมูลที่มีอยู่ก่อน แล้วใช้เอ็นโค้ดเดอร์รุ่นใหม่ออกใหม่ให้ครบ ให้ซิงก์ทั้งฝั่ง Rust และ JavaScript ไปพร้อมกัน เมื่อรูปแบบเก่าและใหม่ทำงานร่วมกัน ใช้ตัวระบุเวอร์ชันจากภายนอกในการเลือกดีโค้ดเดอร์ ห้ามใช้ byte สุดท้ายเพียงอย่างเดียวในการตรวจหารูปแบบ

## การประเมินประสิทธิภาพ

${ ./bench.md }

## การใช้งาน

### Rust

ดูโค้ดที่ทำงานได้สมบูรณ์ได้ที่ [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs)

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// ประเภทที่ยังไม่ได้ implement `Default` เมื่อข้อมูลขาดหายตอนถอดรหัส จะกำหนดค่าเริ่มต้นผ่าน `#[icode(default = ...)]`
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// รักษาลำดับและประเภทของฟิลด์เดิมไว้ โดยเพิ่มฟิลด์ใหม่เฉพาะที่ท้ายสุดของ struct
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// ระดับคอนเทนเนอร์ `#[icode(default)]` ใช้ `Default::default()` เป็นค่าเริ่มต้นสำหรับฟิลด์ที่ไม่ได้ระบุไว้โดยเฉพาะ
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. การเข้ารหัส/ถอดรหัสพื้นฐานของ struct และ enum โดย derive `icode::Encode` และ `icode::Decode`
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. ใช้ Buffer ซ้ำเพื่อลดการจัดสรร heap ระหว่างการเรียกใช้
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. ถอดรหัสแบบยืมโดยไม่คัดลอกข้อมูลสำหรับฟิลด์ `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. การเพิ่มฟิลด์ที่ส่วนท้ายของ struct รองรับความเข้ากันได้ทั้งสองทิศทาง (รวมถึง struct ที่ซ้อนกัน)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

คำอธิบายอินเทอร์เฟซและฟีเจอร์ที่ derive:

- `encode` / `decode`: จุดเริ่มต้นสำหรับการ serialize และ deserialize หนึ่งครั้ง
- `Buffer`: ใช้บัฟเฟอร์คอลัมน์ภายในและสถานะ encoder ซ้ำข้ามการเรียกใช้งาน เพื่อหลีกเลี่ยงการจัดสรรหน่วยความจำซ้ำ
- `Encode` / `Decode<'a>` / `DecodeOwned`: รองรับ trait การเข้ารหัส/ถอดรหัสที่ derive macro สร้าง เมื่อปิดฟีเจอร์ `derive` จะคอมไพล์เฉพาะอินเทอร์เฟซหลักและการ implement ด้วยตนเอง
- `#[derive(icode::Encode, icode::Decode)]`：รองรับ struct ที่มีชื่อ, tuple struct, unit struct และ enum รวมถึงรองรับพารามิเตอร์ lifetime แบบ borrow。

### JavaScript

ฝั่ง JavaScript ให้บริการเข้ารหัสและถอดรหัสผ่าน [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ตัวอย่างฉบับเต็มดูได้ที่ [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js)。

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. ใช้คอมโพสเซอร์โดยตรงเพื่อเข้ารหัสและถอดรหัสแบบคอลัมน์
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. การพัฒนาฟิลด์ส่วนท้ายของ struct เข้ากันได้สองทิศทาง
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum แบบ sparse array (ช่องว่างหมายถึง variant ที่ไม่มี payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. สร้างโมดูลเข้ารหัสและถอดรหัส JS แบบ on-demand จากคำอธิบายค่าตัวเลข
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

คำอธิบายโมดูล JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`：แยกการเข้ารหัสและถอดรหัสออกเป็นคอมโพสเซอร์อิสระ payload ของ struct, tuple และ enum ทั้งหมดแมปเป็น positional array ทำงานร่วมกับ packer เพื่อ tree-shaking แบบ on-demand。
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`：สร้างโมดูลเข้ารหัสและถอดรหัส JS แบบ static จากคำอธิบายประเภทค่าตัวเลข และส่งออกเป็นชุดผ่านคำสั่ง `icode2js`。
- รายการประเภททั้งหมด รหัสข้อผิดพลาด และคำอธิบาย code generation ดูได้ที่ [เอกสาร icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js)。

## การพัฒนาและเข้ากันได้ของโครงสร้าง

Struct จับคู่ฟิลด์ตามตำแหน่ง ให้ลำดับ ประเภท และวิธีการเข้ารหัสของฟิลด์ที่ออกไว้เดิมคงเดิม แล้วเพิ่มฟิลด์ที่มีค่าเริ่มต้นไว้ที่ส่วนท้ายก็อ่านข้ามเวอร์ชันได้ กฎนี้ใช้กับ struct แบบฝังตัวและ struct ใน collection ด้วย

- เมื่อ struct ใหม่อ่านข้อมูลเก่า จะเติมค่าเริ่มต้นเฉพาะคอลัมน์ท้ายที่ขาดไปเท่านั้น หากคอลัมน์ที่ประกาศไว้ถูกตัดขาด จะส่งกลับ error
- struct รุ่นเก่าที่อ่านข้อมูลใหม่จะข้ามคอลัมน์ท้ายที่ไม่รู้จัก และจะทิ้งคอลัมน์เหล่านั้นเมื่อออกใหม่ หากต้องการคงฟิลด์ขยายไว้ ต้องให้โปรแกรมที่รู้ struct ครบเป็นคนเขียนกลับ
- การสลับลำดับฟิลด์ประเภทเดียวกันอาจทำให้ความหมายเปลี่ยนโดยไม่รู้ตัว Tuple ปกติและ payload ของ enum ไม่มีขอบเขต struct เป็นของตัวเอง หากต้องการขยายใช้ struct ห่อได้ Enum หลาย variant ที่เพิ่ม variant ที่มี struct ไว้ที่ส่วนท้ายโดยจำนวน variant ใหม่เป็นศูนย์ รุ่นเก่าและใหม่จะอ่านได้ทั้งสองทาง; การขยาย enum ตัวเดียวเป็น enum หลายตัวจะเปลี่ยน layout ของคอลัมน์แท็ก ไม่อยู่ในข้อยกเว้นนี้
- รักษาความเอกลักษณ์ของ key ใน collection หาก key ที่ต่างกันกลายเป็นค่าเดียวกันหลังการอ่าน `BTreeMap` และ `BTreeSet` จะส่งกลับ `Error::DuplicateKey`

คำอธิบายแอตทริบิวต์การกำหนดค่า:

- `#[icode(default)]` (ฟิลด์): ระบุฟิลด์ที่เพิ่มใหม่ที่ส่วนท้ายของ struct เมื่อไม่มีจะเรียก `Default::default()` ฟิลด์ที่ไม่ใช่ skip ที่อยู่หลังแอตทริบิวต์นี้ก็ต้องระบุ `default` หรือ `skip` เช่นกัน。
- `#[icode(default)]` (struct): เปิดใช้งาน `Default::default()` สำหรับฟิลด์ทั้งหมดใน struct ปัจจุบันที่ไม่ได้กำหนดค่าแยกและไม่ใช่ skip ประเภทฟิลด์ต้อง implement `Default`。
- `#[icode(default = expression)]`: ระบุ expression เริ่มต้นสำหรับฟิลด์ที่ขาดหายไป ใช้กับประเภทที่ไม่ implement `Default` หรือกรณีที่ค่าเริ่มต้นไม่ใช่ศูนย์ `Self` ใน expression ชี้ไปที่ struct หรือ enum ต้นฉบับ ส่วน `return` ส่งกลับเฉพาะค่าเริ่มต้นของฟิลด์นั้น
- `#[icode(skip)]`: ข้ามการเข้ารหัสและถอดรหัสของฟิลด์นี้ ตอนถอดรหัสจะเติมค่าด้วย `Default::default()` หรือใช้ร่วมกับ `#[icode(skip, default = นิพจน์)]` เพื่อระบุค่าเริ่มต้น。
- `#[icode(crate = เส้นทาง)]`: ระบุเส้นทาง macro expansion เมื่อ re-export `icode` ผ่าน wrapper crate。

เมื่อฟิลด์ฝังตัวทั้งชุดหายไป สร้าง object ตามกฎการเริ่มต้นของฟิลด์ชั้นนอก เช่น ในตัวอย่าง `EndpointV2` เมื่ออ่าน endpoint รุ่นเก่าที่มีอยู่แล้วและขาด `port` จะได้ `8080` หาก endpoint ทั้งชุดหายไปและชั้นนอกใช้ `#[icode(default)]` การ derive `EndpointV2::default()` จะตั้ง port เป็น `0`

## รูปแบบเฟรม

ค่ารูททุกตัวจะถูกเข้ารหัสเป็นเฟรมหนึ่งเฟรม โดยจัดเรียงข้อมูลคอลัมน์ เมตาของ struct แบบ pre-order และความยาวรวมของเมตาซึ่งเขียนกลับตามลำดับ byte ตัวเลขในเมตาและจำนวน exception ของคอลัมน์แบบ packed จะใช้ LEB128 แบบไม่มีเครื่องหมายที่สั้นที่สุด

หากไม่มีโหนด struct เฟรมยังเขียน `0` ไว้ที่ท้าย เช่น `()` เข้ารหัสเป็น `[0]` และ `7u8` เข้ารหัสเป็น `[7, 0]` แม้ variant enum ที่เพิ่มใหม่จะนำ struct เข้ามาเป็นครั้งแรก ตราบใดที่เฟรมนี้ไม่ได้ใช้งานมัน layout เฟรมของ variant เดิมจะไม่เปลี่ยน

กลุ่มคอลัมน์ struct จะออกโหนดเฉพาะเมื่อจำนวน element มากกว่าศูนย์ collection ว่าง `Option::None` และ variant enum ที่ count เป็นศูนย์จะไม่สร้าง payload และไม่เขียนโหนด โหนดเขียนหัวแบบกะทัดรัด `(จำนวนฟิลด์ << 2) | (มี payload << 1) | มีลูก)` จากนั้นเขียนจำนวนไบต์ payload ที่ไม่เป็นศูนย์และจำนวนไบต์เมตาลูกที่ไม่เป็นศูนย์เฉพาะเมื่อ flag ตรงกันเป็น 1 เท่านั้น จำนวนฟิลด์ไม่รวม `skip` แต่รวมฟิลด์ศูนย์ไบต์; ความยาวของลูกไม่รวมโหนดปัจจุบัน

กำหนดให้จำนวนฟิลด์ที่เขียนคือ `w` จำนวนฟิลด์ที่อ่านคือ `r` และความยาว prefix ที่จำเป็นคือ `p`

- เมื่อ `w < p` ให้ปฏิเสธการดีโค้ด
- มิฉะนั้นให้อ่านคอลัมน์ `min(w, r)` ตัวแรก แต่ละโหนดฝังตัวใช้กฎนี้เป็นการอิสระ
- เมื่อ `w <= r` payload และเมตาลูกในโหนดนี้ต้องถูกใช้ให้พอดีเหลือศูนย์ ฟิลด์ที่เหลือ `r - w` ฟิลด์ใช้ค่าเริ่มต้น
- เมื่อ `w > r` ให้ข้ามส่วนท้ายที่ไม่รู้จักตามขอบเขตโหนด โดยไม่ parse เนื้อหาภายในคอลัมน์ที่ไม่รู้จัก

สามารถยืนยันกฎนี้ตามความสูงของต้นไม้ โหนดใบใช้จำนวนฟิลด์กำหนด prefix ร่วม แม้คอลัมน์ใช้ศูนย์ไบต์ก็ระบุได้ว่ามีอยู่หรือไม่ เมื่อโหนดพ่ออ่านหัวของโหนดลูกแล้ว ให้ตัด subtree ออกตามความยาวสองค่าก่อน แล้วดีโค้ดแบบ recursive ภายใน slice ดังนั้นไม่ว่าโหนดลูกจะเติมหรือข้ามคอลัมน์ท้ายกี่คอลัมน์ โหนดพ่อก็อ่านคอลัมน์พี่น้องตัวถัดไปจากจุดจบของ subtree ทุกโหนดที่เข้าถึงแล้วอ่านเพียงครั้งเดียว ระยะเวลาข้าม subtree ที่ไม่รู้ไม่ขึ้นกับขนาด subtree

การค้ำประกันนี้ต้องการให้เฟรมอินพุตมีค่า และทั้งสองฝ่ายตกลงเรื่อง prefix ร่วม เฟรมไม่ระบุชื่อฟิลด์และประเภท จึงไม่สามารถตรวจจับการสลับลำดับฟิลด์ความกว้างเท่ากันโดยอัตโนมัติ และไม่สามารถตรวจสอบความหมายภายในของคอลัมน์ท้ายที่ไม่รู้จักได้

## การตรวจสอบคอลัมน์

- delta แต่ละตัวในคอลัมน์แบบ packed bit ต้อง satisfy `base + delta <= 255` บิตสูงที่มิได้ใช้ของ byte สุดท้ายต้องเป็นศูนย์ ดีโค้ดเดอร์พิสูจน์ด้วยจำนวนบิตว่าทั้งคอลัมน์ไม่ overflow ก่อนได้ มิฉะนั้นตรวจสอบทีละรายการ
- `PFOR` ใช้วงแหวน กำหนด `d = (value - base) mod 256` เมื่อ `d < 15` ให้นิบเบิลเขียน `d` ลงตรง ๆ ค่าที่เหลือเขียนเครื่องหมาย `15` และ byte เดิมถูกเก็บในตาราง escape ตามลำดับเครื่องหมาย เครื่องหมายและรายการในตารางต้องตรงกันหนึ่งต่อหนึ่ง
- คอลัมน์ความยาวใช้ `255` เป็น marker สำหรับความยาวที่เก็บในคอลัมน์เสริม ตรวจสอบก่อนว่าค่าเสริมแต่ละตัวต้องอย่างน้อย `255` จากนั้นจึงตรวจสอบขีดจำกัดความยาวรวม
- Dictionary สตริงตรวจสอบ UTF-8 ของแต่ละ entry ก่อน แล้วจึงตรวจซ้ำ candidate ที่ hash เหมือนกันเปรียบเทียบทีละ byte หมายเลขใหม่เริ่มจาก `0` เพิ่มตามลำดับการปรากฏครั้งแรก หมายเลขที่เห็นแล้วใช้ซ้ำได้ ระหว่างดีโค้ด ตรวจสอบหมายเลขทีละแถวก่อน จากนั้นสะสมจำนวนไบต์ของแถวนั้นและตรวจขีดจำกัด สุดท้ายยืนยันว่าทุก entry ถูกใช้ครบ
- เอ็นโค้ดเดอร์เลือกวิธี compress ตามการ sampling ได้ ดีโค้ดเดอร์ตัดสินความถูกต้องจากข้อมูลสมบูรณ์หรือขอบเขตที่พิสูจน์ได้เท่านั้น

## ขีดจำกัดการดีโค้ด

`decode` และ `Buffer::decode` จำกัดความยาวแบบขยายตามคอลัมน์ ค่าเริ่มต้นคือ `DEFAULT_LIMIT` (`2^24`) Collection นับจากจำนวน element รวมของทุกแถวในคอลัมน์เดียวกัน อาร์เรย์ความยาวคงที่นับจากจำนวน element หลังขยาย สตริงนับจากจำนวนไบต์ UTF-8 รวมหลังขยาย อัตรา compress ไม่ส่งผลต่อขีดจำกัด

`decode_with_limit(raw, max_len)` และ `Buffer::decode_with_limit(raw, max_len)` ปรับเฉพาะการเรียกครั้งนี้เท่านั้น แพลตฟอร์ม 64 บิตกำหนดค่าได้ในช่วง `0..=2^30-1` แพลตฟอร์ม 32 บิตสูงสุด `2^27-1` เกินช่วงส่งกลับ `Error::Len` การเข้ารหัสไม่ใช้ขีดจำกัดดีโค้ดค่าเริ่มต้น เมื่อประมวลผลข้อมูลปริมาณมาก ต้องตั้งขีดจำกัดให้เพียงพอฝั่งผู้อ่านหรือเข้ารหัสแบบแบ่ง lot ขีดจำกัดผูกเฉพาะคอลัมน์ที่ถูกดีโค้ดจริงในเฟรม ค่าเริ่มต้นของฟิลด์ที่ขาดหายไปสร้างโดยโค้ดในเครื่อง ผู้เรียกต้องควบคุมค่าใช้จ่ายและหน่วยความจำรวมของผลลัพธ์แยกต่างหาก

## การออกแบบหลัก

- Little-endian ที่แน่นอน: จำนวนเต็มและ floating-point ทั้งหมดเข้ารหัสตาม little-endian และความกว้างบิตที่ตายตัว byte stream ที่ได้ไม่ขึ้นกับ byte order และความกว้าง pointer ของแพลตฟอร์ม。
- การจัดเก็บแบบคอลัมน์และการแยก byte plane: ฟิลด์ชื่อเดียวกันจัดเก็บรวมกันแบบต่อเนื่อง จำนวนเต็ม (หลังหัก baseline ของเฟรมแล้ว) และ floating-point แยกตาม byte plane ที่มีค่า ช่วยเพิ่ม locality สำหรับ `zlib` และ `zstd`。
- การเข้ารหัสคอลัมน์แบบปรับตัว: byte plane เลือกวิธีการเข้ารหัสตามการกระจายของค่า ได้แก่ ค่าคงที่, bit-width packing, `PFOR` exception patch หรือช่องทาง raw; คอลัมน์ string สลับระหว่างค่าคงที่, dictionary แบบแบ่งชั้น และช่องทาง slice raw ตาม cardinality。
- การแยก vector primitive: การ implement vector ที่ขึ้นกับสถาปัตยกรรมถูกรวมไว้ใน trait แก่นกลางภายใน สถาปัตยกรรม little-endian ส่งไปยังเส้นทาง SIMD ส่วนสถาปัตยกรรมอื่นและ remainder length ถอยกลับไปใช้การ implement แบบ scalar。
- การดีโค้ดครบถ้วน: ตรวจสอบตามกฎที่กำหนดตายตัว ได้แก่ ท้ายเฟรม LEB128 มาตรฐาน bijection ของ flag ไม่เป็นศูนย์ของโหนด ขอบเขตคอลัมน์ บิต padding ศูนย์ท้ายคอลัมน์แบบ compress ค่า discriminant ของ enum และความถูกต้องของ UTF-8

## รายละเอียดการประเมินประสิทธิภาพ

${ ./bench/detail.md }
