# Ước tính tần suất theo luồng

`freq_sketch` dùng không gian cố định để ước tính số lần xuất hiện của các khóa dạng byte. Không cần lưu giữ khóa gốc, hỗ trợ ghi số lần lặp lại trong một lượt, đồng thời có thể hợp nhất các phân mảnh khác nhau cùng cấu hình.

## Cách sử dụng

Ví dụ thống kê số lần xuất hiện của cùng một sản phẩm trong hai phân mảnh.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Lựa chọn tham số

- `Sketch<W, D>` gồm D hàng, mỗi hàng có W bộ đếm không dấu, chiếm không gian đếm 4 × W × D byte. Chiều rộng hàng phải là lũy thừa của hai lớn hơn một, số hàng phải là số dương. Tổng chỉ số của tất cả các hàng không vượt quá 64 bit, kích thước được kiểm tra tại thời điểm biên dịch.
- `add` và `estimate` chỉ tính toán hàm băm của khóa một lần. Mỗi hàng dùng các đoạn bit không chồng chéo để chọn ô, khi truy vấn sẽ lấy giá trị đếm nhỏ nhất trong các hàng. Va chạm băm có thể khiến kết quả cao hơn thực tế. Với số hàng cố định, tăng chiều rộng hàng thường giúp giảm va chạm.
- `add_hash` và `estimate_hash` tái sử dụng giá trị băm đều đã có sẵn. Các số được đánh số liên tiếp không thể dùng trực tiếp làm giá trị băm. Tất cả các phân mảnh, truy vấn và cập nhật đều phải dùng chung cùng một phương pháp mã hóa, thuật toán băm và hạt giống.
- `merge` cộng dồn theo ô, trọng số của cùng một khóa trong các phân mảnh sẽ được cộng lại. Hợp nhất lặp lại sẽ dẫn đến đếm trùng. Khi một ô đạt `u32::MAX` thì ngừng tăng, tần suất vượt giá trị này có thể bị đánh giá thấp hơn thực tế. `total` tích lũy độc lập tổng trọng số, khi đạt `u64::MAX` thì ngừng tăng.

Mỗi lần cập nhật và truy vấn đều truy cập D ô, khi hợp nhất sẽ duyệt toàn bộ bảng đếm.

## Lưu và khôi phục

`write` ghi thêm tổng trọng số, chiều rộng bộ đếm và số lượng nhóm vào bộ đệm byte. Cứ tám ô sẽ dùng một byte để đánh dấu vị trí khác không, chỉ ghi các giá trị khác không, toàn bộ bảng được mã hóa little-endian với độ dài từ một đến bốn byte tùy theo giá trị lớn nhất.

`read` đọc một bản chụp đầy đủ và xác minh độ dài cùng trọng số của mỗi hàng. Sau khi bộ đếm bão hòa, tổng các hàng có thể thấp hơn tổng trọng số. Bên gọi chịu trách nhiệm ghi lại ranh giới của bản chụp, duy trì nhất quán số hàng, chiều rộng hàng, phương pháp mã hóa khóa và thuật toán băm. Sau khi khôi phục vẫn có thể tiếp tục cập nhật và hợp nhất.
