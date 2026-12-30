# xor_filter

Bộ lọc Binary Fuse tĩnh, dùng cho lớp lọc phân vùng SST của LSM.

Khi ghi, băm khóa thành `u64` để xây bảng; khi đọc chỉ trả lời “chắc chắn không tồn tại” hoặc “có thể tồn tại”, không có âm tính giả. Chỉ văn 8 bit với 1 triệu khóa khoảng 9 bits/key, tỷ lệ dương tính giả khoảng 0.4%, mỗi truy vấn 3 lần truy cập bộ nhớ.

Không phụ thuộc `std`, chỉ dùng `alloc`. Bộ lọc không tự mô tả: bộ mô tả, số lượng khóa, mảng chỉ văn là toàn bộ nội dung, số ma thuật, header, thứ tự byte và tổng kiểm tra do khe trang SST bên ngoài đảm nhận. Bên đọc có thể trực tiếp mượn chỉ văn từ khối đệm, không cần giải mã toàn bộ bộ lọc.

## Hiệu năng

1 triệu khóa, 100 nghìn truy vấn, Apple M2 Max, build release. Bảng tốc độ dùng thông lượng, đơn vị là triệu thao tác/giây, càng cao càng tốt; bảng bộ nhớ vẫn là càng thấp càng tốt. Đường tiền băm nhận `u64` đã được tầng trên tính sẵn, đường ihash key bắt đầu băm từ khóa gốc.

<!-- BENCH:BEGIN -->

![So sánh hiệu năng](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Cài đặt | Xây dựng M keys/s | Trúng M query/s | Không trúng M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（tiền băm） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（xem bộ đệm） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Cài đặt | bits/key | Tỷ lệ dương tính giả | Bộ nhớ |
| --- | ---: | ---: | ---: |
| xor_filter（tiền băm） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### So sánh tăng tốc vector đa nền tảng

Đo thực tế trên Apple M2 Max bằng `cargo +nightly bench -p xor_filter --bench simd` (262144 khóa, 100.000 lần truy vấn, kết quả của mọi đường dẫn vector và vô hướng hoàn toàn giống nhau):

- `FastLocalBloom` trúng: vô hướng 197.35 M query/s, vector 368.69 M query/s, theo lô 405.07 M query/s
- `FastLocalBloom` trượt: vô hướng 72.76 M query/s, vector 379.43 M query/s, theo lô 429.46 M query/s
- `Ribbon` 7 bit trúng: vô hướng 22.09 M query/s, vector 93.79 M query/s, theo lô 110.89 M query/s
- `Ribbon` 7 bit trượt: vô hướng 22.57 M query/s, vector 93.92 M query/s, theo lô 112.53 M query/s
- `Ribbon` 8 bit trúng: vô hướng 26.56 M query/s, vector 175.78 M query/s, theo lô 247.82 M query/s
- `Ribbon` 8 bit trượt: vô hướng 26.70 M query/s, vector 175.50 M query/s, theo lô 253.93 M query/s
- `Bf8` dò theo lô: trúng 1046.87 M query/s, trượt 982.24 M query/s

“Tiền băm” có nghĩa là đầu vào đã là `u64` của `ihash::hash64`, bộ lọc chỉ thực hiện một lần xoay bit theo seed, không tính toán băm đầy đủ nữa. Khi so sánh với `xorf`, `xorfilter-rs`, xem dòng này, cả ba đều chỉ đo bộ lọc thuần. “ihash key” bao gồm chi phí băm cho mỗi khóa, đại diện cho thời gian đầu-cuối từ byte khóa gốc vào bộ lọc.

Đường truy vấn mỗi khóa cố định 3 lần đọc chỉ văn, 3 lần XOR, một lần so sánh, không có nhánh. Truy vấn lô 4 luồng sắp xếp 12 lần đọc xen kẽ, phân vùng nhỏ nằm trong L1 thì nhanh hơn truy vấn từng hàng khoảng 10%.

Khi xây dựng, mảng chỉ văn khởi tạo bằng zero, các khe chưa phân bổ giữ nguyên 0, tiết kiệm một lần điền toàn bộ mảng. Xây dựng thất bại thử lại tối đa 1000 lần, mỗi lần chỉ đặt lại mảng đếm, cờ chiếm dụng khe và mảng chỉ văn, không phân bổ lại.

Khi xây dựng phân vùng, 4K khóa khoảng 11 bits/key, 32K khóa khoảng 9.75 bits/key, 64K khóa khoảng 9.5 bits/key, 1M khóa khoảng 9.0 bits/key; thông lượng truy vấn từ 4K đến 64K cơ bản không đổi. Lưu trữ liên tục có thể lấy 64K khóa; lưu trữ theo khe 4 KiB thì lấy 32K khóa, cửa sổ dò 3 KiB tối đa vượt 2 khe, 64K luôn vượt 2 khe.

Đối tượng so sánh là [xorf 0.13](https://crates.io/crates/xorf) và [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 và `xorfilter-rs` dùng cùng một tên thư viện, `fusefilter` 0.1.0 không thể biên dịch trên nightly hiện tại, cả hai không được đưa vào benchmark tự động.

`./bench.sh` sẽ chạy Criterion, đọc `target/criterion`, sinh SVG và thay thế bảng và hình ở trên. Khi tải lên thất bại, giữ nguyên tệp cục bộ `i18n/zh/bench.svg`.

## Sử dụng

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Cùng một khóa khi ghi và truy vấn phải dùng cùng một hàm băm. Giao diện khóa cố định dùng `ihash::hash64`. Nếu tầng trên đã tính xong băm này thì đi giao diện tiền băm để tái sử dụng, tránh băm lần hai.

## Giao diện

### Xây dựng

- `Bf8::from_keys(&keys)`: nhận khóa gốc, bên trong dùng `ihash::hash64` để băm, sắp xếp, khử trùng lặp.
- `Bf8::try_from_hashes(&hash_li)`: nhận hash ở bất kỳ thứ tự nào, bên trong sắp xếp và khử trùng lặp, phù hợp khi tầng trên đã tính sẵn hash.
- `Bf8::from_sorted_hashes(&hashes)`: yêu cầu tăng dần nghiêm ngặt, tiết kiệm sắp xếp và sao chép, phù hợp với hash đã có thứ tự ở giai đoạn xây dựng SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: tái tạo bộ lọc owned từ bộ mô tả và chỉ văn do người gọi sở hữu. Người gọi phải kiểm tra crc32 bên ngoài và độ dài trước.
- `Scratch::with_capacity(key_n)` dự trữ vùng đệm tạm tái sử dụng. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` tái sử dụng cùng một vùng đệm, tránh phân bổ lại mảng peeling cho mỗi phân vùng. Vùng đệm tạm không được tuần tự hóa, mảng xây dựng thuần khoảng 26 B/key, có đệm hash khoảng 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (hoặc `with_key_count_and_bits`): trình dựng bộ lọc Bloom dạng khối căn chỉnh 64 byte hướng tới việc dựng theo luồng một lượt duy nhất; khi gọi `push_hash` sẽ đặt bit trực tiếp mà không lưu đệm toàn bộ mảng băm, `finish()` trả về `None` khi đầu vào rỗng, có thể dùng `byte_len_for_keys` để ước lượng trước số byte cần cấp phát.

### Truy vấn

- `contains(hash)`: truy vấn `u64` đã băm sẵn, không băm lại.
- `contains_key(key)`: truy vấn khóa gốc, bên trong dùng `ihash::hash64` để băm.
- `contains_keys(keys, out)`: truy vấn lô khóa gốc, mỗi khóa chỉ băm một lần, 4 luồng xen kẽ.
- `contains_batch(hashes, out)`: truy vấn lô giá trị tiền băm, kết quả ghi vào `out`.
- `contains_batch_vec(hashes)`: truy vấn lô giá trị tiền băm, trả về `Vec<bool>` mới phân bổ.

Giao diện lô chỉ xử lý tiền tố chung của `keys` và `out`, các mục vượt quá giữ nguyên giá trị gốc.

### Mượn và tái tạo

- `as_ref()`: mượn bộ lọc không sao chép.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: tái tạo view từ bộ mô tả và lát cắt chỉ văn trong khối đệm, chỉ kiểm tra bố cục và độ dài.
- `Filter::from_parts` nhận `Vec`, `Ref::from_parts` nhận lát cắt; cái trước sở hữu chỉ văn, cái sau mượn.
- `desc()` trả về `Desc`, `fingerprint_li()` trả về mảng chỉ văn gốc.

`Bf8`, `Bf16`, `Bf32`, `Bf64` là các biệt danh cho bốn độ rộng chỉ văn. Mặc định dùng `Bf8`; cần tỷ lệ dương tính giả thấp hơn thì dùng `Bf16`, khoảng 18 bits/key, tỷ lệ dương tính giả khoảng 0.0015%.

### Dò theo khe

Mảng chỉ văn của SST có thể lưu trong các khe thô 4 KiB không liên tục. Khi đó không xây dựng `Ref`, mà dùng trực tiếp `Desc` để dò:

- `Desc::probe::<T>(hash)` trả về `Probe { fingerprint, index_li }`, ba chỉ số nằm trong ba đoạn liên tiếp, cửa sổ là `3 * seg_len`.
- Tầng lưu trữ dùng `index * size_of::<T>()` để đổi thành dịch chuyển byte, rồi chia cho `slot_bytes` để lấy số khe và dịch chuyển trong khe, chỉ nạp các khe phủ cửa sổ (32K thường 1 đến 2, 64K tối đa 3), kiểm tra crc khe rồi đọc ba chỉ văn và XOR.
- `Desc::fingerprint_len()` trả về tổng số chỉ văn, dùng để kiểm tra phạm vi phủ của khe.

Tính theo Bf8, phân vùng 32K khóa có `seg_len` là 1024, cửa sổ 3 KiB, tối đa vượt 2 khe 4 KiB; phân vùng 64K khóa cửa sổ 6 KiB, luôn vượt 2 khe (Bf16 cửa sổ 12 KiB, vượt 3 khe).

### Thông tin meta

- `len()`: số lượng hash đã chèn.
- `is_empty()`: có phải bộ lọc rỗng không.
- `bits_per_key()`: số bit chỉ văn cho mỗi khóa.
- `bytes()`: số byte của mảng chỉ văn, không gồm header bên ngoài và tổng kiểm tra.

## Định dạng phơi bày

Bộ lọc không viết header, cũng không viết số ma thuật. Khe trang SST bên ngoài chịu trách nhiệm kind, số phân vùng, độ dài và crc32, nên cùng một bộ chỉ văn có thể đặt vào trang SST, đệm hoặc mmap, không cần giải mã lại.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: số lượng hash đã chèn
- Mảng chỉ văn: `seg_count_len + 2 * seg_len` phần tử, độ rộng 8, 16, 32 hoặc 64 bit
- Thứ tự byte và tính toàn vẹn: do bên ngoài quyết định, ghi và đọc phải nhất quán

Độ dài mảng chỉ văn do bộ mô tả xác định duy nhất. `seg_len` là lũy thừa của 2 không nhỏ hơn 4, tối đa 1048576; `seg_count_len` là bội nguyên của `seg_len`.

Bộ lọc rỗng có `n` bằng 0, mảng chỉ văn rỗng, vẫn có thể truy vấn.

## Xây dựng thất bại và hỏng hóc

Xây dựng Binary Fuse có thể thất bại với đầu vào cực đoan, trả về `Error::BuildFailed`, không panic. Khi xây dựng phân vùng thất bại, chia đôi phân vùng và xây lại; vẫn thất bại thì không xây bộ lọc cho phân vùng đó, đường đọc truy vấn trực tiếp trang dữ liệu. Không thoái lui về Bloom.

Nội dung chỉ văn bị hỏng không phát hiện được bằng kiểm tra bố cục. Bên đọc phải kiểm tra crc32 bên ngoài trước, rồi gọi `Ref::from_parts`; bỏ qua kiểm tra có thể nhận sai khóa tồn tại thành không tồn tại. Bố cục không nhất quán trả về `Error::InvalidLayout` hoặc `Error::LengthMismatch`.

Phần triển khai phụ thuộc vào [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) và [ihash](https://crates.io/crates/ihash), tất cả đều dùng được trong `no_std`. Khi bật tính năng `std`, `FastLocalBloom`, `FastBloom` và `Ribbon` tự động kích hoạt tăng tốc vector đa nền tảng thông qua `fearless_simd`; khi không bật, chúng quay về triển khai vô hướng.
