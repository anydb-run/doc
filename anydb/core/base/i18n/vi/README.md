# anydb_base

Các kiểu cơ sở dùng chung cho mọi tầng của anydb: định danh tenant và đối tượng, bit quyền, khoảng khóa, dấu phiên bản, số PostgreSQL, `Datum` sao chép không, vi lô cột và lỗi thống nhất.

Nó chỉ phụ thuộc vào `anydb_int`, không thực hiện IO. Tầng trên dùng nó để mô tả cô lập tenant, ranh giới không gian khóa, kiểu trực tuyến và ngữ nghĩa thất bại.

`OwnedDatum`, `SqlDecimal` và các kiểu dấu thời gian được sử dụng đồng thời bởi công cụ SQL, mã hóa hàng `core/tuple` và đường giải mã `kv/tikv`; do đó, phụ thuộc thập phân độ chính xác cao và thời gian được chia sẻ ở cấp crate, không tách đặc tính theo phương ngôn SQL.

## Sử dụng

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant số 0 được dành riêng cho thư mục hệ thống; tenant nghiệp vụ phải khác không.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Khoảng bán mở [prefix, strinc(prefix)); tiền tố toàn 0xFF kéo dài đến cuối không gian khóa.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric hỗ trợ NaN và vô cùng dương, âm.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Vi lô cột lưu trữ các cột có độ rộng cố định và dùng bitmap riêng để ghi nhận giá trị rỗng.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Giao diện

### Định danh và quyền

- `TenantId`: định danh tenant `u64`, `SYS` là 0 và được dành riêng cho thư mục hệ thống; `check_user` từ chối tenant hệ thống.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: định danh không gian tên bốn cấp và đối tượng thư mục (`ScopeId` dùng để cô lập tiền tố mẫu chia sẻ trong Mode A, `ColId` đồng thời dùng làm Fory Tag ID).
- `RoleScope`: phạm vi hành chính của vai trò, gồm `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; định nghĩa duy nhất trong toàn kho, `to_u8` / `from_u8` dùng cho mã hóa/giải mã siêu dữ liệu.
- `StorageEpoch`: thế hệ lưu trữ, `advance` dùng để cắt ngắn và cô lập các tác vụ cũ trong O(1).
- `PrivFlag`: các bit quyền `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, hỗ trợ phép toán bit và tổ hợp `ALL`.

### Phân tầng lưu trữ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; đường nóng mặc định là `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: chính sách phân tầng và ghi của `Copy`, `HOT_ONLY` là giá trị mặc định không tốn chi phí, `is_hot_only` và `allows_write` là `const fn`; `Cold` hoặc `ReadOnly` đều từ chối ghi.

### Khoảng khóa

- `KeyBound`: ba loại điểm cuối `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: khoảng bán mở `[begin, end)`, cung cấp `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` và `fingerprint`.
- `strinc`: phần kế tiếp ngay sát của tiền tố; tiền tố rỗng hoặc tiền tố toàn `0xFF` trả về `None`.

### Phiên bản và không gian khóa

- `Tso`: Timestamp Oracle đơn điệu 64 bit do TiKV PD cấp phát (46 bit cao là mili giây vật lý + 18 bit thấp là bộ đếm logic), cung cấp `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: xác minh keyspace ID 24-bit của TiKV API v2 (giới hạn trên `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` xuất ra 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` đưa ra giới hạn trên loại trừ, keyspace cuối cùng trả về `[b'y']` để khớp với quy tắc `end_key` khác rỗng của TiKV.
- `KeyPrefix`: tiền tố khóa vật lý được lưu trữ trong ngăn xếp nội tuyến (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), cung cấp `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` và `range`.
- `RootScope`: miền cô lập cấp cụm TiKV, bao gồm `Default` (`"anydb"`), `Named` (được tạo bởi `named` và kiểm tra khác rỗng, không chứa `'/'`) và `Id(KeyspaceId)`.

### Số và kiểu

- `PgNumeric`: thập phân hữu hạn cộng với `NaN`, `Infinity`, `-Infinity`, thứ tự sắp xếp tuân theo PostgreSQL; hỗ trợ phân tích, định dạng và làm tròn bán rời xa không.
- `SqlType`: các kiểu tích hợp sẵn của PostgreSQL 19, các kiểu mở rộng không dấu và độ rộng cao (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), cùng với `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` của MariaDB và Oracle; ánh xạ hai chiều `oid` / `from_oid`, các kiểu mở rộng đồng thời cung cấp ánh xạ thuận và nghịch của OID mảng.
- `OidMap`: OID gốc của PostgreSQL và khoảng mở rộng cố định `EXT_BASE`.

### Mô hình dữ liệu

- `Datum<'a>`: mượn văn bản, chuỗi byte và số, giải mã sao chép không; ngoài ra còn có `Date` (số ngày kể từ kỷ nguyên Unix), `Time` / `TimeTz` (micro giây), `Interval`, `Vector`, `Oid` và `Jsonb`.
- `OwnedDatum`: sở hữu văn bản, chuỗi byte và vector, có thể cho mượn lại dưới dạng `Datum`.
- `PgInterval`: biểu diễn ba phần tháng, ngày và micro giây của `interval` trong PostgreSQL; tháng và ngày là đại lượng lịch chứ không phải khoảng thời gian cố định.
- `RowSlice<'a>`: Hàng gộp liền kề 16 giá trị trong `SmallVec`.
- `BatchChunk`: Đệm cột độ rộng cố định, bitmap giá trị rỗng và `SelVec` chọn hàng đang hoạt động; `SelVec` hỗ trợ chọn tất cả và mặt nạ bit.

### Hết thời gian chờ

- `TimeoutKind`: Năm loại hết thời gian chờ: câu lệnh, giao dịch, rảnh trong giao dịch, chờ khóa và phiên rảnh; `sqlstate` và `message` tương ứng SQLSTATE và văn bản gốc của PostgreSQL 19, `is_fatal` phân biệt `ERROR` và `FATAL`.
- `TimeoutCeiling`: Giới hạn cứng áp dụng ở bất kỳ tầng nào trong số người thuê, cơ sở dữ liệu hoặc vai trò; `strict_multi_tenant` cung cấp giá trị mặc định cho cô lập đa người thuê; `0` có nghĩa là tầng đó không đặt giới hạn. `validate_child` từ chối cấu hình tầng con rộng hơn tầng cha, `validate_explicit_set` khi tầng cha khác không cũng từ chối cả giá trị vượt ngưỡng lẫn giá trị `0` chỉ định rõ (chuyển sang `RESET` để kế thừa), `clamp_to` siết chặt cấu hình hiện có theo tầng cha tại thời điểm chạy.
- `TimeoutCfg`: Giá trị hết thời gian chờ do phiên yêu cầu, `0` có nghĩa là chưa yêu cầu, không thể vượt qua bất kỳ giới hạn khác không nào.
- `EffectiveTimeout`: `resolve` lấy giá trị nhỏ nhất khác không trong bốn tầng: yêu cầu của phiên, người thuê, cơ sở dữ liệu và vai trò; `lock_ttl_cap_ms` chỉ do ba tầng sau quyết định, không tồn tại giới hạn toàn cục ở cấp tiến trình.
- `resolve_conn_limit`: Lấy giới hạn kết nối hiệu dụng nhỏ nhất trong ba tầng người thuê, cơ sở dữ liệu và vai trò; `0` và số âm có nghĩa là tầng đó không giới hạn hoặc kế thừa, nếu cả ba tầng đều không đặt giới hạn thì trả về `0`.
- `TimeoutBudget`: Ba nhóm thời hạn kết thúc dạng `Instant` cho câu lệnh, giao dịch và khóa, cung cấp `effective_deadline`, `remaining_ms`, `remaining_dur` và `expired_kind`; khi bằng nhau thì khóa được ưu tiên, hết thời gian chờ giao dịch được báo trước do `FATAL`.

### Lỗi và công cụ

- `Error`: Lỗi phân loại, `sqlstate` ánh xạ SQLSTATE của PostgreSQL, `is_retryable` đánh dấu xung đột có thể thử lại, `to_pg_diag` chuyển thành chẩn đoán trực tuyến.
- `PgDiag`: Ánh xạ các trường `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` của `ErrorResponse` v3 trong PostgreSQL, cung cấp `with_detail`, `with_hint`, `with_position`, `with_object` và các hàm khởi tạo cho lỗi thường gặp.
- `pg_err`: 269 hằng số SQLSTATE và 3603 mẫu thông báo lỗi được sinh từ PostgreSQL 19 bởi `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` khớp thông báo theo đoạn văn tự và trả về SQLSTATE.
- `Result<T>`: Bí danh kết quả luôn dùng `Error`.
- `crc32`, `now_us`: Kiểm tra tính toàn vẹn và đồng hồ thô ở độ phân giải micro giây.
