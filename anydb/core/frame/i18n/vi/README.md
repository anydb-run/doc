# anydb_frame

Khung nén thích ứng, cung cấp mã hóa LZ4 kèm kiểm tra toàn vẹn CRC32 cho bản ghi, trang và tệp tràn ghi.

Dữ liệu tải ngắn và không thể nén được giữ nguyên; khung chỉ được thêm vào khi nén thực sự mang lại lợi ích. Đầu khung ghi lại độ dài gốc và IEEE CRC-32; khi giải gói, kiểm tra đồng nhất ma thuật, phiên bản, độ dài và tổng kiểm tra, giúp phát hiện dữ liệu bị cắt ngắn hoặc hỏng. Giới hạn mặc định cho kết quả giải nén là 64 MiB.

## Cách sử dụng

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Đóng gói");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Giải gói") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Dữ liệu tải có thể nén sẽ được thêm khung"),
}
```

Các cuộc gọi tần suất cao có thể tái sử dụng cùng một vùng đệm:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Đóng gói");
```

## Giao diện

- `Frame::pack_adaptive`: dữ liệu tải ngắn và không thể nén được trả về nguyên trạng; dữ liệu tải gốc bắt đầu bằng ma thuật khung luôn được thêm khung, đảm bảo hai dạng có thể phân biệt được.
- `Frame::pack_adaptive_into`: ghi vào vùng đệm của bên gọi và tái sử dụng vùng đệm nén bằng một `scratch` riêng biệt; khi nén lặp lại cùng kích thước, vùng đệm không bị xóa lại.
- `Frame::unpack`: đầu vào không có khung được mượn trực tiếp; đầu vào có khung được giải nén và trả về mảng byte riêng.
