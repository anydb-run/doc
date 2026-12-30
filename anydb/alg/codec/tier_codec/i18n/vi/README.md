# tier_codec

Thư viện mã hóa và giải mã nén phân tầng dành cho công cụ lưu trữ đơn nhân. Tùy theo đặc điểm dữ liệu đầu vào và tầng lưu trữ mà chọn lưu nguyên trạng, nén LZ4 hoặc nén Zstd.

## Tính năng cốt lõi

- `LocalTierCodec` chỉ được dùng trên luồng đã tạo ra nó. Khi `with_local_tier_codec` được mượn lần đầu, bộ mã hóa và giải mã được căn chỉnh sẽ được tạo trên heap; các lần mượn tiếp theo trên cùng luồng sẽ tái sử dụng nó, và nó được giải phóng khi luồng kết thúc. Việc mượn lồng nhau trả về `CodecBusy`. Việc giải mã khung thô không cần khởi tạo bộ mã hóa và giải mã.
- Magic number và sàng lọc nhanh entropy cao: Tự động nhận dạng các magic number đã nén như JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD và bỏ qua trực tiếp; với khối đầu vào lớn, lấy mẫu thống kê phân phối bằng FearlessSIMD, hỗ trợ truyền thẳng inherited_high_entropy để tránh dò lặp lại.
- Lợi ích và rào chắn an toàn: Khi tỷ lệ nén dưới khoảng 3,125% hoặc đầu vào quá nhỏ, tự động chuyển về Raw; kiểm tra nghiêm ngặt giới hạn giải nén và cửa sổ giải mã để ngăn bom giải nén.

## Minh họa sử dụng

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
