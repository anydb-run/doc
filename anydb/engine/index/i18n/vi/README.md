# anydb_index

Chỉ mục thứ cấp, giá trị cụm, chỉ mục vector và lấp đầy trực tuyến của anydb.

Mã hóa khóa-giá trị tuân thủ chính xác TiKV 9 `IndexScanExecutor`: chỉ mục cụm duy nhất ghi vào `IndexValueForClusteredIndexVersion1`, chỉ mục thông thường nối handle vào cuối khóa, `NULLS DISTINCT` và `NULLS NOT DISTINCT` của PostgreSQL đều có ngữ nghĩa xác định. Chỉ mục một phần và chỉ mục biểu thức được đánh giá cục bộ trước khi ghi, cột bao phủ `INCLUDE` lưu giá trị cục bộ, do `KvScan` giải mã mà không đẩy xuống TiKV.

Chỉ mục vector cung cấp bảng kề KV và bố cục nhị phân `VectorFloat32`, phân vùng theo `[0x04, scope]` của Mode A, hỗ trợ tìm kiếm L2, cosin và tích vô hướng. Xây dựng chỉ mục trực tuyến sử dụng máy trạng thái `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, chỉ có `Public` hiển thị được với trình tối ưu.

## Sử dụng

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Giải mã thành cột khóa, cột INCLUDE và handle, không cần truy vấn lại bảng.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Giao diện

### Khóa và giá trị

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` cố định tám byte; `Common` (bao gồm tất cả bảng Mode A) sử dụng tiêu đề có phiên bản `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: dựa vào `UNIQUE NULLS [NOT] DISTINCT` để quyết định có nối handle và đánh dấu giá trị hay không; `IndexSpec::key_of` chỉ mã hóa khóa, phục vụ cho xóa và tái sử dụng chỉ mục bao phủ.
- `IndexSpec` lưu đệm tiền tố khóa chung khi sử dụng lần đầu, các mục và giải mã sau đó không kiểm tra lại bố cục.
- `IndexSpec::decode`: khôi phục cột khóa, cột `INCLUDE` và handle.
- `supports_tikv_index_pushdown`: trả về `false` khi có cột `INCLUDE`.

### Chỉ mục một phần và chỉ mục biểu thức

- `ExprPlan`: được biên dịch từ byte trong catalog bởi `compile_expr`, tái sử dụng đánh giá IR phẳng của `anydb_expr`.
- `Maintainer::on_update`: khi mệnh đề điều kiện thay đổi giữa `false/NULL <-> true`, chỉ thêm hoặc xóa mục tương ứng.

### Chỉ mục vector

- `KvHnsw`: khoảng khóa của hàng kề, hàng vector, hàng bia mộ và hàng đợi chờ gộp, phạm vi Mode A cách ly tự nhiên.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: ghi, gộp, bia mộ và tìm kiếm; tìm kiếm trên đồ thị thưa dùng lân cận hữu hạn để bổ sung, không thoái hóa thành quét toàn bộ vector.
- `KvHnswIndex::with_logical_prefix`: thay tiền tố bảng vật lý SQL bằng tiền tố logic của bên gọi, cho các engine không phải SQL như Valkey Search dùng chung cùng một triển khai trong vùng tổ chức và thu hồi độc lập.
- `KvHnswIndex::with_hnsw_params`: chỉ định `M` và `EF_CONSTRUCTION` sử dụng khi ghi hàng cấu hình lần đầu.
- `UpperLayerCache`: bộ đệm chỉ đọc hàng kề dựa trên `BoundedLru`; khi hit không đọc thêm hàng bia mộ, gộp chỉ làm hết hạn các khóa bị ghi đè.

### Lấp đầy trực tuyến

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: dựa vào trạng thái để quyết định có duy trì ghi và xóa hay không.
- `write_reorg_batch`: ghi một số lượng hữu hạn mục lịch sử trong một giao dịch TiKV; khi một pha commit trả về `one_pc_commit_ts` thì kết thúc trực tiếp, không gửi bổ sung `Commit`. Hai pha commit lấy giá trị lớn hơn giữa `min_commit_ts` và `tso`, commit thất bại sẽ cố gắng rollback khóa. Mục xuống cấp `NULLS DISTINCT` không còn gắn thêm `Assertion::NotExist`, lấp đầy lặp lại không nhận nhầm xung đột duy nhất.
