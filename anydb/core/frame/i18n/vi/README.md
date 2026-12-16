# anydb_frame

Các khung nén thích ứng, cung cấp mã hóa LZ4 cùng kiểm tra toàn vẹn CRC32 cho các bản ghi, trang và tệp tràn.

Các tải trọng ngắn và tải trọng không thể nén được lưu trữ nguyên trạng; một khung chỉ được thêm khi việc nén thực sự mang lại lợi ích. Phần đầu khung ghi nhận độ dài gốc và IEEE CRC-32. Khi giải gói, số hiệu kỳ diệu, phiên bản, độ dài và mã kiểm tra đều được xác minh, giúp phát hiện tình trạng bị cắt bớt hoặc hư hỏng. Giới hạn tối đa mặc định cho đầu ra đã giải nén là 64 MiB.

## Cách sử dụng

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Với các lệnh gọi tần suất cao, hãy tái sử dụng cùng một bộ đệm:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Giao diện

- `Frame::pack_adaptive`: Các tải trọng ngắn và tải trọng không thể nén được trả về nguyên trạng; các tải trọng thô bắt đầu bằng số hiệu kỳ diệu của khung luôn được đóng khung, đảm bảo hai dạng có thể phân biệt được.
- `Frame::pack_adaptive_into`: Ghi vào bộ đệm của bên gọi và tái sử dụng bộ đệm nén thông qua một `scratch` riêng biệt; khi nén lặp lại cùng kích thước, không còn đặt lại bộ đệm về không.
- `Frame::unpack`: Đầu vào chưa đóng khung được mượn trực tiếp; đầu vào đã đóng khung được giải nén và trả về dưới dạng byte sở hữu.
