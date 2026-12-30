# Đếm loại trừ trùng lặp theo luồng

`sampled_ndv` nhận các giá trị băm 64 bit phân bố đều, giữ mẫu theo giới hạn dung lượng. Thích hợp để thống kê người truy cập, khóa chỉ mục hoặc loại sự kiện theo phân mảnh.

## Cách sử dụng

Hai phân mảnh có một phần khóa trùng nhau. Sau khi hợp nhất, mỗi giá trị băm chỉ được tính một lần.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Độ chính xác và hợp nhất

Trước khi vượt dung lượng lần đầu, kết quả bằng số lượng giá trị băm khác nhau. Va chạm băm sẽ hợp nhất các khóa khác nhau. Sau khi vượt giới hạn, yêu cầu về số không liên tiếp ở bit thấp dần được nâng cao, cơ số được ước tính bằng cách nhân số lượng giữ lại với nghịch đảo của tỷ lệ lấy mẫu. Khi dung lượng rất nhỏ, mẫu có thể rỗng và kết quả cũng có thể bằng không. Không trực tiếp nhập các số thứ tự tăng dần.

Các phân mảnh dùng chung cùng dung lượng, cách mã hóa khóa, thuật toán băm và hạt giống. `merge` áp dụng điều kiện lấy mẫu nghiêm ngặt hơn rồi mới loại trùng lặp. Hợp nhất lặp lại cùng một mẫu sẽ không đếm trùng.

Dùng `mask()` và `sample()` để lưu trạng thái, thứ tự lặp không cố định. `Sketch::restore` từ chối mặt nạ bit thấp không liên tiếp, giá trị băm trùng lặp, giá trị băm không thỏa mãn điều kiện lấy mẫu và bản sao vượt quá dung lượng. Bên gọi chịu trách nhiệm ghi nhận thuật toán, hạt giống và dung lượng.
