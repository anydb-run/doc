# anydb

`anydb` là crate công cụ nhúng cho anydb: nó tập hợp "một lõi Infra/CDC/GC + N lõi worker SQL" trong cùng một tiến trình, gọi trực tiếp catalog, executor và TiKV client, bỏ qua quá trình encode/decode của PostgreSQL Wire.

Nó giải quyết hai loại vấn đề:

- Các ứng dụng hoặc bài kiểm tra cần chạy một công cụ SQL đa org thực tế trong cùng một tiến trình mà không phát sinh chi phí mạng hoặc giao thức;
- Ta-daemon `anydbd` cần một nền tảng runtime có thể tái sử dụng: việc chọn lõi, liên kết, phát sóng invalidation giữa các lõi, tổng hợp billing và shutdown một cách mượt mà đều được tập trung tại đây.

## Bắt đầu nhanh

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // thêm 1 lõi Infra, tổng cộng 3 lõi
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` có một slot thực thể duy nhất cho mỗi luồng. Việc tạo trùng lặp sẽ trả về `Error::DuplicateInstance`; thực thể có thể được tạo lại sau khi thực thể đầu tiên bị hủy.

## Các loại dữ liệu lõi

- `AnyDbInstance`: sở hữu lõi Infra và `worker_core_cnt` lõi worker; chịu trách nhiệm chọn lõi, phát sóng invalidation CDC theo thứ tự, billing và các hàng đợi điều khiển.
- `SessionHandle`: một handle SQL nhúng `!Send` được liên kết với reactor hiện tại. Các câu lệnh được thực thi thông qua `anydb_parser -> anydb_plan -> anydb_exec`; các bảng ảo được tổng hợp bởi `anydb_sysview` và `EXPLAIN` được render bởi `anydb_gen`. Hỗ trợ JOIN đa bảng, `WHERE`, aggregation, window functions, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, giao dịch tường minh và các tham số giao thức mở rộng.
- `PgOrgAuth`: phân giải đăng nhập và chấp nhận kết nối dựa trên `OrgPlane`, định tuyến theo thứ tự TLS SNI, tham số `org`, `user@org` và org mặc định, đồng thời áp đặt giới hạn kết nối ở cấp độ org/database/role thông qua `SYS_CONN_LEASE`.
- `EmbedSqlSession`: triển khai `SqlSessionSpi`, cho phép `pg/server` điều khiển trực tiếp qua các kết nối PG Wire.
- `EmbedReplBackend`: triển khai `ReplBackend` từ `pg/repl`; các slot và watermark snapshot sử dụng giao dịch Percolator lạc quan để thực hiện compare-and-put nguyên tử, với luồng thay đổi được lấy từ CDC của cùng một keyspace.
- `UsageFlushMsg`: một slice billing `Copy` được gửi từ các lõi worker đến lõi Infra thông qua `hio::chan`.

## Các cổng tính năng

Tính năng `pg` kích hoạt toàn bộ chuỗi thực thi SQL, Tier-2, tìm kiếm toàn văn và khả năng phân vùng, kéo theo các thư viện phụ thuộc như `sql/*`, `anydb_fts` và `anydb_partition`; `mariadb`, `oracle` và `valkey` hiện tại chỉ đăng ký các bộ mô tả `EngineModuleSpi` tương ứng mà không kéo theo các thành phần SQL.

Khi chỉ cần một engine không phải PostgreSQL, sử dụng `--no-default-features --features valkey` (hoặc `mariadb`, `oracle`): lớp nhúng khi đó chỉ công bố cấu hình, bộ mô tả module, chỉ số thời gian chạy và các phần ghi cước, trong khi các kiểu SQL như `AnyDbInstance` và `EmbedSqlSession` bị loại khỏi quá trình biên dịch.

## Cấu hình

`AnyDbConfig` bao gồm keyspace, chọn lõi, work_mem, chỉnh tối ưu TiKV 9, nén gRPC, bộ đệm AutoID, TLS, ghi cước và các giá trị giữ chỗ cho tầng lạnh. Khi `pd_endpoint_li` để trống, một cụm mock xác định trong tiến trình được sử dụng; khi không để trống, hệ thống kết nối tới PD, giải quyết hoặc tạo keyspace, khám phá các store và thiết lập client TiKV thực.

`tls_mode_explicit` ghi nhận liệu chế độ có được người vận hành chỉ định rõ không: chỉ chế độ suy luận mới được nâng lên `allow` khi có chứng chỉ, còn chế độ `disabled` được chỉ định rõ thì giữ nguyên. `auto_create_keyspace` kiểm soát việc có tạo keyspace khi chưa tồn tại hay không.

Ràng buộc chính:

- `default_org_timeout` chỉ là mẫu mặc định khi tạo cho `CREATE ORG`; giá trị mặc định `0` nghĩa là không giới hạn. Không có giới hạn cứng toàn cục nào cho timeout tại thời gian chạy.
- Timeout phiên được xác định bằng cách lấy giá trị nhỏ nhất khác không qua các cấp tổ chức, cơ sở dữ liệu, vai trò và phiên; `SET ... = 0` hoặc giá trị quá ngưỡng không thể ghi đè giới hạn cấp trên khác không.
- Giá trị mặc định của `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` mặc định là `None`.

## Ngữ nghĩa thực thi câu lệnh

- Một `SimpleQuery` có thể chứa nhiều câu lệnh: `execute_simple` thực thi chúng lần lượt tại các ranh giới do trình phân tích cú pháp cung cấp, trả về kết quả của mỗi câu lệnh và dừng lại ở lần thất bại đầu tiên. Một thất bại trong một giao dịch tường minh sẽ hoàn tác giao dịch hiện tại và chuyển sang trạng thái `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` duy trì độ sâu của điểm lưu trong giao dịch hiện tại; việc sử dụng chúng bên ngoài một giao dịch sẽ trả về `25P01`. `BEGIN ISOLATION LEVEL ...` bắt đầu một giao dịch ở mức độ cô lập được yêu cầu; hiện tượng write-skew trong các giao dịch serializable bị từ chối tại thời điểm commit thông qua xác thực vị từ và trả về `40001`.
- Một Portal đang chờ sẽ vật chất hóa và lưu vào bộ nhớ đệm tất cả các hàng trong lần `Execute` đầu tiên; các lần gọi `Execute` tiếp theo chỉ cắt theo offset và không phát lại DML. Các giới hạn thời gian được kiểm tra trước khi liên kết.
- Các CTE sửa đổi dữ liệu trước tiên thực thi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, vật chất hóa các hàng được trả về thành một quan hệ `VALUES`, sau đó thực thi câu lệnh chính; các CTE sửa đổi không có `RETURNING` không được hỗ trợ. Trong các giao dịch ngầm định, toàn bộ câu lệnh được commit trong cùng một giao dịch.
- Các con trỏ SQL được vật chất hóa trong một giao dịch thông qua `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` hỗ trợ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` và `BACKWARD`. `CLOSE` đóng một con trỏ duy nhất hoặc tất cả các con trỏ. Các con trỏ không được giữ lại sẽ bị đóng khi commit hoặc rollback. `WITH HOLD` trả về `0A000`.
- Các dấu thời gian của câu lệnh như `now()` và `current_timestamp` vẫn nhất quán trên tất cả các hàng và biểu thức trong cùng một câu lệnh.
- Các DML không có `RETURNING` vẫn tạo ra `INSERT 0 N`, `UPDATE N` và `DELETE N` dựa trên số lượng hàng thực tế bị ảnh hưởng.
- `ON CONFLICT DO UPDATE` chỉ ghi đè các cột `SET` từ hàng xung đột. Cả cột `EXCLUDED` và cột của bảng mục tiêu đều có thể tham gia vào các biểu thức. Khi `anydb.on_conflict_defer_autoid` được bật, các xung đột khóa chính và chỉ mục duy nhất được phát hiện trước khi gán AutoID. Một lỗi ghi sẽ hoàn tác lần gán AutoID cuối cùng. Lần xung đột thứ hai trên cùng một mục tiêu trong cùng một lệnh sẽ trả về `21000`. `DO UPDATE`, `DO SELECT` và `MERGE` mỗi loại đều mang thông báo lỗi gốc của PostgreSQL riêng.

## Các khả năng cấp 2

`SessionHandle` xử lý một tập hợp các câu lệnh mở rộng trước bộ hoạch định:

- Các câu `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` và `SELECT func()` không tham số được biên dịch và thực thi bởi `anydb_plpgsql`. Host hiện tại chỉ thực thi luồng điều khiển, lệnh gán, `RAISE` và các biểu thức. SQL nhúng trong thân hàm sẽ trả về mã `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` đăng ký bộ mô tả cho `anydb_trigger`. Trước và sau `INSERT`/`UPDATE`/`DELETE`, trigger `BEFORE`/`AFTER` cấp câu lệnh được kích phát một lần mỗi sự kiện. Giao thức truy vấn đơn giản và mở rộng dùng chung đường kích hoạt trigger. Trigger cấp hàng và bảng chuyển tiếp vẫn cần ống xử lý hàng của bộ thực thi.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` tạo thư mục `anydb_partition`. `partition_for(table, key)` trả về phân vùng vật lý tương ứng.
- `to_tsvector(...) @@ to_tsquery(...)` được đánh giá trực tiếp bởi `anydb_fts`. Tham số được tách tại các dấu phẩy ở cấp cao nhất. Dấu phẩy bên trong chuỗi không bị tách. `LISTEN`/`UNLISTEN`/`NOTIFY` được phân phát qua bảng theo dõi phiên của engine. `take_notification_li()` lấy và chuyển giao các thông báo. `NOTIFY` chỉ được chuyển giao khi giao dịch cam kết thành công. Các mục đang chờ sẽ bị hủy khi hoàn tác hoặc lỗi câu lệnh. `rls_visible(table, cmd, ...)` xác định quyền nhìn thấy hàng bằng `RlsPolicy`/`RlsPlan`.

## Toppoly và đóng hạ tầng

`new()` chọn nhân thông qua `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Khi `pin_cpu_li` không rỗng, hệ thống sử dụng `Placement::PinList`. Nếu việc ràng buộc CPU bị từ chối trong container hạn chế, nhân đã chọn vẫn được giữ lại và ghi một cảnh báo rõ ràng duy nhất.

`run_topology()` dùng `hio::run_each` để khởi chạy đúng `N + 1` luồng được ràng buộc. Mỗi luồng nội bộ gọi `pin_verify`. Nhân Infra thu thập `CoreState` từ tất cả nhân worker, chuyển các điểm nhận được tách từ `ChangeWatcher` sang nhân worker tương ứng, hoàn tất các lát tính phí và đẩy điểm an toàn GC trên cluster thực. Mỗi nhân worker xây dựng engine riêng và chạy vòng lặp tác vụ do người gọi cung cấp.

Phần lõi Infra sở hữu độc quyền quy trình CDC danh mục có thứ tự, điều phối GC và hoàn tất tính phí. Các lõi worker không chia sẻ trạng thái nghiệp vụ có thể ghi. `CdcPipeline` chiếu các thay đổi đã cam kết thành các mục `InvalidationKey` cô đọng. `ChangeWatcher` chuyển giao chúng theo thứ tự commit đến các trình xử lý vô hiệu hóa danh mục, tổ chức, AutoID và phân vùng của từng lõi worker. Khi hàng đợi vòng của một lõi worker đầy, các cập nhật được gộp thành một lần vô hiệu hóa toàn bộ duy nhất và được chuyển giao sau khi khôi phục, không gây mất mát âm thầm. Tập hợp đơn luồng nhúng và `run_topology` dùng chung các điểm cuối `ChangeWatcher`.

Khe singleton là một cờ nguyên tử ở cấp tiến trình. Thực thể thứ hai trong cùng tiến trình sẽ trả về `Error::DuplicateInstance`. Cờ được giải phóng sau khi thực thể đầu tiên bị hủy. `shutdown()` ngừng nhận công việc và giải phóng cờ. Không tạo ra handle tồn dư nào.
