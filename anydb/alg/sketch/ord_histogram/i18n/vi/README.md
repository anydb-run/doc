# Biểu đồ tần suất của khóa theo thứ tự

`ord_histogram` xử lý các khóa có thể sắp xếp. Một lần sắp xếp sẽ thu được tần suất, vị trí gốc và hệ số tương quan giữa vị trí và thứ tự khóa của mỗi khóa, đồng thời hỗ trợ tạo biểu đồ tần suất với nhiều mức số bucket khác nhau. Phù hợp với chuỗi byte, số nguyên và khóa phức hợp.

## Cách sử dụng

Các khóa giống nhau luôn nằm trong cùng một bucket. Ngay cả khi hotspot trải dài qua vị trí phân chia bucket mục tiêu, tần suất của chúng vẫn được giữ nguyên toàn bộ.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Phương pháp ước tính

- `Ranked::new` sắp xếp theo khóa, các khóa đồng hạng được lấy hạng trung bình. Tần suất được nén trong cùng một vùng đệm, hiệp phương sai được cộng dồn theo nhóm. Hệ số tương quan của mẫu rỗng và hằng số được quy ước là một.
- `histogram` điều chỉnh mục tiêu dựa trên số hàng còn lại và số bucket, mỗi bucket giữ lại ít nhất một khóa khác biệt. Mỗi bucket ghi nhận khóa và tần suất ở hai đầu, số hàng tích lũy và số giá trị khác nhau trong bucket.
- `selectivity_eq` định vị bucket bằng phương pháp tìm kiếm nhị phân. Tần suất tại các điểm cuối bucket được tính chính xác; khoảng trống giữa các bucket trả về giá trị không. Các khóa khác trong bucket sử dụng tần suất trung bình sau khi loại bỏ hai điểm cuối, điều này có thể đánh giá cao hơn các khóa không tồn tại.
- `selectivity_range` phân biệt khoảng đóng và mở thông qua `Bound`, chỉ cần hai lần tìm kiếm nhị phân là có thể giải quyết. Các bucket nguyên và các điểm cuối đã biết được tính toán theo số hàng thực tế. Khi khóa chỉ có thứ tự, không thể suy ra khoảng cách trong bucket; một biên chưa biết sẽ lấy hạng trung gian nội bộ; hai biên khác nhau nằm trong cùng một bucket được ước tính theo độ trải dài kỳ vọng của vị trí đồng đều. Đối với khoảng lệch hoặc hẹp, nên tăng số bucket hoặc giữ lại số đếm chính xác.

## Bộ nhớ và độ phức tạp

Sắp xếp mẫu tốn O(n log n), sau khi sắp xếp việc phân bucket được thực hiện tuyến tính theo số lượng khóa khác nhau. Biểu đồ tần suất chỉ sao chép các khóa biên; thời gian truy vấn là O(log b), trong đó b là số bucket. `into_counts` chuyển giao vùng đệm sắp xếp. `retain_frequent` chọn trước rồi mới sắp xếp, giữ lại tiền tố theo tần suất giảm dần và khóa cùng tần suất tăng dần. Cả hai đều giữ nguyên dung lượng ban đầu; khi giữ kết quả nhỏ lâu dài, có thể thu gọn dung lượng theo nhu cầu.

## Tần suất đã tổng hợp

Khi đã có tần suất là số nguyên dương tăng dần nghiêm ngặt theo khóa, có thể trực tiếp tạo biểu đồ tần suất bằng `Histogram::from_counts`. Thời gian thực hiện tăng tuyến tính theo số lượng khóa khác nhau, không mở rộng theo trọng số. Nếu khóa bị đảo thứ tự, lặp lại, có trọng số bằng không hoặc tổng bị tràn, hàm trả về `None`.

`compact_counts` hợp nhất trọng số của các khóa liền kề vào khóa lớn nhất trong nhóm ngay tại chỗ, phù hợp để giảm dung lượng lưu trữ cho thống kê phạm vi giới hạn. Khi dung lượng lớn hơn một, giữ lại khóa nhỏ nhất và lớn nhất, tổng trọng số không đổi. Giá trị trả về là sai số tích lũy tối đa về số hàng do lần hợp nhất này gây ra. Nếu nén nhiều lần, cần cộng dồn giới hạn trên của sai số. Trọng số sau khi nén không thể dùng làm tần suất chính xác cho một khóa riêng lẻ.
