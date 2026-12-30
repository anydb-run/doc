# ihash

Thư viện băm không mật mã học đa nền tảng dựa trên hàm vòng AES, hỗ trợ đầu ra mở rộng và mật mã dòng có thể định địa chỉ.

Trong thực nghiệm trên 6 máy chủ `x86_64` và `aarch64`, thông lượng lát cắt toàn chiều dài đứng đầu trong 16 thuật toán được thử, `HashMap` đứng đầu trong số các thuật toán vượt qua kiểm tra chất lượng, và 32 / 64 / 128 / 256 bit đều đạt không lỗi [smhasher3](https://crates.io/crates/smhasher3) 20 bộ kiểm tra chất lượng thống kê (không dùng cho mục đích mật mã học, không cung cấp bảo đảm chống va chạm mật mã học).

Hàm băm phi mã hóa thông dụng thường phải đối mặt với hai đánh đổi kỹ thuật:

- Các bản triển khai chỉ theo đuổi tốc độ bảng băm không đảm bảo kết quả nhất quán giữa các kiến trúc.
- Các bản triển khai chỉ hướng đến tập lệnh phần cứng không thể biên dịch trong môi trường WebAssembly hoặc không có phần mở rộng AES.

`ihash` cung cấp digest nhất quán theo tiền tố 32 / 64 / 128 / 256 bit, luồng khóa streaming có độ dài tùy ý và trạng thái bảng băm 8 byte.

Kết quả đầu ra tương đương từng bit giữa `x86_64`, `x86`, `aarch64`, cơ sở dự phòng T-table vô hướng tích hợp ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) và vector phần mềm thuần CPU ([fearless_simd](https://docs.rs/fearless_simd)), hỗ trợ `#![no_std]` và xuất khẩu ABI của C.

${ ./bench/overview.md }

## Sử dụng

Mã ví dụ hoàn chỉnh xem tại [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), lệnh chạy:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // API mặc định không hạt (xác định và đúng từng bit trên x86_64, aarch64 và CPU thuần).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Mật mã luồng có thể định vị (khóa mặc định không hạt hoặc luồng khóa đã đặt hạt).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Cấu hình biên dịch

Khuyến nghị bật các đặc tính AES phần cứng và SIMD cơ bản trong `.cargo/config.toml` tại thư mục gốc của dự án hoặc workspace:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Tại sao cần bật?

- Rust mặc định chỉ biên dịch theo tuyến lệnh tối thiểu chung; khi chưa bật `+aes`, AES phần cứng phải được chuyển tiếp qua bảng con trỏ hàm thời gian chạy, trình biên dịch không thể nội tuyến nó vào vòng lặp thăm dò `HashMap` và các điểm gọi khóa ngắn `<= 128 B`.
- Sau khi bật, `0..=128 B` có thể nội tuyến trực tiếp xuyên crate thành lệnh AES gốc; khi bật `std`, `x86_64` đối với `> 128 B` vẫn tự động nâng cấp lên `AVX + AES`, `AVX2 + VAES` hoặc `AVX-512F + VAES` theo phát hiện thời gian chạy.
- Độ phổ biến phần cứng: `x86_64` từ Intel Westmere (2010), AMD Bulldozer (2011) trở về sau, cùng bộ xử lý `aarch64` máy chủ, desktop và mobile chủ đạo đều được trang bị AES phần cứng sẵn có.
- Môi trường không có AES phần cứng: chỉ cần bỏ qua `rustflags` để tự động dùng phương án dự phòng T-table vô hướng tích hợp; `RISC-V` và `WebAssembly` không cần cấu hình thêm; nếu cần gia tốc vector phần mềm thuần CPU, hãy bật đặc tính `cpu` và gọi `ihash::cpu`.

## Giao diện

### Giao diện mặc định không hạt

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, khi bật `std` thì thực thi `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, triển khai `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (dưới `std` là hạt ngẫu nhiên độc lập cho từng luồng, dưới `no_std` dùng hạt dự phòng `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (khi bật `std` thì được cung cấp dựa trên `hashbrown`, hỗ trợ `new()` và `with_capacity(cap)`)

### Module hạt giống tường minh

Khi truyền vào hạt `u64` cố định, gọi hàm tương ứng dưới `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (dẫn xuất từ `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (hai cái sau cần `std`)

### Dự phòng thuần phần mềm và giao diện C

- `ihash::cpu` (cần đặc tính `cpu`): sao chép toàn bộ hàm của module gốc, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (cần `std`, dùng chung `HashMapExt` / `HashSetExt` của module gốc) và submodule `cpu::seed`, đồng thời cung cấp các điểm vào `*_with_level`, `with_level` và `from_root_with_level` chỉ định `fearless_simd::Level` cho hàm tự do, `Stream`, `IHasher`, `IBuildHasher` và xây dựng bộ chứa có hạt.
- `ihash::c` (cần tính năng `c`): xuất khẩu các ký hiệu ABI của C tương ứng với tệp tiêu đề [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` và các điểm vào `*_seed` tương ứng), có thể chạy `cargo rustc -p ihash --release --features c --crate-type staticlib` để xây dựng thư viện tĩnh.

## Công tắc tính năng

- `std` (bật mặc định): kích hoạt `HashMap` / `HashSet`, chuyển tiếp bộ lệnh thời gian chạy, `std::io::Read` và hạt bảng băm ngẫu nhiên cho từng luồng. Tắt đi sẽ ở môi trường `#![no_std]`.
- `cpu`: Bật thực hiện AES thuần phần mềm + dự phòng SIMD của `ihash::cpu`
- `c`: Xuất ký hiệu ABI C ổn định của `ihash::c`

## Đầu ra mở rộng và luồng có định địa chỉ

### Đồng nhất tiền tố và định vị ngẫu nhiên

Băm truyền thống chỉ trả về số nguyên độ dài cố định, khi cần thêm byte giả ngẫu thường phải thêm muối và tính lại. `ihash` mở rộng đầu ra thành luồng byte độ dài bất kỳ:

- Tiền tố tương đương bit-đến-bit: `hash32`, `hash64`, `hash128`, `hash256` lần lượt tương đương bit-đến-bit với 4, 8, 16, 32 byte đầu của đầu ra `hash_xof` và `Stream`; bản tóm tắt đa độ rộng của cùng một đầu vào có thể cắt một lần, không cần tính lại.
- Định vị thời gian hằng: `Stream::seek(pos)` tính trực tiếp luồng khóa cho bất kỳ độ lệch byte nào theo số khối hoặc giải mã XOR tại chỗ, không cần sinh tuần tự các byte phía trước.

### Scenario áp dụng

- Dẫn xuất nhiều bộ tham số từ một bản tóm tắt: tính `hash256` hoặc đọc `hash_xof` một lần, cắt ra nhiều bộ chỉ số bộ lọc Bloom, bảng trọng số hoặc vector khởi tạo.
- Hỗn loạn luồng phân mảnh và đọc đồng song song: nhiều luồng giữ cùng một nút gốc 256 bit `seek` đến độ lệch riêng và thực hiện `xor_keystream` song song.
- Kiểm tra tải xác định và sinh văn bản mẫu: thông qua `Stream` sinh dạng luồng tải giả ngẫu tái lập được ở cấp GB, tránh phải phân bổ trước toàn bộ bộ nhớ.

`Stream` hướng đến các kịch bản hỗn loạn luồng tốc độ cao không mật mã học; khi cần đảm bảo bảo mật mật mã học và chống tấn công nên chọn bộ công cụ mật mã chuẩn.

## So sánh lựa chọn

Khi lựa chọn, ngoài thông lượng, còn cần đánh giá độ rộng bit đầu ra, tính nhất quán giữa các nền tảng và kích thước struct.

### Độ rộng bit đầu ra và mở rộng luồng

| Thuật toán | Bề rộng bit đầu ra  | Mở rộng đầu ra | Định vị ngẫu nhiên luồng đầu ra |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256 | Hỗ trợ         | Hỗ trợ                          |
| gxhash     | 32 / 64 / 128       | Không hỗ trợ   | Không hỗ trợ                    |
| lanehash   | 64 / 128            | Không hỗ trợ   | Không hỗ trợ                    |
| xxh3       | 64 / 128            | Không hỗ trợ   | Không hỗ trợ                    |
| foldhash   | 64                  | Không hỗ trợ   | Không hỗ trợ                    |
| ahash      | 64                  | Không hỗ trợ   | Không hỗ trợ                    |
| fxhash     | 32 / 64             | Không hỗ trợ   | Không hỗ trợ                    |

32 / 64 bit phù hợp cho bảng băm bộ nhớ và chia module phân mảnh; với chỉ mục nội dung lưu trữ, khử trùng lặp nội dung theo khối hoặc cache đối tượng cấp tỷ nên chọn 128 / 256 bit.

`ihash` dùng generic hằng thời gian biên dịch để cắt giảm số vòng nửa cao, các lời gọi bản tóm tắt ngắn không phát sinh chi phí vòng thêm.

### Tính nhất quán đa nền tảng và môi trường chạy

| Thuật toán | Nhất quán đa nền tảng                             | Không có phương án dự phòng AES phần cứng | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Phần cứng / Phần mềm / Vô hướng                   | Hỗ trợ                                    | Hỗ trợ       |
| gxhash     | Nhất quán giữa các phần cứng cùng phiên bản chính | Biên dịch thất bại                        | Hỗ trợ       |
| lanehash   | Nhất quán đa nền tảng                             | Hỗ trợ                                    | Hỗ trợ       |
| xxh3       | Nhất quán đa nền tảng                             | Hỗ trợ                                    | Hỗ trợ       |
| foldhash   | Không đảm bảo                                     | Hỗ trợ                                    | Hỗ trợ       |
| ahash      | Không đảm bảo                                     | Hỗ trợ                                    | Hỗ trợ       |
| fxhash     | Không đảm bảo                                     | Hỗ trợ                                    | Hỗ trợ       |

`foldhash`, `ahash` và `fxhash` hướng đến bảng băm bộ nhớ đơn tiến trình, không đảm bảo bản tóm tắt tương đương giữa các kiến trúc; xác minh chỉ mục lưu trữ và phân mảnh cache đa đầu cuối yêu cầu nhất quán bit-đến-bit đa nền tảng.

### Kích thước trạng thái và chi phí bảng hash

Dưới đây là kích thước struct của bộ băm dòng và trạng thái hạt giống bảng ở mục tiêu 64 bit (đơn vị: byte; `ahash` khi dự phòng mềm trạng thái dòng là 32 byte, khi bật AES phần cứng `x86_64` là 48 byte; `xxh3` dùng hạt giống/khóa tùy chỉnh thì bộ khởi tạo và trạng thái dòng lần lượt tăng lên 216 và 576 byte):

| Thuật toán | Trạng thái dạng luồng | Trạng thái hạt giống bảng |
| -------- | -------: | ---------: |
| ihash      |                     8 |                         8 |
| gxhash     |                    16 |                        16 |
| lanehash   |                    48 |                        24 |
| xxh3       |                   384 |                         0 |
| foldhash   |                    48 |                         8 |
| ahash      |                    32 |                        32 |
| fxhash     |                     8 |                         0 |
| std        |                    72 |                        16 |

Cả `IBuildHasher` và `IHasher` đều chỉ chiếm 8 byte, giảm dung lượng metadata khi quản lý nhiều bảng nhỏ, và đường nóng có thể giữ trực tiếp trong một register chung 64 bit duy nhất.

${ ./bench/quality.md }

## Nguyên lý thiết kế

`ihash` kết hợp lan truyền hàm vòng AES một lệnh của [gxhash](https://docs.rs/gxhash), sọc song song đa đường của [lanehash](https://crates.io/crates/lanehash) và gấp trạng thái một register của [foldhash](https://docs.rs/foldhash), đảm bảo mỗi 16 byte đầu vào trải qua ít nhất một vòng biến đổi trạng thái AES.

Thời gian biên dịch, từ hạt chính cố định, dùng `SplitMix64` sinh toàn bộ hằng số vòng và khóa ban đầu 16 đường, đóng gói trong bảng hằng số chỉ đọc `TBL` căn chỉnh 64 byte; cho đường nhanh không hạt, `TBL` tiền khai triển `sv0 = F(fin_li[6])` và khóa tiền XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, tiết kiệm thao tác khai triển hạt mỗi lần gọi.

Phần dưới dùng `F(x) = MixColumns(ShiftRows(SubBytes(x)))` để ký hiệu vòng AES không khóa đầy đủ, `FL(x) = ShiftRows(SubBytes(x))` ký hiệu vòng AES cuối bỏ trộn cột, `+` ký hiệu phép cộng vector vòng hai kênh 64 bit `u64x2::wrapping_add`, khóa độ dài phát xạ bốn cột ký là `lk = [len32; 4]` (`> 2048 B` thì gấp 32 bit cao thành `(len as u32) ^ ((len >> 32) as u32)`).

### Hấp thụ phân cấp

| Phân hạng độ dài | Số đường song song | Cấu trúc hấp thụ và trộn                                                                                                                                                                                                                                                                                                       |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                  1 | Nạp toàn bộ khối `16 B`、`8..=15 B` đầu cuối đôi 8B、`4..=7 B` đầu cuối đôi 4B、`1..=3 B` lấy mẫu `[0, len >> 1, len - 1]`、`0 B` lấy vector không; có hạt giống trước tiên triển khai `sv = F([seed, seed] ^ c)`, tính `u = F(F(b ^ sv) ^ lk)`, sau đó qua đầu ra tiền truyền `lo = F(u) + u`                                 |
| `17..=32 B`      |                  2 | Hai đường song song hấp thụ 16B đầu cuối được `a = F(b0 ^ k0)` và `c = F(b1 ^ k1)`, đường 0 trước tiên trộn `lk` qua một vòng `F` sau đó hợp nhất với đường 1: `u = F(F(a ^ lk) ^ c)`, đầu ra tiền truyền `lo = F(u) + u`                                                                                                      |
| `33..=64 B`      |                  4 | Bốn đường song song hấp thụ 32B đầu cuối (`[ptr, ptr+16, end-32, end-16]`) được `l_i = F(b_i ^ key_i)`, đi vào bộ kết thúc bất đối xứng 4 đường                                                                                                                                                                                |
| `65..=128 B`     |                  4 | Vòng đầu bốn đường hấp thụ 64B phía trước `head[0..4]`, vòng tiếp theo đường `i` dùng vị trí đối xứng `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) làm đầu vào hấp thụ một vòng `F`, không vòng AES bổ sung nào, triệt tiêu sai phân khóa thưa và byte trùng lặp                                                            |
| `129..=512 B`    |                  4 | `129..=192 B` đi đường nhanh 3 dải; phần còn lại hấp thụ theo dải 64B xen kẽ thứ tự thuận và hoán vị nửa rộng `i ^ 2`, đoạn cuối xử lý `end - 128` và `end - 64` rồi hợp nhất                                                                                                                                                  |
| `513..=2048 B`   |                  8 | Bước 128B, hấp thụ nửa nhóm xen kẽ 64B, đoạn cuối tại `end - 128` hoán vị 32B `i ^ 2`, hợp nhất về 4 đường theo `p_i = F(A_i) ^ A_{i+4}` (`A_i` là trạng thái sau hấp thụ của từng đường)                                                                                                                                      |
| `> 2048 B`       |                 16 | Hấp thụ theo dải 256B xen kẽ chéo nhóm (`lo`/`hi` hoán đổi nửa nhóm) và thứ tự thuận, luôn đọc theo thứ tự địa chỉ tăng; `x86` / `x86_64` ở `> 32 KiB` tải trước 768..1152 B vào bộ đệm L1; đoạn cuối `end - 256` hoán đổi nhóm hấp thụ sau đó gấp hai cấp (`m_i = F(A_i) ^ A_{i+8}`, rồi `p_i = F(m_i) ^ m_{i+4}`) về 4 đường |

### Kết thúc bất đối xứng và dẫn xuất nửa cao

Trạng thái 4 đường `[l0, l1, l2, l3]` vào bộ kết thúc bất đối xứng để triệt tiêu loại trừ tuyến tính cột đồng cấu và phân biệt viên cắt cụt:

1. Kênh 0 thực hiện vòng cuối không trộn cột và XOR với kênh 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` một lệnh `aese` thay cho `aesmc`, `x86` một lệnh `aesenclast`).
2. Kênh 1 qua một vòng `F` rồi cộng vector 64 bit với kênh 3, sau đó dệt xen kẽ byte nửa cao-thấp: `q1 = zip_u8(F(l1) + l3)`, phá vỡ căn chỉnh cột và triệt tiêu XOR.
3. Hợp nhất hai nhánh và qua phản hồi phía trước Davies-Meyer số học để xuất 128 bit thấp: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Nửa cao 256 bit `hi` được bật theo nhu cầu bằng generic hằng thời gian biên dịch `const HI: bool` (`hash32` / `hash64` / `hash128` cắt giảm thời gian biên dịch chi phí bằng 0), dẫn xuất từ `lo`, trạng thái trộn `mix` (kết thúc 4 đường lấy `q1`, `0..=16 B` lấy `sv`, `17..=32 B` lấy đầu ra đường 1 là `c`), khóa độ dài `lk` và hằng số kết thúc qua 3 vòng AES nối tiếp: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Đầu ra mở rộng và mật mã dòng

`hash_xof` và `Stream` dùng 32 byte đầu ra của `hash256` làm nút gốc `root`:

- Độ lệch `0..32` sao chép hoặc XOR trực tiếp lát cắt tương ứng của `root`, đảm bảo tiền tố bit-đến-bit khớp với `hash32` / `hash64` / `hash128` / `hash256`.
- Từ byte thứ 32, chạy 3 vòng AES-CTR rút gọn theo khối 16 byte: số khối `blk = (pos - 32) / 16` xây dựng bộ đếm `(blk, blk.wrapping_mul(M_CTR))`, dẫn xuất từ `root` và hằng số dòng 3 bộ khóa vòng `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, qua 2 vòng `F` và 1 vòng `FL` rồi XOR kết thúc với `rk0` để xuất.
- Đường phần cứng tính song song theo 8 luồng 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 luồng 128 bit (32 bit `x86`) hoặc 4 luồng vector rộng (`VAES256` mỗi lần 8 khối, `VAES512` mỗi lần 16 khối), hỗ trợ trực tiếp nhảy độ dời bất kỳ.

### Thích ứng phần cứng và dự phòng phần mềm

- AES hợp nhất hai nghĩa: thời gian biên dịch dùng `AesMode` phân biệt `PreXor` (XOR hợp nhất trước, `aarch64` `aese + aesmc` hợp nhất macro và T-table vô hướng) và `PostXor` (XOR hợp nhất sau, `x86` / `x86_64` `aesenc` / `aesenclast` gốc), vòng nóng không đưa thêm lệnh XOR.
- Nội tuyến tĩnh và chuyển tiếp thời gian chạy: dưới `std` chuyển tiếp theo nhu cầu đến `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` hoặc T-table vô hướng; `x86` / `x86_64` khi bật `+aes,+sse2` thời gian biên dịch, `0..=128 B` nội tuyến trực tiếp, `> 128 B` vẫn tự động nâng cấp lên backend rộng hơn theo phát hiện thời gian chạy.
- Vector phần mềm thuần ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` dùng T-table vô hướng 4×1 KiB căn chỉnh 64 byte ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` dùng phân khối dải 4/8 luồng; `> 2048 B` luân chuyển tại chỗ 16 luồng trạng thái bằng cách xử lý từng lô 32 nhóm dải kép trên 4 nhóm lát cắt trạng thái 64B để loại bỏ tràn thanh ghi; `>= 64 B` đầu ra luồng dùng 4 khối song song chạy 3 vòng SIMD CTR; phân phối biên dịch không điều kiện nền tảng dựa trên [fearless_simd](https://docs.rs/fearless_simd), backend tra bảng byte rộng (NEON `TBL4`, AVX-512, WASM) dùng S-box toàn bảng, AVX2 / SSE4.2 dùng tra bảng tháp trường hợp thành `GF((2^4)^2)`, khi không có hoán vị byte phần cứng tự động chuyển về T-table vô hướng, kết quả tương đương từng bit.

### Trạng thái bảng băm và cách ly hạt

`IHasher` nén trạng thái luồng thành một `u64` 8 byte: số nguyên cố định và ghi lát cắt `0..=64 B` đi đường nhanh nhân gấp 64×64->128 bit, ghi lát cắt `> 64 B` dự phòng về đường AES chính 64 bit (đầu ra 128 bit `finish_u128` thực hiện thêm một lần nhân gấp lên trạng thái để sinh 64 bit cao).

Khi bật `std`, `IBuildHasher::default()` thực hiện bước tiến tỷ lệ vàng không khóa từ khe chứa hạt giống được khởi tạo bởi `RandomState` cục bộ luồng, rồi gấp rút ra hạt giống độc lập cho mỗi bảng; vừa duy trì dung lượng trạng thái 8 byte vừa chống lại tấn công tràn băm xuyên khóa/xuyên bảng (xem bài kiểm tra đối chứng tại [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
