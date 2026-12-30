# vacuum_filter

Vacuum Filter động, hỗ trợ ghi, truy vấn và xóa với tải cao, hướng tới các kịch bản `no_std` và vector hóa di động.

Dựa trên cách tìm địa chỉ Alternate Range và ánh xạ đối hợp đối xứng của Wang & Zhou (VLDB), hỗ trợ tỷ lệ sử dụng slot cao trong khi duy trì tính cục bộ. Khi chuỗi trục xuất vượt ngưỡng, hoàn tác toàn bộ các thay thế theo thứ tự ngược và trả về `Error::Full`, đảm bảo các khóa đã ghi không bị mất.

Cung cấp `Vf8` và `Vf16` với độ rộng dấu vân tay khác nhau, đều tích hợp sẵn nhân khớp bucket vector không `unsafe`; trong môi trường `no_std`, tự động sử dụng backend cơ sở của nền tảng đích.

${ ./bench.md }

## Sử dụng

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Xóa một khóa, các khóa đã ghi khác vẫn đạt được.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Truy vấn hàng loạt tái sử dụng giá trị băm trước và áp dụng khớp vector xen kẽ.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 giảm tỷ lệ dương tính giả, giao diện giữ đối xứng với Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Giao diện

`Vf8` và `Vf16` hiển thị tập phương thức đối xứng:

- `with_capacity(item_n)`: phân bổ mảng bucket theo dung lượng đích, tự xử lý biên giới dung lượng rỗng và dung lượng cực nhỏ.
- `insert_hash(hash)` / `insert_key(key)`: ghi giá trị băm trước hoặc khóa gốc; khi vượt ngưỡng trục xuất thì hoàn tác đầy đủ và trả về `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: khớp song song các ô dấu vân tay của bucket chính và bucket dự phòng.
- `contains_batch(hash_li, out)`: truy vấn hàng loạt theo tiền tố chung của mảng đầu vào và mảng đầu ra.
- `delete_hash(hash)` / `delete_key(key)`: xóa một bản sao dấu vân tay khớp, trả về việc xóa có thành công hay không.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: đọc trạng thái hiện tại và chi phí lưu trữ dấu vân tay.
- `clear()`: làm trống toàn bộ các slot và giữ lại bộ nhớ đã phân bổ.

## Loại lỗi

- `Error::Full`: đạt ngưỡng trục xuất tối đa, không thể tiếp tục chèn, đã hoàn tác toàn bộ.
- `Error::CapacityOverflow`: phép tính dung lượng vượt ra ngoài phạm vi bộ nhớ có thể định địa chỉ.

## Đặc tính và phụ thuộc

Mặc định bật đặc tính `std` để kích hoạt điều phối lệnh vector thời gian chạy; tắt đặc tính mặc định thì chỉ phụ thuộc `alloc`.

- [ihash](https://crates.io/crates/ihash): tính băm khóa gốc.
- [fearless_simd](https://crates.io/crates/fearless_simd): khớp vector an toàn và di động.
