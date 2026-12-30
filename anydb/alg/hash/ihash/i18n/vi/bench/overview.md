## Đánh giá hiệu năng

Dưới đây là tổng hợp hiệu suất trung bình hình học đa nền tảng trên 6 máy chủ đo thực tế (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); bảng xếp hạng đầy đủ 16 nhóm thuật toán và danh sách lỗi xem tại [smhasher3](https://crates.io/crates/smhasher3).

Chi tiết phân hạng và biểu đồ từng nền tảng xem tại [Chi tiết đánh giá hiệu năng](#chi-tiet-danh-gia-hieu-nang) cuối bài.

![So sánh thông lượng trung bình hình học đa nền tảng](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Các thư viện đối chiếu bao gồm [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (phiên bản AES `lh_aes` và phiên bản thuần số học `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` và `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) và thư viện chuẩn `std`.

Thông lượng trung bình hình học đa máy trong kịch bản slice (đơn vị GiB/s, giá trị càng lớn càng nhanh):

| Thuật toán    | Đoạn ngắn 4..=128 B | Đoạn dài 256 B..=256 KiB | Đoạn ngắn ngẫu nhiên | Trung bình hình học |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                6.92 |                    39.40 |                 4.15 |               17.66 |
| gxhash4       |                6.26 |                    37.50 |                 4.02 |               16.42 |
| foldhash_fast |                5.31 |                    13.77 |                 3.51 |                8.87 |
| lh_aes        |                2.30 |                    27.62 |                 1.85 |                8.76 |
| lanehash64    |                2.94 |                    19.97 |                 2.11 |                8.25 |
| xxh3          |                4.04 |                    13.93 |                 2.59 |                7.86 |
| ahash         |                4.20 |                    13.00 |                 3.30 |                7.71 |

Thông lượng trung bình hình học đa máy cho `HashMap` dạng đa khóa (10.000 khóa, gồm URL 32..=59 B, đơn vị Mop/s, giá trị càng lớn càng nhanh):

| Bộ băm           | Đọc/ghi u64 | Đọc/ghi chuỗi ngắn | Đọc/ghi URL | Tổng trung bình hình học |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |       139.0 |               33.6 |        24.6 |                     48.6 |
| ihash            |       128.6 |               33.3 |        24.9 |                     47.4 |
| foldhash_fast    |       122.4 |               33.0 |        23.7 |                     45.7 |
| ahash            |       110.7 |               30.8 |        23.6 |                     43.2 |
| foldhash_quality |       111.3 |               31.3 |        22.4 |                     42.7 |
| gxhash4          |       105.9 |               29.8 |        23.1 |                     41.8 |
| rapidhash        |       106.9 |               29.6 |        21.3 |                     40.7 |
| std              |        61.6 |               26.3 |        16.4 |                     29.9 |

Giải thích về chất lượng và kịch bản:

- `gxhash4` không đạt 4 bộ kiểm tra của `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` và `foldhash_fast` đã lược bỏ hoặc đơn giản hóa bước kết thúc avalanche để tăng tốc đọc/ghi khóa ngắn, do đó không đạt kiểm tra `SMHasher3`. Chi tiết thất bại đầy đủ xem tại [smhasher3](https://crates.io/crates/smhasher3).
- Tất cả biến thể 32 / 64 / 128 / 256 bit của `ihash` đều đạt toàn bộ 20 bộ kiểm tra với 0 lỗi, chi tiết xem tại [Chất lượng băm](#chat-luong-bam).
