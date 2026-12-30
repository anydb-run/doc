# anydb_partition

Tầng phân vùng khai báo thức của anydb.

`RANGE`, `LIST`, `HASH` và phân vùng con đa tầng cùng dùng chung một mục lục phân vùng. Mỗi phân vùng có `phys_table_id` độc lập; `DROP PARTITION` chỉ cần hủy một khoảng vật lý, thời gian thực thi không phụ thuộc số dòng lịch sử.

Cắt phân vùng không phụ thuộc vào `TypePartitionTableScan` mà TiKV chưa thực hiện: bộ lập kế hoạch trước tiên cắt bỏ theo tiên đề, sau đó triển khai các phân vùng bị ảnh hưởng thành `Append` song song có giới hạn. Định tuyến phạm vi là tìm kiếm nhị phân trên các ranh giới liên tục, định tuyến danh sách là một lần tra cứu bộ thể chuẩn hóa, định tuyến băm là một lần tra cứu modulo.

`UPDATE` xuyên phân vùng cấm commit một pha khi bảng vật lý nguồn và đích khác nhau, thống nhất đi qua một giao dịch Percolator. Làm mới view vật hóa và bảo trì tăng lượng CDC xem trong `anydb_ddl`.

## Sử dụng

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Khi chỉ khớp một phân vùng thì chỉ phát một lần quét; khi khớp hàng vạn phân vùng thì cửa sổ vẫn không vượt ngân sách.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Giao diện

### Mục lục phân vùng

- `SchemeCfg`, `PartitionScheme::new`: khai báo khóa phân vùng, chiến lược và danh tính bảng gốc; kiểm tra độ rộng biên, kiểu và sự trùng lặp khi xây dựng.
- `PartitionMeta`: tên phân vùng, mã bảng logic, mã bảng vật lý, ghi đè `TierPolicy` tùy chọn và trạng thái vòng đời.
- `PartitionDirectory::route`: định tuyến đến phân vùng lá theo khóa phân vùng của mỗi tầng, dùng cho `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: cắt bỏ theo `PartPred`, trả về danh sách phân vùng lá sắp theo thứ tự phạm vi; phân vùng `Detached` bị loại trừ tự động.
- `PartitionDirectory::attach`, `create_default`: quét các dòng tồn tại của phân vùng `DEFAULT` trước khi thêm phân vùng mới; từ chối nếu va chạm biên mới hoặc phân vùng tường minh.
- `PartitionDirectory::set_tier_policy`: ghi đè chiến lược cấp bảng theo từng phân vùng; phân vùng `Hash`
- `begin_detach`, `poll_detach`, `drop_partition`: rút hai pha; trước tiên từ chối ghi mới và chờ các giao dịch cũ của mỗi bảng vật lý lá dưới phân vùng đó và cây con của nó xả hết, sau đó hủy các bảng vật lý này, có thể gọi lặp lại khi thất bại.
- `PartitionDirectory::publication_identity`: khi `publish_via_partition_root` là true, số bảng logic lấy bảng gốc, số bảng vật lý luôn trỏ đến phân vùng lá.

### Fan-out và dừng sớm có thứ tự

- `FanoutBudget`: bao gói cửa sổ tự thích ứng của `kv/flow`, `max_in_flight` quyết định giới hạn song song tối đa của một cửa sổ.
- `AppendPlan::execute`: đệ trình quét theo cửa sổ, host thực thi song song trong cửa sổ, số cửa sổ tăng tuyến tính theo số phân vùng, đồng thời số quét đang xử lý luôn giữ có giới hạn.
- `AppendPlan::execute_stream`: mỗi khi hoàn thành một trang, ngay lập tức giao cho người gọi tiêu thụ, không giữ lại các dòng phân vùng lịch sử; khi callback trả về `ControlFlow::Break`, dừng ngay, không quét tiếp các phân vùng sau, và kiểm tra ngân sách câu lệnh ở đầu mỗi vòng cửa sổ.
- `OrderedAppendPlan`: khi `ORDER BY` bắt đầu bằng khóa phân vùng phạm vi đầy đủ và không có lược đồ lọc phần dư thì quét theo thứ tự phân vùng và dừng sớm; phân vùng mặc định, chiến lược không phải phạm vi hoặc sắp xếp không căn chỉnh tự động quay về `Append` thường. Trang ngắn chưa dùng hết được coi là vi phạm hợp đồng host.

### Di chuyển hàng giữa các phân vùng

- `MovePlan`: đường dẫn nguồn/đích, khóa phân vùng hai tầng, hàng cũ và hàng mới cùng các mục chỉ mục, ràng buộc duy nhất cần kiểm tra lại.
- `move_row`: khóa hàng cũ và xác nhận giá trị khớp với hàng cũ trong kế hoạch, xóa hàng cũ cùng chỉ mục, xác nhận biên đích và ràng buộc duy nhất, chèn hàng mới cùng chỉ mục, kích hoạt `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` và `RETURNING` theo thứ tự PostgreSQL; sự kiện `BEFORE UPDATE` đồng thời mang giá trị OLD và NEW. Khi giá trị khóa không khớp trả về `40001`, tránh di chuyển hàng đã bị sửa đồng thời.
- Khi bảng vật lý nguồn và đích khác nhau, `MoveTxnReq::forbid_one_pc` luôn true; backend vẫn báo lỗi khi nhận giao dịch một pha.
- `MoveHost`: vai trò host `!Send` cho việc khóa trong giao dịch, đọc/ghi hàng và chỉ mục, dò tra duy nhất, trigger.
