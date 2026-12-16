# anydb_tuple

Lớp mã hóa/giải mã giữa các giá trị PostgreSQL và định dạng lưu trữ TiKV 9: Định dạng hàng v2, Datum có thể so sánh, `VectorFloat32` và các khóa logic tương đối.

Công cụ thực thi cục bộ, bộ lưu trữ hàng TiKV và Coprocessor DAG đều dùng chung lớp này, đảm bảo tính nhất quán từng byte giữa ghi và đọc. Các khóa luôn là khóa logic tương đối; tiền tố `x{keyspace}` chỉ được chèn vào hoặc loại bỏ bởi `kv/tikv`.

## Cách sử dụng

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Các giá trị hàng dùng tải trọng v2 nén; cột NULL chỉ ghi ID cột.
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

  // Các kernel khoảng cách tích lũy bằng f32, tương tự TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum có thể so sánh: bit dấu bị đảo; NaN dấu phẩy động được chuẩn hóa để xếp phía trên vô cùng dương.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Giao diện

### Định dạng hàng v2

- `RowColumn`: ID của một cột và tải trọng nén; `None` biểu thị NULL.
- `encode_row`: các hàng nhỏ dùng `u8`/`u16_le`; khi ID cột vượt quá 255 hoặc tải trọng vượt quá 65535 byte, hàm tự chuyển sang `u32_le` dành cho hàng lớn.
- `encode_row_with_checksum_stream`: ghi các giá trị cột đã chuẩn hóa theo thứ tự ID cột tăng dần vào luồng CRC32, thêm phần đuôi 5 byte hoặc 9 byte và không cấp phát bộ đệm trung gian trong suốt quá trình.
- `RowV2`: sau khi phân tích, thực hiện tìm kiếm nhị phân theo ID cột; `get` và `is_null` không giải mã các cột khác. `verify_checksum_stream` tính lại checksum theo kiểu luồng và so sánh với phần đuôi.

### Datum có thể so sánh

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: lần lượt tạo mã hóa khóa có thể so sánh và mã hóa giá trị nén; `encode_key_li` mã hóa nhiều giá trị liên tiếp.
- Mã hóa khóa có thể so sánh trước tiên chuẩn hóa `-0.0` thành `+0.0`, sau đó chuẩn hóa tất cả các giá trị `NaN` (bao gồm cả NaN âm) thành giá trị `NaN` dương chính tắc, và cuối cùng đảo bit dấu; do đó, `NaN` được so sánh là lớn hơn vô cùng dương và bằng chính nó. Mã hóa giá trị giữ nguyên dấu của `-0.0` và phần dữ liệu gốc của NaN, đảm bảo tính nhất quán từng byte với TiKV.
- Độ dài trong `COMPACT_BYTES` sử dụng varint zig-zag có dấu của TiKV, không phải varint không dấu.

### Vector

- `VectorFloat32` / `VectorFloat32Ref`: chiều `u32_le` theo sau là các giá trị `f32_le` liên tiếp; một vector rỗng là `[0, 0, 0, 0]`.
- Việc xây dựng và giải mã nghiêm ngặt từ chối `NaN` và vô cùng dương/âm.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: tích lũy trong `f32`, tương tự TiKV.
- `l2_norm`: tích lũy trong `f64`, tương tự pgvector.
- `cosine_distance`: trả về `NaN` đối với vector không.

### Khóa logic

- `encode_i64` / `decode_i64`: số nguyên big-endian với bit dấu có trọng số cao nhất được đảo.
- Khóa hàng: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Khóa chỉ mục: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, được mã hóa thành `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; khi độ dài từ 9 byte trở xuống, TiKV có thể đọc nhầm thành định dạng mã hóa cũ, do đó các handle quá ngắn sẽ bị từ chối.
- `encode_scope_datum`: ở Chế độ A, `_scope_id` được mã hóa thành `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` tạo ra khoảng nửa mở cho phạm vi đó, với giới hạn trên là `u64::MAX` được mã hóa thành `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: chuỗi có thể so sánh trong bộ nhớ của TiKV, được nhóm thành các khối 8 byte, đệm bằng số không, và theo sau là dấu `0xFF - pad_bytes`.
