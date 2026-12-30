# crc32c_simd

Thư viện kiểm tra tính toàn vẹn Castagnoli tăng tốc bằng phần cứng, hỗ trợ tính toán gia tăng theo luồng không cấp phát và cơ chế dự phòng an toàn dựa trên bảng trong môi trường không có thư viện chuẩn.

## Các tính năng cốt lõi

- Đường dẫn nhanh bằng lệnh phần cứng: trên aarch64 sử dụng ba lệnh CRC song song và gộp bảng dịch chuyển tại thời điểm biên dịch; trên x86_64 sử dụng ba lệnh SSE4.2 kết hợp phát hiện tính năng tại thời điểm chạy để tự động phân phối.
- Cơ chế dự phòng an toàn tại thời điểm biên dịch: trên các mục tiêu không hỗ trợ tăng tốc phần cứng hoặc đã vô hiệu hóa tính năng std, tự động chuyển sang triển khai tra cứu bảng tám lát cắt được tạo tại thời điểm biên dịch.
- Giao diện theo luồng không cấp phát: cung cấp crc32c để kiểm tra một lần, crc32c_append để tiếp tục tính toán gia tăng và Crc32cHasher là máy trạng thái có thể tái sử dụng.

## Ví dụ sử dụng

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Tính toán một lần cho vector kiểm tra chuẩn
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Kết quả tiếp tục tính toán theo từng đoạn và bộ băm theo luồng là nhất quán
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
