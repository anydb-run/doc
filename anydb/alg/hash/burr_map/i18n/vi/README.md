# burr_map

Triển khai Bumped Ribbon Retrieval (BuRR) cho ánh xạ khóa-giá trị tĩnh chỉ đọc, hỗ trợ lưu trữ giá trị với độ rộng bit tùy ý (1 đến 64 bit), mức sử dụng bộ nhớ gần đạt giới hạn dưới của lý thuyết thông tin, chế độ xem sao chép-không không yêu cầu căn chỉnh, và truy vấn tích vô hướng vector hóa GF(2) theo dải dựa trên `fearless_simd`.

${ ./bench.md }

## Tính năng

- Triển khai hoàn toàn bằng `no_std` + `alloc`, không có mã `unsafe`
- Sử dụng hệ thống tuyến tính đa lớp theo dải và ngưỡng tràn thùng (bump threshold), các mục cuối rơi vào vùng thoái lui chính xác đã sắp xếp, đảm bảo xây dựng thành công tập hợp khóa duy nhất
- Giá trị khi ghi được tự động cắt ngắn theo mặt nạ độ rộng bit, khi truy vấn khóa chưa được lưu sẽ trả về một giá trị bất kỳ cùng độ rộng bit
- Định dạng tuần tự hóa có phiên bản nghiêm ngặt, khi giải mã sẽ kiểm tra đầy đủ số ma thuật, phiên bản, độ rộng bit, bố cục, bit đệm và phần dư cuối, hỗ trợ mượn dữ liệu sao chép-không từ các lát cắt byte với bất kỳ độ căn chỉnh nào
- Cung cấp tích vô hướng SIMD không rẽ nhánh và truy vấn theo lô xen kẽ bốn luồng cho các độ rộng bit căn chỉnh byte phổ biến (8, 16, 32, 64 bit), và thoái lui về mức vector chuẩn tại thời điểm biên dịch trong môi trường `no_std`

## Ví dụ sử dụng

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Xây dựng ánh xạ tĩnh chỉ đọc với độ rộng giá trị 8 bit
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Sau khi tuần tự hóa, trực tiếp mượn chế độ xem sao chép-không để truy vấn
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Mô tả giao diện

### BurrMap

- `from_pairs`：Xây dựng ánh xạ từ các cặp `(hash, val)` đã băm trước, từ chối mã băm trùng lặp và độ rộng bit vượt giới hạn
- `from_key_vals`：Xây dựng ánh xạ sau khi băm khóa byte bằng `ihash::hash64`
- `get_hash` / `get_key`：Truy vấn một khóa
- `get_batch`：Truy vấn theo lô mã băm, ghi vào tiền tố chung của lát cắt đầu vào và đầu ra
- `len` / `is_empty` / `bits`：Trả về số lượng khóa, trạng thái rỗng và độ rộng bit của giá trị
- `bytes` / `overhead_ratio`：Trả về tổng số byte tuần tự hóa đầy đủ và tỷ lệ không gian dư thừa so với giới hạn dưới lý tưởng
- `to_bytes` / `from_bytes`：Mã hóa và giải mã định dạng nhị phân với kiểm tra nghiêm ngặt
- `as_ref`：Mượn dữ liệu thành chế độ xem sao chép-không `BurrMapRef`

### BurrMapRef

- `from_bytes`：Kiểm tra và mượn lát cắt byte không cần cấp phát heap, không yêu cầu căn chỉnh
- `get_hash` / `get_key` / `get_batch`：Giao diện truy vấn nhất quán với `BurrMap`
- `len` / `is_empty` / `bits`：Trả về số lượng khóa, trạng thái rỗng và độ rộng bit của giá trị

### Error

- `DuplicateKey`：Đầu vào chứa mã băm khóa trùng lặp
- `InvalidBits`：Độ rộng bit giá trị không nằm trong khoảng `1..=64`
- `InvalidFormat`：Số ma thuật, phiên bản, cờ dự phòng, bit đệm hoặc byte cuối không hợp lệ
- `Truncated`：Bộ đệm đầu vào kết thúc sớm
- `InvalidLayout`：Ràng buộc phần đầu, tham số lớp hoặc vùng thoái lui bị vi phạm

## Phụ thuộc liên quan

- [ihash](https://crates.io/crates/ihash)：Hàm băm 64 bit phi mật mã, tốc độ cao và có tính xác định
- [fearless_simd](https://crates.io/crates/fearless_simd)：Lớp trừu tượng SIMD đa nền tảng, không sử dụng `unsafe`
