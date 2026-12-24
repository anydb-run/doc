# anydb_ddl

Tầng DDL trực tuyến và làm mới view vật chất của anydb.

`DdlJob` được phân tán theo `hash64(org_id)` sang nhiều shard của `SYS_DDL_JOB`; thao tác `CREATE`, `ALTER`, `DROP` của các tổ chức khác nhau dùng key riêng, không có khóa toàn cục, cũng không có hàng nóng.

`TRUNCATE` và `DROP TABLE` chỉ thực hiện trong một giao dịch catalog: trao đổi số bảng vật lý hoặc phạm vi, tháo bỏ mô tả bảng, và ghi các khoảng hàng cũ cùng toàn bộ khoảng chỉ mục vào hàng đợi GC. Việc hủy khoảng do `GcCoordinator` của mỗi Keyspace điều phối: chỉ khi cả điểm an toàn GC của PD API v2 lẫn điểm an toàn dịch vụ đều vượt qua `drop_ts` mới gọi `unsafe_destroy_range`, do đó thời gian xử lý phía trước không phụ thuộc vào kích thước bảng.

`CREATE INDEX` được thực hiện qua bốn giai đoạn `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: từ `WriteOnly` trở đi, ghi mới sẽ duy trì chỉ mục; trong `WriteReorg`, lấp đầy ngược các hàng hiện có theo giao dịch có giới hạn; chỉ `Public` mới hiển thị với bộ tối ưu; tiến độ mỗi giai đoạn đều được ghi vào `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <hằng>` chỉ cập nhật `ColumnMeta::default_val` và tăng `table_version`; phía đọc tự điền giá trị theo mặc định cho cột, không cần quét. Các giá trị mặc định dễ thay đổi như `random()`, dãy số… được chuyển thành lấp đầy ngược theo lô có giới hạn.

`ALTER TABLE` chỉ viết lại mô tả catalog và ánh xạ OID, không được thay đổi số bảng vật lý hay phạm vi; muốn thay đổi danh tính vật lý phải dùng `TRUNCATE`.

Bảng Mode A dùng Region chia sẻ sử dụng `StaleRead(target_ts)` kết hợp ghi ngược chênh lệch giao dịch, không đóng băng Region; chỉ bảng vật lý độc quyền mới gọi flashback cấp Region khi được quản trị viên ủy quyền và `target_ts >= gc_safe_point`.

View vật chất hỗ trợ làm mới toàn bộ bằng cách thay bảng theo cách atomic, và làm mới đồng thời dựa trên ngoại kết nối theo khóa duy nhất. Làm mới đồng thời đọc phân trang hai phía snapshot theo khóa duy nhất, ghi nhận sự khác biệt tối thiểu theo giao dịch có giới hạn, không nạp toàn bộ bất kỳ snapshot nào vào bộ nhớ. Duy trì tăng trưởng qua CDC chỉ chấp nhận truy vấn có thể duy trì bằng đại số, và dùng giấy phép đơn người ghi `SYS_IVM_LEASE` để cách ly làm mới trên nhiều nút.

Mọi ghi catalog đều commit cùng giao dịch với `commit_ts`; các thay đổi cấu trúc mà CDC quan sát được và DML được xếp theo đúng thứ tự commit.

## Sử dụng

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL của cùng một tổ chức được xử lý tuần tự, các shard khác không bị ảnh hưởng.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Giao diện

### Hàng đợi phân shard

- `DdlQueue::new`, `shard_of`: băm theo tổ chức để phân về shard cố định.
- `DdlQueue::submit`, `next`, `pending`, `complete`: ghi, đọc và xóa tác vụ trong shard.
- `DdlQueue::try_lease`: giữ giấy phép cho một shard; các shard khác nhau có thể được giữ giấy phép đồng thời.

### Xây dựng lại bảng và thu hồi

- `DdlExecutor::truncate_table`: Mode B phân bổ số bảng vật lý mới, Mode A tiến triển phạm vi, trả về tác vụ GC tương ứng với khoảng cũ.
- `DdlExecutor::drop_table`: tháo bỏ mô tả bảng và ánh xạ OID, đăng ký toàn bộ khoảng.
- `DdlExecutor::alter_table`: tăng phiên bản bảng và viết lại mô tả cùng ánh xạ OID theo cách atomic; thay đổi danh tính vật lý sẽ bị từ chối.
- `DdlExecutor::create_index`: xây dựng chỉ mục trực tuyến, trả về mô tả cuối cùng, số hàng đã lấp đầy, `job_id` và shard; khi thất bại, đánh dấu tác vụ là `Failed`, các giai đoạn đã commit có thể chạy tiếp dựa vào đó.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP`, `TRUNCATE` khi commit sẽ đặt về không bộ đếm byte logic của bảng tương ứng, phía tính phí không cần chờ đối soát trôi dạt.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: chỉ xóa khoảng sau khi điểm an toàn đã vượt qua `drop_ts`.
- `GcQueue::acquire_lease`: lấy hoặc gia hạn giấy phép bằng so-sánh-và-ghi trên hàng catalog; khi cạnh tranh đồng thời, chỉ một core thành công, giấy phép hết hạn được cách ly bằng `lease_epoch` cao hơn.
- `prefix_next`, `table_range`: cận trên của khoảng không tràn, khi gặp `i64::MAX` thì kết thúc bằng `b'u'`.

### Cột và khôi phục

- `DdlExecutor::add_column`: giá trị mặc định hằng ghi thẳng vào catalog; giá trị mặc định dễ thay đổi trả về `BackfillJob`.
- `DdlExecutor::run_backfill`: chia nhỏ tác vụ quét theo cache Region cục bộ, viết lại các hàng hiện có theo từng lô; yêu cầu gắn thuộc tính `not_fill_cache` và nguồn `internal_ddl`, khi xung đột ghi thì thu nhỏ lô và thử lại, giữa các vòng lặp phối hợp nhường lịch trình, tổng thể bị ràng buộc bởi `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: quét `StaleRead` kết hợp ghi ngược chênh lệch, hàng và toàn bộ chỉ mục thứ cấp được khôi phục trong cùng một giao dịch, không đóng băng Region.
- `DdlExecutor::flashback_isolated`: sau khi kiểm tra ủy quyền quản trị viên và điểm an toàn, gọi `RegionFlashbackHook`.
- `load_table`: đọc mô tả bảng mới nhất theo key đối tượng catalog.

### View vật chất và duy trì tăng trưởng

- `MatView`: định danh view, tên, bảng vật lý hiển thị, thế hệ làm mới đơn điệu, đã lấp đầy hay chưa và danh sách chỉ mục duy nhất ứng viên; `MatView::new` tạo view đã lấp đầy, `MatView::new_without_data` tạo view chưa lấp đầy.
- `UniqueIndex`, `UniqueIndexSpec`: mô tả chỉ mục duy nhất cần cho làm mới đồng thời; chỉ chỉ mục duy nhất trên cột đơn giản, hợp lệ, không một phần, không trì hoãn, không phải biểu thức mới dùng được để khớp sự khác biệt.
- `validate_concurrent`: từ chối làm mới đồng thời trên view chưa lấp đầy hoặc thiếu chỉ mục duy nhất phù hợp, trả về `55000`.
- `refresh_full`: trao đổi `phys_table_id` theo cách atomic, chuyển khoảng bảng cũ cho `DestroyHost` thu hồi trì hoãn, và tăng thế hệ làm mới.
- `refresh_concurrently`: đọc có trang theo khóa duy nhất trên bản ảnh cũ và mới, ghi nhận chênh lệch tối thiểu bằng giao dịch có giới hạn; `begin_refresh` trước tiên giữ hàng rào làm mới theo view, bản làm mới đồng thời thứ hai nhận thẳng `RefreshEpochChanged`, nếu lỗi giữa chừng thì giải phóng hàng rào và đánh dấu view cần tải lại toàn bộ, tránh để bảng hiển thị ở lại trạng thái nửa làm mới không có đánh dấu.
- `MatViewHost`: vai trò vật chủ cho việc đổi bảng, mốc thời gian đọc dùng chung, quét bản ảnh có trang, áp dụng chênh lệch trong giao dịch đơn, giữ hàng rào làm mới và giải phóng khi lỗi; áp dụng chênh lệch bắt buộc phải kiểm tra `expected_phys_table_id` và `expected_refresh_epoch`.
- `ViewShape`, `action_for`: xác định truy vấn có thể duy trì tăng dần hay không; lọc-chiếu đơn bảng, kết nối trong theo khóa chính-ngoài có giới hạn cùng `COUNT`/`SUM`/`AVG` tạo ra `Delta`, các trường hợp còn lại quay về làm mới toàn bộ.
- `ivm_lease_key`: thuê bao duy trì tăng dần nằm trong `SYS_IVM_LEASE`, khóa được cấu thành từ tổ chức, cơ sở dữ liệu và view.
- `acquire`, `renew`, `mark_applied`, `release`: duy trì thuê bao bằng cơ chế so-sánh-rồi-ghi; `acquire` từ chối sentinel chủ sở hữu bằng 0 (trả về `22023`), thuê bao hết hạn được tiếp quản bằng epoch cao hơn, người ghi cũ bị rào ở lần ghi tiếp theo.
