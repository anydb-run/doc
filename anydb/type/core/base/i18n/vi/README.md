# anydb_base

Các kiểu cơ sở dùng chung cho mọi lớp của anydb: định danh tổ chức và đối tượng, bit quyền, phạm vi khóa, dấu thời gian phiên bản, kiểu số PostgreSQL, `Datum` sao chép-zero, vi lô cột và lỗi thống nhất.

Mô-đun này chỉ phụ thuộc vào `anydb_int` và không liên quan đến bất kỳ thao tác I/O nào. Các mô-đun cấp cao hơn sử dụng nó để mô tả sự cô lập tổ chức, ranh giới không gian khóa, kiểu truyền mạng và ngữ nghĩa thất bại.

`OwnedDatum`, `SqlDecimal` và các kiểu dấu thời gian được sử dụng đồng thời bởi công cụ SQL, trình mã hóa hàng `core/tuple` và đường giải mã `kv/tikv`. Do đó, các phụ thuộc liên quan đến thập phân độ chính xác cao và thời gian được giữ chia sẻ ở cấp crate, không được tách thành các tính năng khác nhau theo phương ngữ SQL.

## Đo lường CPU theo yêu cầu

`cpu::CpuMeter` đọc xung nhịp CPU của luồng khi tác vụ bất đồng bộ bắt đầu và kết thúc chạy. Thời gian tạm dừng chờ mạng và khóa không được tính. Giới hạn CPU cho một lần chạy của nhóm mặc định trong dịch vụ được quản lý là 1 giây.

`UsageSlice` là bản ghi cố định 128 byte mà nhân làm việc giao cho bộ thu thập. `user_id` là số người dùng cơ sở dữ liệu ổn định khi xác thực, giá trị không có nghĩa là chưa được gán. `cpu_ns` giữ lại số nano giây CPU của luồng, sau khi tổng hợp theo người dùng sẽ được chuyển đổi. Vai trò đã đăng nhập và số đếm chẩn đoán tính bằng micro giây không tham gia vào việc tính phí.

## Ví dụ sử dụng

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Tổ chức 0 được giữ lại cho thư mục hệ thống; các tổ chức nghiệp vụ phải là giá trị khác không.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Khoảng nửa mở [prefix, strinc(prefix)); tiền tố toàn bộ 0xFF có thể mở rộng đến cuối không gian khóa.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Kiểu số PostgreSQL hỗ trợ NaN cũng như vô cùng dương và vô cùng âm.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Vi lô cột lưu trữ các cột có độ rộng cố định và sử dụng bitmap riêng để ghi lại giá trị rỗng.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Giao diện

### Danh tính và quyền hạn

- `OrgId`: định danh tổ chức kiểu `u64`; `SYS` tương ứng với 0, được giữ lại cho thư mục hệ thống. `check_user` sẽ từ chối tổ chức hệ thống.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: các định danh không gian tên bốn cấp và đối tượng thư mục.
- `RoleScope`: phạm vi quản lý của vai trò — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Định nghĩa này là duy nhất trong toàn bộ kho mã; cung cấp các phương thức `to_u8` / `from_u8` để mã hóa và giải mã siêu dữ liệu.
- `StorageEpoch`: thế hệ lưu trữ. `advance` được dùng để thực hiện cắt ngắn O(1) và cô lập các tác vụ đã hết hạn.
- `PrivFlag`: các bit quyền tương ứng với `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` và `MAINTAIN`, hỗ trợ thao tác theo bit và tổ hợp `ALL`.

### Phân tầng lưu trữ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; đường dẫn nóng mặc định là `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: chính sách phân lớp và ghi của `Copy`; `HOT_ONLY` là giá trị mặc định không tốn chi phí; `is_hot_only` và `allows_write` là `const fn`; `Cold` hoặc `ReadOnly` đều từ chối ghi.

### Phạm vi khóa

- `KeyBound`: ba loại điểm cuối — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: khoảng nửa mở `[begin, end)`; cung cấp `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` và `fingerprint`.
- `strinc`: phần kế tiếp trực tiếp của tiền tố; tiền tố rỗng hoặc tiền tố toàn bộ `0xFF` trả về `None`.

### Phiên bản và không gian khóa

- `Tso`: máy tạo dự đoán dấu thời gian tăng đơn điệu 64 bit do TiKV PD cấp phát (46 bit cao là mili giây vật lý + 18 bit thấp là bộ đếm logic); cung cấp `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID không gian khóa cụm 24 bit để xác minh TiKV API v2 (giới hạn trên `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` xuất ra 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` trả về giới hạn trên loại trừ, không gian khóa cuối cùng trả về `[b'y']` để tuân thủ quy tắc `end_key` không rỗng của TiKV.
- `KeyPrefix`: tiền tố khóa vật lý được gộp liền trong ngăn xếp (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); cung cấp `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` và `range`.
- `RootScope`: phạm vi cô lập cấp cụm TiKV, bao gồm `Default` (`"anydb"`), `Named` (được tạo thông qua `named`; xác minh không rỗng và không chứa `'/'`) và `Id(KeyspaceId)`.

### Số và kiểu dữ liệu

- `PgNumeric`: số thập phân hữu hạn và `NaN`, `Infinity`, `-Infinity`; thứ tự sắp xếp tuân theo PostgreSQL; hỗ trợ phân tích, định dạng và làm tròn bán rời khỏi không.
- `SqlType`: các kiểu tích hợp sẵn của PostgreSQL 19, các kiểu không dấu và mở rộng rộng (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), cũng như `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` của MariaDB và Oracle; `oid` / `from_oid` chuyển đổi hai chiều, các kiểu mở rộng còn mang theo ánh xạ OID mảng xuôi và ngược.
- `OidMap`: OID gốc của PostgreSQL và phạm vi mở rộng cố định `EXT_BASE`.

### Mô hình dữ liệu

- `Datum<'a>`: giải mã không sao chép bằng cách mượn văn bản, chuỗi byte và giá trị số; còn bao gồm `Date` (số ngày kể từ kỷ nguyên Unix), `Time` / `TimeTz` (micro giây), `Interval`, `Vector`, `Oid` và `Jsonb`.
- `OwnedDatum`: sở hữu văn bản, chuỗi byte và vector, có thể mượn lại thành `Datum`.
- Kiểu `interval` của PostgreSQL được biểu diễn bằng ba thành phần: tháng, ngày và micro giây, trong đó tháng và ngày là các khoảng thời gian dựa trên lịch, không phải giá trị có độ dài cố định.
- Cấu trúc hàng nhúng trực tiếp 16 giá trị trong một `SmallVec`.
- Bao gồm bộ đệm cột có độ rộng cố định, bitmap giá trị rỗng và `SelVec` dùng để chọn hàng đang hoạt động; `SelVec` hỗ trợ chọn tất cả và mặt nạ bit.

### Thời gian chờ hết hạn

- Năm loại thời gian chờ hết hạn — câu lệnh, giao dịch, rảnh rỗi trong giao dịch, chờ khóa và rảnh rỗi phiên. `sqlstate` và `message` tương ứng với SQLSTATE và văn bản thông báo gốc của PostgreSQL 19; `is_fatal` dùng để phân biệt `ERROR` và `FATAL`.
- Giới hạn cứng được áp dụng ở cấp tổ chức, cơ sở dữ liệu hoặc vai trò. `strict_multi_org` cung cấp giá trị mặc định cho việc cô lập đa tổ chức; `0` có nghĩa là cấp này không có giới hạn. `validate_child` sẽ từ chối các cài đặt con lỏng lẻo hơn cấp cha; `validate_explicit_set` sẽ từ chối các giá trị vượt phạm vi và giá trị `0` được thiết lập tường minh khi cấp cha khác không (nếu cần kế thừa, hãy dùng `RESET`); `clamp_to` siết chặt cài đặt hiện có tại thời điểm chạy để phù hợp với giới hạn của cấp cha.
- Giá trị thời gian chờ hết hạn do phiên yêu cầu; `0` có nghĩa là không yêu cầu và không thể bỏ qua bất kỳ giới hạn khác không nào.
- `resolve` chọn giá trị khác không nhỏ nhất trong bốn cấp: phiên yêu cầu, tổ chức, cơ sở dữ liệu và vai trò; `lock_ttl_cap_ms` chỉ được quyết định bởi ba cấp sau và không đặt giới hạn toàn cục ở cấp tiến trình.
- `resolve_conn_limit`: chọn giới hạn số kết nối hợp lệ nhỏ nhất ở các cấp tổ chức, cơ sở dữ liệu và vai trò; `0` hoặc giá trị âm có nghĩa là cấp này không có giới hạn hoặc kế thừa từ cấp trên. Nếu cả ba cấp đều không đặt giới hạn, trả về `0`.
- Bao gồm ba nhóm thời hạn kết thúc dạng `Instant` cho câu lệnh, giao dịch và khóa, cung cấp `effective_deadline`, `remaining_ms`, `remaining_dur` và `expired_kind`. Khi trùng nhau, thời gian chờ hết hạn của khóa được ưu tiên; thời gian chờ hết hạn của giao dịch kích hoạt trước vì cấp của nó là `FATAL`.

### Lỗi & Tiện ích

- Lỗi được phân loại. `sqlstate` tương ứng với SQLSTATE của PostgreSQL, `is_retryable` đánh dấu xung đột có thể thử lại, `to_pg_diag` chuyển đổi thành thông tin chẩn đoán để truyền qua mạng.
- Bản đồ các trường `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` trong `ErrorResponse` v3 của PostgreSQL; cung cấp `with_detail`, `with_hint`, `with_position`, `with_object` và các hàm khởi tạo cho các trường hợp lỗi thường gặp.
- `pg_err`: 269 hằng số SQLSTATE và 3.603 mẫu thông báo lỗi được tạo từ PostgreSQL 19 bởi `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` khớp thông báo bằng các đoạn văn bản nguyên văn và trả về SQLSTATE.
- `Result<T>`: một bí danh cho kết quả luôn sử dụng `Error`.
- `crc32`, `now_us`: ghi lại checksum và đồng hồ thô có độ chính xác micro giây.
