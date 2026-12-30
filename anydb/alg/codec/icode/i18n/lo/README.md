# icode

ບັນຖານການ serialize binary ແບບ columnar ສຳລັບ Rust ແລະ JavaScript.

ຜ່າງ Rust ບໍ່ຕ້ອງ dependency `serde`, ໂດຍໃຊ້ `icode::Encode` ແລະ `icode::Decode` ເພື່ອ derive ການ encode/decode; ຜ່າງ JavaScript ເປັນຂອງ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ປ່ອໃຫ້ encode/decode ແລະ ການ generate code static, ສົ່ງເລືອກກັບ Rust ຜ່າງໃນ wire format.

ຜົນຜະລິດໃຊ້ format ການ encode little-endian ທີ່ແນ່ນອນ, ແປ້ງ ແລະ byte-order ທີ່ແຕກຕ່າງກັນ ຈະຜະລິດ byte stream ທີ່ດຽວກັນ.

ໃນກໍລະນີໂຄງສ້າງຟຣເມດຽວກັນ, ຫຼັງຈາກເພີ່ມຊ່ອງສະໜາມທີ່ມີຄ່າດຳລະບາດລົງທີ່ຫຼັງໂຄງສ້າງ, ໂຄງສ້າງເກົ່າ ແລະ ໂຄງສ້າງໃໝ່ສາມາດອ່ານໄດ້ລາຍເຊັນກັນ. Rust ປະຖົມໃຊ້ `&str` ສຳລັບຫ້າມຂໍສາກລິດຕະຍະໃນຂໍ້ມູນນຳເຂົ້າ.

ໃນເວລາປັບປຸງຈາກຟຣເມເກົ່າ, ໃຫ້ໃຊ້ຕົວປີກຳລັງເກົ່າອ່ານຂໍ້ມູນທີ່ມີຢູ່ແລ້ວກ່ອນ, ແລ້ວໃຊ້ຕົວກໍ່ກຳລັງໃໝ່ກໍ່ກຳລັງອີກ. ຕ້ອງປັບປຸງທັງສອງຟ້າງ Rust ແລະ JavaScript ພ້ອມກັນ. ເມື່ອຟຣເມເກົ່າ ແລະ ໃໝ່ຢູ່ດຽວກັນ, ໃຊ້ເອກະຜົນວັນທີຈາກພາຍນອກເພື່ອເລືອກຕົວປີກຳລັງ, ບໍ່ສາມາດຄິດໄລ່ຟຣເມໄດ້ຈາກກ້ອນຂໍ້ມູນສຸດທ້າຍເທົ່ານັ້ນ.

## ການວັດແທກປະສິດທິພາບ

${ ./bench.md }

## ການໃຊ້

### Rust

ສາມາດເບິ່ງໂຄດທີ່ສາມາດເຮັດວຽກໄດ້ຢ່າງຄົບຖ້ວນໄດ້ທີ່ [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs)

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

// ສຳລັບ type ທີ່ບໍ່ implement Default, ເວລາ decode ບໍ່ພົບ ຈະ initialize ຜ່ານ `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// ຮັກສາລຳດັບ ແລະ type ຂອງ field ດິນເດີມ, ເພີ່ມ field ໃໝ່ພຽງແຕ່ທ້າຍ struct ເທົ່ານັ້ນ.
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

// `#[icode(default)]` ຢູ່ລະດັບ container ສຳລັບ field ທີ່ບໍ່ໄດ້ແຈ້ງໄວ້ສ່ວນຕົວ ຈະໃຊ້ Default::default() ໂດຍ default.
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
  // 1. ການ encode/decode ລະດັບບູນຂອງ struct ແລະ enum, derive `icode::Encode` ແລະ `icode::Decode`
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

  // 2. ການ reuse Buffer, ຫຼຸດການ heap allocation ລະຫວ່າງ call
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-copy borrow decode ສຳລັບ field `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. ການກວດສອບສອງທິ່ນຂອງ field ທ້າຍ struct (ລວມ nested struct)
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

ຄຳອະທິບາຍ interface ແລະ derive attributes:

- `encode` / `decode`: ຈຸດເຂົ້າ serialize ແລະ deserialize ເທື່ອດຽວ.
- `Buffer`: ການ reuse column buffer ນອກ ແລະ encoder state ລະຫວ່າງຮັບ, ຫຼີກລ່ຽງການ allocate ຂໍ້ມູນຊ້ຳ.
- `Encode` / `Decode<'a>` / `DecodeOwned`: encode/decode traits ທີ່ derive macro ຈະ generate, ເວລາ disable `derive` feature ຈະ compile ພຽງແຕ່ core interface ແລະ ການ implement ດ້ວຍຕົນເອງ.
- `#[derive(icode::Encode, icode::Decode)]`: ປ່ອໃຫ້ named struct, tuple struct, unit struct ແລະ enum, ແລະ ປ່ອໃຫ້ borrow lifetime parameter.

### JavaScript

ຜ່າງ JavaScript ເປັນຂອງ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ປ່ອໃຫ້ encode/decode, ຕົວຢ່າງຄົບຖ້ວນ ເບິ່ງ [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. ໃຊ້ combinator ຕັ້ງເອກະສານ ເພື່ອ encode/decode columnar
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

// 2. ການກວດສອບສອງທິ່ນຂອງ field ທ້າຍ struct
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparse array enum (ຂໍ້ມູນປະກາຍສະແດງ variant ທີ່ບໍ່ມີ payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generate JS encode/decode module ທີ່ import ຕາມຕ້ອງການ ອີງຕາມ numeric type description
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

ຄຳອະທິບາຍ JS modules:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: encode/decode ແຍກອອກເປັນ combinator ເອກະສານ, struct, tuple ແລະ enum payload ທັງໝົດ mapping ເປັນ position array, ພ້ອມຮ່າງກັບ bundler ສຳລັບ tree-shake ຕາມຕ້ອງການ.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generate static JS encode/decode module ອີງຕາມ numeric type description, ແລະ ການ output ໂດຍ batch ຜ່ານ command line `icode2js`.
- ລາຍການ type ທັງໝົດ, error codes ແລະ ຄຳອະທິບາຍ code generation ເບິ່ງ [icode.js documentation](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## ການກວດສອບ struct ແລະ ຄວາມສົມດຸນ

ໂຄງສ້າງຈັດລຳດັບຊ່ອງສະໜາມຕາມຕຳແໜ່ງ. ຄຸ້ມຄອງລຳດັບ, ແບບ, ແລະ ວິທີກໍ່ກຳລັງຂອງຊ່ອງສະໜາມທີ່ກໍ່ກຳລັງແລ້ວໃຫ້ຄົງທີ່, ຫຼັງຈາກເພີ່ມຊ່ອງສະໜາມທີ່ມີຄ່າດຳລະບາດລົງທີ່ຫຼັງ ແລ້ວຈຶ່ງອ່ານໄດ້ຊ້າຍວັນທີ. ກົດໝາຍນີ້ນັບທັງໂຄງສ້າງຊາຍ ແລະ ໂຄງສ້າງໃນຮຽກດ້ວຍ.

- ເມື່ອໂຄງສ້າງໃໝ່ອ່ານຂໍ້ມູນເກົ່າ, ໃຫ້ແຜ່ຄ່າດຳລະບາດໃຫ້ຫຼັງທີ່ຂາດພໍດີ. ຖ້າລາດັບທີ່ເປັນຜູ້ປະກາດຢູ່ແລ້ວຖືກຕັດ, ຈະກັບຄືນຂໍ້ຜິດພາດ.
- ເມື່ອໂຄງສ້າງເກົ່າອ່ານຂໍ້ມູນໃໝ່ ຈະຫັກບ້ານຫຼັງທີ່ບໍ່ຮູ້, ເມື່ອກໍ່ກຳລັງໃໝ່ ຈະຖອນຫຼັງເຫຼົ່ານີ້ອອກ. ຖ້າຕ້ອງການຄຸ້ມຄອງຊ່ອງສະໜາມຂະຫຍາຍ, ຕ້ອງໃຫ້ໂປຣແກຣມທີ່ຮູ້ໂຄງສ້າງທັງໝົດຂຽມກັບ.
- ການປ່ຽນຕຳແໜ່ງຊ່ອງສະໜາມແບບດຽວກັນ ອາດປ່ຽນຄວາມໝາຍໄດ້ໂດຍບໍ່ມີສັນຍານ. ຕູບແບບປົກກະຕິ ແລະ ຄອນເທນຂອງອູມ ບໍ່ມີວົງເຂດໂຄງສ້າງແຍກ, ເມື່ອຕ້ອງການຂະຫຍາຍ ສາມາດໃຊ້ໂຄງສ້າງໝູນ. ອູມຫຼາຍແປະເພດ ເພີ່ມແປະເພດທີ່ມີໂຄງສ້າງລົງທີ່ຫຼັງ ແລະ ເວລຂອງແປະເພດໃໝ່ເປັນສູນ, ວັນທີເກົ່າ ແລະ ໃໝ່ ສາມາດອ່ານໄດ້ທັງສອງທາງ; ແຕ່ອູມແປະເພດດຽວ ຂະຫຍາຍເປັນອູມຫຼາຍແປະເພດ ຈະປ່ຽນຮູບແບບລາດັບແລກ, ບໍ່ລວມຢູ່ນີ້.
- ຄຸ້ມຄອງຄວາມເປັນເອກະພາບຂອງກີ້ຮຽກ. ຖ້າຫຼັງຈາກອ່ານ ກີ້ທີ່ແຕກຕ່າງກັນຫຼາຍໃສ່ເປັນຄ່າດຽວກັນ, `BTreeMap` ແລະ `BTreeSet` ຈະກັບຄືນ `Error::DuplicateKey`.

ຄຳອະທິບາຍ config attributes:

- `#[icode(default)]` (field): ສະແດງ field ໃໝ່ທ້າຍ struct, ເວລາບໍ່ມີ ຈະ call `Default::default()`; field ທີ່ບໍ່ skip ທີ່ຢູ່ຫຼັງ attribute ນີ້ ກໍຕ້ອງແຈ້ງ `default` ຫຼື `skip`.
- `#[icode(default)]` (struct): ສຳລັບ field ທີ່ບໍ່ໄດ້ configure ແຍກ ແລະ ບໍ່ skip ໃນ struct ທີ່ກຳລັງເຮັດ ຈະໃຊ້ `Default::default()` ພ້ອມກັນ, type ຂອງ field ຕ້ອງ implement `Default`.
- `#[icode(default = ອະບຸດຕາ)]`: ວາງອະບຸດຕາສ້າງຕົ້ນສຳລັບຊ່ອງສະໜາມທີ່ຂາດ, ຍິ່ງຊຸກໃຊ້ໄດ້ກັບແບບທີ່ບໍ່ໄດ້ປະຕິບັດ `Default` ຫຼື ກໍລະນີທີ່ຕ້ອງການຄ່າດຳລະບາດທີ່ບໍ່ແມ່ນສູນ. ໃນອະບຸດຕາ `Self` ຈະຊີ້ໄປໂຄງສ້າງ ຫຼື ອູມເດີມ, `return` ກັບຄ່າເລີ່ມຂອງຊ່ອງສະໜາມນັ້ນພໍດີ.
- `#[icode(skip)]`: ຍ້ອງຂໍ field ນີ້ໃນ encode/decode, ເວລາ decode ຈະ fill ດ້ວຍ `Default::default()`, ຫຼື ເຊື່ອມກັບ `#[icode(skip, default = expression)]` ເພື່ອກຳນົດ initial ຂໍ້ມູນ.
- `#[icode(crate = path)]`: ກຳນົດ macro expand path ເວລາ ການ re-export `icode` ຜ່ານ wrapper crate.

ເມື່ອຊ່ອງສະໜາມຊາຍທັງໝົດຂາດ, ສ້າງວັດຖຸຕາມກົດໝາຍສ້າງຕົ້ນຂອງຊ່ອງສະໜາມພາຍນອກ. ຕາມອາທິຖານ, ໃຊ້ `EndpointV2` ເປັນຕົວຢ່າງ, ເມື່ອອ່ານ Endpoint ເກົ່າທີ່ມີຢູ່ແລ້ວ ຖ້າຂາດ `port` ຈະໄດ້ `8080`. ຖ້າ Endpoint ທັງໝົດຂາດ ແລະ ພາຍນອກໃຊ້ `#[icode(default)]`, `EndpointV2::default()` ທີ່ຮຽກຮູ້ ຈະຕັ້ງຜັງເປັນ `0`.

## ຟຣເມ

ຄ່າຮຽກແຕ່ລະຄ່າ ຖືກກໍ່ກຳລັງເປັນຟຣເມ, ບັນທຶກຂໍ້ມູນລາດັບ, ຂໍ້ມູນເຄື່ອນໄຫວໂຄງສ້າງຕາມລຽບຕໍ່, ຄວາມຍາວລວມຂອງຂໍ້ມູນເຄື່ອນໄຫວ ຂຽມກ້ອນຂໍ້ມູນກໍ່ຕໍ່. ຄ່າເລກຂໍ້ມູນເຄື່ອນໄຫວ ແລະ ເວລຂໍ້ຜິດພາດຂອງລາດັບກໍ່ກຳລັງ ທັງສອງໃຊ້ LEB128 ບໍ່ມີຄວາມຍາວສັ້ນສຸດ.

ເມື່ອບໍ່ມີໂນດໂຄງສ້າງ, ຫຼັງຟຣເມຍັງຂຽມ `0` ອີກ. ເຊັ່ນ `()` ກໍ່ກຳລັງເປັນ `[0]`, `7u8` ກໍ່ກຳລັງເປັນ `[7, 0]`. ເຖິງແມ່ນວ່າແປະເພດອູມໃໝ່ ໂຕ້ສະໜາມໂຄງສ້າງ ແຕ່ບໍ່ໄດ້ໃຊ້ຢູ່ຟຣເມນີ້, ຮູບແບບຟຣເມຂອງແປະເພດເກົ່າກໍ່ຄົງທີ່.

ກຸ່ມລາດັບໂຄງສ້າງ ວາງໂນດພຽງເມື່ອປະໂຫຍດໄດ້ຫຼາຍກວ່າສູນ, ຮຽກກວງ, `Option::None` ແລະ ແປະເພດອູມເວລສູນ ບໍ່ເກີດຄອນເທນ ແລະ ບໍ່ຂຽມໂນດ. ໂນດຂຽມຄວາມຍາວຫຍໍ້ `(ເວລຊ່ອງສະໜາມ << 2) | (ມີຄອນເທນ << 1) | ມີຫົວສ່ວນ` ກ່ອນ, ຫຼັງຈາກນັ້ນຂຽມພຽງເບົ່ງຄະນິດທີ່ແປກຂອງກ້ອນຂໍ້ມູນຄອນເທນ ແລະ ຄະນິດທີ່ແປກຂອງກ້ອນຂໍ້ມູນຂໍ້ມູນເຄື່ອນໄຫວຫົວສ່ວນ ທີ່ຕົວໜັບປະກາດເປັນ 1 ເທົ່ານັ້ນ. ເວລຊ່ອງສະໜາມລອກ `skip`, ລວມຊ່ອງສະໜາມກ້ອນຂໍ້ມູນສູນ; ຄວາມຍາວຫົວສ່ວນບໍ່ລວມໂນດປັດຈຸບັນ.

ໃຫ້ເວລຂຽມຊ່ອງສະໜາມເປັນ `w`, ເວລອ່ານຊ່ອງສະໜາມເປັນ `r`, ຄວາມຍາວເສັ້ນຫຼັກທີ່ຕ້ອງການເປັນ `p`.

- ເມື່ອ `w < p` ຈະປະຕິເສດປີກຳລັງ.
- ຖ້າບໍ່, ອ່ານ `min(w, r)` ລາດັບທຳອິດ. ໂນດຊາຍແຕ່ລະໂນດ ແຈ້ງໃຊ້ກົດໝາຍນີ້ແຍກ.
- ເມື່ອ `w <= r`, ຄອນເທນ ແລະ ຂໍ້ມູນເຄື່ອນໄຫວຫົວສ່ວນໃນໂນດນີ້ ຕ້ອງສິ້ນສະຫຼຸບພໍດີ, ລາດັບທີ່ເຫຼືອ `r - w` ໃຊ້ຄ່າດຳລະບາດ.
- ເມື່ອ `w > r`, ຫັກບ້ານຫຼັງທີ່ບໍ່ຮູ້ຕາມວົງເຂດໂນດ, ບໍ່ປີກຳລັງຄອນເທນພາຍໃນຂອງລາດັບທີ່ບໍ່ຮູ້.

ສາມາດຊອບວ່າກົດໝາຍນີ້ ດ້ວຍຄວາມສູງຕັກສ້າງ. ໂນດປີກກຳກັບວ່າມີເສັ້ນຫຼັກທົ່ວ ດ້ວຍເວລຊ່ອງສະໜາມ, ເຖິງແມ່ນວ່າລາດັບໃຊ້ກ້ອນຂໍ້ມູນສູນກໍ່ປະກາດໄດ້ວ່າມີ ຫຼື ບໍ່ມີ. ໂນດທາງໃສ ຫຼັງອ່ານເດີມຂອງໂນດລູກແລ້ວ, ຕັດກ້ອນຂໍ້ມູນຫົວສ່ວນຕາມຄວາມຍາວສອງຄ່າກ່ອນ, ຫຼັງຈາກນັ້ນປີກຳລັງແບບຮຽກຮູ້ໃນກ້ອນຂໍ້ມູນຕັດ. ດັ່ງນັ້ນ ບໍ່ວ່າໂນດລູກຕື່ມ ຫຼື ຫັກບ້ານລາດັບຫຼັງເທື່ອໃດ, ໂນດທາງໃສກໍ່ອ່ານລາດັບແມ່ຍາດຕໍ່ໄປຈາກຈຸດສິ້ນສຸດຂອງຫົວສ່ວນ. ໂນດແຕ່ລະໂນດທີ່ຖ່າຍແທນອ່ານພຽງຄັ້ງດຽວ, ເວລາທີ່ຫັກບ້ານຫົວສ່ວນທີ່ບໍ່ຮູ້ບໍ່ກ່ຽວຂ້ອງກັບຂະໜາດຂອງຫົວສ່ວນ.

ປະໂຫຍກນີ້ ຕ້ອງການໃຫ້ຟຣເມນຳເຂົ້າຖືກຕ້ອງ, ແລະ ສອງຟ້າງຕົກລົງກົດໝາຍເສັ້ນຫຼັກທົ່ວ. ຟຣເມບໍ່ມີຊື່ ແລະ ແບບຂອງຊ່ອງສະໜາມ, ບໍ່ສາມາດແຈ້ງໃຈຮູ້ຈັກລາດັບຄວາມກວ້າງດຽວກັນແກ້ໄຂໄດ້ດ້ວຍຕົນເອງ, ແລະ ບໍ່ສາມາດຊອບຄວາມໝາຍພາຍໃນຂອງລາດັບຫຼັງທີ່ບໍ່ຮູ້.

## ລາດັບຊອບ

- ລາດັບກໍ່ກຳລັງແບບບິດ ຄ່າຕ່າງແຕ່ລະຄ່າ ຕ້ອງປະຕິບັດ `base + delta <= 255`, ບິດສູງທີ່ບໍ່ໄດ້ໃຊ້ໃນກ້ອນຂໍ້ມູນສຸດທ້າຍ ຕ້ອງເປັນສູນ. ຕົວປີກຳລັງສາມາດໃຊ້ຄວາມກວ້າງບິດຮຽກຮູ້ວ່າລາດັບທັງໝົດບໍ່ຕະກອນກ່ອນ, ຖ້າບໍ່ ຊອບຄ່າລະອຽດແຕ່ລະຄ່າ.
- `PFOR` ໃຊ້ເມກຊະໝໍ່ວົງ. ໃຫ້ `d = (value - base) mod 256`. ເມື່ອ `d < 15`, ເຄິ່ງກ້ອນຂໍ້ມູນຕ້ອງຂຽມ `d` ໂດຍກົງ. ຄ່າອື່ນຂຽມຕົວໜັບ `15`, ກ້ອນຂໍ້ມູນຕັ້ງແຕ່ລຽງຮາບແໜ່ງໃນແຕ່ງຂໍ້ມູນກາງ. ຕົວໜັບ ແລະ ຂໍ້ມູນໃນແຕ່ງ ຕ້ອງຕົກລົງກັນ 1:1.
- ລາດັບຄວາມຍາວໃຊ້ `255` ຕົວໜັບ ຄວາມຍາວທີ່ບັນທຶກໃນລາດັບຊ່ວຍ. ຊອບວ່າຄ່າຊ່ວຍແຕ່ລະຄ່າ ຢູ່ນ້ອຍສຸດ `255` ກ່ອນ, ຫຼັງຈາກນັ້ນຊອບວົງເຂດສູງສຸດຂອງຄວາມຍາວລວມ.
- ວັດທະນະທຳສາກລິດຕະ ຊອບວ່າຄວາມຖືກຕ້ອງ UTF-8 ຂອງຂໍ້ມູນແຕ່ລະຂໍ້ມູນກ່ອນ, ສຸດທ້າຍຊອບສັນຍານເຊັນ. ຂໍ້ມູນທີ່ເຮັຊດຽວກັນ ຈະປຽບທຽບກ້ອນຂໍ້ມູນຕໍ່ກ້ອນຂໍ້ມູນ. ເກນໃໝ່ ເລີ່ມຈາກ `0` ເພີ່ມຕາມລຳດັບທີ່ເກີດຂຶ້ນທຳອິດ, ເກນທີ່ເບິ່ງເຫັນແລ້ວສາມາດຮ້ອນໃໝ່. ເມື່ອປີກຳລັງ ລາຍຕໍ່ລາຍ ຊອບເກນກ່ອນ, ລວມກ້ອນຂໍ້ມູນຂອງລາຍນັ້ນ ແລະ ຊອບວົງເຂດສູງສຸດ, ສຸດທ້າຍຊອບວ່າຂໍ້ມູນທັງໝົດໄດ້ໃຊ້ແລ້ວ.
- ຕົວກໍ່ກຳລັງສາມາດເລືອກວິທີຫຍໍ້ ດ້ວຍການເກັບຂໍ້ມູນ. ຕົວປີກຳລັງແກ້ໄຂຄວາມຖືກຕ້ອງ ດ້ວຍຂໍ້ມູນສົມບູນ ຫຼື ວົງເຂດທີ່ຮຽກຮູ້ໄດ້.

## ວົງເຂດປີກຳລັງ

`decode` ແລະ `Buffer::decode` ໂດຍດຳລະບາດຈຳກັດການຫວ່າງຕາມລາດັບ, ຄ່າດຳລະບາດເປັນ `DEFAULT_LIMIT` (`2^24`). ຮຽກຄິດໄລ່ຕາມປະໂຫຍດທັງໝົດໃນລາດັບດຽວກັນ, ເອີເຣເຢຫຼ່າງຄວາມຍາວຄົງທີ່ ຄິດໄລ່ຕາມປະໂຫຍດຫຼັງຫວ່າງ, ສາກລິດຕະ ຄິດໄລ່ຕາມກ້ອນຂໍ້ມູນ UTF-8 ທັງໝົດຫຼັງຫວ່າງ. ອັດຕາສ່ວນຫຍໍ້ບໍ່ມີຜົນຕໍ່ວົງເຂດ.

`decode_with_limit(raw, max_len)` ແລະ `Buffer::decode_with_limit(raw, max_len)` ປັບປຸງພຽງແຕ່ຄັ້ງນີ້. ປະກົດການ 64 ບິດ ສາມາດຫຼັງ `0..=2^30-1`, ປະກົດການ 32 ບິດ ສູງສຸດເປັນ `2^27-1`, ຖ້າຜ່າງຈາກວົງເຂດ ກັບຄືນ `Error::Len`. ເມື່ອກໍ່ກຳລັງ ບໍ່ໃຊ້ວົງເຂດດຳລະບາດຂອງການປີກຳລັງ. ເມື່ອປະມວນຂໍ້ມູນຫຼາຍ, ຕ້ອງຕັ້ງວົງເຂດພໍພຽງໃນຟ້າງອ່ານ ຫຼື ກໍ່ກຳລັງແບບຮຽກ. ວົງເຂດ ຈຳກັດພຽງລາດັບທີ່ປີກຳລັງແທ້ໃນຟຣເມ. ຄ່າດຳລະບາດຂອງຊ່ອງສະໜາມທີ່ຂາດ ແມ່ນສ້າງໂດຍຄອດພາຍໃນ, ຜູ້ເກັບໂຈດຕ້ອງຄວບຄຸມຄ່າໃຊ້ຈ່າຍ ແລະ ການໃຊ້ແມ່ນຈອມລວມຂອງຜົນດຽວ.

## ການອອກແບບ core

- ແນ່ນອນ little-endian: integer ແລະ floating-point ທັງໝົດ encode ດ້ວຍ fixed little-endian ແລະ bit width layout, byte stream ທີ່ຜະລິດບໍ່ກ່ຽວຂ້ອງກັບ platform byte-order ແລະ pointer width.
- Columnar storage ແລະ byte plane ແຍກ: field ຊື່ດຽວກັນ cluster ປະກອບກັນ, integer (ຫຼັງ frame baseline subtraction) ແລະ floating-point ແຍກຂໍ້ມູນຕາມ effective byte plane, ບັນເທີນ local correlation ສຳລັບ `zlib` ແລະ `zstd`.
- Adaptive column encoding: byte plane ເລືອກ constant, bit-width packing, `PFOR` exception patch ຫຼື raw channel ອີງຕາມ value distribution; string column ເປັນ constant, tiered dictionary ແລະ raw slice channel ອີງຕາມ cardinality.
- Vector primitive isolation: architecture-related vector implementation ເຄີນໄປໃນ internal unified core trait, little-endian architecture ເລືອກ SIMD path, ອື່ນໆ architecture ແລະ tail length ຈະກັບຄືນສູ່ scalar implementation.
- ການຊອບຄວາມຄົບຖ້ວນ: ຊອບຫຼັງຟຣເມ, LEB128 ສາມາດໄດ້, ຕົວໜັບບໍ່ແມ່ນສູນຂອງໂນດຕາມການທຽບ 1:1, ວົງເຂດລາດັບ, ບິດຄວາມສູນທີ່ບໍ່ໄດ້ໃຊ້ຢູ່ຫຼັງລາດັບຫຍໍ້, ຄ່າແປຜົນອູມ ແລະ ຄວາມຖືກຕ້ອງ UTF-8, ທັງໝົດຕາມກົດໝາຍໄດ້ແຈ້ງ.

## ລາຍການການວັດແທກປະສິດທິພາບ

${ ./bench/detail.md }
