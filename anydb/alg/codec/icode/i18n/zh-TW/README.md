# icode

針對 Rust 與 JavaScript 的列式二進位序列化函式庫。

Rust 端無需依賴 `serde`，透過 `icode::Encode` 與 `icode::Decode` 派生編解碼實現；JavaScript 端由 [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) 提供編解碼與靜態代碼生成，與 Rust 端線格式互通。

產物採用確定性小端序編碼格式，不同架構與位元序機器產出一致的位元組流。

在同一幀格式下，結構體尾部追加帶預設值的欄位後，新舊結構體可以相互讀取。Rust 支援用 `&str` 借用輸入中的字串。

從舊幀格式升級時，先用舊解碼器讀出已有資料，再用新編碼器重新編碼。同步更新 Rust 和 JavaScript 兩端。新舊格式並存時，用外部版本標識選擇解碼器，不能僅憑末位元組判斷格式。

## 效能評測

${ ./bench.md }

## 使用

### Rust

完整可運行程式碼請見 [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs)。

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

// 未實現 Default 的類型，解碼時若缺少值則透過 `#[icode(default = ...)]` 初始化。
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// 維持原有欄位順序與類型不變，僅在結構體尾部新增欄位。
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

// 容器層級 `#[icode(default)]` 會為未個別指定的欄位預設使用 Default::default()。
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
  // 1. 結構體與枚舉的基本編解碼，派生 `icode::Encode` 與 `icode::Decode`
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

  // 2. 複用 Buffer，減少跨呼叫的堆疊配置
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. 零拷貝借用解碼 `&'a str` 欄位
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. 結構體尾部欄位演進的双向相容（包含巢狀結構體）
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

介面與派生特性說明：

- `encode` / `decode`：單次序列化與反序列化的入口。
- `Buffer`：跨次複用內部列式緩衝區與編碼器狀態，避免重複記憶體配置。
- `Encode` / `Decode<'a>` / `DecodeOwned`：支援派生宏生成的編解碼 trait，停用預設 `derive` 特性時僅編譯核心介面與手動實現。
- `#[derive(icode::Encode, icode::Decode)]`：支援具名結構體、元組結構體、單元結構體與枚舉，並支援帶有借用生命週期參數。

### JavaScript

JavaScript 端透過 [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) 提供編解碼，完整範例見 [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js)。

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

// 1. 直接使用組合子進行列式編碼與解碼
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

// 2. 結構體尾部欄位演進雙向相容
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. 稀疏陣列列舉（空洞表示無載荷變體）
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. 基於數值描述生成按需導入的 JS 編解碼模組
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

JavaScript 模組說明：

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`：編解碼分離為獨立組合子，結構體、元組與列舉載荷均映射為位置陣列，配合打包器按需搖樹最佳化。
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`：以數值類型描述生成靜態 JS 編解碼模組，並由命令列 `icode2js` 批次輸出。
- 完整類型列表、錯誤代碼與程式碼生成說明見 [icode.js 文件](https://atomgit.com/i18n-site/rs/tree/main/icode.js)。

## 結構演進與相容

結構體依位置匹配欄位。保持已編碼欄位的順序、型別與編碼方式不變，在尾部追加帶預設值的欄位即可跨版本讀取。此規則對巢狀結構體與集合中的結構體同樣適用。

- 新結構體讀取舊資料時，僅為缺少的尾欄填補預設值。已宣告存在的欄被截斷時回傳錯誤。
- 舊結構體讀取新資料會略過未知尾欄，重新編碼時會丟棄這些欄。需要保留擴充欄位時，應由了解完整結構的程式寫回。
- 同型別欄位調換順序可能靜默改變含義。普通元組與列舉負載沒有獨立結構體邊界，需要擴充時可用結構體包裝。多變體列舉在末尾追加包含結構體的變體且新變體計數為零時，新舊版本可以雙向讀取；單變體列舉擴充為多變體列舉會改變標籤欄布局，不在此列。
- 保持集合鍵的唯一性。若讀取後不同的鍵合併為同一值，`BTreeMap` 和 `BTreeSet` 回傳 `Error::DuplicateKey`。

設定屬性說明：

- `#[icode(default)]`（欄位）：標記結構體尾部新增欄位，缺失時呼叫 `Default::default()`；該屬性之後的非略過欄位同樣須標記 `default` 或 `skip`。
- `#[icode(default)]`（結構體）：為目前結構體中未個別設定且非略過的欄位統一啟用 `Default::default()`，欄位類型須實作 `Default`。
- `#[icode(default = 表達式)]`：為缺失欄位指定初始化表達式，適用於未實作 `Default` 的型別或需要非零預設值的場景。表達式中的 `Self` 指向原結構體或列舉，`return` 僅回傳該欄位的初始值。
- `#[icode(skip)]`：忽略該欄位的編碼與解碼，解碼時透過 `Default::default()` 填充，或結合 `#[icode(skip, default = 表達式)]` 指定初始值。
- `#[icode(crate = 路徑)]`：透過包裝 crate 重新匯出 `icode` 時指定宏展開路徑。

整個巢狀欄位缺失時，依外層欄位的初始化規則建構物件。以範例中的 `EndpointV2` 為例，讀取已有的舊端點時缺少 `port` 會得到 `8080`。若整個端點缺失且外層使用 `#[icode(default)]`，衍生的 `EndpointV2::default()` 會把埠號設為 `0`。

## 幀格式

每個根值都編碼為一幀，依序存放欄資料、前序排列的結構體中繼資料、按位元組逆序寫入的中繼資料總長度。中繼資料整數與打包欄例外計數均採最短無號 LEB128。

沒有結構體節點時，幀尾仍寫一個 `0`。例如 `()` 編為 `[0]`，`7u8` 編為 `[7, 0]`。即使新增的列舉變體首次引入結構體，只要這一幀沒有用到它，原有變體的幀布局就保持不變。

結構體欄群僅在元素計數大於零時發射節點，空集合、`Option::None` 與零計数列舉變體不產生負載也不寫入節點。節點先寫緊湊頭 `(欄位數 << 2) | (有負載 << 1) | 有後代`，隨後僅在對應旗標為 1 時寫入非零的負載位元組數與非零的後代中繼資料位元組數。欄位數排除 `skip`，包含零位元組欄位；後代長度不包含目前節點。

設寫入欄位數為 `w`，讀取欄位數為 `r`，必填前綴長度為 `p`。

- `w < p` 時拒絕解碼。
- 否則讀取前 `min(w, r)` 欄。每個巢狀節點獨立套用此規則。
- `w <= r` 時，本節點內的負載與後代中繼資料必須恰好耗盡，餘下的 `r - w` 個欄位使用預設值。
- `w > r` 時，依節點邊界略過未知尾部，不解析未知欄的內部內容。

可依樹高驗證此規則。葉節點由欄位數確定共同前綴，即使欄佔用零位元組也能判定它是否存在。父節點讀取子節點標頭後，先依兩個長度切出子樹，再在切片內遞迴解碼。因此無論子節點補齊或略過多少尾欄，父節點都從子樹結束處讀取下一個兄弟欄。每個已拜訪節點只讀一次，略過未知子樹的時間與子樹大小無關。

此保證要求輸入幀有效，且雙方約定共同前綴。幀不攜帶欄位名稱與型別，無法自動識別同寬欄位調換順序，也無法驗證未知尾欄的內部語義。

## 欄校驗

- 位打包欄的每個增量必須滿足 `base + delta <= 255`，末位元組未使用的高位必須為零。解碼器可先用位寬證明整欄不會溢位，否則逐項檢查。
- `PFOR` 使用環形視窗。設 `d = (value - base) mod 256`。當 `d < 15` 時，半位元組必須直接寫入 `d`。其餘值寫標記 `15`，原始位元組依標記順序存入逃逸表。標記與表項必須一一對應。
- 長度欄用 `255` 標記存放於輔助欄中的長度。先檢查每個輔助值都至少為 `255`，再檢查總長度上限。
- 字串字典先校驗每個條目的 UTF-8 編碼，再查重。雜湊相同的候選條目逐位元組比較。新編號從 `0` 起按首次出現順序遞增，已見編號可重複。解碼時逐行先檢查編號，再累計該行的位元組數並檢查上限，最後確認所有條目都已使用。
- 編碼器可根據取樣選擇壓縮方式。解碼器只依據完整資料或可證明的界線判定合法性。

## 解碼上限

`decode` 和 `Buffer::decode` 預設按欄限制展開長度，預設值為 `DEFAULT_LIMIT`（`2^24`）。集合依同欄所有行的元素總數計算，定長陣列依展開後的元素數計算，字串依展開後的 UTF-8 位元組總數計算。壓縮率不影響限額。

`decode_with_limit(raw, max_len)` 和 `Buffer::decode_with_limit(raw, max_len)` 只調整本次呼叫。64 位平台可指定 `0..=2^30-1`，32 位平台最大為 `2^27-1`，超出範圍回傳 `Error::Len`。編碼時不套用預設解碼上限。處理大批量資料時，需在讀取端設置足夠的上限或分批編碼。上限只約束幀中實際解碼的欄。缺失欄位的預設值由本機程式碼建構，呼叫端需單獨控制其開銷與結果的總記憶體佔用。

## 核心設計

- 確定性小端序：全部整數與浮點數按固定小端序與位寬配置編碼，產出的位元組流與平台位元組序及指標寬度無關。
- 列式儲存與位元組平面拆分：同名欄位連續聚集儲存，整數（經幀基準減法後）與浮點數按有效位元組平面拆分，提升面向 `zlib` 與 `zstd` 的局部相關性。
- 自適應列編碼：位元組平面根據取值分佈選取常量、位寬打包、`PFOR` 異常補丁或原始通道；字串列根據基數切換常量、分檔詞典與原始切片通道。
- 向量原語隔離：架構相關向量實作收斂在內部統一核心 trait 中，小端架構分派至 SIMD 路徑，其餘架構與尾長回退至標量實作。
- 解碼完備校驗：按確定性規則校驗幀尾、正規 LEB128、節點非零旗標雙射、欄邊界、壓縮欄尾部未使用補零位、列舉判別值與 UTF-8 有效性。

## 效能評測明細

${ ./bench/detail.md }
