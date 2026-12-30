# icode

Thư viện phân phối nhị phân theo cột dành cho Rust và JavaScript.

Phía Rust không cần phụ thuộc `serde`, dùng derive `icode::Encode` và `icode::Decode` để tạo thực hiện mã hóa/giải mã; phía JavaScript do [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) cung cấp mã hóa/giải mã và tạo mã tĩnh, tương thích định dạng wire với phía Rust.

Sản phẩm sử dụng định dạng mã hóa little-endian xác định, các máy khác kiến trúc và thứ tự byte đều tạo ra luồng byte nhất quán.

Trong cùng một định dạng khung, sau khi thêm trường có giá trị mặc định vào cuối struct, struct cũ và mới có thể đọc lẫn nhau. Rust hỗ trợ mượn chuỗi trong đầu vào bằng `&str`.

Khi nâng cấp từ định dạng khung cũ, trước tiên dùng bộ giải mã cũ để đọc dữ liệu hiện có, sau đó dùng bộ mã hóa mới để mã hóa lại. Cập nhật đồng bộ hai bên Rust và JavaScript. Khi định dạng cũ và mới tồn tại song song, dùng định danh phiên bản bên ngoài để chọn bộ giải mã, không thể chỉ dựa vào byte cuối để xác định định dạng.

## Đánh giá hiệu năng

${ ./bench.md }

## Sử dụng

### Rust

Xem mã nguồn đầy đủ và có thể chạy tại [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Kiểu chưa implement Default, khi giải mã thiếu sẽ khởi tạo qua `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Giữ nguyên thứ tự và kiểu các trường có sẵn, chỉ thêm trường mới vào cuối struct.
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

// Cấp container `#[icode(default)]` dùng Default::default() mặc định cho các trường chưa chỉ định riêng.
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
  // 1. Mã hóa/giải mã cơ bản cho struct và enum, derive `icode::Encode` và `icode::Decode`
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

  // 2. Tái sử dụng Buffer, giảm phân bổ heap giữa các lần gọi
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Giải mã tham chiếu `&'a str` không sao chép
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Tiến hóa trường cuối struct tương thích hai chiều (kể cả struct lồng nhau)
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

Mô tả giao diện và thuộc tính derive:

- `encode` / `decode`: Điểm nhập để phân phối và giải phân phối một lần.
- `Buffer`: Tái sử dụng vùng đệm cột và trạng thái mã hóa nội bộ giữa các lần gọi, tránh phân bổ bộ nhớ lặp lại.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Hỗ trợ trait mã hóa/giải mã do macro derive tạo ra; khi tắt đặc tính `derive` mặc định, chỉ biên dịch giao diện lõi và cài đặt thủ công.
- `#[derive(icode::Encode, icode::Decode)]`: Hỗ trợ struct có tên, struct tuple, struct đơn vị và enum, đồng thời hỗ trợ tham số thời gian sống tham chiếu.

### JavaScript

Phía JavaScript cung cấp mã hóa/giải mã qua [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), ví dụ hoàn chỉnh xem tại [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Dùng trực tiếp các hàm tổ hợp để mã hóa/giải mã theo cột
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

// 2. Tiến hóa trường cuối struct tương thích hai chiều
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum mảng thưa (ô trống đại diện cho biến thể không tải)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Tạo module mã hóa/giải mã JS nhập theo nhu cầu dựa trên mô tả kiểu số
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

Mô tả module JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Mã hóa/giải mã tách riêng thành các hàm tổ hợp độc lập, tải struct, tuple và enum đều ánh xạ thành mảng vị trí, phối hợp bộ đóng gói để tối ưu tree-shake theo nhu cầu.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Tạo module mã hóa/giải mã JS tĩnh từ mô tả kiểu số, xuất hàng loạt bằng lệnh dòng `icode2js`.
- Danh sách kiểu đầy đủ, mã lỗi và hướng dẫn tạo mã xem tại [Tài liệu icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Tiến hóa struct và tương thích

Struct khớp trường theo vị trí. Giữ nguyên thứ tự, kiểu và phương pháp mã hóa của các trường đã mã hóa, chỉ cần thêm trường có giá trị mặc định vào cuối là có thể đọc xuyên phiên bản. Quy tắc này cũng áp dụng cho struct lồng nhau và struct trong tập hợp.

- Khi struct mới đọc dữ liệu cũ, chỉ lấp đầy giá trị mặc định cho các cột cuối bị thiếu. Cột đã tuyên bố tồn tại mà bị cắt bớt sẽ trả về lỗi.
- Struct cũ đọc dữ liệu mới sẽ bỏ qua các cột cuối không xác định, khi mã hóa lại sẽ loại bỏ các cột này. Khi cần giữ các trường mở rộng, chương trình hiểu đầy đủ struct phải ghi lại.
- Đảo thứ tự các trường cùng kiểu có thể âm thầm thay đổi ý nghĩa. Tuple thường và tải enum không có ranh giới struct độc lập, khi cần mở rộng có thể dùng struct bao bọc. Enum đa biến thể nếu thêm biến thể chứa struct vào cuối và đếm số biến thể mới bằng không, thì phiên bản cũ và mới có thể đọc hai chiều; enum đơn biến thể mở rộng thành enum đa biến thể sẽ thay đổi bố trí cột nhãn, không thuộc trường hợp này.
- Giữ duy nhất khóa của tập hợp. Nếu sau khi đọc, các khóa khác nhau bị gộp về cùng một giá trị, `BTreeMap` và `BTreeSet` trả về `Error::DuplicateKey`.

Mô tả thuộc tính cấu hình:

- `#[icode(default)]` (trường): Đánh dấu trường mới ở cuối struct, khi thiếu sẽ gọi `Default::default()`; các trường không bỏ qua sau thuộc tính này cũng phải đánh dấu `default` hoặc `skip`.
- `#[icode(default)]` (struct): Kích hoạt `Default::default()` thống nhất cho các trường trong struct hiện tại chưa cấu hình riêng và không phải trường bỏ qua, kiểu trường phải implement `Default`.
- `#[icode(default = biểu thức)]`: chỉ định biểu thức khởi tạo cho trường bị thiếu, áp dụng cho kiểu chưa triển khai `Default` hoặc trường hợp cần giá trị mặc định khác không. `Self` trong biểu thức trỏ đến struct hoặc enum gốc, `return` chỉ trả về giá trị khởi tạo của trường đó.
- `#[icode(skip)]`: Bỏ qua mã hóa và giải mã của trường này, khi giải mã điền bằng `Default::default()`, hoặc kết hợp `#[icode(skip, default = biểu_thức)]` để chỉ định giá trị khởi tạo.
- `#[icode(crate = đường_dẫn)`: Chỉ định đường dẫn triển khai macro khi xuất lại `icode` qua crate đóng gói.

Khi toàn bộ trường lồng nhau bị thiếu, đối tượng được xây dựng theo quy tắc khởi tạo của trường bên ngoài. Lấy `EndpointV2` trong ví dụ làm minh chứng, khi đọc endpoint cũ hiện có mà thiếu `port` sẽ nhận được `8080`. Nếu toàn bộ endpoint bị thiếu và bên ngoài dùng `#[icode(default)]`, `EndpointV2::default()` được suy ra sẽ đặt cổng thành `0`.

## Định dạng khung

Mỗi giá trị gốc được mã hóa thành một khung, lần lượt chứa dữ liệu cột, siêu dữ liệu struct sắp tiền tự, tổng chiều dài siêu dữ liệu ghi theo thứ tự ngược byte. Số nguyên siêu dữ liệu và bộ đếm bất thường của cột đóng gói đều dùng LEB128 không dấu ngắn nhất.

Khi không có nút struct, cuối khung vẫn ghi một `0`. Ví dụ `()` mã hóa thành `[0]`, `7u8` mã hóa thành `[7, 0]`. Ngay cả khi biến thể enum mới lần đầu đưa vào struct, chỉ cần khung này không dùng đến nó, bố trí khung của biến thể gốc vẫn không thay đổi.

Nhóm cột struct chỉ phát nút khi đếm phần tử lớn hơn zero, tập hợp rỗng, `Option::None` và biến thể enum đếm zero không tạo tải trọng cũng không ghi nút. Nút trước tiên ghi đầu compact `(số trường << 2) | (có tải trọng << 1) | có hậu duệ`, sau đó chỉ ghi số byte tải trọng khác zero và số byte siêu dữ liệu hậu duệ khác zero khi cờ tương ứng bằng 1. Số trường loại trừ `skip`, bao gồm trường zero byte; chiều dài hậu duệ không bao gồm nút hiện tại.

Gọi số trường ghi là `w`, số trường đọc là `r`, chiều dài tiền tố bắt buộc là `p`.

- Khi `w < p` thì từ chối giải mã.
- Nghịch lại, đọc `min(w, r)` cột đầu tiên. Mỗi nút lồng nhau áp dụng độc lập quy tắc này.
- Khi `w <= r`, tải trọng và siêu dữ liệu hậu duệ trong nút này phải cạn đúng, `r - w` trường còn lại dùng giá trị mặc định.
- Khi `w > r`, bỏ qua phần cuối không xác định theo ranh giới nút, không phân tích nội dung bên trong của cột không xác định.

Có thể xác minh quy tắc này theo chiều cao cây. Nút lá được xác định tiền tố chung bởi số trường, ngay cả khi cột chiếm zero byte vẫn có thể xác định nó tồn tại hay không. Nút cha đọc đầu nút con xong, trước tiên cắt ra cây con theo hai chiều dài, sau đó giải mã đệ hồi trong lát cắt. Do đó, bất kể nút con bổ sung hay bỏ qua bao nhiêu cột cuối, nút cha luôn đọc cột anh-chị tiếp theo từ nơi kết thúc cây con. Mỗi nút đã truy cập chỉ đọc một lần, thời gian bỏ qua cây con không xác định không phụ thuộc kích thước cây con.

Đảm bảo này yêu cầu khung đầu vào hợp lệ và hai bên thống nhất tiền tố chung. Khung không mang tên trường và kiểu, không thể tự động nhận ra trường cùng rộng bị đảo thứ tự, cũng không xác minh được ngữ nghĩa bên trong của cột cuối không xác định.

## Kiểm tra cột

- Mỗi tăng dần của cột đóng gói bit phải thỏa mãn `base + delta <= 255`, các bit cao chưa dùng trong byte cuối phải bằng zero. Bộ giải mã có thể trước dùng chiều rộng bit chứng minh cả cột không tràn, nếu không thì kiểm tra từng mục.
- `PFOR` sử dụng cửa sổ vòng. Đặt `d = (value - base) mod 256`. Khi `d < 15`, nửa byte phải ghi trực tiếp `d`. Các giá trị còn lại ghi dấu `15`, byte gốc lưu theo thứ tự dấu vào bảng thoát. Dấu và mục bảng phải tương ứng một-một.
- Cột chiều dài dùng `255` làm dấu cho chiều dài lưu trong cột phụ. Trước tiên kiểm tra mỗi giá trị phụ đều ít nhất bằng `255`, sau đó kiểm tra giới hạn tổng chiều dài.
- Từ điển chuỗi trước tiên xác nhận mã hóa UTF-8 của mỗi mục, sau đó tra trùng. Các mục ứng viên có hash giống nhau so sánh từng byte. Số thứ tự mới bắt đầu từ `0` tăng theo thứ tự xuất hiện đầu tiên, số thứ tự đã gặp có thể lặp lại. Khi giải mã, từng hàng kiểm tra số thứ tự trước, sau đó cộng dồn số byte của hàng và kiểm tra giới hạn, cuối cùng xác nhận tất cả mục đã được sử dụng.
- Bộ mã hóa có thể dựa vào lấy mẫu để chọn phương thức nén. Bộ giải mã chỉ dựa vào dữ liệu hoàn chỉnh hoặc giới hạn chứng minh được để xác định tính hợp lệ.

## Giới hạn giải mã

`decode` và `Buffer::decode` mặc định giới hạn chiều dài triển khai theo cột, giá trị mặc định là `DEFAULT_LIMIT` (`2^24`). Tập hợp tính theo tổng số phần tử tất cả các hàng trong cùng cột, mảng định dài tính theo số phần tử sau triển khai, chuỗi tính theo tổng số byte UTF-8 sau triển khai. Tỷ lệ nén không ảnh hưởng giới hạn.

`decode_with_limit(raw, max_len)` và `Buffer::decode_with_limit(raw, max_len)` chỉ điều chỉnh cho lần gọi này. Nền tảng 64 bit có thể chỉ định `0..=2^30-1`, nền tảng 32 bit tối đa `2^27-1`, vượt phạm vi trả về `Error::Len`. Khi mã hóa không áp dụng giới hạn giải mã mặc định. Xử lý dữ liệu lớn cần đặt giới hạn đủ ở đầu đọc hoặc mã hóa theo từng đợt. Giới hạn chỉ ràng buộc các cột thực sự giải mã trong khung. Giá trị mặc định của trường bị thiếu do mã địa phương xây dựng, bên gọi cần kiểm soát riêng chi phí và tổng bộ nhớ của kết quả.

## Thiết kế cốt lõi

- Little-endian xác định: Toàn bộ số nguyên và số dấu phẩy nổi được mã hóa theo bố cục little-endian cố định với độ rộng bit cố định, luồng byte đầu ra độc lập với thứ tự byte và độ rộng con trỏ nền tảng.
- Lưu trữ theo cột và tách mặt phẳng byte: Các trường cùng tên lưu liên tục, số nguyên (sau phép trừ chuẩn khung) và số dấu phẩy nổi tách theo mặt phẳng byte hiệu dụng, tăng tính tương quan cục bộ cho `zlib` và `zstd`.
- Mã hóa cột thích ứng: Mặt phẳng byte chọn kênh hằng, đóng gói độ rộng bit, vá ngoại lệ `PFOR` hoặc kênh thô dựa trên phân bố giá trị; cột chuỗi chuyển đổi giữa kênh hằng, từ điển phân cấp và kênh slice thô dựa trên cardinality.
- Cách ly nguyên thủy vector: Các thực hiện vector phụ thuộc kiến trúc hội tụ trong trait lõi thống nhất nội bộ, kiến trúc little-endian điều phối sang đường SIMD, các kiến trúc khác và chiều dài cuối hoàn quy về thực hiện vô hướng.
- Kiểm tra hoàn chỉnh giải mã: xác minh cuối khung, LEB128 chuẩn, song ánh cờ khác zero của nút, ranh giới cột, bit bù zero chưa dùng ở cuối cột nén, giá trị phân biệt enum và tính hợp lệ UTF-8.

## Chi tiết đánh giá hiệu năng

${ ./bench/detail.md }
