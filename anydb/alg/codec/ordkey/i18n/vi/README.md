# ordkey

Thư viện mã hóa khóa tuple song ánh bảo toàn thứ tự dành cho công cụ lưu trữ, tầng chỉ mục và siêu dữ liệu đối tượng, hỗ trợ `no_std` và Rust thuần an toàn, tận dụng [fearless_simd](https://crates.io/crates/fearless_simd) để tăng tốc quét byte không và đảo bit.

Đáp ứng tính đơn ánh, tính không tiền tố và đẳng cấu bảo toàn thứ tự nghiêm ngặt; bất kỳ chuỗi ghép tuple nào cũng có thể giải mã duy nhất khả nghịch, không chứa dấu phân tách trực giác hay suy đoán cắt cụt.

## Tính năng

- Ánh xạ toàn thứ tự cho số có độ rộng cố định: bao gồm số nguyên không dấu, số nguyên có dấu đảo bit dấu, số dấu phẩy động IEEE-754 toàn thứ tự và giá trị boolean, đồng thời hỗ trợ biến thể giảm dần nghiêm ngặt bằng đảo bit.
- Mã hóa byte biến độ dài không chuyển nghĩa: ở chế độ tăng dần, `0x00` được chuyển nghĩa thành `0x00 0xFF` và kết thúc bằng `0x00 0x00`; đầu vào thông thường không có byte không chỉ tăng thêm 2 byte, còn chế độ giảm dần là bù bit chính xác của nó.
- Giới hạn trên tiền tố chính xác: `prefix_end` và `bytes_prefix_bounds` tính toán giới hạn trên loại trừ nhỏ nhất; đầu vào toàn `0xFF` trả về `None` một cách rõ ràng, tránh tràn âm thầm.
- Giải mã theo quy chuẩn nghiêm ngặt: `KeyCursor` và bộ giải mã byte từ chối cắt cụt, chuyển nghĩa bất hợp lệ, giá trị boolean bất hợp lệ và byte thừa ở cuối.
- Triển khai không dùng `unsafe`, chạy được trong môi trường `no_std` cộng với `alloc`.

## Ví dụ sử dụng

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Mã hóa tuple phiên bản đối tượng phức hợp: (nhãn miền, số thùng, khóa đối tượng, dấu thời gian giảm dần).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Tính toán khoảng tiền tố bán mở chính xác, hỗ trợ quét nhảy gộp dấu phân tách.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Mô tả giao diện

- `KeyEncoder`: bộ mã hóa tuple theo chuỗi, hỗ trợ biến thể tăng dần và giảm dần cho kiểu cơ bản, ghi chuỗi byte kết thúc và tiền tố chưa kết thúc.
- `KeySink`: trừu tượng hóa đầu ra của bộ mã hóa, triển khai mặc định là `Vec<u8>`.
- `KeyCursor`: bộ giải mã tuần tự không sao chép, `finish` kiểm tra nghiêm ngặt không còn byte thừa ở cuối.
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: các hàm mã hóa và giải mã độc lập cho trường byte.
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: các hàm tính giới hạn trên tiền tố bán mở chính xác, tăng tại chỗ, kế tiếp trực tiếp và khoảng.
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: các hàm mã hóa và giải mã không cấp phát cho mảng độ dài cố định trên ngăn xếp.
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: các hàm phụ trợ quét byte theo vector và đảo bit.
- `Error`: liệt kê lỗi mã hóa và giải mã, triển khai `Display` và `core::error::Error`.
