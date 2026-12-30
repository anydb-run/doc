# ultra_loglog

Thư viện ước tính lực lượng UltraLogLog hỗ trợ `no_std` và `alloc`, triển khai mã hóa thanh ghi 8 bit và bộ ước tính FGRA dạng đóng do Otmar Ertl đề xuất tại VLDB 2024.

Sử dụng [fearless_simd](https://crates.io/crates/fearless_simd) để tăng tốc hợp nhất thanh ghi bằng vector hóa, sử dụng [libm](https://crates.io/crates/libm) để cung cấp các phép toán toán học không cần thư viện chuẩn, và sử dụng [ihash](https://crates.io/crates/ihash) để cung cấp hàm băm byte mặc định.

## Đánh giá hiệu năng

Dưới đây là kết quả đo lường thực tế khi chạy các bài kiểm tra chuẩn trên bản build phát hành cho Apple Silicon.

Thông lượng hợp nhất (so sánh giữa triển khai vector hóa và triển khai tham chiếu scalar):

- `p=10` (thanh ghi 1024 byte): vector hóa `91.5 ns` (`11.19 GB/s`), scalar `941.9 ns`, tăng tốc `10.30x`
- `p=12` (thanh ghi 4096 byte): vector hóa `370.9 ns` (`11.04 GB/s`), scalar `4150.9 ns`, tăng tốc `11.19x`
- `p=14` (thanh ghi 16384 byte): vector hóa `1488.4 ns` (`11.01 GB/s`), scalar `26190.1 ns`, tăng tốc `17.60x`

Thông lượng chèn một lần và chèn theo lô mở rộng bốn luồng (1 triệu băm 64 bit ngẫu nhiên):

- `p=10`: một lần `1.75 ns/op` (`570.5 M/s`), theo lô `1.59 ns/op` (`630.5 M/s`)
- `p=12`: một lần `2.32 ns/op` (`431.2 M/s`), theo lô `2.16 ns/op` (`463.4 M/s`)
- `p=14`: một lần `3.79 ns/op` (`263.6 M/s`), theo lô `3.44 ns/op` (`290.7 M/s`)

Đánh giá độ chính xác (lực lượng `100000`, 256 thử nghiệm độc lập):

- `p=10` (bộ nhớ 1024 byte): độ lệch trung bình `-0.034%`, sai số chuẩn tương đối đo được `2.304%`, giá trị lý thuyết `2.444%`, giá trị lý thuyết của HyperLogLog cùng dung lượng bộ nhớ `3.250%`
- `p=12` (bộ nhớ 4096 byte): độ lệch trung bình `-0.162%`, sai số chuẩn tương đối đo được `1.200%`, giá trị lý thuyết `1.222%`, giá trị lý thuyết của HyperLogLog cùng dung lượng bộ nhớ `1.625%`

## Tính năng

- Phạm vi tham số độ chính xác được giới hạn ở `4..=20`; nếu vượt ngoài phạm vi hoặc độ chính xác không khớp, hàm sẽ trả về lỗi một cách rõ ràng
- Thanh ghi một byte được mã hóa theo `(k << 2) | h`, trong đó `0` biểu thị ô trống, 6 bit cao ghi lại bậc chính và 2 bit thấp ghi lại bit lịch sử phụ
- Thao tác chèn và hợp nhất cùng sử dụng một bộ quy tắc di chuyển thanh ghi, thỏa mãn tính giao hoán, kết hợp và lũy đẳng
- Lõi hợp nhất được triển khai bằng các lệnh vector không rẽ nhánh, tương đương từng byte với triển khai tham chiếu scalar
- Tích hợp sẵn định dạng tuần tự hóa có số ma thuật, phiên bản, trường dự phòng và kiểm tra tính hợp lệ của thanh ghi, hỗ trợ ước tính trực tiếp bằng view mượn zero-copy
- Triển khai hoàn toàn bằng Rust an toàn, không sử dụng `unsafe`

## Ví dụ sử dụng

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Ghi một tập hợp khóa có giao vào hai phác thảo độc lập.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Sử dụng hợp nhất thanh ghi vector hóa.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Tuần tự hóa và kiểm tra, đọc thông qua view mượn zero-copy.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Mô tả giao diện

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: các hằng số giới hạn độ chính xác và độ dài phần đầu của định dạng tuần tự hóa
- `UltraLogLog`: phác thảo ước tính lực lượng có thể thay đổi, cung cấp `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: view chỉ đọc zero-copy dựa trên các byte đã tuần tự hóa, cung cấp `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: hàm hợp nhất byte thanh ghi tại chỗ dựa trên các lệnh vector
- `merge_bytes_scalar`, `merge_reg_scalar`: các hàm hợp nhất tham chiếu scalar, dùng để kiểm tra tính tương đương và đánh giá so sánh
- `Error`: kiểu liệt kê lỗi trả về khi kiểm tra tham số, hợp nhất hoặc giải tuần tự hóa thất bại, triển khai `Display` và `core::error::Error`
