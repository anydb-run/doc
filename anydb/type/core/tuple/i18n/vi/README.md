# anydb_tuple

Lớp mã hóa/giải mã giữa các giá trị PostgreSQL và định dạng lưu trữ TiKV 9 (định dạng hàng v2, Comparable Datum, `VectorFloat32` và khóa logic tương đối).

Công cụ thực thi cục bộ, bộ lưu trữ hàng TiKV và Coprocessor DAG đều dùng chung lớp này, đảm bảo tính nhất quán ở cấp byte giữa ghi và đọc. Khóa luôn là khóa logic tương đối; tiền tố `x{keyspace}` chỉ được chèn hoặc loại bỏ bởi `kv/tikv`.

## Cách sử dụng

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Giá trị hàng sử dụng phần tải v2 cô đọng; cột NULL chỉ ghi nhận ID cột.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // Lõi khoảng cách tích lũy bằng f32, tương thích với TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: đảo bit dấu; NaN dấu phẩy động được chuẩn hóa để xếp trên +∞.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Giao diện

### Định dạng hàng v2

- `RowColumn`: ID cột và phần tải cô đọng; `None` biểu thị NULL.
- `encode_row`: hàng nhỏ dùng `u8`/`u16_le`; khi ID cột vượt 255 hoặc phần tải vượt 65535 byte, tự động chuyển sang định dạng hàng lớn `u32_le`.
- `encode_row_with_checksum_stream`: ghi các giá trị cột đã chuẩn hóa theo thứ tự tăng của ID cột vào CRC32 dạng luồng, thêm phần đuôi 5 byte hoặc 9 byte, không cấp phát bộ đệm trung gian trong toàn bộ quá trình.
- `RowV2`: sau khi phân tích, tìm kiếm nhị phân theo ID cột; `get` và `is_null` không giải tuần tự hóa các cột khác. `verify_checksum_stream` tính lại checksum theo dạng luồng và so sánh với checksum ở phần đuôi.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: lần lượt tạo mã hóa khóa có thể so sánh và mã hóa giá trị cô đọng; `encode_key_li` có thể mã hóa liên tiếp nhiều giá trị.
- Mã hóa khóa có thể so sánh trước tiên chuẩn hóa `-0.0` thành `+0.0`, sau đó chuẩn hóa tất cả `NaN` (kể cả NaN âm) thành `NaN` dương theo quy chuẩn, cuối cùng đảo bit dấu; do đó `NaN` lớn hơn +∞ và bằng chính nó. Mã hóa giá trị giữ nguyên dấu của `-0.0` và phần tải NaN gốc, đảm bảo nhất quán từng byte với TiKV.
- Độ dài trong `COMPACT_BYTES` dùng số nguyên biến thiên zig-zag có dấu của TiKV, chứ không phải số nguyên biến thiên không dấu.

### Vector

- `VectorFloat32` / `VectorFloat32Ref`: gồm chiều `u32_le` theo sau là các giá trị `f32_le` liên tiếp; vector rỗng là `[0, 0, 0, 0]`.
- Nghiêm cấm `NaN` và +∞/-∞ khi xây dựng và giải mã.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: tương thích với TiKV, dùng `f32` để tích lũy.
- `l2_norm`: tương thích với pgvector, dùng `f64` để tích lũy.
- `cosine_distance`: trả về `NaN` cho vector không.

### Khóa logic

- `encode_i64` / `decode_i64`: số nguyên big-endian, bit dấu có trọng số cao nhất được đảo.
- Khóa hàng: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Khóa chỉ mục: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, mã hóa thành `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; khi độ dài ≤ 9 byte, TiKV có thể đọc nhầm thành mã hóa phiên bản cũ, do đó handle quá ngắn sẽ bị từ chối.
- `encode_memcmp` / `decode_memcmp`: chuỗi có thể so sánh trong bộ nhớ của TiKV, chia thành khối
