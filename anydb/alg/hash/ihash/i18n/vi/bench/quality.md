## Chất lượng băm

Lấy toàn bộ 20 bộ suite chất lượng của [smhasher3](https://crates.io/crates/smhasher3) được triển khai hoàn toàn bằng Rust làm chuẩn, cả 4 độ rộng bit đầu ra đều vượt qua với số lỗi bằng 0 (bao phủ `Sanity`, `Avalanche`, `BIC`, `Sparse` gồm 22,370,049 phím băm thưa 512-bit, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` và `BadSeeds`):

| Thuật toán | Độ rộng bit | Bộ kiểm thử đạt | Mục con đạt | Số lỗi |
| -------- | ---: | -------: | --------: | -----: |
| ihash32    |          32 |         20 / 20 |   188 / 188 |      0 |
| ihash64    |          64 |         20 / 20 |   189 / 189 |      0 |
| ihash128   |         128 |         20 / 20 |   189 / 189 |      0 |
| ihash256   |         256 |         20 / 20 |   187 / 187 |      0 |
