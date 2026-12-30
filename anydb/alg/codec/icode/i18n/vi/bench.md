Dựa trên bốn bộ dữ liệu từ [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`, mã đánh giá xem tại [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), kết quả trung bình nhân khi so sánh với `bitcode 0.6.9` trên hai nền tảng Apple M2 Max và AMD EPYC: dung lượng mã hóa gốc giảm 33,2% (`zlib` giảm 13,4%, `zstd` giảm 9,2%), tốc độ giải mã nhanh hơn 1,25 lần, nén lại bằng `zstd` nhanh hơn 2,15 lần; chi tiết đầy đủ theo từng kịch bản xem ở phần "Chi tiết đánh giá hiệu năng" cuối bài.

![So sánh tốc độ tuần tự hóa, giải tuần tự hóa và nén zstd liên nền tảng](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![So sánh kích thước mã hóa và kích thước nén lần hai](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Tỷ lệ tăng tốc trung bình nhân trên hai nền tảng (`bitcode / icode`, lớn hơn `1.00x` nghĩa là `icode` nhanh hơn):

| Nền tảng | Tuần tự hóa | Giải mã | Giải mã mượn | Nén zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
