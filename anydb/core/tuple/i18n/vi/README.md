# anydb_tuple

Lớp mã hóa-giải mã giữa giá trị PostgreSQL và định dạng lưu trữ TiKV 9: Row Format v2, Datum có thể so sánh, `VectorFloat32` và khóa logic tương đối.

Công cụ thực thi cục bộ, bộ lưu trữ hàng TiKV và Coprocessor DAG đều dùng chung lớp này, đảm bảo ghi và đọc nhất quán từng byte. Tất cả khóa đều là khóa logic tương đối, tiền tố `x{keyspace}` chỉ do `kv/tikv` chèn vào hoặc loại bỏ.

## Cách sử dụng

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Giá trị hàng sử dụng tải trọng v2 nén, cột NULL chỉ ghi lại ID cột.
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

  // Khoảng cách được tích lũy bằng f32 theo cách của TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum có thể so sánh: đảo bit dấu, NaN dạng dấu phẩy động được chuẩn hóa rồi xếp trên cả vô cùng dương.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Giao diện

### Định dạng hàng v2

- `RowColumn`: ID cột và tải trọng nén của một cột, `None` biểu thị NULL.
- `encode_row`: Hàng nhỏ dùng `u8`/`u16_le`, khi ID cột vượt 255 hoặc tải trọng vượt 65535 byte thì tự động chuyển sang hàng lớn `u32_le`.
- `encode_row_with_checksum_stream`: Ghi các giá trị cột đã chuẩn hóa theo thứ tự ID cột tăng dần vào CRC32 dạng luồng, sau đó thêm phần đuôi 5 byte hoặc 9 byte, toàn bộ quá trình không cấp phát bộ đệm trung gian.
- `RowV2`: Sau khi phân tích, tìm kiếm nhị phân theo ID cột, `get` và `is_null` đều không giải tuần tự hóa các cột khác; `verify_checksum_stream` tính toán lại và so sánh phần đuôi theo dạng luồng.

### Datum có thể so sánh

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Lần lượt tạo mã khóa có thể so sánh và mã giá trị nén; `encode_key_li` mã hóa liên tiếp nhiều giá trị.
- Mã khóa có thể so sánh trước tiên chuẩn hóa `-0.0` thành `+0.0`, sau đó chuẩn hóa tất cả `NaN` (kể cả NaN âm) thành NaN chuẩn dương, cuối cùng đảo bit dấu; do đó `NaN` lớn hơn vô cùng dương và bằng chính nó. Mã giá trị giữ nguyên dấu của `-0.0` và tải trọng NaN gốc, nhất quán từng byte với TiKV.
- Độ dài của `COMPACT_BYTES` sử dụng zig-zag varint có dấu của TiKV, chứ không phải varint không dấu.

### Vectơ

- `VectorFloat32` / `VectorFloat32Ref`: Chiều `u32_le` cộng với các `f32_le` liên tiếp, vectơ rỗng là `[0, 0, 0, 0]`.
- Quá trình xây dựng và giải mã nghiêm ngặt từ chối `NaN` và vô cùng dương/âm.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Tích lũy bằng `f32` theo cách của TiKV.
- `l2_norm`: Tích lũy bằng `f64` theo pgvector.
- `cosine_distance`: Vectơ không trả về `NaN`.

### Khóa logic

- `encode_i64` / `decode_i64`: Số nguyên big-endian có bit dấu cao nhất được đảo.
- Khóa hàng: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Khóa chỉ mục: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || giá trị cột || [handle]`.
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，`tail_len | 125 | 1 | 127 | u16_be(độ dài) | handle`；khi độ dài không vượt quá 9 byte sẽ bị TiKV đọc nhầm thành mã hóa cũ, do đó từ chối handle quá ngắn。
- `encode_scope_datum`：`_scope_id` của Mode A được mã hóa thành `[0x04, u64_be(scope_id)]`；`scope_range` / `scope_index_range` cho biết khoảng nửa mở của scope đó, giới hạn trên của `u64::MAX` là `[0x05]`。
- `encode_memcmp` / `decode_memcmp`：chuỗi có thể so sánh trong bộ nhớ của TiKV, mỗi nhóm 8 byte, bổ sung số không và ghi ký hiệu `0xFF - số byte cần bổ sung`。
