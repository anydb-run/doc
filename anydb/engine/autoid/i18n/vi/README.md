# anydb_autoid

Cơ chế phân bổ ID tự tăng thích ứng và cửa sổ bộ nhớ có giới hạn của anydb.

Mỗi chuỗi giữ trong bộ nhớ một khoảng ID đã nhận, các lệnh chèn thông thường không cần truy cập TiKV nữa; chỉ khi cửa sổ cạn kiệt mới thực hiện một lần cập nhật có điều kiện để nhận khoảng tiếp theo. Bước khởi đầu là 8, nếu cạn kiệt trong vòng 1 phút sẽ nhân đôi, sau khi hết thời gian rảnh sẽ thu hẹp theo mức sử dụng thực tế, vừa giúp các lệnh chèn hàng loạt duy trì ít RPC, vừa giảm thiểu khoảng trống sau khi khởi động lại hoặc bị loại bỏ.

Cửa sổ được lưu trữ trong LRU có dung lượng cố định, mỗi lõi có thể giữ tối đa `65536` chuỗi, do đó số lượng tenant tăng lên không làm tăng bộ nhớ heap.

## Cách sử dụng

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Khi thử lại do xung đột với ID cuối cùng chưa tiêu thụ, sẽ thu hồi tại chỗ mà không để lại khoảng trống.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // INSERT nhiều hàng sẽ nhận một khoảng liên tục trong một lần.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` do bên gọi truyền vào, trong kiểm thử có thể kiểm soát chính xác ranh giới TTL; môi trường sản xuất sử dụng đồng hồ mili giây đơn điệu.

## Giao diện

### Cửa sổ và bước

- `AutoIdKey`: được tạo bằng `AutoIdKey::system(kind, tenant_id, db_id)` hoặc `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; chuỗi cột mã hóa số bảng 31 bit và số cột 32 bit vào `seq_id`, trường định danh hệ thống dùng bit cao nhất để đánh dấu. `from_raw(tenant_id, db_id, seq_id)` tái tạo cùng một khóa từ bộ ba được giải mã từ `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` tương ứng với chuỗi SQL; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` tương ứng với các trường định danh toàn cục của cụm.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Khi khởi động lạnh, `step = 8`; nếu cửa sổ cạn kiệt trong khoảng TTL, `step = (step * 2).min(max_step)`.
- Khi TTL hết hạn nhưng cửa sổ chưa cạn kiệt, các ID còn lại sẽ bị loại bỏ: ID chưa tiêu thụ hoặc rảnh rỗi quá hai TTL sẽ được đặt lại thành 8; nếu đã tiêu thụ quá nửa thì giữ nguyên bước để tránh dao động quanh ngưỡng; ngược lại sẽ thu hẹp một bậc theo `used.next_power_of_two()`.
- Mỗi lần nhận đều được giới hạn theo `type_max - current`, tuyệt đối không vượt quá giới hạn của kiểu cột; khi thực sự cạn kiệt sẽ trả về `AutoIdErr::Overflow`, SQLSTATE là `22003`.

### Bộ nhớ đệm có giới hạn

- `BoundedAutoIdCache`: các khe của `hio_slab::Slab`, danh sách liên kết hai hướng xâm nhập `u32` và chỉ mục `ihash::HashMap`; việc tìm trúng, chèn và loại bỏ đều có độ phức tạp O(1).
- Đăng ký `hio::try_register_reclaim`, khi áp lực bộ nhớ sẽ cắt giảm xuống còn một nửa dung lượng; `reclaim(target_cnt)` cho phép chủ động cắt giảm.
- `sweep_expired(now_ms)` dọn dẹp các cửa sổ rảnh rỗi; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` dùng để vô hiệu hóa khi DROP và DDL từ xa, `clear()` xóa toàn bộ bộ nhớ đệm.
- Việc phân bổ đồng thời cùng một khóa nóng được hợp nhất thành một RPC lưu trữ thông qua `SingleFlight` cục bộ, các bên chờ sẽ chia sẻ cửa sổ mới.

### Hàng loạt và vòng đời

- `alloc_batch(key, kind, count, now_ms)`: khi bộ nhớ đệm còn đủ sẽ trực tiếp chia nhỏ; nếu không đủ sẽ nhận một lần theo `step.max(count.next_power_of_two()).max(count)`, đảm bảo trả về khoảng liên tục và tăng nghiêm ngặt; khi dư lượng của kiểu không đủ sẽ trả về `Overflow`, đồng thời giữ lại các ID còn lại trong bộ nhớ đệm cho việc phân bổ đơn hàng.
- `try_rollback_last(key, allocated_id)`: chỉ khi ID đó vẫn là giá trị đã giao cuối cùng trong cửa sổ cục bộ mới hoàn tác `next`, dùng cho việc thử lại `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: đẩy mực nước lưu trữ lên một cách đơn điệu, đồng thời đồng bộ hóa cửa sổ cục bộ với mực nước được trả về; sau các lệnh `INSERT`, `setval`, `RESTART` tường minh sẽ không xảy ra xung đột. Đích của cửa sổ cục bộ được nâng lên tương ứng với mực nước, khi đạt đến giới hạn của kiểu sẽ không phát đi các yêu cầu lưu trữ không cần thiết nữa.

### Lưu trữ

- Khóa là `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: trên `SYS_AUTOID` thực hiện đọc trước ghi sau với cùng một `start_ts`, hàng thiếu sử dụng `Assertion::NotExist`, hàng tồn tại sử dụng `Assertion::Exist`; sau xung đột sẽ thử lại với độ trễ dao động có giới hạn từ 1–16 mili giây, tối đa 16 vòng, nếu cạn kiệt sẽ trả về `40001`.
- `AutoIdStore::fetch_add_budget`: truyền `TimeoutBudget` của câu lệnh từ bên gọi vào quá trình đọc, ghi trước và commit, kiểm tra thời hạn trước mỗi vòng, nếu hết hạn sẽ trả về `57014`.
- `MemAutoIdStore`: triển khai bằng bộ nhớ đơn luồng, dùng cho kiểm thử và chạy trên một máy duy nhất; `pause_next_fetch()` là điểm móc kiểm thử tất định chỉ được triển khai trong bộ nhớ.
- `SysIdAllocator`: cung cấp khả năng phân bổ số bảng, lược đồ, chế độ xem, chuỗi, OID, số hàng, số tài liệu GIN, số tác vụ GC và số công việc DDL trên cùng một bộ nhớ đệm cửa sổ thích ứng; tất cả các nút không trạng thái đều chia sẻ cùng một hàng mực nước.
