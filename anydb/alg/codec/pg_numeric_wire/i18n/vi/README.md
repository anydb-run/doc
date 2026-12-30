# Mã hóa và giải mã số thập phân sang dạng nhị phân

Chuyển đổi giữa định dạng số nhị phân và hệ số thập phân trong PostgreSQL. Chỉ đọc/ghi nội dung trường, tiền tố độ dài do bên gọi xử lý. Các hệ số nguyên thường được nhóm trực tiếp trên ngăn xếp, giải mã sử dụng lại dữ liệu đầu vào, chỉ khi vượt quá phạm vi số nguyên mới xây dựng chuỗi thập phân.

Gói này xử lý `NUMERIC`. Ngày, giờ và khoảng thời gian được xử lý bởi [pg_temporal_wire](../../../pg_temporal_wire) trong cùng một vùng làm việc. Việc chuyển đổi kiểu cơ sở dữ liệu và ánh xạ lỗi giao thức được giữ lại trong `db/pg/proto`.

## Cách sử dụng

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Nhân hệ số với 10 mũ bậc độ lệch âm để có được giá trị thực tế. `write_i128` chấp nhận bậc độ lệch không âm, `write_coefficient` chấp nhận chuỗi số nguyên thập phân có thể kèm dấu dương hoặc âm, đồng thời hỗ trợ bậc độ lệch âm. `Special::write` ghi các giá trị không phải số hoặc vô cùng dương/âm. Việc ghi được nối tiếp vào buffer hiện có; khi tham số không hợp lệ, nội dung gốc được giữ nguyên.

`Numeric::decode` kiểm tra toàn bộ dữ liệu, trả về hệ số nguyên và bậc độ lệch, văn bản thập phân chính xác hoặc giá trị đặc biệt. Bậc độ lệch hiển thị tối đa là 16383, trọng số là số nguyên short có dấu, số lượng nhóm là số nguyên short không dấu. Các byte dư, nhóm không hợp lệ và các chữ số khác không vượt quá độ chính xác hiển thị đều sẽ gây ra lỗi.
