# fsst_str

Thư viện nén chuỗi ngắn dựa trên thuật toán bảng ký hiệu tĩnh FSST, hỗ trợ giải nén độc lập từng chuỗi và môi trường không có thư viện chuẩn.

Phù hợp với văn bản ngắn có độ lặp cao như URL, đường dẫn tệp, khóa thuê bao và trường nhật ký.

Sử dụng [fearless_simd](https://crates.io/crates/fearless_simd) để quét byte thoát; trên các khối dữ liệu không có byte thoát thì đi theo nhánh sao chép ký hiệu không rẽ nhánh.

${ ./bench.md }

## Tính năng

- Giải nén ngẫu nhiên từng chuỗi ngắn, không cần giải nén toàn bộ khối dữ liệu
- Huấn luyện bảng ký hiệu tĩnh qua nhiều vòng lặp, lọc chuỗi ngắn tần suất cao theo mức lợi ích
- Xác thực định dạng chặt chẽ và đóng gói bảng ký hiệu dạng compact; đầu vào bị hỏng sẽ trả về lỗi chứ không gây sập
- Quét byte thoát dùng SIMD an toàn có khả năng di chuyển, mặc định bật dò bộ lệnh thời gian chạy; tắt các tính năng mặc định thì dùng được trong môi trường không có thư viện chuẩn
- Không có mã không an toàn, không có phụ thuộc thời gian chạy bổ sung

## Minh họa sử dụng

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Huấn luyện bảng ký hiệu tĩnh từ mẫu
  let compressor = Compressor::train(&sample_li);
  // Đóng gói bảng ký hiệu và xác thực chặt chẽ khi giải đóng gói
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Tái sử dụng bộ đệm đầu ra để thực hiện nén và giải nén
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Giới diện

### Compressor

- `train`: Nhận lát cắt mẫu, thực hiện huấn luyện nhiều vòng lặp và xây dựng bộ nén
- `compress`: Xóa bộ đệm đầu ra rồi ghi luồng byte đã nén, thuận tiện cho tái sử dụng vòng lặp
- `compress_vec`: Nén và trả về mảng byte mới cấp phát
- `decompressor`: Tạo bộ giải nén độc lập cùng chia sẻ bảng ký hiệu
- `symbol_count`: Trả về số ký hiệu hiện có trong bảng ký hiệu

### Decompressor

- `to_bytes`: Xuất bảng ký hiệu thành chuỗi byte xác định
- `from_bytes`: Xác thực magic number, phiên bản, độ dài và ranh giới payload rồi nạp bảng ký hiệu
- `decompress`: Xóa bộ đệm đầu ra rồi thực hiện giải nén độc lập từng chuỗi
- `decompress_vec`: Giải nén và trả về mảng byte mới cấp phát
- `symbol_count`: Trả về số ký hiệu hiện có trong bảng ký hiệu

### Error

- `InvalidFormat`: Magic number, phiên bản hoặc bố cục byte phần đuôi không hợp lệ
- `Truncated`: Metadata của bảng, payload của bảng hoặc luồng byte thoát bị cắt cụt
- `InvalidSymbolCode`: Luồng nén tham chiếu mã hóa vượt phạm vi bảng ký hiệu hiện tại
- `InvalidTable`: Bảng ký hiệu đã đóng gói khai báo chiều dài ký hiệu không hợp lệ
