<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Bấm để dùng thử cơ sở dữ liệu phân tán AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Trong kỷ nguyên trí tuệ nhân tạo, người sử dụng chính của cơ sở dữ liệu đang chuyển từ con người sang các agent.

Một cuộc hội thoại, một tác vụ, một lần sinh ứng dụng – cơ sở dữ liệu được tạo ra mọi lúc mọi nơi, tăng trưởng không ngừng.

Mô hình cơ sở dữ liệu vô hạn này đã xuyên thủng thẳng vào kiến trúc cơ sở dữ liệu truyền thống:

- Hàng loạt micro-DB không chịu nổi:

  Cơ sở dữ liệu truyền thống cấp phát tiến trình, bộ nhớ chia sẻ và pool kết nối theo từng instance; dù chạy rỗng vẫn chiếm lượng lớn RAM.

  Trước vô số micro-DB có thể tạo bất cứ lúc nào và ngủ đông dài hạn, cả phần cứng lẫn hóa đơn đều không thể cân đối được.

- Độ phức tạp vận hành cao:

  Chi phí phát triển càng giảm, việc "nói một câu là có một website" trở thành điều bình thường.

  Xây dựng môi trường, cấu hình khóa cho agent đang trở thành chi phí vận hành mới.

  Cơ sở dữ liệu, lưu trữ đối tượng, tên miền, chứng chỉ, email và tác vụ định kỳ, vân vân.

  Nhiều dịch vụ vận hành riêng lẻ, chi phí bảo trì cao.

- Khả năng mở rộng bị giới hạn:

  Các giải pháp tiêu biểu như [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) được xây dựng trên SQLite và lưu trữ đối tượng; tuy khởi đầu nhẹ, nhưng dung lượng tối đa mỗi DB chỉ 10 GB và ghi bị giới hạn ở chế độ đơn điểm tuần tự.

  Chỉ cần một ứng dụng tạo ngẫu nhiên nào đó đột ngột tăng lưu lượng và dữ liệu, rất nhanh sẽ chạm trần kiến trúc về dung lượng và thông lượng.

Thời đại mới cần kiến trúc mới.

AnyDB ra đời vì điều đó, được xây dựng từ đầu bằng Rust.

## Kiến trúc kỹ thuật

AnyDB = Lưu trữ đối tượng + Cơ sở dữ liệu + Runtime hàm serverless + Tác vụ định kỳ + Máy chủ email + Cấp chứng chỉ tự động + Phân giải tên miền + …

### Lớp lưu trữ đối tượng

Lớp lưu trữ đối tượng là nền tảng bền vững của toàn bộ hệ thống, áp dụng thiết kế node ngang hàng, thiết lập đồng thuận mà không cần dịch vụ bên ngoài, lưu trữ dữ liệu dựa trên mã sửa lỗi và nén trong suốt phân tầng, hỗ trợ mở rộng nóng online không gián đoạn。

#### Tương thích giao thức S3

- Giao diện chuẩn dùng ngay:

  Tương thích native giao thức S3 ở lớp ngoại vi, hỗ trợ xác thực chữ ký, upload phân đoạn, quản lý phiên bản, mã hóa phía server, chính sách truy cập, cấu hình CORS và tự động dọn theo vòng đời.

  Các client S3 và công cụ hiện có ở mọi ngôn ngữ có thể kết nối trực tiếp mà không cần chỉnh sửa.

- Tối ưu thống nhất đối tượng lớn – nhỏ:

  Đối tượng nhỏ được tự động đóng gói gộp trước khi ghi, tránh hàng loạt file nhỏ làm vỡ index; đối tượng lớn dùng đọc/ghi dạng stream, không cache toàn bộ file trong bộ nhớ。

  Metadata bucket và đối tượng tái sử dụng lớp key-value phân tán; khối dữ liệu thực ghi trực tiếp xuống lớp lưu trữ đối tượng.

#### Lưu trữ mã sửa lỗi (Erasure Coding)

- Cấu hình linh hoạt theo quy mô cluster:

  Mã sửa lỗi chia một phần dữ liệu thành `K` khối dữ liệu, tính thêm `M` khối kiểm tra, tổng cộng `K+M` phân mảnh, phân tán trên các node hoặc ổ đĩa khác nhau.

  Dù hỏng khối dữ liệu hay khối kiểm tra, chỉ cần đồng thời hỏng không quá `M` phân mảnh, bất kỳ `K` phân mảnh còn lại đều có thể phục hồi toàn bộ dữ liệu gốc。

  Ví dụ `2+1` tổng 3 phần, hỏng bất kỳ 1 phần thì 2 phần còn lại đủ phục hồi; `4+2` tổng 6 phần, đồng thời hỏng bất kỳ 2 phần vẫn phục hồi toàn bộ.

  Máy đơn mặc định ghi trực tiếp (`1+0`), không có dư thừa nào.

  Càng nhiều node cluster, các khối kiểm tra càng được phân bổ cho nhiều khối dữ liệu hơn, chi phí lưu trữ hiệu dụng trên đơn vị càng thấp.

  Cluster nhỏ 3 node dùng `2+1`, chỉ cần 1,5 lần dung lượng, tiết kiệm 50% đĩa so với ba bản sao; từ 6 đĩa trở lên dùng `4+2`, cùng 1,5 lần dung lượng mà chịu được 2 đĩa hỏng đồng thời; cluster lớn từ 10 đĩa trở lên dùng `8+2` hoặc `16+4`, chỉ cần 1,25 lần dung lượng, tiết kiệm hơn 58% đĩa so với ba bản sao.

- Bỏ qua đĩa chậm và đọc song song:

  Hệ thống theo dõi thời gian thực tình trạng sức khỏe từng ổ đĩa, tự động bỏ qua đĩa chậm hoặc đĩa lỗi.

  Khi đọc, nhiều đĩa kéo dữ liệu song song; hễ gom đủ `K` phân mảnh là ghép lại dữ liệu hoàn chỉnh ngay lập tức, không bị một đĩa chậm làm trễ toàn bộ.

- Tự chữa lành nền và tự nhường đường:

  Nền định kỳ quét và sửa chữa các phân mảnh dữ liệu bị hỏng hoặc thiếu.

  Khi phát hiện đọc/ghi online bận, tác vụ tự chữa tự động giảm tốc để nhường, không tranh băng thông nghiệp vụ.

#### Nén trong suốt phân tầng

- Nén phân cấp nóng – lạnh:

  Lớp dưới tích hợp `mzstd` (Zstandard) viết thuần Rust và LZ4。

  Dữ liệu nóng dùng nén siêu tốc giữ latency thấp; dữ liệu ấm – lạnh dùng `mzstd` tỷ lệ nén cao và hỗ trợ từ điển chung; với dữ liệu phổ biến như ghi CSDL, JSON, log và văn bản, thường tiết kiệm thêm 50% đến 75% dung lượng.

- Tự động bỏ qua dữ liệu không nén được:

  Tự động nhận dạng các định dạng đã nén như JPEG, PNG, WebP, MP4, GZIP cùng dữ liệu mã hóa entropy cao; không nén được thì ghi nguyên dạng xuống đĩa, không lãng phí CPU; lợi ích nén quá nhỏ cũng tự động lưu bản gốc.

- Chiết khấu chồng lớp:

  Erasure coding kết hợp nén trong suốt, so với phương án ba bản sao không nén truyền thống, dung lượng đĩa cho văn bản và dữ liệu cấu trúc thông dụng thường giảm còn một phần tư đến một phần tám.

#### Mở rộng nóng online và decommission tinh tế

- Nâng cấp online pool mới (ví dụ từ `2+1` lên `8+2`):

  `K+M` của pool lưu trữ hiện có được khóa trên đĩa; mở rộng không cần xóa đĩa cũ và tính lại dữ liệu.

  Sau khi mở rộng từ quy mô nhỏ, chỉ cần đưa máy mới vào pool theo tỷ lệ rộng hơn tiết kiệm hơn (ví dụ `8+2`); hệ thống pre-check toàn bộ node mới online, số đĩa khớp và địa chỉ không xung đột rồi đi live atomic, quá trình không gián đoạn.

  Mỗi node nền liên tục giám sát thay đổi topology cluster; khi thêm/bớt node hoặc đổi địa chỉ, kết nối tự động hot-refresh, không cần restart dịch vụ。

- Dẫn lưu lượng dữ liệu mới theo trọng số:

  Mỗi pool có thể điều chỉnh trọng số ghi độc lập. Sau khi pool mới online, tăng trọng số lên, dữ liệu mới tự động chảy về pool mới tiết kiệm hơn; dữ liệu cũ ở pool gốc vẫn đọc bình thường.

- Hạ lưu lượng drain và decommission an toàn pool cũ:

  Khi cần decommission pool `2+1` cũ hoặc loại bỏ máy cũ, đặt trọng số pool cũ về 0 để vào trạng thái drain.

  Nền sẽ hạ băng thông khi di chuyển dữ liệu cũ sang pool mới, hỗ trợ tiếp tục từ điểm đứt và kiểm tra nội dung; sau khi chuyển index mới xóa dữ liệu cũ; gặp ghi đồng thời tự động tránh, khi di chuyển xong có thể an toàn decommission pool cũ hoặc thu hồi máy cũ.

#### Giao thức đồng thuận và định tuyến nhất quán

- QuePaxa chứng thực đồng thuận:

  Dựa trên [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) tự phát triển để quản lý thành viên cluster, quyền sở hữu shard và chuyển đổi primary/standby, không phụ thuộc cluster metadata riêng.

  Trong điều kiện bình thường, một lượt round-trip mạng là xác nhận commit; gặp jitter mạng hoặc node lỗi thì tự động chuyển đổi hội tụ, tránh split-brain.

- MementoHash định tuyến nhất quán:

  Dựa trên [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) ánh xạ đều shard sang các node, không cần duy trì vòng node ảo cồng kềnh.

  Khi thêm hoặc gỡ node, chỉ di chuyển một phần nhỏ dữ liệu bị ảnh hưởng, tránh việc mở rộng gây di cư dữ liệu toàn cluster.

#### Thư mục cục bộ và ghi trực tiếp đĩa trần Linux

Phát triển và triển khai nhẹ đọc/ghi trực tiếp thư mục cục bộ, dùng ngay không cần cấu hình.

Các cụm Linux sản xuất có thể trực tiếp quản lý đĩa trần, bỏ qua hệ thống tệp để giảm chi phí bổ sung.

### Tầng cơ sở dữ liệu quan hệ

Xây dựng trên tầng lưu trữ đối tượng một cơ sở dữ liệu quan hệ phân tán tương thích gốc với PostgreSQL, đồng thời cân bằng khả năng vận hành nhẹ trên một máy với khả năng mở rộng ngang.

#### Tương thích PostgreSQL

- Tương thích giao thức và hệ sinh thái gốc:

  Tương thích trực tiếp với giao thức wire của PostgreSQL, có thể kết nối liền mạch bằng `psql` và các trình điều khiển hiện có của nhiều ngôn ngữ, không cần viết lại mã nghiệp vụ.

  Hỗ trợ giao dịch đầy đủ, tối ưu truy vấn, sửa đổi lược đồ trực tuyến và sao chép logic; ngoài việc chạy như một máy chủ chính độc lập, hệ thống còn có thể đăng ký các luồng sao chép logic PostgreSQL hiện có để sao lưu, phân luồng chỉ đọc hoặc di chuyển suôn sẻ.

- Các tiện ích mở rộng tích hợp sẵn dùng ngay khỏi hộp:

  Chúng tôi đã viết lại bằng Rust các tiện ích mở rộng PostgreSQL thông dụng dưới đây, tích hợp trực tiếp vào bộ máy, không cần cài thư viện động bên ngoài, chỉ cần thực thi `CREATE EXTENSION` là kích hoạt được:

  - [pgvector](https://github.com/pgvector/pgvector): Lưu trữ vector và tìm kiếm tương tự, dùng cho bộ nhớ tác tử (agent) và tìm kiếm ngữ nghĩa.
  - [pg_cron](https://github.com/citusdata/pg_cron): Công việc định thời tích hợp sẵn trong cơ sở dữ liệu, dùng cú pháp Cron tiêu chuẩn để thực thi SQL định kỳ.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Khớp mờ và tìm kiếm tương tự văn bản dựa trên bộ ba ký tự (trigram).
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Các hàm băm, mã hóa và tóm tắt mật khẩu thông dụng.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Tạo định danh toàn cầu duy nhất (UUID) theo nhiều định dạng chuẩn.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Kiểu chuỗi không phân biệt hoa thường, thường dùng cho địa chỉ email và tên người dùng.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Loại bỏ dấu phụ từ ký tự đa ngôn ngữ, thuận tiện cho tìm kiếm thống nhất.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Tính khoảng cách chỉnh sửa chuỗi và độ gần tương đồng âm vị.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lưu trữ tập hợp các cặp khóa-giá trị nhẹ trong một cột duy nhất.

  Ngoài ra, bộ máy hỗ trợ gốc tìm kiếm toàn văn tiếng Trung và đa ngôn ngữ, đồng thời cung cấp lớp tương thích tiện ích mở rộng C, cho phép tải các tiện ích mở rộng PostgreSQL bên ngoài theo nhu cầu.

#### Bộ máy khóa-giá trị xây trên lưu trữ đối tượng

- Bộ máy phân tán hướng đến lưu trữ đối tượng (tham khảo [SlateDB](https://github.com/slatedb/slatedb)):

  Các cơ sở dữ liệu truyền thống ghi trực tiếp bảng và chỉ mục thành một tập các tệp cục bộ, bị giới hạn bởi dung lượng máy đơn và số lượng tài nguyên tệp (file handle).

  AnyDB tham khảo cách tiếp cận của [SlateDB](https://github.com/slatedb/slatedb), xây dựng bộ máy LSM phân tán ngay trên tầng lưu trữ đối tượng: dữ liệu ghi trước tiên được đưa vào nhật ký ghi trước, sau khi đổ đĩa tạo thành các tệp dữ liệu có thứ tự bất biến cùng danh mục phiên bản, tất cả được tích lũy xuống tầng lưu trữ đối tượng.

  So với cơ sở dữ liệu phân tán ba bản sao truyền thống (dữ liệu lưu ba bản, mỗi bản tự hợp nhất riêng), việc ghi trực tiếp xuống tầng lưu trữ đối tượng tự kế thừa lợi thế của mã hóa xóa (erasure coding) và nén trong suốt, tiết kiệm hơn một nửa dung lượng ổ đĩa, đồng thời loại bỏ sự lãng phí ghi và công suất tính toán do hợp nhất đa bản gây ra.

  Việc hợp nhất tệp dữ liệu và thu gom rác ở nền chỉ cần thực thi một lần, có thể tách cho tiến trình độc lập `anydb-compactd` triển khai trên máy giá rẻ để hoàn thành bất đồng bộ, không tranh giành CPU và băng thông ổ đĩa với các truy vấn trực tuyến.

- Tích hợp lưu trữ đối tượng và bộ máy cơ sở dữ liệu, loại bỏ chi phí gọi từ xa:

  Phương án phổ biến trên thị trường "cơ sở dữ liệu kèm lưu trữ đối tượng đám mây", mỗi lần nhật ký ghi xuống đĩa hay truy xuất lại dữ liệu lạnh đều phải gọi dịch vụ S3 bên ngoài qua HTTPS, trải qua phân giải tên miền, bắt tay mã hóa, xác thực chữ ký và chuyển tiếp qua cổng, một yêu cầu thường mất 10 đến 50 mili giây, phần đuôi dài (long-tail) thường lên tới 50 đến 150 mili giây trở lên, ghi tần suất cao còn phát sinh hóa đơn gọi API đáng kể.

  AnyDB tích hợp lưu trữ đối tượng và bộ máy cơ sở dữ liệu vào cùng một hệ thống, loại bỏ hoàn toàn chuỗi cổng S3 bên ngoài:

  Trên nút đơn hoặc nút hỗn hợp lưu trữ-tính toán, bộ máy cơ sở dữ liệu gọi trực tiếp tầng lưu trữ đối tượng trong cùng một tiến trình, không có chi phí tổ hợp (serialization) mạng, đọc ghi trực tiếp NVMe cục bộ, mỗi lần đi-về (round-trip) ở mức 0,1 đến 0,5 mili giây.

  Trong cụm nhiều nút, ngay cả khi đọc ghi vượt máy, giữa các nút vẫn dùng kết nối dài nhị phân QUIC nhẹ truyền thẳng (nội mạng mặc định truyền thẳng không mã hóa kèm kiểm tra CRC32C, vượt mạng công khai thì bật xác thực mã hóa TLS hai chiều theo nhu cầu), thời gian đi-về nội mạng thường ở mức 0,5 đến 2 mili giây.

  Ước tính tổng thể, so với kiến trúc kết hợp lưu trữ đối tượng đám mây bên ngoài, AnyDB giảm độ trễ 10 đến 50 lần trên hai đường dẫn cốt lõi là đồng bộ ghi nhật ký giao dịch xuống đĩa và truy xuất lại dữ liệu lạnh cho truy vấn (từ hàng chục mili giây xuống dưới mili giây hoặc 1 đến 2 mili giây), đồng thời loại bỏ hoàn toàn phí tính theo lượt gọi của lưu trữ đối tượng bên ngoài.

  Trong benchmark YCSB 8 nhân, độ trễ trung vị truy vấn điểm SQL end-to-end khoảng 0,13 mili giây, độ trễ trung vị tải hỗn hợp đọc-ghi khoảng 0,86 mili giây, phản hồi tổng thể tiệm cận mức của cơ sở dữ liệu cục bộ.

#### Bộ đệm hybrid hai tầng và đọc lạnh theo nhu cầu

- Bộ đệm hybrid hai tầng gồm bộ nhớ và đĩa cục bộ (tham khảo [foyer](https://github.com/foyer-rs/foyer)):

  Để vừa có chi phí thấp và dung lượng không giới hạn của lưu trữ đối tượng, vừa có độ trễ thấp như cơ sở dữ liệu cục bộ, bộ máy tham khảo [foyer](https://github.com/foyer-rs/foyer) để triển khai bộ đệm hybrid hai tầng không khóa (lock-free) trên từng nhân.

  Tầng thứ nhất dùng bộ đệm `S3-FIFO` trong bộ nhớ, tầng thứ hai dùng bộ đệm vùng đĩa NVMe cục bộ, đồng thời qua bộ lọc tần số chỉ cho các khối dữ liệu nóng được truy cập lặp lại mới ghi xuống đĩa, tránh để các thao tác quét bảng lớn ngẫu nhiên làm tràn hết bộ đệm nóng.

  Các yêu cầu truy xuất lại đồng thời cho cùng một khối dữ liệu cũng được tự động hợp nhất và khử trùng, ngăn chặn hiện tượng khóa nóng hết hạn gây áp đảo bộ đệm (cache stampede).

- Đọc lạnh chi tiết theo nhu cầu:

  Khi truy vấn lạnh không trúng bộ đệm, không cần tải xuống toàn bộ tệp dữ liệu.

  Truy vấn điểm kéo chính xác phạm vi theo khối dữ liệu mặc định 16 KB (điều chỉnh được từ 4 KB đến 64 KB), lần đọc đầu tiên phần đuôi tệp lạnh thì hợp nhất kéo về chỉ mục và bộ lọc trong một lượt 64 KB.

  Quét phạm vi sẽ tự động hợp nhất các khối liền kề thành các lần đọc liên tục tối đa 1 MB, cân bằng giữa độ trễ khởi động lạnh và thông lượng tuần tự.

#### Tính toán không trạng thái và đảm bảo tính bền vững

- Tầng tính toán không trạng thái, có thể mở rộng hoặc thu hẹp bất cứ lúc nào, không gánh nặng khi máy chủ bị sập:

  Cổng SQL chịu trách nhiệm kết nối và thực thi truy vấn hoàn toàn không trạng thái, không lưu trữ bất kỳ dữ liệu bền vững nào cục bộ, có thể tăng hoặc giảm nút theo lưu lượng bất cứ lúc nào.

  Các nút tính toán khóa-giá trị đảm nhận việc đọc-ghi phân mảnh cũng không phụ thuộc đĩa cục bộ để lưu trữ dữ liệu có thẩm quyền: bộ đệm ghi trong bộ nhớ và bộ đệm hai cấp chỉ là các tầng tăng tốc có thể loại bỏ bất cứ lúc nào, nút chỉ phục vụ phân mảnh thông qua quyền độc quyền có thuê bao.

  Bất kỳ nút tính toán nào bị ngắt điện bất ngờ, bị chấm dứt hoặc trực tiếp ngoại tuyến đều không cần cứu trợ thủ công hay sao chép đĩa cục bộ.

  Sau khi thuê bao của nút cũ hết hạn (mặc định 15 giây, có thể cấu hình theo nhu cầu) hoặc nút chủ động dừng và bàn giao, các nút khác trong cụm sẽ tự động tiếp quản phân mảnh: trước tiên tăng nguyên tử số kỷ nguyên ở tầng lưu trữ đối tượng để thiết lập hàng rào, trực tiếp từ chối các ghi trễ có thể còn sót lại của nút cũ nhằm ngăn chặn split-brain; sau đó đọc danh sách mới nhất từ lưu trữ đối tượng và phát lại các nhật ký chưa được ghi xuống đĩa để nhanh chóng khôi phục dịch vụ.

- Đảm bảo tính bền vững (giao dịch đã cam kết không mất mát):

  Tất cả các giao dịch cam kết của cơ sở dữ liệu quan hệ — dù trong một phân mảnh hay liên phân mảnh — đều bắt buộc đi qua đường dẫn cam kết nhóm đồng bộ: nhật ký ghi trước của nhiều giao dịch đồng thời được gộp thành lô, phải đợi đến khi được ghi bền vững vào tầng lưu trữ đối tượng và nhận được xác nhận mới trả về kết quả cam kết thành công cho máy khách.

  Trong cụm đa nút, nhật ký sẽ được ghi dự phòng trên nhiều máy ở tầng dưới; chỉ cần máy khách nhận được `COMMIT` thành công, ngay cả khi nút tính toán bị ngắt điện ngay mili giây tiếp theo, dữ liệu đã cam kết cũng tuyệt đối không bị mất (không mất dữ liệu), còn các giao dịch chưa cam kết sẽ tự động hoàn tác sau khi khôi phục sự cố.

  Công cụ khóa-giá trị tầng dưới cũng duy trì chế độ ghi lô bất đồng bộ tùy chọn, dành cho các kịch bản bộ nhớ đệm có thể chấp nhận mất dữ liệu trong khoảng thời gian rất ngắn và theo đuổi thông lượng tối đa, trong khi các giao dịch SQL tiêu chuẩn mặc định đảm bảo nghiêm ngặt việc ghi đồng bộ xuống đĩa.

#### Thực hiện giao dịch phân tán

- Phân phối thời gian phi tập trung và ảnh chụp nhanh đa phiên bản:

  AnyDB không phụ thuộc vào máy chủ phân phối thời gian trung tâm độc lập, tránh được nút thắt cổ chai điểm đơn trung tâm và các lượt đi về bổ sung để lấy dấu thời gian giữa các nút.

  Mỗi nút sử dụng đồng hồ logic hỗn hợp (HLC) để tạo ra dấu thời gian phiên bản tăng dần toàn cục, tất cả dữ liệu được lưu trữ đa phiên bản theo khóa cộng dấu thời gian, yêu cầu đọc trực tiếp đọc phiên bản ảnh chụp nhanh tương ứng, đọc và ghi không chặn nhau.

- Bộ đệm ghi cục bộ và điểm lưu giữ nhẹ:

  Các thay đổi trong quá trình thực thi giao dịch trước tiên được đệm ở tầng ghi đè cục bộ, không làm ảnh hưởng đến bộ lưu trữ tầng dưới trước khi cam kết.

  `SAVEPOINT` lồng nhau và hoàn tác cục bộ chỉ hủy bỏ các khóa do chính giao dịch con đó thay đổi, chi phí tỷ lệ thuận với lượng thay đổi của giao dịch con, phù hợp với logic nghiệp vụ phức tạp và xử lý ngoại lệ.

- Đường dẫn nhanh không phối hợp trong một phân mảnh:

  Đa số các giao dịch trên một cơ sở dữ liệu hoặc một phân mảnh không cần khởi động cơ chế cam kết hai giai đoạn phức tạp.

  Nếu tất cả các thay đổi khi cam kết đều nằm trong cùng một phân mảnh, công cụ sẽ trực tiếp tuần tự xác minh xung đột ghi và các điều kiện tiên quyết ngay trong phân mảnh, ghi vào nhật ký thông qua một lần cam kết nhóm đồng bộ để có hiệu lực nguyên tử, không có ghi nhận trạng thái giao dịch bổ sung và không có chi phí phối hợp liên nút.

- Cam kết hai giai đoạn theo nhu cầu liên phân mảnh:

  Khi một giao dịch đồng thời thay đổi nhiều phân mảnh, nó sẽ tự động nâng cấp lên cam kết hai giai đoạn sử dụng khóa chính làm điểm cam kết nguyên tử duy nhất:

  Giai đoạn một (chuẩn bị): ghi đồng thời khóa ý định bền vững (ghi lại vị trí khóa chính và thời gian hết hạn) cùng các bản ghi chờ xử lý vào tất cả các phân mảnh tham gia và ghi đồng bộ xuống đĩa; bất kỳ phân mảnh nào phát hiện xung đột sẽ ngay lập tức hủy bỏ và dọn dẹp khóa ý định.

  Giai đoạn hai (cam kết nguyên tử theo khóa chính): ghi trạng thái đã cam kết và dấu thời gian cam kết vào phân mảnh chứa khóa chính và ghi đồng bộ xuống đĩa. Một khi bước này thành công, toàn bộ giao dịch phân tán được coi là có hiệu lực nguyên tử; ngay cả khi nút điều khiển bị sập ngay lúc đó, các yêu cầu sau này đọc được khóa ý định còn sót lại sẽ tự động tra cứu trạng thái khóa chính, tiếp tục quá trình cam kết hoặc dọn dẹp khóa đã hết hạn.

  Giai đoạn ba (có hiệu lực từ các phân nhánh phụ): đồng thời chuyển các khóa ý định ở các phân mảnh tham gia khác thành phiên bản dữ liệu chính thức và dọn dẹp bản ghi khóa.

- Mức độ cô lập đầy đủ và khóa hàng bi quan:

  Hỗ trợ gốc các mức độ cô lập tiêu chuẩn của PostgreSQL là `READ COMMITTED` (mặc định, mỗi câu lệnh đọc ảnh chụp nhanh đã cam kết mới nhất), `REPEATABLE READ` (cô lập ảnh chụp nhanh cấp giao dịch) và `SERIALIZABLE` phân tán (xác minh tập đọc và kỷ nguyên vị từ khi cam kết để ngăn chặn độ lệch ghi).

  Đồng thời hỗ trợ khóa hàng bi quan `SELECT ... FOR UPDATE` và `FOR SHARE`, các cập nhật hàng nóng có cạnh tranh cao sẽ trực tiếp xếp hàng để khóa, tránh lãng phí thời gian do thử lại theo mô hình lạc quan.

#### Cơ sở dữ liệu và bảng vô hạn

Trong PostgreSQL gốc, mỗi khi tạo một cơ sở dữ liệu hoặc một bảng, hệ thống phải tạo thư mục mới, nhiều tệp vật lý và sao chép thư mục hệ thống trong hệ thống tệp, chiếm vài MB dung lượng đĩa cùng bộ nhớ thường trú và số lượng descriptor tệp đáng kể; khi tạo đến hàng chục nghìn sẽ làm quá tải nút.

Trong AnyDB, mỗi tổ chức, cơ sở dữ liệu và bảng chỉ là một tiền tố được đánh số nhẹ trong không gian khóa thống nhất và có thứ tự, tất cả dữ liệu hàng, chỉ mục và thư mục hệ thống đều được lưu trữ bằng mã hóa khóa-giá trị thống nhất.

Việc tạo cơ sở dữ liệu và bảng không tạo tệp vật lý, không cấp phát tiến trình độc lập hay vùng nhớ cố định: tạo một tổ chức hoặc cơ sở dữ liệu trống mới chỉ làm tăng khoảng 1 KB siêu dữ liệu trên đĩa; tạo một bảng trống mới chỉ làm tăng vài trăm byte siêu dữ liệu cấu trúc bảng.

Siêu dữ liệu và khối dữ liệu trong thời gian chạy được tải theo nhu cầu, tự động loại bỏ khi rảnh. Ngay cả khi trong cụm có hàng triệu cơ sở dữ liệu và bảng do các tác nhân thông minh tạo ra rồi ngủ yên trong thời gian dài, chi phí bộ nhớ khi không có yêu cầu gần như bằng không, khi có yêu cầu sẽ phản hồi ngay lập tức, và khi khối lượng nghiệp vụ tăng đột biến, cơ chế phân mảnh tầng dưới sẽ tự động mở rộng theo chiều ngang.

#### Kế hoạch dài hạn

Sau này sẽ mở rộng hỗ trợ giao thức Valkey, MariaDB và Oracle trên cùng một nền tảng.

Đây không đơn thuần là nhồi nhét nhiều cơ sở dữ liệu vào cùng một tiến trình, mà bắt nguồn từ thiết kế tách rời ở tầng dưới:

- Tách rời giao thức và thực thi lưu trữ:

  Lưu trữ đối tượng, khóa-giá trị giao dịch phân tán, chỉ mục, tìm kiếm toàn văn cũng như kế hoạch và bộ thực thi truy vấn SQL chung đều được tách rời khỏi giao thức tuyến của từng cơ sở dữ liệu cụ thể.

  Để kết nối giao thức cơ sở dữ liệu mới, chỉ cần triển khai bộ thích ứng giao thức mạng và phương ngữ cú pháp tương ứng, sau đó trực tiếp tái sử dụng nhân lưu trữ và thực thi đã được kiểm chứng.

- Cô lập đa thuê bao và không gian khóa thống nhất:

  Nghe mạng, cô lập tổ chức, xác minh quyền và đo lường mức sử dụng theo thời gian thực đều được trừu tượng hóa theo loại công cụ ngay từ đầu thiết kế, các giao thức khác nhau lưu trữ dữ liệu theo tiền tố không gian khóa độc lập, không ảnh hưởng lẫn nhau.

  Khi trong tương lai kích hoạt nhiều giao thức cơ sở dữ liệu, vẫn chỉ cần duy trì cùng một cụm lưu trữ và hệ thống vận hành, không cần triển khai và sao lưu riêng cho từng loại cơ sở dữ liệu.

### Tầng thực thi hàm máy chủ không

Tích hợp công cụ mã nguồn mở [workerd](https://github.com/cloudflare/workerd) của Cloudflare làm tầng thực thi hàm máy chủ không, hỗ trợ chạy trực tiếp mã JavaScript và WebAssembly, giúp các tác nhân thông minh và nhà phát triển có thể triển khai logic nghiệp vụ ngay cạnh dữ liệu.

- Kết nối trực tiếp trong cùng tiến trình với cơ sở dữ liệu, lưu trữ đối tượng và thư điện tử:

  Hàm chạy trong cùng một hệ thống dịch vụ của AnyDB, thông qua các liên kết tích hợp sẵn có thể trực tiếp truy cập cơ sở dữ liệu (chỉ đọc hoặc đọc-ghi), các thùng lưu trữ đối tượng và khả năng gửi thư điện tử của tổ chức đó.

  Mã nghiệp vụ không cần phải lắp ghép chuỗi kết nối bên ngoài và một loạt khóa API của bên thứ ba, đồng thời tiết kiệm được độ trễ bổ sung khi đi qua các cổng mạng ngoài.

  Đồng thời cung cấp quản lý khóa mã hóa, yêu cầu `fetch` tiêu chuẩn và kiểm soát chính sách mạng đi ra.

- Phát hành nguyên tử và kích hoạt sự kiện giao dịch:

  Gói mã được phát hành và chuyển đổi nguyên tử theo danh sách phiên bản, khi triển khai sẽ tự động đồng bộ hóa cấu hình tác vụ định kỳ liên quan.

  Cơ chế kích hoạt sự kiện tích hợp sẵn dựa trên hộp thư giao dịch của cơ sở dữ liệu: khi nghiệp vụ ghi vào cơ sở dữ liệu, đồng thời đăng ký sự kiện kích hoạt trong cùng một giao dịch, đảm bảo việc cam kết dữ liệu và kích hoạt hàm nhất quán chặt chẽ, nếu gửi thất bại sẽ tự động thử lại theo cơ chế lùi lại theo hàm mũ.

- Cô lập đa thuê bao và rào chắn tài nguyên:

  Chạy trong hộp cát V8 cách ly, kiểm soát số instance song song theo số nhân, đồng thời giới hạn bộ nhớ mỗi instance (mặc định 64 MB) và thời gian chờ mỗi lần thực thi (mặc định 30 giây), ngăn kịch bản bất thường kéo sập node.

### Tầng nhiệm vụ định kỳ

Tầng lập lịch thống nhất xây trên hạ tầng khóa–trị phân tán, một engine duy nhất phủ đồng thời nhiệm vụ chu kỳ của cơ sở dữ liệu và đánh thức định kỳ hàm serverless, không cần triển khai riêng hệ thống lập lịch bên ngoài.

- Tương thích `pg_cron` và lập lịch liên dịch vụ:

  Tương thích nguyên sinh `pg_cron` 1.6 ngay trong cơ sở dữ liệu, chỉ cần SQL chuẩn để quản lý nhiệm vụ chu kỳ và nhiệm vụ định thời một lần, đồng thời truy vấn được lịch sử thực thi.

  Cùng engine lập lịch đó còn kích hoạt trực tiếp hàm serverless hoặc luồng sự kiện theo lịch, phù hợp cho việc dọn dữ liệu định kỳ, tổng hợp báo cáo định thời và đánh thức agent theo lịch.

- Chống chạy lặp phân tán và tự phục hồi sự cố:

  Trạng thái lập lịch được lưu bền vững trong phân đoạn khóa–trị phân tán, kết hợp hàng rào kỷ nguyên phân đoạn và giấy thuê nhiệm vụ (mặc định 30 giây) để nhận và thực thi.

  Mỗi nhiệm vụ đến hạn tại cùng một thời điểm chỉ được nhận bởi đúng một node chủ hợp lệ; nếu node thực thi bị sự cố giữa chừng, sau khi giấy thuê hết hạn thì node khác tự động tiếp quản, vừa không bỏ lỡ chạy vừa không thực thi lặp.

- Đánh thức theo sự kiện và kiểm soát độ song song:

  Vòng lặp lập lịch ngủ chờ và đánh thức chính xác theo thời điểm đến hạn sớm nhất, phản ứng ngay khi có nhiệm vụ mới ghi vào hoặc chuyển phân đoạn, tránh vòng lặp trống tần suất cao tiêu hao CPU; đồng thời giới hạn độ song song tối đa trên một máy, ngăn kích hoạt tập trung làm sập phía dưới.

### Thư điện tử, chứng chỉ và phân giải tên miền

Hướng tới kịch bản 「một câu ra mắt trang web hoàn chỉnh」, chỉ cần kích hoạt theo nhu cầu là bổ sung đủ hạ tầng mạng và truyền thông thường dùng cho phía sau website, dùng chung cùng một hệ thống lưu trữ và phân quyền đa tenant:

- Dịch vụ thư điện tử: kích hoạt theo nhu cầu khả năng nhận thư đến và gửi thư đi, đồng thời hỗ trợ liên động với hàm serverless để xử lý thư.
- Tự động hóa chứng chỉ: xác thực, lưu trữ và phân phát tập trung chứng chỉ TLS tên miền, đơn giản hóa vận hành HTTPS đa tên miền.
- Phân giải tên miền thẩm quyền: tích hợp sẵn dịch vụ phân giải tên miền thẩm quyền UDP/TCP, kết hợp cơ sở dữ liệu và lưu trữ đối tượng để hoàn tất quản trị website tại một nơi.

### Tầng quản trị đa tenant

Cơ chế đa tenant thống nhất xuyên suốt mọi giao thức, cho phép vô số tổ chức chia sẻ an toàn cùng một cụm.

- Cách ly nhẹ:

  Cách ly không gian dữ liệu và quyền theo tổ chức và cơ sở dữ liệu, tổ chức nhàn rỗi hầu như không chiếm thread và bộ nhớ thường trú.

- Thời gian chờ và hạn mức:

  Hỗ trợ giới hạn thời gian chờ bốn cấp: tổ chức, cơ sở dữ liệu, vai trò và phiên, thống nhất ràng buộc hạn mức tài nguyên của PostgreSQL và S3.

- Đo lường thời gian thực:

  Liên tục thống kê lượng sử dụng tính toán, đọc/ghi và lưu trữ theo tổ chức, thuận tiện kết nối trực tiếp với thanh toán và phân bổ chi phí.

### Cách các tầng tích hợp với nhau

Phân tầng không có nghĩa là nhiều bộ microservice chuyển tiếp qua lại. AnyDB dùng hai cơ chế để tích hợp mọi khả năng thành một thể thống nhất.

- Gọi trực tiếp cùng tiến trình và chuyển đổi trong suốt giữa các node:

  Khi triển khai trên một máy, các tầng gọi trực tiếp trong cùng tiến trình, không có chi phí chuỗi hóa mạng.

  Khi tách thành nhiều máy, cùng một bộ giao diện tự động chuyển sang gọi mạng QUIC giữa các node (mạng nội bộ mặc định không mã hóa + kiểm tra CRC32C giảm chi phí, mạng công khai kích hoạt xác thực TLS song phương mã hóa), logic phía trên không đổi.

- Cắt xén theo nhu cầu và triển khai vai trò theo thư mục:

  Phía máy chủ hỗ trợ cắt xén module theo nhu cầu ở thời điểm biên dịch, lúc chạy chỉ cần đặt file `.nt` tương ứng vào thư mục cấu hình để xác định vai trò của máy này.

  Cùng một ảnh, có thể khởi động node đơn năng lực toàn diện, cũng có thể tách thành node lưu trữ thuần túy, node chứng kiến đồng thuận, node hợp nhất nền hoặc cổng giao thức không trạng thái.

## Lợi thế kiến trúc

### Cơ sở dữ liệu vi mô mật độ cao và chi phí nhàn rỗi cực thấp

- Nền tiếng cực thấp trên một nhân:

  Nền tảng dựa trên runtime đơn luồng mỗi nhân tự phát triển [hio](https://atomgit.com/anydb/hio), bộ nhớ thường trú trên một nhân dưới 64 KB, lịch trình không khóa trong nhân.

  Trong so sánh 103 kịch bản chuẩn trên 11 máy thực đa nền tảng, nhanh hơn trung bình ×1.4 so với runtime bất đồng bộ Rust phổ biến.

- Hàng loạt kết nối nhàn rỗi hầu như không chiếm bộ nhớ:

  Đo thực tế trên Linux, 20.000 kết nối TCP nhàn rỗi chỉ chiếm 311,2 KiB bộ nhớ heap, quy đổi 15 byte mỗi kết nối (xem [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Phiên nhàn rỗi lâu ngày sẽ tự động cô đặc và ngủ đông, đồng thời trả bộ nhớ vật lý nhàn rỗi cho hệ điều hành.

- Cơ sở dữ liệu vi mô nhàn rỗi không có tiến trình thường trú:

  Tổ chức và cơ sở dữ liệu được cách ly nhẹ trong không gian khóa thống nhất, không phân bổ tiến trình độc lập hay vùng nhớ cố định cho cơ sở dữ liệu nhàn rỗi, một máy có thể chứa hàng loạt cơ sở dữ liệu ngủ đông.

### Chi phí lưu trữ giảm mạnh

- Mã xóa kết hợp nén trong suốt:

  Mã xóa trước tiên tiết kiệm 50% đến hơn 58% không gian ổ cứng so với ba bản sao truyền thống, sau đó kết hợp nén trong suốt phân tầng `mzstd` và LZ4, dung lượng ổ cứng thực tế của dữ liệu có cấu trúc và văn bản có thể giảm xuống còn một phần tư đến một phần tám so với ba bản sao không nén truyền thống.

- Loại bỏ hóa đơn lưu trữ đối tượng bên ngoài:

  Dữ liệu lưu trực tiếp trên ổ cứng sở hữu, tiết kiệm phí yêu cầu và phí lưu lượng ra của lưu trữ đối tượng đám mây mua ngoài.

### Vượt giới hạn đơn cơ sở dữ liệu, mở rộng ngang mượt mà

- Khởi điểm cực nhẹ, lưu lượng bùng nổ không phải di chuyển cơ sở dữ liệu:

  Khác với các giải pháp giới hạn đơn cơ sở dữ liệu ở mức 10 GB và điểm ghi đơn, AnyDB ở tầng dưới vốn dựa trên lưu trữ phân đoạn phân tán.

  Cơ sở dữ liệu vi mô tạo tùy tiện sẽ tự động mở rộng liên phân đoạn, liên node khi lưu lượng tăng đột biến, không cần ngừng máy phân tách hay di chuyển giữa các engine.

- Hợp nhất nền và truy vấn trực tuyến tách rời:

  Hợp nhất và thu hồi dữ liệu nặng ổ cứng có thể tách sang máy chi phí thấp độc lập, đảm bảo độ trễ truy vấn ổn định dưới mức độ song song cao.

### Một nền tảng phủ toàn bộ stack, giảm chi phí vận hành

- Tạm biệt việc lắp ráp nhiều dịch vụ bên ngoài:

  Một ảnh duy nhất thống nhất vận hành cơ sở dữ liệu (gồm truy xuất vector và toàn văn), lưu trữ đối tượng S3, cùng phân giải tên miền, tự động hóa chứng chỉ, thư điện tử, nhiệm vụ định thời và runtime hàm serverless kích hoạt theo nhu cầu.

  Không cần lặp lại cấu hình khóa giữa hàng chục dịch vụ đám mây bên ngoài, chỉ cần xoay quanh một tổ chức để thống nhất cấp quyền, giới hạn hạn mức và thu hồi bằng một cú nhấp.

- Bảo vệ nguyên sinh và đo lường theo lượng:

  Kiểm soát thời gian chờ bốn cấp, hạn mức tài nguyên và đo lường sử dụng thời gian thực phủ toàn giao thức, vừa chặn được nhiệm vụ mất kiểm soát, vừa thuận tiện tính phí theo lượng tiêu thụ thực tế.

## Hướng dẫn phát triển đơn máy

Ảnh chính thức được phát hành trên [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), cung cấp hai kiến trúc Linux AMD64 và ARM64, xây dựng trên `distroless` không đặc quyền.

Ảnh tích hợp sẵn phía máy chủ `anydbd`, phía khách `anydb` và cấu hình node đơn mặc định, khởi động là kích hoạt lưu trữ đối tượng, PostgreSQL, cổng S3 và giao diện quản lý theo dõi.

### Khởi động bằng một lệnh

Kéo ảnh và khởi tạo instance node đơn với ổ đĩa bền vững, thay mật khẩu bằng mật khẩu của bạn:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Các cổng cục bộ mặc định mở như sau:

- `127.0.0.1:5432`: cổng giao thức PostgreSQL, tên người dùng và tên cơ sở dữ liệu mặc định đều là `anydb`.
- `127.0.0.1:9000`: cổng lưu trữ đối tượng S3, mặc định bật xác thực chữ ký SigV4.
- `127.0.0.1:9187`: cổng quản trị vận hành, cung cấp thăm dò sống `/livez`, thăm dò sẵn sàng `/healthz` và chỉ số theo dõi `/metrics`.

Nếu muốn gắn dữ liệu trực tiếp vào thư mục máy chủ, nên truyền `--user` khớp với người dùng hiện tại để tránh thiếu quyền ghi cho container không đặc quyền (UID mặc định `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Kiểm tra trạng thái hoạt động của node

Xác nhận nút đã sẵn sàng và xem đầu ra chỉ số:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Cũng có thể chạy trực tiếp lệnh chẩn đoán tích hợp trong image để kiểm tra ngăn xếp giao thức PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Kết nối CSDL và xác minh tính bền vững

Image có sẵn client `anydb`, ngay cả khi máy chủ không cài `psql` vẫn tạo bảng và truy vấn trực tiếp:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Khi máy cục bộ đã có `psql` hoặc driver PostgreSQL của bất kỳ ngôn ngữ nào, kết nối trực tiếp theo cách tiêu chuẩn:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Khởi động lại container, xác nhận dữ liệu đã được lưu bền vững vào bộ lưu trữ phân đoạn đối tượng tầng dưới:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Trải nghiệm quản lý đa tổ chức và gateway S3

Dùng client tích hợp để tạo tổ chức và xem danh sách tổ chức:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kiểm tra cổng gateway S3 trên cùng nút. Truy cập ẩn danh vào đường dẫn gốc sẽ trả về `403 AccessDenied` theo chuẩn S3, cho thấy chuỗi xác thực đã có hiệu lực:

```sh
curl -i http://127.0.0.1:9000/
```

Sau khi cấp khóa truy cập cho tổ chức, có thể trỏ endpoint của bất kỳ SDK hoặc công cụ dòng lệnh nào tương thích S3 đến `http://127.0.0.1:9000` để đọc ghi đối tượng trong cùng instance.

### Dùng Compose để điều phối môi trường phát triển cục bộ

Phát triển cục bộ dài hạn nên dùng `compose.yaml` để quản lý mật khẩu, volume dữ liệu và kiểm tra trạng thái:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Khởi động và chờ kiểm tra trạng thái hoàn tất:

```sh
docker compose up -d --wait
docker compose ps
```

Nếu cần điều phối một lần với bảng điều khiển web không mật khẩu (pgAdmin 4, DbGate, v.v.) hoặc môi trường đối chiếu PostgreSQL gốc, có thể dùng trực tiếp [kho triển khai container độc lập](https://github.com/anydb-run/docker) (image nội địa: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Hướng dẫn triển khai cụm

Chuyển từ đơn nút sang cụm không cần thay image hay đưa thêm thành phần điều phối bên ngoài.

Chỉ cần chuẩn bị một thư mục cấu hình [NestedText](https://nestedtext.org/) cho mỗi máy chủ và gắn vào `/etc/anydb` là có thể khởi động cụm HA ba nút, hoặc tiếp tục tách thành kiến trúc lưu-tính rời.

### Quy hoạch cổng và mạng

Ngoài các cổng công khai (`5432`, `9000`, `9187`), giao tiếp QUIC giữa các nút sẽ chiếm ba cổng UDP liên tiếp bắt đầu từ `peer_listen` (mặc định từ `9200` đến `9202`).

Trước khi triển khai, vui lòng mở thông nhóm cổng UDP này trên tường lửa nội bộ của cụm.

### Kịch bản 1: Cụm HA đối xứng ba nút

Giả sử ba máy chủ nội mạng lần lượt là `10.0.0.1` (nút 1), `10.0.0.2` (nút 2), `10.0.0.3` (nút 3), cùng tạo pool đối tượng gồm ba bản sao witness đồng thuận và mã xóa lỗi `2+1`, chịu được một nút sập mà không mất dữ liệu, không gián đoạn dịch vụ.

Trên nút 1, tạo thư mục cấu hình `./conf` và ghi bốn tệp sau:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Trên nút 2 và nút 3 dùng cùng thư mục, chỉ thay `node_id` và `peer_listen` trong `node.nt` lần lượt thành `2` / `10.0.0.2:9200` và `3` / `10.0.0.3:9200`.

Ba máy chủ lần lượt gắn thư mục cấu hình và dữ liệu cục bộ, khởi động container ở chế độ mạng host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Sau khi cả ba nút đã khởi động, xác minh trạng thái sẵn sàng và các thành viên witness đồng thuận:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Lúc này ghi dữ liệu vào cổng `5432` hoặc `9000` của bất kỳ nút nào đều tự động hoàn tất lưu bền vững đa nút qua định tuyến phân mảnh và tầng đối tượng; phía nghiệp vụ chỉ cần gắn một bộ cân bằng tải lớp 4 thông thường ở phía trước để cung cấp cổng vào thống nhất ra ngoài.

### Kịch bản 2: Tách theo vai trò thành cụm lưu-tính rời

Khi thông lượng nghiệp vụ tiếp tục tăng, có thể tách riêng lưu trữ có trạng thái và cổng tính toán không trạng thái để triển khai, mỗi tầng mở rộng và thu hẹp độc lập.

- Gateway giao thức không trạng thái độc lập (ví dụ nút 4 `10.0.0.4`):

  Trong `node.nt`, tắt lưu trữ cục bộ và đồng thuận, chỉ giữ danh sách định tuyến trỏ đến cụm backend, trong thư mục cấu hình chỉ đặt `pg.nt` hoặc `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nút compact bất đồng bộ độc lập:

  Trên máy chi phí thấp, cấu hình `compact.nt`, chạy `anydbd --roles compact` hoặc tiến trình nền độc lập `anydb-compactd`.

  Di chuyển hợp nhất LSM và thu gom rác ra khỏi các nút truy vấn trực tuyến.

- Tăng cường TLS hai chiều giữa các trung tâm dữ liệu:

  Khi các nút giao tiếp qua mạng công cộng, bắt buộc phải cấu hình đầy đủ `peer_ca_cert`, `peer_cert` và `peer_key` trong đoạn `tls` của `node.nt` để kích hoạt xác thực và mã hóa QUIC hai chiều giữa các nút.

- Ghi trực tiếp NVMe bare-metal trên Linux:

  Nút lưu trữ sản xuất có thể khai báo đường dẫn thiết bị khối thô trong `nvme_li` của `obj.nt`.

  Lần đầu khởi tạo đĩa thô trống, phải xác nhận danh tính thiết bị rõ ràng qua `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` để tránh ghi nhầm đĩa hệ thống.

### Tham khảo nhanh mục cấu hình

Giải thích các trường thường dùng trong `node.nt`:

- `node_id`: Số định danh duy nhất của nút trong cụm.
- `worker_core_cnt`: Số lõi làm việc, hệ thống sẽ gắn một vòng lặp sự kiện độc lập cho mỗi lõi làm việc và giữ thêm các lõi hạ tầng xử lý thu gom nền và luồng thay đổi.
- `pin_cpu_li`: Danh sách lõi CPU ràng buộc tùy chọn (ví dụ `1,2,3,4`), dùng cho cách ly giữa các lõi trong môi trường sản xuất.
- `keyspace_prefix`: Tiền tố logic chung của không gian khóa cho các engine.
- `data_dir`: Đường dẫn ghi phân đoạn đối tượng và siêu dữ liệu thư mục xuống đĩa cục bộ.
- `admin_listen`: Địa chỉ lắng nghe cho kiểm tra trạng thái, chỉ số giám sát và giao diện quản lý.
- `peer_listen`: Địa chỉ lắng nghe kênh nội bộ QUIC giữa các nút.
- `consensus`: Bao gồm `cluster_id` (mã định danh cụm), `consensus_peer_li` (danh sách thành viên đồng thuận), `seed_li` (danh sách địa chỉ seed), `witness_li` (danh sách witness) và `shard_count` (số phân mảnh ban đầu).
- `tls`: Cấu hình bảo mật truyền tải giữa client và các nút, bao gồm `mode` (`disabled`, `allow`, `require`), `cert`, `key` cùng `peer_ca_cert`, `peer_cert`, `peer_key` cho xác thực hai chiều giữa các nút.
- Tệp vai trò tùy chọn: Trong cùng thư mục có thể thêm hoặc bớt `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` và `mail.nt` theo nhu cầu.

## Xây dựng từ mã nguồn

Nếu cần cắt giảm kích thước nhị phân theo vai trò hoặc tham gia phát triển kernel, có thể khởi tạo và biên dịch tại thư mục gốc của kho chính:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Ví dụ xây dựng độc lập theo tổ hợp vai trò:

```sh
# Chỉ build nền tảng lưu trữ (đối tượng, khóa-giá trị, đồng thuận và compact)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Chỉ build PostgreSQL và gateway S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Hướng dẫn xác minh workspace single-repo, chạy kiểm thử theo module và build ngoại tuyến, xem [Build và kiểm thử single-repo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Các kho liên quan và tài liệu đọc thêm

- [Image chính thức trên Docker Hub](https://hub.docker.com/r/anydb/anydb): Image build sẵn cho cả hai kiến trúc Linux AMD64 và ARM64.
- [Điều phối container và môi trường phát triển một-click](https://github.com/anydb-run/docker): Điều phối phát triển trên một máy và hai cơ sở dữ liệu, môi trường đối chứng PostgreSQL gốc và bảng điều khiển web.
- [Bộ kiểm thử tương thích](https://atomgit.com/anydb/compat): Xác minh tương thích đầu cuối cho các driver thực tế và ứng dụng mã nguồn mở.
- [Không gian làm việc đánh giá hiệu năng](https://atomgit.com/anydb/bench): Kiểm tra chuẩn YCSB, TPC-H và tải hỗn hợp cho bộ lưu trữ đối tượng.
