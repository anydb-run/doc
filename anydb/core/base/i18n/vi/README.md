# anydb_base

Các kiểu nền tảng dùng chung trên mọi tầng của anydb: định danh tổ chức và đối tượng, bit đặc quyền, khoảng khóa, dấu vết phiên bản, số học PostgreSQL, `Datum` sao-đẹp-zero, micro-lot cột, và lỗi thống nhất.

Tầng này chỉ phụ thuộc vào `anydb_int` và không thực hiện bất kỳ I/O nào. Các tầng trên sử dụng nó để mô tả cách ly tổ chức, ranh giới keyspace, kiểu wire và ngữ nghĩa thất bại.

`OwnedDatum`, `SqlDecimal` và các kiểu timestamp được sử dụng đồng thời bởi bộ xử lý SQL, mã hóa dòng `core/tuple` và đường giải mã `kv/tikv`. Do đó, các phụ thuộc số thập phân độ chính xác cao và thời gian vẫn được dùng chung ở cấp crate, không tách thành các feature riêng theo phương ngữ SQL.

## Cách sử dụng

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 được dành riêng cho catalog hệ thống; các org nghiệp vụ phải khác không.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Khoảng nửa mở [prefix, strinc(prefix)); prefix toàn 0xFF mở rộng đến cuối keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Số học PostgreSQL hỗ trợ NaN và vô cực dương/âm.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Lối micro-batch dạng cột lưu trữ các cột có độ rộng cố định và sử dụng một bitmap riêng để ghi nhận các giá trị null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Giao diện

### Danh tính và Quyền

- `OrgId`: định danh tổ chức loại `u64`; `SYS` có giá trị 0 và được dành riêng cho catalog hệ thống. `check_user` sẽ từ chối tổ chức hệ thống.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: định danh không gian tên và đối tượng catalog bốn cấp (`ScopeId` cung cấp cách ly phía trước cho các mẫu dùng chung chế độ A; `ColId` cũng đóng vai trò là Fory Tag ID).
- `RoleScope`: phạm vi quản trị của một vai trò — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Đây là định nghĩa duy nhất trên toàn bộ repository; `to_u8` / `from_u8` được cung cấp để mã hóa và giải mã metadata.
- `StorageEpoch`: thế hệ lưu trữ. `advance` được dùng để cắt giảm O(1) và cô lập các tác vụ cũ.
- `PrivFlag`: các bit quyền cho `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, và `MAINTAIN`, hỗ trợ các phép toán bit và tổ hợp `ALL`.

### Phân tầng lưu trữ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; đường dẫn nóng mặc định là `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: chính sách phân lớp và ghi cho `Copy`; `HOT_ONLY` là mặc định không tốn chi phí; `is_hot_only` và `allows_write` là `const fn`; cả `Cold` và `ReadOnly` đều từ chối ghi.

### Các khoảng khóa

- `KeyBound`: ba loại điểm cuối — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: khoảng nửa mở `[begin, end)`; cung cấp `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, và `fingerprint`.
- `strinc`: phần tử kế ngay sau một tiền tố; trả về `None` nếu tiền tố rỗng hoặc tiền tố toàn `0xFF`.

### Phiên bản và không gian khóa

- `Tso`: một Timestamp Oracle đơn điệu 64-bit do TiKV PD cấp phát (46 bit bậc cao là mili-giây vật lý + 18 bit bậc thấp là bộ đếm logic); cung cấp `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: xác thực ID không gian khóa cụm 24-bit cho TiKV API v2 (giới hạn trên `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` xuất ra 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` đưa ra giới hạn trên không bao gồm, trả về `[b'y']` cho không gian khóa cuối cùng để khớp với quy tắc `end_key` khác rỗng của TiKV.
- `KeyPrefix`: tiền tố khóa vật lý trong một ngăn xếp trực tiếp (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); cung cấp `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, và `range`.
- `RootScope`: phạm vi cô lập gốc cấp cụm TiKV, chứa `Default` (`"anydb"`), `Named` (được tạo qua `named`; được xác thực là khác rỗng và không chứa `'/'`), và `Id(KeyspaceId)`.

### Số và kiểu dữ liệu

- `PgNumeric`: các số thập phân hữu hạn cùng `NaN`, `Infinity`, `-Infinity`; thứ tự sắp xếp tuân theo PostgreSQL; hỗ trợ phân tích, định dạng và làm tròn nửa xa khỏi không.
- `SqlType`: các kiểu tích hợp sẵn của PostgreSQL 19, các kiểu mở rộng không dấu và độ rộng lớn (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), cộng thêm `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` của MariaDB và Oracle; `oid` / `from_oid` là hai chiều, và các kiểu mở rộng cũng mang ánh xạ OID mảng xuôi/ngược.
- `OidMap`: OID gốc của PostgreSQL và phạm vi mở rộng cố định `EXT_BASE`.

### Mô hình dữ liệu

- `Datum<'a>`: Mượn văn bản, chuỗi byte và các giá trị số để giải mã không sao chép; cũng bao gồm `Date` (số ngày kể từ mốc Unix), `Time` / `TimeTz` (micro giây), `Interval`, `Vector`, `Oid`, và `Jsonb`.
- `OwnedDatum`: Sở hữu văn bản, chuỗi byte và vector, và có thể được mượn lại dưới dạng `Datum`.
- `PgInterval`: Biểu diễn ba thành phần của kiểu `interval` trong PostgreSQL gồm tháng, ngày và micro giây, trong đó tháng và ngày là các đại lượng dựa trên lịch thay vì các khoảng thời gian cố định.
- `RowSlice<'a>`: Một hàng gộp 16 giá trị vào trong một `SmallVec`.
- `BatchChunk`: Một bộ đệm cột có độ rộng cố định, một bitmap null và `SelVec` dùng để chọn các hàng đang hoạt động; `SelVec` hỗ trợ chọn tất cả và mặt nạ bit.

### Thời gian chờ hết hạn

- `TimeoutKind`: Năm loại thời gian chờ hết hạn—câu lệnh, giao dịch, rảnh trong giao dịch, chờ khóa và phiên rảnh. `sqlstate` và `message` ánh xạ tới SQLSTATE và văn bản thông báo gốc của PostgreSQL 19; `is_fatal` phân biệt `ERROR` với `FATAL`.
- `TimeoutCeiling`: Một giới hạn cứng được áp đặt ở cấp tổ chức, cơ sở dữ liệu hoặc vai trò. `strict_multi_org` cung cấp giá trị mặc định cho cô lập đa tổ chức; `0` có nghĩa là không có giới hạn ở cấp đó. `validate_child` từ chối một cài đặt ở cấp con lỏng lẻo hơn cấp cha của nó; `validate_explicit_set` từ chối cả các giá trị ngoài phạm vi và giá trị `0` được chỉ định rõ ràng khi cấp cha khác không (sử dụng `RESET` để kế thừa thay thế); `clamp_to` siết chặt các cài đặt hiện có tại thời điểm chạy theo giới hạn của cấp cha.
- `TimeoutCfg`: Giá trị thời gian chờ hết hạn do phiên yêu cầu; `0` có nghĩa là không được yêu cầu và không thể vượt qua bất kỳ giới hạn nào khác không.
- `EffectiveTimeout`: `resolve` chọn giá trị nhỏ nhất khác không trong bốn cấp: yêu cầu của phiên, tổ chức, cơ sở dữ liệu và vai trò; `lock_ttl_cap_ms` chỉ được xác định bởi ba cấp sau, không có giới hạn chung ở cấp quy trình.
- `resolve_conn_limit`: Chọn giới hạn kết nối hiệu dụng nhỏ nhất giữa các cấp tổ chức, cơ sở dữ liệu và vai trò; `0` hoặc giá trị âm có nghĩa là không có giới hạn hoặc kế thừa ở cấp đó. Nếu không có cấp nào trong ba cấp đặt giới hạn, hàm trả về `0`.
- `TimeoutBudget`: Ba bộ thời hạn `Instant` cho câu lệnh, giao dịch và khóa, cung cấp `effective_deadline`, `remaining_ms`, `remaining_dur` và `expired_kind`. Khi có xung đột, thời gian chờ hết hạn của khóa được ưu tiên; thời gian chờ hết hạn của giao dịch được hiển thị trước vì chúng là `FATAL`.

### Lỗi & Tiện ích

- `Error`: Các lỗi được phân loại. `sqlstate` ánh xạ tới SQLSTATE của PostgreSQL, `is_retryable` đánh dấu các xung đột có thể thử lại, và `to_pg_diag` chuyển đổi thành một chẩn đoán trên đường truyền.
- `PgDiag`: Ánh xạ các trường `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` của `ErrorResponse` phiên bản 3 của PostgreSQL; cung cấp `with_detail`, `with_hint`, `with_position`, `with_object` và các hàm khởi tạo cho các trường hợp lỗi phổ biến.
- `pg_err`: 269 hằng số SQLSTATE và 3.603 mẫu thông báo lỗi được tạo từ PostgreSQL 19 bởi `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` khớp các thông báo theo các đoạn văn bản nguyên văn và trả về SQLSTATE.
- `Result<T>`: Một bí danh kết quả luôn sử dụng `Error`.
- `crc32`, `now_us`: Ghi nhận các checksum bản ghi và một đồng hồ có độ phân giải thô ở mức micro giây.
