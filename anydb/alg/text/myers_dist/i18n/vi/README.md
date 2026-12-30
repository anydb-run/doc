# myers_dist

Hỗ trợ `no_std`, thư viện khoảng cách chỉnh sửa song song bit của Myers và khoảng cách Levenshtein có trọng số dạng dải của Ukkonen, tích hợp sẵn loại bỏ tiền tố/hậu tố chung dựa trên [fearless_simd](https://crates.io/crates/fearless_simd).

Trường hợp chi phí đơn vị dùng đường dẫn song song bit của Myers, trường hợp trọng số tùy chỉnh không âm và cắt bằng ngưỡng dùng quy hoạch động dạng dải bất đối xứng của Ukkonen, ngữ nghĩa nhất quán với `levenshtein` và `levenshtein_less_equal` của PostgreSQL.

## Đánh giá hiệu năng

Môi trường đánh giá là Apple M2 Max, thực đo với cấu hình `bench` (tối ưu khi bật liên kết đầy đủ), tất cả đường dẫn đều khớp chỉ mục kiểm chứng.

- Độ dài ASCII 16: Myers 63.12 ns, quy hoạch động vô hướng 250.68 ns (nhanh gấp 3.97 lần)
- Độ dài ASCII 64: Myers 277.41 ns, quy hoạch động vô hướng 3581.13 ns (nhanh gấp 12.91 lần)
- Độ dài ASCII 128: Myers 857.79 ns, quy hoạch động vô hướng 18604.90 ns (nhanh gấp 21.69 lần)
- Độ dài ASCII 255: Myers 2176.60 ns, quy hoạch động vô hướng 69448.55 ns (nhanh gấp 31.91 lần)
- Độ dài Unicode 16: đoạn cắt ký tự 80.02 ns, chuỗi 122.71 ns, quy hoạch động vô hướng 337.07 ns (nhanh gấp 4.21 lần)
- Độ dài Unicode 64: đoạn cắt ký tự 369.12 ns, chuỗi 650.58 ns, quy hoạch động vô hướng 4393.22 ns (nhanh gấp 11.90 lần)
- Độ dài Unicode 128: đoạn cắt ký tự 1620.96 ns, chuỗi 1163.87 ns, quy hoạch động vô hướng 18795.30 ns (nhanh gấp 11.60 lần)
- Độ dài Unicode 255: đoạn cắt ký tự 3309.11 ns, chuỗi 4949.59 ns, quy hoạch động vô hướng 72872.69 ns (nhanh gấp 22.02 lần)
- Tiền tố chung 256 byte (khác nhau tại vị trí 240): đường dẫn vector 6.69 ns, đường dẫn vô hướng 95.93 ns (nhanh gấp 14.33 lần)

## Tính năng

- Tiền tố và hậu tố chung được loại bỏ trước bằng SIMD, chuỗi UTF-8 hội tụ theo biên giới ký tự, giảm độ dài tính toán lõi
- Chi phí đơn vị dùng thuật toán song song bit của Myers: đầu vào ngắn dùng đường dẫn đơn từ, đầu vào trung bình dùng khối đa từ trên ngăn xếp, đầu vào siêu dài chuyển sang phân bổ đống khi bật `alloc`
- Hỗ trợ trọng số chèn/xóa/thay tùy ý không âm và cắt bằng ngưỡng, hạn chế băng thông theo độ lệch đường chéo thực, xử lý đúng trọng số chi phí bằng không và bất đối xứng
- Thực hiện Rust an toàn thuần túy, không có `unsafe`, vẫn chạy không phân bổ trong phạm vi ngăn xếp khi tắt `alloc`

## Minh họa sử dụng

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Khoảng cách chỉnh sửa byte chi phí đơn vị (song song bit Myers).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Độ dài tiền tố và hậu tố chung SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Khoảng cách chỉnh sửa Unicode cho chuỗi UTF-8.
  let d_uni = try_edit_str("tiên_tố_thử_Ă_Ê_Ô_hậu_tố", "tiên_tố_thử_Ă_Đ_Ô_Ư_hậu_tố").expect("hợp_lệ");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Khoảng cách Levenshtein có trọng số theo ngữ nghĩa PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Từ chối trọng số âm.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Mô tả giao diện

- `Cost`: cấu trúc trọng số thao tác không âm, bao gồm các trường `ins`, `del`, `sub` cùng `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: liệt kê lỗi, bao gồm `NegativeCost`, `InputTooLong`, `Overflow`, thực hiện `Display` và `core::error::Error`
- `edit_bytes`: khoảng cách chỉnh sửa mảng byte chi phí đơn vị (cần bật tính năng `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: khoảng cách chỉnh sửa chi phí đơn vị có thể trả về lỗi, hỗ trợ gọi `no_std` không phân bổ
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: khoảng cách chỉnh sửa có trọng số chính xác với bất kỳ trọng số không âm nào
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: khoảng cách chỉnh sửa có trọng số với cắt ngưỡng, trả về `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: tính độ dài tiền tố và hậu tố byte chung dài nhất dựa trên lệnh vector
