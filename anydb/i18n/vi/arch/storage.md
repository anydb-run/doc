# Tầng lưu trữ đối tượng

Tầng lưu trữ đối tượng là nền tảng lưu trữ bền vững của toàn bộ hệ thống, thiết kế theo mô hình nút đối đẳng, không phụ thuộc dịch vụ bên ngoài mà vẫn thiết lập được đồng thuận, lưu trữ dữ liệu dựa trên mã sửa xóa và nén trong suốt phân tầng, hỗ trợ mở rộng nóng trực tuyến không cần dừng dịch vụ.

## Tương thích giao thức S3

- Giao diện tiêu chuẩn, dùng được ngay:

  Về phía bên ngoài, tương thích gốc giao thức S3, hỗ trợ xác thực chữ ký, tải lên phân mảnh, kiểm soát phiên bản, mã hóa phía máy chủ, chính sách truy cập, cấu hình xuyên miền và tự động dọn dẹp theo vòng đời.

  Các client S3 và công cụ hiện có ở mọi ngôn ngữ có thể kết nối trực tiếp mà không cần thay đổi.

- Tối ưu hóa thống nhất cho đối tượng lớn và nhỏ:

  Đối tượng nhỏ được tự động đóng gói và gộp trước khi ghi, tránh việc hàng loạt tệp nhỏ làm tràn chỉ mục; đối tượng lớn sử dụng đọc/ghi dạng luồng, không đưa toàn bộ tệp vào bộ nhớ đệm.

  Bucket lưu trữ và siêu dữ liệu đối tượng tái sử dụng tầng cặp khóa-trị phân tán, khối dữ liệu thực được ghi trực tiếp xuống tầng lưu trữ đối tượng.

## Lưu trữ mã sửa xóa

- Cấu hình linh hoạt theo quy mô cụm:

  Mã sửa xóa cắt một bản dữ liệu thành `K` khối dữ liệu, tính thêm `M` khối kiểm tra, tổng cộng `K+M` phân mảnh, phân tán lưu trên các nút hoặc ổ đĩa khác nhau.

  Cho dù bị hỏng là khối dữ liệu hay khối kiểm tra, chỉ cần số phân mảnh hỏng đồng thời không vượt quá `M`, thì bất kỳ `K` phân mảnh nào còn lại đều đủ để khôi phục hoàn toàn dữ liệu gốc。

  Ví dụ `2+1` tổng 3 phần, hỏng bất kỳ 1 phần, 2 phần còn lại đủ khôi phục; `4+2` tổng 6 phần, hỏng đồng thời bất kỳ 2 phần vẫn khôi phục hoàn toàn.

  Máy đơn mặc định ghi trực tiếp (`1+0`), không có độ dự phòng thêm.

  Cụm càng nhiều nút, khối kiểm tra càng được phân bổ cho nhiều khối dữ liệu hơn, chi phí lưu trữ hiệu dụng trên đơn vị càng thấp.

  Cụm nhỏ 3 nút có thể cấu hình `2+1`, chỉ cần 1,5 lần dung lượng, tiết kiệm 50% ổ đĩa so với ba bản sao; từ 6 ổ trở lên có thể cấu hình `4+2`, với cùng 1,5 lần dung lượng có thể chịu đồng thời hai ổ hỏng; cụm lớn từ 10 ổ trở lên có thể cấu hình `8+2` hoặc `16+4`, chỉ cần 1,25 lần dung lượng, tiết kiệm hơn 58% ổ đĩa so với ba bản sao.

- Bỏ qua ổ chậm và đọc song song:

  Hệ thống theo dõi thời gian thực tình trạng sức khỏe của từng ổ đĩa, gặp ổ chậm hoặc ổ hỏng sẽ tự động bỏ qua.

  Khi đọc, nhiều ổ lấy dữ liệu song song, chỉ cần đủ `K` phân mảnh là ghép lại ngay dữ liệu hoàn chỉnh, không bị một ổ chậm kéo chậm phản hồi tổng thể.

- Tự chữa lành ở nền và tự nhường đường:

  Nền định kỳ kiểm tra và sửa chữa các phân mảnh dữ liệu bị hỏng hoặc thiếu.

  Khi phát hiện đọc/ghi trực tuyến đang bận, tác vụ tự chữa lành tự động giảm tốc nhường đường, không tranh đoạt băng thông nghiệp vụ.

## Nén trong suốt phân tầng

- Nén phân cấp dữ liệu nóng/lạnh:

  Tầng nền tích hợp `mzstd` (Zstandard) và LZ4, đều là triển khai thuần Rust.

  Dữ liệu nóng dùng nén tốc độ cao giữ độ trễ thấp, dữ liệu ấm/lạnh dùng `mzstd` tỷ lệ nén cao và hỗ trợ từ điển chia sẻ; với các loại dữ liệu phổ biến như bản ghi CSDL, JSON, nhật ký và văn bản, thường còn tiết kiệm thêm 50% đến 75% dung lượng.

- Tự động bỏ qua dữ liệu không nén được:

  Tự động nhận diện các định dạng đã nén như JPEG, PNG, WebP, MP4, GZIP và dữ liệu mã hóa cao entropi, không nén được thì ghi nguyên dạng xuống đĩa, không lãng phí CPU; khi lợi ích nén quá nhỏ cũng tự động lưu bản gốc.

- Giảm chi phí chồng lớp:

  Mã sửa xóa kết hợp nén trong suốt, so với phương án ba bản sao không nén truyền thống, dung lượng ổ đĩa cho văn bản và dữ liệu có cấu trúc phổ biến thường có thể giảm xuống còn một phần tư đến một phần tám。

## Mở rộng nóng trực tuyến và hạ tuyến êm

- Nâng cấp trực tuyến cho pool mới (ví dụ `2+1` lên `8+2`):

  `K+M` của các pool lưu trữ hiện có đã khóa trên đĩa, mở rộng không cần xóa ổ cũ để tính toán lại dữ liệu.

  Sau khi cụm mở rộng từ quy mô nhỏ, chỉ cần tổ chức các máy mới thành pool mới theo tỷ lệ rộng hơn tiết kiệm dung lượng (ví dụ `8+2`), hệ thống kiểm tra trước khi xác nhận tất cả nút mới đang trực tuyến, số lượng ổ khớp và địa chỉ không xung đột, sau đó đưa lên trực tuyến theo cách nguyên tử, toàn bộ quá trình không dừng dịch vụ。

  Mỗi nút liên tục giám sát thay đổi tô-pô cụm ở chế độ nền; khi có nút thêm, bớt hoặc đổi địa chỉ thì tự động làm mới kết nối kiểu nóng, không cần khởi động lại dịch vụ。

- Định hướng dữ liệu mới theo trọng số:

  Mỗi pool có thể điều chỉnh trọng số ghi độc lập. Sau khi pool mới được đưa lên, tăng trọng số của pool mới, dữ liệu mới sẽ tự động chảy vào pool tiết kiệm dung lượng hơn, dữ liệu cũ giữ ở pool gốc và đọc bình thường.

- Hạn tốc xả trống và ngừng sử dụng an toàn pool cũ:

  Khi cần ngừng sử dụng pool `2+1` cũ hoặc loại bỏ máy cũ, đặt trọng số của pool cũ về 0 để chuyển sang trạng thái xả trống.

  Nền sẽ hạn tốc độ di chuyển dữ liệu cũ sang pool mới, hỗ trợ tiếp tục từ điểm ngắt và xác nhận nội dung, chuyển đổi chỉ mục xong rồi mới xóa dữ liệu cũ; gặp ghi đồng thời thì tự động tránh, sau khi di chuyển hết có thể ngừng sử dụng an toàn pool cũ hoặc thu hồi máy cũ.

## Giao thức đồng thuận và định tuyến nhất quán

- Đồng thuận nhân chứng QuePaxa:

  Dựa trên [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) tự phát triển để quản lý thành viên cụm, phân mảnh thuộc về và chuyển đổi chủ/s dự phòng, không phụ thuộc cụm siêu dữ liệu độc lập.

  Trong điều kiện bình thường, một vòng qua lại mạng là đủ để xác nhận commit; khi gặp dao động mạng hoặc sự cố nút thì tự động chuyển đổi hội tụ, tránh não phân liệt。

- Định tuyến nhất quán MementoHash:

  Dựa trên [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) ánh xạ đều các phân mảnh đến từng nút, không cần duy trì vòng nút ảo cồng kềnh。

  Khi thêm hoặc loại bỏ nút thì chỉ di chuyển phần dữ liệu bị ảnh hưởng, tránh việc mở rộng kích thước gây đợt di chuyển dữ liệu toàn mạng。

## Thư mục cục bộ và ghi trực tiếp ổ trần Linux

Phát triển và triển khai nhẹ đọc ghi trực tiếp thư mục cục bộ, dùng được ngay。

Cụm sản xuất Linux có thể tiếp quản trực tiếp ổ cứng trần, bỏ qua hệ thống tệp để giảm chi phí bổ sung。

## Bước tiếp theo

- [Tầng cơ sở dữ liệu quan hệ](./db.md): tìm hiểu động cơ key-value phân tán xây trên lưu trữ đối tượng, bộ đệm hai cấp và triển khai tương thích PostgreSQL。
- [Khai báo và triển khai lưu trữ đối tượng](../storage/provision.md): cấu hình pool lưu trữ và khóa truy cập。
- [Đọc ghi và kết nối client](../storage/usage.md): sử dụng AWS CLI và SDK để đọc ghi đối tượng。
- [Mở rộng trực tuyến và vận hành](../storage/ops.md): kiểm tra trước, gắn pool mới, điều hướng theo trọng số và xả pool cũ。
- [Tham khảo tệp cấu hình](../deploy/config.md): xem mô tả đầy đủ các mục cấu hình của `obj.nt` và `s3.nt`。
