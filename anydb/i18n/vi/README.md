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

  Đối mặt với vô hạn CSDL micro có thể tạo ra bất cứ lúc nào và ngủ đông lâu dài, phần cứng đành bó tay, bất lực mà nhìn.

- Độ phức tạp vận hành cao:

  Chi phí phát triển càng giảm, việc "nói một câu là có một website" trở thành điều bình thường.

  Xây dựng môi trường, cấu hình khóa cho agent đang trở thành chi phí vận hành mới.

  Cơ sở dữ liệu, lưu trữ đối tượng, tên miền, chứng chỉ, email và tác vụ định kỳ, vân vân.

  Nhiều dịch vụ vận hành riêng lẻ, chi phí bảo trì cao.

- Khả năng mở rộng bị giới hạn:

  Các giải pháp tiêu biểu như [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) được xây dựng trên SQLite và lưu trữ đối tượng; tuy khởi đầu nhẹ, nhưng dung lượng tối đa mỗi DB chỉ 10 GB và ghi bị giới hạn ở chế độ đơn điểm tuần tự.

  Chỉ cần một ứng dụng tạo ngẫu nhiên nào đó đột ngột tăng lưu lượng và dữ liệu, rất nhanh sẽ chạm trần kiến trúc về dung lượng và thông lượng.

Thời đại mới cần kiến trúc mới.

AnyDB ra đời vì điều này, được xây dựng từ đầu bằng Rust, là nền tảng full-stack dành riêng cho thời đại AI, hỗ trợ cơ sở dữ liệu vô hạn.

AnyDB = Lưu trữ đối tượng + Cơ sở dữ liệu + Runtime hàm serverless + Tác vụ định kỳ + Máy chủ email + Cấp chứng chỉ tự động + Phân giải tên miền + …

## Lợi thế kiến trúc

### Hỗ trợ CSDL vô hạn và bảng vô hạn

CSDL truyền thống mỗi khi tạo một database hay một bảng đều phải tạo mới thư mục và nhiều tệp vật lý trên hệ thống tệp, sao chép danh mục hệ thống, chiếm hàng MB đĩa cùng một lượng đáng kể bộ nhớ và file handle; khi lên đến hàng vạn thì sẽ làm quá tải node.

Trong AnyDB, mỗi tổ chức, database và bảng chỉ là một tiền tố đánh số nhẹ trong không gian khóa thống nhất, không tạo tệp vật lý, cũng không phân bổ tiến trình độc lập hay pool bộ nhớ cố định.

Tạo mới một tổ chức hoặc database rỗng chỉ tăng thêm khoảng 1 KB metadata trên đĩa; tạo mới một bảng rỗng chỉ tăng thêm vài trăm byte metadata.

Dữ liệu và metadata được nạp theo nhu cầu, tự động đào thải khi nhàn rỗi: dù trong cụm đang nằm im hàng triệu CSDL và bảng do các tác tử tạo ra rồi ngủ đông lâu dài, khi không có yêu cầu thì chi phí bộ nhớ gần như bằng 0, khi có yêu cầu thì phản hồi ngay lập tức.

### Một nền tảng phủ toàn bộ stack, giảm chi phí vận hành

Một image duy nhất tích hợp toàn bộ năng lực cần thiết cho backend của một website hoàn chỉnh, chỉ cần bật theo nhu cầu:

- CSDL quan hệ phân tán (tương thích PostgreSQL, tích hợp sẵn tìm kiếm vector và toàn văn)
- Lưu trữ đối tượng tương thích S3
- Môi trường chạy hàm serverless
- Việc định kỳ phân tán
- Máy chủ email
- Cấp chứng chỉ tự động
- Phân giải tên miền chính thức

Không cần lặp lại cấu hình khóa giữa hàng chục dịch vụ đám mây bên ngoài, chỉ cần xoay quanh một tổ chức để thống nhất cấp quyền, giới hạn hạn mức và thu hồi bằng một cú nhấp.

Tích hợp môi trường chạy hàm serverless, engine CSDL và lưu trữ đối tượng vào cùng một tiến trình, trực tiếp loại bỏ chi phí liên thông giữa các dịch vụ, mang lại cải thiện hiệu năng đáng kể:

- Loại bỏ chi phí mạng đa nhảy và gateway:

  Trong kiến trúc đám mây truyền thống, hàm truy vấn CSDL phải qua mạng, bắt tay TLS và proxy pool kết nối (cùng datacenter thường 1 đến 5 ms, giữa các vùng hoặc qua gateway HTTP thường 10 đến 30 ms); hàm hoặc CSDL đọc/ghi lưu trữ đối tượng đám mây còn phải qua HTTPS, xác thực chữ ký và gateway chuyển tiếp (mỗi lần 10 đến 50 ms, đuôi dài thường 50 đến 150 ms).

  Chỉ cần một yêu cầu nghiệp vụ chứa vài lần truy vấn CSDL và một hai lần đọc/ghi tệp, riêng phần đi-về mạng liên dịch vụ đã tốn từ vài chục đến hơn trăm ms.

- Kết nối trực tiếp trong tiến trình, tăng tốc đáng kể từ đầu đến cuối:

  AnyDB tích hợp môi trường chạy hàm `workerd` nhúng, engine CSDL và lưu trữ đối tượng trong cùng một tiến trình, chia sẻ chung một vòng lặp sự kiện `hio`; hàm truy cập CSDL, lưu trữ đối tượng và bộ kích hoạt sự kiện trên node hiện tại đi thẳng kênh trong tiến trình, không HTTP, không bắt tay mã hóa bổ sung, không gateway chuyển tiếp bên ngoài.

  Trong cùng một node, truy vấn CSDL và đọc/ghi đối tượng chỉ còn mức 0,1 đến 0,5 ms (giữa các node trong cụm qua mạng nội bộ QUIC trực tiếp cũng chỉ 0,5 đến 2 ms).

  So với kiến trúc nhiều dịch vụ lắp ghép truyền thống, độ trễ liên thông cho từng lần lưu trữ và truy vấn CSDL có thể giảm 10 đến 50 lần; với các API và tác vụ tác tử điển hình liên tục truy vấn CSDL, đọc/ghi tệp và kích hoạt callback trong một yêu cầu, tốc độ phản hồi end-to-end thường tăng 5 đến 20 lần, đuôi dài khi tải đồng thời cao cũng được thu hẹp đáng kể.

### Chi phí lưu trữ giảm mạnh

- Lưu trữ đối tượng: mã erasure kết hợp nén trong suốt phân tầng

  So với ba bản sao truyền thống cần chiếm 3 lần dung lượng ổ đĩa, mã erasure chỉ cần 1,5 lần (cụm nhỏ `2+1`, `4+2`) thậm chí 1,25 lần (cụm lớn `8+2`, `16+4`), chỉ riêng cách dự phòng đã tiết kiệm 50% đến 58% trở lên.

  Thêm vào đó, kết hợp nén trong suốt phân tầng bằng `mzstd` và LZ4 viết thuần Rust, với các đối tượng dạng log, JSON và văn bản thường còn tiết kiệm thêm 50% đến 75% (âm thanh, video và ảnh đã nén sẽ được bỏ qua tự động, không lãng phí chu kỳ xử lý).

- CSDL quan hệ: giảm chi phí đáng kể so với ba bản sao PostgreSQL truyền thống

  PostgreSQL high availability truyền thống thường triển khai một master hai replica, ba bản sao; dữ liệu bảng, index và log đều phải lưu đủ ba phần.

  Đồng thời, PostgreSQL mặc định chỉ kích hoạt nén giá trị đơn (TOAST, dùng `pglz` hoặc `lz4`) cho các trường lớn vượt 2 KB; trong các bảng nghiệp vụ thường gặp, phần lớn dòng nhỏ, văn bản ngắn và trang index hầu như không được nén.

  AnyDB nén phân tầng toàn bộ theo khối dữ liệu cho bảng và index (tầng nóng dùng LZ4, tầng ấm/lạnh dùng `mzstd` có tỷ lệ nén cao hơn và hỗ trợ từ điển chia sẻ), rồi ghi xuống đĩa theo mã erasure (1,5 lần hoặc 1,25 lần), phía sau chỉ cần gộp một lần.

  Kết hợp tỷ lệ nén và lợi thế mã erasure: ngay cả khi nghiệp vụ chủ yếu là văn bản lớn (PostgreSQL đã kích hoạt nén TOAST), dung lượng ổ đĩa tổng thường chỉ bằng một phần ba đến một phần năm so với ba bản sao truyền thống; nếu chủ yếu là dòng nhỏ thông thường và nhiều index, dung lượng còn có thể xuống một phần năm đến một phần mười.

### Vượt giới hạn đơn cơ sở dữ liệu, mở rộng ngang mượt mà

- Khởi điểm cực nhẹ, lưu lượng bùng nổ không phải di chuyển cơ sở dữ liệu:

  Nền tảng AnyDB vốn dựa trên lưu trữ phân tán chia shard.

  Cơ sở dữ liệu vi mô tạo tùy tiện sẽ tự động mở rộng liên phân đoạn, liên node khi lưu lượng tăng đột biến, không cần ngừng máy phân tách hay di chuyển giữa các engine.

- Tầng tính toán không state:

  Toàn bộ dữ liệu bền vững đều nằm ở tầng lưu trữ đối tượng, node tính toán cục bộ chỉ giữ cache tăng tốc có thể loại bỏ bất cứ lúc nào.

  Node tính toán có thể tăng giảm bất cứ lúc nào theo lưu lượng; dù sập bất ngờ cũng không cần cứu dữ liệu đĩa cục bộ, sau khi lease hết hạn (mặc định 15 giây, có thể cấu hình theo nhu cầu) các node khác sẽ tự động tiếp quản, giao dịch đã commit không bị mất.

- Hỗ trợ mở rộng nóng:

  Node lưu trữ và pool lưu trữ hỗ trợ mở rộng online không ngừng dịch vụ trong suốt quá trình, không cần dừng máy để chuyển dữ liệu hay xây lại dữ liệu cũ.

  Ví dụ giai đoạn khởi đầu dùng 3 máy tạo pool lưu trữ `2+1`, khi dữ liệu tăng và bổ sung máy mới, có thể trực tiếp gắn pool mới theo tỷ lệ `8+2` tiết kiệm dung lượng hơn, chỉ cần tăng weight của pool mới là dữ liệu tăng thêm sẽ tự động chảy về pool mới.

  Khi cần rút máy cũ, đưa weight pool cũ về 0, phía sau sẽ tự động giới hạn tốc độ di chuyển dữ liệu cũ sang pool mới và ưu tiên cho đọc/ghi online, khi chuyển hết có thể an toàn khai tử pool cũ.

- Hợp nhất nền và truy vấn trực tuyến tách rời:

  Việc gộp dữ liệu và thu hồi rác nặng đĩa có thể tách sang máy độc lập chi phí thấp chạy bất đồng bộ, không chiếm sức mạnh xử lý và băng thông đĩa của truy vấn online, đảm bảo độ trễ ổn định dưới tải đồng thời cao.

### Runtime nền tảng tự phát triển và chế độ ngủ đông kết nối

- Runtime bất đồng bộ và thư viện mạng tự phát triển:

  Nền tảng dựa trên [hio](https://atomgit.com/anydb/hio) tự phát triển, bao phủ đầy đủ điều phối bất đồng bộ, I/O tệp cùng các stack mạng TCP, UDP, TLS, HTTP và QUIC; trên Linux mặc định kích hoạt `io_uring` và tự động tương thích `epoll`.

  Kiến trúc một thread mỗi nhân, thread làm việc gắn cố định một-một với nhân CPU, mỗi nhân độc quyền vòng lặp sự kiện và pool bộ nhớ riêng, loại bỏ cạnh tranh khóa và chuyển ngữ cảnh giữa các nhân trên đường dẫn nóng.

  Trong so sánh 103 kịch bản chuẩn trên 11 máy thực đa nền tảng, nhanh hơn trung bình ×1.4 so với runtime bất đồng bộ Rust phổ biến.

- Hàng loạt kết nối nhàn rỗi hầu như không chiếm bộ nhớ:

  Đo thực trên Linux: 20.000 kết nối TCP nhàn rỗi chỉ chiếm 311,2 KiB bộ nhớ heap, quy ra mỗi kết nối 15 byte.

  Khi kết nối nhàn rỗi, hệ thống sẽ giải phóng cache đọc/ghi và ngữ cảnh thực thi, chỉ giữ lại một đánh dấu cực nhỏ để nghe cổng, không còn tốn trống bộ nhớ.

  Kết nối lâu không có hoạt động, trạng thái phiên sẽ được đóng gói tập trung thêm; bộ nhớ vật lý dôi ra sẽ được dọn dẹp định kỳ và hoàn trả cho hệ điều hành.

  Khi client gửi yêu cầu mới, hệ thống tức thì đánh thức và khôi phục hiện trường, nghiệp vụ không nhận ra.

## Trải nghiệm nhanh

Dùng một lệnh Docker để khởi chạy instance một node kèm volume bền vững (thay pass mặc định bằng mật khẩu của bạn):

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

Chi tiết về phát triển cục bộ, kiểm tra sức khỏe và cấu hình Compose xem [Môi trường phát triển](./deploy/dev.md); cài đặt binary trên bare metal production và cụm high availability xem [Cụm production](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` chỉ được dùng để đặt mật khẩu PostgreSQL mặc định; nếu cần đồng thời khởi tạo khóa truy cập lưu trữ đối tượng S3, hãy xem [Khởi tạo và quản lý chứng thực](./deploy/init.md)。

## Điều hướng tài liệu

- [Tổng quan kiến trúc](./arch/overview.md): Định vị phân tầng full-stack, quản trị đa người thuê và cơ chế tích hợp cùng tiến trình giữa các tầng。
- [Tầng lưu trữ đối tượng](./arch/storage.md): Tương thích giao thức S3, mã xóa, nén phân tầng, mở rộng nóng, định tuyến đồng thuận và ghi trực tiếp đĩa trần。
- [Tầng cơ sở dữ liệu quan hệ](./arch/db.md): Tương thích PostgreSQL, động cơ cặp khóa-giá trị hướng đối tượng lưu trữ, bộ đệm hai cấp, tính toán không trạng thái và giao dịch phân tán。
- [Trình thời hàm và dịch vụ mở rộng](./arch/runtime.md): Trình thời hàm `workerd` nhúng, tác vụ định thời phân tán, email, chứng chỉ và phân giải tên miền。
- [Môi trường phát triển](./deploy/dev.md): Khởi động nhanh một nút Docker, xác minh lưu trữ bền vững, quản lý đa tổ chức và dàn xếp Compose。
- [Cụm sản xuất](./deploy/cluster.md): Gói cài đặt nhị phân Linux và triển khai systemd, cụm ba nút cao khả dụng và cụm tách rời lưu trữ-tính toán。
- [Khởi tạo và quản lý chứng thực](./deploy/init.md): Mật khẩu máy đơn, khởi tạo toàn bộ engine (PostgreSQL và khóa S3) và khôi phục quản trị viên gốc。
- [Phân công mặt điều khiển và token](./deploy/control.md): Phân công giữa cơ sở dữ liệu và giao diện HTTP cùng mô hình token thống nhất。
- [Khai thông và quyền truy cập PostgreSQL](./pg/provision.md): Quản lý đa tổ chức đa cơ sở dữ liệu, cấp quyền vai trò và phần mở rộng tích hợp sẵn。
- [Khai thông và triển khai lưu trữ đối tượng](./storage/provision.md): Pool lưu trữ, khóa truy cập, kết nối client và mở rộng trực tuyến。
- [Khai thông và triển khai trình thời hàm](./fn/provision.md): Công bố hàm, gọi trigger và liên kết nội tiến trình。
- [Tham khảo tệp cấu hình](./deploy/config.md): `node.nt` và các tệp `.nt` tùy chọn theo vai trò cùng mô tả đầy đủ biến môi trường。
- [Phân giải tên miền](./dns/provision.md): Vùng và bản ghi chính thức, bản ghi tổng hợp động cho email。
- [Tự động hóa chứng chỉ](./cert/provision.md): ACME tự động cấp phát gia hạn, tải nóng và đẩy đa đầu cuối。
- [Dịch vụ email](./mail/provision.md): Khai thông tên miền email, DKIM, chuyển tiếp định tuyến và tài khoản gửi thư。

## Xây dựng từ mã nguồn

Nếu cần cắt giảm kích thước nhị phân theo vai trò hoặc tham gia phát triển nhân, có thể trực tiếp clone kho mã nguồn mở `anydb` để build (cài đặt trước Rust toolchain và [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Kéo workerd độc lập phiên bản cố định (cần thiết để giải phụ thuộc workspace ứng dụng)
./sync.js

# Xây dựng máy chủ (anydbd) và công cụ dòng lệnh (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Bản build mặc định đã bao gồm PostgreSQL, S3, lưu trữ đối tượng, key-value phân tán, đồng thuận, tác vụ định kỳ, phân giải tên miền và chức năng email, không cần cài đặt Bazel. Nếu cần biên dịch kèm thời gian chạy hàm serverless (`workerd`), hãy cài đặt Bazel rồi bật tính năng `worker_workerd`.

Ví dụ xây dựng độc lập theo tổ hợp vai trò:

```sh
# Chỉ build nền tảng lưu trữ (đối tượng, khóa-giá trị, đồng thuận và compact)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Chỉ build PostgreSQL và gateway S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Nếu muốn tham gia phát triển và chạy bộ kiểm thử, hãy chạy `./init.sh` để cài đặt các script phát triển dùng chung trước khi chạy `./test.sh`; trước khi build cũng có thể dùng `./sync.js --dry-run` để kiểm tra trước thư mục workspace. Để biết thêm về kiểm tra workspace, kiểm thử theo module và build ngoại tuyến, xem [Xây dựng và kiểm thử đơn kho](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Các kho liên quan và tài liệu đọc thêm

- [Image chính thức trên Docker Hub](https://hub.docker.com/r/anydb/anydb): Image build sẵn cho cả hai kiến trúc Linux AMD64 và ARM64.
- [Điều phối container và môi trường phát triển một-click](https://github.com/anydb-run/docker): Điều phối phát triển trên một máy và hai cơ sở dữ liệu, môi trường đối chứng PostgreSQL gốc và bảng điều khiển web.
- [Bộ kiểm thử tương thích](https://atomgit.com/anydb/compat): Xác minh tương thích đầu cuối cho các driver thực tế và ứng dụng mã nguồn mở.
- [Không gian làm việc đánh giá hiệu năng](https://atomgit.com/anydb/bench): Kiểm tra chuẩn YCSB, TPC-H và tải hỗn hợp cho bộ lưu trữ đối tượng.
