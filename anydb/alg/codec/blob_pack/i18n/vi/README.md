# blob_pack

Thư viện gói cuộn bất biến cho lưu trữ đối tượng tệp nhỏ quy mô lớn và nhật ký khóa-giá trị, implement bằng Rust thuần an toàn và hỗ trợ `no_std`. Kết hợp [ptr_mph](https://crates.io/crates/ptr_mph) và [eliasfano](https://crates.io/crates/eliasfano) để xây dựng chỉ mục đuôi nén, đảm bảo tính toàn vẹn và không giả dương cho lần đọc phạm vi đơn lẻ nhờ CRC32C kép.

Gom hàng chục nghìn tệp nhỏ vào các cuộn gói chỉ đọc theo ranh giới căn chỉnh, loại bỏ chi phí inode khổng lồ của hệ thống tệp cơ sở, và cung cấp trình lập kế hoạch chọn cuộn thu hồi phóng đại không gian thuần không trạng thái.

## Tính năng

- Căn chỉnh ghi thêm: `PackBuilder` hỗ trợ căn chỉnh lũy thừa từ 64 byte đến 64 KiB, đóng gói từng mục với số thứ tự, độ dài và đầu kiểm tra CRC32C
- Chỉ mục đuôi nén: Tái sử dụng băm hoàn hảo tối thiểu [ptr_mph](https://crates.io/crates/ptr_mph) và mã hóa dịch chuyển đơn điệu [eliasfano](https://crates.io/crates/eliasfano), kết hợp kiểm tra CRC32C kép slicing-by-8 trên khối đuôi `PackTrailer` 48 byte
- Không giả dương cho lần đọc phạm vi đơn lẻ: `PackIndexRef::locate` và giao diện batch vector hóa `locate_batch` cho ra khoảng đọc phạm vi ứng viên trong thời gian hằng, `decode_needle_record` kiểm tra nghiêm ngặt số thứ tự, độ dài và CRC32C, khóa không tồn tại sẽ không trả về kết quả giả dương
- Xem toàn cuộn không sao chép: `PackView` cung cấp đọc theo số thứ tự và bộ lặp kiểm tra tuần tự
- Lập kế hoạch thu hồi tất định: `CompactionPicker` chọn cuộn trong ngân sách IO theo tỷ lệ sống tăng dần, số byte có thể thu hồi giảm dần và số cuộn tăng dần
- Implement không `unsafe`, hỗ trợ `no_std` kèm `alloc`

## Demo sử dụng

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Gom các đối tượng nhỏ theo căn chỉnh 64 byte.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Truy vấn xem toàn cuộn không sao chép trong bộ nhớ.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Mô phỏng lần đọc phạm vi đơn lẻ ở xa dựa trên khối đuôi và chỉ mục.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Chọn tất định các cuộn gói cần thu hồi nén.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Mô tả giao diện

- `PackBuilder`: Thêm các đối tượng nhỏ và tạo trình tự byte bất biến bao gồm nội dung chính, chỉ mục đuôi và khối đuôi
- `PackTrailer`: Mã hóa/giải mã khối đuôi cố định 48 byte, kiểm tra số ma thuật, phiên bản, bit dự phòng, căn chỉnh và CRC32C
- `PackIndexRef`: Xem không sao chép chỉ vay mượn khối đuôi và chỉ mục đuôi, cung cấp `locate` và `span_at_phys`
- `PackView` và `PackIter`: Xem không sao chép và bộ lặp kiểm tra tuần tự cho toàn bộ cuộn gói
- `decode_needle_record`: Kiểm tra số thứ tự, độ dài và CRC32C trả về từ một lần đọc phạm vi ở xa
- `CompactionPicker`, `CompactionPolicy` và `PackStat`: Trình lập kế hoạch chọn cuộn thu hồi không trạng thái
- `Error`: Danh mục lỗi xây dựng, phân tích và kiểm tra, thực hiện `Display` và `core::error::Error`
