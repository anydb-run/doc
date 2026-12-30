# Lớp cơ sở dữ liệu quan hệ

Nằm trên lớp lưu trữ đối tượng, xây dựng cơ sở dữ liệu quan hệ phân tán tương thích gốc với PostgreSQL, cân bằng giữa tính gọn nhẹ trên một máy và khả năng mở rộng theo chiều ngang.

## Tương thích với PostgreSQL

- Tương thích giao thức và hệ sinh thái gốc:

  Tương thích trực tiếp với giao thức dòng của PostgreSQL, có thể dùng `psql` và các driver hiện có của nhiều ngôn ngữ để kết nối liền mạch mà không cần sửa đổi mã nghiệp vụ.

  Hỗ trợ giao dịch đầy đủ, tối ưu hóa truy vấn, sửa đổi bảng trực tuyến và sao chép logic; ngoài việc chạy như một máy chủ chính độc lập, còn có thể đăng ký luồng sao chép logic của PostgreSQL hiện có để sao lưu, phân luồng chỉ đọc hoặc di chuyển mượt mà.

- Các plugin tích hợp sẵn, sẵn sàng sử dụng:

  Chúng tôi đã viết lại các plugin PostgreSQL thường dùng sau đây bằng Rust và tích hợp trực tiếp vào engine, không cần cài đặt thư viện động bên ngoài, chỉ cần thực hiện `CREATE EXTENSION` là có thể kích hoạt:

  - [pgvector](https://github.com/pgvector/pgvector): Lưu trữ vector và truy xuất tương tự, dùng cho trí nhớ agent và tìm kiếm ngữ nghĩa.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tác vụ định kỳ tích hợp sẵn trong cơ sở dữ liệu, dùng cú pháp Cron tiêu chuẩn để thực thi SQL định kỳ.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): So khớp văn bản mờ và truy xuất tương tự dựa trên bộ ba ký tự.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Các hàm mã hóa và giải mã thường dùng như băm, mã hóa và tóm tắt mật khẩu.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Tạo UUID định danh duy nhất toàn cục theo nhiều định dạng tiêu chuẩn.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Kiểu chuỗi bỏ qua phân biệt chữ hoa chữ thường, thường dùng cho địa chỉ email và tên người dùng.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Loại bỏ dấu phụ của ký tự đa ngôn ngữ để thuận tiện cho việc tìm kiếm thống nhất.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Tính khoảng cách chỉnh sửa và độ tương tự về phát âm của chuỗi.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lưu trữ tập hợp cặp khóa-giá trị gọn nhẹ trong một cột duy nhất.

  Ngoài ra, engine còn hỗ trợ gốc tìm kiếm toàn văn bằng tiếng Trung và đa ngôn ngữ, đồng thời cung cấp lớp tương thích mở rộng C gốc để có thể tải các plugin PostgreSQL bên ngoài theo nhu cầu.

## Engine khóa-giá trị được xây dựng trên lưu trữ đối tượng

- Engine phân tán hướng lưu trữ đối tượng (tham khảo [SlateDB](https://github.com/slatedb/slatedb)):

  Cơ sở dữ liệu truyền thống ghi trực tiếp bảng và chỉ mục thành một loạt tệp cục bộ, bị giới hạn bởi dung lượng của một máy và số lượng descriptor tệp.

  AnyDB tham khảo ý tưởng của [SlateDB](https://github.com/slatedb/slatedb), xây dựng trực tiếp engine LSM phân tán trên lớp lưu trữ đối tượng: ghi trước tiên được ghi vào nhật ký ghi trước, sau khi dữ liệu được ghi xuống đĩa sẽ tạo thành các tệp dữ liệu có thứ tự không thể thay đổi và danh sách phiên bản, tất cả đều được lưu trữ ở lớp lưu trữ đối tượng.

  So với cơ sở dữ liệu phân tán ba bản sao truyền thống (dữ liệu được lưu ba bản sao, mỗi bản sao đều phải hợp nhất lặp lại), việc ghi trực tiếp lên lớp lưu trữ đối tượng kế thừa sẵn các ưu điểm của mã xóa lỗi và nén trong suốt, giúp tiết kiệm hơn một nửa dung lượng đĩa cứng, đồng thời loại bỏ lãng phí thêm về ghi và tài nguyên tính toán do hợp nhất lặp lại nhiều bản sao.

  Việc hợp nhất tệp dữ liệu và thu gom rác ở chế độ nền chỉ cần thực hiện một lần, đồng thời có thể phân tách cho tiến trình độc lập `anydb-compactd` triển khai trên máy giá rẻ để hoàn thành bất đồng bộ, không chiếm dụng CPU và băng thông đĩa của các truy vấn trực tuyến.

- Tích hợp lưu trữ đối tượng và engine cơ sở dữ liệu, loại bỏ chi phí gọi từ xa:

  Các giải pháp phổ biến trên thị trường kết hợp «cơ sở dữ liệu + lưu trữ đối tượng đám mây» mỗi lần ghi nhật ký xuống đĩa hoặc truy xuất dữ liệu lạnh đều phải thực hiện gọi HTTPS đến dịch vụ S3 bên ngoài, trải qua phân giải tên miền, bắt tay mã hóa, xác thực chữ ký và chuyển tiếp qua gateway, một yêu cầu đơn lẻ thường mất từ 10 đến 50 mili giây, thời gian trễ đuôi dài thường đạt từ 50 đến hơn 150 mili giây, và việc ghi tần suất cao còn phát sinh hóa đơn gọi giao diện đáng kể.

  AnyDB tích hợp lưu trữ đối tượng và engine cơ sở dữ liệu vào cùng một hệ thống, loại bỏ hoàn toàn đường link gateway S3 bên ngoài:

  Trên một máy đơn lẻ hoặc nút kết hợp lưu trữ và tính toán, engine cơ sở dữ liệu gọi trực tiếp lớp lưu trữ đối tượng trong cùng một tiến trình, không có chi phí tuần tự hóa mạng, trực tiếp sử dụng đọc ghi NVMe cục bộ, thời gian khứ hồi một lần ở mức 0,1 đến 0,5 mili giây.

  Trong cụm nhiều nút, ngay cả khi đọc ghi xuyên máy, các nút vẫn giao tiếp trực tiếp qua kết nối dài nhị phân QUIC nhẹ (mạng nội bộ mặc định truyền trực tiếp không mã hóa kết hợp kiểm tra CRC32C, khi qua mạng công cộng sẽ bật xác thực mã hóa TLS hai chiều theo nhu cầu), thời gian khứ hồi trong mạng cục bộ thường khoảng 0,5 đến 2 mili giây.

  Theo ước tính tổng hợp, so với kiến trúc kết nối lưu trữ đối tượng đám mây bên ngoài, hai đường dẫn cốt lõi là đồng bộ ghi nhật ký giao dịch xuống đĩa và truy xuất dữ liệu lạnh của AnyDB thường có độ trễ giảm từ 10 đến 50 lần (từ vài chục mili giây xuống mức dưới mili giây hoặc 1 đến 2 mili giây), đồng thời hoàn toàn loại bỏ chi phí tính theo yêu cầu của lưu trữ đối tượng bên ngoài.

  Trong thử nghiệm chuẩn YCSB trên máy 8 nhân, độ trễ trung vị của truy vấn điểm SQL đầu cuối khoảng 0,13 mili giây, độ trễ trung vị của tải hỗn hợp đọc-ghi khoảng 0,86 mili giây, phản hồi tổng thể gần bằng mức của cơ sở dữ liệu cục bộ.

## Bộ nhớ đệm hỗn hợp hai cấp và đọc lạnh theo nhu cầu

- Bộ nhớ đệm hỗn hợp hai cấp gồm bộ nhớ và đĩa cục bộ (tham khảo [foyer](https://github.com/foyer-rs/foyer)):

  Để vừa có được chi phí thấp và dung lượng không giới hạn của lưu trữ đối tượng, vừa có được độ trễ thấp như cơ sở dữ liệu cục bộ, engine đã tham khảo [foyer](https://github.com/foyer-rs/foyer) để triển khai bộ nhớ đệm hỗn hợp hai cấp không khóa cho mỗi nhân.

  Cấp thứ nhất sử dụng bộ nhớ đệm `S3-FIFO` trong bộ nhớ, cấp thứ hai sử dụng bộ nhớ đệm đĩa vùng NVMe cục bộ, và thông qua bộ lọc tần suất chỉ cho phép các khối dữ liệu nóng được truy cập lặp lại được ghi vào đĩa, tránh việc quét bảng lớn ngẫu nhiên làm tràn bộ nhớ đệm nóng.

  Các yêu cầu truy xuất đồng thời cùng một khối dữ liệu cũng sẽ tự động được hợp nhất và loại bỏ trùng lặp, ngăn chặn việc bộ nhớ đệm bị phá vỡ do hết hạn dữ liệu nóng.

- Đọc lạnh theo nhu cầu ở mức độ chi tiết:

  Khi truy vấn lạnh không tìm thấy dữ liệu trong bộ nhớ đệm, không cần tải xuống toàn bộ tệp dữ liệu.

  Truy vấn điểm lấy dữ liệu chính xác theo phạm vi khối dữ liệu mặc định 16 KB (có thể điều chỉnh từ 4 KB đến 64 KB), khi đọc lần đầu phần cuối của tệp lạnh sẽ hợp nhất và lấy lại chỉ mục cùng bộ lọc theo khối 64 KB.

  Quét phạm vi thì tự động hợp nhất các khối liền kề thành các lần đọc liên tục tối đa 1 MB, cân bằng giữa độ trễ khởi động lạnh và thông lượng tuần tự.

## Tính toán không trạng thái và đảm bảo tính bền vững

- Lớp tính toán không trạng thái, mở rộng hay thu hẹp bất cứ lúc nào, không lo khi sập nguồn:

  Cổng SQL chịu trách nhiệm kết nối và thực thi truy vấn hoàn toàn không trạng thái, không lưu bất kỳ dữ liệu bền vững nào cục bộ, có thể tăng hoặc giảm nút theo lưu lượng bất cứ lúc nào.

  Các nút tính toán khóa-giá trị đảm nhận đọc-gi

  Bất kỳ nút tính toán nào bị ngắt điện bất ngờ, bị chấm dứt tiến trình hoặc trực tiếp ngoại tuyến đều không cần can thiệp thủ công hay sao chép đĩa cục bộ.

  Sau khi thuê bao của nút cũ hết hạn (mặc định 15 giây, có thể cấu hình theo nhu cầu) hoặc chủ động ngừng hoạt động để bàn giao, các nút khác trong cụm tự động tiếp quản phân mảnh: trước tiên tăng nguyên tử số kỷ nguyên ở lớp lưu trữ đối tượng để dựng hàng rào, trực tiếp từ chối các ghi trễ có thể còn sót của nút cũ nhằm ngăn split-brain; sau đó đọc danh sách mới nhất từ lưu trữ đối tượng và phát lại nhật ký chưa ghi xuống đĩa, từ đó nhanh chóng khôi phục dịch vụ.

- Đảm bảo bền vững (giao dịch đã commit không mất mát):

  Mọi lần commit giao dịch của cơ sở dữ liệu quan hệ — dù trong một phân mảnh hay liên phân mảnh — đều bắt buộc đi qua đường dẫn commit nhóm đồng bộ: nhật ký ghi trước của nhiều giao dịch đồng thời được gộp thành lô, phải đợi ghi bền vững vào lớp lưu trữ đối tượng và nhận được xác nhận trước khi trả kết quả commit thành công về cho máy khách.

  Trong cụm nhiều nút, nhật ký được ghi dự phòng trên nhiều máy ở tầng dưới; chỉ cần máy khách nhận được `COMMIT` thành công, dù nút tính toán bị ngắt điện ngay mili-giây sau, dữ liệu đã commit tuyệt đối không mất (mất dữ liệu bằng không), còn giao dịch chưa commit sẽ tự động rollback sau khi khôi phục sự cố.

  Công cụ khóa-giá trị tầng dưới cũng giữ lại chế độ ghi lô bất đồng bộ tùy chọn, dành cho các kịch bản loại bộ nhớ đệm có thể chấp nhận mất dữ liệu trong khoảng thời gian rất ngắn và theo thông lượng tối đa; còn giao dịch SQL tiêu chuẩn mặc định đảm bảo nghiêm ngặt ghi đồng bộ.

## Triển khai giao dịch phân tán

- Đồng bộ thời gian phi tập trung và snapshot đa phiên bản:

  AnyDB không phụ thuộc máy chủ đồng bộ thời gian trung tâm độc lập, tránh được nút thắt cổ chai điểm đơn và các lượt đi về thêm để lấy dấu thời gian giữa các nút.

  Mỗi nút sử dụng đồng hồ logic hỗn hợp (HLC) để tạo dấu thời gian phiên bản tăng đơn điệu toàn cục, mọi dữ liệu được lưu đa phiên bản theo khóa cộng dấu thời gian, yêu cầu đọc trực tiếp lấy snapshot phiên bản tương ứng, đọc và ghi không chặn lẫn nhau.

- Bộ đệm ghi cục bộ và điểm lưu giữ nhẹ:

  Các thay đổi trong quá trình thực thi giao dịch trước tiên được đệm ở lớp phủ cục bộ, không làm ô nhiễm bộ lưu trữ tầng dưới trước khi commit.

  `SAVEPOINT` lồng nhau và rollback cục bộ chỉ hoàn tác các khóa do chính giao dịch con đó thay đổi, chi phí tỷ lệ thuận với lượng thay đổi của giao dịch con, phù hợp với logic nghiệp vụ phức tạp và xử lý ngoại lệ.

- Đường nhanh không cần điều phối cho đơn phân mảnh:

  Phần lớn các giao dịch đơn cơ sở dữ liệu hoặc đơn phân mảnh không cần khởi động cơ chế commit hai giai đoạn phức tạp.

  Khi commit, nếu mọi thay đổi nằm trong cùng một phân mảnh, công cụ tuần tự xác nhận xung đột ghi và điều kiện tiên quyết ngay trong phân mảnh đó, ghi nhật ký qua một lần commit nhóm đồng bộ là có hiệu lực nguyên tử, không có bản ghi trạng thái giao dịch thêm, cũng không có chi phí điều phối liên nút.

- Commit hai giai đoạn theo nhu cầu cho liên phân mảnh:

  Khi một giao dịch đồng thời thay đổi nhiều phân mảnh, tự động nâng cấp lên commit hai giai đoạn với khóa chính làm điểm commit nguyên tử duy nhất:

  Giai đoạn một (chuẩn bị): đồng thời ghi khóa ý định bền vững (ghi vị trí khóa chính và thời gian hết hạn) cùng bản ghi chờ xử lý vào mọi phân mảnh tham gia và ghi đồng bộ xuống đĩa; bất kỳ phân mảnh nào phát hiện xung đột sẽ lập tức hủy và dọn khóa ý định.

  Giai đoạn hai (commit nguyên tử theo khóa chính): ghi trạng thái đã commit và dấu thời gian commit vào phân mảnh chứa khóa chính và ghi đồng bộ xuống đĩa. Một khi bước này thành công, toàn bộ giao dịch phân tán được coi là có hiệu lực nguyên tử; dù nút điều phối sập vào lúc đó, các yêu cầu sau đọc được khóa ý định còn sót sẽ tự động truy vấn trạng thái khóa chính, tiếp tục commit hoặc dọn khóa hết hạn.

  Giai đoạn ba (hiệu lực từ các phân mảnh phụ): đồng thời chuyển khóa ý định ở các phân mảnh tham gia khác thành phiên bản dữ liệu chính thức và dọn bản ghi khóa.

- Mức cô lập đầy đủ và khóa hàng bi quan:

  Hỗ trợ gốc các mức cô lập tiêu chuẩn PostgreSQL: `READ COMMITTED` (mặc định, mỗi câu lệnh đọc snapshot đã commit mới nhất), `REPEATABLE READ` (cô lập snapshot cấp giao dịch) và `SERIALIZABLE` phân tán (kiểm tra tập đọc và kỷ nguyên vị từ khi commit, ngăn ngừa độ lệch ghi).

  Đồng thời hỗ trợ khóa hàng bi quan `SELECT ... FOR UPDATE` và `FOR SHARE`, cập nhật hàng nóng có độ cạnh tranh cao trực tiếp xếp hàng để khóa, tránh vòng lặp thử lại theo mô hình lạc quan.

## Cơ sở dữ liệu và bảng vô hạn

Trong PostgreSQL gốc, mỗi khi tạo một cơ sở dữ liệu hoặc một bảng, hệ thống phải tạo thư mục mới, nhiều tệp vật lý và sao chép thư mục hệ thống, chiếm vài MB dung lượng đĩa cùng bộ nhớ thường trú và số lượng descriptor tệp đáng kể; khi tạo đến hàng chục nghìn sẽ làm quá tải nút.

Trong AnyDB, mỗi tổ chức, cơ sở dữ liệu và bảng chỉ là tiền tố đánh số nhẹ trong không gian khóa có thứ tự thống nhất, mọi dữ liệu hàng, chỉ mục và thư mục hệ thống đều được lưu bằng mã khóa-giá trị thống nhất.

Tạo cơ sở dữ liệu và bảng không tạo tệp vật lý, không cấp phát tiến trình độc lập hay vùng nhớ cố định: tạo một tổ chức hoặc cơ sở dữ liệu trống mới chỉ tăng khoảng 1 KB siêu dữ liệu trên đĩa; tạo một bảng trống mới chỉ tăng vài trăm byte siêu dữ liệu cấu trúc bảng.

Siêu dữ liệu và khối dữ liệu trong thời gian chạy được tải theo nhu cầu, tự động loại bỏ khi rảnh. Dù trong cụm có hàng triệu cơ sở dữ liệu và bảng do các tác tử tạo ra rồi ngủ yên lâu ngày, khi không có yêu cầu chi phí bộ nhớ gần như bằng không, khi có yêu cầu phản hồi ngay, khi khối lượng nghiệp vụ tăng vọt cơ chế phân mảnh tầng dưới tự động mở rộng ngang.

## Kế hoạch dài hạn

Tiếp theo sẽ mở rộng hỗ trợ giao thức Valkey, MariaDB và Oracle trên cùng một nền tảng.

Điều này không đơn thuần là nhồi nhiều cơ sở dữ liệu vào cùng một tiến trình, mà bắt nguồn từ thiết kế tách rời ở tầng dưới:

- Giao thức và thực thi lưu trữ tách rời:

  Lưu trữ đối tượng, khóa-giá trị giao dịch phân tán, chỉ mục, tìm kiếm toàn văn cũng như kế hoạch và bộ thực thi truy vấn SQL chung đều được tách rời khỏi giao thức mạng của từng cơ sở dữ liệu cụ thể.

  Để tích hợp giao thức cơ sở dữ liệu mới, chỉ cần triển khai bộ thích ứng giao thức mạng và phương ngữ cú pháp tương ứng, sau đó tái sử dụng trực tiếp nhân lưu trữ và thực thi đã được kiểm chứng.

- Cô lập đa người dùng và không gian khóa thống nhất:

  Lắng nghe mạng, cô lập tổ chức, xác minh quyền và đo mức sử dụng theo thời gian thực ngay từ đầu đã được trừu tượng hóa theo loại công cụ, các giao thức khác nhau lưu dữ liệu theo tiền tố không gian khóa độc lập, không ảnh hưởng lẫn nhau.

  Khi triển khai nhiều giao thức cơ sở dữ liệu trong tương lai, vẫn chỉ cần duy trì cùng một cụm lưu trữ và hệ thống vận hành, không cần triển khai và sao lưu riêng cho từng loại cơ sở dữ liệu.

## Bước tiếp theo

- [Thời gian chạy hàm và dịch vụ mở rộng](./runtime.md): tìm hiểu về hàm không máy chủ trong cùng tiến trình, tác vụ định kỳ và cơ sở hạ tầng phía sau cho trang web.
- [Kích hoạt PostgreSQL và quyền](../pg/provision.md): tạo tổ chức, cơ sở dữ liệu, vai trò và kích hoạt tiện ích mở rộng tích hợp sẵn.
- [Kết nối và sử dụng hàng ngày](../pg/usage.md): sử dụng `psql`, trình điều khiển ngôn ngữ, tìm kiếm véc-tơ, tác vụ định kỳ và tra cứu hóa đơn.
- [Cụm trực tuyến](../deploy/cluster.md): triển khai cụm ba nút sẵn sàng cao hoặc cụm tách rời tính toán và lưu trữ.
