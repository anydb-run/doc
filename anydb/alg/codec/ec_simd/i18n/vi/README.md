# ec_simd

Mã sửa lỗi Reed–Solomon dạng hệ thống cho lưu trữ hướng đối tượng. Khi ghi, giữ nguyên các mảnh dữ liệu gốc và tạo ra các mảnh kiểm tra. Khi yêu cầu đọc gặp ổ đĩa ngoại tuyến, chỉ cần khôi phục phạm vi byte cần thiết. Sửa nền có thể bổ sung toàn bộ mảnh thiếu trong một lượt.

## Sử dụng

Truyền các mảnh theo thứ tự mảnh dữ liệu trước, mảnh kiểm tra sau. Trong ví dụ, mảnh dữ liệu `b` và mảnh kiểm tra `q` không khả dụng.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Đọc xuống cấp chỉ khôi phục phạm vi yêu cầu, bỏ qua mảnh kiểm tra bị thiếu.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Sửa nền bổ sung hai mảnh.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Ghi và đọc

- `Codec::new(k, p)` chỉ định số mảnh dữ liệu và số mảnh kiểm tra, cả hai đều nguyên dương và tổng không vượt quá 255. Thể có thể tái sử dụng qua nhiều dải.
- `encode` yêu cầu tất cả mảnh cùng chiều dài. Khi cuối không đủ một dải, phía gọi phải đệm và ghi lại độ dài gốc.
- `reconstruct_data` dùng cho đọc xuống cấp. Tất cả mảnh khả dụng và bộ đệm đích phải phủ cùng một phạm vi trong mảnh. Đánh dấu các mảnh chưa đọc hoặc kiểm tra thất bại là `false`. Truyền lát cắt rỗng cho mảnh thiếu không cần khôi phục, mảnh kiểm tra giữ nguyên.
- `reconstruct` dùng cho sửa, tất cả mảnh thiếu phải được cung cấp bộ đệm ghi được cùng chiều dài. Khi tổng số mảnh thiếu vượt quá `p`, cả hai giao diện khôi phục đều trả về `TooManyMissing`.

Mã sửa lỗi không nhận ra mảnh hỏng bị gán sai là khả dụng. Khi đọc, trước hết kiểm tra tổng kiểm tra của mảnh; đọc phạm vi phải phủ các đơn vị kiểm tra tương ứng.

## Định dạng lưu trữ

Sử dụng GF(2⁸), đa thức nguyên thủy là `0x11d`. Tọa độ cột dữ liệu `j` là `z = p + j`, hệ số hàng kiểm tra `i` là `z / (i XOR z)`, phép chia thực hiện trong trường hữu hạn, hàng và cột bắt đầu từ không.

Mảnh kiểm tra đầu tiên là XOR của toàn bộ mảnh dữ liệu. Định dạng này không tương thích với mảnh kiểm tra cũ chưa chuẩn hóa. Metadata đối tượng nên ghi nhận định dạng mã hóa, bố cục mảnh và kích thước dải. Khi di dời phải dùng dữ liệu đầy đủ để tạo lại mảnh kiểm tra.

## Chi phí tính toán

Dựng, mã hóa và khôi phục đều không cấp phát trên đống. Đường khôi phục chung dùng mảng trên stack có kích thước cố định để lưu tọa độ và trọng số, tính hệ số khôi phục trực tiếp theo vị trí mảnh thiếu.

Mỗi mảnh xử lý `L` byte, thiếu `d` mảnh dữ liệu, xuất `r` mảnh.

- Thời gian mã hóa O(k + p + kpL).
- Thời gian khôi phục O(k + p + kd + krL). Khi chỉ thiếu một mảnh dữ liệu và mảnh kiểm tra đầu tiên khả dụng, khôi phục mảnh đó chỉ cần XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) cung cấp toán vector. Giao diện gốc `mul_slice`, `mul_add_slice` và `xor_slice` chỉ xử lý phần đầu trong độ dài chồng chéo của đầu vào và đầu ra.
