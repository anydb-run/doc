# anydb

`anydb` là crate engine nhúng của anydb: nó lắp ráp trong tiến trình "một lõi Infra/CDC/GC + N lõi làm việc SQL", gọi trực tiếp thư mục, trình thực thi và client TiKV, bỏ qua quá trình mã hóa/giải mã của PostgreSQL Wire.

Nó giải quyết hai loại vấn đề:

- Ứng dụng hoặc kiểm thử cần chạy một engine SQL đa người thuê thực sự trong cùng một tiến trình, mà không phải chịu chi phí mạng hoặc giao thức;
- Tiến trình nền `anydbd` cần một nền tảng runtime có thể tái sử dụng: việc chọn lõi, liên kết, phát tín hiệu lỗi liên lõi, tổng hợp tính phí và tắt máy một cách thanh lịch đều được tập trung tại đây.

## Bắt đầu nhanh

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Thêm 1 lõi Infra, tổng cộng 3 lõi
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Mỗi luồng chỉ có một khe dành cho `AnyDbInstance`. Việc tạo lặp lại sẽ trả về `Error::DuplicateInstance`; chỉ sau khi instance đầu tiên được giải phóng mới có thể tạo lại.

## Các loại dữ liệu lõi

- `AnyDbInstance`: sở hữu lõi Infra và `worker_core_cnt` lõi làm việc; chịu trách nhiệm chọn lõi, phát tín hiệu lỗi CDC theo thứ tự, tính phí và điều khiển hàng đợi.
- `SessionHandle`: handle SQL nhúng `!Send` được liên kết với Reactor hiện tại. Câu lệnh được thực thi qua `anydb_parser -> anydb_plan -> anydb_exec`; bảng ảo được tổng hợp bởi `anydb_sysview`, `EXPLAIN` được render bởi `anydb_gen`. Hỗ trợ JOIN nhiều bảng, `WHERE`, tổng hợp, hàm cửa sổ, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, giao dịch tường minh và các tham số giao thức mở rộng.
- `PgOrgAuth`: phân tích đăng nhập và kiểm soát truy cập kết nối dựa trên `OrgPlane`, định tuyến theo thứ tự TLS SNI, tham số `org`, `user@org`, người thuê mặc định, và thực thi bắt buộc giới hạn kết nối ở cấp độ người thuê/cơ sở dữ liệu/vai trò thông qua `SYS_CONN_LEASE`.
- `EmbedSqlSession`: triển khai `SqlSessionSpi`, cho phép `pg/server` kết nối trực tiếp thông qua PG Wire để điều khiển.
- `EmbedReplBackend`: triển khai `ReplBackend` trong `pg/repl`; khe và mức nước snapshot sử dụng giao dịch Percolator lạc quan để thực hiện so sánh và đặt (CAS) nguyên tử, luồng thay đổi bắt nguồn từ CDC của cùng một không gian khóa.
- `UsageFlushMsg`: lát cắt tính phí `Copy` được gửi từ lõi làm việc đến lõi Infra thông qua `hio::chan`.

## Công tắc tính năng

Tính năng `pg` có thể kích hoạt toàn bộ chuỗi thực thi SQL, Tier-2, tìm kiếm toàn văn và tính năng phân vùng, đồng thời đưa vào các phụ thuộc như `sql/*`, `anydb_fts` và `anydb_partition`; trong khi `mariadb`, `oracle` và `valkey` hiện chỉ đăng ký các descriptor `EngineModuleSpi` tương ứng, không đưa vào ngăn xếp SQL.

Khi chỉ cần engine không phải PostgreSQL, hãy sử dụng `--no-default-features --features valkey` (hoặc `mariadb`, `oracle`): lúc này lớp nhúng chỉ cung cấp cấu hình, descriptor module, chỉ số runtime và lát cắt tính phí, còn các kiểu SQL như `AnyDbInstance` và `EmbedSqlSession` sẽ không được biên dịch vào.

## Cấu hình

`AnyDbConfig` bao gồm không gian khóa, chọn lõi, bộ nhớ làm việc, tinh chỉnh TiKV 9, nén gRPC, bộ đệm AutoID, TLS, ghi xóa tính phí và placeholder lưu trữ lạnh. Khi `pd_endpoint_li` trống, sẽ sử dụng cụm mô phỏng tất định trong tiến trình; khi không trống, sẽ kết nối với PD, phân tích hoặc tạo không gian khóa, phát hiện các nút lưu trữ và thiết lập client TiKV thực tế.

`tls_mode_explicit` dùng để ghi nhận chế độ này có được người vận hành chỉ định tường minh hay không: khi chứng chỉ có sẵn, chỉ chế độ suy luận được sẽ được nâng lên `allow`, còn `disabled` được chỉ định tường minh sẽ được giữ nguyên. `auto_create_keyspace` dùng để kiểm soát việc có tự động tạo không gian khóa khi thiếu hay không.

Ràng buộc khóa:

- `default_org_timeout` chỉ đóng vai trò mẫu khi tạo bằng `CREATE ORG`; giá trị mặc định `0` có nghĩa là không giới hạn. Không có giới hạn cứng về thời gian chờ toàn cục tại runtime.
- Thời gian chờ phiên được quyết định bởi giá trị nhỏ nhất khác không ở các cấp độ tổ chức, cơ sở dữ liệu, vai trò và phiên; `SET ... = 0` hoặc giá trị quá lớn không thể ghi đè lên giới hạn của cấp trên khác không.
- Giá trị mặc định của `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` mặc định là `None`.

## Ngữ nghĩa thực thi câu lệnh

- `SimpleQuery` có thể chứa nhiều câu lệnh: `execute_simple` thực thi từng câu lệnh theo ranh giới do trình phân tích cú pháp cung cấp, trả về kết quả của mỗi câu lệnh và dừng lại ở lỗi đầu tiên. Lỗi trong giao dịch tường minh sẽ hoàn tác giao dịch hiện tại và chuyển sang trạng thái `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` duy trì độ sâu điểm lưu trong giao dịch hiện tại; sử dụng chúng ngoài giao dịch sẽ trả về `25P01`. `BEGIN ISOLATION LEVEL ...` bắt đầu giao dịch với mức độ cô lập được yêu cầu; các sai lệch ghi trong giao dịch có thể tuần tự hóa sẽ bị từ chối khi commit thông qua kiểm tra vị từ và trả về `40001`.
- Các Portal chưa xử lý sẽ được vật chất hóa và lưu đệm tất cả các hàng khi `Execute` lần đầu; các lần gọi `Execute` sau đó chỉ cắt kết quả theo độ lệch, không phát lại DML. Thời gian chờ được kiểm tra trước khi liên kết.
- CTE sửa đổi dữ liệu trước tiên thực thi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, vật chất hóa các hàng trả về thành quan hệ `VALUES`, sau đó thực thi câu lệnh chính; CTE dạng sửa đổi không có `RETURNING` không được hỗ trợ. Trong giao dịch ngầm định, toàn bộ câu lệnh được commit trong cùng một giao dịch.
- Con trỏ SQL được vật chất hóa trong giao dịch thông qua `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` hỗ trợ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` và `BACKWARD`. `CLOSE` đóng một con trỏ đơn lẻ hoặc tất cả con trỏ. Con trỏ không giữ sẽ bị đóng khi commit hoặc rollback. `WITH HOLD` trả về `0A000`.
- Dấu thời gian câu lệnh (như `now()` và `current_timestamp`) nhất quán giữa tất cả các hàng và biểu thức trong cùng một câu lệnh.
- DML không có `RETURNING` vẫn tạo ra `INSERT 0 N`, `UPDATE N` và `DELETE N` dựa trên số hàng thực sự bị ảnh hưởng.
- `ON CONFLICT DO UPDATE` chỉ ghi đè các cột trong mệnh đề `SET` bằng giá trị của hàng xung đột. Cả `EXCLUDED` và các cột của bảng đích đều có thể tham gia tính toán biểu thức. Khi bật `anydb.on_conflict_defer_autoid`, hệ thống kiểm tra xung đột khóa chính và chỉ mục duy nhất trước khi cấp phát AutoID. Ghi thất bại sẽ hoàn tác lần cấp phát AutoID gần nhất. Lần chạm thứ hai vào cùng một mục tiêu xung đột trong cùng một lệnh sẽ trả về `21000`. `DO UPDATE`, `DO SELECT` và `MERGE` mỗi loại mang theo thông báo lỗi gốc của PostgreSQL.

## Khả năng cấp hai

`SessionHandle` xử lý một nhóm câu lệnh mở rộng trước bộ lập kế hoạch:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` và `SELECT func()` không tham số được biên dịch và thực thi bởi `anydb_plpgsql`. Host hiện tại chỉ thực thi điều khiển luồng, gán giá trị, `RAISE` và biểu thức. SQL nhúng trong thân hàm sẽ trả về `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` đăng ký descriptor cho `anydb_trigger`. Trước và sau `INSERT`/`UPDATE`/`DELETE`, trigger cấp câu lệnh `BEFORE`/`AFTER` kích hoạt một lần cho mỗi sự kiện. Giao thức truy vấn đơn giản và giao thức truy vấn mở rộng cùng chia sẻ một đường dẫn trigger. Trigger cấp hàng và trigger bảng chuyển tiếp vẫn cần hỗ trợ đường ống hàng từ bộ thực thi.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` sẽ tạo một thư mục `anydb_partition`. `partition_for(table, key)` trả về phân vùng vật lý khớp.
- `to_tsvector(...) @@ to_tsquery(...)` được đánh giá trực tiếp bởi `anydb_fts`. Tham số được phân tách bằng dấu phẩy ở mức cao nhất; dấu phẩy trong chuỗi không bị phân tách. `LISTEN`/`UNLISTEN`/`NOTIFY` được phân phối qua bảng lắng nghe phiên của engine. `take_notification_li()` truy xuất và chuyển giao thông báo. `NOTIFY` chỉ được chuyển giao khi giao dịch commit. Rollback hoặc câu lệnh thất bại sẽ bỏ các mục đang chờ. `rls_visible(table, cmd, ...)` dùng `RlsPolicy`/`RlsPlan` để xác định tính khả kiến của hàng.

## Topology và đóng

`new()` chọn lõi thông qua `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Khi `pin_cpu_li` khác rỗng, sử dụng `Placement::PinList`. Nếu ràng buộc CPU bị từ chối trong container hạn chế, lõi đã chọn được giữ lại và ghi một log cảnh báo rõ ràng.

`run_topology()` dùng `hio::run_each` để khởi động `N + 1` luồng ràng buộc thực tế. Mỗi luồng bên trong gọi `pin_verify`. Lõi Infra thu thập `CoreState` từ tất cả lõi worker, giao các endpoint nhận do `ChangeWatcher` tách ra cho lõi worker tương ứng, hoàn tất lát cắt tính phí và đẩy điểm an toàn GC trên cụm thực. Mỗi lõi worker xây dựng engine riêng và chạy vòng lặp công việc do phía gọi cung cấp.

Lõi Infra độc quyền đường ống CDC catalog có trật tự, điều phối GC và quyết toán hóa đơn. Giữa các lõi worker không chia sẻ trạng thái nghiệp vụ có thể ghi. `CdcPipeline` chiếu các thay đổi đã commit thành các mục `InvalidationKey` cô đọng. `ChangeWatcher` phân phối các mục theo thứ tự commit đến bộ xử lý hết hạn catalog, tổ chức, AutoID và phân vùng trên từng lõi worker. Khi hàng đợi vòng của một lõi worker đầy, các cập nhật được gộp thành một thông báo hết hạn toàn phần và chuyển giao sau khi phục hồi, không bị mất âm thầm. Assembly đơn luồng nhúng và `run_topology` chia sẻ cùng endpoint `ChangeWatcher`.

Khe singleton là cờ nguyên tử cấp tiến trình. Tạo instance thứ hai trong cùng tiến trình sẽ trả về `Error::DuplicateInstance`. Sau khi instance đầu tiên được giải phóng, cờ này cũng được xóa. `shutdown()` dừng nhận tác vụ và giải phóng cờ, không để lại bất kỳ handle nào.
