# icode

Rust ಮತ್ತು JavaScript ಗೆ ಕಾಲಮ್ ಆಧಾರಿತ ದ್ವಿ-ಸ್ಥಿತಿ ಅನುಕ್ರಮೀಕರಣ ಪುಸ್ತಕಾಲಯ.

Rust ಪಾರ್ಶ್ವದಲ್ಲಿ `serde` ಅವಲಂಬನೆ ಅಗತ್ಯವಿಲ್ಲ; `icode::Encode` ಮತ್ತು `icode::Decode` ಡೀರ್ವ್ ಮೂಲಕ ಎನ್ಕೋಡ್/ಡಿಕೋಡ್ ಅನ್ನು ಕಾರ್ಯಗತಗೊಳಿಸಲಾಗುತ್ತದೆ; JavaScript ಪಾರ್ಶ್ವದಲ್ಲಿ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ಎನ್ಕೋಡ್/ಡಿಕೋಡ್ ಮತ್ತು ಸ್ಥಿರ ಕೋಡ್ ಉತ್ಪಾದನೆಯನ್ನು ಒದಗಿಸುತ್ತದೆ, Rust ಪಾರ್ಶ್ವದ ವೈರ್ ಫಾರ್ಮಾಟ್‌ನೊಂದಿಗೆ ಸಮರ್ಪಕ.

ಉತ್ಪನ್ನಗಳು ನಿರ್ಧಾರಾತ್ಮಕ ಲಿಟಲ್-ಎಂಡಿಯನ್ ಎನ್ಕೋಡಿಂಗ್ ಫಾರ್ಮಾಟ್ ಅನ್ನು ಬಳಸುತ್ತವೆ; ವಿಭಿನ್ನ ಆರ್ಕಿಟೆಕ್ಚರ್‌ಗಳು ಮತ್ತು ಬೈಟ್-ಓರ್ಡರ್ ಯಂತ್ರಗಳು ಒಂದೇ ಬೈಟ್ ಸ್ಟ್ರೀಮ್ ಉತ್ಪಾದಿಸುತ್ತವೆ.

ಅದೇ ಫ್ರೇಮ್ ಫಾರ್ಮ್ಯಾಟ್‌ನಲ್ಲಿ, strukt ಅಂತ್ಯಕ್ಕೆ ಡೀಫಾಲ್ಟ್ ಮೌಲ್ಯ ಹೊಂದಿರುವ ಫೀಲ್ಡ್‌ಗಳನ್ನು ಸೇರಿಸಿದ ನಂತರ, ಹಳೆಯ strukt ಮತ್ತು ಹೊಸ strukt ಪರಸ್ಪರ ಓದಬಹುದು. Rust ನಲ್ಲಿ `&str` ಮೂಲಕ ಐನ್‌ಪುಟ್‌ನಲ್ಲಿರುವ ಸ್ಟ್ರಿಂಗ್‌ಗಳನ್ನು borrow ಮಾಡಬಹುದು.

ಹಳೆಯ ಫ್ರೇಮ್ ಫಾರ್ಮ್ಯಾಟ್‌ನಿಂದ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡುವಾಗ, ಮೊದಲು ಹಳೆಯ decoder ಬಳಸಿ ಇರುವ ಡೇಟಾವನ್ನು ಓದಿ, ನಂತರ ಹೊಸ encoder ಮೂಲಕ ಮರು-encoding ಮಾಡಿ. Rust ಮತ್ತು JavaScript ಎರಡೂ ಕಡೆಯನ್ನು ಒಗ್ಗೂಡಿ ನವೀಕರಿಸಿ. ಹಳೆಯ ಮತ್ತು ಹೊಸ ಫಾರ್ಮ್ಯಾಟ್‌ಗಳು ಒಟ್ಟಿಗೆ ಇರುವಾಗ, decoder ಆಯ್ಕೆಗೆ ಹೊರಗಿನ version tag ಬಳಸಬೇಕು; ಕೊನೆಯ ಬೈಟ್ ಮೂಲಕ ಮಾತ್ರ ಫಾರ್ಮ್ಯಾಟ್ ನಿರ್ಧರಿಸಲು ಸಾಧ್ಯವಿಲ್ಲ.

## ಕಾರ್ಯಕ್ಷಮತೆ ಮೌಲ್ಯಮಾಪನ

${ ./bench.md }

## ಬಳಕೆ

### Rust

ಪೂರ್ಣವಾಗಿ ಕಾರ್ಯನಿರ್ವಹಿಸುವ ಕೋಡ್‌ಗಾಗಿ [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) ನೋಡಿ.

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

// Default ಅನ್ನು ಅನುಷ್ಠಾನಿಸದಿರುವ ಪ್ರಕಾರಗಳಿಗೆ, ಡಿಕೋಡಿಂಗ್‌ನಲ್ಲಿ ಕೊರತೆ ಇದ್ದಾಗ `#[icode(default = ...)]` ಮೂಲಕ ಪ್ರಾರಂಭಿಸಲಾಗುತ್ತದೆ.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// ಮೂಲ ಕ್ಷೇತ್ರ ಕ್ರಮ ಮತ್ತು ಪ್ರಕಾರ ಬದಲಾಗದಂತೆ, ಸ್ಟ್ರಕ್ಚರ್ ಅಂತ್ಯದಲ್ಲಿ ಮಾತ್ರ ಹೊಸ ಕ್ಷೇತ್ರಗಳನ್ನು ಸೇರಿಸಲಾಗುತ್ತದೆ.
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

// ಕಂಟೇನರ್ ಮಟ್ಟದ `#[icode(default)]` ಅಪವ್ಯಾಹಿತವಾಗಿ ನಿರ್ದಿಷ್ಟಪಡಿಸದ ಕ್ಷೇತ್ರಗಳಿಗೆ ಡೀಫಾಲ್ಟ್‌ನಲ್ಲಿ Default::default() ಅನ್ನು ಬಳಸುತ್ತದೆ.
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
  // 1. ಸ್ಟ್ರಕ್ಚರ್ ಮತ್ತು ಇನ್ಮನ್ ಸ್ಥೂಲ ಎನ್ಕೋಡ್/ಡಿಕೋಡ್, `icode::Encode` ಮತ್ತು `icode::Decode` ಡೀರ್ವ್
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

  // 2. Buffer ಪುನರ್ಬಳಕೆ, ಕರೆಗಳ ನಡುವೆ ಹೀಪ ಆಲೋಕೇಶನ್‌ಗಳನ್ನು ಕಡಿಮೆ ಮಾಡುತ್ತದೆ
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. ಶೂನ್ಯ-ಕಾಪಿ ಟೇಕ್-ಬೈ-ರೆಫರೆನ್ಸ್ ಡಿಕೋಡ್ `&'a str` ಕ್ಷೇತ್ರಗಳು
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. ಸ್ಟ್ರಕ್ಚರ್ ಅಂತ್ಯದ ಕ್ಷೇತ್ರಗಳ ಬೆಳವಣಿಗೆಗೆ ದ್ವಿ-ದಿಕ್ಕಿನ ಸಮರ್ಪಕತೆ (ನೇಸ್ಟೆಡ್ ಸ್ಟ್ರಕ್ಚರ್‌ಗಳ ಸೇರಿ)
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

ಇಂಟರ್ಫೇಸ್ ಮತ್ತು ಡೀರ್ವ್ ಫೀಚರ್ ವಿವರಣೆ:

- `encode` / `decode`: ಏಕ-ಅನುಕ್ರಮೀಕರಣ ಮತ್ತು ಪ್ರತಿ-ಅನುಕ್ರಮೀಕರಣ ಪ್ರವೇಶ ಬಿಂದು.
- `Buffer`: ಒಳಗಿನ ಕಾಲಮ್ ಬಫರ್‌ಗಳು ಮತ್ತು ಎನ್ಕೋಡರ್ ಸ್ಥಿತಿಯನ್ನು ಪುನರ್ಬಳಕೆ, ಮರುಮೆಮರಿ ಆಲೋಕೇಶನ್ ತಡೆಗಟ್ಟುತ್ತದೆ.
- `Encode` / `Decode<'a>` / `DecodeOwned`: ಡೀರ್ವ್ ಮ್ಯಾಕ್ರೋ ಉತ್ಪಾದಿತ ಎನ್ಕೋಡ್/ಡಿಕೋಡ್ trait ಬೆಂಬಲಿಸುತ್ತದೆ; ಡೀಫಾಲ್ಟ್ `derive` ಫೀಚರ್ ಅನ್ನು ನಿಷ್ಕ್ರಿಯಗೊಳಿಸಿದಾಗ ಪ್ರಮುಖ ಇಂಟರ್ಫೇಸ್ ಮತ್ತು ಕೈಯಾರೆ ಅನುಷ್ಠಾನ ಮಾತ್ರ ಸಂಪಿಲಾಯಿತವಾಗುತ್ತದೆ.
- `#[derive(icode::Encode, icode::Decode)]`: ನಾಮಕರಣ ಸ್ಟ್ರಕ್ಚರ್, ಟ್ಯೂಪಲ್ ಸ್ಟ್ರಕ್ಚರ್, ಯೂನಿಟ್ ಸ್ಟ್ರಕ್ಚರ್ ಮತ್ತು ಇನ್ಮನ್ ಬೆಂಬಲಿಸುತ್ತದೆ; ಟೇಕ್-ಬೈ-ರೆಫರೆನ್ಸ್ ಲೈಫ್‌ಟೈಮ್ ಪಾರಾಮೀಟರ್‌ಗಳೊಂದಿಗೆ ಬೆಂಬಲಿತ.

### JavaScript

JavaScript ಪಾರ್ಶ್ವದಲ್ಲಿ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ಮೂಲಕ ಎನ್ಕೋಡ್/ಡಿಕೋಡ್ ಒದಗಿಸಲಾಗುತ್ತದೆ; ಸಂಪೂರ್ಣ ಉದಾಹರಣೆ [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) ನೋಡಿ.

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

// 1. ಕಂಪೋಸಿಟರ್ ಬಳಸಿ ನೇರ ಕಾಲಮ್ ಎನ್ಕೋಡಿಂಗ್ ಮತ್ತು ಡಿಕೋಡಿಂಗ್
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

// 2. ಸ್ಟ್ರಕ್ಚರ್ ಅಂತ್ಯದ ಕ್ಷೇತ್ರಗಳ ಬೆಳವಣಿಗೆಗೆ ದ್ವಿ-ದಿಕ್ಕಿನ ಸಮರ್ಪಕತೆ
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. ವಿರಳ ಅರೇ ಎನ್ಯುಮರೇಶನ್ (ರಂಧ್ರಗಳು ಪೇಲೋಡ್ ಇಲ್ಲದ ರೂಪಾಂತರಗಳನ್ನು ಸೂಚಿಸುತ್ತವೆ)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. ಸಂಖ್ಯಾತ್ಮಕ ವಿವರಣೆಯ ಆಧಾರದ ಮೇಲೆ ಬೇಡಿಕೆಯ ಮೇರೆಗೆ ಆಮದು ಮಾಡಿಕೊಳ್ಳುವ JS ಎನ್ಕೋಡ್/ಡೀಕೋಡ್ ಮಾಡ್ಯೂಲ್ಗಳನ್ನು ರಚಿಸಿ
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

JavaScript ಮಾಡ್ಯೂಲ್ ವಿವರಣೆ：

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`：ಎನ್ಕೋಡಿಂಗ್/ಡೀಕೋಡಿಂಗ್ ಅನ್ನು ಸ್ವತಂತ್ರ ಕಾಂಬಿನೇಟರ್ಗಳಾಗಿ ಬೇರ್ಪಡಿಸಲಾಗಿದೆ; struct, tuple ಮತ್ತು enum payload ಗಳನ್ನು ಸ್ಥಾನಾಧಾರಿತ ಅರೇಗಳಿಗೆ ಮ್ಯಾಪ್ ಮಾಡಲಾಗುತ್ತದೆ, ಮತ್ತು ಬಂಡ್ಲರ್ಗಳೊಂದಿಗೆ ಬೇಡಿಕೆಯ ಮೇರೆಗೆ tree-shaking ಆಪ್ಟಿಮೈಜೇಶನ್ ಸಾಧ್ಯವಾಗುತ್ತದೆ.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`：ಸಂಖ್ಯಾತ್ಮಕ ಪ್ರಕಾರ ವಿವರಣೆಯಿಂದ ಸ್ಥಿರ JS ಎನ್ಕೋಡ್/ಡೀಕೋಡ್ ಮಾಡ್ಯೂಲ್ಗಳನ್ನು ರಚಿಸಲಾಗುತ್ತದೆ, ಮತ್ತು `icode2js` ಕಮಾಂಡ್ ಲೈನ್ ಮೂಲಕ ಬ್ಯಾಚ್ ಆಗಿ ಔಟ್ಪುಟ್ ಮಾಡಲಾಗುತ್ತದೆ.
- ಸಂಪೂರ್ಣ ಪ್ರಕಾರಗಳ ಪಟ್ಟಿ, ದೋಷ ಸಂಕೇತಗಳು ಮತ್ತು ಕೋಡ್ ಜನರೇಶನ್ ವಿವರಣೆಗಾಗಿ [icode.js ಡಾಕ್ಯುಮೆಂಟ್](https://atomgit.com/i18n-site/rs/tree/main/icode.js) ನೋಡಿ.

## ರಚನೆ ವಿಕಾಸ ಮತ್ತು ಹೊಂದಾಣಿಕೆ

strukt ತನ್ನ ಫೀಲ್ಡ್‌ಗಳನ್ನು position ಆಧಾರದ ಮೇಲೆ match ಮಾಡುತ್ತದೆ. encoding ಆದ ಫೀಲ್ಡ್‌ಗಳ ಕ್ರಮ, type, encoding ಬದಲಿಸದೆ, ಅಂತ್ಯಕ್ಕೆ ಡೀಫಾಲ್ಟ್ ಮೌಲ್ಯ ಹೊಂದಿರುವ ಫೀಲ್ಡ್‌ಗಳನ್ನು ಸೇರಿಸಿದರೆ version-ಗಳ ನಡುವೆ ಓದಬಹುದು. ಈ ನಿಯಮವು nested strukt ಗಳಿಗೆ ಮತ್ತು collection ಗಳಲ್ಲಿರುವ strukt ಗಳಿಗೆ ಕೂಡ ಅನ್ವಯಿಸುತ್ತದೆ.

- ಹೊಸ strukt ಹಳೆಯ ಡೇಟಾವನ್ನು ಓದುವಾಗ, ಕೊರೆಯಿರುವ ಕೊನೆಯ column ಗಳಿಗೆ ಮಾತ್ರ ಡೀಫಾಲ್ಟ್ ಮೌಲ್ಯಗಳನ್ನು ತುಂಬುತ್ತದೆ. ಸೂಚಿಸಲಾದ column truncation ಆದರೆ error ಒದಗಿಸುತ್ತದೆ.
- ಹಳೆಯ strukt ಹೊಸ ಡೇಟಾವನ್ನು ಓದಿದರೆ ಅಜ್ಞಾತ ಕೊನೆಯ column ಗಳನ್ನು skip ಮಾಡುತ್ತದೆ; ಮರು-encoding ಮಾಡಿದಾಗ ಆ column ಗಳನ್ನು ತಿರಸ್ಕರಿಸುತ್ತದೆ. extension field ಗಳನ್ನು ಇರಿಸಿಕೊಳ್ಳಬೇಕಾದರೆ, ಸಂಪೂರ್ಣ strukt ಗುರುತಿಸುವ program ಕೊನೆಯಿಂದ ಬರೆಯಬೇಕು.
- ಇದೇ type ಗಳ ಫೀಲ್ಡ್‌ಗಳ ಕ್ರಮ ಬದಲಿಸಿದರೆ ಅರ್ಥ silent ಆಗಿ ಬದಲಾಗಬಹುದು. ಸಾಮಾನ್ಯ tuple ಮತ್ತು enum payload ಗಳಲ್ಲಿ ಸ್ವತಂತ್ರ strukt boundary ಇಲ್ಲ; extension ಬೇಕಾದರೆ strukt wrapper ಬಳಸಬಹುದು. multi-variant enum ನ ಅಂತ್ಯಕ್ಕೆ struct-containing variant ಸೇರಿಸಿ, ಹೊಸ variant count zero ಆಗಿರುವಾಗ, ಹಳೆಯ ಮತ್ತು ಹೊಸ version ಪರಸ್ಪರ ಓದಬಹುದು; single-variant enum ಅನ್ನು multi-variant enum ಆಗಿ ವಿಸ್ತರಿಸಿದರೆ tag column layout ಬದಲಾಗುತ್ತದೆ, ಇದು ಇಲ್ಲಿ ಸೇರಿಸದಂತೆ.
- collection key ಗಳ one-ness ಕಾಪಾಡಿಕೊಳ್ಳಿ. ಓದಿದ ನಂತರ ವಿಭಿನ್ನ key ಗಳು ಒಂದೇ ಮೌಲ್ಯಕ್ಕೆ ಸೇರಿದರೆ, `BTreeMap` ಮತ್ತು `BTreeSet` `Error::DuplicateKey` ಒದಗಿಸುತ್ತವೆ.

ಕಾನ್ಫಿಗರೇಶನ್ ಗುಣಲಕ್ಷಣಗಳ ವಿವರಣೆ：

- `#[icode(default)]`（ಫೀಲ್ಡ್）: ಸ್ಟ್ರಕ್ಟರ್‌ನ ತುದಿಯಲ್ಲಿ ಹೆಚ್ಚಿಸಲಾದ ಹೊಸ ಫೀಲ್ಡ್‌ಗಳನ್ನು ಗುರುತಿಸುತ್ತದೆ; ಕಳೆದಾಗ `Default::default()` ಅನ್ನು ಘೋಷಿಸಲಾಗುತ್ತದೆ; ಈ ಗುಣಲಕ್ಷಣದ ನಂತರದ skip ಮಾಡದ ಫೀಲ್ಡ್‌ಗಳಿಗೂ `default` ಅಥವಾ `skip` ಗುರುತಿಸಲೇಬೇಕು.
- `#[icode(default)]`（ಸ್ಟ್ರಕ್ಟರ್）: ಪ್ರಸ್ತುತ ಸ್ಟ್ರಕ್ಟರ್‌ನಲ್ಲಿ ಪ್ರತ್ಯೇಕವಾಗಿ ಸಂರಚಿಸಲಾಗಿಲ್ಲದ ಮತ್ತು skip ಮಾಡದ ಫೀಲ್ಡ್‌ಗಳಿಗೆ `Default::default()` ಅನ್ನು ಏಕರೂಪವಾಗಿ ಅನ್ವಯಿಸುತ್ತದೆ; ಫೀಲ್ಡ್ ಪ್ರಕಾರಗಳು `Default` ಅನ್ನು ಅನುಸರಿಸಿರಬೇಕು.
- `#[icode(default = expression)]`: ಕೊರೆಯಿರುವ ಫೀಲ್ಡ್‌ಗಳಿಗೆ initialization expression ನಿರೂಪಿಸಲು; `Default` implement ಮಾಡದ types ಅಥವಾ non-zero default ಬೇಕಾದ ಸಂದರ್ಭಗಳಿಗೆ ಅನ್ವಯಿಸುತ್ತದೆ. expression ನಲ್ಲಿ `Self` ಮೂಲ strukt ಅಥವಾ enum ಗೆ ಬಿಳಿಸುತ್ತದೆ, `return` ಆ ಫೀಲ್ಡ್‌ನ initial value ಮಾತ್ರ return ಮಾಡುತ್ತದೆ.
- `#[icode(skip)]`: ಈ ಫೀಲ್ಡ್‌ನ ಎನ್‌ಕೋಡಿಂಗ್ ಮತ್ತು ಡೀಕೋಡಿಂಗ್ ಅನ್ನು ನಿರ್ಲಕ್ಷಿಸುತ್ತದೆ; ಡೀಕೋಡ್ ಮಾಡುವಾಗ `Default::default()` ಮೂಲಕ ಭರ್ತಿ ಮಾಡಲಾಗುತ್ತದೆ, ಅಥವಾ `#[icode(skip, default = ಎಕ್ಸ್‌ಪ್ರೆಷನ್)]` ಜೊತೆ ಸೇರಿ ಆರಂಭಿಕ ಮೌಲ್ಯ ನಿರ್ದೇಶಿಸಬಹುದು.
- `#[icode(crate = ಪಾತ್)]`: ವಿನ್‍ದರ್ crate ಮೂಲಕ `icode` ಅನ್ನು ಮರು-ರಫ್‌ಪೋಡ್ ಮಾಡುವಾಗ ಮ್ಯಾಕ್ರೋ ವಿಸ್ತರಣಾ ಪಾತ್‌ನನ್ನು ನಿರ್ದೇಶಿಸುತ್ತದೆ.

ಇಡೀ nested field ಕೊರೆಯಿದ್ದರೆ, outer field ನ initialization ನಿಯಮಗಳ ಮೂಲಕ object ರಚಿಸಿ. ಉದಾಹರಣೆಯ `EndpointV2` ಗೆ, ಇದ್ದ ಹಳೆಯ endpoint ಓದಿದಾಗ `port` ಕೊರೆಯಾದರೆ `8080` ದೊರೆಯುತ್ತದೆ. ಸಂಪೂರ್ಣ endpoint ಕೊರೆಯಾಗಿದ್ದು, outer field `#[icode(default)]` ಬಳಸಿದರೆ, derived `EndpointV2::default()` port ಅನ್ನು `0` ಆಗಿ ಹಾಕುತ್ತದೆ.

## ಫ್ರೇಮ್ ಫಾರ್ಮ್ಯಾಟ್

ಪ್ರತಿಯೊಂದು root value ಒಂದು ಫ್ರೇಮ್‌ನಲ್ಲಿ encoding ಆಗುತ್ತದೆ; ಕ್ರಮಬದ್ಧವಾಗಿ column ಡೇಟಾ, pre-order strukt metadata, byte-reversed metadata total length ಬರೆಯಲಾಗುತ್ತದೆ. metadata integers ಮತ್ತು packed column exception counts ಎರಡೂ shortest unsigned LEB128 ಬಳಸುತ್ತವೆ.

strukt node ಇಲ್ಲದಿದ್ದರೂ, ಫ್ರೇಮ್ ಕೊನೆಯಲ್ಲಿ `0` ಬರೆಯಲಾಗುತ್ತದೆ. ಉದಾಹರಣೆಗೆ `()` ಗೆ `[0]`, `7u8` ಗೆ `[7, 0]`. ಹೊಸ enum variant ಮೊದಲ ಬಾರಿಗೆ strukt ಅನ್ನು ಪರಿಚಯಿಸಿದರೂ, ಆ ಫ್ರೇಮ್‌ನಲ್ಲಿ ಅದು ಬಳಕೆಯಾಗದ ಹೊರತು, ಇರುವ variant ಗಳ ಫ್ರೇಮ್ layout ಬದಲಾಗುವುದಿಲ್ಲ.

strukt column groups element count ಒಂದುಕ್ಕಿಂತ ಹೆಚ್ಚಿದ್ದಾಗ ಮಾತ್ರ node ಬಿಡುಗಡೆ ಮಾಡುತ್ತವೆ; empty collections, `Option::None`, ಮತ್ತು zero-count enum variants payload ಸಹ ಒಂದೂ ಬರೆಯುವುದಿಲ್ಲ. ಮೊದಲು compact header `(field count << 2) | (has payload << 1) | has descendants)` ಬರೆಯಲಾಗುತ್ತದೆ, ನಂತರ ಸಂಬಂಧಿತ flag 1 ಆಗಿದ್ದಾಗ ಮಾತ್ರ non-zero payload byte count ಮತ್ತು non-zero descendant metadata byte count ಬರೆಯಲಾಗುತ್ತದೆ. field count ಗಳಲ್ಲಿ `skip` ಆದ್ದನ್ನು ಹೊರತುಪಡಿಸಿ zero-byte ಫೀಲ್ಡ್‌ಗಳನ್ನು ಒಳಗೊಂಡಿದೆ; descendant length ನಲ್ಲಿ current node ಒಳಗೊಂಡಿಲ್ಲ.

ಬರೆಯಲಾದ field count `w`, ಓದಲಾದ field count `r`, required prefix length `p` ಎಂದು ಇರಲಿ.

- `w < p` ಆದರೆ decoding ತಿರಸ್ಕರಿಸಿ.
- ಆದರೆ ಮೊದಲ `min(w, r)` columns ಓದಿ. ಪ್ರತಿಯೊಂದು nested node ಈ ನಿಯಮವನ್ನು ಸ್ವತಂತ್ರವಾಗಿ ಅನ್ವಯಿಸುತ್ತದೆ.
- `w <= r` ಆದರೆ, ಈ node ನ ಒಳಗಿನ payload ಮತ್ತು descendant metadata ನಿಖರವಾಗಿ ಬಳಕೆಯಾಗಿ ಮುಗಿಯಬೇಕು; rest ಇರುವ `r - w` ಫೀಲ್ಡ್‌ಗಳು default ಮೌಲ್ಯ ಬಳಸುತ್ತವೆ.
- `w > r` ಆದರೆ, node boundary ನಲ್ಲಿ ಅಜ್ಞಾತ ಕೊನೆಯನ್ನು skip ಮಾಡಿ, ಅಜ್ಞಾತ columns ನ ಒಳಗಿನ contents ಬ್ರೇಕಲ್ ಮಾಡಬೇಡಿ.

ಈ ನಿಯಮವನ್ನು tree depth ಮೂಲಕ ಪರಿಶೀಲಿಸಬಹುದು. leaf node ಗಳು field count ಮೂಲಕ common prefix ನಿರ್ಧರಿಸುತ್ತವೆ; columns zero bytes ಐರಿಂದಿದ್ದರೂ ಅವು ಇದ್ದವೇ ಎಂಬುದನ್ನು ನಿರ್ಧರಿಸಬಹುದು. parent node child headers ಓದಿದ ನಂತರ, ಎರಡು lengths ಗಳಿಂದ subtree ಸ್ಲೈಸ್ ಮಾಡಿ, ಸ್ಲೈಸ್‌ನ ಒಳಗೆ recursively decode ಮಾಡಿ. ಆದ್ದರಿಂದ child node ಕೊನೆಯ columns ತುಂಬಿದರೂ skip ಮಾಡಿದರೂ, parent node subtree ಕೊನೆಯಿಂದ ತಳೆದ sibling column ಓದುತ್ತದೆ. ಪ್ರತಿಯೊಂದು accessed node ಒಮ್ಮೆ ಮಾತ್ರ ಓದಲ್ಪಡುತ್ತದೆ; ಅಜ್ಞಾತ subtrees skip ಮಾಡುವ ಸಮಯ subtree size ಗೆ ಸಂಬಂಧಿಸಿರುವುದಿಲ್ಲ.

ಈ ಭರವಸೆಗೆ input ಫ್ರೇಮ್ valid ಆಗಿರಬೇಕು ಮತ್ತು ಎರಡೂ parties common prefix ಸರಿಹೊಂದಿಸಿಕೊಂಡಿರಬೇಕು. ಫ್ರೇಮ್‌ನಲ್ಲಿ field names ಮತ್ತು types ಇರುವುದಿಲ್ಲ, same-width fields ಸ್ಥಾನ ಬದಲಾವಣೆಯನ್ನು auto-detect ಮಾಡಲು ಸಾಧ್ಯವಿಲ್ಲ, ಅಜ್ಞಾತ ಕೊನೆಯ columns ನ ಒಳಗಿನ semantics ಮೌಲ್ಯೀಕರಿಸಲೂ ಸಾಧ್ಯವಿಲ್ಲ.

## column validation

- bit-packed columns ನ ಪ್ರತಿಯೊಂದು delta `base + delta <= 255` ಪೂರೈಸಬೇಕು, ಕೊನೆಯ ಬೈಟ್‌ನ ಬಳಕೆಯಾಗದ upper bits zero ಆಗಿರಬೇಕು. decoder ಮೊದಲು bit width ಮೂಲಕ ಇಡೀ column overflow ಆಗುವುದಿಲ್ಲ ಎಂದು prove ಮಾಡಬಹುದು, ಆದರೆ ಇಲ್ಲದಿದ್ದರೆ per-item ಪರಿಶೀಲಿಸಬೇಕು.
- `PFOR` circular window ಬಳಸುತ್ತದೆ. `d = (value - base) mod 256`. `d < 15` ಆದರೆ, half-byte ನಲ್ಲಿ `d` ನೇರ ಬರೆಯಬೇಕು. ಉಳಿದ values ಗೆ marker `15` ಬರೆಯಿರಿ; original bytes marker ಕ್ರಮದಲ್ಲಿ escape table ನಲ್ಲಿ ಸಂಗ್ರಹಿಸಲಾಗುತ್ತದೆ. marker ಮತ್ತು table entries one-to-one match ಆಗಿರಬೇಕು.
- length columns auxiliary columns ನಲ್ಲಿ `255` marker ಬಳಸಿ length ಸಂಗ್ರಹಿಸುತ್ತವೆ. ಮೊದಲು ಪ್ರತಿಯೊಂದು auxiliary value ಕನಿಷ್ಠ `255` ಆಗಿರಬೇಕು ಎಂಬುದನ್ನು ಪರಿಶೀಲಿಸಿ, ನಂತರ total length limit ಪರಿಶೀಲಿಸಿ.
- string dictionary ಮೊದಲು ಪ್ರತಿಯೊಂದು entry ನ UTF-8 encoding ಪರಿಶೀಲಿಸಿ, ನಂತರ duplicate ಪರಿಶೀಲಿಸಿ. hash same ಆದ candidate entries ಗಳನ್ನು byte-by-byte ಹೋಲಿಕೆ ಮಾಡಿ. ಹೊಸ IDs `0` ಇಂದ first-occurrence ಕ್ರಮದಲ್ಲಿ ಬೆಳೆಯುತ್ತವೆ; ಇದುವರೆಗೆ ಕಂಡ IDs ಮರುಬಳಕೆ ಮಾಡಬಹುದು. decoding ಸಮಯ per-row: ಮೊದಲು ID ಪರಿಶೀಲಿಸಿ, ನಂತರ ಆ row ನ byte count ಕೂಡಿ total limit ಪರಿಶೀಲಿಸಿ, ಕೊನೆಯಲ್ಲಿ ಎಲ್ಲ entries ಬಳಕೆಯಾಗಿವೆ ಎಂಬುದನ್ನು ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ.
- encoder sampling ಆಧಾರದ ಮೇಲೆ compression method ಆಯ್ಕೆ ಮಾಡಬಹುದು. decoder complete data ಅಥವಾ provable bounds ಮಾತ್ರ ಆಧರಿಸಿ validity ನಿರ್ಧರಿಸುತ್ತದೆ.

## decode limit

`decode` ಮತ್ತು `Buffer::decode` default column-wise expansion limit ಬಳಸುತ್ತವೆ, default value `DEFAULT_LIMIT` (`2^24`). collections ಸಹ column ಎಲ್ಲಾ rows ನ ಒಟ್ಟು element count ಗೆ ಅನ್ವಯಿಸುತ್ತದೆ; fixed-length arrays expanded element count; strings expanded total UTF-8 byte count. compression ratio limit ಗೆ ಪರಿಣಾಮ ಬೀರುತ್ತಿಲ್ಲ.

`decode_with_limit(raw, max_len)` ಮತ್ತು `Buffer::decode_with_limit(raw, max_len)` ಈ ಒಮ್ಮೆ ಮಾತ್ರ adjust ಮಾಡುತ್ತವೆ. 64-bit platforms `0..=2^30-1` specify ಮಾಡಬಹುದು; 32-bit platforms maximum `2^27-1`, range ಆದರೆ `Error::Len` return. encoding ಮಾಡುವಾಗ default decode limit ಅನ್ವಯಿಸುವುದಿಲ್ಲ. ದೊಡ್ಡ batch ಡೇಟಾ handle ಮಾಡುವಾಗ, read end ನಲ್ಲಿ ಸಾಕಷ್ಟು limit ಅಥವಾ batch-wise encoding ಸೆಟ್ಟ್ ಮಾಡಬೇಕು. limit ಫ್ರೇಮ್‌ನಲ್ಲಿ actual decode ಆದ columns ಮಾತ್ರ constrains. ಕೊರೆಯಿರುವ fields ಗಳ default values local code ಮೂಲಕ construct ಆಗುತ್ತವೆ; caller ಅವುಗಳ overhead ಮತ್ತು total memory usage ಬೇರೆಡೆ control ಮಾಡಬೇಕು.

## ಮೂಲ ವಿನ್ಯಾಸ

- ನಿರ್ಣಾಯಕ ಲಿಟಲ್-ಎಂಡಿಯನ್: ಎಲ್ಲಾ ಪೂರ್ಣಾಂಕಗಳು ಮತ್ತು ಫ್ಲೋಟಿಂಗ್-ಪಾಯಿಂಟ್ ಸಂಖ್ಯೆಗಳನ್ನು ಸ್ಥಿರ ಲಿಟಲ್-ಎಂಡಿಯನ್ ಮತ್ತು ಬಿಟ್-ಅಗಲ ವಿನ್ಯಾಸದಲ್ಲಿ ಎನ್ಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ; ಉತ್ಪನ್ನವಾಗುವ ಬೈಟ್ ಸ್ಟ್ರೀಮ್ ಪ್ಲಾಟ್ಫಾರ್ಮ್ ಬೈಟ್ ಕ್ರಮ ಮತ್ತು ಪಾಯಿಂಟರ್ ಅಗಲದಿಂದ ಸ್ವತಂತ್ರವಾಗಿರುತ್ತದೆ.
- ಕಾಲಮ್ನಾರ್ ಸಂಗ್ರಹಣೆ ಮತ್ತು ಬೈಟ್-ಪ್ಲೇನ್ ವಿಭಜನೆ: ಒಂದೇ ಹೆಸರಿನ ಕ್ಷೇತ್ರಗಳನ್ನು ಸತತವಾಗಿ ಸಂಗ್ರಹಿಸಲಾಗುತ್ತದೆ; ಪೂರ್ಣಾಂಕಗಳನ್ನು (ಫ್ರೇಮ್ ಆಧಾರ ವ್ಯವಕಲನದ ನಂತರ) ಮತ್ತು ಫ್ಲೋಟಿಂಗ್-ಪಾಯಿಂಟ್ ಸಂಖ್ಯೆಗಳನ್ನು ಪರಿಣಾಮಕಾರಿ ಬೈಟ್ ಪ್ಲೇನ್ಗಳಾಗಿ ವಿಭಜಿಸಲಾಗುತ್ತದೆ, ಇದು `zlib` ಮತ್ತು `zstd` ಗಾಗಿ ಸ್ಥಳೀಯ ಸಹಸಂಬಂಧವನ್ನು ಸುಧಾರಿಸುತ್ತದೆ.
- ಹೊಂದಿಕೊಳ್ಳುವ ಕಾಲಮ್ ಎನ್ಕೋಡಿಂಗ್: ಬೈಟ್ ಪ್ಲೇನ್ಗಳು ಮೌಲ್ಯ ಹಂಚಿಕೆಯ ಆಧಾರದ ಮೇಲೆ ಸ್ಥಿರಾಂಕ, ಬಿಟ್-ಅಗಲ ಪ್ಯಾಕಿಂಗ್, `PFOR` ಅಪವಾದ ಪ್ಯಾಚ್ ಅಥವಾ ಮೂಲ ಚಾನಲ್ ಅನ್ನು ಆಯ್ಕೆಮಾಡುತ್ತವೆ; ಸ್ಟ್ರಿಂಗ್ ಕಾಲಮ್ಗಳು ಕಾರ್ಡಿನಾಲಿಟಿಯ ಆಧಾರದ ಮೇಲೆ ಸ್ಥಿರಾಂಕ, ಶ್ರೇಣೀಕೃತ ನಿಘಂಟು ಮತ್ತು ಮೂಲ ಸ್ಲೈಸ್ ಚಾನಲ್ ನಡುವೆ ಬದಲಾಯಿಸುತ್ತವೆ.
- ವೆಕ್ಟರ್ ಪ್ರಿಮಿಟಿವ್ಗಳ ಪ್ರತ್ಯೇಕತೆ: ಆರ್ಕಿಟೆಕ್ಚರ್-ಅವಲಂಬಿತ ವೆಕ್ಟರ್ ಅನುಷ್ಠಾನಗಳು ಆಂತರಿಕ ಏಕೀಕೃತ ಕೋರ್ trait ನಲ್ಲಿ ಕೇಂದ್ರೀಕೃತವಾಗುತ್ತವೆ, ಲಿಟಲ್-ಎಂಡಿಯನ್ ಆರ್ಕಿಟೆಕ್ಚರ್ಗಳು SIMD ಮಾರ್ಗಕ್ಕೆ ರವಾನೆಯಾಗುತ್ತವೆ, ಉಳಿದ ಆರ್ಕಿಟೆಕ್ಚರ್ಗಳು ಮತ್ತು ಬಾಲ-ಉದ್ದಗಳು ಸ್ಕೇಲಾರ್ ಅನುಷ್ಠಾನಕ್ಕೆ ಹಿಂತಿರುಗುತ್ತವೆ.
- decode completeness validation: deterministic rules ಮೂಲಕ ಫ್ರೇಮ್ ಕೊನೆ, standard LEB128, node non-zero flag bijection, column boundaries, compressed column trailing unused zero-padded bits, enum discriminant values ಮತ್ತು UTF-8 validity ಪರಿಶೀಲಿಸಿ.

## ಕಾರ್ಯಕ್ಷಮತೆ ಮೌಲ್ಯಮಾಪನ ವಿವರಗಳು

${ ./bench/detail.md }
