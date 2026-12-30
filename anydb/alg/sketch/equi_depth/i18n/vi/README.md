# Biểu đồ tần suất độ sâu bằng nhau

`equi_depth` nén các mẫu số thành các thùng có thứ tự, dùng để ước tính mật độ tại một điểm, tỷ lệ trong khoảng và thống kê hợp nhất phân mảnh. Mỗi thùng ghi nhận giới hạn trên và số lượng, biểu đồ tần suất lưu trữ riêng giá trị nhỏ nhất.

## Hợp nhất phân mảnh

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Giao diện được chọn

- `build` nhận các mẫu chưa sắp xếp, loại bỏ các giá trị không hữu hạn rồi sắp xếp tại chỗ. `from_sorted` mượn các mẫu hữu hạn đã được sắp xếp tăng dần. Các thùng có cùng giới hạn trên sẽ được hợp nhất, số thùng thực tế có thể ít hơn giới hạn trên.
- `merge` dùng hai con trỏ lần lượt di chuyển theo giới hạn trên. Trong mỗi thùng, ước tính số tích lũy theo phân bố đều, sau đó tính hiệu giữa các thùng kề nhau. Thời gian hợp nhất tăng tuyến tính theo số thùng đầu vào, chỉ cấp phát không gian kết quả. Tổng số không thay đổi, phân lại thùng sẽ làm mất độ chính xác, thứ tự hợp nhất có thể ảnh hưởng đến phân bố.
- `selectivity_eq` dùng tìm kiếm nhị phân để xác định thùng chứa giá trị. Thùng đơn điểm chỉ khớp với điểm đó, khi vượt ngoài phạm vi sẽ dùng mật độ của thùng biên. `selectivity_range` ước tính tỷ lệ bao phủ của khoảng đóng, đầu còn thiếu biểu thị không có giới hạn.
- Dùng `lower()` và `bucket_li()` để đọc giá trị nhỏ nhất và các thùng. Biểu đồ tần suất rỗng được tạo bằng `Histogram::default()`. Khi khôi phục biểu đồ tần suất không rỗng, `restore` kiểm tra xem giới hạn trên có tăng dần, số lượng có dương và tổng không bị tràn hay không.
